# 3d-scroll-website スキル

スクロールに同期して連番画像（動画のコマ）を1枚ずつ表示する、Apple製品ページ風の
「スクロール連動 画像シーケンス」LPを作るためのClaudeスキルです。
動画 → JPG連番 → スクロールLP、という流れを再現します。

## 同梱物
- `SKILL.md` … スキル本体（Claudeが読み込む指示）
- `USAGE.md` … 要望の出し方ガイド（速度・キャプション・フレーム数の調整など）
- `assets/scroll-sequence-template.html` … 1ファイル完結の本番用テンプレート

## インストール
このフォルダ（`3d-scroll-website`）を、次のいずれかに置きます。
- 全プロジェクト共通： `~/.claude/skills/3d-scroll-website/`
- プロジェクト単位： `<project>/.claude/skills/3d-scroll-website/`

Claude.ai で使う場合は、このフォルダをzipにしてアップロードします。

## クイックスタート
1. 4秒前後の動画を用意（AI動画でも実写でもOK）。
2. JPG連番に分解（例: ffmpeg）:
   ```
   ffmpeg -i input.mp4 -vf "fps=10,scale=1280:-2" -q:v 6 frames/%04d.jpg
   ```
3. `assets/scroll-sequence-template.html` を複製し、スクリプト冒頭の設定を合わせる:
   - `FRAME_COUNT`（枚数）/ `framePath(i)`（パスと拡張子）/ `--frames-vh`（スクロール量）
4. `frames/` を同じ階層に置き、ローカルで確認:
   ```
   python3 -m http.server 8799   # または npx serve
   ```
5. デプロイ：`index.html` と `frames/` を公開ディレクトリにアップ。記事には `<iframe>` で埋め込み可。

Claudeを使う場合は、上記を自分でやらず「この動画でスクロールLPを作って」と頼めば、
スキルの手順に沿って生成してくれます（詳しくは USAGE.md）。

## 特徴・品質
- 全フレームをプリロードしてから開始（カクつき防止）
- canvas に cover フィット描画、`requestAnimationFrame` で滑らかに
- `prefers-reduced-motion` で先頭フレーム静止（アクセシビリティ配慮）
- 画像が一部欠けても継続

## ライセンス / 注意
- このスキル自体は自由に利用・改変可。
- 素材（画像・動画）の権利は各提供元の規約に従ってください（AI生成物の商用利用条件に注意）。
- デモ用の実映像は同梱していません（各自で用意してください）。
