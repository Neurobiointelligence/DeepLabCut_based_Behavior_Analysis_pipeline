# Preprocessing pipeline — Behavior · FIP · Miniscope

마우스 실험의 원본 데이터를 분석할 수 있는 값으로 바꾸는 전처리 노트북 모음입니다. 행동 영상은 DeepLabCut으로 추적하고, fiber photometry(FIP)와 miniscope 신호는 각각 따로 처리합니다. 결과는 모두 세션 폴더의 `Analysis/` 아래에 저장됩니다.

그림과 통계는 [Data_plot_pipeline](https://github.com/Neurobiointelligence/Data_plot_pipeline) 저장소에 있고, 여기서 만든 결과만 읽습니다.

| 폴더 | 하는 일 | 노트북 | 만드는 것 (세션 폴더 안) |
|---|---|---|---|
| [`Behavior_preprocessing`](Behavior_preprocessing) | ROI, DLC 라벨링 · 학습 · 추론, 행동 지표 | `1` `2a` `2b` `2c` `4` (`4b` `4c`) | `Analysis/behavior_analysis` |
| [`FIP_preprocessing`](FIP_preprocessing) | 415 nm 보정, dF/F, z-score, SNR | `3` | `Analysis/fip_analysis` |
| [`Miniscope_preprocessing`](Miniscope_preprocessing) | 움직임 보정, 세포 추출, QC 판정 | `5` | `Analysis/miniscope_analysis` |

노트북 번호는 **실행 순서**입니다. FIP(`3`)를 행동 전처리(`4`)보다 먼저 돌립니다. `4b` 는 shelter 를 세션 도중 옮긴 실험, `4c` 는 추적이 없는 세션 (homecage opto) 에만 쓰는 선택 단계입니다.

---

## 파이프라인 흐름

```mermaid
flowchart TD
    subgraph BEH["Behavior_preprocessing"]
        ROI["make_ROI_from_videos.py"] --> J[("roi_info.json")]
        L["1 DLC labeling"] --> T["2a DLC train"] --> I["2b DLC inference"]
        I -. 추적이 나쁠 때 .-> R["2c DLC refine"] -. 재학습 .-> T
        J --> I
        I --> D[("*_filtered.csv")]
        D --> B["4 Behavior preprocessing"]
        J --> B
        B --> BP[("behavior_analysis/")]
        B -. shelter 를 옮긴 세션만 .-> SR["4b Shelter relocation"] --> BP
        EO["4c Events only (추적 없는 세션)"] --> BP
    end
    subgraph FIP["FIP_preprocessing"]
        F["3 FIP preprocessing"] --> FP[("fip_analysis/")]
    end
    subgraph MINI["Miniscope_preprocessing"]
        M["5 Miniscope preprocessing + QC"] --> MP[("miniscope_analysis/")]
    end
    PL["Data_plot_pipeline 저장소"]
    FP -. 시간 격자 .-> B
    FP --> PL
    BP --> PL
    MP --> PL
```

**새 세션이 생겼을 때:** ROI → `2b` → `3` (FIP가 있으면) → `4`
**Miniscope 세션:** `5` (전처리 + QC 판정)
**모델을 만들거나 고칠 때만:** `1` → `2a` (추적이 나쁘면 `2c` → `2a`)

각 단계는 앞 단계가 세션 폴더에 저장한 파일을 읽습니다. `3`부터는 첫 노트북에서 세션을 고른 뒤 다음 노트북에서 `SESSION_PATHS = 'last'`로 두면 같은 세션이 이어집니다. 같은 PC라면 Data_plot_pipeline에서도 됩니다.

---

## 저장소 구성

```
├── pipeline_utils.py                      # 3·4·5번이 같이 쓰는 함수 (세션 선택, 저장 위치, 편집용 PDF)
├── environment.yml                        # 3·4·5번용 conda 환경 (Data_plot_pipeline 과 같음)
├── Behavior_preprocessing/
│   ├── make_ROI_from_videos.py            # ROI 설정 GUI → roi_info.json  (+ _설명.txt)
│   ├── 1_DLC_labeling.ipynb               # 영상 추가 · 프레임 추출 · 라벨링 · 라벨 검사
│   ├── 2a_DLC_train.ipynb                 # 데이터셋 · 학습 · 평가 · 모델 QC
│   ├── 2b_DLC_inference.ipynb             # 새 영상 추론 · 필터 · 추적 QC
│   ├── 2c_DLC_refine.ipynb                # 아웃라이어 재라벨링 · 병합
│   ├── 4_Behavior_preprocessing.ipynb     # 위치 정리 · 거리 · 속도 · shelter · 이벤트
│   ├── 4b_Shelter_relocation.ipynb        # (선택) shelter 를 옮긴 세션: 구간별 shelter 기준 다시 계산
│   └── 4c_Events_only.ipynb               # (선택) 추적이 없는 세션: 자극 시각 표만
├── FIP_preprocessing/
│   ├── 3_FIP_preprocessing.ipynb          # 415 nm 보정 · dF/F · z-score · SNR
│   └── fip_joint.py                       # 3번의 415 nm 보정 계산 (GUI 와 같은 Joint 방식)
└── Miniscope_preprocessing/
    ├── 5_Miniscope_preprocessing.ipynb    # 움직임 보정 · CNMF-E 세포 추출 · 행동 시계 맞춤 · QC 판정
    ├── miniscope_qc.py                    # 5번의 QC 계산과 실험을 계속할지 판정
    ├── miniscope_cnmfe/                   # 5번이 부르는 계산 스크립트 (miniscope-cnmfe 스킬과 같은 내용)
    └── environment_caiman.yml             # 5번의 세포 추출 (CaImAn) 용 conda 환경
```

> 노트북만 따로 옮기지 말고 **저장소 폴더째로** 쓰세요. 폴더 하나만 복사해도 안 됩니다. `3`·`4`·`5`는 저장소 맨 위의 `pipeline_utils.py`를 같이 씁니다.
>
> `pipeline_utils.py`와 `environment.yml`은 Data_plot_pipeline에도 똑같은 파일이 있습니다. **한쪽을 고치면 다른 쪽에도 복사하세요.** 결과 파일의 위치나 열 이름을 바꿀 때는 Data_plot_pipeline 노트북도 같이 고쳐야 합니다.

---

## 요구 환경

환경 두 개를 씁니다. Miniscope를 분석할 때만 하나가 더 필요합니다.

| 환경 | 쓰는 곳 | 설치 |
|---|---|---|
| DLC (Python 3.10, `deeplabcut` 3.x, CUDA `torch`) | ROI 스크립트, `1`, `2a`, `2b`, `2c` | 아래 |
| `nbi_fip_analysis` (Python 3.11) | `3`, `4`, `5` | `conda env create -f environment.yml` |
| `caiman` | `5`가 계산할 때 따로 불러 씀 (커널로 고르지 않음) | `conda env create -f Miniscope_preprocessing/environment_caiman.yml` |

```bash
conda create -n dlc python=3.10
conda activate dlc
pip install "deeplabcut[gui]" napari-deeplabcut opencv-python
# torch 는 CUDA 버전에 맞춰 https://pytorch.org 에서 설치
```

> **주의** — ROI 스크립트와 라벨링에는 화면이 필요합니다. 나머지 노트북은 설정 셀에 경로를 적으면 선택 창 없이 돌아갑니다.

---

## 데이터 폴더 구조

`2b`부터 모두 **세션 폴더 단위**로 동작합니다. `Analysis/` 아래는 노트북이 만듭니다.

```
<animal>_<YYYY-MM-DD_HH-MM-SS>/
├── roi_info.json                    # ROI 스크립트 산출물 (필수)
├── behavior/
│   ├── ..._timeline_events.csv      # 자극/이벤트 로그 (필수)
│   ├── ..._session_timestamps.csv   # 세션 start/save 시각 (권장)
│   └── ..._topcamera_log.csv        # 프레임별 타임스탬프 (필수)
├── behavior-videos/
│   ├── ..._topcamera.avi
│   ├── ...DLC..._filtered.csv       # 2b 결과 → 4번이 읽음
│   └── ..._shelter.csv              # 2b 결과, 프레임별 은신처 안/가려짐 (ROI 가 있을 때)
├── fip/                             # Fiber photometry (선택)
│   └── ..._415nm_raw.csv, ..._470nm_raw.csv, ..._565nm_raw.csv
├── metadata-dir/                    # 선택 (Red sensor ON/OFF 로 코호트 판별)
└── Analysis/
    ├── fip_analysis/                # 3번 결과
    ├── behavior_analysis/           # 4번 결과
    ├── miniscope_analysis/          # 5번 결과
    └── plots/                       # Data_plot_pipeline 이 그린 세션 그림
```

### 파일명 규칙 두 가지

수집 시기에 따라 `behavior/` 안의 파일명 규칙이 다릅니다. **내용은 동일하고 이름만 다릅니다.**

| | 구버전 | 신버전 |
|---|---|---|
| 카메라 로그 | `<animal>_topcamera_log_<timestamp>.csv` | `<sessionID>_topcamera_log.csv` |
| 이벤트 | `timeline_events.csv` | `<sessionID>_timeline_events.csv` |
| 세션 시각 | `session_timestamps.csv` | `<sessionID>_session_timestamps.csv` |

전처리 노트북은 두 규칙을 모두 인식합니다.

---

## 입력 파일 규격

### `roi_info.json`

`make_ROI_from_videos.py`가 생성합니다.

```jsonc
{
  "arena_center":      [x, y],       // px
  "arena_radius":      float,        // px
  "arena_diameter_cm": 100.0,        // 스크립트에 하드코딩된 값
  "px_per_cm":         float,        // arena_radius * 2 / 100
  "shelter_points":    [[x, y], ...],// 시계방향 4점
  "shelter_center":    [x, y],
  "landmark1_center":  [x, y],       // 선택
  "landmark1_radius":  float,        // 선택
  "landmark2_center":  [x, y],       // 선택
  "landmark2_radius":  float         // 선택
}
```

> Arena 실제 지름이 100 cm가 아니면 `make_ROI_from_videos.py`의 `arena_diameter_cm` 값을 바꿔야 합니다. 이 값이 모든 cm 단위 지표(거리·속도)의 기준입니다.

### `timeline_events.csv`

UTF-8 BOM이 붙어 있으므로 `encoding='utf-8-sig'`로 읽습니다.

```csv
type,start_timestamp_s,end_timestamp_s,duration_s,frequency_Hz,event
span,58110.43078,58113.44203,3.011,20,Optogenetics
point,78953.124883,,,,Shelter Remove
```

- `start_timestamp_s`는 카메라 로그와 **같은 시계의 절대 시각**입니다. 별도 보정이 필요 없습니다.
- 이벤트 이름: `Threat`, `Optogenetics`, `Shelter Remove`, `Shelter Return`.
- 이름에 `Threat` / `Remove` / `Opto`가 들어간 이벤트를 찾습니다. `Shelter Remove`가 로그에 없거나 시각이 틀리면 `4`번의 `MANUAL_SHELTER_REMOVE`에 영상 재생 시각을 적습니다.

### `session_timestamps.csv`

```csv
event,timestamp_s,local_time,duration_since_start_s
start,57278.721015,2026-08-10 15:54:38.721,
save,59489.623454,2026-08-10 16:31:29.623,2210.902
```

`3`·`4`번은 모든 데이터를 `start ~ save` 구간으로 자르고, 시간축 원점(0 s)을 `start`에 맞춥니다. 이 파일이 없으면 `behavior/*.json`의 시작 시각을 0으로 쓰고 경고를 띄웁니다. 두 노트북이 같은 함수로 읽으므로 시간 0이 항상 같습니다.

### 카메라 로그

헤더 없는 3열 CSV입니다.

```csv
12811406,FRAME, 57274.648192
12811407,FRAME, 57274.6784896
```

`frame_id, type, timestamp_s` 순이며, `timestamp_s`가 `timeline_events.csv`와 같은 시계입니다. 영상 프레임의 시각은 행 순서가 아니라 `frame_id`로 붙이므로, 로그에 빠진 프레임이 있어도 뒤쪽 시각이 밀리지 않습니다.

---

## Behavior 전처리 (`Behavior_preprocessing`)

### ROI 설정

```bash
python Behavior_preprocessing/make_ROI_from_videos.py
```

영상과 저장 폴더를 고르면 영상 중간 프레임이 열립니다.

1. **Arena** 원주 8점 클릭 → 최소외접원으로 중심·반지름 계산
2. **Shelter** 모서리 4점 클릭 — **반드시 시계방향**. 지그재그로 찍으면 폴리곤이 꼬여 shelter 내부 판정이 틀어집니다.
3. **Landmark 1/2** 원주 4점 (선택, `ESC`로 건너뜀)

좌클릭 = 점 추가, 우클릭 = 되돌리기, `ESC` = 취소/건너뛰기. 자세한 내용은 [make_ROI_from_videos_설명.txt](Behavior_preprocessing/make_ROI_from_videos_설명.txt)를 참고하세요.

### 1 — 라벨링 (`1_DLC_labeling`)

**프로젝트 하나에 영상을 계속 추가합니다.** 영상 등록 → 프레임 추출 (`kmeans`) → napari 라벨링 → 라벨 검사. 설정 셀을 채우고 Run All 한 뒤, 라벨링을 저장하면 마지막 검사 셀을 다시 실행합니다.

라벨링 규칙:

- 가려져 안 보이는 부위는 **찍지 않습니다**.
- 좌우 귀는 **마우스 기준**입니다.
- 어려운 프레임도 건너뛰지 말고 보이는 부위만이라도 찍습니다.

라벨 검사는 라벨 안 한 프레임, 부위별 라벨 비율, 좌우 귀가 바뀐 것으로 의심되는 프레임을 보여줍니다. 같은 검사가 `2a`와 `2c`에도 들어 있습니다.

Body parts는 7개이며 아래 순서로 클릭합니다:

```
nose → R_ear → L_ear → neck → body_center → tail_base → tail_end
```

Skeleton: `nose–R_ear`, `nose–L_ear`, `nose–neck`, `neck–body_center`, `body_center–tail_base`, `tail_base–tail_end`

> 프로젝트명과 실험자명은 이후 단계에서 계속 참조되므로 **한 번 정하면 바꾸지 마세요.**

### 2 — 학습 및 추론 (`2a` · `2b` · `2c`)

| 노트북 | 내용 | 실행 시점 | Run All |
|---|---|---|---|
| `2a_DLC_train` | 통합 프로젝트 생성 또는 열기 → 라벨 폴더 흡수 (scorer 이름 자동 통일) → 데이터셋 생성 → 학습 → 평가 → 모델 QC | 라벨 추가 시 | ✅ |
| `2b_DLC_inference` | 추론 → 중앙값 필터 → 라벨 영상 → 추적 QC | **새 영상마다** | ✅ |
| `2c_DLC_refine` | 아웃라이어 추출 → napari 재라벨링 → 라벨 검사 → 병합 | 추적이 나쁠 때만 | ❌ 셀 단위 |
| `4b_Shelter_relocation` | 옮긴 시각 · 새 shelter 위치를 찍어 구간별로 거리 · 체류 · entry 다시 계산 | shelter 를 옮긴 세션만 | ✅ |
| `4c_Events_only` | `timeline_events.csv` → 자극 시각 표 (위치 · 거리 없음) | 추적이 없는 세션만 | ✅ |

`2a`와 `2b`는 첫 `설정` 셀만 채우고 Run All 하면 됩니다.

- **2a** — 라벨링 폴더와 **이름이 같은** 원본 영상을 `VIDEO_DIRS`에서 자동으로 찾아 등록합니다. 빠진 것이 있으면 프로젝트를 건드리기 전에 멈춥니다. 1번에서 바로 라벨링했으면 `LABEL_FOLDERS = []`로 두면 됩니다. train/test는 프레임이 아니라 **영상째로** 나눕니다 (`TEST_VIDEOS`, 비우면 자동). `FINAL_VIDEOS`에 적은 영상은 학습에도 모델 선택에도 쓰지 않고 최종 점수에만 씁니다. 실행할 때마다 새 shuffle 번호로 학습하므로 이전 모델은 그대로 남습니다. 마지막에 출력되는 `CONFIG_PATH`, `SHUFFLE`, `SNAPSHOT`을 `2b`에 적습니다.
- **2b** — 영상 파일이나 세션 폴더를 적거나, 비워 두고 선택 창에서 고릅니다. 이미 끝난 영상은 건너뜁니다. 모델은 `SNAPSHOT`으로 지정하며(예: `"best-130"`), 비워 두면 best 모델을 씁니다. best가 여러 개면 멈추고 목록을 보여줍니다. 사용한 모델은 화면, QC 그림, QC 표에 남습니다. 만들어지는 `_filtered.csv`가 `4_Behavior_preprocessing`의 입력입니다.
- **2c** — 병합 전에 라벨 검사를 합니다. 병합까지 마치면 `2a`로 재학습한 뒤 `2b`로 다시 추론합니다.

**QC** — 기준을 넘으면 "확인 필요"로 표시만 하고 멈추지 않습니다. 기준값은 설정 셀의 `QC`에서 바꿉니다.

| | 보는 것 | 저장 위치 |
|---|---|---|
| 2a 모델 QC | 부위별 train/test/final 오차(px), 학습 곡선, 오차가 큰 평가 프레임 | 평가 폴더의 `QC_model.png` / `.csv` |
| 2b 추적 QC | 몸 중심·귀를 놓친 비율, 튐, 비정상적으로 긴 몸, 좌우 귀 뒤바뀜, 은신처 안에 있던 비율 | 영상 옆 `*_QC.png`, `<DLC 프로젝트>/inference-qc/QC_*.csv` |

세션 폴더에 `roi_info.json`이 있으면 2b QC는 은신처 안 구간을 따로 세고 추적 지표에서 뺍니다. 몸 중심을 놓친 구간의 바로 앞뒤에서 마우스가 은신처에 있었으면 "가려짐"으로 봅니다. 프레임별 결과는 영상 옆 `*_shelter.csv`(`frame, in_shelter, hidden`)에 저장됩니다. **2b 전에 ROI를 만들어 두세요.**

학습 길이는 `EPOCHS`로 정합니다. DLC 3.x의 PyTorch 엔진은 `maxiters`를 사용하지 않습니다.

### 4 — 행동 전처리 (`4_Behavior_preprocessing`)

`2b`의 추적 결과, `roi_info.json`, 카메라 로그, timeline 이벤트를 합쳐 위치 · shelter 거리 · 속도 · shelter 체류 · 이벤트 표를 저장합니다.

- 한 세션에 여러 모델의 추론 결과가 있으면 멈추고 목록을 보여줍니다. `DLC_MODEL = "best-130"`처럼 고르세요. 쓴 파일은 `*_beh_preprocessing_params.json`에 남습니다.
- 카메라 로그와 DLC의 프레임 수가 1 % 넘게 다르면 멈춥니다 (다른 영상의 결과일 수 있음).
- `lost_outside_pct`는 shelter **밖에서** 추적을 놓친 비율입니다. shelter 안에서 가려진 것은 빼고 셉니다.

| 항목 | 기본값 | 의미 |
|---|---|---|
| `DLC_LIKELI_THR` | 0.5 | likelihood 미만 프레임은 보간 |
| `SPD_JUMP_THR` | 500 cm/s | 초과 시 추적 튐으로 보고 보간 (최대 3회 반복) |
| `DIST_SMOOTH_N` | 3 프레임 | 거리 계산용 위치 스무딩 |
| `SPEED_WIN` | 5 프레임 | 속도 계산 간격 |
| `BEHAV['rest_thr']` / `['move_thr']` | 2.0 / 3.0 cm/s | 미만이면 정지 / 초과면 이동 |
| `BEHAV['shelter_dur']` | 3.0 s | shelter 체류로 인정할 최소 시간 |
| `BEHAV['shelter_revisit_gap']` | 2.0 s | 이 안에 다시 들어오면 같은 방문 |
| `BEHAV['genuine_departure_cm']` | 25.0 cm | genuine stay: 직전 체류 뒤 이만큼 멀어졌다 와야 함 |

### 4b — shelter 를 옮긴 세션 (`4b_Shelter_relocation`, 선택)

`4`번은 shelter ROI 를 세션당 하나로 보고 거리 · 체류 · entry 를 계산합니다. 세션 도중 shelter 를 **다른 자리로 옮긴** 실험은 옮긴 뒤 구간의 값이 틀어지므로, 이 노트북에서 옮긴 시각과 새 위치를 찍어 구간(epoch)마다 다시 계산합니다. `4`번이 만든 파일은 그대로 두고 **따로** 저장합니다.

- 창이 떠서 슬라이더로 옮긴 시각을 맞추고, 그 프레임에서 새 shelter 귀퉁이를 클릭합니다 (원본 영상과 카메라 로그 필요). 설정 셀의 `EPOCHS` 에 직접 적어도 됩니다.
- 판정 규칙 (경계 여유 · 재진입 합치기 · 머문 시간 · genuine 거리) 은 그 세션의 `4`번 설정을 그대로 읽어 씁니다.
- 한 번 정하면 `shelter_epochs.json` 이 세션 폴더에 남아, 다시 돌릴 때는 창이 뜨지 않습니다.

| 만드는 것 | 내용 |
|---|---|
| `shelter_epochs.json` (세션 폴더) | 구간 시각과 polygon, 쓴 설정 |
| `behavior_analysis/<세션>_beh_shelter_epochs.csv` | 프레임마다 구간 번호 · shelter 거리 · 안/밖 · 속도 |
| `behavior_analysis/<세션>_beh_events_shelter_epochs.csv` | 구간별 general / genuine shelter stay |
| `behavior_analysis/<세션>_shelter_epochs_qc.png` | 거리 trace + 구간별 궤적 확인 그림 |

Data plot pipeline 에서 `npl.plot('shelter_epochs', sessions)` 로 구간별 entry 반응을 비교합니다.

### 4c — 추적이 없는 세션 (`4c_Events_only`, 선택)

**Homecage opto** 처럼 arena · shelter 가 없고 DLC 추적도 없는 세션용입니다. 위치가 없으니 거리 · 속도 · shelter 체류는 만들 수 없고,
`timeline_events.csv` 의 자극 시각만 `4`번과 같은 형식으로 저장해 `<세션>_beh_events.csv` 를 만듭니다.
`4`번 결과가 이미 있는 세션은 건너뜁니다.

그러면 Data plot pipeline 이 그 세션을 읽어 **신호와 자극 시각만 있으면 되는 그림** (`stim_signal`, `fip_correction`) 을 그립니다.
위치가 필요한 그림은 그런 세션에서 자동으로 건너뜁니다. FIP 신호는 `3_FIP_preprocessing` 을 따로 돌려야 합니다.

---

## FIP 전처리 (`FIP_preprocessing`)

### 3 — FIP 전처리 (`3_FIP_preprocessing`)

415 / 470 / 565 nm 원본을 정렬하고 저역 통과 → 415 nm 보정 → dF/F → 세션 z-score를 계산해 20 Hz 격자로 저장합니다. 채널별 SNR도 계산합니다. FIP가 없는 세션은 건너뜁니다.

**보정은 지금 GUI와 같은 Joint 방식입니다** (2026-11-17 적용). 표백 곡선과 415 nm를 함께 맞추고, 300초 창을 옮겨 가며, 큰 반응 구간은 빼고 다시 맞춥니다. 470 · 565 nm에 똑같이 적용합니다.

- GUI가 2026-11-17 이전에 만든 `Raw_dFF_Data_ROI0.csv`는 옛 방식입니다. 이 노트북은 원본에서 다시 계산하므로 모든 세션이 같은 방식이 됩니다.
- 세션끼리 비교하려면 **모든 세션을 같은 `CORRECTION`으로** 돌려야 합니다. 예전 방식은 `CORRECTION = 'detrend_fast'`로 재현할 수 있습니다.
- **Cell 3b**에서 보정 전 원시 신호를 먼저 확인합니다(`*_fip_raw.png`). 뺄 세션은 그 셀의 `EXCLUDE_SESSIONS`에 적습니다.
- 빛이 없는 채널(값이 카메라 바닥값 1.0)은 자동으로 뺍니다. Data_plot_pipeline `1`은 그 세션을 `..._DA_only` / `..._Ca_only` 코호트로 따로 묶습니다.
- 몇 초 ~ 30초 반응에 맞는 보정입니다. 1분 넘게 이어지는 변화는 기준선에 흡수됩니다.
- SNR은 신호가 없어도 약 1.6입니다. 1.75 아래면 잡음과 구분되지 않습니다.

**`4`번보다 먼저 실행하세요.** 그래야 `4`번이 행동 값을 같은 시간 격자에 맞춘 표(`*_beh_on_fip_grid.csv`)를 만듭니다. 순서가 바뀌어도 Data_plot_pipeline `1`이 직접 맞추므로 결과는 나옵니다.

---

## Miniscope 전처리 (`Miniscope_preprocessing`)

### 5 — Miniscope 전처리와 QC (`5_Miniscope_preprocessing`)

`miniscope/` 원본(UCLA V4, MiniscopeGUI)에서 렌즈 영역 자르기 → 움직임 보정 → CNMF-E 세포 추출 → 행동 시계 맞춤 → QC 판정을 하고 `Analysis/miniscope_analysis`에 저장합니다. `nbi_fip_analysis` 커널로 열고 Run All 합니다. 끝난 단계는 건너뛰고, 설정을 바꾸면 그 단계부터 다시 계산합니다.

- 20분 촬영에 임시 파일이 약 12 GB 생깁니다. C: 가 좁으면 `CACHE_DIR`을 다른 드라이브로 정하세요.
- miniscope PC 시계는 행동 PC와 어긋날 수 있어 쓰지 않습니다 (2026-11-27 세션은 9.2초 차이). Harp 기록으로 맞춥니다.
- 세포 수는 `min_corr` / `min_pnr`에 따라 크게 달라집니다. 세션끼리 비교하려면 같은 값으로 돌리세요.

**QC는 실험을 계속할지까지 제안합니다** (Cell 10). 최종 결정은 그림과 원본 영상을 본 사람이 합니다.

| 제안 | 언제 |
|---|---|
| 계속 / 계속 (조정) | 걸린 항목 없음 / 주의만 있음 |
| 고친 뒤 재촬영 | 촬영 · 움직임 · 시계 항목이 중단 기준을 넘음 |
| 대기 후 재확인 | accepted 세포 12개 미만. 초점을 다시 맞추고 1–2주 뒤 확인 |
| 제외 검토 | 세포가 부족한 채로 주입 후 12주가 지났거나, 1주 넘게 기다린 뒤에도 부족 |
| 촬영 중지 · 확인 | 여러 세포가 초당 0.1회 이상 동시에 켜짐 (간질성 활동 의심) |

기준값은 Cell 1의 `QC_LIMITS`에서 바꿉니다. 공통 기준이 없는 항목(움직임 비율, 세포 수 30개 등)은 실험실에서 정한 값이며, 항목마다 근거와 논문을 Cell 10에 적어 두었습니다. 주입일을 `INJECTION_DATE`에 적어야 12주 기준이 적용됩니다.

---

## 트러블슈팅

**`ModuleNotFoundError: No module named 'cv2'` / `'numpy'`**
`python` 명령이 의도한 환경을 가리키지 않는 경우가 대부분입니다. 전체 경로로 실행하세요.

```bash
where python                       # 어떤 python이 잡히는지 확인
C:\path\to\envs\dlc\python.exe Behavior_preprocessing\make_ROI_from_videos.py
```

VS Code에서는 `Ctrl+Shift+P` → `Python: Select Interpreter`로 환경을 지정합니다. 워크스페이스에 이미 선택된 인터프리터가 저장되어 있으면 `python.defaultInterpreterPath` 설정보다 **그쪽이 우선**하므로, 반드시 이 메뉴로 바꿔야 합니다.

**`python`을 실행해도 반응이 없거나 "Python"만 출력됨**
Windows Store 스텁입니다. `설정 → 앱 → 앱 실행 별칭`에서 `python.exe`를 끄세요.

**`카메라 로그 없음` 또는 `timeline_events.csv 없음`**
파일명 규칙이 달라 탐색에 실패한 경우입니다. 위 [파일명 규칙 두 가지](#파일명-규칙-두-가지)를 확인하세요.

**`astype(float)` 관련 오류로 로딩 실패**
Camera Log 자리에 `behavior-videos/`의 DLC 출력 CSV를 잘못 지정한 경우입니다. 카메라 로그는 `behavior/` 안의 헤더 없는 3열 CSV입니다.

**`pipeline_utils.py 를 찾지 못했습니다`**
노트북만 다른 폴더로 복사한 경우입니다. 저장소 폴더 안에서 여세요.

**Symlink creation impossible (exFat architecture?)**
exFAT 드라이브에서는 심볼릭 링크 대신 영상이 복사됩니다. 동작에는 문제가 없지만 디스크를 그만큼 더 씁니다.

---

## 알려진 제약

- Arena 지름은 `make_ROI_from_videos.py`에 100 cm로 하드코딩되어 있습니다.
- 모든 노트북이 단일 동물(single-animal) DLC 프로젝트를 전제로 합니다.
