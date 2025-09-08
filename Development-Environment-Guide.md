사용자들이 github로부터 연구회의 특정 프로젝트를 다운로드하여 자신의 컴퓨터에서 실행할 때, 실행환경을 추가로 구축해야 할 수 있습니다. 이 문서의 1차 목적은 실행환경구축을 위한 지침 제공입니다.   
연구회의 목적을 고려할 때, 실행환경구축은 개발환경구축과 일맥상통합니다. 따라서 이 문서의 2차 목적은 개발환경구축을 위한 지침 제공입니다.   
Docker 등 특정 프로젝트에만 사용되는 서비스들도 이 문서에 포함하였습니다. 따라서 사용자는 필요에 따라 일부 환경을 설치하지 않으셔도 됩니다.   
이 문서는 Bootstrapping Guide에서 언급되었던 Prerequisites(전제조건)들을 설치하는 가이드를 포함합니다.

연구회 내에서 Windows native, WSL2, macOS 운영체제가 사용되고 있습니다. 개발환경구축에 대한 아래의 지침은 WSL2 및 native Windows에서는 테스트가 된 것이지만, 아쉽게도 아직 macOS에서는 테스트가 되지 못했습니다. 다만 WSL2와 macOS가 같은 Linux 계열이라 설치가 많이 다르지 않다고 하니 같은 기능의 앱들을 macOS 사용자가 설치하신다면 가능하지 않을까 합니다.

저자의 경험상 개발환경구축에 관련항 사용자들 입장에서 어려운 선택 중 하나가 현재시점에서 Windows를 그대로 고수하느냐 아니면 WSL2로 전환을 하느냐 입니다. 저자의 판단으로는 어차피 아래의 지침대로 개발환경을 구축하는 시점이라면 WSL2 전환이 좋은 선택지 중 하나라고 판단하고 있습니다. 그래서 Windows native로 환경구축보다 wsl2 환경구축을 먼저 수록하였습니다.

# 계정과 권한
## Windows
개발환경구축에 있어 가장 먼저 결정이 필요한 부분입니다.   
많은 Windows 사용자들은 관리자권한이 있는 계정을 사용합니다. 이는 관리자권한을 필요로 하는 앱들을 쉽게 설치할 수 있는 장점이 있습니다. 그러나 실수로 시스템의 중요파일을 건드릴 수 있고, 계정으로 침투한 바이러스가 시스템을 장악할 수 있어 보안적으로 바람직하지는 않습니다. 또한 설치한 앱들이 문제가 있어 삭제할 때에도 그리 깔끔하게 삭제되지 않을 수 있습니다.
그래서 이 지침에서는 Windows에서는 개발환경 중 Docker와 같이 시스템서비스가 필요한 서비스들은 관리자권한계정에서 관리자권한으로 설치한 후, 표준사용자계정에서 이를 사용하도록 제안합니다. 나머지 개발환경들은 표준사용자계정에서 표준사용자 폴더에 설치하도록 안내하고자 합니다.
## WSL2
WSL2는 Windows와는 별개의 권한시스템을 가지지만 로그인을 할 때에는 Windows의 계정으로 로그인을 하게됩니다. 따라서 이 지침에서는 WSL2를 사용할 때, Windows에서 표준사용자계정을 만들고, 이 계정에 소속된 WSL를 만들어 사용하시는 것을 제안 드립니다.
## macOS
Windows에서는 관리자권한이 없는 표준사용자 계정에서 개발환경구축이 바람직하다고 말씀드렸는데, WSL2/macOS에서는 제가 이해한바로는 시스템설치에 최초로 만들어지는 계정을 그대로 사용하시면 됩니다. 이들에서 최초로 만들어지는 계정은 원래 시스템폴더에 대한 권한이 없고 필요시 권한위임을 반든 sudo를 사용하기 때문입니다.
 

든 빗보안적인 관점에서는 개발환경구축 시에 이러한 개념을 적용하면 시스템에 설치가 필요한 것은 관리자권한 계정으로 하고, 평시의 개발은 사용자 계정으로 하는 것입니다. Windows 운영체제는 관리자권한을 그대로 사용하는 경우가 많은데 이 지침에서는 관리자권한이 없는 표준사요자 계정을 생성하여 설치하는 것을 기술하고 있

