# Changelog

All notable changes to Signboard-Solo are documented here.
変更内容はここに記録します。

## [1.10.8] - 2026-12-08

### English

- Added screenshots of the split-flap and LED boards to the README.

### 日本語

- READMEに、ソラリー式盤面とLED盤面のスクリーンショットを追加しました。

## [1.10.7] - 2026-12-08

### English

- Series-consistency cleanup (no behaviour change): added the
  series-standard README anchor check
  (`scripts/check-readme-anchors.js`, same as the other Solo/Duo/Jam
  extensions) and wired it into a new `lint` script (syntax check +
  anchor check), which `vscode:prepublish` now runs before the tests.
  This changelog now uses the series-standard entry format — title
  `# Changelog`, each release written as `### English` followed by
  `### 日本語` — and the convention is recorded in AGENTS.md. Past
  entries are unchanged. (`engines.vscode` `^1.90.0`, the Workspace
  Trust declaration, and the 512px icon already matched the series
  standard.)

### 日本語

- シリーズ不統一の是正（挙動の変更なし）：シリーズ標準の README
  アンカー検査（`scripts/check-readme-anchors.js`、他本と同内容）を
  追加し、新設した `lint` スクリプト（構文チェック＋アンカー検査）に
  配線しました。`vscode:prepublish` でもテスト前に実行されます。
  本 CHANGELOG の新規エントリ形式もシリーズ標準形（題名
  `# Changelog`、各版の項目は `### English` → `### 日本語` の順）に
  揃え、規約を AGENTS.md に明記しました。過去エントリは変更して
  いません。（`engines.vscode` `^1.90.0`、Workspace Trust 宣言、
  512px アイコンは既に標準どおりでした。）

## [1.10.6] - 2026-12-08

- Series-consistency cleanup (no behaviour change): removed the "Current version" / 「現在のバージョン」 lines from the README (both languages), matching the rest of the Solo/Duo/Jam series — the version badges at the top already carry the current version. The colour-theme command (`signboard.cycleTheme`), whose title was hard-coded in English, is now localised through `package.nls.json` / `package.nls.ja.json` like every other command, with "Signboard" declared as its category so the Command Palette still shows "Signboard: Switch Colour Theme" in English and 「Signboard: カラーテーマを切り替え」 in Japanese

- シリーズ不統一の是正（挙動の変更なし）：README の「Current version」／「現在のバージョン」行を日英とも削除し、Solo/Duo/Jam シリーズの他本と揃えた。現在のバージョンは冒頭のバッヂで分かる。あわせて、英語固定だったカラーテーマ切替コマンド（`signboard.cycleTheme`）のタイトルを、他のコマンドと同様に `package.nls.json`／`package.nls.ja.json` でローカライズし、カテゴリに「Signboard」を宣言した。コマンドパレットでは英語で「Signboard: Switch Colour Theme」、日本語で「Signboard: カラーテーマを切り替え」と表示される

## [1.10.5] - 2026-11-22

- Hardening pass (no behaviour or appearance change), from the 2026-11-22 security audit — three low-severity items: the manifest now declares Workspace Trust support explicitly (`capabilities.untrustedWorkspaces.supported: true`), matching what the extension actually does — it only displays open tabs' file names and modification times and never reads file contents or executes code; the LED settings (`ledPitch` / `ledHole` / `ledGlow`) are now validated and clamped to their schema ranges on the host side before being embedded into the webview's inline script, and the embedded JSON escapes `<` so a `</script>` sequence can never terminate the script element (the webview keeps its own second clamp, and regression tests cover both helpers); and the packaging tool `@vscode/vsce` is now pinned in `devDependencies` and resolved through the lockfile instead of being fetched unpinned via `npx` at release time (development-only change; the VSIX contents are unchanged)

- 堅牢化（挙動・見た目の変更なし）。2026-11-22 のセキュリティ監査で挙がった低重要度3件への対応：マニフェストに Workspace Trust の対応を明示した（`capabilities.untrustedWorkspaces.supported: true`）。本拡張は開いているタブのファイル名と更新時刻を表示するだけで、ファイル内容の読み取りもコード実行もしないため、その実態に合わせた宣言である。LED 設定（`ledPitch`／`ledHole`／`ledGlow`）は、Webview のインラインスクリプトへ埋め込む前にホスト側で型検証とスキーマ範囲へのクランプを行うようにし、あわせて埋め込み JSON の `<` をエスケープして `</script>` の並びで script 要素を終了させられないようにした（Webview 側の二重クランプは従来どおり残し、両ヘルパーに回帰テストを追加）。また、パッケージング用ツール `@vscode/vsce` を `devDependencies` にピン留めして lockfile 管理下に置き、リリース時に `npx` で未固定の最新版を取得する方式をやめた（開発側のみの変更で、VSIX の内容は不変）

## [1.10.4] - 2026-11-20

- Follow-up hardening fix (no behaviour or appearance change): the four `signboard.*` settings moved from `"scope": "window"` (added in 1.10.3) to `"scope": "application"`. Per the VS Code contribution-point documentation, `window`-scoped settings can still be overridden in workspace settings, so 1.10.3 did not actually exclude a cloned repository's `.vscode/settings.json`; `application`-scoped settings can only be configured in user settings, which closes that path while keeping user settings fully in charge. `machine` / `machine-overridable` were not chosen: the former would stop remote windows from inheriting the local user value and drop these preferences from Settings Sync, and the latter still allows workspace overrides. The mode commands (`setMode`) now always write to the user (Global) settings target instead of mirroring an existing workspace value

