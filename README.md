# K-IDNet Dataset

**한국 신분증·사업자등록증 OCR 학습용 합성 데이터셋 — 샘플**

> 실물에서 배경·글꼴·반사를 떠오고, 개인정보는 하나도 남기지 않은 채, 값만 가짜로 같은 자리에 찍습니다.

K-IDNet은 운전면허증·주민등록증·사업자등록증의 문서 인식(OCR·필드 추출) 모델 학습을 위해 만든 합성 데이터입니다.
실물 문서의 판·글꼴·코팅 반사를 실물과 비교한 수치로 맞추었으며, **이름·번호·주소는 모두 가짜 값이고 얼굴은 생성 모델로 만든 것**입니다.
실존 인물의 개인정보는 들어 있지 않습니다.

이 저장소에는 **샘플만** 담겨 있습니다. 전체 데이터셋과 생성기는 공개하지 않고 있으니, 필요하신 분은 [문의](#문의)해 주시기 바랍니다.

*K-IDNet is a synthetic dataset of Korean ID cards (driver's license, resident registration card) and business registration certificates for OCR and key-information extraction. All names, numbers and addresses are fake, and all faces are generated. This repository contains samples only. Please contact us if you would like access to the full dataset.*

---

## 샘플

### 카드

| 운전면허증 2025 신판 | 운전면허증 2019 구판 |
|:---:|:---:|
| <img src="samples/card_license_official.jpg" width="400"> | <img src="samples/card_license_2019.jpg" width="400"> |

| 주민등록증 | 주민등록증 |
|:---:|:---:|
| <img src="samples/card_resident_b.jpg" width="400"> | <img src="samples/card_resident_a.jpg" width="400"> |

### 촬영 장면

| 운전면허증 | 주민등록증 |
|:---:|:---:|
| <img src="samples/scene_license.jpg" width="400"> | <img src="samples/scene_resident.jpg" width="400"> |

### 사업자등록증

| 개인사업자 | 사업자등록증명 | 법인사업자 |
|:---:|:---:|:---:|
| <img src="samples/bizreg_personal.jpg" width="260"> | <img src="samples/bizreg_cert.jpg" width="260"> | <img src="samples/bizreg_corp.jpg" width="260"> |

---

## 구성 (전체 데이터셋)

| 세트 | 내용 | 규모 |
|---|---|---|
| 신분증 장면 | 운전면허증(2025 신판·2019 구판 반반)과 주민등록증을 책상·테이블·차 안 등에 놓고 찍은 장면 | 20,000장 |
| 사업자등록증 학습 | 개인·법인·사업자등록증명, 실물 배경 127종 위에 합성 | 6,000장 / 줄 crop 60,510개 |
| 사업자등록증 보류 | 학습용과 겹치지 않는 배경 28종 | 1,000장 / 줄 crop 8,484개 |

같은 방식으로 원하시는 규모와 구성(평면 카드, 촬영 장면, 자세·조명 범위 등)에 맞추어 추가로 만들 수 있습니다.

## 정답 형식

줄마다 **글자(`text`), 위치(`quad`, 네 모서리), 필드 이름(`field`)** 이 들어 있습니다.
예시는 [`samples/labels/`](samples/labels)에서 보실 수 있습니다(샘플 이미지 크기에 맞춘 좌표입니다).

```json
{
  "image": "scene_resident.jpg",
  "synthetic": true,
  "card": "resident",
  "card_quad": [[x, y], [x, y], [x, y], [x, y]],
  "fields": [
    {"field": "이름",         "text": "박운겨",          "quad": [[x, y], …]},
    {"field": "주민등록번호", "text": "891019-1248425",  "quad": [[x, y], …]}
  ],
  "pose": {"yaw": 15.0, "pitch": -22.1, "roll": 0.4}
}
```

- 운전면허증 필드: 종별, 면허번호, 이름, 주민등록번호, 주소, 적성기간, 조건, 면허코드, 발급일, 발급기관
- 주민등록증 필드: 이름(한자 포함), 주민등록번호, 주소, 발급일, 발급기관
- 사업자등록증 필드: 등록번호, 상호, 대표자, 생년월일, 개업연월일, 사업장 소재지, 업태, 종목, 발급일, 세무서 등 20여 종이며,
  인식 학습용 줄 crop과 정답 텍스트가 함께 제공됩니다.

## 이용 안내

- OCR·문서 인식 모델의 연구, 학습, 평가 용도로만 사용해 주시기 바랍니다.
- 실제 신분 확인에 사용하거나 실물 문서처럼 보이도록 출력·유통하는 일은 삼가 주십시오.
- 샘플 이미지를 다른 곳에 사용하실 때는 이 저장소를 출처로 밝혀 주시면 감사하겠습니다.

## 문의

전체 데이터셋, 맞춤 생성, 생성 방법에 관한 문의는 이 저장소의 [Issues](../../issues)에 남겨 주시거나
GitHub [@hhhhhhhhhhhhhhhhho](https://github.com/hhhhhhhhhhhhhhhhho)로 연락해 주시기 바랍니다.

감사합니다.