# WSL2
Window10 2014 (Build 19041) 이상에서는 Windows 하부 시스템으로써의 Linux를 안정적으로 사용할 수 있습니다. (자신의 윈도우 운영체저 성능은 Powershell에서 `systeminfo`라는 명령으로 간단히 확인할 수 있습니다.) 저자는 Windows native 환경에서 개발(또는 단순히 clone하여 예제 프로젝트를 따라하는 학습)하는 것보다 Windows/WSL2에서 개발하는 것을 추천 드립니다.   

물론 새로운 운영체제를 학습해야 하는 부담이 있지만, 노트북과 같이 RAM이 부족한 상황에서는 WSL2가 Window native보다 성능이 우수합니다. 예를 들어서 우리연구회 웹사이트의 모든 qmd 파일들을 Windows native보다 rstudio-server로 렌더링하니 1분~5분 정도로 단축되었기 때문입니다.   
뿐만 아니라, 많은 앱들에서 설치 시간이 많이 줄어들게 됩니다. (이는 Windows native에 설치하는 것은 일반적으로 시간이 많이 소요되기 때문인것 같습니다.)   
따라서 선택은 자유이지만 저자의 비록 짧은 경험이지만, 개발환경을 구축할 때 지금부터는 WSL2로 진행하는 것이 더 좋다고 추천드립니다.   

(하지만 아래의 Windows 부분에 Windows native 환경에 개발환경을 구축하는 것도 별도로 설명해 두었으니 원하시면 그 부분을 참고하시면 됩니다.)

## WSL2 가능한지 점검하기
- WSL2 설정에서 초기에는 관리자 권한이 필요합니다. 필요시 아래의 Windows 부분에서 관리자계정에 대한 개념을 숙독하시지 바랍니다.
- Powershell에서 `systeminfo`로 운영체제의 버전 확인
- CPU의 가상화 지원여부 : `Ctrl`+`Shift`+`Esc` 키를 사용하여 작업관리자로 진입하고 성능/CPU에서 가상화:  사용/사용안함 무엇인지 확인
- Windows 운영체제는 가능한데 CPU에 가상화: 사용안함으로 되어 있다면 BIOS에 들어가서 Virtualization Technology(Intel VT-x / AMD SVM) 항목을 직접 찾아 Enabled로 바꿔야 합니다.

## WSL2 기능 활성화 상태 저검 및 켜기
- 아래의 명령들은 Powershell을 관리자권한을 열어서 설정을 진행하셔야 합니다.
- Powershell에서 아래의 명령으로 소프트웨어적으로도 활성화 상태를 점검합니다.
```
Get-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux
Get-WindowsOptionalFeature -Online -FeatureName VirtualMachinePlatform
```
- 만약에 disabled 상태 등이라면 아래의 명령으로 필요한 파일들을 추가로 설치하여 enabled 상태로 변경하시면 됩니다.
```
dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
```
- 설치과정 등의 문제로 제거를 해야하면 아래의 명령을 실행합니다.
```
dism.exe /online /disable-feature /featurename:VirtualMachinePlatform /norestart
dism.exe /online /disable-feature /featurename:Microsoft-Windows-Subsystem-Linux /norestart
```
- 설치든 제거든 부팅이 필요합니다.

## WSL2 버전 지정
- 혹시 설치된 것이 있다면 아래의 명령으로 확인하시길 바랍니다.
```
wsl --list --verbose
```
- 지정은 아래의 명령을 진행하시면 됩니다. 
```
wsl --set-default-version 2
```

## 관리자권한 게정과 표준사용자 계정 선택
- 다음 단계부터는 표준사용자 게정으로 연계하여 진행도 가능합니다.
- 저자는 표준사용자 계정으로 전환하여 WLS2 설치를 진행하였습니다.

## Ubuntu 설치
- 설치과정에서 wsl 사용자명을 Windows 계명명을 default로 제안하며 그대로 사용해도 무방합니다.
- 비밀번호는 자신이 원하는데로 설정하시면 됩니다.
```
wsl --install -d Ubuntu-24.04
```
### 검증
- 설치된 버전을 확인합니다.
```
lsb_release -a
```

