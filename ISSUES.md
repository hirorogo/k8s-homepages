# 動かない理由まとめ (k8s-homepages)

現在の `main` / 本ブランチのマニフェストを精査した結果、以下の理由で Pod が起動しない / サービスが配信されない状態になっています。
重大度順に並べ、該当ファイルと修正方針を示します。

---

## 🔴 Critical（起動不能の直接原因）

### 1. `configmap.yaml` が kustomization に登録されていない
- 対象: `k8s/sites/rielu/kustomization.yaml`, `k8s/sites/rielugen/kustomization.yaml`, `k8s/sites/rielulinks/kustomization.yaml`
- 症状: Deployment が参照する ConfigMap `index.html` がクラスタに作られない
  → initContainer の `cp /config/index.html /data/index.html` が失敗し、Pod は `CreateContainerConfigError` または initContainer の exit code 1 で永久ループ
- 現状 `resources:` には `namespace / deployment / service / ingress / pvc` のみで **`configmap.yaml` が欠落**
- 修正:
  ```yaml
  resources:
    - namespace.yaml
    - configmap.yaml   # ★ 追加
    - deployment.yaml
    - service.yaml
    - ingress.yaml
    - pvc.yaml
  ```

### 2. PVC が `ReadWriteOnce` なのに `replicas: 2`
- 対象: 全サイトの `deployment.yaml` と `pvc.yaml`
- 症状: 2 つ目の Pod が別ノードにスケジュールされると `Multi-Attach error for volume "..."` でマウントできず `ContainerCreating` のまま停止
- microk8s 単一ノード環境でも、ノード再起動や再スケジュール時に詰まる
- 修正案: いずれか
  - `replicas: 1` にする
  - もしくは PVC を使わず **ConfigMap を `/usr/share/nginx/html` に直接マウント**（下記 3 と同時に解消可）

