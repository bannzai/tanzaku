# AGENTS.md

## 要件と方向性

- `documents/PROJECT.md` が要件 (機能・対象外・設計上の決定) の正。機能を足す・変える前に読む
- `documents/DIRECTION.md` が判断の根拠 (仮説・判定基準・決めたこと・agent に任せること)。ここに無い問いは「agent に任せること」に従って決め、「決めたこと」に追記する

## 検証方法

ビルド・テスト・Simulator・ブラウザ・macOS アプリをどのマシンで動かすかは、このリポジトリでは決めず、ユーザー設定 (`~/.claude/CLAUDE.md` と、verify skill `~/.claude/skills/verify/SKILL.md` の「実行場所の判定」、ios-simulator skill `~/.claude/skills/ios-simulator/SKILL.md` の Phase 1、macos-simtunnel skill `~/.claude/skills/macos-simtunnel/SKILL.md` の Phase 1) に従う。下は、このリポジトリに固有の入口だけを書く。

| 使う時 | 入口 |
| --- | --- |
| GitHub Actions でビルドとユニットテストを流す時 | `.github/workflows/ci.yml` (`macos-26` ランナーで `make build-macos`・`make build-ios`・`make test`)。PR の push では動かないため、ブランチを push して `gh workflow run ci.yml --ref <ブランチ>` で起動し、このコマンドが出力する run の URL の末尾の ID で `gh run view <run ID>` と失敗時の `gh run view <run ID> --log-failed` で結果を見る。マージの前には `auto-merge-pr.sh` が PR の head で起動して成功を確かめる |
| simtunnel で macOS アプリの画面・挙動を確かめる時 | `/macos-simtunnel` skill。GitHub Actions の macOS ランナーのデスクトップでアプリを動かし、tailnet 経由で操作・撮影する (起動の手順は「画面の確認」) |
| simtunnel で iOS アプリの画面・挙動を確かめる時 | `/ios-simulator` skill。GitHub Actions の macOS ランナーの iOS Simulator でアプリを動かし、tailnet 経由で操作・撮影する (起動の手順は「画面の確認」) |
| webtunnel で公開サイト (`docs/` の LP・法務ドキュメント) の表示を確かめる時 | `/webtunnel` skill。GitHub Actions の Linux ランナーの Chromium で `docs/` を開く (起動の手順は「画面の確認」) |

リポジトリが private / internal に変わった場合は、GitHub-hosted の macOS ランナーが課金対象になるため、CI の macOS ランナーと simtunnel を使わない。webtunnel は caller リポジトリの visibility を問わない。Devin の macOS セッションを使う時の入口は `/devin-macos-e2e` skill。

GitHub Actions のランナー (CI・simtunnel・webtunnel) では確かめられない項目: Touch ID の実機認証、ローカルにしか無い Claude Code / Claude Desktop からの MCP 接続、アクセシビリティ権限を与えた状態の貼り付け。

### Makefile

| コマンド | 内容 |
| --- | --- |
| `make` (= `make macos`) | Release ビルドを `/Applications/Tanzaku.app` に配置する。引数なしの `make` の実行対象で、開発者が手で動作確認する時の入口 (検査・テストは含めない)。開発者が普段使う `/Applications/Tanzaku.app` を消して置き換える (`Makefile` の `macos` target) ため、agent の検証には使わない |
| `make build-macos` | macOS アプリのビルド (`-derivedDataPath tmp/DerivedData`) |
| `make build-ios` | iOS アプリのシミュレータ向けのビルド |
| `make test` | `scripts/ios/resolve_device.sh` のテストと、macOS アプリ・iOS アプリ (iPhone 17 のシミュレータ。`IOS_TEST_DESTINATION` で変えられる)・`TanzakuKit` のユニットテスト (Swift Testing) |
| `make verify` | `build-macos`・`build-ios`・`test` を順に実行する (CI の `.github/workflows/ci.yml` と同じ検査) |
| `make macos-debug` | Debug ビルドを `/Applications/Tanzaku.app` に上書き配置する。開発者メニュー (見本データの削除等) のような Debug ビルドにしか無い操作を普段使いのデータに対して行う時の一時的な手段で、終わったら `make macos` で Release に戻す。開発者が普段使う `/Applications/Tanzaku.app` とそのデータに対して動くため、agent の検証には使わない |
| `make ios-device` | つないだ iPhone に iOS アプリ (キーボード・共有の拡張を含む) の Debug ビルドを入れる。接続中の実機が 1 台ならそれに入れ、0 台・2 台以上の時は止まる。`DEVICE=<UDID か名前>` で入れる先を指定できる。起動はしない。開発者が手で動作確認する時の入口で、開発者の iPhone のアプリを置き換えるため、agent の検証には使わない |
| `make dmg` | Developer ID で署名・公証・staple した Mac 版の DMG を `tmp/distribution/Tanzaku-<版>.dmg` に作る (「Mac 版のリリース」) |
| `make clean` | `tmp/DerivedData` を消す |

