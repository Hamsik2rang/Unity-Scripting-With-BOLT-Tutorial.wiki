## Git Client란?
**Github**는 **Git** 서비스를 제공하는 웹 호스팅 사이트이므로, 이를 원활하게 사용하기 위해선 Git의 기본적인 사용법을 숙지해야 합니다.  
  
Git은 일반적으로 **터미널**(검은 화면에 이상한 명령어 잔뜩 치는..그런 거라고 생각해주세요!) 을 이용해 사용할 수 있으나, 쉬운 사용을 위해 **다양한 GUI형태의 프로그램**들이 존재하며, 이러한 프로그램들을 **Git Client**라고 합니다.
  
본인의 취향에 따라 다양한 Git Client를 사용할 수 있으나, 이 페이지에서는 GitHub에서 직접 제공하는 깃 클라이언트인 Github Desktop의 사용법을 안내합니다.
  
## Git Desktop 설치 방법
### 1. 스터디 페이지(레포지토리) 메인으로 이동합니다.
![](https://github.com/Hamsik2rang/SA24-Algorithm-Study/blob/main/Image_WIKI/Install_GIt_Desktop/0.PNG?raw=true)
  
### 2. 메인 페이지에 있는 `초록색 Code↓` 버튼을 클릭합니다.
![](https://github.com/Hamsik2rang/SA24-Algorithm-Study/blob/main/Image_WIKI/Install_GIt_Desktop/1.png?raw=true)
  
### 3.  Open With GitHub Desktop 버튼을 클릭합니다. 이후 설치 프로그램이 자동으로 다운로드됩니다.  
**만약 자동으로 설치가 진행되지 않을 경우 [**Github Desktop 설치 페이지**](https://desktop.github.com/)로 직접 이동해 다운로드를 진행**합니다.
![](https://github.com/Hamsik2rang/SA24-Algorithm-Study/blob/main/Image_WIKI/Install_GIt_Desktop/2.png?raw=true)
  
### 4. 설치가 완료되어 프로그램이 실행되면 `Sign In to GitHub.com` 버튼을 클릭하여 로그인합니다.
![](https://github.com/Hamsik2rang/SA24-Algorithm-Study/blob/main/Image_WIKI/Install_GIt_Desktop/3.PNG?raw=true)
![](https://github.com/Hamsik2rang/SA24-Algorithm-Study/blob/main/Image_WIKI/Install_GIt_Desktop/4.PNG?raw=true)
![](https://github.com/Hamsik2rang/SA24-Algorithm-Study/blob/main/Image_WIKI/Install_GIt_Desktop/5.PNG?raw=true)  
  
### 5. 로그인이 완료되면 다음과 같은 화면이 표시됩니다. 
![](https://github.com/Hamsik2rang/SA24-Algorithm-Study/blob/main/Image_WIKI/Install_GIt_Desktop/6.PNG?raw=true)  
**스터디 페이지에 초대가 완료된 경우 레포지토리 목록에 SA24-Algorithm-Study 가 존재하게 됩니다.**  
**이를 클릭한 후 하단의 'Clone Hamsik2rag/SA24-Algorithm-Study' 버튼을 클릭하여 클로닝(서버 레포지토리를 로컬에 복제)을 진행합니다.**  
*로컬 레포지토리를 생성할 디렉토리는 마음대로 설정해도 괜찮으나, **한글 경로명이 들어가지 않을 것**을 권장합니다.*  
  
![](https://github.com/Hamsik2rang/SA24-Algorithm-Study/blob/main/Image_WIKI/Install_GIt_Desktop/7.PNG?raw=true)
  
**또는 창 좌측 상단의 `File` -> `Clone Repository`를 선택하여 진행할 수 있습니다.**  
![](https://github.com/Hamsik2rang/SA24-Algorithm-Study/blob/main/Image_WIKI/Install_GIt_Desktop/8.png?raw=true)  
![](https://github.com/Hamsik2rang/SA24-Algorithm-Study/blob/main/Image_WIKI/Install_GIt_Desktop/9.png?raw=true)  
  
### 6. 클로닝이 완료되면 다음과 같은 메인 화면이 나타납니다.
![](https://github.com/Hamsik2rang/SA24-Algorithm-Study/blob/main/Image_WIKI/Install_GIt_Desktop/10.PNG?raw=true)  
  
### 7. 또한 자신이 지정한 디렉터리에 로컬 레포지토리가 생성된 것을 확인할 수 있습니다.
![](https://github.com/Hamsik2rang/SA24-Algorithm-Study/blob/main/Image_WIKI/Install_GIt_Desktop/11.PNG?raw=true)  
![](https://github.com/Hamsik2rang/SA24-Algorithm-Study/blob/main/Image_WIKI/Install_GIt_Desktop/12.PNG?raw=true)  
  
로컬 저장소 생성이 완료되면 여러분이 개인 컴퓨터에서 작업을 하듯이 폴더, 파일을 생성/수정할 수 있습니다.  
-----
## 간단한 튜토리얼
깃 클라이언트 설치가 완료되었으므로 간단한 Git 사용법 숙지를 위한 튜토리얼을 진행합니다.
  
Git에서 주로 사용하는 기능은 **Commit(커밋), Push(푸시), Pull(풀)** 이 있습니다.
각각의 기능은 다음과 같습니다.
* **Commit** : 작업한 파일을 서버 레포지토리에 업로드하기 위해 포장합니다. 이 때 어떤 작업을 했는지 Commit Message를 작성하여 표시할 수 있습니다.
* **Push** : 커밋한 내역들을 서버 레포지토리에 반영합니다(업로드). 만약 로컬 레포지토리에 적용되지 않은 최신 버전이 존재할 경우 Pull을 통해 해당 버전을 적용한 후 Push를 진행할 수 있습니다.
* **Pull** : 서버 레포지토리에 반영되어 있으나 자신의 로컬에 반영되어 있지 않은 버전을 내려받습니다(다운로드). Pull 가능한 내역들이 있을 경우 특정 작업을 수행하기 이전에 항상 먼저 수행되어야 합니다.
  
이러한 기능의 실습을 위해 다음 순서를 함께 진행해주세요.
  
### 1. 본인 컴퓨터의 로컬 레포지토리의 Introduce 폴더로 이동합니다.
   
### 2. 해당 폴더에 새로운 텍스트 파일을 생성한 후, 자기 소개를 작성합니다.
![](https://github.com/Hamsik2rang/SA24-Algorithm-Study/blob/main/Image_WIKI/Install_GIt_Desktop/13.PNG?raw=true)
*예시*  
  
### 3. 작성을 완료한 후, 텍스트 파일의 이름을 본인의 이름으로, 확장자명을 `.md` 로 지정합니다.
![](https://github.com/Hamsik2rang/SA24-Algorithm-Study/blob/main/Image_WIKI/Install_GIt_Desktop/14.PNG?raw=true)  
***참고: md는 Markdown의 약어이며, 이는 Github에서 글을 작성하기 위한 일종의 문법입니다.***
    
### 4. 파일을 생성한 후 GitHub Desktop을 다시 확인하면 아래와 같이 새로운 파일이 추가되었음을 확인할 수 있습니다.
![](https://github.com/Hamsik2rang/SA24-Algorithm-Study/blob/main/Image_WIKI/Install_GIt_Desktop/15.PNG?raw=true)  
  
### 5. 깃 클라이언트 화면 좌측 하단의 `Summary` 란에 **커밋 메시지**를 작성합니다.
![](https://github.com/Hamsik2rang/SA24-Algorithm-Study/blob/main/Image_WIKI/Install_GIt_Desktop/16.PNG?raw=true)  
** 커밋 메시지(Commit Message)란, 커밋을 진행할 때 해당 커밋이 어떠한 작업에 대한 커밋인지 알리는 용도로 작성하는 메모를 말합니다.**  
** 커밋(Commit)은 작업자가 작업한 여러 파일들을 서버 레포지토리에 업로드하기 위해 한 데 모아 포장하는 것을 말합니다.**  
우리가 누군가에게 택배를 보낼 때 박스 안에 보낼 물건들을 차곡차곡 넣은 후 박스를 포장하고 안의 물건이 어떤 물건인지 작성해 스티커를 붙이는 것을 상상해 보세요.  
이 때 박스에 물건(작업한 파일들)을 담아 포장하는 것이 커밋이며, 박스 안의 물건에 대해 기입하는 것을 커밋 메시지 작성에 비유할 수 있습니다.  
  
커밋 메시지는 일반적으로 **#이슈번호 메시지** 형식으로 간단히 작성합니다.  
(참고로 본 스터디 페이지에서는 고유 커밋 메시지 양식을 가지며, [**문제 업로드 방법**](https://github.com/Hamsik2rang/SA24-Algorithm-Study/wiki/%EB%AC%B8%EC%A0%9C-%EC%97%85%EB%A1%9C%EB%93%9C-%EB%B0%A9%EB%B2%95)에서 확인 가능합니다.)  
본 튜토리얼에서 자기소개 올리기 이슈에 할당된 이슈 번호는 1번이므로, #1을 앞에 입력합니다.
  
> #1 임용식 자기소개 업로드
### 6. 커밋 메시지를 작성한 후 좌측 하단의 `Commit to main` 파란색 버튼을 눌러 커밋을 완료합니다.
![](https://github.com/Hamsik2rang/SA24-Algorithm-Study/blob/main/Image_WIKI/Install_GIt_Desktop/18.PNG?raw=true)  
커밋을 완료하면 깃 클라이언트 메인에 `Push Origin` 버튼이 표시됩니다.  
또는 클라이언트 상단의 `Repository` 탭을 클릭해 Push/Pull을 행할 수 있습니다.  
만약 커밋을 취소하고 싶다면 화면 좌측 최하단의 `undo`버튼을 통해 커밋 기록을 되돌릴 수 있습니다.

### 7. Push Origin 버튼을 클릭하여 Push를 완료합니다.
화면에 Push 관련 카드(Push Origin버튼이 포함된 카드)가 사라진 경우 정상적으로 Push가 완료된 것입니다.

### 8. 클라이언트 좌측의 History 탭에 들어가 전체 작업자들의 커밋 내역(로그)를 확인할 수 있습니다.
![](https://github.com/Hamsik2rang/SA24-Algorithm-Study/blob/main/Image_WIKI/Install_GIt_Desktop/19.PNG?raw=true)