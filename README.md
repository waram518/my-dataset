# 머신러닝을 이용한 대출 금리·부도 예측

대출자 정보로 대출 금리를 예측(회귀)하고 부도 여부를 예측(분류)하는 프로젝트입니다.

## 데이터
- 출처: [Kaggle - Credit Risk Dataset (laotse)](https://www.kaggle.com/datasets/laotse/credit-risk-dataset)
- 위치: `data/credit_risk_dataset.csv`

## 파일 구성
- `25012022_신효진_실습기말과제.ipynb`: 금리 예측(회귀)과 부도 예측(분류)이 모두 들어 있는 노트북
- `data/credit_risk_dataset.csv`: 데이터

## 실행 방법 (Google Colab)
1. 아래 버튼을 눌러 Colab에서 노트북을 엽니다.

   [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/waram518/my-dataset/blob/main/25012022_신효진_실습기말과제.ipynb)

   버튼이 열리지 않으면 [Colab](https://colab.research.google.com)에 접속해서 **GitHub** 탭을 고르고, `waram518/my-dataset`을 입력한 뒤 위 노트북을 선택하세요.
2. 메뉴에서 **런타임 → 모두 실행**을 누릅니다.
3. 파일을 따로 업로드할 필요가 없습니다. 데이터는 코드에서 GitHub 주소로 자동으로 읽습니다.
4. `catboost`는 노트북 첫 줄의 `!pip install catboost`로 자동 설치됩니다.
5. 노트북은 위에서부터 순서대로 회귀(금리 예측), 분류(부도 예측) 순으로 실행됩니다.
