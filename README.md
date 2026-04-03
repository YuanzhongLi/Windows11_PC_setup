# Setup Windows 11 US keyboard
## Setup Keyboard Layout
### 1. Add Japanese Keyboard
1. Open **Settings**.
2. Go to **Time & Language**.
3. Click on **Language & Region**.
4. Under **Preferred languages**, click on **Add a language**.
5. Search for **Japanese** and select it.
6. Click **Next** and then **Install**. 
   - Ensure the **Japanese keyboard** is selected.
   - This will take a few moments to install.
   
Once installed, you can switch to the Japanese keyboard layout by clicking on the language icon in the taskbar or using the shortcut `Windows + Space`.

You can change Hiragana and Katakana input modes by pressing `Alt + ~` (the tilde key).

### 2. Change Keyboard Mapping like Mac
To change the keyboard mapping to resemble a Mac layout, you can use a tool like **Ctrl2Cap**.
Follow this to install and configure it: https://learn.microsoft.com/ja-jp/sysinternals/downloads/ctrl2cap#installation-and-use

You have to run the tool as an administrator for it to work correctly. 
Open PowerShell as an administrator and run the following command to set it up:

```powershell
cd C:\Path\To\Ctrl2Cap

PS C:\Users\<User Name>\Downloads\Ctrl2Cap> .\ctrl2cap.exe /install
 
Ctrl2Cap v3.0 - Configuration Applet
Copyright (C) 1999-2025 Mark Russinovich
Sysinternals - www.sysinternals.com

Updated. Restart Windows or sign out and back in for it to take effect.
```

Then you have to sign out and sign back in for the changes to take effect.

#### Uninstall Ctrl2Cap
If you want to uninstall Ctrl2Cap, you can run the following command in PowerShell as an administrator:
```powershell
cd C:\Path\To\ctrl2cap
PS C:\Users\<User Name>\Downloads\Ctrl2Cap> .\ctrl2cap.exe /Uninstall
```

## Setup programming tools
### Git
#### Prerequisites
- winget

#### Install commands
```powershell
# winget の確認
$ winget --version

# gitのインストール
$ winget install --id Git.Git -e --source winget

# wingetでgitをインストールできたか確認
$ winget list git

# gitコマンドへのPATHを通す
set PATH=C:\Program Files\Git\bin;%PATH%

# gitが使用できるかを確認
git --version
```

### Github CLI (gh command)
[公式ドキュメント](https://github.com/cli/cli/blob/trunk/docs/install_windows.md#winget)

```powershell
# winget の確認
$ winget --version

# github cliをインストール
$ winget install --id GitHub.cli

# wingetでghをインストールできたか確認
$ winget list gh

# 一度PowerShellを閉じてから、再度開いて確認
$ gh --version
```

有効化
```powershell
# 認証コマンドを実行
$ gh auth login
? Where do you use GitHub? GitHub.com
? What is your preferred protocol for Git operations on this host? SSH
? Upload your SSH public key to your GitHub account? Skip

! First copy your one-time code: XXXX-XXXX
Press Enter to open https://github.com/login/device in your browser...

# ブラウザで認証を完了させる

# ghコマンドが使用できるか確認
$ gh --version
```

### VsCode
Go to [VsCode official page](https://code.visualstudio.com/) and download the installer for Windows. Follow the installation instructions provided on the website.

### Nodeのインストール
#### nvm-windowsのインストール
[Microsoft 公式参考](https://learn.microsoft.com/ja-jp/windows/dev-environment/javascript/nodejs-on-windows)

[nvm-setup.exe.zip](https://github.com/coreybutler/nvm-windows/releases)をダウンロードする。

#### node, npmのインストール
```powershell
# PowerShellが開いていたら、閉じてまた開く
# nvmの確認
$ nvm --version

# nodeをインストール
$ nvm install latest

# インストールしてあるnodeのversionを確認
$ nvm list

# <インストールしてあるnodeのversion>を使用する
# ex). nvm use 24.6.0
$ nvm use <インストールしてあるnodeのversion>

# nodeの確認
$ node --version

# npmの確認
$ npm --version

# npm の確認でSecurity Errorが出たら以下を実行
$ Set-ExecutionPolicy RemoteSigned -scope CurrentUser
```
[npmのexcution policyについての参考](https://qiita.com/y__h/items/441595d005c3b6386caf)