- 堅牢化の追補（挙動・見た目の変更なし）：`signboard.*` の設定4件のスコープを、1.10.3 で入れた `"scope": "window"` から `"scope": "application"` へ変更した。VS Code の公式ドキュメントでは `window` スコープでもワークスペース設定で上書きできるため、1.10.3 の宣言だけではクローンしたリポジトリの `.vscode/settings.json` を実際には除外できていなかった。`application` スコープはユーザー設定でのみ変更できるため、この経路を閉じつつ、ユーザー設定からは従来どおり変更できる。`machine` はリモートウィンドウでローカルのユーザー設定値を引き継がず Settings Sync からも外れるため、`machine-overridable` はワークスペースでの上書きを許すため、いずれも採用しなかった。あわせてモード切替コマンド（`setMode`）の書き込み先を、ワークスペース値の有無に追随する方式から、常にユーザー設定（Global）へ書く方式に統一した

## [1.10.3] - 2026-11-20

- Hardening pass (no behaviour or appearance change), from the 2026-11-20 security/reliability audit — three low-severity items: the webview CSP nonce is now generated with a cryptographic random source (`crypto.randomBytes`) instead of the predictable `Date.now()` + `Math.random()` combination; the four `signboard.*` settings now declare `"scope": "window"`, so a workspace (for example a cloned repository's `.vscode/settings.json`) can no longer change the board's mode or LED parameters — user settings still can, and the values are embedded and clamped exactly as before; and the development-only `scripts/check-version.js` now runs git through argument arrays (`execFileSync`) instead of shell string interpolation (that script is excluded from the VSIX and was never part of the extension at runtime)

- 堅牢化（挙動・見た目の変更なし）。2026-11-20 のセキュリティ／信頼性監査で挙がった低重要度3件への対応：Webview の CSP nonce を、推測可能な `Date.now()` と `Math.random()` の組み合わせから暗号論的乱数（`crypto.randomBytes`）での生成に変更した。`signboard.*` の設定4件に `"scope": "window"` を宣言し、ワークスペース（クローンしたリポジトリの `.vscode/settings.json` 等）からは盤面モードや LED パラメータを変更できないようにした（ユーザー設定からは従来どおり変更でき、値の埋め込みとクランプの扱いは不変）。あわせて開発用スクリプト `scripts/check-version.js` の git 実行を、シェル文字列補間から引数配列形式（`execFileSync`）へ統一した（このスクリプトは VSIX に含まれず、拡張の実行時には使われない）

## [1.10.2] - 2026-11-17

- Documentation only (no behaviour change): a source comment still described the title-bar mode button with the pre-1.10.0 convention ("the glyph shows the current mode"), the opposite of what 1.10.0 shipped. Corrected so the code, the changelog and the actual buttons tell the same story. Found in the audit that followed Signboard-Duo's hardening pass; the rest of that checklist (value clamps, change detection, error containment) was verified as already in place on the Solo side — the LED renderer clamps its own parameters, pushes are event-driven with a precise wake timer instead of polling, and there is no network, parser or token surface to harden.

- ドキュメントのみの更新（挙動の変更なし）：タイトルバーのモードボタンについて、ソースのコメントが 1.10.0 以前の方式（「グリフは現在の盤面を示す」）のまま残っており、出荷した実装と逆の説明になっていました。コード・変更履歴・実際のボタンが同じ内容を語るよう直しました。Signboard-Duo の堅牢化に続く監査で発見したものです。同監査の他の確認項目（値のクランプ、変更検知、エラーの包含）は Solo 側では既に備わっていることを確認しました——LED のパラメータは描画側で範囲に収め、盤面の更新はポーリングではなくイベント駆動＋精密な起床タイマーで、ネットワーク・パーサ・トークンの面自体がありません。

## [1.10.1] - 2026-11-17

- Version bookkeeping only (no changes to the extension): the restore commit that followed 1.10.0 (fddeac7, repairing a staging error in the 1.10.0 commit) touched packaged files without a version bump, which the repository's bump check rejects. This patch restores a green check on `main`; 1.10.0 remains the current release

- バージョン管理のみの更新（拡張機能への変更なし）：1.10.0 の直後の復旧コミット（fddeac7、1.10.0 のコミット時のステージングミスの修復）が、版を上げずにパッケージ包含ファイルへ触れていたため、リポジトリのバンプチェックに抵触していた。本パッチで `main` のチェックを通る状態に戻す。現在のリリースは 1.10.0 のまま

## [1.10.0] - 2026-11-17

- Title-bar buttons now follow one convention across Signboard-Solo and Signboard-Duo: a button's glyph and tooltip say what happens when you press it, not the current state. The board-style button therefore shows the *next* board's glyph and names it ("Switch to LED Board" / "Switch to Flap Board"), reversing the 1.9.7 choice that showed the board currently on screen

- タイトルバーのボタンを、Signboard-Solo と Signboard-Duo で共通の約束事に統一した：グリフとツールチップは今の状態ではなく、押すと起きることを表す。盤面スタイルのボタンは、切り替え先のグリフと名前（「LED ボードに切り替え」「フラップボードに切り替え」）を出すようにした（1.9.7 で採った「現在の盤面を示す」方式からの変更）

## [1.9.7] - 2026-11-14

- The view-title mode button now follows Signboard-Duo's convention: its glyph names the board currently on screen (flight = flap board, dashboard = LED) and pressing it switches to the other board, instead of naming the destination. The direct Show LED / Show flap commands remain available from the Command Palette

- ビュータイトルのモードボタンを Signboard-Duo の方式に合わせた：グリフは切り替え先ではなく現在の盤面を示し（離陸＝フラップ盤面、ダッシュボード＝LED 盤面）、押すともう一方へ切り替わる。LED／フラップを直接選ぶコマンドはコマンドパレットに残した

## [1.9.6] - 2026-11-14

- Hardening pass (no behaviour changes, one invisible fix): typing in an already-dirty editor no longer pushes a full board update per keystroke — only the clean-to-dirty transition does; tab operations and startup stat bursts fold into a single update; the one-second polling tick is replaced by a timer that wakes exactly when an arrival window ends, so an idle board costs nothing; the LED ticker no longer forces a layout measurement 20 times a second; a tab closed and reopened within the linger window no longer appears twice (live row plus its CANCELLED ghost); untitled editors now follow label changes; dead code removed

- 堅牢化（挙動の変更なし、目に見えない修正が1件）：編集中の打鍵ごとに全更新が走らないようにし（汚れの遷移時のみ）、タブ操作と起動時の stat 集中を1回の更新にまとめた。1秒ポーリングを廃し、到着表示の終了時刻にだけ起きるタイマーに替えたため、変化のない盤面は無コストになった。LED テロップの幅測定は毎秒20回から必要時のみへ。閉じてすぐ開き直したタブが実在行と欠航ゴーストで二重表示される問題を直し、Untitled のラベル変更にも追随するようにした。死んだコードを削除した

## [1.9.5] - 2026-11-14

- Fixed the LED announcement line going blank after board rebuilds: the rebuild recreates the ticker's scroll element, but the 1.9.4 render cache skipped writing into it whenever the text was unchanged. The cache is now invalidated on rebuilds. Same fix as Signboard-Duo 1.0.8
- LED テロップが盤面の再構築のあと消えてしまう問題を修正：再構築でテロップのスクロール要素が作り直されるのに、1.9.4 の描画キャッシュが「文面が同じなら描かない」と判断して新しい要素が空のままになっていた。再構築時にキャッシュを無効化する。Signboard-Duo 1.0.8 と共通の修正

## [1.9.4] - 2026-11-14

- LED board: the line name in the announcement line now stands out in the accent colour and blinks once a second, and the announcement scrolls smoothly — time-based speed, and no restart when the board state refreshes. Same ticker work as Signboard-Duo 1.0.7
- LED 盤面：テロップの線名をアクセント色で表示し、1秒ごとに点滅するようにした。あわせてスクロールを滑らかにした（時間ベースの速度にし、状態が更新されても巻き戻らない）。Signboard-Duo 1.0.7 と共通のテロップ改善

## [1.9.3] - 2026-11-14

- LED board: the announcement line is now bottom-aligned to the board area, and the page dots ride on the announcement row instead of overlapping its text. Same fix as Signboard-Duo 1.0.5
- LED 盤面：テロップ行を盤面エリアに対して下寄せにし、ページドットをテロップ行に載せて文字と重ならないようにした。Signboard-Duo 1.0.5 と共通の修正

## [1.9.2] - 2026-11-14

- Flap board: the remark plate now hides entirely when the panel is too narrow for it to fit, instead of staying half-clipped at the right edge. The board measures the plate's right edge against the rows area on every render and hides it the moment it would cross. Same fix as Signboard-Duo 0.7.7
- フラップ盤面：備考プレートが、幅が足りないときに右端で半分切れたまま残らず、丸ごと非表示になるようにした。描画のたびにプレートの右端と行エリアの右端を実測して比べ、はみ出す時点で隠す。Signboard-Duo 0.7.7 と共通の修正

## [1.9.1] - 2026-11-14

- Flap board: at mini panel width the 7-segment header clock now hides entirely instead of clipping its left digits (title + clock no longer fit side by side there). The footer items (page info, last-updated) now wrap as whole units and never split mid-token across lines
- フラップ盤面：最小幅（mini）では、右上の7セグ時計が左の桁から見切れる代わりに丸ごと非表示になるようにした（タイトルと時計が横に並びきらないため）。フッターのページ数と最終更新は、途中で割れずに項目ごと折り返すようにした

## [1.9.0] - 2026-11-14

- Colour themes: a new title-bar button cycles Solo (default) / Lime / Ice — the same switcher as Signboard-Duo. On the flap board the 7-segment clock takes the theme colour; on the LED board the destination, header, ticker and page dots do. The mode toggle stays at the right edge of the title bar. The choice is remembered
- 配色テーマ：タイトルバーのボタンで Solo（既定）／ライム／アイス を切り替えられるようにした（Signboard-Duo と同じ仕組み）。フラップは7セグ時計が、LED は行先・見出し・テロップ・ページ点がテーマ色になる。モード切替ボタンはタイトルバーの右端のまま。選択は記憶される

## [1.8.3] - 2026-11-13

- LED board: the default dot pitch (`signboard.ledPitch`) is now 3px, down from the mask prototype's 5px — finer dots read better in real use. The setting's range (3–12) is unchanged, so a coarser pitch is still one setting away.
- LED盤面：ドット間隔（`signboard.ledPitch`）の初期値を、マスク方式プロトタイプの5pxから3pxに変更。実機で使うと細かいドットの方が読みやすかったため。設定範囲（3〜12）はそのままなので、粗くしたければ設定で戻せる。

## [1.8.2] - 2026-11-13

- Flap board: the time column header is now 到着時刻 / ARRIVAL (was 最終更新 / UPDATED) — this is an arrivals board. Also fixed the header labels disagreeing with the rows at panel widths of roughly 380–540px: the one-line row needs 539px, so below that the wide header stayed while the rows' time and remarks wrapped onto a second line, out from under their labels. The wide tier now starts at 540px, and in the two-line tiers (narrow / mini) all three column labels are hidden, as the rows no longer sit under them; the flight count stays visible.
- フラップ盤面：時刻の列見出しを「最終更新」から「到着時刻」（英語は ARRIVAL）に変更——到着案内板なので。あわせて、パネル幅およそ380〜540pxで列ラベルと行の表示が一致しない問題を修正。1行レイアウトの行には539px必要なため、その幅未満では見出しだけ広い配置のまま、行の時刻と備考が2段目に折り返してラベルの下から外れていた。広いティアの開始を540pxに上げ、2段組みのティア（narrow / mini）では列ラベル3つをすべて隠すようにした（行がラベルの下に並ばないため）。便数の表示は残る。

## [1.8.1] - 2026-11-12

- Fixed the LED board showing no trains: the rows were built into a cloned node and wiped. The glow layer is a deep clone of the text layer, so the document held two elements with the rows container's id, and the row builder — which looked the container up by id — wrote into the glow layer's clone, which the next glow sync then replaced. The header and ticker were unaffected because they were referenced directly. The row and ticker containers are now held as direct references, never looked up by id. Verified with a DOM-level test that feeds a state message to the renderer and checks the rows land in the text layer.
- LED 盤面に列車が表示されない問題を修正。原因は、グロー層が文字レイヤーの複製であるため行コンテナの id が文書内に二重に存在し、id で検索していた行の構築処理がグロー側の複製へ書き込み、直後のグロー同期で消されていたこと。見出しとテロップは直接参照していたため無事だった。行とテロップのコンテナは id 検索をやめ、直接参照で保持するよう変更。状態メッセージを描画側に与えて行が文字レイヤーに入ることを DOM レベルのテストで確認済み。

## [1.8.0] - 2026-11-12

- The LED board was rebuilt on the mask method: the board is now ordinary text, and a static perforated mask (CSS holes on a dot pitch) lies over it, so letters show only through the holes and read as lit LEDs, with a blurred copy underneath as the light bleed. No dot sampling happens at all — the earlier renderers composed text and sampled it into dots, and their averaging kept thinning or dropping strokes at every size tried; real text under a mask cannot lose its shape. Layout and palette follow the approved mask prototype: coloured type words instead of filled chips, amber destinations, green times, a white clock with seconds, a green ticker along the bottom, and a NEXT marker on the active train. New settings `signboard.ledPitch` (dot pitch, default 5px), `signboard.ledHole` (hole size, default 38% of the pitch) and `signboard.ledGlow` (default on) expose the prototype's parameters for later adjustment. All behaviour is unchanged (live rows, delayed/cancelled/arrived statuses, the line-name greeting, announcements, height-fitted paging, Japanese/English labels).
- LED 表示をマスク方式で作り直した。盤面は通常の文字レイヤーで、その上にドット間隔で穴の空いた静止マスクを被せ、文字が穴からだけ見えて LED の点灯のように読める方式。背後にはぼかした文字を敷いてにじみを出す。ドットのサンプリング自体を行わない——従来の描画は文字を描いてドット化する過程の平均化で、どのサイズでも線が痩せ・欠け続けていたが、本物の文字は形を失わない。レイアウトと配色は承認済みのマスク方式プロトタイプ準拠：チップではなく色付きの種別文字、行先は琥珀色、時刻は緑、時計は秒付きの白、最下段に緑のテロップ、アクティブな列車には「次発」。プロトタイプのパラメータを後から調整できるよう、設定 `signboard.ledPitch`（ドット間隔、既定 5px）、`signboard.ledHole`（穴の大きさ、既定は間隔の38%）、`signboard.ledGlow`（既定オン）を追加。動作面（ライブな行、遅延・運休・到着、路線名の挨拶、アナウンス、高さに合わせたページ送り、日英ラベル）は従来通り。

## [1.7.4] - 2026-11-12

- Fixed the LED glyphs' perforated, lace-like look: the dot-lighting threshold dropped from 33% coverage (alpha 84) to about 14% (alpha 36), the prototype mock's rule — at 33%, every partially covered dot along a stroke went dark, so letters were full of holes. Dots also grew fuller (radius ratio 0.30 → 0.36, again the mock's proportion). Both changes were verified in a local simulation of the sampling pipeline before shipping: destinations, times, the header and the chip labels render as solid dot glyphs instead of perforated outlines. (The ticker, at roughly 5.5 dots per glyph, remains soft — that is its dot budget, and the bleed is accepted as part of the look.)
- LED の文字がレースのように穴だらけになる問題を直した。点灯しきい値をカバレッジ33%（alpha 84）から約14%（同 36）へ下げた——プロトタイプ・モックのルールで、33%では線に部分的にかかったドットがすべて落ち、文字に穴が開いていた。ドット半径比も 0.30 からモックの比率 0.36 に戻して太くした。どちらも出荷前にサンプリング処理のシミュレーションで効果を確認済みで、行先・時刻・見出し・チップの文字が穴のないドット文字になる。（テロップは1文字あたり約5.5ドットという予算の都合で柔らかいまま——滲みとして受け入れ済みの範囲。）

## [1.7.3] - 2026-11-12

- Larger LED dots: the grain target changed from 3.2px to about 4.3px per dot — the size the dots used to reach only on a wide panel (where the 230-column cap took over), which is the fuller look the board had in that state. At sidebar widths the dots now render at that size too. The wide-geometry threshold dropped from 84 to 72 columns so typical sidebar widths keep the full-size fonts instead of falling into the narrow set; the trade-off is fewer dot columns across, so long destinations truncate a little sooner.
- LED のドットを大きくした。粒度の基準を 3.2px から約 4.3px/ドットに変更——広いパネルで列数上限（230）に当たったときにだけ出ていた大きさで、その見た目をサイドバー幅でも再現する。あわせて通常ジオメトリへの切替境界を 84 列から 72 列に下げ、サイドバー幅でも狭幅用の小さいフォントに落ちないようにした。代償として横のドット数は減り、長い行先は少し早く省略される。

## [1.7.2] - 2026-11-12

- Reverted the LED renderer to the 1.5.4 state: after comparing screenshots, that rendering read better than the 1.6.0–1.7.1 legibility experiments (supersampled sampling, palette snapping, prototype-mock proportions, coloured type text / restored chips on a taller row). The renderer file is byte-identical to 1.5.4's; everything else (dynamic rows per screen, English labels, the line-name ticker, and all flap-side and data-layer fixes through 1.7.1) is unchanged.
- LED の描画を 1.5.4 の状態に戻した。実機の画像を見比べた結果、1.6.0〜1.7.1 の視認性実験（スーパーサンプリング、パレット寄せ、プロトタイプ・モックの比率移植、種別の色文字化／チップ復帰＋行拡大）より、以前の描画の方が読みやすいと判断されたため。描画ファイルは 1.5.4 と同一で、それ以外（行数の実測追従、英語ラベル、路線名テロップ、フラップ側とデータ層の 1.7.1 までの修正）は変わらない。

## [1.7.1] - 2026-11-12

- Restored the train-type chips (filled colour pill, white label, the previous colours) in place of 1.7.0's coloured type text — the chip's colour usage was the preferred one. The rest of 1.7.0 stays: the taller 12-dot row gives the chip label more dots than the old 9-dot row did, and palette snapping keeps the label/chip boundary decisive.
- 種別表示を、1.7.0 の色文字から、前の色使い（色付きチップ＋白文字）に戻した。1.7.0 の他の部分（行12ドット化など）はそのままなので、チップの文字が使えるドット数は以前の9ドット行より増え、パレット寄せで文字とチップの境界も保たれる。

## [1.7.0] - 2026-11-12

- Rebuilt the LED board's proportions on the pre-implementation prototype mock, which rendered far more legibly: glyphs there had about 11 dots each, while the shipped board had squeezed them to 6–7.5 dots over successive "lower and finer" adjustments. Rows are 12 dots again (header 12, ticker 11) with fonts at roughly 10–11 dots per glyph, body text returns to regular weight (bold strokes fuse at dot resolution), dots are fuller (radius ratio 0.36, the mock's proportion), and the train type is coloured text in the mock's bright colours instead of white text on a filled chip — the chip was the worst-melting element, since every dot cell mixed the label and chip colours. The cost is the one the mock accepted: fewer trains fit on one screen, and the board pages like the mock did.
- LED 盤面の比率を、実装前のプロトタイプ・モックのものに戻した。モックでは文字が約11ドットで描かれていたが、製品版は「低く・細かく」の調整を重ねるうちに6〜7.5ドットまで潰れていた。行を12ドット（見出し12、テロップ11）に戻し、フォントを1文字あたり約10〜11ドットにし、本文を通常ウェイトに戻し（太字はドット解像度で線が融合する）、ドット半径比をモックの比率 0.36 に戻した。種別は、色チップの上に白文字を載せる方式（セルごとに文字色とチップ色が混ざり、最も潰れていた箇所）をやめ、モックと同じ明るい色の文字そのもので表示する。代償はモックが受け入れていた通りで、1画面に入る本数は減り、モック同様にページ切替になる。

## [1.6.0] - 2026-11-12

- Improved LED legibility without changing the board's look: the scene is now composed at double resolution and supersampled (each dot's coverage is estimated from 8×8 source pixels instead of 4×4), sampled dot colours are snapped to the scene palette so mixed edge colours — the main cause of melted glyphs, above all the white type-chip labels on their coloured chips — resolve to the majority colour, the lighting threshold rose (105) so neighbouring strokes stop fusing, dots shrank slightly relative to their pitch (radius ratio 0.27) for clearer separation, text sizes grew within the same dot bands (header, destination, type chips, time, ticker), and destinations gained a touch of letter spacing.
- LED の視認性を、盤面の雰囲気を変えずに改善した。シーンを2倍の解像度で描いてスーパーサンプリングし（1ドットのカバレッジを 4×4 ではなく 8×8 の元ピクセルから推定）、サンプリングしたドットの色をシーンのパレット色へ寄せることで、混色した縁のドット――文字が潰れる主因で、特に色チップ上の白い種別文字が顕著だった――を「セルの中で勝った色」で描くようにした。点灯しきい値も上げて（105）隣り合う線の融合を抑え、ドット半径比を 0.27 に少し小さくして分離を良くし、同じドット帯のまま各テキスト（見出し・行先・種別チップ・時刻・テロップ）を少し大きくし、行先にわずかな字間を入れた。

