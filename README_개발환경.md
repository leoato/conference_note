# 개발 환경 셋업 가이드

> **대상**: 이 프로젝트를 처음 로컬에서 실행하는 경우  
> **OS**: Windows (PowerShell 기준)  
> **필수 조건**: Python 3.11.9 이상, pip 24.0 이상

---

## 1. 가상환경 만들기

PowerShell을 열고 프로젝트 루트 폴더로 이동한 뒤 아래 명령을 실행한다.

```powershell
python -m venv .venv
```

가상환경을 활성화한다.

```powershell
.\.venv\Scripts\Activate.ps1
```

> **PowerShell 실행 정책 오류가 발생하는 경우**  
> 아래 명령으로 현재 사용자에 한해 스크립트 실행을 허용한다.
> ```powershell
> Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
> ```
> 이후 다시 `.\.venv\Scripts\Activate.ps1` 을 실행한다.

활성화되면 프롬프트 앞에 `(.venv)` 가 표시된다.

---

## 2. 의존성 설치

```powershell
pip install -r requirements.txt
```

---

## 3. 환경변수 파일 설정

`.env.example` 을 복사해 `.env` 를 만든다.

```powershell
Copy-Item .env.example .env
```

`.env` 파일을 텍스트 에디터로 열고 Anthropic API 키를 입력한다.

```
ANTHROPIC_API_KEY=sk-ant-여기에_실제_키_입력
```

API 키는 https://console.anthropic.com 에서 발급받는다.

---

## 4. Windows에서 poppler 설치 (pdf2image 필수 의존성)

`pdf2image` 라이브러리는 내부적으로 **poppler** 바이너리를 사용한다.  
Windows에는 기본 설치되어 있지 않으므로 별도로 설치해야 한다.

### 4-1. 다운로드

아래 링크에서 최신 릴리스의 `poppler-xx.xx.x_x64.zip` 을 다운로드한다.

https://github.com/oschwartz10612/poppler-windows/releases/

### 4-2. 압축 해제

다운로드한 zip을 원하는 경로에 압축 해제한다. 예:

```
C:\poppler-24.08.0\
```

### 4-3. 경로 설정

`.env` 파일을 열고 `POPPLER_PATH` 에 `Library/bin` 경로를 입력한다.

```
POPPLER_PATH=C:/poppler-24.08.0/Library/bin
```

> 슬래시(`/`) 또는 이중 백슬래시(`\\`) 모두 사용 가능.  
> 경로에 공백이 있는 경우 따옴표 없이 그대로 입력해도 된다.

---

## 5. 셋업 확인

아래 명령으로 API 키가 올바르게 설정되었는지 확인한다.

```powershell
python -c "from src.shared.config import ANTHROPIC_API_KEY; print('OK' if ANTHROPIC_API_KEY else 'NG')"
```

`OK` 가 출력되면 셋업 완료.  
`EnvironmentError` 가 발생하면 `.env` 파일의 `ANTHROPIC_API_KEY` 값을 다시 확인한다.

---

## 요약 체크리스트

- [ ] `python -m venv .venv` — 가상환경 생성
- [ ] `.\.venv\Scripts\Activate.ps1` — 가상환경 활성화
- [ ] `pip install -r requirements.txt` — 의존성 설치
- [ ] `.env.example` → `.env` 복사 후 API 키 입력
- [ ] poppler 다운로드 및 `POPPLER_PATH` 설정
- [ ] `python -c "from src.shared.config import ANTHROPIC_API_KEY; print('OK'...)"` — 확인