CI はランナーに署名 ID が無いため `SIGNING_FLAGS` を ad-hoc 署名で上書きし、iCloud の entitlement を外したファイルで署名する (`TANZAKU_ENTITLEMENTS_FILE_SUFFIX=WithoutICloud`。`.github/workflows/ci.yml`)。simtunnel の `DebugUnsigned` 構成も同じファイルを使う。そのため CI・simtunnel のアプリは iCloud と同期しない。同期 (CloudKit) を確かめるのは、チームの署名でビルドしたアプリだけ (`documents/data-model.md`「CloudKit のスキーマ」)。

### 画面の確認

simtunnel・webtunnel を使う時の入口:

- 検証するブランチを先に push する。セッションは `--ref` のブランチの push 済みの先端をビルドし、`--ref` を省くと `main` をビルドする
- macOS アプリ: `SIMTUNNEL_REPO=bannzai/tanzaku SIMTUNNEL_WORKFLOW=macos-app-session.yml ~/ghq/github.com/bannzai/simtunnel/local/simtunnel up <セッション名> --ref <ブランチ> --wait` で `.github/workflows/macos-app-session.yml` を起動し、`/macos-simtunnel` skill の `scripts/macos-wda.sh` で操作・撮影する。runner には署名 ID が無いため `DebugUnsigned` 構成 (署名しない Debug) をビルドする
- iOS アプリ: `SIMTUNNEL_REPO=bannzai/tanzaku ~/ghq/github.com/bannzai/simtunnel/local/simtunnel up <セッション名> --ref <ブランチ> --device <デバイス名> --wait` で `.github/workflows/simulator-session.yml` を起動し、`/ios-simulator` skill の `scripts/ios-wda.sh --session <セッション名>` で操作・撮影する。iPhone は既定の `iPhone 17`、iPad は `--device 'iPad Pro 11-inch (M5)'` を渡す。runner には署名 ID が無いため `DebugUnsigned` 構成をビルドする
- 公開サイト: `WEBTUNNEL_REPO=bannzai/tanzaku ~/ghq/github.com/bannzai/webtunnel/local/webtunnel up <セッション名> --ref <ブランチ> --wait` で `.github/workflows/browser-session.yml` を起動し、`/webtunnel` skill の手順で agent-browser から操作・撮影する
- セッション名は `tanzaku-<worktree 名>` (macOS アプリは末尾に `-mac`、iOS アプリは `-ios`、公開サイトは `-web`)。セッション名は tailnet のホスト名になり、別リポジトリのセッションと衝突させない
- 確認が終わったら `up` と同じ環境変数で `down <セッション名>` を実行して閉じる。macOS ランナーの並列数は CI と共有する
- 到達しにくい状態 (課金状態・大量のスニペット・認証の失敗) は Debug ビルドの開発者メニューで作る。iOS アプリの開発者メニューは一覧の右上のメニューにあり、見本のスニペットの投入・全削除・ライトとダークの切り替えを持つ。ロケールの切り替えのように起動前に効かせる設定は `macos-wda.sh session` / `ios-wda.sh launch` の `--arg` (例: `--arg -AppleLanguages --arg '(ja)'`) で渡す
- simtunnel / webtunnel は Secrets の `TS_OIDC_CLIENT_ID` / `TS_OIDC_AUDIENCE` の登録が要る

## Mac 版のリリース

