# CRRT Dose Calculator

CVVHDF 처방 용량을 계산하고 현재 세팅을 해석하는 웹 도구입니다. 휴대폰에서도 바로 열립니다.

- **[Dose Calculator](https://doctorhaan-create.github.io/CRRT-dose-calculator/)** (`index.html`): 체중과 목표 용량으로 Qd, 치환액, 권장 Qb, filtration fraction(FF)을 계산합니다.
- **[Setting Interpreter](https://doctorhaan-create.github.io/CRRT-dose-calculator/interpreter.html)** (`interpreter.html`): 현재 세팅을 넣으면 용량, downtime, FF, 수분 제거 속도를 해석합니다.

설치나 빌드는 필요 없습니다. 입력값은 브라우저 안에서만 계산되고 어디로도 전송되지 않습니다.

## 계산 기준

유량은 mL/h, Qb는 mL/min, Hct는 소수(30% = 0.30)입니다.

- 총 effluent = Qd + Qpre + Qpost + PBP + Net UF
- Prescribed dose = 총 effluent ÷ 체중
- Qp(혈장유량) = Qb × 60 × (1 − Hct)
- 희석 보정 계수 = Qp ÷ (Qp + Qpre + PBP)
- Effective dose = prescribed dose × 희석 보정 계수
- Delivered dose = effective dose × 가동 시간 비율
- FF = (Qpre + Qpost + PBP + Net UF) ÷ (Qp + Qpre + PBP)

계산기의 목표 용량은 총 effluent 기준입니다. PBP와 Net UF를 먼저 빼고 나머지를 Qd와 치환액으로 나눕니다.

## 주의

교육과 참고용입니다. 실제 처방은 환자 상태, 기기 사용설명서(IFU), 기관 CRRT 프로토콜에 따라 담당의가 결정해야 합니다.

## 라이선스

[MIT License](LICENSE)