## [1.5.4] - 2026-11-12

- Fixed the cancelled row appearing one position too low: closing the second of four tabs made the *third* row show CANCELLED. Live rows were renumbered compactly (0, 1, 2) while the closed tab's ghost kept its old number (1), so the tie sorted the ghost below the tab that had moved up. Live rows and ghosts now share one merged ordering — a ghost anchors to the live row that followed it and stays in its own place on the board (both display modes).
- 欠航の行が1つ下にずれる不具合を直した。4つのタブの2番目を閉じると、3番目の行が欠航になっていた。残った行は詰めて振り直され（0, 1, 2）、閉じたタブの残像は古い番号（1）を保持するため、同点になって残像が下に並んでいた。残った行と残像で1つの並び順を共有し、残像は「自分の後ろにいた行」の直前に anchor して元の場所に留まるようにした（両盤面共通）。

## [1.5.3] - 2026-11-12

- Fixed the LED board appearing vertically squashed right after switching from the flap board: at load, the board laid itself out for the maximum row count (no rows known yet), and when the actual rows arrived, the sampler kept the stale tall geometry, squeezing the scene into a fraction of the dot height until the next resize. Layout now runs after the new rows land, and each frame refuses to sample with geometry the canvases were not laid out for.
- フラップから LED に切り替えた直後、盤面が縦に圧縮されて見える不具合を直した。読み込み直後は行数が分からず最大行数ぶんの高さでレイアウトされ、実際の行が届いてもサンプラーが古い高いジオメトリのままになり、場面がドット高の数分の一に潰れていた（リサイズで直ったのはそのため）。レイアウトを行データの反映後に実行するよう直し、各フレームでもキャンバスのジオメトリと食い違うサンプリングをしないようガードを入れた。

