# トップページ デザイン案（モックアップ）

森下工務店 新ホームページのトップページを、静的な HTML / CSS / JavaScript で作ったデザイン案です。
**画像・動画・文章・数値はすべて仮**です。グレーの色面は「ここに写真が入る」という目印です。

## 完成イメージ（スクリーンショット）

- PC：[screenshots/pc-full.png](screenshots/pc-full.png)
- スマホ：[screenshots/sp-full.png](screenshots/sp-full.png)

## 見方

1. GitHub の「Code」→「Download ZIP」でダウンロードして展開する
2. `mockup/index.html` をダブルクリックしてブラウザで開く
3. スマホ表示は、ブラウザの幅を狭めるか、スマホでファイルを開くと確認できる

## 第2版（2026-12-11）：段階的に奥へ進む導線

参考サイト（JR東海建設「建築部門」）の構成分析にもとづき、**1ページ1役割・4段階で奥へ進む** 形に見直しました。分析と理由は [docs/navigation-plan.md](../docs/navigation-plan.md)。

| 階層 | ファイル | 役割 | スクリーンショット |
|---|---|---|---|
| 1 | `index.html` | トップ：代表作（ピックアップ3件）と事業の入口3つを見せ、次へ選ばせる | [PC](screenshots/pc-full.png) ／ [スマホ](screenshots/sp-full.png) |
| 2 | `service-house.html` | 事業案内（住宅）：価値を伝え、住宅のピックアップ2件・用途別の入口へ | [PC](screenshots/service-house-pc.png) |
| 3 | `works.html` | 施工実績一覧：ジャンルのタブ（ジャンルごとに別URL）で幅広さを見せる | [PC](screenshots/works-pc.png) |
| 4 | `works-detail.html` | 実績詳細（ピックアップ）：背景→設計→施工→概要表→施主の声→同ジャンルの実績 | [PC](screenshots/works-detail-pc.png) |
| — | `flow.html` | ご相談から完成まで（入口）：工事の種類（事業用の建物／住宅／改修工事）を選び、それぞれの流れへ（2026-12-12 追加） | [PC](screenshots/flow-pc.png) |

全ページの末尾に「次に読む」（3つの行き先、うち1つは相談）を置き、行き止まりを作りません。

### トップページの流れ（第2版）

| 順 | セクション | 役割 | HPの目的との対応 |
|---|---|---|---|
| ① | 映像＋メッセージ（右下にピックアップ実績へのリンク） | 第一印象と、代表作への1クリック | ①ブランド力 |
| ② | お知らせ（最新3件） | 「動いている会社」だと伝える | ①・④ |
| ③ | 私たちについて | 想いと体制（設計＋施工）を伝える | ①ブランド力 |
| ④ | ピックアップ実績（2件：おやさい富士宮工場新築工事／藤枝市民大洲温水プール外部防水改修工事） | 大きな写真と物語の一文で代表作を見せる | ①ポートフォリオ |
| ⑤ | 事業案内（3つの入口） | 「事業を見る」「この分野の実績を見る」の2方向へ | ②問い合わせ |
| ⑥ | 数字で見る森下工務店 | 信用の裏付け | ①・② |
| ⑦ | 採用情報 | 応募を後押し | ⑤リクルート |
| ⑧ | お問い合わせ | メール／電話／見学会予約 | ②問い合わせ |
| — | フッター | 関係者向けページ（ログイン制）の入口、Instagramへのリンク | ③・④ |

第1版にあった「施工実績の絞り込みギャラリー」と「Instagram 6枚」はトップから外しました（実績は施工実績一覧へ、Instagramはフッターのリンクのみ）。施工実績のジャンルは オフィス・企業施設／公共施設／工場・倉庫／住宅／店舗 の5つです（2026-12-12 決定）。

## デザインの考え方

- **色**：生成り（背景）・墨（文字）・木の色（アクセント）・深緑（ボタン）の4色に絞り、建築写真を主役にする。色は `css/style.css` 冒頭の `:root` で一括変更できる。
- **文字**：見出しは明朝（Noto Serif JP）、本文はゴシック（Noto Sans JP）。
- **動き**：スクロールに合わせて要素がふわっと現れ、次のセクションへ自然に目線を送る。端末で「視差効果を減らす」設定をしている人には動きを止める。

## 本番化で差し替えるもの（素材準備リスト）

- [ ] ファーストビュー動画：mp4、無音、15〜30秒程度（ドローン空撮・現場・竣工シーン）＋代わりに表示する静止画1枚
- [ ] 施工実績写真：各ジャンル最低3件、1件につき外観・内観の横長写真
- [ ] 代表または職人の写真（縦長）、社員の集合写真・働く姿
- [ ] 数値の実数（創業年数・累計棟数・一級建築士数・職人数）
- [ ] 会社情報（住所・電話・建設業許可番号・建築士事務所登録番号）
- [ ] キャッチコピーの確定（案：「この街に、長く愛される建築を。」）

この構成は特定のテーマに依存しません。有料テーマを選んだ後、同じ順番でブロックを組めば再現できます。

## 根拠資料

- 導線の考え方（参考サイト分析・段階的開示・SWELLでの再現手順）：[docs/navigation-plan.md](../docs/navigation-plan.md) 第9章

- 自動再生する動画は無音（muted）が条件：Chrome の自動再生ポリシー https://developer.chrome.com/blog/autoplay
- 動画の属性（autoplay / muted / loop / playsinline / poster）：MDN `<video>` https://developer.mozilla.org/ja/docs/Web/HTML/Element/video
- 動きを減らす設定への配慮：MDN `prefers-reduced-motion` https://developer.mozilla.org/ja/docs/Web/CSS/@media/prefers-reduced-motion
- 動きの基準（WCAG 2.2 達成基準 2.3.3）：https://www.w3.org/WAI/WCAG22/Understanding/animation-from-interactions.html
- スクロール表示の仕組み：MDN Intersection Observer API https://developer.mozilla.org/ja/docs/Web/API/Intersection_Observer_API
- フォント：Google Fonts Noto Sans JP https://fonts.google.com/noto/specimen/Noto+Sans+JP ／ Noto Serif JP https://fonts.google.com/noto/specimen/Noto+Serif+JP
