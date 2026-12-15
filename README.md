# UnattendGenerator ja-JP

This project is forked from `https://github.com/cschneegans/unattend-generator`
<br>cschneegansさまオリジナルサイト: `https://schneegans.de/windows/unattend-generator/`

---
Modifications Copyright (c) 2026 CTD Networks CO., LTD.

### CTD-Networks-CO-LTD's カスタマイズサイト:<br>https://ctd-networks-co-ltd.github.io/unattend-generator_ja-JP/
<br>※特に日本語キーボード配列の認識に修正を加えました。

- [`unattend-generator_ja-JP`アーキテクチャ＆シーケンス説明](https://github.com/CTD-Networks-CO-LTD/unattend-generator_ja-JP/blob/master/%60unattend-generator_ja-JP%60%E3%82%A2%E3%83%BC%E3%82%AD%E3%83%86%E3%82%AF%E3%83%81%E3%83%A3%EF%BC%86%E3%82%B7%E3%83%BC%E3%82%B1%E3%83%B3%E3%82%B9%E8%AA%AC%E6%98%8E.md)
- [GEAR.indigoBiz による仕様書生成](https://github.com/CTD-Networks-CO-LTD/unattend-generator_ja-JP/tree/master/.gear)
---

#### 1. サンプル_autounattend.xml_生成の様子

https://github.com/user-attachments/assets/f9b98d85-3cf4-421b-b8fe-5b79212971d0

#### 2. サンプル_autounattend.xml（ZIP圧縮）
[サンプル_autounattend.xml.zip](https://github.com/user-attachments/files/34502171/_autounattend.xml.zip)
> [!WARNING]
> このサンプルに設定してあるログインパスワード（Passw@rd）は脆弱です。このまま運用に利用しないでください。

#### 3. Win11Pro自動インストールの様子
- Ventoy + Windows 11 Pro 26H2.iso + autounattend.xml

https://github.com/user-attachments/assets/99337929-7bfb-4dbb-8f77-96cccfdccc48


> [!IMPORTANT]
> 初回のOSログイン後に再起動しないと日本語キーボード配列にはなりませんでした。（自動インストールの工程でレジストリの変更を行っている為だと思われます。）  
> なお `FirstLogon`スクリプトの一番最後に `shutdown -r -t 30`(.cmdファイルとして）を設定することで再起動操作も自動化できます。

---

## `Autounattend.xml`について解説されているサイト等

### Windows Learn
- [Windows セットアップの自動化](https://learn.microsoft.com/ja-jp/windows-hardware/manufacture/desktop/automate-windows-setup?view=windows-11)
  > 新しい PC で、Windows インストール USB フラッシュ ドライブと、Autounattend.xml が格納されたフラッシュ ドライブを挿入し、PC を起動します。

### HONDA 街ネット研究部さまYoutube
- 挿すだけ！Windows11の自動インストールUSBメモリの作り方【全自動・要件無視・クリーンインストール】

[![挿すだけ！Windows11の自動インストールUSBメモリの作り方【全自動・要件無視・クリーンインストール】](https://img.youtube.com/vi/GFpBu7fEAwM/0.jpg)](https://www.youtube.com/watch?v=GFpBu7fEAwM)

### エンルックの音さまブログ
- [【完全自動】Windows11インストールUSBメモリの作り方と応用テクニック](https://enluc.com/2025/07/post-6960/)
