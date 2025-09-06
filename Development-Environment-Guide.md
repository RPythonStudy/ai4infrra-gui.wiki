> 이 문서는 Bootstrapping Guide에서 언급되었던 Prerequisites(전제조건)들을 설치하는 가이드 문서입니다.
> 자세한 가이드는 아니면 Windows 운영체제의 경우 저자가 테스트한 설치명령을 수록했다고 이해하시면 됩니다.

# Windows
> Windows에서 개발환경과 관련된 오픈소스를 일관성있게 설치하는 것은 어렵습니다. 아래의 방법이 정답은 아니지만, 사용자가 참고할 수 있는 방법들을 제시하고자 했습니다.

## Scoop
> Windows용 command-line 패키지 설치 매니저입니다.     
> C:\Users\<사용자명>\scoop\apps\git\2.51.0 방식으로 scoop를 통해 설치한 모든 앱들을 버전관리 해 줍니다.
> 삭제를 원할 경우 해당 폴더만 삭제하면 되므로 레스트리 문제도 없습니다.
> 다만 Windows 서비스로 구동되어야 하는 Docker Desktop과, 설치경로가 표준을 벗어나면 문제가 발생할 여지가 있는 R은 아직 적용하지 않는 것이 좋습니다.
> 모든 것을 새롭게 설치해야 한다면 scoop를 통해 설치하는 것을 권장합니다. 하지만 이미 설치된 앱이 있다면 scoop로 설치하지 않는 것도 좋습니다.

### 설치
- `Win+X` 핫키를 이용해서 Windows PowerShell을 관리자권한이 아닌 상태로 엽니다.
- Powershell에서 아래의 명령으로 다운로드한 파일도 실행할수 있도록 권한을 설정합니다.
```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```
- 아래의 명령으로 scoop를 설치합니다.
```powershell
irm get.scoop.sh | iex
```
- 보안과 관련하여 PowerShell을 관리자권한으로 열면 오류가 발생하니 주의를 요합니다.

### 검증
```
scoop --version
```

### 재설치
- 경로가 새로운 창에서도 경로가 적용되지 않으면 폴더를 삭제하고 재설치 해본다.

## Git
> 프로젝트 버전관리 및 clone을 위해서는 필수적이므로 반드시 설치하셔야 합니다.
> 혹시 기존의 설치가 있고 제거를 원하신다면 제어판 설치앱에서 수동으로 제거하시면 됩니다.

### 설치
- Scoop를 통하지 않는 일반적인 설치는 연구회 웹사이트를 참고하세요. (https://rpythonstudy.github.io/website/posts/tools/git/git_install.html)
- Scoop를 통한 설치는 아래 명령을 실행하시면 됩니다. 
```powershell
scoop install git
```
- 아래의 메세지가 출력되는데 저자는 SSH 로그인을 하므로 bypass하였습니다 (별도설정 필요). HTTPs로 로그인을 굳이 원하신는 사용자라면 설정하셔야 합니다.
```powershell
Set Git Credential Manager Core by running: "git config --global credential.helper manager"
```
### 검증
```
git --version
```

## pyenv
> 파이썬 버전관리 툴입니다.
> 이 프로젝트에서는 클론 후 지정된 파이썬 버전을 적용하기 위해 사용됩니다.
> scoop로 설치하고 싶었으나 scoop 방식은 pyenv update가 너무 늦어 아래의 clone 방식으로 설치 진행하였습니다.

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
- 오류가 발생하면 chatGPR를 활용해서 해결하시길 바랍니다.

### 검증
```
pyenv --version
```


## python 설치
> 파이선을 시스템에 native로 설치했더라도 제거하고 pyenv로 설치하는 것이 좋습니다. 그렇게 해야 향후에라도 다른 프로젝트에서 다른 버전의 파이썬으로 실행해야 할 때 전환이 용이합니다.

### pyenv를 이용한 설치
- 아래의 명령으로 원하는 버전의 파이썬을 설치합니다.
```
pyenv install 3.12.10
```
- 버전관리 프로그램들은 default 버전을 지정하도록 되어 있습니다. 시스템 전체에 적용할 default 버전을 지정하려면 아래의 명령을 실행합니다.
```
pyenv global 3.12.10
```

## vs code 설치
> 일반적인 방법은 연구회 웹사이트를 참고하시길 바랍니다. (https://rpythonstudy.github.io/website/posts/Python/install/VSCode_setup.html)

### 설치
- scoop를 통한 설치는 아래의 명령을 실행합니다. 
```
scoop bucket add extras
scoop install vscode
```
> 첫번째 명령은 scoop의 extras bucket을 추가하는 명령입니다. scoop의 기본 bucket에는 vscode가 없기 때문입니다.

### 실행
- PowerShell에서 아래의 명령을 실행합니다.
```
code
```

## make 설치
> 다양한 스크립트를 자동화하기 위해 사용됩니다.
> 특히 Windows, macOS, Linux 모든 환경에서 사용할 수 있어 유용합니다.
> 이 프로젝트에서는 clone 된 프로젝트를 사용할 수 있도록 준비하는 과정 상당부분을 Makefile을 통해 make로 자동화하였습니다.
> 따라서 설치하는 것이 좋습니다.

### 설치
```
scoop install make
```
### 검증
```
make --version
```

## rig
> R 언어의 패키지 버전 관리를 위해 사용됩니다.
> 이 프로젝트에서는 R 패키지의 버전을 관리하기 위해 검토했으나 RStudio를 통해서 프로젝트마다 버전이 다르게 적용되는 것을 구현하지 못해서 중단한 상태입니다.

## R

### 설치
- 현재 단계에서는 연구회 웹사이트를 참고하시길 바랍니다. (https://rpythonstudy.github.io/website/posts/R/install/R_setup.html)

## RStudio
> 일반적인 방법은 연구회 웹사이트를 참고하시길 바랍니다. (https://rpythonstudy.github.io/website/posts/R/install/RStudio_setup.html)

### 설치
- scoop를 통한 설치는 아래와 같습니다.
```
scoop install rstudio
```
### 실행
```
rstudio
```