## [1.5.2] - 2026-11-12

- Names that mix Japanese and Latin letters now uppercase their Latin part too, on both boards. Previously only purely-Latin names were uppercased, so a name like 会議memo showed lowercase tiles among the board's uppercase ones and read as a different font. Japanese characters have no letter case, so the whole name is now uppercased unconditionally.
- 日本語と英字が混ざるファイル名で、英字部分も大文字化するようにした（両盤面）。従来は英字だけの名前しか大文字化しておらず、「会議memo」のような名前で小文字タイルが混ざり、フォントが揃って見えなかった。日本語には大文字・小文字がないので、名前全体を無条件に大文字化する。

## [1.5.1] - 2026-11-12

- Fixed the flap board's remarks plate showing the final word twice around a flip: when a tab closed, CANCELLED appeared instantly, then the plate flipped again and landed on CANCELLED a second time. A duplicate state update (the host pushes on both tab and tab-group events) was overwriting the plate with the final word while its flip timer was still running, orphaning the timer. The plate now tracks the word it is flipping toward and never stomps an in-flight flip; the word appears only when the flip lands.
- フラップ盤面の備考プレートで、最終形が2回出る不具合を直した。タブを閉じると「欠航」がまず即座に表示され、そのあとプレートがまたパタパタして「欠航」に落ち着いていた。ホストがタブとタブグループの両イベントで状態を送るため、2通目の状態がフリップ中のプレートへ最終形を上書きし、止められなかったタイマーが孤児になって回り続けていた。プレートが「向かっている単語」を記録し、フリップ中は最終形で上書きしないようにしたので、単語はパタパタの着地時に初めて現れる。