### 3. PVC + initContainer でコピーする設計が不要かつ不整合
- 対象: 全サイトの `deployment.yaml`
- 現在:  ConfigMap → initContainer でコピー → PVC へ書き込み → nginx が PVC を配信
- 問題:
  - ConfigMap の内容を更新しても、PVC 上のファイルは初回以降**上書きされない**（initContainer は再実行されても既存ファイルを上書きするだけで、Pod が再作成されない限り反映されない）
  - replicas 2 と RWO PVC の組み合わせで死ぬ (#2)
  - 永続化する意味がそもそも無い（ソースは git 管理の ConfigMap）
- 修正案（推奨）: initContainer と PVC を削除し、ConfigMap を直接マウント
  ```yaml
  containers:
    - name: nginx
      image: nginx:1.27-alpine
      volumeMounts:
        - name: html
          mountPath: /usr/share/nginx/html
  volumes:
    - name: html
      configMap:
        name: index-html
  ```

### 4. ConfigMap 名が `index.html`（DNS-1123 違反の疑い / 命名規約違反）
- 対象: `k8s/sites/*/configmap.yaml` の `metadata.name: index.html`
- K8s リソース名は DNS-1123 subdomain (`[a-z0-9]([-a-z0-9]*[a-z0-9])?(\.[a-z0-9]([-a-z0-9]*[a-z0-9])?)*`) である必要がある
- `index.html` はギリギリ通るが、拡張子風の名前はバリデーションや解析系ツールで事故の元
- 修正: `name: index-html` に変更し、Deployment の `configMap.name` も同じく修正

---

## 🟠 High（Argo CD 同期が失敗する）

### 5. AppProject `websites` と ApplicationSet の `project` が不一致
- `k8s/argocd/project.yaml` で `AppProject: websites` を定義
- しかし `k8s/argocd/apps.yaml` の template では `project: default`（コメントで「安全のため default に変更」と明示）
- 結果: `websites` プロジェクトは事実上使われていない。プロジェクト境界による保護が無効

### 6. AppProject の `namespaceResourceWhitelist` に必要リソースが不足
- `project.yaml` の whitelist は `ConfigMap / Service / Deployment / Ingress` のみ
- 実際には `PersistentVolumeClaim` を各サイトで使用している
- `project: websites` に戻した瞬間に PVC の同期がブロックされる
- 修正: whitelist に以下を追加
  ```yaml
  - group: ""
    kind: PersistentVolumeClaim
  ```
  ※ Namespace は cluster-scoped なので `clusterResourceWhitelist` 側に入れる必要がある

### 7. Namespace リソースと `CreateNamespace=true` の二重管理
- 各サイトで `namespace.yaml` を明示作成、かつ ApplicationSet `syncOptions: CreateNamespace=true`
- Argo CD の destination namespace は `web-{{path.basename}}` だが、`namespace.yaml` の Namespace 自体は cluster-scoped で、その namespace に属さない
- AppProject でクラスタスコープの Namespace を許可していないと同期エラー
- 修正案: `namespace.yaml` を削除し `CreateNamespace=true` に任せる、もしくは `clusterResourceWhitelist` に Namespace を追加

---

## 🟡 Medium（将来的に破綻する / 警告が出る）

### 8. Ingress の `kubernetes.io/ingress.class` annotation は deprecated
- 対象: 全サイトの `ingress.yaml`
- `ingressClassName: public` を spec に書いているので、annotation 側の `kubernetes.io/ingress.class: "public"` は不要
- 古い k8s では両方必要だったが、v1.22+ では spec 側のみでよい。annotation は削除推奨

### 9. `rielu/configmap.yaml` が 949KB（ConfigMap の 1MiB 上限に近接）
- ConfigMap/Secret は etcd に保存され **1 MiB (1,048,576 byte) が上限**
- 現在の rielu は ~971,957 byte で残り約 7% 未満
- コンテンツを少し追加した瞬間に `request entity too large` で apply が失敗する
- 修正案: 静的サイトは ConfigMap に押し込まず、ビルド済みイメージ (nginx カスタム) か OCI アーティファクト、あるいは Git Sync に置き換える

### 10. `k8s/platform/ingress-nginx/kustomization.yaml` が空
- `resources: []` のみ。README では `microk8s enable ingress` で addon を有効化しているので**このディレクトリは不要**
- 残すと「何かをインストールするはずのディレクトリ」に見え、混乱の元。削除するのが望ましい

---

## 🟢 Low（動作に直接影響しないが要確認）

### 11. `ingressClassName: public`
- microk8s ingress addon が作る IngressClass 名は `public` で正しい
- ただし microk8s の addon が有効化されていない環境では一切ルーティングされない
- README の手順 (`microk8s enable dns ingress`) を必ず先に実行すること

### 12. `apps.yaml` の `path` テンプレート
- `path: '{{path}}'` はコメントに「`{{path.path}}` から変更」とあるが、`ApplicationSet` の git directory generator では **`{{path.path}}` が正式**（`{{path}}` はレガシー goTemplate 無効時のみ）
- `goTemplate: true` を設定していないので現状は動くが、`goTemplate` を有効化した瞬間に壊れる

---

## 推奨修正順（最短で動かすための順序）

1. 各サイトの `kustomization.yaml` に `configmap.yaml` を追加 (#1)
2. Deployment から initContainer / PVC を外し ConfigMap 直マウントに変更 (#3)
3. あわせて `pvc.yaml` を削除、`replicas: 1` でなくなる (#2 も解消)
4. ConfigMap 名を `index-html` にリネーム (#4)
5. Argo CD は `project: default` のまま暫定運用、あとで `websites` プロジェクト側の whitelist を整備 (#5, #6, #7)
6. `ingress.yaml` の古い annotation を削除 (#8)
7. 大きすぎる ConfigMap は中期的に nginx カスタムイメージに移行 (#9)

---

## 参考: 想定される `kubectl describe pod` の症状

| 症状                                                 | 原因         |
|------------------------------------------------------|--------------|
| `configmap "index.html" not found`                   | #1           |
| `Multi-Attach error for volume "pvc-..."`            | #2           |
| ConfigMap を更新したのに画面が変わらない             | #3           |
| `ApplicationSet` が `OutOfSync` のまま               | #5, #6, #7   |
| `Ingress` が 404 / `default backend - 404`           | #11 (addon 未有効) |