## apt update upgrade
- apt는 ubuntu 운영체제의 패키지설치 관리자입니다. 설치가능한 목록을 별도 관리하고 있고, 이를 이용해서 원하는 패키지를 설치하게 됩니다.
```
sudo apt update
sudo apt upgrade
```
- 위 명령은 인터네상의 최신 설치목록으로 내 ubuntu의 패키지 설치가능 목록을 최신화하는 것으로 이행하시면 됩니다.

## git 설치
- Ubuntu에도 stable 버전의 git는 설치되어 있지만, 저자의 경우 노트북과 PC의 개발환경을 동일하게 유지하게 위해 버전을 동일하게 유지하고 있습니다. 그래서 ubuntu를 설치할 때도 버전을 지정하여 설치합니다.
- git의 설치파일의 저장소는 ubuntu apt에 없기 때문에 아래의 명령으로 apt 목록에 추가해 줍니다.
```
sudo add-apt-repository ppa:git-core/ppa
sudo apt update
sudo apt install git=1:2.51.0-0ppa2~ubuntu24.04.1
```
- 설치 이후에 경로는 설정하고 초기화 스크립트를 사용자환경이 시작될 때 마다 실행될 수 있도록 합니다.
- 이를 위해서 ~/.bashrc 파일의 마지막 부분에 아래을 추기해 줍니다.
```
export PATH="$HOME/.pyenv/bin:$PATH"
eval "$(pyenv init -)"
eval "$(pyenv virtualenv-init -)"
```
### 검증
```
pyenv --version
```
pyenv 2.6.7

## Python 설치
- 원하는 버전을 단순히 지정만 해도 잘 설치됩니다.
```
pyenv install 3.12.10
```
## VS Code + WSL2 Extension
- code server라고 리눅스환경에서 사용하는 IDE가 있지만 WSL2에서는 Windows에 설치된 VS Code에 WSL2 Extension을 설치해서 양측을 모두 사용하는 것이 추천됩니다.
- 단순히 WSL 확장을 설치만 하면 사용 가능합니다. 

## rig 설치
- rig는 R 언어를 버전별로 관리해 주는 툴입니다. 
```
`which sudo` curl -L https://rig.r-pkg.org/deb/rig.gpg -o /etc/apt/trusted.gpg.d/rig.gpg
`which sudo` sh -c 'echo "deb http://rig.r-pkg.org/deb rig main" > /etc/apt/sources.list.d/rig.list'
`which sudo` apt update
`which sudo` apt install r-rig
```
### 검증
```
rig --version
```

## R 설치
```
rig add 4.4.3
```

## rstudio-server 설치
```
sudo apt-get install gdebi-core
wget https://download2.rstudio.org/server/jammy/amd64/rstudio-server-2024.12.1-563-amd64.deb
sudo gdebi rstudio-server-2024.12.1-563-amd64.deb
```
### 접속
```
http://localhost:8787
```

## quarto 설치
- Quarto 문서를 렌더링 등에 필요합니다.
- 1.6.42 버전에서는 RPythonStudy/website 렌더링시에 오류가 없었으나 이후의 버전에서 오류가 발생하였습니다.
### 설치
- 그래서 이 프로잭트에서는 Quarto 버전을 아래와 같이 설치하였습니다.
```
QUARTO_VERSION=1.6.42
wget https://github.com/quarto-dev/quarto-cli/releases/download/v${QUARTO_VERSION}/quarto-${QUARTO_VERSION}-linux-amd64.tar.gz
tar -xzf quarto-${QUARTO_VERSION}-linux-amd64.tar.gz
sudo mv quarto-${QUARTO_VERSION} /opt/quarto-${QUARTO_VERSION}
sudo ln -sfn /opt/quarto-${QUARTO_VERSION}/bin/quarto /usr/local/bin/quarto
```

## make 설치
- 자동화 도구이며 다수의 프로젝트에서 사용되었기 때문에 설치 사용하시면 편리합니다.
```
sudo apt update
sudo apt install build-essential
```
- 검증은
```
make --version
```


