# ブランチ管理

## リリースブランチ型

```
main                     ← 常にリリース済み(RubyGemsに公開済み)の状態
  └─ release/vx.x.x       ← マイルストーン用の一時的な作業ブランチ
       ├─ release/vx.x.x/issue/nnnn-fix-xxx     ← issue対応ブランチ
       ├─ release/vx.x.x/issue/nnnn-add-yyy
       └─ release/vx.x.x/issue/nnnn-refactor-zzz
  └─ hotfix/vx.x.x       ← Hotfix用の一時的な作業ブランチ
       ├─ hotfix/vx.x.x/issue/nnnn-fix-xxx     ← issue対応ブランチ
       ├─ hotfix/vx.x.x/issue/nnnn-add-yyy
       └─ hotfix/vx.x.x/issue/nnnn-refactor-zzz
```