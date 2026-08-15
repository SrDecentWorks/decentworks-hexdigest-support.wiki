# ブランチ管理

## リリースブランチ型

```
main                     ← 常にリリース済み(RubyGemsに公開済み)の状態
  └─ release/v1.3.0       ← マイルストーン用の一時的な作業ブランチ
       ├─ issue/123-fix-xxx     ← issue対応ブランチ
       ├─ issue/124-add-yyy
       └─ issue/125-refactor-zzz
```