# Windows
## 계정과 권한
* **Built-in Administrator 계정**   
Windows 시스템에서 최상위 권한을 가지며, 보안상 기본적으로 비활성화해 두는 것이 원칙입니다. 이 계정은 긴급 복구 상황에서만 사용하시는 것이 바람직하며, 일반적인 운영이나 개발환경 구축에서는 사용하지 않으시는 것이 원칙입니다.

* **로컬 Administrators 그룹에 속한 사용자 계정(이하 관리자권한 사용자 계정)**   
소프트웨어 설치, 장치 드라이버 관리, 보안 정책 설정 등 시스템 관리 작업을 수행할 수 있도록 설계되어 있습니다. 개발환경 구축에서는 Built-in Administrator 계정보다는 안전하게 필요한 권한을 제공하므로, 관리 작업이나 초기 설정 계정으로 활용하는 것이 바람직합니다.

* **관리자권한이 없는 표준사용자 계정(이하 표준사용자 계정)**   
시스템 설정 변경이나 시스템에 소프트웨어 설치는 할 수 없지만, 자신의 계정 하부의 폴더에 소프트웨어 설치는 가능하며, 또한 문서 작성, 코딩, 인터넷 사용 등 일상적인 작업에는 이 계정을 사용하는 것이 권장됩니다.

저자의 경우 계정과 권한의 구조를 이해하지 못한 채 관리자권한 사용자계정만으로 Windows를 사용해 왔었는데, 이는 사용은 편리했지만, 보안상 취약해져 프로그램 삭제가 완전하지 않거나 악성코드가 침투하는 문제가 생길 수 있음을 다소 이해하게 되었습니다.

이 글에서는 R과 Python 기반 프로젝트 개발환경을 구축할 때, 관리자권한 사용자계정과 표준사용자 계정을 구분하여 진행하는 예시를 설명드리고자 합니다.

## 현재 계정 권한확인   
* Windows 설정/계정/사용자 정보에서 현재 로그인한 계정의 권한을 확인할 수 있습니다.
관리자라고 되어 있으면 관리자권한 사용자 계정입니다.

## 표준사용자 계정 생성
* Windows 설정/계정/다른 사용자/다른 사용자 추가 기능으로 추가할 수 있습니다.
* Windows 11의 경우 
  - `이 사람이 어떻게 로그인을 합니까?`에서 `이사람의 로그인 정보를 가지고 있지 않습니다`를 선택합니다. 이는 Microsoft 계정 없이 로컬 계정을 생성하기 위함입니다.
  - 개인정보제공을 동의합니다.
  - 계정만들기 단계에서는 `Microsoft 계정없이 사용자 추가`로 진행합니다.
  - 이 PC의 사용자만들기 단계에서는 사용자이름과 암호를 설정하시면 완료됩니다.
  - 계정유형변경 메뉴에서 확인해보면 `관리자`가 아닌 `표준 사용자`라고 나옵니다.
* 이제부터는 윈도우버튼으로 로그인한 계정이 보이게 하여 클릭하면  로그아웃 옆의 점3개를 클릭하면 생성된 표준 사용자명이 나오며 이를 클릭해서 전환할 수도 있습니다.
* 처음 로그인하는 과정에서는 몇가지 설정을 하게 되며 다소 시간이 소요됩니다.

## 표준사용자 Scoop 설치
Windows용 command-line 패키지 설치 매니저입니다.
* 이를 사용하지 않고 표준사용자 계정으로 설치를 진행해도 버전관리에 불편함에 있을 뿐이므로 원치 않으시면 패스하셔도 됩니다.
* 또한 일부 패키지들은 native와 달리 원하는 버전이 아직 update되지 않아서 그냥 표준사용자 계정으로 설치하는 경우도 있습니다.
* Docker Desktop처럼 부팅이후에 시스템서비스로 항상 구동되어야 하는 경우 관리자권한 사용자게정에서 시스템에 설치가 필요합니다. 따라서 이 경우도 scoop로 설치하지 않습니다.
* 이미 많은 앱들이 설치된 표준사용자계정이라면 모두 scoop로 재설치하는 것보다 scoop 없이 진행할 수 있습니다.

