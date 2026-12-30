# 인수인계 — 서울 유입 고령인구 생활이동 목적별 다수준 분석

로컬 Claude Code에서 이어가기 위한 요약. 저장소: `tmd8929-cyber/claude_Choo`,
브랜치 `claude/awesome-mccarthy-hn9nn5`. 세부 사항은 `README.md`에 더 있음.

## 배경
- 이전 원고(HWP): 「수도권 청년들은 어떤 이유로 서울에 오는가」(2022.08 서울생활이동 시군구 자료,
  청년 20–34세). 랜덤포레스트 + 음이항회귀로 W(주간상주지)/E(그 외) 이동을 분석했으나,
  **다수준 모형은 다중공선성과 코드 오류로 완성하지 못함.**
- 이번 작업: 같은 자료로 **65세 이상 고령인구**의 서울 유입을 목적별(H/W/E)로 다수준 분석.
  막혔던 원인을 고쳐서 다수준 모형까지 완성하는 것이 목표.

## 막힌 원인과 수정 (README "이전 연구에서 모형이 막힌 원인과 수정" 표 참고)
| 문제 | 원인 | 수정 |
|---|---|---|
| 다중공선성 | 지역변수를 (도착−출발) **차이**로 만들어 출발지·도착지 효과와 완전 공선 | 출발(`o_`)·도착(`d_`,`g_`) 변수를 **따로**, 지역 식별자는 **무선효과**로 |
| 상위 단위 부족 | 도착 25개 구에 지역변수 5개 이상 넣음 | 도착을 **행정동(427개)** 으로 내림 → 동 단위 VIF 모두 5 미만(합성자료) |
| log(이동량)+음이항 | 가정 위반 | 원값에 NB2(log link) |
| 주중5/주말2 사후보정 | 셀마다 관측일수 다름 | `offset(log(일수×시간))` |
| 0 이동 셀 제외 | 선택편의 | 코호트 격자 전체를 0으로 채움 |
| W/E 분리모형 비교 불가 | 검정 불가 | 통합모형 + 목적×변수 상호작용, 목적별 조건부 IRR |

## 지금까지 만든 것
```
src/config.py      정의 전부 (고령기준, 코드 접두어, 목적 매핑, 시간대, POI 분류 규칙)
src/preprocess.py  원자료 → 고령·서울유입 필터, 목적 H/W/E, 5세연령, 주중주말×시간대
src/regional.py    행정동 경계 + 100m 격자 + 시설좌표 → 반경 접근성·밀도·최근접거리
src/cohort.py      코호트 격자(0 채움) + offset + 지역변수 부착(o_/d_/g_) + VIF
R/common.R         glmmTMB 공통 함수 (분산분해/VPC, IRR, 목적별 조건부 효과)
R/mlm_dong.R       도착 행정동⊂자치구 3수준 NB2 GLMM (D0~D4)
R/mlm_gu.R         출발 시군구×도착 자치구 교차분류 NB2 GLMM (M0~M4)
scripts/get_boundary.sh   행정동 경계 다운로드 (vuski/admdongkor, SGIS 원자료)
scripts/make_synthetic.py 합성 시설·인구·이동 생성 (검증용)
.env.example       필요한 키 이름 목록 (값 없음, 커밋 안전)
```

## 합성 데이터 검증 완료 (README "합성자료 검증" 표)
실제 행정동 경계 위에 효과를 심은 가짜 자료로 전체 파이프라인을 끝까지 돌림.
- 동 단위: E 목적×병원접근성 IRR 심은값 1.65 → 추정 1.55 (1.48–1.62). 효과 없는 변수 8개는 0.97–1.03으로 정상.
- 구 단위(25개)로 합치면 같은 효과가 사라짐 → **도착지는 반드시 동 단위로 분석**.
- 모든 모형(D0–D4, M0–M4) glmmTMB Hessian 정칙(pdHess=TRUE) 확인.

## 아직 안 된 것 / 필요한 것
1. **실제 원자료**: 서울생활이동(경기·인천→서울, 65세+, 최근 1개월), 시설 좌표, 100m 격자인구.
   이번 세션은 네트워크 정책상 `data.seoul.go.kr`, `sgis.kostat.go.kr`, `kosis.kr`, `data.go.kr` 등에 접속 불가.
   **로컬에서는 이 사이트들에 직접 접속 가능한지부터 확인.**
