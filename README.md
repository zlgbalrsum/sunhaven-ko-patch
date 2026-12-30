<p align="center"><img src="guide/banner.png" width="100%" alt="선 헤이븐 한글패치"></p>

<p align="center"><b>Sun Haven 비공식 한국어 패치</b><br>
Windows 64비트 · Steam 빌드 <code>24721658</code> · v2.1.7</p>

<p align="center"><a href="https://github.com/zlgbalrsum/sunhaven-ko-patch/releases/download/v2.1.7/sunhaven-ko-patch-v2.1.7.zip"><img src="guide/download.png" width="288" alt="한글패치 ZIP 받기"></a><br>
<a href="https://github.com/zlgbalrsum/sunhaven-ko-patch/releases/tag/v2.1.7">v2.1.7 배포 안내와 파일 목록</a></p>

제작 창에서 한국어로 물건을 찾고, 게임을 켠 채 대사 크기와 색감을 바꿀 수 있습니다. 이미 설정한 글꼴과 크기는 업데이트 후에도 유지됩니다.

**2.1.7에서 고친 곳**<br>
엘리시아의 수락과 거절 대사가 뒤바뀌던 문제를 고쳤습니다. 앤의 가발, 아기 곰 인형, 우편함처럼 의뢰와 제작 창에서 다르게 부르던 물건의 이름을 맞췄습니다. 선술집 영업시간과 약속 장소, 의뢰에 필요한 수량도 실제 조건에 맞게 다듬었습니다.

**2.1.6에서 고친 곳**<br>
제작 창의 찾기 칸에 ‘냄비’나 ‘나무판자’처럼 한글로 적어도 물건이 나옵니다. 영어로도 그대로 찾습니다. 옷 설명에 ‘상자’로 나오던 말은 ‘상의’로 고쳤습니다. 대화 글자를 키워도 긴 이름이 이름표의 보석을 덮지 않고, 낱말이 줄 끝에서 덜 갈라집니다. 설치할 때 게임 폴더나 글꼴 번호를 잘못 넣으면 다시 묻고, 설정 창은 작은 화면에서도 잘리지 않습니다.

**2.1.2에서 새로 번역한 곳**<br>
메인 메뉴의 패치 노트 그림을 누르면 게임 버전 **3.1, 3.0, 2.5, 2.0**의 변경 사항을 처음부터 끝까지 한국어로 읽을 수 있습니다. **설정 → 조작 설정**의 동작 이름과 키 지정 안내, 제작진의 역할, 아이템 사용법과 여러 알림도 번역했습니다.

## <img src="guide/sprout.png" width="36" alt=""> 처음 설치하기

1. 게임을 완전히 종료한 뒤 **한글패치 받기**를 누릅니다. 받을 파일은 `sunhaven-ko-patch-v2.1.7.zip`입니다.
2. 새 폴더에 **압축을 모두 풀고** `install.bat`을 더블클릭합니다. Python을 따로 설치할 필요가 없습니다.
3. Steam에서 게임을 열고 **Options → Language → Korean**을 고릅니다. 이미 한국어라면 바로 시작합니다.

> 압축을 푼 폴더는 설치 후에도 보관합니다. 글꼴을 고르는 `SunHavenSettings.exe`와 패치를 되돌리는 `restore.bat`이 들어 있습니다.

<p align="center"><img src="guide/divider.png" width="100%" alt=""></p>

## <img src="guide/sun.png" width="36" alt=""> 게임을 켠 채로 맞추기

농장에서 <kbd>F5</kbd>를 누르면 조절판이 열립니다. 대화 중에 열면 읽던 문장에서 바로 크기를 비교할 수 있습니다.

<p align="center"><img src="guide/f5-text.png" width="45%" alt="대화 글자 크기만 130%로 조절한 예시">　<img src="guide/f5-colour.png" width="45%" alt="올리브 정원의 강도를 100%로 맞춘 예시"></p>