Mac 版は Developer ID で署名・公証した DMG を GitHub Releases に置き、Sparkle で更新を届ける。`.github/workflows/release.yml` が tag (`v<版>`) の push で、`make dmg` (Developer ID 用の provisioning profile の用意、DMG の署名・公証・staple。`xcrun stapler validate` と `spctl --assess` の結果は step「Build, notarize, and staple the DMG」のログに出る)、tag の GitHub Releases への DMG の配置、main の `docs/appcast.xml` への版の追加 (`scripts/macos/update_appcast.sh`) と push を行う。アプリは `Tanzaku/Info.plist` の `SUFeedURL` の appcast を読む。

- 版を出す: `project.pbxproj` の `MARKETING_VERSION` を上げる PR をマージし、`git fetch origin main` → `git tag v<版> origin/main` → `git push origin v<版>`。Mac の `CFBundleVersion` は `MARKETING_VERSION` と同じ値で、Sparkle はこの値で版を比べる。tag と `MARKETING_VERSION` が違うと workflow は止まる
- 確かめる: `gh run watch` で workflow を待ち、`gh release view v<版>` で DMG、`curl -fsSL https://bannzai.github.io/tanzaku/appcast.xml` で appcast の版を見る
- Secrets: `DEVELOPER_ID_APPLICATION_P12_BASE64` / `DEVELOPER_ID_APPLICATION_P12_PASSWORD` (チーム `TQPN82UBBY` の Developer ID Application の証明書と秘密鍵の .p12)、`ASC_API_KEY_ID` / `ASC_API_KEY_ISSUER_ID` / `ASC_API_KEY_P8_BASE64` (notarytool と provisioning profile を用意する App Store Connect API の認証。`fastlane/Fastfile` と同じキー)、`SPARKLE_PRIVATE_KEY` (更新の署名の EdDSA の秘密鍵。公開鍵は `Tanzaku/Info.plist` の `SUPublicEDKey`)。登録は `bash scripts/macos/register_release_secrets.sh <.p12 のパス>` (.p12 はキーチェーンアクセスで証明書を書き出したもの)
- provisioning profile: アプリは iCloud (CloudKit) と push の entitlement を持つため、`scripts/macos/install_developer_id_profile.rb` が App Store Connect API で Developer ID 用の profile「Tanzaku Developer ID」を用意して署名に使う。App ID `com.bannzai.tanzaku` の capability を変えて profile が無効になった時はスクリプトが止まるため、`ASC_API_KEY_*` を環境変数に入れて `ruby scripts/macos/install_developer_id_profile.rb --certificate-sha1 <証明書の SHA-1> --recreate` で作り直す (SHA-1 は `security find-identity -v -p codesigning` の Developer ID Application の行)
- 版を出す前に、CloudKit の開発の環境のスキーマを本番へ反映する (`documents/data-model.md`「CloudKit のスキーマ」)。Developer ID の版は本番の環境を使う
- Sparkle の秘密鍵は bannzai の Mac のログインキーチェーンの Sparkle の account `tanzaku` にある。失うと配布済みのアプリへ更新を届けられなくなる (アプリは `SUPublicEDKey` と対の鍵で署名した更新しか受け入れない) ため消さない
- ローカルで DMG を作る: `ASC_API_KEY_*` を環境変数に入れ、キーチェーンにチームの Developer ID Application の証明書がある Mac で `make dmg`

## Xcode プロジェクト

- `Tanzaku.xcodeproj` がプロジェクト構成の唯一の正。変更は Xcode の GUI か `project.pbxproj` の直接編集で行う
- `xcodegen generate` を実行しない。`project.yml` をリポジトリに置かない。機械検査は `~/.agents/skills/create-new-app/scripts/check-setup.sh` の `xcode-project-source` 項目

<!-- ai-review-config begin -->
<!--
このブロックは自動生成です。直接編集せず、テンプレートを更新してから再生成してください。
内容は AI コードレビュー時の挙動指示であり、コードベース自体への規約ではありません。
-->

## レビュー時の応答スタイル

- 応答は日本語で行う

## レビュー範囲外

以下は自動レビューで指摘しない (別の検出経路があるため):

- コンパイルエラー・型エラー (ローカル/CI のビルドで検出される)
- Lint/フォーマット違反 (リンター・フォーマッターで検出される)
<!-- ai-review-config end -->
