# ルートの npm 監査（Issue 205）

2026-12-30 の[再監査と残件の対応状況](npm-audit-233.md)を参照。以下は更新当時の記録。

2026-12-29 に macOS arm64、Node.js 24.21.0、npm 11.19.0 で確認した。[前回](dependency-verification.md) の重大2件と新たな重大1件は解消した。高43件を含む82件が残る。記事生成側は対象外。

| ロックファイル | npm ci --no-audit | 全体（重大 / 高 / 中 / 低） | 開発除外（同順） | 重複を除く勧告 ID |
| --- | ---: | --- | --- | ---: |
| 69aaefc | 1,663 | 113（3 / 66 / 28 / 16） | 89（3 / 55 / 25 / 6） | 146 |
| 更新後 | 1,634 | 82（0 / 43 / 24 / 15） | 61（0 / 34 / 21 / 6） | 38 |

ルートで `npm audit --json` と `npm audit --omit=dev --json` を実行した。いずれも残件があり終了コードは1。更新後は勧告の対象17パッケージと、それらに依存する65パッケージを数えている。開発除外でもプラグインから Gatsby が入る。Netlify の公開対象はビルド後の public/ で、監査件数からブラウザーでの到達性は判断できない。

## 更新と到達性

- cross-spawn は Windows でバッチファイルを起動する際の問題。Gatsby の ESLint、execa、react-dev-utils 等を経由する。今回の macOS ビルドでは Windows 固有の条件を満たさない。
- proxy-addr は Express が転送元 IP を信頼する設定に関係する。サイト側に trust proxy の設定はなく、静的配信時に開発サーバーは動かない。
- shell-quote の重大勧告は quote() に関するもの。react-dev-utils の launchEditor.js で確認した呼び出しは環境変数 REACT_EDITOR の parse()。こちらの高の勧告も解消した。
- Gatsby を 5.16.2 に更新した。自動修正案は css の後退で atob の重大指摘を生じたため、対象を指定して更新した。固定依存の path-to-regexp と sanitize-html は親を限定して上書きした。親が修正版を採用したら上書きを外す。未使用の gatsby-plugin-canonical-urls は削除した。canonical は src/components/head.tsx が出力する。
- ブラウザーでも使う i18next を 23.16.8 から 27.2.17 に更新した。翻訳はリポジトリ内のリソースを使う。public 直下の JS ソースマップの sources で重大3件のモジュールは見つからなかった。残存17件のうち名前が一致した lodash はルートの 4.18.1 で、対象の Code Generator 配下の版とは異なる。マップ外のコードは未確認。

## 残件の扱い

全行を **2027-01-12 まで** に再監査する。Gatsby とプラグインの更新時にも下表の経路と修正版を確認する。強制修正が提案する Gatsby 3 系などへのダウングレードは採用しない。以下は再確認までの運用上の緩和策で、入力の安全性を保証するものではない。

| 対象 | 保留理由と緩和策 |
| --- | --- |
| @graphql-tools/utils、immutable、lodash | Code Generator や Relay が旧系列を要求する。生成に使うスキーマとクエリをレビューし、外部から任意の設定を渡さない。 |
| @parcel/reporter-dev-server、webpack-dev-middleware、cookie | Parcel と Gatsby のサーバー依存で修正版が現行範囲外。develop と serve は外部公開せず、127.0.0.1 にバインドする。既定スクリプトは全インターフェースで待ち受ける。 |
| decode-uri-component、css-what、domutils、parse5 | URL・HTML 解析の親が旧 API に依存する。記事の URL、HTML、セレクターをレビューし、未確認の投稿を自動ビルドしない。 |
| file-type、sharp | ファイル判別と画像変換は親の対応とネイティブ依存の動作確認が必要。出所とサイズを確認した画像だけを使い、更新時は Linux でも変換を確認する。 |
| postcss、serialize-javascript、webpack | resolve-url-loader は PostCSS 7 固定。CSS 圧縮と Gatsby の Webpack にも版制約がある。CSS、ソースマップ、ビルド設定をレビューし、buildHttp を有効化しない。 |
| tmp、uuid | external-editor が tmp 0.0 系、Gatsby が uuid 8 系を要求する。専用の一時ディレクトリを使い、外部入力で一時パスや UUID 出力バッファを指定させない。 |

## 回帰確認

