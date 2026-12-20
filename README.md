# 디지털 바이오헬스 실습 자료

김영희 강사의 디지털 바이오헬스 수업에서 쓰는 학생용 노트북과 자료입니다. 자세한 설명은 수업용 노션 페이지에 있습니다.

| 날짜 | 폴더 | 내용 |
| --- | --- | --- |
| 수업 전 | `0000_Path` | 경로(path) 다루기 |
| 12월 21일 | `1221_Pandas_student` | 판다스 |
| 12월 22일 | `1222_NumPy_student` | 넘파이 |
| 12월 23일 | `1223_Missing_student` | 데이터 정제 ① 결측 |
| 12월 24일 | `1224_Outliers_student` | 데이터 정제 ② 이상치와 규칙 |
| 12월 28일 | `1228_Visualization_student` | 시각화 |
| 12월 29일 | `1229_Collection_student` | 데이터 수집 |
| 12월 30일 | `1230_Statistics_student` | 통계와 분석 보고서 |

1월부터의 자료는 수업 전에 올립니다.

## 방법 1. 구글 Colab에서 열기 (설치 없음)

| 날짜 | 바로 열기 |
| --- | --- |
| 12월 21일 판다스 | [Colab에서 열기](https://colab.research.google.com/github/vivace-ai/biohealth/blob/main/1221_Pandas_student/pandas_colab.ipynb) |
| 12월 22일 넘파이 | [Colab에서 열기](https://colab.research.google.com/github/vivace-ai/biohealth/blob/main/1222_NumPy_student/numpy_colab.ipynb) |
| 12월 23일 데이터 정제 ① 결측 | [Colab에서 열기](https://colab.research.google.com/github/vivace-ai/biohealth/blob/main/1223_Missing_student/missing_colab.ipynb) |
| 12월 24일 데이터 정제 ② 이상치와 규칙 | [Colab에서 열기](https://colab.research.google.com/github/vivace-ai/biohealth/blob/main/1224_Outliers_student/outliers_colab.ipynb) |
| 12월 28일 시각화 | [Colab에서 열기](https://colab.research.google.com/github/vivace-ai/biohealth/blob/main/1228_Visualization_student/visualization_colab.ipynb) |
| 12월 29일 데이터 수집 | [Colab에서 열기](https://colab.research.google.com/github/vivace-ai/biohealth/blob/main/1229_Collection_student/collection_colab.ipynb) |
| 12월 30일 통계와 분석 보고서 | [Colab에서 열기](https://colab.research.google.com/github/vivace-ai/biohealth/blob/main/1230_Statistics_student/statistics_colab.ipynb) |

열린 다음 **파일 → 드라이브에 사본 저장**을 눌러야 내 답이 저장됩니다.

## 방법 2. VS Code에서 열기

날짜 폴더 안의 노트북은 앞의 두 자리가 교시입니다. `data`와 `images` 폴더를 함께 써야 하므로 폴더째 받습니다.

**macOS**: `터미널`

```bash
cd ~                                                      # 내 사용자 폴더로 간다
git clone https://github.com/vivace-ai/biohealth.git      # 처음 한 번만
```

**Windows**: `PowerShell` 또는 `Git Bash`

```powershell
cd ~                                                      # 내 사용자 폴더로 간다
git clone https://github.com/vivace-ai/biohealth.git      # 처음 한 번만
```

## 새 자료를 받을 때

**macOS**

```bash
cd ~/biohealth                                            # 수업 폴더로 간다
git pull                                                  # 새로 올라온 것만 받는다
```

**Windows**

```powershell
cd ~/biohealth                                            # 수업 폴더로 간다
git pull                                                  # 새로 올라온 것만 받는다
```

`data` 폴더의 자료는 대부분 수업용으로 만든 가상 자료입니다. 12월 28일, 29일, 30일 폴더의 나눔고딕 글꼴은 SIL Open Font License를 따르며, 사용 조건은 함께 들어 있는 `NanumGothic_LICENSE.txt`에 있습니다.