2. **API 키** (`.env.example` 참고). **`.env`를 읽는 코드와 자동 수집 코드는 아직 없음** — 파일을 직접 받으면 키 없이 시작 가능:
   - `SGIS_KEY`/`SGIS_SECRET` — 선택(100m 격자 인구·고령인구). 없으면 면적 가중으로 동작
   - `SEOUL_API_KEY` — 노인복지시설·지하철역 좌표
   - `DATA_GO_KR_KEY` — 심평원 병원정보(병원·의원 좌표)
   - `KOSIS_KEY` — 선택
   - SGIS 100m 격자는 API 키와 별도로 **자료제공 신청**(승인 며칠 소요)이 필요할 수 있음. 격자인구 없이도
     `src/regional.py`는 면적 가중으로 동작하니, 신청 넣어두고 먼저 진행 가능.
3. **행정동 경계**: `bash scripts/get_boundary.sh`로 GitHub에서 받음(로컬은 네트워크 문제 없을 것).
4. **POI 업종 분류 다듬기**: `POI_RULES`(config.py)가 규칙 기반 키워드 매칭이라 실제 상가정보 받으면
   `poi_uncategorized.csv`에 빠지는 업종이 많을 것. AI로 재분류해 규칙을 보강할 것.
5. **미실행**: 실제 데이터로 `src/regional.py` → `src/cohort.py` → `R/mlm_dong.R` 전체를 한 번도 못 돌려봄
   (전부 합성자료로만 검증). 실행 시간·수렴 여부를 실데이터로 재확인 필요.

## 로컬 실행 순서
```bash
git clone https://github.com/tmd8929-cyber/claude_Choo.git && cd claude_Choo
git checkout claude/awesome-mccarthy-hn9nn5
pip install -r requirements.txt
# R: Windows는 CRAN에서 R 설치 후 R 콘솔에서 install.packages(c("glmmTMB","data.table"))
#    Ubuntu는 apt-get install r-base-core r-cran-glmmtmb r-cran-data.table
# Windows에서는 bash 스크립트·줄바꿈(\)을 Git Bash에서 실행하고 Rscript가 PATH에 있어야 함

cp .env.example .env   # 키 채우기

bash scripts/get_boundary.sh
# 원자료(CSV) → data/raw/
# 시설좌표 → data/regional/poi/*.csv, 격자인구 → data/regional/grid_pop.csv (README 표 참고)

python -m src.preprocess
python -m src.regional
python -m src.cohort --dest-level dong --time-var timeband
Rscript R/mlm_dong.R data/processed/cohort_dong.csv outputs \
  "d_acc_hospital,d_acc_clinic,d_acc_welfare,d_acc_market,d_dist_subway"
```

## 다음 단계: 페르소나 데이터 결합 (미구현)
자료: Hugging Face `nvidia/Nemotron-Personas-Korea` (합성 100만 명, 19세 이상, 약 2GB, CC BY 4.0).
주요 컬럼: sex, age, province, district, marital_status, family_type, housing_type, education_level, occupation, hobbies_and_interests_list

1. 먼저 페르소나 없이 실데이터로 기본 모형을 돌린다.
2. 경기·인천 65세 이상을 **출발 시군구 × 성별 × 5세 연령**으로 집계한다(독거·취업·학력·취미 비율).
   district 이름을 시군구 코드에 맞추고, 셀별 표본 수를 확인해 작은 셀은 연령을 묶는다.
3. 변수마다 시군구 간 차이가 실제로 있는지 확인한다. 시도 단위로만 배정된 변수면 시군구 효과를 볼 수 없다.
4. 구 단위 모형(`R/mlm_gu.R`)에 먼저 붙인다. 동 단위(`R/mlm_dong.R`)는 출발지를 합산하므로 그대로는 못 붙인다.
   `cohort.py --with-origin`과 출발지 무선효과 추가가 필요하다.
5. 넣기 전후의 AIC, 출발지 분산, 계수를 비교하고, 독거·학력 등은 KOSIS 실제 통계로 교차검증한다.

주의: 합성 자료라 새로운 관측 정보가 아니며 일부 변수 간 독립을 가정했다. 개인 단위 연결이 아니라
집계 특성이므로 개인 효과로 해석하지 않는다(생태학적 오류).

## 로컬 Claude Code에 그대로 붙여넣을 프롬프트
> claude_Choo 저장소의 claude/awesome-mccarthy-hn9nn5 브랜치에서 HANDOFF.md와 README.md를 읽고 이어서 해줘.
> Windows 환경이야. 생활이동 CSV는 data/raw/에 있어. 먼저 실제 컬럼과 코드체계를 확인하고 페르소나 없이
> 기본 모형을 돌린 다음, HANDOFF의 "페르소나 데이터 결합" 순서대로 진행해줘.
