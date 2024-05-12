작성 일시 : 2024.05.12<br>

- 프로젝트 제작시 새로 생성혹은 폰트와 오디오는 아래의 표를 참고하여 명명규칙을 지켜 작성해 주세요<br>

# The Factory 명명 규칙

## 일반 규칙
| 항목 | 내용 |
| --- | --- |
| 언어 | 영어 |
| 종속성 | 같은 폴더에 저장 |
| 접두사 | 애셋 형식에 따라 결정 |
| 숫자 | 두 자리 사용 |
| 구분자 | 밑줄(_) |


## 접두사
애셋 형식|접두사|예시|비고
----|---|---|---
액터|A_|A_Container|&nbsp;
블루프린트|BP_|BP_Player|&nbsp;
블루프린트 인터페이스|BPI_|BPI_Item|&nbsp;
머티리얼|M_|M_MainCharacter|&nbsp;
머티리얼 인스턴스|MI_|MI_MainCharacter|&nbsp;
<br/>

## 접미사

| 애셋 형식 | 접미사 | 설명 |
| --- | --- | --- |
| 텍스쳐 | _D | 디퓨즈/컬러 맵 |
| 텍스쳐 | _N | 노멀 맵 |
| 텍스쳐 | _E | 에미시브 맵 |
| 텍스쳐 | _M | 마스크 맵 |
| 텍스쳐 | _R | 거칠기 맵 |
| 텍스쳐 | _MT | 메탈릭 맵 |
| 텍스쳐 | _S | 스페큘러 맵 |
| 텍스쳐 | _DP | 디스플레이스먼트 맵 |
| 텍스쳐 | _AO | 앰비언트 오클루전 맵 |
| 텍스쳐 | _H | 하이트 맵 |
| 텍스쳐 | _F | 플로우 맵 |
| 텍스쳐 | _L | 라이트 맵 (사용자 정의) |

## 애니메이션

| 애셋 형식 | 접미사 | 설명 |
| --- | --- | --- |
| 애니메이션 블루프린트 | _AnimBP | |
| 피직스 애셋 | _Physics | |
| 스켈레톤 | _Skeleton | |
| 블렌드스페이스 | _BlendSpace | |
| 애님몽타주 | _Montage | |

## 텍스쳐 마스크 채널

| 채널 | 설명 |
| --- | --- |
| R | 메탈릭 |
| G | 거칠기 |
| B | 앰비언트 오클루전 |

<br/>


<br/><br/>
- 동일한 레밸에서 다른 구역에 사용되는 액터를 구분하기위해 Area를 사용하여 구분하게 됩니다.<br/>
&nbsp; ex ) M_Grass_01_Area01, M_Grass_02_Area05

## 콘텐츠 디렉토리

| 폴더 | 내용 |
| --- | --- |
| Content\AI | AI 관련 애셋 |
| Content\Animations | 캐릭터 애니메이션 |
| Content\Base | 기본 애셋 (머티리얼 함수 등) |
| Content\Characters | 캐릭터 메쉬/블루프린트/스켈레톤 |
| Content\Experimental | 개발 중 애셋 |
| Content\Effects | 파티클 효과 |
| Content\Environment | 환경 관련 애셋 |

## 레벨 디렉토리

| 레벨 | 설명 | 비고 |
| --- | --- | --- |
| StageLevel\FactoryComplex | 전체 공장 단지를 포함하는 레벨 | |
| StageLevel\FactoryInterior | 큰 컨테이너를 포함하는 공장 내부 | |
| StageLevel\Dormitory | 3층 건물 기숙사 | |
| StageLevel\Office | 2층 건물 사무실 | |
| StageLevel\Warehouse | 물품 보관 창고 | |
| StageLevel\Dock | 배와 연결하는 부둣가 | |
| StageLevel\test | test 환경 | |




## Area(Level 공통)

| Area 01 | Area 02 | Area 03 |
|---------|---------|---------|
| Area 04 | Area 05 | Area 06 |
|---------|---------|---------|
| Area 07 | Area 08 | Area 09 |

## 각 Level 별 특정된 계층, Area 별로도 도입한 물품 비교

| 애셋 분리 포기 | 접미사 | 예시            | 비고            |
|-----------|------|-----------------|---------------|
| Area      | Area01 | A_fireplug_Area01_1 | Area01의 소화전 1번 |
| Area      | Area05 | M_Grass_01_Area05   | Area05의 머터리얼    |