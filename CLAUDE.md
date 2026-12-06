# シロカ おうちシェフ BLENDER レシピ帳 — 引き継ぎ書

siroca［ヒーター機能付きブレンダー おうちシェフ BLENDER SM-S151］用のレシピ帳 Web アプリ。単一 HTML。

- **公開先**：https://konkora780-ux.github.io/recolte-cooking-pot/
- **リポジトリ**：https://github.com/konkora780-ux/recolte-cooking-pot （main / public）
  （※ 旧レコルト版からシロカ おうちシェフ BLENDER SM-S151 用に上書き作り変え）

## 機種の仕様（SM-S151）

ユーザーの実機は **シロカ おうちシェフ BLENDER（SM-S151・定格容量800ml）**。

- 12種類のオートメニューを搭載：`1.フローズンスムージー` / `2.スムージー` / `3.ホットスムージー` / `4.豆乳` / `5.スープ` / `6.ソース` / `7.おかゆ` / `8.薬膳` / `9.野菜ペースト` / `10.ヨーグルト` / `11.こうじ` / `12.温めなおし`（＋`マニュアル`）
- メニューによっては「ふつう」「もっと（よりなめらか・濃厚）」を選択可能
- 材料は **液体 → やわらかいもの → かたいもの・肉魚 → 氷** の順に入れる（8枚刃でしっかりかくはんするため）
- お手入れはぬるま湯＋中性洗剤数滴で【クリーニング（高温洗浄）】または【マニュアル洗浄】

## データ

- 保存：localStorage キー `siroca-blender-recipes-v1`
  ／お手本投入フラグ `siroca-blender-seeded-v1`（**お手本を入れかえたらこの番号を上げる**）
- 写真は 1枚1キーで別保存 `siroca-blender-photo-<id>`
- お手本レシピ **36件**（シロカ公式サイト `siroca.co.jp` の SM-S151 用公式レシピが出典）。`link` に公式ページURLを持つ

## ビルドと公開

`index.html` を直接編集してよい（単一ファイル）。
確認は `python3 -m http.server` 経由で行い、`git push` すると GitHub Pages が数分で更新される。
