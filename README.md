# Alcohol Info Platform
> 다양한 주류 정보와 판매처를 한곳에서 찾아볼 수 있는 웹 플랫폼
<br>

## 📅 Project Information
- 개발 기간 : 2024.03 - 2024.06
- 개발 인원 : 4명
- 담당 역할
  - HTML, CSS, JavaScript 기반 웹 UI 구현
  - Django URL 라우팅 및 View 로직 구현
  - Django Template을 활용한 서버 사이드 렌더링 및 동적 페이지 구현
<br>

## 🛠️ Tech Stack
### Frontend
<div>
  <img alt="Static Badge" src="https://img.shields.io/badge/JavaScript-%23F7DF1E?style=flat-square&logo=javascript&logoColor=white">
  <img alt="Static Badge" src="https://img.shields.io/badge/HTML5-%23E34F26?style=flat-square&logo=html5&logoColor=white">
  <img alt="Static Badge" src="https://img.shields.io/badge/CSS-%23663399?style=flat-square&logo=css&logoColor=white">
</div>
<br>

### Backend
<div>
  <img alt="Static Badge" src="https://img.shields.io/badge/Python-%233776AB?style=flat-square&logo=python&logoColor=white">
  <img alt="Static Badge" src="https://img.shields.io/badge/Django-%23092E20?style=flat-square&logo=Django&logoColor=white">
</div>
<br><br>

## ⚒️ Tools
<div>
  <img alt="Static Badge" src="https://img.shields.io/badge/GitHub-%23181717?style=flat-square&logo=GitHub&logoColor=white">
  <img alt="Static Badge" src="https://img.shields.io/badge/VSCode-007ACC.svg?style=flat-square&logo=visual-studio-code&logoColor=white">
</div>
<br><br>

## ✨ Features
### 메인 페이지
<img src="./images/main.png" width="90%" alt="메인 페이지" />
<br>

### 회원가입 및 로그인
<div>
  <img src="./images/login.png" width="45%" alt="로그인 화면" />
  <img src="./images/sign-up.png" width="45%" alt="회원가입 화면" />
</div>
<br>

### 카테고리별 주류 탐색
<img src="./images/category-beer.png" width="90%" alt="카테고리 화면" />
<div>
  <img src="./images/wine-red1.png" width="45%" alt="리스트 화면 1" />
  <img src="./images/wine-red2.png" width="45%" alt="리스트 화면 2" />
</div>
<br>

### 주류 상세 정보 및 판매처 안내
<div>
  <img src="./images/desperados-info.png" width="45%" alt="상세 정보" />
  <img src="./images/desperados-map.png" width="45%" alt="판매처 지도" />
</div>
<br>

### 주류 검색
<img src="./images/search-desperados.png" width="90%" alt="검색 페이지" />
<br>

### 스와이프 기반 주류 선호도 평가
<div>
  <img src="./images/swap-good.png" width="45%" alt="좋아요" />
  <img src="./images/swap-bad.png" width="45%" alt="싫어요" />
</div>
<br><br>

## 📊 Results
- 다양한 주류 정보를 한 곳에서 탐색할 수 있는 통합 플랫폼 구축
- 주류 정보와 판매처 정보를 연결해 구매 정보 접근성 향상
- 카테고리 탐색과 검색을 통한 사용자 맞춤형 정보 탐색 환경 제공
- 사용자 선호도를 반영한 주류 랭킹 제공
<br><br>

## 🚀 Getting Started

가상환경 생성 및 활성화
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```
<br>

패키지 설치
```powershell
python -m pip install --upgrade pip
pip install Django==3.2.25 django-bootstrap4 pandas chardet
```
<br>

Django 서버 실행
```powershell
cd src
python manage.py runserver
```
<br>

웹 페이지 접속
```
http://127.0.0.1:8000/main/home
```
