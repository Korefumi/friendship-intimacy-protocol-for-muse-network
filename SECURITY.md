# Security Policy

## 報告について

脆弱性、悪用の手口、原則を弱める改変版の発見は、このファイルに記載の
窓口（リポジトリの Security Advisory、またはメンテナの連絡先）へ
報告してください。

**報告に含めてはいけないもの：**
- 実際の利用者の回答内容、開示内容、スクリーンショット
- 特定の利用者を識別できる情報

報告は、手口の再現手順と影響範囲のみで構成してください。
実データが必要な場合は、合成データで代替してください。

## 対応方針

- 原則（PRINCIPLES.md）に関わる問題は最優先で扱います
- 侵害された版や鍵が判明した場合は revocations.json に登録し、
  正本クライアントの握手で自動拒否されるようにします
- 修正は署名付きタグとしてリリースし、変更内容を CHANGELOG に記録します
- 項目の意味が変わる修正はメジャーバージョンとし、利用者の再同意なしに
  配信しません

## 検証窓口について

本プロトコルは、開示画面の画像や記録の真偽を検証する窓口・APIを
持ちません。「この記録は本物か」という問い合わせには対応しません。
これは不備ではなく、仕様（SPEC.md 第9項）です。
本プロトコルは同意の記録を発行しません。

## リリース署名の検証

本リポジトリのリリースは SSH 署名付き Git タグとして配布されます（仕様・テンプレート配布物の真正性検証用であり、利用者の回答データへの署名ではありません）。

- 公開鍵ファイル：`release-signing-key.pub`
- フィンガープリント：`SHA256:mlF4MIdu8LSPSvwHnopwNNF/HVdMD9CqL/ttUxsMX9g`

検証手順：

```sh
# 1. 公開鍵のフィンガープリントを確認（上記および manifest.json と照合）
ssh-keygen -lf release-signing-key.pub

# 2. Git タグの署名を検証
printf "* %s\n" "$(cat release-signing-key.pub)" > .git/allowed_signers
git config gpg.ssh.allowedSignersFile .git/allowed_signers
git tag -v v1.3.0
```
