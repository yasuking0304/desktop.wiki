- This is an unofficial binary distribution of a multi-language platform version. Currently supported languages ​​are English, Japanese, Simplified Chinese, Traditional Chinese and Korean.

※Sorry, but my home Mac is broken, so it's going to be hard to provide the binaries for a while.

- ここでは非公式マルチランゲージプラットホーム バージョンのバイナリー配布を行っています。現在の対応言語は英語、日本語、簡体字、繫体字、ハングルです。
- 这里我们提供了多语言平台版本的非官方二进制分发版。目前支持的语言有英语、日语、简体中文、繫体中文、韩语。
- 여기에서는 비공식 멀티 랭귀지 플랫폼 버전의 바이너리 배포를 실시하고 있습니다. 현재의 대응 언어는 영어, 일본어, 간체 중국어, 번체 중국어, 한국어.

※申し訳ありませんが、自宅のMac故障のため、しばらくバイナリ提供は難しい状況です。

Fix translation for Simplified Chinese. Special thanks [MrXiaoM](https://github.com/MrXiaoM).

Install Packages is here.

Windows is 3.7.2(Latest 2026/12/07)<br>
https://github.com/yasuking0304/desktop/releases/download/original-3.7.2/GitHubDesktopSetup-x64.exe

x64 Linux is 3.7.2(Latest 2026/12/07)<br>
https://github.com/yasuking0304/desktop/releases/download/original-3.7.2/GitHubDesktop-linux-x86_64-3.7.2.AppImage

※The Linux version is distributed as an AppImage, but because it needs to be registered with MIME types, please install it using AppImageLauncher or Gear Lever. If you run it on its own, you won’t be able to return to GitHub Desktop after signing in.

※Linux版は、AppImageで配布はしていますが、MIMEへの登録が必要な関係上、AppImageLauncherか、Gear Leverを使用してインストールしてください。単独実行ではサインイン後にGitHub Desktopに戻ってくることができません。

※The Linux version hasn’t updated Electron from the outdated 37.10.3. This is a makeshift solution to get the feature that displays the menu at the top like on macOS working in KDE.

※Linux版は、electronのバージョンを期限切れの 37.10.3 からアップデートしていません。これは KDE でMac OSのようにメニューを上部に表示する機能を動作させるためバージョンがver.37止まりのための苦肉の策です。

Intel Mac is 3.7.0(Latest 2026/11/25)<br>
https://github.com/yasuking0304/desktop/releases/download/original-3.7.0/GitHub.Desktop-x64.zip

※ For the MacOS version, please execute the included "setenv_lang_macos.sh" after installation. You only need to run it once.

※ MacOS 版は、インストール後に同梱してある「[setenv_lang_macos.sh](https://github.com/yasuking0304/SetEnv-Lang-MacOS/blob/main/setenv_lang_macos.sh)」を実行してください。<br>
実行は一回だけでOKです。実行しない場合、メニューが日本語化されません。

***
This site is only available in Japanese.

3.7.0より、MacおよびLinuxでMacのようにボタンを配置している場合、ダイアログメッセージをMacのように表示するテスト中です。Linuxでは gnomeのツールである、gsettings が導入されていることが前提です。現在 CuteFish と Garuda Linux Drag0nized で確認済みです。

3.5.7よりコミットのCopilot使用時の多言語対応とConventional Commits形式出力の設定が追加されました。<br>
Fix translation for Simplified Chinese. Special thanks [MrXiaoM](https://github.com/MrXiaoM).

2026年1月8日より、パッケージ配布は Github リリースパッケージで行うように修正しました。

3.5.4よりWindows版で260文字以上の対応と、アジア圏対策として文字エスケープの無効オプションが設定に追加されました。

3.5.2よりリモートタグの削除に対応するようになりました。ただし削除する際には強い警告メニューで強く念を押します。

3.5.2よりGitHub Copilotサポートが受けられるようになりました。Freeでお使いの方は、GitHub上で、Copilot Freeを有効にすると、コミットタイトルと概要を出力してくれるようになります。企業アカウントをお使いの方は、Copilot Freeを使用してよいか必ず上司かIT担当に問い合わせください。会社によっては、たとえメッセージであってもAI生成を認めていない可能性があります。なおProかPro+、Businessが提供されているなら、そちらを有効にすれば自動的に対応されます。ただし1クエリー分のコストは発生することにご注意ください。

Windows/Mac/Linux版(Windows10(ESU)とMacOS Sequoia、Garuda Linux Dragonized 最新版で確認済み)<br>

***

以下ドキュメント

[I tried made a multilingual platform for GitHub Desktop](https://github.com/yasuking0304/desktop/wiki/I-tried-made-a-multilingual-platform-for-github-desktop)

[GitHub Desktopのビルド環境作成について](https://github.com/yasuking0304/desktop/wiki/GitHub-Desktop%E3%81%AE%E3%83%93%E3%83%AB%E3%83%89%E7%92%B0%E5%A2%83%E4%BD%9C%E6%88%90%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)


[未翻訳のファイルを翻訳プラットフォームに対応するための手順](https://github.com/yasuking0304/desktop/wiki/%E7%BF%BB%E8%A8%B3%E3%81%97%E3%81%9F%E3%81%84%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%81%AE%E4%BF%AE%E6%AD%A3)