- `npm run build` で静的 HTML 392/392 件を生成した。Prism、Moment、プロフィールの CSS Modules などに警告が残る。
- `gatsby serve --prefix-paths -H 127.0.0.1` で /blog/ 以下のトップ、about/、en/about/、categories/engineering/、tags/javascript/、2021/04/16/renewal-blog/ の HTTP 200、タイトル、ページデータを確認した。参照先の JS/CSS 4件、RSS とサイトマップも取得した。公開環境とブラウザー操作は未確認。
- `node_modules/.bin/tsc` は変更前後とも既存エラー48件で出力が一致した。

以下は勧告 ID ごとに分類した結果。経路は一例で、解消表の更新後の版は同名の別経路も含む。

## 残存した勧告

| 依存経路の例（更新後） | 更新後の版（該当のみ） | 勧告 ID |
| --- | --- | --- |
| gatsby → @graphql-codegen/core → @graphql-tools/utils@9.2.1 | 8.13.1, 9.2.1 | 高 [GHSA-7mx3-vvmw-hjmv](https://github.com/advisories/GHSA-7mx3-vvmw-hjmv) |
| gatsby → gatsby-parcel-config → @parcel/reporter-dev-server@2.8.3 | 2.8.3 | 中 [GHSA-qm9p-f9j5-w83w](https://github.com/advisories/GHSA-qm9p-f9j5-w83w) |
| gatsby → cookie@0.5.0 | 0.5.0 | 低 [GHSA-pxg6-pf52-xh8x](https://github.com/advisories/GHSA-pxg6-pf52-xh8x) |
| gatsby → node-html-parser → css-select → css-what@6.2.2 | 6.2.2 | 中 [GHSA-4x64-245j-54h4](https://github.com/advisories/GHSA-4x64-245j-54h4)、中 [GHSA-2xp8-p559-r942](https://github.com/advisories/GHSA-2xp8-p559-r942)、中 [GHSA-9j36-46c5-8qff](https://github.com/advisories/GHSA-9j36-46c5-8qff) |
| gatsby → query-string → decode-uri-component@0.2.2 | 0.2.2 | 中 [GHSA-vcc3-ghjq-m6fr](https://github.com/advisories/GHSA-vcc3-ghjq-m6fr)、高 [GHSA-qr28-fpjm-wq7f](https://github.com/advisories/GHSA-qr28-fpjm-wq7f) |
| gatsby-remark-copy-linked-files → cheerio → domutils@3.2.2 | 3.2.2, 2.8.0 | 高 [GHSA-42h4-gpjh-8xhf](https://github.com/advisories/GHSA-42h4-gpjh-8xhf)、中 [GHSA-qx47-vpjg-465w](https://github.com/advisories/GHSA-qx47-vpjg-465w)、中 [GHSA-f3vc-4w2g-4762](https://github.com/advisories/GHSA-f3vc-4w2g-4762)、中 [GHSA-5pwf-qwq7-cwxj](https://github.com/advisories/GHSA-5pwf-qwq7-cwxj)、中 [GHSA-pvqx-4ghw-x6gp](https://github.com/advisories/GHSA-pvqx-4ghw-x6gp)、高 [GHSA-67qx-9g9r-35qr](https://github.com/advisories/GHSA-67qx-9g9r-35qr) |
| gatsby-source-filesystem → file-type@16.5.4 | 16.5.4 | 中 [GHSA-5v7r-6r5c-r473](https://github.com/advisories/GHSA-5v7r-6r5c-r473) |
| gatsby → @graphql-codegen/typescript → @graphql-codegen/visitor-plugin-common → @graphql-tools/relay-operation-optimizer → @ardatan/relay-compiler → immutable@3.7.6 | 3.7.6 | 高 [GHSA-wf6x-7x77-mvgw](https://github.com/advisories/GHSA-wf6x-7x77-mvgw)、高 [GHSA-xvcm-6775-5m9r](https://github.com/advisories/GHSA-xvcm-6775-5m9r)、高 [GHSA-v56q-mh7h-f735](https://github.com/advisories/GHSA-v56q-mh7h-f735) |
| gatsby → @graphql-codegen/plugin-helpers → lodash@4.17.23 | 4.17.23 | 高 [GHSA-r5fr-rjxr-66jc](https://github.com/advisories/GHSA-r5fr-rjxr-66jc)、中 [GHSA-f23m-r3pf-42rh](https://github.com/advisories/GHSA-f23m-r3pf-42rh) |
| gatsby-remark-copy-linked-files → cheerio → parse5@7.3.0 | 7.3.0 | 高 [GHSA-wp8c-jm64-5g84](https://github.com/advisories/GHSA-wp8c-jm64-5g84) |
| gatsby-plugin-sass → resolve-url-loader → postcss@7.0.36 | 7.0.36 | 中 [GHSA-7fh5-64p2-3v2j](https://github.com/advisories/GHSA-7fh5-64p2-3v2j)、中 [GHSA-qx2v-qp2m-jg93](https://github.com/advisories/GHSA-qx2v-qp2m-jg93)、高 [GHSA-6g55-p6wh-862q](https://github.com/advisories/GHSA-6g55-p6wh-862q)、中 [GHSA-fxqj-rqcc-2cmp](https://github.com/advisories/GHSA-fxqj-rqcc-2cmp)、高 [GHSA-r28c-9q8g-f849](https://github.com/advisories/GHSA-r28c-9q8g-f849) |
| gatsby → css-minimizer-webpack-plugin → serialize-javascript@5.0.1 | 5.0.1 | 高 [GHSA-5c6j-r48x-rmvq](https://github.com/advisories/GHSA-5c6j-r48x-rmvq)、中 [GHSA-qj8w-gfj5-8c6v](https://github.com/advisories/GHSA-qj8w-gfj5-8c6v)、低 [GHSA-m5mm-p8h7-m29v](https://github.com/advisories/GHSA-m5mm-p8h7-m29v) |
| gatsby-plugin-manifest → sharp@0.32.6 | 0.32.6 | 高 [GHSA-f88m-g3jw-g9cj](https://github.com/advisories/GHSA-f88m-g3jw-g9cj)、高 [GHSA-rgj7-g3m4-5g8c](https://github.com/advisories/GHSA-rgj7-g3m4-5g8c)、高 [GHSA-wq5f-xc86-pv6w](https://github.com/advisories/GHSA-wq5f-xc86-pv6w) |
| gatsby → gatsby-cli → yurnalist → inquirer → external-editor → tmp@0.0.33 | 0.0.33 | 低 [GHSA-52f5-9888-hmc6](https://github.com/advisories/GHSA-52f5-9888-hmc6)、高 [GHSA-ph9p-34f9-6g65](https://github.com/advisories/GHSA-ph9p-34f9-6g65) |
| gatsby → uuid@8.3.2 | 8.3.2 | 中 [GHSA-w5hq-g745-h8pq](https://github.com/advisories/GHSA-w5hq-g745-h8pq) |
| gatsby → webpack@5.98.0 | 5.98.0 | 低 [GHSA-8fgc-7cc6-rx7x](https://github.com/advisories/GHSA-8fgc-7cc6-rx7x)、低 [GHSA-38r7-794h-5758](https://github.com/advisories/GHSA-38r7-794h-5758) |
| gatsby → webpack-dev-middleware@5.3.4 | 5.3.4 | 高 [GHSA-g84c-rxfj-3j2c](https://github.com/advisories/GHSA-g84c-rxfj-3j2c) |

## 解消した勧告

| 依存経路の例（更新前） | 更新後の版 | 勧告 ID |
| --- | --- | --- |
| gatsby → axios@1.17.0 | 1.23.0 | 中 [GHSA-xj6q-8x83-jv6g](https://github.com/advisories/GHSA-xj6q-8x83-jv6g)、中 [GHSA-mmx7-hfxf-jppx](https://github.com/advisories/GHSA-mmx7-hfxf-jppx)、中 [GHSA-pmv8-rq9r-6j72](https://github.com/advisories/GHSA-pmv8-rq9r-6j72)、中 [GHSA-mwf2-3pr3-8698](https://github.com/advisories/GHSA-mwf2-3pr3-8698)、高 [GHSA-gcfj-64vw-6mp9](https://github.com/advisories/GHSA-gcfj-64vw-6mp9)、中 [GHSA-7q8q-rj6j-mhjq](https://github.com/advisories/GHSA-7q8q-rj6j-mhjq)、中 [GHSA-jqh4-m9w3-8hp9](https://github.com/advisories/GHSA-jqh4-m9w3-8hp9)、中 [GHSA-f4gw-2p7v-4548](https://github.com/advisories/GHSA-f4gw-2p7v-4548)、中 [GHSA-42h9-826w-cgv3](https://github.com/advisories/GHSA-42h9-826w-cgv3)、中 [GHSA-hcpx-6fm6-wx23](https://github.com/advisories/GHSA-hcpx-6fm6-wx23)、中 [GHSA-vh66-26gq-q6x8](https://github.com/advisories/GHSA-vh66-26gq-q6x8)、中 [GHSA-9fr6-4gfg-395g](https://github.com/advisories/GHSA-9fr6-4gfg-395g)、高 [GHSA-c29m-xwm3-cm6r](https://github.com/advisories/GHSA-c29m-xwm3-cm6r)、高 [GHSA-mghh-pgcx-3jjj](https://github.com/advisories/GHSA-mghh-pgcx-3jjj)、高 [GHSA-x97p-jq2g-jp4f](https://github.com/advisories/GHSA-x97p-jq2g-jp4f)、高 [GHSA-3pq3-5fj3-cg6v](https://github.com/advisories/GHSA-3pq3-5fj3-cg6v)、高 [GHSA-542g-h47m-68v8](https://github.com/advisories/GHSA-542g-h47m-68v8)、中 [GHSA-j8rh-479h-cp32](https://github.com/advisories/GHSA-j8rh-479h-cp32)、中 [GHSA-4hqw-qxg8-jxx2](https://github.com/advisories/GHSA-4hqw-qxg8-jxx2)、高 [GHSA-m8m8-qj5v-23w3](https://github.com/advisories/GHSA-m8m8-qj5v-23w3)、中 [GHSA-44g4-m2mj-wpvx](https://github.com/advisories/GHSA-44g4-m2mj-wpvx)、高 [GHSA-r4gj-5m52-g5wh](https://github.com/advisories/GHSA-r4gj-5m52-g5wh)、高 [GHSA-6746-99mh-37fc](https://github.com/advisories/GHSA-6746-99mh-37fc)、中 [GHSA-26pv-57r2-4g6r](https://github.com/advisories/GHSA-26pv-57r2-4g6r) |
| gatsby → browserslist → baseline-browser-mapping@2.10.34 | 2.11.46 | 中 [GHSA-w5vr-8v7q-w6rv](https://github.com/advisories/GHSA-w5vr-8v7q-w6rv) |
| gatsby → body-parser@2.2.2 | 2.4.0, 1.20.9 | 低 [GHSA-v422-hmwv-36x6](https://github.com/advisories/GHSA-v422-hmwv-36x6)、高 [GHSA-27r3-jxmh-p828](https://github.com/advisories/GHSA-27r3-jxmh-p828) |
| gatsby-plugin-google-gtag → minimatch → brace-expansion@1.1.15 | 1.1.22 | 高 [GHSA-3jxr-9vmj-r5cp](https://github.com/advisories/GHSA-3jxr-9vmj-r5cp)、高 [GHSA-mh99-v99m-4gvg](https://github.com/advisories/GHSA-mh99-v99m-4gvg)、高 [GHSA-rgw5-rvv9-x895](https://github.com/advisories/GHSA-rgw5-rvv9-x895)、中 [GHSA-q2hr-2g5m-vwhr](https://github.com/advisories/GHSA-q2hr-2g5m-vwhr)、高 [GHSA-qhr7-859c-m2p7](https://github.com/advisories/GHSA-qhr7-859c-m2p7)、高 [GHSA-6j4f-fj2g-mc7p](https://github.com/advisories/GHSA-6j4f-fj2g-mc7p) |
| gatsby → browserslist@4.28.2 | 4.30.0 | 高 [GHSA-c83g-rgw3-j3cx](https://github.com/advisories/GHSA-c83g-rgw3-j3cx)、高 [GHSA-73wf-gq98-2v4g](https://github.com/advisories/GHSA-73wf-gq98-2v4g) |
| gatsby → css-minimizer-webpack-plugin → cssnano → cssnano-preset-default → postcss-colormin → colord@2.9.3 | 2.14.1 | 中 [GHSA-2wm5-q62r-hmrv](https://github.com/advisories/GHSA-2wm5-q62r-hmrv) |
| gatsby → compression@1.8.1 | 1.8.2 | 高 [GHSA-vc2v-76pw-4v95](https://github.com/advisories/GHSA-vc2v-76pw-4v95) |
| gatsby → eslint → cross-spawn@7.0.6 | 7.1.2 | 重大 [GHSA-ghv9-86vm-4v8m](https://github.com/advisories/GHSA-ghv9-86vm-4v8m)、高 [GHSA-m6qr-m48x-3xhh](https://github.com/advisories/GHSA-m6qr-m48x-3xhh)、高 [GHSA-w3gc-668g-rf8f](https://github.com/advisories/GHSA-w3gc-668g-rf8f) |
| gatsby → socket.io → engine.io@6.6.8 | 6.6.13 | 高 [GHSA-2gc4-cqfq-p2gv](https://github.com/advisories/GHSA-2gc4-cqfq-p2gv)、高 [GHSA-v775-f652-7rv6](https://github.com/advisories/GHSA-v775-f652-7rv6)、高 [GHSA-c8pq-854x-25q2](https://github.com/advisories/GHSA-c8pq-854x-25q2) |
| gatsby → @pmmmwh/react-refresh-webpack-plugin → schema-utils → ajv → fast-uri@3.1.2 | 3.1.9 | 高 [GHSA-v2hh-gcrm-f6hx](https://github.com/advisories/GHSA-v2hh-gcrm-f6hx)、高 [GHSA-7p8r-x3mc-p8w7](https://github.com/advisories/GHSA-7p8r-x3mc-p8w7)、高 [GHSA-f65p-4m7j-42xc](https://github.com/advisories/GHSA-f65p-4m7j-42xc)、高 [GHSA-fph4-wmhf-6fwf](https://github.com/advisories/GHSA-fph4-wmhf-6fwf)、高 [GHSA-jqff-g426-hqxp](https://github.com/advisories/GHSA-jqff-g426-hqxp)、高 [GHSA-4c8g-83qw-93j6](https://github.com/advisories/GHSA-4c8g-83qw-93j6)、高 [GHSA-qw65-cvwx-89v3](https://github.com/advisories/GHSA-qw65-cvwx-89v3)、中 [GHSA-hrr3-gc8f-f4qj](https://github.com/advisories/GHSA-hrr3-gc8f-f4qj)、中 [GHSA-w74x-v6f9-j3xg](https://github.com/advisories/GHSA-w74x-v6f9-j3xg)、低 [GHSA-xhq7-xmqj-769h](https://github.com/advisories/GHSA-xhq7-xmqj-769h)、低 [GHSA-333x-w4r6-6crp](https://github.com/advisories/GHSA-333x-w4r6-6crp) |
| gatsby → axios → follow-redirects@1.16.0 | 1.16.3 | 高 [GHSA-q3jh-wrc6-jgq8](https://github.com/advisories/GHSA-q3jh-wrc6-jgq8)、高 [GHSA-8r9p-f939-6h3c](https://github.com/advisories/GHSA-8r9p-f939-6h3c)、高 [GHSA-mrwp-f3q8-3g9p](https://github.com/advisories/GHSA-mrwp-f3q8-3g9p) |
| gatsby → axios → form-data@4.0.5 | 4.0.7 | 高 [GHSA-hmw2-7cc7-3qxx](https://github.com/advisories/GHSA-hmw2-7cc7-3qxx) |
| gatsby → got → cacheable-request → http-cache-semantics@4.2.0 | 4.3.0 | 高 [GHSA-f27v-pv5m-c5g6](https://github.com/advisories/GHSA-f27v-pv5m-c5g6) |
| i18next@23.16.8 | 27.2.17 | 中 [GHSA-6jcc-5g8w-32mx](https://github.com/advisories/GHSA-6jcc-5g8w-32mx) |
| gatsby → joi@17.13.3 | 17.13.9 | 中 [GHSA-q7cg-457f-vx79](https://github.com/advisories/GHSA-q7cg-457f-vx79)、低 [GHSA-gg4h-3hg2-grpc](https://github.com/advisories/GHSA-gg4h-3hg2-grpc)、中 [GHSA-wr44-6hxh-3jwq](https://github.com/advisories/GHSA-wr44-6hxh-3jwq)、高 [GHSA-6h2x-m376-mqjq](https://github.com/advisories/GHSA-6h2x-m376-mqjq)、高 [GHSA-4528-x5fx-h6hg](https://github.com/advisories/GHSA-4528-x5fx-h6hg)、低 [GHSA-6w3j-5fw6-r9vr](https://github.com/advisories/GHSA-6w3j-5fw6-r9vr) |
| gatsby → eslint → js-yaml@3.14.2 | 3.15.3 | 中 [GHSA-h67p-54hq-rp68](https://github.com/advisories/GHSA-h67p-54hq-rp68)、高 [GHSA-52cp-r559-cp3m](https://github.com/advisories/GHSA-52cp-r559-cp3m)、高 [GHSA-5p4m-2wfm-xmqj](https://github.com/advisories/GHSA-5p4m-2wfm-xmqj)、高 [GHSA-2883-xcg3-v3hh](https://github.com/advisories/GHSA-2883-xcg3-v3hh) |
| gatsby → moment@2.30.1 | 2.31.0 | 中 [GHSA-4p3w-j4w9-5jqw](https://github.com/advisories/GHSA-4p3w-j4w9-5jqw) |
| gatsby → multer@2.1.1 | 2.5.0 | 高 [GHSA-72gw-mp4g-v24j](https://github.com/advisories/GHSA-72gw-mp4g-v24j)、中 [GHSA-3p4h-7m6x-2hcm](https://github.com/advisories/GHSA-3p4h-7m6x-2hcm)、高 [GHSA-wc9g-mqfw-jrwm](https://github.com/advisories/GHSA-wc9g-mqfw-jrwm)、低 [GHSA-qvfw-j98x-7q72](https://github.com/advisories/GHSA-qvfw-j98x-7q72)、高 [GHSA-535w-7cp7-47q4](https://github.com/advisories/GHSA-535w-7cp7-47q4)、高 [GHSA-q7qp-rjg7-q26m](https://github.com/advisories/GHSA-q7qp-rjg7-q26m) |
| gatsby → postcss → nanoid@3.3.12 | 3.3.20 | 高 [GHSA-28wg-ghj8-5hjv](https://github.com/advisories/GHSA-28wg-ghj8-5hjv)、高 [GHSA-2v37-7h3g-55p8](https://github.com/advisories/GHSA-2v37-7h3g-55p8) |
| gatsby → path-to-regexp@0.1.12 | 0.1.13 | 高 [GHSA-37ch-88jc-xwx2](https://github.com/advisories/GHSA-37ch-88jc-xwx2) |
| gatsby → css-loader → postcss-modules-scope → postcss-selector-parser@7.1.1 | 7.2.1, 6.1.6 | 低 [GHSA-w9m9-85wc-3x92](https://github.com/advisories/GHSA-w9m9-85wc-3x92)、中 [GHSA-rj75-hqrm-r3gf](https://github.com/advisories/GHSA-rj75-hqrm-r3gf)、中 [GHSA-67xj-gfww-g738](https://github.com/advisories/GHSA-67xj-gfww-g738) |
| gatsby-plugin-sharp → probe-image-size@7.3.0 | 7.5.0 | 高 [GHSA-gjj5-9665-rwrc](https://github.com/advisories/GHSA-gjj5-9665-rwrc)、低 [GHSA-5v8x-rm7w-m4c7](https://github.com/advisories/GHSA-5v8x-rm7w-m4c7)、低 [GHSA-7pqp-3q23-mwr8](https://github.com/advisories/GHSA-7pqp-3q23-mwr8)、高 [GHSA-gvwc-5hr5-44p8](https://github.com/advisories/GHSA-gvwc-5hr5-44p8) |
| gatsby → express → proxy-addr@2.0.7 | 2.0.8 | 重大 [GHSA-jqcg-44mw-7w3h](https://github.com/advisories/GHSA-jqcg-44mw-7w3h) |
| gatsby → body-parser → qs@6.15.2 | 6.16.3, 6.17.2 | 中 [GHSA-x5fp-wj9c-mxmx](https://github.com/advisories/GHSA-x5fp-wj9c-mxmx)、中 [GHSA-4mjr-xmp4-gh2g](https://github.com/advisories/GHSA-4mjr-xmp4-gh2g)、中 [GHSA-6pq8-jhm2-2vcw](https://github.com/advisories/GHSA-6pq8-jhm2-2vcw) |
| gatsby-transformer-remark → sanitize-html@2.17.4 | 2.19.0 | 中 [GHSA-vccv-cmxp-4j9h](https://github.com/advisories/GHSA-vccv-cmxp-4j9h)、中 [GHSA-g8qq-57p8-ggw5](https://github.com/advisories/GHSA-g8qq-57p8-ggw5)、中 [GHSA-jxwj-j7wr-gfrw](https://github.com/advisories/GHSA-jxwj-j7wr-gfrw)、中 [GHSA-x3q4-9hxx-gx8m](https://github.com/advisories/GHSA-x3q4-9hxx-gx8m)、中 [GHSA-cv27-6wvh-8x7j](https://github.com/advisories/GHSA-cv27-6wvh-8x7j)、中 [GHSA-8g6g-w2rq-xcmc](https://github.com/advisories/GHSA-8g6g-w2rq-xcmc) |
| gatsby → semver@7.8.3 | 5.7.3, 7.8.6, 6.3.2 | 中 [GHSA-rfgr-cjwv-66j6](https://github.com/advisories/GHSA-rfgr-cjwv-66j6) |
| gatsby → react-dev-utils → shell-quote@1.8.4 | 1.12.1 | 高 [GHSA-395f-4hp3-45gv](https://github.com/advisories/GHSA-395f-4hp3-45gv)、重大 [GHSA-pqg4-j6r4-53mv](https://github.com/advisories/GHSA-pqg4-j6r4-53mv) |
| gatsby → socket.io → socket.io-parser@4.2.6 | 4.2.8 | 高 [GHSA-2m8v-j782-fhvr](https://github.com/advisories/GHSA-2m8v-j782-fhvr) |
| sass → source-map-js@1.2.1 | 1.3.0 | 高 [GHSA-68fv-2mgg-jv7q](https://github.com/advisories/GHSA-68fv-2mgg-jv7q) |
| gatsby → css-minimizer-webpack-plugin → cssnano → cssnano-preset-default → postcss-svgo → svgo@2.8.2 | 2.8.4 | 高 [GHSA-2p49-hgcm-8545](https://github.com/advisories/GHSA-2p49-hgcm-8545)、中 [GHSA-4vpr-x523-8j87](https://github.com/advisories/GHSA-4vpr-x523-8j87)、高 [GHSA-w27v-7q3p-w38r](https://github.com/advisories/GHSA-w27v-7q3p-w38r) |
| gatsby → terser-webpack-plugin → terser@5.48.0 | 5.51.4 | 中 [GHSA-6jpm-p5cq-9q44](https://github.com/advisories/GHSA-6jpm-p5cq-9q44) |
| gatsby → socket.io → engine.io → ws@8.20.1 | 8.23.4 | 高 [GHSA-96hv-2xvq-fx4p](https://github.com/advisories/GHSA-96hv-2xvq-fx4p)、高 [GHSA-37g9-w4hg-h9qr](https://github.com/advisories/GHSA-37g9-w4hg-h9qr) |

## 親依存への波及

直接の勧告を持たないパッケージについて、監査の via が示す原因を記載する。残存時は下表をたどり、原因の勧告と同じ対策・期限を適用する。

| パッケージ | 判定 | 原因（更新後、解消時は更新前） |
| --- | --- | --- |
| @ardatan/relay-compiler | 残存・高 | immutable |
| @gatsbyjs/parcel-namer-relative-to-cwd | 残存・中 | gatsby-core-utils |
| @graphql-codegen/add | 残存・高 | @graphql-codegen/plugin-helpers |
| @graphql-codegen/core | 残存・高 | @graphql-codegen/plugin-helpers, @graphql-tools/schema, @graphql-tools/utils |
| @graphql-codegen/plugin-helpers | 残存・高 | @graphql-tools/utils, lodash |
| @graphql-codegen/schema-ast | 残存・高 | @graphql-codegen/plugin-helpers, @graphql-tools/utils |
| @graphql-codegen/typescript | 残存・高 | @graphql-codegen/plugin-helpers, @graphql-codegen/schema-ast, @graphql-codegen/visitor-plugin-common |
| @graphql-codegen/typescript-operations | 残存・高 | @graphql-codegen/plugin-helpers, @graphql-codegen/typescript, @graphql-codegen/visitor-plugin-common |
| @graphql-codegen/visitor-plugin-common | 残存・高 | @graphql-codegen/plugin-helpers, @graphql-tools/relay-operation-optimizer, @graphql-tools/utils |
| @graphql-tools/code-file-loader | 残存・高 | @graphql-tools/graphql-tag-pluck, @graphql-tools/utils |
| @graphql-tools/graphql-tag-pluck | 残存・高 | @graphql-tools/utils |
| @graphql-tools/load | 残存・高 | @graphql-tools/schema, @graphql-tools/utils |
| @graphql-tools/merge | 残存・高 | @graphql-tools/utils |
| @graphql-tools/relay-operation-optimizer | 残存・高 | @ardatan/relay-compiler, @graphql-tools/utils |
| @graphql-tools/schema | 残存・高 | @graphql-tools/merge, @graphql-tools/utils |
| babel-plugin-remove-graphql-queries | 残存・中 | gatsby, gatsby-core-utils |
| babel-preset-gatsby | 残存・中 | gatsby-core-utils |
| cheerio | 残存・高 | cheerio-select, domutils, htmlparser2, parse5, parse5-htmlparser2-tree-adapter |
| cheerio-select | 残存・高 | css-select, css-what, domutils |
| css | 残存・高 | source-map-resolve |
| css-minimizer-webpack-plugin | 残存・中 | cssnano, serialize-javascript |
| css-select | 残存・高 | css-what, domutils |
| cssnano | 残存・中 | cssnano-preset-default |
| cssnano-preset-default | 残存・中 | postcss-svgo |
| engine.io-client | 解消 | ws |
| external-editor | 残存・低 | tmp |
| gatsby | 残存・高 | @graphql-codegen/add, @graphql-codegen/core, @graphql-codegen/plugin-helpers, @graphql-codegen/typescript, @graphql-codegen/typescript-operations, @graphql-tools/code-file-loader, @graphql-tools/load, babel-plugin-remove-graphql-queries, babel-preset-gatsby, cookie, css-minimizer-webpack-plugin, gatsby-cli, gatsby-core-utils, gatsby-link, gatsby-page-utils, gatsby-parcel-config, gatsby-plugin-page-creator, gatsby-plugin-typescript, gatsby-plugin-utils, gatsby-sharp, node-html-parser, query-string, uuid, webpack, webpack-dev-middleware |
| gatsby-cli | 残存・中 | gatsby-core-utils, yurnalist |
| gatsby-core-utils | 残存・中 | file-type |
| gatsby-link | 残存・中 | gatsby-page-utils |
| gatsby-page-utils | 残存・中 | gatsby-core-utils |
| gatsby-parcel-config | 残存・中 | @gatsbyjs/parcel-namer-relative-to-cwd, @parcel/reporter-dev-server |
| gatsby-plugin-canonical-urls | 解消 | gatsby |
| gatsby-plugin-emotion | 残存・低 | gatsby |
| gatsby-plugin-feed | 残存・低 | gatsby, gatsby-plugin-utils |
| gatsby-plugin-google-gtag | 残存・低 | gatsby |
| gatsby-plugin-image | 残存・高 | babel-plugin-remove-graphql-queries, gatsby, gatsby-core-utils, gatsby-plugin-sharp, gatsby-plugin-utils, gatsby-source-filesystem |
| gatsby-plugin-manifest | 残存・高 | gatsby, gatsby-core-utils, gatsby-plugin-utils, sharp |
| gatsby-plugin-netlify | 残存・中 | gatsby, gatsby-core-utils |
| gatsby-plugin-page-creator | 残存・中 | gatsby, gatsby-core-utils, gatsby-page-utils, gatsby-plugin-utils |
| gatsby-plugin-react-helmet | 残存・低 | gatsby |
| gatsby-plugin-robots-txt | 残存・低 | gatsby |
| gatsby-plugin-sass | 残存・中 | gatsby, resolve-url-loader |
| gatsby-plugin-sharp | 残存・高 | gatsby, gatsby-core-utils, gatsby-plugin-utils, sharp |
| gatsby-plugin-sitemap | 残存・低 | gatsby |
| gatsby-plugin-twitter | 残存・低 | gatsby |
| gatsby-plugin-typescript | 残存・低 | babel-plugin-remove-graphql-queries, gatsby |
| gatsby-plugin-utils | 残存・高 | gatsby, gatsby-core-utils, gatsby-sharp |
| gatsby-remark-autolink-headers | 残存・低 | gatsby |
| gatsby-remark-copy-linked-files | 残存・高 | cheerio, gatsby |
| gatsby-remark-images | 残存・高 | cheerio, gatsby, gatsby-core-utils, gatsby-plugin-sharp, query-string |
| gatsby-remark-prismjs | 残存・低 | gatsby |
| gatsby-sharp | 残存・高 | sharp |
| gatsby-source-filesystem | 残存・中 | file-type, gatsby, gatsby-core-utils |
| gatsby-transformer-remark | 残存・中 | gatsby, gatsby-core-utils |
| gatsby-transformer-sharp | 残存・高 | gatsby, gatsby-plugin-sharp, gatsby-plugin-utils, sharp |
| htmlparser2 | 残存・高 | domutils |
| inquirer | 残存・低 | external-editor |
| node-html-parser | 残存・中 | css-select |
| parse5-htmlparser2-tree-adapter | 残存・高 | parse5 |
| postcss-svgo | 残存・中 | svgo |
| query-string | 残存・高 | decode-uri-component |
| renderkid | 残存・高 | css-select, htmlparser2 |
| resolve-url-loader | 残存・中 | postcss |
| socket.io-adapter | 解消 | ws |
| source-map-resolve | 残存・高 | decode-uri-component |
| svgo | 残存・中 | css-select |
| yurnalist | 残存・低 | inquirer |
