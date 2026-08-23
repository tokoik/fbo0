# fbo0 - キューブマッピングで FBO を使ってみる サンプルプログラム

## 1. 概要

このプログラムは、OpenGL における「Framebuffer Object (FBO)」を用いたオフスクリーンレンダリングおよびキューブマッピングへの適用を学ぶための、学生向けのサンプルプログラムです。本プログラムは、以下のブログ記事の解説に沿って学習を進めるための雛形として提供されています。

- [キューブマッピングで FBO を使ってみる](https://tokoik.github.io/blog/opengl/2006/07/15/texture.html)

従来の `glCopyTexSubImage2D()` によるバックバッファからの画像コピー方式と異なり、FBO を使用してキューブマップテクスチャの各面（6面）に直接レンダリングを行います。これにより、ウィンドウサイズに制限されることなく任意の高解像度テクスチャを効率よく生成できます。

## 2. ビルド方法

このプログラムは [CMake](https://cmake.org/) を用いてビルド環境を整備します。各OSとも、ソースコードが置かれているディレクトリにターミナル（またはコマンドプロンプト）で移動してから、以下の手順を実行してください。なお、プログラムをビルドするためのバイナリディレクトリは、バージョン管理ファイル（.gitignore）の設定に合わせて **build** という名前にします。

### 2.1 Windows (Visual Studio 2022 の場合)

1. コマンドプロンプトまたは PowerShell を開き、このプロジェクトのディレクトリに移動します。
2. 以下のコマンドを実行してビルドディレクトリを作成し、CMake で構成を行います。

   ```bat
   mkdir build
   cd build
   cmake .. -G "Visual Studio 17 2022"
   ```

3. 生成された build フォルダ内の fbo0.sln を Visual Studio で開きます。
4. ソリューションエクスプローラーで **fbo0** プロジェクトを右クリックし、「スタートアップ プロジェクトに設定」を選択します。
5. 「ローカル Windows デバッガー」をクリックするか、F5 キーを押してビルドおよび実行します。

### 2.2 macOS (Xcode の場合)

1. ターミナルを開き、このプロジェクトのディレクトリに移動します。
2. 以下のコマンドを実行してビルドディレクトリを作成し、Xcode 用のプロジェクトを生成します。

   ```sh
   mkdir build
   cd build
   cmake .. -G Xcode
   ```

3. 生成された build/fbo0.xcodeproj を Xcode で開きます。
4. 左上のスキーム選択（再生ボタンの横）が **fbo0** になっていることを確認します。
5. 「Run」ボタン（再生ボタン）をクリックするか、Command + R を押してビルドおよび実行します。

### 2.3 Ubuntu Linux

1. ターミナルを開き、このプロジェクトのディレクトリに移動します。
2. 必要なパッケージ（freeglut3-dev など）がインストールされていることを確認し、以下のコマンドでビルドします。

   ```sh
   mkdir build
   cd build
   cmake ..
   make
   ```

## 3. 使い方

### 3.1 プログラムの起動方法

- **Windows**: `build\Debug\fbo0.exe`
- **macOS**: `open build/Debug/fbo0.app` または Xcode 上で Run
- **Ubuntu Linux**: `cd build && ./fbo0`

### 3.2 操作方法

- **マウスの左ボタンでドラッグ**: 視点を 3 次元的に回転
- **キーボードの q, Q または ESC キー**: プログラムを終了

## 4. 解説

### 4.1 FBO の設定

1. `glGenFramebuffersEXT()` でフレームバッファオブジェクトを作成
2. `glGenRenderbuffersEXT()` でレンダーバッファオブジェクト（デプスバッファ用）を作成し、`glRenderbufferStorageEXT(GL_RENDERBUFFER_EXT, GL_DEPTH_COMPONENT, ...)` で領域確保
3. キューブマップの各面をレンダリングする際、`glFramebufferTexture2DEXT(GL_FRAMEBUFFER_EXT, GL_COLOR_ATTACHMENT0_EXT, target[i].name, tex, 0)` により対象面をカラーアタッチメントに結合して描画