### 설치
- `Win+X` 핫키를 이용해서 Windows PowerShell 터미널을 관리자권한이 아닌 상태로 엽니다.
- 아래의 명령으로 Powershell이 다운로드한 파일도 실행할수 있도록 실행권한을 재설정합니다.
```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```
- 아래의 명령으로 scoop를 설치합니다.
```powershell
irm get.scoop.sh | iex
```
- 보안과 관련하여 PowerShell을 관리자권한으로 열면 오류가 발생하니 주의를 요합니다.

### 설치검증
```
scoop --version
```
- v0.5.3 - Released at 2025-08-11

## 표준사용자 Git 설치
프로젝트 버전관리 및 clone을 위해서는 필수적이므로 반드시 설치하셔야 합니다.

### 설치
- Scoop를 통하지 않는 일반적인 설치는 연구회 웹사이트를 참고하세요. (https://rpythonstudy.github.io/website/posts/tools/git/git_install.html)
- Scoop를 통한 설치는 아래 명령을 실행하시면 됩니다. 
```powershell
scoop install git
```
### 설치검증
```
git --version
```
- git version 2.51.0.windows.1

## 표준사용자 pyenv 설치
- 파이썬 버전관리 툴입니다. 특정 프로젝트를 클론 한 후에 지정된 파이썬 버전을 지정할 때 필요합니다.
- scoop로 pyenv를 설치하고 싶었으나 scoop를 통한 방식은 pyenv update가 너무 늦어 아직은 python 3.12.10을 설치할 수 없는 상태였습니다.
- 따라서 scoop 방식이 아닌 아래의 clone 방식으로 표준사용자 환경에 설치 진행하였습니다.
- 관리자권한 사용자의 경우도 pyenv는 같은 방식으로 설치하시길 바랍니다.

### 이전설치 확인
- 혹시라도 Windows 환경에 이전에 설치가 되었는지 확인이 필요하다면 아래의 명령을 실행해 
```
Get-Command pyenv -ErrorAction SilentlyContinue
```
### 이전설치 제거
- 설치폴더 제거하면 됩니다.
```
Remove-Item -Recurse -Force $HOME\.pyenv
```
- 환경변수에서 제거가 필요하시면 수동으로 제거하시길 바랍니다.

### 설치
- Windows PowerShell에서 아래의 명령을 실행합니다.
- 설치는 C:\Users\<사용자명>\.pyenv\로 진행됩니다.
```powershell
Invoke-WebRequest -UseBasicParsing -Uri "https://raw.githubusercontent.com/pyenv-win/pyenv-win/master/pyenv-win/install-pyenv-win.ps1" -OutFile "./install-pyenv-win.ps1"; &"./install-pyenv-win.ps1"
```
- 오류가 발생하면 chatGPT를 활용해서 해결하시길 바랍니다.

### 검증
```
pyenv --version
```
pyenv 3.1.1


## 표준사용자 python 설치
- 기존의 system에 설치된 python이 있더라도 pyenv의 경로가 우선되기 때문에 꼭 시스템 설치를 제거하지 않더라도 사용 가능합니다.
- 관리자권한 사용자도 같은 방식으로 설치가 가능합니다.

### pyenv를 이용한 설치
- 아래의 명령으로 원하는 버전의 파이썬을 설치합니다.
```
pyenv install 3.12.10
```
- pyenv는 사용자전역의 default 버전을 지정하도록 되어 있습니다. 아래의 명령을 실행합니다.
```
pyenv global 3.12.10
```
- * 3.12.10 (set by C:\Users\dev\.pyenv\pyenv-win\version)


## 표준사용자 VS Code 설치
- 일반적인 방법은 연구회 웹사이트를 참고하시길 바랍니다. (https://rpythonstudy.github.io/website/posts/Python/install/VSCode_setup.html)
- 표준사용자는 아래의 scoop를 통한 설치를 추천합니다.
### 설치
- scoop를 통한 설치는 먼저 아래의 명령을 실행합니다. 
```
scoop bucket add extras
scoop install vscode
```
- 첫번째 명령은 scoop의 extras bucket을 추가하는 명령입니다. scoop의 기본 bucket에는 VS Code가 없기 때문입니다.
- 'vscode' (1.103.2) was installed successfully!

### 실행
- PowerShell에서 아래의 명령을 실행합니다.
```
code
```

## 표준사용자 make 설치
- 다양한 스크립트를 자동화하기 위해 사용됩니다.
- 특히 Windows, macOS, Linux 모든 환경에서 사용할 수 있어 유용합니다.
- 이 프로젝트에서는 clone 된 프로젝트를 사용할 수 있도록 준비하는 과정 상당부분을 make로 자동화하였습니다.
- 따라서 clone 된 프로젝트를 편리하게 설정을 마무리할려면 설치하는 것이 좋습니다.

### 설치
- 아래의 명령으로 설치하시면 됩니다.
```
scoop install make
```
### 검증
```
make --version
```
- GNU Make 4.4.1

## rig
- R 언어 자체의 버전 관리를 위해 사용됩니다.
- 그러나 rig는 설치 시 관리자 권한이 필요하므로 이 개발환경구축의 정책과 일치하지 않으므로 진행하지 않았습니다.

## 표준사용자 R 설치
- scoop로 R을 설치할 수도 있습니다만 레지스트리에 등록되지 않아서 RStudio에서 R 경로를 인식하지 못하는 제한점이 있습니다.
- 그래서 CRAN으로부터 윈도우용 설치파일을 다운로드하여 표준사용자 폴더에 직접 설치하는 방법으로 진행하였습니다.
```
C:\Users\<사용자명>\AppData\Local\Programs\R\4.4.3\
```
- 버전별로 설치가 가능합니다.

## 표준사용자 Rtools 설치 (옵션)
- Rtools는 R이 단순 스크립트 언어로만 쓰이지 않고, C/C++/Fortran 확장 패키지를 Windows에서 문제없이 빌드할 수 있게 해주는 컴파일러·빌드 환경입니다.
- 차후에 필요시 설치를 해도 무방합니다.
- CRAN으로부터 설치파일을 다운도르하여 표준사용자 폴더 C:\Users\<사용자명>\에 직접 설치를 진행하였습니다. 
- 설치 후 경로를 설정해야 하는데 앞서 이 프로젝트에서는 make란 자동화도구를 사용했는데, 이것이 이름이 같기 때문에 단순히 경로를 설정하면 앞서의 make가 호출되는 문제가 발생합니다. 이 문제를 극복하기 위해 표준사용자 환경변수에 rtools 경로를 주입하는 아래의 방법으로 진행하였습니다.
- C:\Users\<사용자명>\.Renviron 파일을 생성하고, 아래의 경로를 설정해 줍니다.
```
PATH="C:/Users/dev/rtools44/usr/bin;${PATH}"
```
- .Renviron 파일은 이 위치에 있으면 사용자전역으로 환경설정을 하여 R session이 시작될 때, 인식하게 됩니다.

## 표준사용자 RStudio 설치
- scoop로 RStudio를 설치하면 최신 R과 같이 설치되는데 다른 버전의 R로 변경이 되지 않는 제한점이 있습니다.
- 그래서 scoop로 설치하지 않고 윈도우용 설치파일을 다운로드하여 표준사용자 폴더에 직접 설치를 진행하였습니다. 
```
C:\Users\<사용자명>\AppData\Local\Programs\RStudio\
```
- 설치 후 `Global options/R sessions/R version`에서 경로가 적절히 설정된 것을 확인할 수 있습니다.
- R console에서 아래의 명령으로 rtools의 경로가 나타나면 rtools 경로도 .Renviron으로 잘 주입된 것을 알 수 있습니다.
```
Sys.which("make")
```

## 표준사용자 quarto 설치
- Quarto 문서를 렌더링 등에 필요합니다.
- 1.6.42 버전에서는 RPythonStudy/website 렌더링시에 오류가 없었으나 이후의 버전에서 오류가 발생하였습니다.
### 설치
- 그래서 이 프로잭트에서는 Quarto 버전을 아래와 같이 표준사용자 환경에 설치하였습니다.
```
scoop install quarto@1.6.42
```
### 검증
```
quarto --version
```





