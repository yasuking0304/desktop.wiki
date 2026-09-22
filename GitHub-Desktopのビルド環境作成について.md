This site is only available in Japanese.

***

### 開発動作環境
#### Windows版 
Windows 10(22H2)以降 64bitのみ 最低RAM 8GB以上

#### MacOS版 
MacOS Sonoma(14)以降 最低RAM 8GB以上

#### Linux版 
Arch Linuxとその派生、Debianとその派生、Ubuntu22以降 64bitのみ 最低RAM 8GB以上

### node.jsのインストール
※注意
2025年5月現在、node.jsの最新版はバージョン24、LTSは24.21で、GiHub Desktop 開発環境は3.5.5 からバージョン22.23までが対象になった。

このため、node.jsを最低でもバージョン22.14にアップグレードが必要となる。

一番簡単なのは、npmからnをインストールして任意のnode.jsを導入する方法。以下にコマンドを記載しておく(macとLinuxで有効)。
```
sudo npm install -g n
n ls-remote
sudo n 22.23.1
```
Windowsでは n が使えないので、公式ページからLTS版をダウンロードするか、下記ページを開き、x64 msiインストーラを選択してダウンロードして、実行

https://nodejs.org/download/release/v22.14.0/


### Visual Studio Code、GitHub Desktop のインストール 
VS Codeの拡張機能のおすすめは以下の通り
- Japanese Language Pack for Visual Studio Code
- Markdown Preview Mermaid Support
- ESLint
- Sort lines

### Visual Studioのインストール(Windows)
MSストアからVisual Studio 2017以降をインストールする。Communityバージョンで構わない。
C++をインストールに含めること。

### XCodeのインストール(Mac)
Appleストアからxcodeを選択してインストールする

MacOSのバージョンが低い場合、Apple開発者ページのdownloadから、任意のxcodeのバージョンを選択。
https://developer.apple.com

Xcode Command Line Tools も必要なのでインストールする。
```
xcode-select --install
```

### Yarnのインストール
npmからのインストールが簡単だと思う
```
sudo npm yarn install -g
```
なお、Macで
```
xcrun: error: invalid active developer path (/Library/Developer/CommandLineTools), missing xcrun at:
```
のようなエラーが出た場合、xcodeのバージョンが古いので最新にする必要がある(xcodeの新規インストールは2～3時間かかる場合もあるので注意)
```
xcode-select --install
```

### dpkgのインストール(Arch Linux系で、LinuxのAppImageパッケージを作成したい場合)
debian系か Ubuntu系であれば、おそらく初めから dpkg は入っていると思うが、Arch系 Linuxの場合、Octopi や pacman を使って dpkgをインストールしておく


### このリポジトリをGitHub Desktopを使ってクローンする
- Windows/Macの場合  
　<kbd><> Code ▼</kbd>ボタンをクリックし、開いたメニューから"Open GitHub Desktop"を選択

