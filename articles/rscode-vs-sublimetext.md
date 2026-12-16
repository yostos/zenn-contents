---
title: "Rust製VS Code互換エディタ「RSCode」は速いのか？Sublime Textとの比較"
emoji: "⚡"
type: "tech"
topics: ["rscode", "sublimetext", "editor", "rust", "benchmark"]
published: true
published_at: 2026-12-17 08:30
---

![Cover](/images/rscode-vs-sublimetext/cover.webp)

:::message
この記事は [codedchords.dev](https://codedchords.dev/blog/2026/12/rscode-vs-sublimetext/) からの転載です。
:::

Visual Studio Code（VS Code）は、いまやエディタのデファクトスタンダードです。ただし、Electron製であることから、パフォーマンスには以前から不満の声があります。

そこへ、Rust製で高速なVS Code互換のエディタ「RSCode」が登場したので、試してみました。とはいえ、私はVS Codeが好きではなく、ログの確認にはSublime Textを使っています。そこで、いつものSublime Textと比べてみることにしました。

測定には、配布版1.151.0.1（アプリ上の表示は1.151.0）を使いました。

## RSCodeとは

RSCodeは、VS CodeをRustで作り直したエディタです（[公式サイト](https://rscode.app/)、[GitHub](https://github.com/rokartur/rscode)）。VS CodeはElectronの上で動くため、ブラウザのChromiumを丸ごと抱えて、起動が遅く、メモリも多く使います。RSCodeは、画面やエディタ本体、各種サービスをRustで実装し（UIはRust製のフレームワークGPUI）、拡張機能はBun上のVS Code拡張機能ホストで動かす設計です。公式サイトは、VS Codeと比べて「1秒未満で開き、メモリは6分の1」とうたっています。

見た目、キーバインド、設定、拡張機能のAPIはVS Codeと同じで、拡張機能は書き換えずに動くとされています（今回のテストでは、拡張機能を入れていません）。拡張機能は、MicrosoftのMarketplaceではなく、Open VSXから入手します。AI機能、テレメトリ、リモート接続は含まれません。

完全な互換ではありません。測定した版の[README](https://github.com/rokartur/rscode/blob/v1.151.0.1/README.md)によれば、移植の対象の442の部品のうち、411がVS Codeと一致し、31に差が残っています。

開発者は、個人のArtur Rokさんで、Microsoftとは無関係です。以前の名前は「VSRustium」で、リリース履歴は短く、新しいプロジェクトです。無料のオープンソース（Apache-2.0）で、macOS、Linux、Windowsに対応しています。

:::message alert
入手先は、[公式サイト](https://rscode.app/)か[GitHubのリリースページ](https://github.com/rokartur/rscode/releases)です。類似の名前で `rscode.dev` と `rscode.org` がありますが、無関係のサイトです。ファイルをダウンロードしないよう注意してください。
:::

## テスト内容

2 GBのログを使い、「開く」「末尾へ移動する」「保存する」という3つの操作の時間を、RSCodeとSublime Textで個別に計りました。あわせて、メモリとCPUの使用状況も記録しました。

測定環境と対象ファイルは、次のとおりです。

- マシン: Apple M3 Max、メモリ36 GB、macOS 27.2.1
- 対象ファイル: 20億バイト（2,000万行）のテキスト
- 比較対象: RSCode 1.151.0、Sublime Text Build 4215

ログはASCIIで、改行はLF、1行は改行込みで100バイトにそろえました。各回とも、空のエディタを起動しておき、測定用のコピーを一度最後まで読み出して（OSのキャッシュに載せて）から、エディタに開くよう指示しました。アプリの起動時間は含みません。

測った項目は、次の7つです。

- 空のウィンドウで起動して30秒後のメモリ使用量
- 先頭行が見えてから30秒後のメモリ使用量
- タブを閉じて30秒後のメモリ使用量
- 開いて落ち着いた後、60秒間の待機CPU（平均）
- 開く指示から先頭行が見えるまでの時間、およびCPU使用率が落ち着くまでの時間（先頭行の表示後、エディタの関連プロセスの合計が5%未満の状態が3秒続いた区間の始まり。1コア分が100%）
- 末尾へ移動する操作をしてから、末尾行が見えるまでの時間
- 保存の操作をしてから、ファイルが20バイト増え、追加した20文字が末尾で読めるまでの時間（約0.1秒ごとに確認。ディスクへの書き込みの完了までは測っていません）

メモリ使用量の比較には、macOSの物理フットプリントを使いました。プロセスごとのRSSを合計すると、共有領域を重複して数えることがあるため、RSSの合計は参考値としました。

測定は、RSCode、Sublime Text、Sublime Text、RSCodeの順に、各エディタ2回ずつ、計4セッション行いました。

## テストの自動化

測定は、キー入力、録画、メモリの採取、画面の文字の読み取りを、すべてスクリプトで自動化しました。手で測ると、ストップウォッチの誤差が、測りたい差（数十ミリ秒）より大きくなるためです。

エディタの起動から終了までを、1セッションとします。流れは次のとおりです。

1. 起動して30秒待つ
2. ファイルを開き、表示とCPUの安定を確認して、メモリを測定する
3. 60秒間の待機CPUを測定する
4. 末尾へ移動する
5. 貼り付けて保存する
6. タブを閉じて、30秒後にメモリを測定する
7. 終了する

キー入力は、Swiftで作った小さなコマンド（`perfctl`）が、macOSのイベントとして送ります。押した瞬間の時刻（単調増加の時計）を記録しておき、あとで動画のコマと突き合わせます。

```swift:perfctl.swift
func pressKey(_ name: String, _ mods: [String]) throws -> UInt64 {
    guard let code = keyCodes[name] else { throw Err("unknown key \(name)") }
    let down = CGEvent(keyboardEventSource: eventSource, virtualKey: code, keyDown: true)!
    let up = CGEvent(keyboardEventSource: eventSource, virtualKey: code, keyDown: false)!
    let f = flags(mods)
    down.flags = f   // 修飾キーの状態はイベントの flags だけで伝える
    up.flags = f
    let t = nowNs()  // 押す直前の時刻を記録する
    down.post(tap: .cghidEventTap)
    usleep(8000)
    up.post(tap: .cghidEventTap)
    return t
}
```

録画した動画の時刻と、キーを送った時刻は、別の時計です。2つを合わせるため、画面の右上に小さな四角を出し、録画の開始直後と終了直前に、黒から白へ切り替えます。動画の中で白に変わったコマが、イベント側の「白にした時刻」と対応します。

```swift:perfctl.swift
    case "flash":
        // 黒が続いた後に白へ切り替え、hold_ms 後に黒へ戻す
        let blackMs = c["black_ms"] as? Int ?? 200
        let holdMs = c["hold_ms"] as? Int ?? 500
        _ = setSync(white: false)
        usleep(UInt32(blackMs * 1000))
        let tw = setSync(white: true)
        usleep(UInt32(holdMs * 1000))
        let tb = setSync(white: false)
        return ["t": tw, "t_black": tb]
```

開始直後の光で時計を合わせ、終了直前の光は、動画の長さがイベントの時間と合っているかの確認に使っています。ずれは、全セッションで最大でも約9 ms（1コマの約半分）でした。

画面の文字は、録画からFFmpegで画像を取り出し、Tesseractで読み取りました。まず3コマおきに調べ、マーカーを見つけたら、飛ばした直前のコマも読み直します。こうして、先頭の `BEGIN-MARKER` と末尾の `END-MARKER` が初めて読めたコマを特定しました。縦に長い画像を一度に読ませると精度が落ちるため、本文を高さ260ピクセル以下の帯に分け、24ピクセルずつ重ねて読んでいます。

動画は60 fpsなので、1コマは約16.7 msです。17 msより小さい差は、優劣と呼ばないことにしました。

## テスト結果

次の表は、各エディタの2回の平均です。

| 項目                           |    RSCode | Sublime Text |
| ------------------------------ | --------: | -----------: |
| 開く指示から先頭行が見えるまで |  14.08 秒 |     26.24 秒 |
| 開く指示からCPUが落ち着くまで  |  15.91 秒 |     26.29 秒 |
| 移動の指示から末尾が見えるまで |     57 ms |       196 ms |
| 保存の指示から保存が終わるまで |    705 ms |     3,947 ms |
| 空のウィンドウで30秒後のメモリ |   161 MiB |      140 MiB |
| 先頭行の表示から30秒後のメモリ | 3,913 MiB |    4,493 MiB |
| 閉じた30秒後のメモリ           | 1,544 MiB |    2,155 MiB |
| 待機CPU（60秒平均）            |   0.634 % |      0.296 % |

表のメモリとは別に、開く直前から先頭行の表示の30秒後まで、約0.1秒ごとに各プロセスのRSSを合計しました。そのピークは、RSCodeが約10.6 GiB、Sublime Textが約4.5 GiBでした。RSCodeでピークが来たのは、開き始めて約5秒後で、先頭行が見える約9秒前です。RSSの合計には、プロセス間で共有する領域が重複して含まれ得るので、物理メモリを何倍使ったかまでは分かりません。

## 評価とまとめ

RSCodeは、特に、①ファイルを開く速さ、②末尾へ移動する速さ、③保存の速さ、④ファイルを開いた後のメモリ使用量の4項目で、Sublime Textを上回りました。

一方、待機中のCPU使用率と、空のウィンドウで30秒後のメモリ使用量は、Sublime Textのほうが少ない結果でした。とはいえ、絶対値で見ると、どちらも差はわずかです。

ただし、現状ではPage Downが機能しないなど、基本的なところでまだ安定していないという印象です。いずれにしても、安定しているSublime Textを置き換えるほどではありません。

AIエージェントを使ってレガシーシステムを移植するサービスを、各社が立ち上げています。この流れから見ても、RSCodeは興味深い事例です。READMEによれば、AIエージェントによる移植の作業記録は、2026年11月23日から12月11日までの約3週間分です。

AIエージェントによる開発が、性能の面で実用的な水準に届きうることを示す例だと思います。一方でまだ基本的な操作には問題が残っています。移植だけでなく、移植後の安定した保守も、AIエージェントで続けていけるのでしょうか。こうしたサービスを提供する各社も、この点を注視するとよいと思います。