| 하고 싶은 일 | 조작 방법 |
| --- | --- |
| 대사만 키우기 | **글자 → 대화 글자 → 크기와 간격**에서 글자 크기를 올립니다. **칸에 맞춤**을 켜면 긴 대사는 다음 줄로 넘기고, 세로 공간이 부족하면 들어가는 만큼만 키웁니다. |
| 색감 바꾸기 | **색감**에서 올리브 정원, 따스한 크림, 저녁 라일락 중 하나를 고릅니다. **원래 색**으로 돌리거나 강도를 0으로 내리면 보정이 꺼집니다. |
| 조금씩 조절하기 | 막대 위에서 휠을 굴리면 한 칸, <kbd>Shift</kbd>를 누르고 굴리면 다섯 칸씩 바뀝니다. |
| 바꾸기 전과 비교하기 | 글자나 색감을 고른 뒤 <kbd>F6</kbd>를 눌러 비교합니다. 마음에 들면 **설정 저장**, 되돌리려면 <kbd>Esc</kbd>를 누릅니다. |
| 버튼 소리 줄이기 | **효과음** 탭에서 소리를 끄거나 음량만 조절합니다. |

## <img src="guide/book.png" width="36" alt=""> 글꼴과 창 크기 고르기

패치 폴더의 **SunHavenSettings.exe**를 엽니다. 갈무리11, Neo둥근모, 고운돋움, 게임 기본 글꼴을 고를 수 있습니다. 고운돋움을 쓰면 대화에만 고운바탕을 쓸 수도 있습니다.

<p align="center"><img src="guide/desktop.png" width="85%" alt="글자 탭의 글꼴 선택과 대화 예문 미리보기"><br><sub>설치 전에도 예문으로 글꼴을 비교할 수 있습니다.</sub></p>

**창 크기** 탭에서 16:9 유지, 자유롭게, 게임에 맡기기를 선택합니다. 게임과 설정 창이 연결되면 바꾼 내용을 바로 미리 볼 수 있습니다. 게임이 꺼져 있으면 다음 실행부터 적용됩니다.

## <img src="guide/envelope.png" width="36" alt=""> 설치와 사용 중 도움이 필요할 때

<details>
<summary><b>게임 폴더를 찾지 못하거나 빌드가 다를 때</b></summary>

설치 창이 게임 폴더를 물으면 Steam 라이브러리에서 Sun Haven의 **관리 → 로컬 파일 보기**를 누르고, 열린 폴더의 주소를 붙여 넣습니다. 폴더를 직접 지정하려면 패치 폴더에서 명령 프롬프트를 열고, 아래 예시의 경로를 실제 게임 폴더로 바꿔 실행합니다.

```bat
install.bat --game-dir "D:\SteamLibrary\steamapps\common\Sun Haven"
```

빌드가 다르면 설치가 중단됩니다. 새 빌드를 지원하는 패치가 필요합니다.

</details>

<details>
<summary><b>F5가 열리지 않을 때와 기본 단축키</b></summary>

입력칸을 사용 중이면 먼저 입력을 마칩니다. PC 설정 창의 **단축키** 탭에서 다른 기능과 키가 겹치지 않는지 확인합니다. 기본 설정에서는 F8 또는 F1로 글꼴을 바꾸고, F9로 설정을 다시 읽습니다. F10을 누르면 화면을 캡처합니다.

</details>

<details>
<summary><b>업데이트와 원상 복구</b></summary>

게임을 끈 다음 새 ZIP을 별도 폴더에 풀고 새 `install.bat`을 실행합니다. 기존 설정을 유지하려면 글꼴을 따로 지정하지 않습니다. 설정을 바꿀 때는 새 폴더의 `SunHavenSettings.exe`를 엽니다.

제거할 때는 `restore.bat`을 실행합니다. 설치 후에 수정한 파일은 게임 폴더의 `SunHavenKoreanPatch-Recovered`에 따로 보관됩니다. 설치 기록이나 백업에 오류가 뜨면 BepInEx 폴더와 백업을 그대로 둡니다.

</details>

## 이용 안내

> **깡통 안에서만 써 줘! 깡통(kkangtong) 안에서는 수정 · 공유 자유, 언급해 주면 나깡이 기뻐함!**

<details>
<summary><b>저작권과 라이선스</b></summary>

정품 게임이 필요한 비공식 팬 패치입니다. 원작의 상표와 게임 자료에 대한 권리는 Pixel Sprout Studios와 각 권리자에게 있습니다. 번역물은 비영리 한글패치 용도이며, 패치 도구와 문서의 이용 조건은 [라이선스](LICENSE)에 명시되어 있습니다.

배포 ZIP에 BepInEx와 UnityDoorstop, 글꼴별 라이선스가 함께 들어 있습니다. 안내 그림은 이 패치를 위해 직접 그렸습니다. 설정 화면은 패치의 조절판과 예문으로 구성했습니다.

</details>