![WS000010](https://user-images.githubusercontent.com/111163564/191871952-9972e985-2d73-446b-a6b7-b9f7a2ba6de0.JPG)

- Linuxの場合  
　1. <kbd><> Code ▼</kbd>ボタンをクリックし、開いたメニューから HTTPS - "https://github.com/yasuking0304/desktop.git" 右横のコピーボタンをクリック<br>
　2. GitHub Desktop を開き、 メニューから Clone Reposiory を選択し、表示されたダイアログのテキストボックスに Ctrl + V でペーストする

![WS000017](https://github.com/yasuking0304/desktop/assets/111163564/aedbc2ec-89ed-491e-9bbc-dd64474c3097)

### i18nextとJSONファイル作成のためi8next-parserをインストールする(やらなくてよい)
```
yarn add i8next
yarn add --dev i8next-parser
```


### VSCode でこのフォルダを開く

### VSCodeの左上のペインを右クリックしてnpmスクリプトを実行できるようにしておく
![WS000009](https://user-images.githubusercontent.com/111163564/191872026-7d958c6f-a7bf-48b0-b985-de8a98dab4b5.JPG)

### ターミナルを開いて``yarn`` を実行する
10分くらい何やらインストールを始めるので、ひたすら待つ

### ビルドしてみる
NPMスクリプトから、``build:prod``を実行する(言語だけの修正ならdevを使う必要はない)
![WS000011](https://user-images.githubusercontent.com/111163564/191872357-74fc8604-174e-4c6a-9dbe-9a5c24770589.JPG)

Core i3、RAM 8M、普通の3.5インチハードディスクで 4分50秒くらい時間がかかる。

Core i5、RAM 16M、SSDでも4分20秒 かかるので、それほど環境に拘る必要はない。

とはいえ、RAM 4M ではビルドに失敗する。

### 動かす
NPMスクリプトから、``start:prod``を実行する(Macの場合、成果物を直接実行してもcliが実行されずメニューが日本語化されないので特に注意)

![WS000012](https://user-images.githubusercontent.com/111163564/191872660-341db72d-82e3-470b-86a3-216224836475.JPG)

### 既知の問題

**【現象1】**

Mac でビルドすると、メニューが英語のまま

【備考】

理由はこちら

https://github.com/yasuking0304/SetEnv-Lang-MacOS


**【現象2】**

独自ビルドしたアプリでサインインできない問題

設定画面→ダイアログからサインインしてブラウザが開いた後、応答がない。

ダイアログ上のキャンセルボタンは機能しないがダイアログ右上の×ボタンは効く。

【手順】

メニュー ファイル → オプション → アカウント でサインアウトして再度サインインする


【備考】

具体的にはここで止まっている

app\src\lib\stores\sign-in-store.ts

```TypeScript
  public async authenticateWithBrowser(): Promise<void> {
    const currentState = this.state

    if (!currentState || currentState.kind !== SignInStep.Authentication) {
      const stepText = currentState ? currentState.kind : 'null'
      return fatalError(
        `Sign in step '${stepText}' not compatible with browser authentication`
      )
    }

    this.setState({ ...currentState, loading: true })

    let account: Account
    try {
      log.info('[SignInStore] initializing OAuth flow')
      account = await askUserToOAuth(currentState.endpoint) /// ← ここで止まる
      log.info('[SignInStore] account resolved')
```
【原因】

ベータ版でビルドしたアプリは、GitHubには「GitHub Desktop」ではなく「The GitHub Desktop Development App」として認識される。

具体的には自分のGitHubページの
Settings → 左ペインの「Integrations」下にある Applications → 「Authorized OAuth Apps」タブで確認できる。

build:prodでビルドしても、 app -> package.json -> vesion に``test``の文字が含まれていたり、未知のバージョンの場合、GitHubサーバーにはDevelopmentで認識される。
![cap_2023_12_31](https://github.com/desktop/desktop/assets/111163564/5ad9a64f-e643-4114-965c-828c8f67948a)

この場合、headerは ``x-github-desktop-auth`` ではなく ``x-github-desktop-dev-auth`` で応答しないといけない。

これは昔からGitHub Desktopをコミュニティビルドする人には避けて通れない問題なので本家のissueで説明済み。

https://github.com/desktop/desktop/issues/11410#issuecomment-1872924345

なお、コミュニティビルドでは、意図して ``x-github-desktop-dev-auth`` に改変している。

具体的には app -> src -> main-process -> main.ts の　105行目を変更している。

**【現象3】**

Linuxでサインインには成功して画面に戻るが、再度 オプション → アカウントを開くとサインインできていない問題

設定画面→ダイアログからサインインしてブラウザが開き、応答を返すと画面に戻りダイアログも閉じる。

【手順】

メニュー ファイル → オプション → アカウント でサインアウトして再度サインインする

サインインに成功して、再びメニュー ファイル → オプション → アカウントを開く

【原因】

GPUドライバの問題で ElectronでハードウェアアクセラレーションがONの場合に ローカルストレージが間違ってキャッシュされる

このため、 app -> src -> main-process -> main.ts の285行を修正してある

```TypeScript
  if (process.env.GITHUB_DESKTOP_DISABLE_HARDWARE_ACCELERATION) {
```
↓
```TypeScript
  if (process.env.GITHUB_DESKTOP_DISABLE_HARDWARE_ACCELERATION || __LINUX__) {
```