## [1.5.0] - 2026-11-12

- The LED board no longer shows a fixed four trains per screen: the number of rows now follows the view height (measured, like the flap board's paging), so trains stay on one screen whenever the space below is available and page only when they truly do not fit. The board also got finer and lower again: dot pitch about 3.2px (was about 4px) with slightly smaller dots, train rows 9 dots tall (was 10), header 10 (was 11), announcement band 7 (was 8).
- LED盤面の1画面あたりの行数を固定4行からやめ、ビューの高さに追随させた（フラップ盤面のページ送りと同じ実測方式）。下にスペースがあるのに複数ページへ分かれることがなくなり、本当に収まらないときだけページ送りする。あわせて粒と高さをさらに詰めた：ドット間隔は約4px→約3.2pxで粒自体も少し小さく、列車行は10ドット→9ドット、ヘッダー11→10、案内帯8→7。

## [1.4.1] - 2026-11-12

- LED board refinement: the dot grain is finer (more, smaller dots across the same width — the pitch went from about 5px to about 4px and the dots themselves are slightly smaller), and the whole board is shorter: train rows are 10 dots tall instead of 12, the header 11 instead of 12, and the announcement band 8 instead of 9, with fonts kept as large as the slimmer rows allow.
- LED盤面の調整。ドットの粒を細かくした（同じ幅により小さなドットを多く並べる：間隔は約5px→約4px、ドット自体も少し小さく）。あわせて盤面全体を低くした：列車行は12ドット→10ドット、ヘッダーは12→11、案内帯は9→8。文字は細くなった行に収まる範囲で最大の大きさを保った。

## [1.4.0] - 2026-11-12

- The LED board now follows the VS Code display language, like the flap board always did: in English environments the header reads DEPARTURES, train types are LTD EXP / RAPID / LOCAL / ALL-STOPS, statuses read DELAYED / CANCELLED / ARRIVED, and the announcement ticker and line greeting are in English (“Thank you for riding the ○○ Line today”, “… will arrive shortly”, “… has been cancelled”). English type chips are wider and labels shrink to fit; English status words reserve their measured width so they never overrun the time. The README's English section no longer mixes in Japanese status words.
- LED盤面が、フラップ盤面と同様に VS Code の表示言語へ追随するようになった。英語環境では見出しが DEPARTURES、種別が LTD EXP / RAPID / LOCAL / ALL-STOPS、状態が DELAYED / CANCELLED / ARRIVED になり、案内テロップと路線名の挨拶も英語になる。英語の種別チップは幅を広げ、ラベルは収まるよう自動で縮小する。英語の状態語は実測幅を確保するので時刻へ被らない。あわせて README の英語セクションに混ざっていた日本語の状態語を英語表記に直した。

## [1.3.2] - 2026-11-12

- Rewrote the README in the shared Solo-series format used by StructMap-Solo, SkillMap-Solo and SkillTrace-Solo: language switcher, English section followed by a Japanese section, each with a table of contents, key features, three installation routes, how to use, commands, settings, requirements, privacy, roadmap, developer documentation and license. The version-update script's per-project VSIX filename pattern was also corrected from its SkillTrace leftover to signboard-solo, so future version bumps keep the README's example VSIX names current.
- README を StructMap-Solo／SkillMap-Solo／SkillTrace-Solo と共通の Solo シリーズの型に書き換えた。言語スイッチャー、英語セクション→日本語セクションの構成で、各セクションに目次・主な機能・3通りのインストール方法・使い方・コマンド・設定・動作要件・データの保存について・ロードマップ・開発者向けドキュメント・ライセンスを備える。あわせて、バージョン更新スクリプトに残っていた SkillTrace 由来の VSIX ファイル名パターンを signboard-solo に直し、今後のバージョン更新で README の VSIX 例示名も自動で追随するようにした。

## [1.3.1] - 2026-11-12

- The “show flap board” title-bar button no longer uses the stock calendar glyph: VS Code's codicon set has no airplane icon, so the button now carries a small custom flight-takeoff glyph (an airliner lifting off over a runway line), drawn as light/dark SVG variants.
- タイトルバーの「フラップ表示に切り替え」ボタンのグリフを、カレンダーから自作の離陸グリフ（滑走路の線の上を機首を上げて離陸する旅客機）に変えた。VS Code の codicon には飛行機のアイコンが無いため、ライト／ダーク両テーマ用の SVG を用意した。

## [1.3.0] - 2026-11-12

- The LED board's greeting ticker now names a railway line after your work: it thanks riders of “<parent directory of the first file tab>線” instead of Signboard — open a file in a project folder and the board greets that project's line. The line follows the first file tab in tab order and updates when it changes; with no file open, the Signboard greeting remains.
- LED盤面の案内テロップの挨拶を、その人の作業にちなんだ路線名にした。「Signboard」ではなく、先頭のファイルタブの親ディレクトリ名を使い「本日も ○○線 をご利用くださいまして、ありがとうございます」と流れる。路線名はタブ順の先頭ファイルに追随し、ファイルがないときは従来の Signboard の挨拶のまま。

## [1.2.1] - 2026-11-12

- Renamed the flap board's name column from FILE / ファイル名 to FLIGHT NAME / 便名, leaning further into the departures-board fiction: each row is a flight, so its name is a flight name.
- フラップ盤面の名前列の見出しを「ファイル名」から「便名」に変更した（英語は FLIGHT NAME）。1行が1便なので、名前も便名として扱うほうが案内板らしい。

## [1.2.0] - 2026-11-12

- Phase 3: `signboard.mode: auto` now switches by view width — flap below 520px, LED at 520px and wider — so moving the board from the sidebar to a wide panel changes its form. Also tuned the LED board: the announcement ticker band is about two-thirds of its former height, and binary dot sampling now keeps more of each digit's outline and fills one-dot sampling gaps between same-colour dots, reducing chipped digit contours without bringing back half-bright shading.
- Phase 3を実装した。`signboard.mode: auto` ではビューの幅で切り替わり、520px未満はフラップ、520px以上は LED になるため、盤面をサイドバーから広いパネルへ移すと形が変わる。あわせて LED を調整した。案内テロップの帯を従来の約2/3の高さにし、二値ドットの判定と同色ドット間の1ドット欠け補完で、濃淡を戻さずに数字の輪郭の欠けを抑えた。

## [1.1.2] - 2026-11-12

- LED board tuning. Rows are slimmer (14 → 12 dots) with slightly smaller destination/time text, so the board reads finer next to the flap board. Dots are now binary — a dot is either fully lit or dark, like a real LED board — instead of half-bright partial-coverage dots that made glyphs fuzzy. The train-type chips are larger with bigger label text, so 特急 / 快速 / 普通 / 各停 stay readable instead of melting into a blob.
- LED盤面を調整した。行を 14 → 12 ドットに低くし、行先・時刻の文字も少し小さくして、フラップ盤面に近い繊細さにした。ドットは実物の LED と同じく点くか消えるかの二値にし、読みづらさの原因だった中間の濃淡ドットをやめた。種別チップは大きくし、ラベルの文字も大きくして「特急」「快速」「普通」「各停」が潰れて読めない状態を改善した。

## [1.1.1] - 2026-11-12

- Fixed the column headers drifting out of alignment in the wide tier: the header's name column stretched with the panel width while the rows' name tiles are a fixed field, so UPDATED / REMARKS no longer sat over the time and remark columns after a resize. The header now shares the rows' fixed 270px name field (CJK names fit inside it), and the header time width matches the time tiles exactly.
- 広い表示で列見出しがずれる問題を修正。見出しのファイル名列がパネル幅に伸びる一方、行の名前タイルは固定幅だったため、幅を変えると「最終更新」「備考」が時刻・備考の列の上に来なくなっていた。見出しも行と同じ固定幅（270px、日本語名もこの内側に収まる）にし、時刻列の幅もタイルと一致させた。

## [1.1.0] - 2026-11-12

- Added a mode toggle button to the Signboard view title: one click switches between the flap board and the LED board (it writes the `signboard.mode` setting, so the choice is kept). The button shows the mode you can switch to.
- Signboard ビューのタイトルにモード切替ボタンを追加した。クリックでフラップ表示と LED 表示を切り替えられ、選択は `signboard.mode` 設定に保存される。ボタンには切り替え先のモードが表示される。

## [1.0.4] - 2026-11-12

- Fixed the page size calculation: it estimated the rows area from the window height minus a fixed allowance, so after the header shrank the board still showed only one flight per page and left the freed space empty. The board now measures the actual rows area and a real row height, and fits as many whole flights per page as the space allows.
- 1ページに表示する便数の計算を修正。従来はウィンドウ高さから固定値を引く見積もりで、ヘッダーが小さくなっても1便しか表示されず空きが残っていた。行エリアの実寸と行の実高を測り、入るだけの便数を表示するようにした。

## [1.0.3] - 2026-11-12

- Made the 7-segment header clock smaller (digits 13×23 → 11×19 px, tighter spacing), saving both header height and width.
- ヘッダーの7セグメント時計を小さくし（数字 13×23 → 11×19 px、間隔も詰めた）、高さと横幅を節約した。

## [1.0.2] - 2026-11-12

- Tidied the board layout. The flight count moved from the footer into the column-header row (right end of the FILE line). In the narrow and mini tiers, rows are now a two-column grid: the language logo spans both lines on the left, and the file name and the time/remarks line start at the same horizontal position, instead of the name wrapping onto its own line and the time starting at a different offset.
- 表示領域を整理した。便数はフッターから列見出しの行（ファイル名の行の右端）へ移動。狭幅では行を2カラムのグリッドにし、ロゴを左に置いてファイル名と時刻・備考の書き始めの位置を揃えた。

## [1.0.1] - 2026-11-12

- Removed the big bilingual header title (到着案内 / ARRIVALS shown twice, swapped by UI language). The header now carries a single ARRIVALS label next to the 7-segment clock, so it no longer wraps onto two lines in a narrow sidebar.
- ヘッダーの大きな二言語タイトル（到着案内／ARRIVALS の併記）を削除し、ARRIVALS の一語だけにした。狭いサイドバーでも折り返さない。

## [1.0.0] - 2026-11-12

- First release. Both display modes over one data layer: the airport split-flap arrivals board (default) and the station LED dot-matrix departure board (`signboard.mode: led`), living as a section in the Explorer.
  - Split-flap: language-logo tiles, file names without extensions in UPPERCASE on fixed-width tiles (blank tiles never flip), last-modified times, remarks as a single word plate (ARRIVED / DELAYED / CANCELLED, Japanese or English by UI language), width tiers with two-tier restacking, page-flip paging with jump-to-updated-flight, and a 7-segment header clock with a blinking colon.
  - LED: train type from the language （特急/快速/普通/各停）, destination without extension, departure time = last modified, 遅延 blinking, closed tabs lingering as 運休， scrolling announcements, 4 trains per screen switching every 8 seconds, coverage-based dot sampling.
  - 100% local, no tracking, no dependencies.
- 初回リリース。フラップ式到着案内板と駅LED発車標の両モードを搭載し、エクスプローラーのセクションとして表示する。

## [0.3.3] - 2026-11-12

- LED glyph dot budget: kanji were melting because each glyph only had ~7-8 dots of height. Header, ticker, destination, chip and time glyphs now get ~9-11 dots (fonts and row heights scaled up together; the board is slightly taller). Latin names and times were already legible and stay so.
- LEDの文字のドット数を増やした（漢字1文字あたり縦7〜8ドット→9〜11ドット）。盤面は少し縦長になる。

## [0.3.2] - 2026-11-12

- LED rendering quality: dots are now lit by glyph coverage. The composed scene is downscaled with filtering (each dot averages its block) instead of sampling a single centre pixel, so thin strokes stop dropping out and letterforms — including the type-chip labels — hold together; partially covered dots render dimmer, like a real LED matrix. The smaller readback also lowers the per-frame cost.
- LEDのドット化をカバレッジ方式に変更。細い線が抜け落ちなくなり、種別チップの文字も崩れにくくなった。

## [0.3.1] - 2026-11-12

- LED mode layout fix (from real-machine screenshots): the first LED layout reused the wide mock's font sizes on a fixed 76-dot stage, so at Explorer widths the destination collapsed to ~2 characters and the type-chip label spilled out of its chip. Layout is now defined in dot units with two size sets — at narrow widths the chip, time and status zones shrink first — and the destination width is computed from the space actually left. The dot column count adapts to the view width, and the announcement ticker moved directly under the header so it is not cut off in short sections.
- LEDモードのレイアウトを修正: 行先の幅を実測ベースにし、細幅ではチップ／時刻／状態を先に縮める2段階サイズに。テロップはヘッダー直下へ移動。

## [0.3.0] - 2026-11-12

- Phase 2: LED mode. Set `signboard.mode` to `led` and the same tabs render as a station dot-matrix departure board — train type from the language （特急/快速/普通/各停）, destination without extension, departure time = last modified, 遅延 blinking, closed tabs linger as 運休， and a scrolling announcement line (on save: 「まもなく ○○ が到着します」). Screens of 4 trains switch every 8 seconds and jump to the screen of a train that just changed. Changing the setting swaps the renderer live.
- The Explorer section is now named "Signboard".
- Flap board: Latin file names are shown in UPPERCASE, like real split-flap character wheels (mixed case read as two different fonts).
- Phase 2: LEDモードを追加（`signboard.mode: led`）。セクション名を "Signboard" に変更。フラップ盤面の英字を大文字化。

## [0.2.0] - 2026-11-12

- Moved the board from its own activity-bar container into the Explorer as a section, so it stays visible while opening files (the board is for peripheral viewing, not for visiting). Users can still drag the section to the secondary side bar or panel.
- 盤面を専用コンテナからエクスプローラーのセクションへ移設。ファイルを開く作業をしながら眺められるようにした。

## [0.1.0] - 2026-11-11

- Initial Phase 1 build: data layer over VS Code tabs + split-flap arrivals board in a sidebar view.
  - Rows follow tab order; language-logo tiles; file names without extensions on fixed-width flap tiles (blank tiles never flip); last-modified times; remarks as a single word plate (ARRIVED / DELAYED / CANCELLED, Japanese or English by UI language).
  - Save / edit / open / close / reorder events flap accordingly; closed tabs linger as CANCELLED.
  - Width tiers (wide single line, narrow/mini two-tier restack, middle-truncated names) and height paging (whole-board page flips every 18s, jump to the page of a flight that just changed).
  - 7-segment LED header clock with a colon blinking every second.
  - `signboard.mode` setting scaffold (led / auto fall back to flap until Phase 2 / 3).
- 初版（Phase 1）: データ層とフラップ式到着案内板を実装。
