# 현란무답제 (絢爛舞踏祭) PS2 한글 패치 2.0

『현란무답제』는 2005년 PS2로 나온 실시간 드라마 시뮬레이션입니다. 화성의 바다를 항해하는 잠수함 ‘새벽의 배’에서 승무원들과 생활하고, 전투가 벌어지면 수중 전투 기체 RB를 타고 출격합니다. [개발사 작품 소개](https://www.alfasystem.net/game/kenran/) · [게임 소개 기사](https://game.watch.impress.co.jp/docs/20040705/kenran.htm)

**2.0에는 1.0의 한글화가 모두 들어 있습니다.** 1.0으로 플레이하던 분도 일본판 원본 ISO에 2.0을 한 번만 적용하면 됩니다.

작업자: [snowyegret](https://github.com/snowyegret23) · [aabb0423](https://github.com/aabb0423)

## xdeltaUI로 패치하기

본인이 소장한 PS2 일본판 디스크(`SCPS-15085`, `VER 1.01`)에서 추출한 원본 ISO를 준비하세요. 새 ISO를 저장할 드라이브에는 약 3 GB의 여유 공간이 필요합니다.

1. GitHub의 **Releases**에서 `Kenran_Butousai_Korean_patch_2.0.zip`을 받아 압축을 풉니다.
2. Windows용 xdeltaUI를 받아 압축을 풉니다. `xdeltaUI.exe`와 `xdelta.exe`를 같은 폴더에 둔 채 `xdeltaUI.exe`를 실행하세요. [xdeltaUI 받기](https://www.gamebrew.org/wiki/Xdelta_UI)
3. **Apply Patch** 탭에서 아래 세 칸을 채웁니다.

| xdeltaUI 항목 | 선택할 파일 |
| --- | --- |
| **Patch** | 압축을 풀면 나오는 `Kenran_Butousai_Korean_patch_2.0.xdelta` |
| **Source File** | 일본판 원본 ISO |
| **Output File** | 한글판을 저장할 위치와 원본과 다른 새 파일 이름. 확장자는 `.iso`로 씁니다. 예를 들어 `Kenran_Butousai_Korean_2.0.iso` |

**Patch** 버튼을 누르고 **File patched successfully**가 뜨면, **Output File**에 지정한 한글판 ISO를 실행하세요.

1.0이 필요하면 별도 배포 파일 `Kenran_Butousai_Korean_patch_1.0.xdelta`를 받아 **Patch**에서 고르세요. **Source File**은 같은 일본판 원본 ISO를, **Output File**은 `Kenran_Butousai_Korean_1.0.iso`처럼 새 이름을 지정합니다.

<details>
<summary>ISO 크기와 SHA-256 확인값</summary>

각 ISO의 크기는 2,841,182,208바이트입니다.

| 파일 | SHA-256 |
| --- | --- |
| 일본판 원본 | `1a81417920a7ad878978be5b0907493e3dfcf3d72de93c480f354832f0446973` |
| 한글판 1.0 | `a7e3885abdaec257b349fd084ecf9f554de6944cf04ec0a77237fa00f03bd146` |
| 한글판 2.0 | `93652e5a1df2bba56f6676cc3185edab10599a8262e49c850e49c4e56fc6305c` |

</details>

## PCSX2 화면 설정과 저장 불러오기

2.0에는 16:9 와이드스크린이 내장되어 있습니다. 게임 목록에서 한글판을 우클릭한 뒤 **속성 → 그래픽 → 종횡비**를 **16:9**로 맞추세요. 치트 설정은 꺼 두셔도 됩니다.

1.0에서 이어 하려면 2.0 ISO로 게임을 시작한 뒤 타이틀 화면에서 메모리카드에 저장한 게임을 불러오세요.

## 1.0 한글화

- 승무원 대사와 선택지, 말풍선, 함내 호출을 번역했습니다. 인물 이름과 호칭, 캐릭터를 만들 때 고르는 칭호도 한글로 표시됩니다.
- 이벤트 대사, 뉴스, 함내에서 읽는 책과 자료, 메뉴와 도움말, 아이템 이름과 설명을 번역했습니다.
- 도시와 시설 이름, 선내 구역과 엘리베이터 목적지, 항해·작전·전투·정비 화면을 번역하고 게임 글꼴에 한글을 추가했습니다.
- 대사에 인물 이름 대신 `#話者` 같은 기호가 나오거나 긴 칭호 뒤의 글자가 ‘＝c’처럼 깨지던 문제를 고쳤습니다.

## 2.0 변경점

- **번역과 화면** 등장인물과 단체 등이 허구임을 알리는 고지문을 한글로 바꿨습니다. 전투 접촉 목록의 장비명 ‘봄가드’를 번역하고, 격납고 입구 표지를 문과 바닥에 쓰인 `HD.`로 통일했습니다. 16:9 화면에 맞춰 가로 시야도 조정했습니다.
- **저장과 함내 생활** 타이틀에서 메모리카드 저장을 불러올 때 게임이 멈추던 문제를 고쳤습니다. 출발 직전 승객이 계속 타서 엘리베이터 문이 닫히지 않던 문제와 조타수 교대 뒤 이전 부상 명령이 남던 문제도 손봤습니다.
- **항해와 전투** 같은 선박을 거듭 보고하거나 새 접촉을 보고하지 않던 경우를 고쳤습니다. 전투 종료와 RB 출격이 겹칠 때 함장 선택창과 조종석을 닫도록 했습니다. 정박 중 부품 마모, RB 장비 교체 뒤 기뢰 수량, 비행 점검의 정비율 판정도 바로잡았습니다.
- **회의와 파견** 회의에서 의결한 대상과 실제로 파견되는 대상이 달랐던 문제와 장기 파견의 마지막 하루가 빠지던 문제를 고쳤습니다.
- **도시 정세와 인물 이벤트** 우군이 도시를 점령한 뒤 정권과 의석을 잘못 배정하던 문제를 고쳤습니다. 다른 뉴스 때문에 동료의 합류 기회가 사라지거나 사망·이탈한 인물이 다시 등장하던 경우도 수정했습니다.

개별 인물과 이벤트에 관한 자세한 내용은 ZIP에 든 `변경점과 버그 수정.txt`에 있습니다. 해당 문서 뒷부분에는 이야기 스포일러가 있습니다.

## 제작 및 저작권

이 한글 패치는 팬이 만든 비공식 번역입니다. 게임과 캐릭터, 그림, 음악, 영상의 권리는 각 권리자에게 있습니다. 패치를 공유하실 때는 GitHub 릴리스에 올린 패치 파일을 이용해 주세요.

- 원작 © 2005 Sony Computer Entertainment Inc./KenRan Project. [개발사 저작권 표기](https://www.alfasystem.net/game/kenran/)
- Arapapa가 만든 16:9 와이드스크린 코드를 사용했습니다. [원본 코드](https://github.com/PS2-Widescreen/OPL-Widescreen-Cheats/blob/main/CHT/SCPS_150.85.cht)
- 한글 글꼴은 Noto Sans KR Bold를 사용했습니다. 글꼴 라이선스(SIL Open Font License 1.1)는 ZIP의 `licenses/NotoSansKR-OFL.txt`에 있습니다.
