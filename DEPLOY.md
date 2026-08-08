# DEPLOY

- 正本: GitHub リモート。ローカル `~/projects/cloverfit-insight` は作業コピー。
- ホスティング: Vercel（静的／framework 指定なし）
- 本番URL: production alias を正本とする（per-deploy URL は使わない）

## 更新手順
```bash
cd ~/projects/cloverfit-insight
# index.html を編集
git add -A && git commit -m "update" && git push
```
push すると Vercel が自動で再デプロイする。

## やらないこと
- `vercel_create_project_and_deploy` の再実行（プロジェクトが増殖する）
- per-deploy URL を顧客に案内すること
