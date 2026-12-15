# AI Video Budget v0.1

A free, local-first AI video production budget planner for creators. Compare up to 20 custom pricing scenarios without an account or paid API. Korean and English interfaces are included.

## Use
Open `index.html` in a modern browser. Set the finished video length, number of videos, currency and budget. Enter current provider rates yourself, choose billing per second, per generation or per credit, and specify average attempts per accepted clip. Add allocated subscription fees, upscaling and other production costs. The examples are fictional and are not actual provider prices.

## Model
- Required clips = ceil(finished seconds / generated clip seconds) × number of videos.
- Expected attempts = required clips × average attempts (including successful attempts).
- Billed seconds = expected attempts × generated clip seconds.
- Generation cost = billed seconds × rate, attempts × rate, or attempts × credits per generation × price per credit.
- Total = generation + accepted clips × upscale rate + allocated fixed costs + videos × extra cost per video.

Every scenario uses the same currency. Currency selection is formatting only, not conversion. The last clip is assumed fully billed; fractional attempts are expected values, not invoice counts. Free credits, taxes, discounts and provider-specific rules must be factored in manually. Results are estimates, not billing guarantees.

## Privacy and portability
Inputs are stored in browser local storage. The app contains no external dependencies, analytics or API calls. Export a CSV comparison or a JSON backup. Clearing browser data can erase saved inputs; keep a backup. The GitHub link is optional navigation. No automatic provider price retrieval.

## 한국어 안내
완성 영상 길이와 영상 수, 예산을 입력하고 서비스마다 과금 기준·단가·평균 생성 시도 횟수·추가 비용을 설정하세요. 서비스별 총비용과 영상 1개당 비용을 비교할 수 있습니다. 기본 예시는 실제 서비스 가격이 아닙니다. 통화 변경은 환율 변환이 아니므로 모든 금액을 같은 통화로 입력하세요.

## Contributing
Report reproducible issues or propose improvements via GitHub Issues. Do not include private billing records or API credentials. MIT licensed; see LICENSE.

## Deployment
GitHub Pages: Settings → Pages → Deploy from a branch → main → /(root).
