# K-IDNet Dataset

**한국 신분증·사업자등록증 OCR 학습용 합성 데이터셋 — 샘플**

> 실물에서 배경·글꼴·반사를 떠오고, 개인정보는 하나도 남기지 않은 채, 값만 가짜로 같은 자리에 찍는다.

K-IDNet 은 운전면허증·주민등록증·사업자등록증의 문서 인식(OCR·필드 추출) 모델 학습을 위해 만든 합성 데이터다.
실물 문서의 판·글꼴·코팅 반사를 실물과 비교한 수치로 맞췄고, **이름·번호·주소는 모두 가짜 값, 얼굴은 생성 모델로 만든 것**이다.
실존 인물의 개인정보는 들어 있지 않다.

이 저장소에는 **샘플만** 있다. 전체 데이터셋과 생성기는 공개하지 않는다 — 필요하면 [연락](#연락)하기 바란다.

*K-IDNet is a synthetic dataset of Korean ID cards (driver's license, resident registration card) and business registration certificates for OCR / key-information extraction. All names, numbers and addresses are fake and all faces are generated. This repository contains samples only; contact us for access to the full dataset.*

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
| 신분증 장면 | 운전면허증(2025 신판·2019 구판 반반) + 주민등록증을 책상·테이블·차 안 등에 놓고 찍은 장면 | 20,000장 |
| 사업자등록증 학습 | 개인·법인·사업자등록증명, 실물 배경 127종 위 합성 | 6,000장 / 줄 crop 60,510 |
| 사업자등록증 보류 | 학습과 겹치지 않는 배경 28종 | 1,000장 / 줄 crop 8,484 |

같은 방식으로 원하는 규모·구성(카드 평면, 장면, 자세·조명 범위 등)으로 더 만들 수 있다.

## 정답 형식

줄마다 **글자(`text`)·위치(`quad`, 네 모서리)·필드 이름(`field`)** 이 있다. 예시: [`samples/labels/`](samples/labels)
(샘플 이미지 크기에 맞춘 좌표).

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

- 운전면허증 필드: 종별·면허번호·이름·주민등록번호·주소·적성기간·조건·면허코드·발급일·발급기관
- 주민등록증 필드: 이름(한자 포함)·주민등록번호·주소·발급일·발급기관
- 사업자등록증 필드: 등록번호·상호·대표자·생년월일·개업연월일·사업장 소재지·업태·종목·발급일·세무서 등 20여 종,
  인식 학습용 줄 crop + 정답 텍스트 포함

## 이용 조건

- OCR·문서 인식 모델의 연구·학습·평가 용도로만 쓴다.
- 실제 신분 확인에 쓰거나, 실물 문서처럼 보이게 출력·유통하지 않는다.
- 샘플 이미지를 재배포할 때는 이 저장소를 출처로 밝힌다.

## 연락

전체 데이터셋, 맞춤 생성, 생성 방법에 대한 문의는 이 저장소의 [Issues](../../issues)에 남기거나
GitHub [@hhhhhhhhhhhhhhhhho](https://github.com/hhhhhhhhhhhhhhhhho) 로 연락하기 바란다.
