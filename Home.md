- This is an unofficial binary distribution of a multi-language platform version. Currently supported languages ​​are English, Japanese, Simplified Chinese, Traditional Chinese and Korean.
- ここでは非公式マルチランゲージプラットホーム バージョンのバイナリー配布を行っています。現在の対応言語は英語、日本語、簡体字、繫体字、ハングルです。
- 这里我们提供了多语言平台版本的非官方二进制分发版。目前支持的语言有英语、日语、简体中文、繫体中文、韩语。
- 여기에서는 비공식 멀티 랭귀지 플랫폼 버전의 바이너리 배포를 실시하고 있습니다. 현재의 대응 언어는 영어, 일본어, 간체 중국어, 번체 중국어, 한국어.

This site is only available in Japanese.

***

Windows is 3.5.3(Latest 2025/10/12)<br>
Intel Mac is 3.5.3(Latest 2025/10/12)<br>
x64 Linux is 3.5.2(Latest 2025/8/5)<br>
3.5.2よりリモートタグの削除に対応するようになりました。ただし削除する際にはどギツイメニューで強く念を押します。

Linux版のAppImage作成は3.5.2よりAppImageToolからelectron-builderに変更になりました。このためショートカットのDescriptionの多言語はとりやめになりました。

Linux版は一部のグラフィックドライバの不安定さによるローカルストレージの書き込み不能になるトラブル対策のためGitHub Desktop上でのハードウェアアクセラレーションを禁止にしています。

GitHub Copilotサポートが受けられるようになりました。Freeでお使いの方は、GitHub上で、Copilot Freeを有効にすると、コミットタイトルと概要を英語メッセージで仮出力してくれるようになります。企業アカウントをお使いの方は、Copilot Freeを使用してよいか必ず上司かIT担当に問い合わせください。会社によっては、たとえメッセージであってもAI生成を認めていない可能性があります。なおProかPro+、Businessが提供されているなら、そちらを有効にすれば自動的に対応されます。ただし1クエリー分のコストは発生することにご注意ください。

Windows/Mac/Linux版(Windows10とMacOS Monterey、Garuda Linux Dragonized 最新版で確認済み)<br>
https://github.com/yasuking0304/desktop/tree/main

インストーラー Windows版(Windows x64版)<br>
https://drive.google.com/file/d/1EY6c2QdhyjasrxgBMgbdUwlNF2hN8aHE/view?usp=drive_link

**※Mac版OneDriveからの提供です**<br>
インストーラー Mac版(MacOS x64版)<br>
https://1drv.ms/u/c/fa41b5f1e3d42cf5/EfUs1OPxtUEggPqkUQAAAAABVt4rmUD8_lbla7jT_sb3rw

※ MacOS 版は、インストール後に同梱してある「[setenv_lang_macos.sh](https://github.com/yasuking0304/SetEnv-Lang-MacOS/blob/main/setenv_lang_macos.sh)」を実行してください。<br>
実行は一回だけでOKです。実行しない場合、メニューが日本語化されません。

※ For the MacOS version, please execute the included "setenv_lang_macos.sh" after installation. You only need to run it once.

インストーラー Linux x64版(AppImage)<br>
https://drive.google.com/file/d/1I_0-SPXuSJNAJe4-J0xiYPIGjgYhL8U5/view?usp=drive_link

また多言語を利用するのであれば、下記コマンドを実行することをお勧めします。一方はファイルパス256文字以上の対応、もう一方は日本語などのエスケープ処理の中止です。
```
git config --global core.longpaths true
git config --global core.quotepath false
```

***
- This is an unofficial binary distribution of a multi-language platform development version. Currently supported languages ​​are English, Japanese, Simplified Chinese, Traditional Chinese and Korean.
- ここでは非公式マルチランゲージプラットホーム developmentバージョンのバイナリー配布を行っています。現在の対応言語は英語、日本語、簡体字、繫体字、韓国語です。
- 这是一个非官方的多语言平台开发版本二进制分发版。目前支持的语言有英语、日语、简体中文、繫体中文、韩语。
- 여기에서는 비공식 멀티 랭귀지 플랫폼 development 버전의 바이너리 배포를 실시하고 있습니다. 현재의 대응 언어는 영어, 일본어, 간체자, 견체자, 한국어입니다.

非公式独自機能として、リモートにプッシュ済みのタグを削除できるようになっています。ただし削除するにあたって注意文を確認してください。

Windows is 3.5.3(Latest 2025/10/12)<br>
Intel Mac is 3.5.3(Latest 2025/10/12)<br>
x64 Linux is 3.5.2(Latest 2025/8/5)<br>

Windows版(Windows x64版)<br>
https://drive.google.com/file/d/1e8EFT0gEsGyr8pnmcrMlU7do8LxPPiOI/view?usp=drive_link

**※Mac版はOneDriveでの公開です**<br>
Mac版(MacOS x64版)<br>
https://1drv.ms/u/c/fa41b5f1e3d42cf5/EfUs1OPxtUEggPqlUQAAAAABh4YIIF-5EnE6StETRb68IQ

※ MacOS 版は、インストール後に同梱してある「[setenv_lang_macos.sh](https://github.com/yasuking0304/SetEnv-Lang-MacOS/blob/main/setenv_lang_macos.sh)」を実行してください。<br>
実行は一回だけでOKです。実行しない場合、メニューが日本語化されません。

※ For the MacOS version, please execute the included "setenv_lang_macos.sh" after installation. You only need to run it once.

Linux x64版(AppImage)<br>
https://drive.google.com/file/d/1giAa0dszSBCw77HKuwWpLgXt454UNH-9/view?usp=drive_link

deb版リリースは検討中です。

Windows ARM版、MacOS ARM版、Linux ARM版のバイナリ配布予定はありません<br>

***

以下ドキュメント

[I tried made a multilingual platform for GitHub Desktop](https://github.com/yasuking0304/desktop/wiki/I-tried-made-a-multilingual-platform-for-github-desktop)

[GitHub Desktopのビルド環境作成について](https://github.com/yasuking0304/desktop/wiki/GitHub-Desktop%E3%81%AE%E3%83%93%E3%83%AB%E3%83%89%E7%92%B0%E5%A2%83%E4%BD%9C%E6%88%90%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)


[未翻訳のファイルを翻訳プラットフォームに対応するための手順](https://github.com/yasuking0304/desktop/wiki/%E7%BF%BB%E8%A8%B3%E3%81%97%E3%81%9F%E3%81%84%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%81%AE%E4%BF%AE%E6%AD%A3)
