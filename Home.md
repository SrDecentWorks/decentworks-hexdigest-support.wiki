# バージョン管理

| バージョン | 表記 | 備考 |
| - | :-: | - |
| メジャー | X.0.0 | 互換性のない大きな変更や仕様変更をしたとき |
| マイナー | 0.X.0 | 互換性を保ったまま機能を追加したとき |
| パッチ | 0.0.X | 互換性を保ったまま不具合（バグ）を修正したとき |

# ブランチ管理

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

# gem

## gem_push_key

```bash
export GEM_HOST_API_KEY=【gem_push_key】
```

## ビルド

```bash
gem build decentworks-hexdigest-support.gemsp
```

## 動作確認

```bash
bundle exec bin/console
```

```ruby
gem "decentworks-hexdigest-support", path: "~/Documents/rubymine/decentworks-hexdigest-support"
```

## 公開

```bash
gem push decentworks-hexdigest-support-x.x.x.gem
```

- 確認コード（MFA）が必要
