# ルートの npm 再監査（Issue 233）

2026-12-30 に [#205 の残件](npm-audit-205.md#残存した勧告) を再確認した。高の勧告は **17件から12件** に減った。残る高のうち、記事や画像を処理する経路はビルド時に入力を受け取るため優先する。**全残件を 2027-01-12 までに再確認する**。前回の期限を維持し、親の更新時や外部入力の追加時は前倒しする。

## 前回との差分

macOS arm64、Node.js 24.21.0、npm 11.19.0。ルートで `npm audit --json` と `npm audit --omit=dev --json` を実行した。いずれも指摘ありで終了コード1。記事生成側は対象外。

| 状態 | 全体（重大 / 高 / 中 / 低） | 開発除外（同順） | 勧告 ID 数（全体 / 開発除外） |
| --- | --- | --- | --- |
| #205 マージ後の再監査（103fe5d） | 82（0 / 43 / 24 / 15） | 61（0 / 34 / 21 / 6） | 38 / 37 |
| 今回の更新後 | 75（0 / 39 / 24 / 12） | 54（0 / 30 / 21 / 3） | 31 / 30 |

更新前は前回と件数・全38 ID が一致した。更新で高5、中1、低1の勧告を解消し、追加はない。開発除外で外れる勧告は parse5 のみ。プラグイン経由で Gatsby が残る。

高43件の内訳は勧告対象11パッケージと親32件。更新後は8と31。全重大度では14と61。前回の[親依存表](npm-audit-205.md#親依存への波及)から @ardatan/relay-compiler、external-editor、inquirer、yurnalist が外れた。plugin-helpers と relay-operation-optimizer の原因は @graphql-tools/utils、gatsby-cli は gatsby-core-utils のみとなった。他の親も原因の勧告と同じ対策・期限を適用する。

## 解消した7勧告

Relay のコレクション操作、GraphQL 型生成の補助処理、対話エディターの一時ファイル作成で使う依存を更新した。各親の指定（順に `~3.7.6`、`~4.17.0`、`^0.0.33`）を超えるため、親を限定した overrides を使った。lodash はルートの版を共有する。親が修正版を許容したら上書きを外して再監査する。

| 依存経路の例 | 対象版 | 修正版 | 勧告 |
| --- | --- | --- | --- |
| gatsby → @graphql-codegen/typescript → @graphql-codegen/visitor-plugin-common → @graphql-tools/relay-operation-optimizer → @ardatan/relay-compiler → immutable@3.7.6 | 3.7.6 | 3.8.4 | 高 [GHSA-wf6x-7x77-mvgw](https://github.com/advisories/GHSA-wf6x-7x77-mvgw)、高 [GHSA-xvcm-6775-5m9r](https://github.com/advisories/GHSA-xvcm-6775-5m9r)、高 [GHSA-v56q-mh7h-f735](https://github.com/advisories/GHSA-v56q-mh7h-f735) |
| gatsby → @graphql-codegen/plugin-helpers → lodash@4.17.23 | 4.17.23 | 4.18.1 | 高 [GHSA-r5fr-rjxr-66jc](https://github.com/advisories/GHSA-r5fr-rjxr-66jc)、中 [GHSA-f23m-r3pf-42rh](https://github.com/advisories/GHSA-f23m-r3pf-42rh) |
| gatsby → gatsby-cli → yurnalist → inquirer → external-editor → tmp@0.0.33 | 0.0.33 | 0.2.7 | 低 [GHSA-52f5-9888-hmc6](https://github.com/advisories/GHSA-52f5-9888-hmc6)、高 [GHSA-ph9p-34f9-6g65](https://github.com/advisories/GHSA-ph9p-34f9-6g65) |

## 残る31勧告と対応

以下はすべて更新保留。修正版は npm レジストリの公開済み安定版から、同じ行の全勧告の影響範囲を外れる版を選んだ。親との互換性は別途確認が必要。次回も両監査で `vulnerabilities[].via` のオブジェクトの URL を重複排除し、ロックの該当版と照合する。

### 高を含む経路

| 依存経路の例 | 対象版 | 修正版 | 勧告 |
| --- | --- | --- | --- |
| gatsby-plugin-manifest → sharp@0.32.6 | 0.32.6 | 0.35.5 | 高 [GHSA-f88m-g3jw-g9cj](https://github.com/advisories/GHSA-f88m-g3jw-g9cj)、高 [GHSA-rgj7-g3m4-5g8c](https://github.com/advisories/GHSA-rgj7-g3m4-5g8c)、高 [GHSA-wq5f-xc86-pv6w](https://github.com/advisories/GHSA-wq5f-xc86-pv6w) |
| gatsby → query-string → decode-uri-component@0.2.2 | 0.2.2 | 0.5.1 | 中 [GHSA-vcc3-ghjq-m6fr](https://github.com/advisories/GHSA-vcc3-ghjq-m6fr)、高 [GHSA-qr28-fpjm-wq7f](https://github.com/advisories/GHSA-qr28-fpjm-wq7f) |
| gatsby-remark-copy-linked-files → cheerio → domutils@3.2.2 | 3.2.2, 2.8.0 | 4.1.0 | 高 [GHSA-42h4-gpjh-8xhf](https://github.com/advisories/GHSA-42h4-gpjh-8xhf)、中 [GHSA-qx47-vpjg-465w](https://github.com/advisories/GHSA-qx47-vpjg-465w)、中 [GHSA-f3vc-4w2g-4762](https://github.com/advisories/GHSA-f3vc-4w2g-4762)、中 [GHSA-5pwf-qwq7-cwxj](https://github.com/advisories/GHSA-5pwf-qwq7-cwxj)、中 [GHSA-pvqx-4ghw-x6gp](https://github.com/advisories/GHSA-pvqx-4ghw-x6gp)、高 [GHSA-67qx-9g9r-35qr](https://github.com/advisories/GHSA-67qx-9g9r-35qr) |
| gatsby-remark-copy-linked-files → cheerio → parse5@7.3.0 | 7.3.0 | 8.1.1 | 高 [GHSA-wp8c-jm64-5g84](https://github.com/advisories/GHSA-wp8c-jm64-5g84) |
| gatsby-plugin-sass → resolve-url-loader → postcss@7.0.36 | 7.0.36 | 8.5.23 | 中 [GHSA-7fh5-64p2-3v2j](https://github.com/advisories/GHSA-7fh5-64p2-3v2j)、中 [GHSA-qx2v-qp2m-jg93](https://github.com/advisories/GHSA-qx2v-qp2m-jg93)、高 [GHSA-6g55-p6wh-862q](https://github.com/advisories/GHSA-6g55-p6wh-862q)、中 [GHSA-fxqj-rqcc-2cmp](https://github.com/advisories/GHSA-fxqj-rqcc-2cmp)、高 [GHSA-r28c-9q8g-f849](https://github.com/advisories/GHSA-r28c-9q8g-f849) |
| gatsby → css-minimizer-webpack-plugin → serialize-javascript@5.0.1 | 5.0.1 | 7.1.3 | 高 [GHSA-5c6j-r48x-rmvq](https://github.com/advisories/GHSA-5c6j-r48x-rmvq)、中 [GHSA-qj8w-gfj5-8c6v](https://github.com/advisories/GHSA-qj8w-gfj5-8c6v)、低 [GHSA-m5mm-p8h7-m29v](https://github.com/advisories/GHSA-m5mm-p8h7-m29v) |
| gatsby → @graphql-codegen/core → @graphql-tools/utils@9.2.1 | 8.13.1, 9.2.1 | 12.0.1 | 高 [GHSA-7mx3-vvmw-hjmv](https://github.com/advisories/GHSA-7mx3-vvmw-hjmv) |
| gatsby → webpack-dev-middleware@5.3.4 | 5.3.4 | 7.4.6 | 高 [GHSA-g84c-rxfj-3j2c](https://github.com/advisories/GHSA-g84c-rxfj-3j2c) |

- **sharp** は記事画像と manifest のロゴ変換に使う。Gatsby 系4パッケージが ^0.32.6 を要求する。libvips、libheif、librsvg の問題はサイズ制限だけでは防げない。出所・形式・寸法を確認できない画像は変換せず、次回は Linux でも 0.35 系の変換を検証する。
- **decode-uri-component** は remark-images の `parseUrl` と開発用404画面などで使う。query-string と source-map-resolve が ^0.2.0 を要求する。長い不正なパーセント符号列による処理時間の増大を抑えるため、記事の画像 URL とマップ参照を確認し、開発画面を公開しない。
- **domutils、parse5** は remark-images と copy-linked-files が記事内 HTML を Cheerio に渡す経路にある。domutils は 2・3 系、parse5 は 7 系に制約される。深い・幅広い DOM、異常な文字列を含む未確認の HTML をビルドしない。ツリー走査や文字解析の負荷を減らせるが、目視では検出しきれない。サイトから getFeed の直接利用は確認できなかった。
- **postcss** は Sass の resolve-url-loader が 7.0.36 固定。CSS の解析・出力に加え、マップの自動読込でビルド環境のファイルが露出し得る。CSS と sourceMappingURL の参照先を確認し、未信頼の変更に秘密情報を渡さない。ローダー更新時に相対 URL とマップ出力を確認する。
- **serialize-javascript** は CSS 圧縮ワーカーにオプションを渡す。css-minimizer-webpack-plugin が ^5.0.1 を要求する。設定や関数をリポジトリ管理に限定し、外部のオブジェクトを渡さない。確認した用途はワーカー用で、HTML への直接挿入は確認していない。
- **@graphql-tools/utils** は `graphqlTypegen: true` の型生成系。Code Generator などが 8・9 系を要求する。スキーマ、クエリ、設定の変更をレビューし、外部から任意のオブジェクトを取り込まない。問題の mergeDeep に未信頼のキーが届くかは未確認。
- **webpack-dev-middleware** は Gatsby の開発サーバーが ^5.3.4 を要求する。既定の publicPath は末尾が / で勧告の条件から外れる。GATSBY_WEBPACK_PUBLICPATH で末尾の / を外さない。待受制限は別端末からの接続を減らすが、同一端末からのリクエストは届く。

### 中・低のみの経路

| 依存経路の例 | 対象版 | 修正版 | 勧告 |
| --- | --- | --- | --- |
| gatsby → gatsby-parcel-config → @parcel/reporter-dev-server@2.8.3 | 2.8.3 | 2.16.4 | 中 [GHSA-qm9p-f9j5-w83w](https://github.com/advisories/GHSA-qm9p-f9j5-w83w) |
| gatsby → node-html-parser → css-select → css-what@6.2.2 | 6.2.2 | 8.1.0 | 中 [GHSA-4x64-245j-54h4](https://github.com/advisories/GHSA-4x64-245j-54h4)、中 [GHSA-2xp8-p559-r942](https://github.com/advisories/GHSA-2xp8-p559-r942)、中 [GHSA-9j36-46c5-8qff](https://github.com/advisories/GHSA-9j36-46c5-8qff) |
| gatsby-source-filesystem → file-type@16.5.4 | 16.5.4 | 21.3.1 | 中 [GHSA-5v7r-6r5c-r473](https://github.com/advisories/GHSA-5v7r-6r5c-r473) |
| gatsby → uuid@8.3.2 | 8.3.2 | 11.1.1 | 中 [GHSA-w5hq-g745-h8pq](https://github.com/advisories/GHSA-w5hq-g745-h8pq) |
| gatsby → cookie@0.5.0 | 0.5.0 | 0.7.0 | 低 [GHSA-pxg6-pf52-xh8x](https://github.com/advisories/GHSA-pxg6-pf52-xh8x) |
| gatsby → webpack@5.98.0 | 5.98.0 | 5.104.1 | 低 [GHSA-8fgc-7cc6-rx7x](https://github.com/advisories/GHSA-8fgc-7cc6-rx7x)、低 [GHSA-38r7-794h-5758](https://github.com/advisories/GHSA-38r7-794h-5758) |

- **@parcel/reporter-dev-server** は Gatsby の Parcel 設定で 2.8.3 固定。開発サーバーを転送・公開しない。ループバックでもブラウザー経由の Origin 検証の問題は残る。
- **css-what** は HTML・SVG 処理の css-select が 6 系を要求する。固定のセレクターを使い、記事から任意のセレクターを解析・再出力しない。深いネストと構文の混入を避ける。
- **file-type** はファイル判別用で ^16.5.4。バッファからのノード作成で使われる。設定上の入力は src/contents と src/assets/images。破損 ASF による停止を避けるため、未確認のバイナリを入れない。ディレクトリ指定だけでは形式を制限できない。
- **uuid** は Gatsby が ^8.3.2 を要求する。サイトコードから v3/v5/v6 に出力バッファを渡す箇所は見つからず、今後も外部指定を許さない。
- **cookie** は Gatsby が ^0.5.0 を要求する。Functions の middleware で確認したのは parse。サイト独自の Cookie 名・パス・ドメインの外部指定を避ける。静的配信ではこの middleware は動かない。
- **webpack** は Gatsby が ~5.98.0 に制限する。両勧告の条件となる buildHttp はサイトで有効化していない。URL 許可リストに頼らず無効を維持する。

## 公開範囲と検証

Netlify は `npm run build` の public/ を配信する。直下の JS ソースマップ19件の sources を更新前の17パッケージ名と照合し、一致したのは更新済みのルート lodash だけだった。マップ外のコードや、ビルド中の情報が成果物に混入する可能性は除外できない。入力レビューや CI の秘密情報分離は運用上の対策で、ホスティング側の設定は未確認。

- `npm ci --no-audit --offline` で1,625パッケージを導入。`npm ls tmp lodash immutable --all` と external-editor の一時ファイル作成・読み取り・削除を確認した。
- `npm run build` で静的 HTML 392/392 件を生成。Prism、Moment、プロフィールの CSS Modules などの既存警告が残る。
- `npm run serve` で /blog/ 以下のトップ、about/、en/about/、categories/engineering/、tags/javascript/、2021/04/16/renewal-blog/ の HTTP 200、タイトル、ページデータのパスを確認した。
- `npm run develop` で型生成とトップの応答を確認した。lsof で develop は 127.0.0.1:8000、serve は 127.0.0.1:9000 の待受を確認した。公開環境とブラウザー操作は未確認。
