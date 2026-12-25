# imaseoul data

Records built by [imaseoul](https://imaseoul.com) from open data published by the Incheon International Airport Corporation and Korea Airports Corporation (Gimpo) on the Korean public data portal ([data.go.kr](https://www.data.go.kr)) and by the Seoul Metropolitan Government on Seoul Open Data Plaza ([data.seoul.go.kr](https://data.seoul.go.kr)). Each file here is a copy of the file served at `https://imaseoul.com/data/…`, with the same name and content.

Data through 2026-12-24. Only finished months are kept here, so a monthly file does not change once added; the current month is published at https://imaseoul.com/records/airport while it grows and is added after it ends. `usual.*` is a rolling 28-day table replaced on each update; cite a commit to pin one version.

**日本語** — 仁川国際空港公社と韓国空港公社（金浦）が公共データポータルで、ソウル市がソウル・オープンデータ広場で公開しているデータから imaseoul が集計した記録です。出国場の待ち時間（月別・曜日×時間のふだん）、便ごとの遅れ、空港鉄道の到着の遅れ、ソウルの場所の曜日×時間のふだんの混雑度を CSV と JSON で置いています。確定した月だけを収め、ファイルは追加後に変わりません。出典（imaseoul、原データ：仁川国際空港公社・韓国空港公社またはソウル市）を書けば自由に使えます（CC BY 4.0）。

**한국어** — 인천국제공항공사와 한국공항공사(김포)가 공공데이터포털에, 서울시가 서울 열린데이터광장에 공개한 자료로 imaseoul이 모아 계산한 기록입니다. 출국장 대기(달별·요일×시 평소), 편별 지연, 공항철도 도착 지연, 서울 장소의 요일×시 평소 혼잡도를 CSV와 JSON으로 둡니다. 확정된 달만 싣고, 실은 파일은 바뀌지 않습니다. 출처(imaseoul, 원자료: 인천국제공항공사·한국공항공사 또는 서울시)를 밝히면 자유롭게 쓸 수 있습니다(CC BY 4.0).

## Live answers: MCP and API

The same figures, live and with source and received time, need no account or key.

- MCP server: https://imaseoul.com/mcp (MCP Registry name `com.imaseoul/seoul`)
- Open API: https://imaseoul.com/v1/open
- OpenAPI description: https://imaseoul.com/openapi.json

## Files

| File | Rows | Period |
|---|---|---|
| [data/incheon-security-wait/2026-11.csv](data/incheon-security-wait/2026-11.csv) · [json](data/incheon-security-wait/2026-11.json) | 1212 | 2026-11-05 – 2026-11-30 |
| [data/incheon-security-wait/usual.csv](data/incheon-security-wait/usual.csv) · [json](data/incheon-security-wait/usual.json) | 336 | 2026-11-27 – 2026-12-24 |
| [data/gimpo-security-wait/2026-11.csv](data/gimpo-security-wait/2026-11.csv) · [json](data/gimpo-security-wait/2026-11.json) | 1429 | 2026-11-05 – 2026-11-30 |
| [data/gimpo-security-wait/usual.csv](data/gimpo-security-wait/usual.csv) · [json](data/gimpo-security-wait/usual.json) | 109 | 2026-11-05 – 2026-12-24 |
| [data/incheon-flight-punctuality/2026-11.csv](data/incheon-flight-punctuality/2026-11.csv) · [json](data/incheon-flight-punctuality/2026-11.json) | 2634 | 2026-11-09 – 2026-11-30 |
| [data/gimpo-flight-punctuality/2026-11.csv](data/gimpo-flight-punctuality/2026-11.csv) · [json](data/gimpo-flight-punctuality/2026-11.json) | 116 | 2026-11-30 – 2026-11-30 |
| [data/gimhae-flight-punctuality/2026-11.csv](data/gimhae-flight-punctuality/2026-11.csv) · [json](data/gimhae-flight-punctuality/2026-11.json) | 143 | 2026-11-30 – 2026-11-30 |
| [data/daegu-flight-punctuality/2026-11.csv](data/daegu-flight-punctuality/2026-11.csv) · [json](data/daegu-flight-punctuality/2026-11.json) | 15 | 2026-11-30 – 2026-11-30 |
| [data/cheongju-flight-punctuality/2026-11.csv](data/cheongju-flight-punctuality/2026-11.csv) · [json](data/cheongju-flight-punctuality/2026-11.json) | 20 | 2026-11-30 – 2026-11-30 |
| [data/jeju-flight-punctuality/2026-11.csv](data/jeju-flight-punctuality/2026-11.csv) · [json](data/jeju-flight-punctuality/2026-11.json) | 30 | 2026-11-30 – 2026-11-30 |
| [data/arex-punctuality/2026-11.csv](data/arex-punctuality/2026-11.csv) · [json](data/arex-punctuality/2026-11.json) | 38 | 2026-11-25 – 2026-11-30 |
| [data/incheon-arrival-clear/2026-11.csv](data/incheon-arrival-clear/2026-11.csv) · [json](data/incheon-arrival-clear/2026-11.json) | 45 | 2026-11-09 – 2026-11-30 |
| [data/incheon-arrival-to-seoul/2026-11.csv](data/incheon-arrival-to-seoul/2026-11.csv) · [json](data/incheon-arrival-to-seoul/2026-11.json) | 148 | 2026-11-25 – 2026-11-30 |
| [data/seoul-place-crowd/2026-11.csv](data/seoul-place-crowd/2026-11.csv) · [json](data/seoul-place-crowd/2026-11.json) | 20328 | 2026-11-03 – 2026-11-30 |
| [data/seoul-place-commerce/2026-11.csv](data/seoul-place-commerce/2026-11.csv) · [json](data/seoul-place-commerce/2026-11.json) | 12381 | 2026-11-05 – 2026-11-30 |
| [data/seoul-subway-hours/2020-12.csv](data/seoul-subway-hours/2020-12.csv) · [json](data/seoul-subway-hours/2020-12.json) | 603 | 2020-12-01 – 2020-12-31 |
| [data/seoul-subway-hours/2021-01.csv](data/seoul-subway-hours/2021-01.csv) · [json](data/seoul-subway-hours/2021-01.json) | 604 | 2021-01-01 – 2021-01-31 |
| [data/seoul-subway-hours/2021-02.csv](data/seoul-subway-hours/2021-02.csv) · [json](data/seoul-subway-hours/2021-02.json) | 605 | 2021-02-01 – 2021-02-28 |
| [data/seoul-subway-hours/2021-03.csv](data/seoul-subway-hours/2021-03.csv) · [json](data/seoul-subway-hours/2021-03.json) | 606 | 2021-03-01 – 2021-03-31 |
| [data/seoul-subway-hours/2021-04.csv](data/seoul-subway-hours/2021-04.csv) · [json](data/seoul-subway-hours/2021-04.json) | 608 | 2021-04-01 – 2021-04-30 |
| [data/seoul-subway-hours/2021-05.csv](data/seoul-subway-hours/2021-05.csv) · [json](data/seoul-subway-hours/2021-05.json) | 608 | 2021-05-01 – 2021-05-31 |
| [data/seoul-subway-hours/2021-06.csv](data/seoul-subway-hours/2021-06.csv) · [json](data/seoul-subway-hours/2021-06.json) | 608 | 2021-06-01 – 2021-06-30 |
| [data/seoul-subway-hours/2021-07.csv](data/seoul-subway-hours/2021-07.csv) · [json](data/seoul-subway-hours/2021-07.json) | 607 | 2021-07-01 – 2021-07-31 |
| [data/seoul-subway-hours/2021-08.csv](data/seoul-subway-hours/2021-08.csv) · [json](data/seoul-subway-hours/2021-08.json) | 607 | 2021-08-01 – 2021-08-31 |
| [data/seoul-subway-hours/2021-09.csv](data/seoul-subway-hours/2021-09.csv) · [json](data/seoul-subway-hours/2021-09.json) | 607 | 2021-09-01 – 2021-09-30 |
| [data/seoul-subway-hours/2021-10.csv](data/seoul-subway-hours/2021-10.csv) · [json](data/seoul-subway-hours/2021-10.json) | 609 | 2021-10-01 – 2021-10-31 |
| [data/seoul-subway-hours/2021-11.csv](data/seoul-subway-hours/2021-11.csv) · [json](data/seoul-subway-hours/2021-11.json) | 609 | 2021-11-01 – 2021-11-30 |
| [data/seoul-subway-hours/2021-12.csv](data/seoul-subway-hours/2021-12.csv) · [json](data/seoul-subway-hours/2021-12.json) | 609 | 2021-12-01 – 2021-12-31 |
| [data/seoul-subway-hours/2022-01.csv](data/seoul-subway-hours/2022-01.csv) · [json](data/seoul-subway-hours/2022-01.json) | 610 | 2022-01-01 – 2022-01-31 |
| [data/seoul-subway-hours/2022-02.csv](data/seoul-subway-hours/2022-02.csv) · [json](data/seoul-subway-hours/2022-02.json) | 608 | 2022-02-01 – 2022-02-28 |
| [data/seoul-subway-hours/2022-03.csv](data/seoul-subway-hours/2022-03.csv) · [json](data/seoul-subway-hours/2022-03.json) | 609 | 2022-03-01 – 2022-03-31 |
| [data/seoul-subway-hours/2022-04.csv](data/seoul-subway-hours/2022-04.csv) · [json](data/seoul-subway-hours/2022-04.json) | 608 | 2022-04-01 – 2022-04-30 |
| [data/seoul-subway-hours/2022-05.csv](data/seoul-subway-hours/2022-05.csv) · [json](data/seoul-subway-hours/2022-05.json) | 615 | 2022-05-01 – 2022-05-31 |
| [data/seoul-subway-hours/2022-06.csv](data/seoul-subway-hours/2022-06.csv) · [json](data/seoul-subway-hours/2022-06.json) | 615 | 2022-06-01 – 2022-06-30 |
| [data/seoul-subway-hours/2022-07.csv](data/seoul-subway-hours/2022-07.csv) · [json](data/seoul-subway-hours/2022-07.json) | 615 | 2022-07-01 – 2022-07-31 |
| [data/seoul-subway-hours/2022-08.csv](data/seoul-subway-hours/2022-08.csv) · [json](data/seoul-subway-hours/2022-08.json) | 617 | 2022-08-01 – 2022-08-31 |
| [data/seoul-subway-hours/2022-09.csv](data/seoul-subway-hours/2022-09.csv) · [json](data/seoul-subway-hours/2022-09.json) | 615 | 2022-09-01 – 2022-09-30 |
| [data/seoul-subway-hours/2022-10.csv](data/seoul-subway-hours/2022-10.csv) · [json](data/seoul-subway-hours/2022-10.json) | 615 | 2022-10-01 – 2022-10-31 |
| [data/seoul-subway-hours/2022-11.csv](data/seoul-subway-hours/2022-11.csv) · [json](data/seoul-subway-hours/2022-11.json) | 613 | 2022-11-01 – 2022-11-30 |
| [data/seoul-subway-hours/2022-12.csv](data/seoul-subway-hours/2022-12.csv) · [json](data/seoul-subway-hours/2022-12.json) | 613 | 2022-12-01 – 2022-12-31 |
| [data/seoul-subway-hours/2023-01.csv](data/seoul-subway-hours/2023-01.csv) · [json](data/seoul-subway-hours/2023-01.json) | 612 | 2023-01-01 – 2023-01-31 |
| [data/seoul-subway-hours/2023-02.csv](data/seoul-subway-hours/2023-02.csv) · [json](data/seoul-subway-hours/2023-02.json) | 613 | 2023-02-01 – 2023-02-28 |
| [data/seoul-subway-hours/2023-03.csv](data/seoul-subway-hours/2023-03.csv) · [json](data/seoul-subway-hours/2023-03.json) | 617 | 2023-03-01 – 2023-03-31 |
| [data/seoul-subway-hours/2023-04.csv](data/seoul-subway-hours/2023-04.csv) · [json](data/seoul-subway-hours/2023-04.json) | 613 | 2023-04-01 – 2023-04-30 |
| [data/seoul-subway-hours/2023-05.csv](data/seoul-subway-hours/2023-05.csv) · [json](data/seoul-subway-hours/2023-05.json) | 614 | 2023-05-01 – 2023-05-31 |
| [data/seoul-subway-hours/2023-06.csv](data/seoul-subway-hours/2023-06.csv) · [json](data/seoul-subway-hours/2023-06.json) | 614 | 2023-06-01 – 2023-06-30 |
| [data/seoul-subway-hours/2023-07.csv](data/seoul-subway-hours/2023-07.csv) · [json](data/seoul-subway-hours/2023-07.json) | 616 | 2023-07-01 – 2023-07-31 |
| [data/seoul-subway-hours/2023-08.csv](data/seoul-subway-hours/2023-08.csv) · [json](data/seoul-subway-hours/2023-08.json) | 616 | 2023-08-01 – 2023-08-31 |
| [data/seoul-subway-hours/2023-09.csv](data/seoul-subway-hours/2023-09.csv) · [json](data/seoul-subway-hours/2023-09.json) | 616 | 2023-09-01 – 2023-09-30 |
| [data/seoul-subway-hours/2023-10.csv](data/seoul-subway-hours/2023-10.csv) · [json](data/seoul-subway-hours/2023-10.json) | 617 | 2023-10-01 – 2023-10-31 |
| [data/seoul-subway-hours/2023-11.csv](data/seoul-subway-hours/2023-11.csv) · [json](data/seoul-subway-hours/2023-11.json) | 617 | 2023-11-01 – 2023-11-30 |
| [data/seoul-subway-hours/2023-12.csv](data/seoul-subway-hours/2023-12.csv) · [json](data/seoul-subway-hours/2023-12.json) | 621 | 2023-12-01 – 2023-12-31 |
| [data/seoul-subway-hours/2024-01.csv](data/seoul-subway-hours/2024-01.csv) · [json](data/seoul-subway-hours/2024-01.json) | 619 | 2024-01-01 – 2024-01-31 |
| [data/seoul-subway-hours/2024-02.csv](data/seoul-subway-hours/2024-02.csv) · [json](data/seoul-subway-hours/2024-02.json) | 620 | 2024-02-01 – 2024-02-29 |
| [data/seoul-subway-hours/2024-03.csv](data/seoul-subway-hours/2024-03.csv) · [json](data/seoul-subway-hours/2024-03.json) | 622 | 2024-03-01 – 2024-03-31 |
| [data/seoul-subway-hours/2024-04.csv](data/seoul-subway-hours/2024-04.csv) · [json](data/seoul-subway-hours/2024-04.json) | 621 | 2024-04-01 – 2024-04-30 |
| [data/seoul-subway-hours/2024-05.csv](data/seoul-subway-hours/2024-05.csv) · [json](data/seoul-subway-hours/2024-05.json) | 620 | 2024-05-01 – 2024-05-31 |
| [data/seoul-subway-hours/2024-06.csv](data/seoul-subway-hours/2024-06.csv) · [json](data/seoul-subway-hours/2024-06.json) | 622 | 2024-06-01 – 2024-06-30 |
| [data/seoul-subway-hours/2024-07.csv](data/seoul-subway-hours/2024-07.csv) · [json](data/seoul-subway-hours/2024-07.json) | 621 | 2024-07-01 – 2024-07-31 |
| [data/seoul-subway-hours/2024-08.csv](data/seoul-subway-hours/2024-08.csv) · [json](data/seoul-subway-hours/2024-08.json) | 619 | 2024-08-01 – 2024-08-31 |
| [data/seoul-subway-hours/2024-09.csv](data/seoul-subway-hours/2024-09.csv) · [json](data/seoul-subway-hours/2024-09.json) | 621 | 2024-09-01 – 2024-09-30 |
| [data/seoul-subway-hours/2024-10.csv](data/seoul-subway-hours/2024-10.csv) · [json](data/seoul-subway-hours/2024-10.json) | 621 | 2024-10-01 – 2024-10-31 |
| [data/seoul-subway-hours/2024-11.csv](data/seoul-subway-hours/2024-11.csv) · [json](data/seoul-subway-hours/2024-11.json) | 621 | 2024-11-01 – 2024-11-30 |
| [data/seoul-subway-hours/2024-12.csv](data/seoul-subway-hours/2024-12.csv) · [json](data/seoul-subway-hours/2024-12.json) | 621 | 2024-12-01 – 2024-12-31 |
| [data/seoul-subway-hours/2025-01.csv](data/seoul-subway-hours/2025-01.csv) · [json](data/seoul-subway-hours/2025-01.json) | 621 | 2025-01-01 – 2025-01-31 |
| [data/seoul-subway-hours/2025-02.csv](data/seoul-subway-hours/2025-02.csv) · [json](data/seoul-subway-hours/2025-02.json) | 621 | 2025-02-01 – 2025-02-28 |
| [data/seoul-subway-hours/2025-03.csv](data/seoul-subway-hours/2025-03.csv) · [json](data/seoul-subway-hours/2025-03.json) | 621 | 2025-03-01 – 2025-03-31 |
| [data/seoul-subway-hours/2025-04.csv](data/seoul-subway-hours/2025-04.csv) · [json](data/seoul-subway-hours/2025-04.json) | 620 | 2025-04-01 – 2025-04-30 |
| [data/seoul-subway-hours/2025-05.csv](data/seoul-subway-hours/2025-05.csv) · [json](data/seoul-subway-hours/2025-05.json) | 621 | 2025-05-01 – 2025-05-31 |
| [data/seoul-subway-hours/2025-06.csv](data/seoul-subway-hours/2025-06.csv) · [json](data/seoul-subway-hours/2025-06.json) | 622 | 2025-06-01 – 2025-06-30 |
| [data/seoul-subway-hours/2025-07.csv](data/seoul-subway-hours/2025-07.csv) · [json](data/seoul-subway-hours/2025-07.json) | 623 | 2025-07-01 – 2025-07-31 |
| [data/seoul-subway-hours/2025-08.csv](data/seoul-subway-hours/2025-08.csv) · [json](data/seoul-subway-hours/2025-08.json) | 622 | 2025-08-01 – 2025-08-31 |
| [data/seoul-subway-hours/2025-09.csv](data/seoul-subway-hours/2025-09.csv) · [json](data/seoul-subway-hours/2025-09.json) | 620 | 2025-09-01 – 2025-09-30 |
| [data/seoul-subway-hours/2025-10.csv](data/seoul-subway-hours/2025-10.csv) · [json](data/seoul-subway-hours/2025-10.json) | 622 | 2025-10-01 – 2025-10-31 |
| [data/seoul-subway-hours/2025-11.csv](data/seoul-subway-hours/2025-11.csv) · [json](data/seoul-subway-hours/2025-11.json) | 622 | 2025-11-01 – 2025-11-30 |
| [data/seoul-subway-hours/2025-12.csv](data/seoul-subway-hours/2025-12.csv) · [json](data/seoul-subway-hours/2025-12.json) | 621 | 2025-12-01 – 2025-12-31 |
| [data/seoul-subway-hours/2026-01.csv](data/seoul-subway-hours/2026-01.csv) · [json](data/seoul-subway-hours/2026-01.json) | 621 | 2026-01-01 – 2026-01-31 |
| [data/seoul-subway-hours/2026-02.csv](data/seoul-subway-hours/2026-02.csv) · [json](data/seoul-subway-hours/2026-02.json) | 621 | 2026-02-01 – 2026-02-28 |
| [data/seoul-subway-hours/2026-03.csv](data/seoul-subway-hours/2026-03.csv) · [json](data/seoul-subway-hours/2026-03.json) | 620 | 2026-03-01 – 2026-03-31 |
| [data/seoul-subway-hours/2026-04.csv](data/seoul-subway-hours/2026-04.csv) · [json](data/seoul-subway-hours/2026-04.json) | 621 | 2026-04-01 – 2026-04-30 |
| [data/seoul-subway-hours/2026-05.csv](data/seoul-subway-hours/2026-05.csv) · [json](data/seoul-subway-hours/2026-05.json) | 620 | 2026-05-01 – 2026-05-31 |
| [data/seoul-subway-hours/2026-06.csv](data/seoul-subway-hours/2026-06.csv) · [json](data/seoul-subway-hours/2026-06.json) | 621 | 2026-06-01 – 2026-06-30 |
| [data/seoul-subway-hours/2026-07.csv](data/seoul-subway-hours/2026-07.csv) · [json](data/seoul-subway-hours/2026-07.json) | 621 | 2026-07-01 – 2026-07-31 |
| [data/seoul-subway-hours/2026-08.csv](data/seoul-subway-hours/2026-08.csv) · [json](data/seoul-subway-hours/2026-08.json) | 623 | 2026-08-01 – 2026-08-31 |
| [data/seoul-subway-hours/2026-09.csv](data/seoul-subway-hours/2026-09.csv) · [json](data/seoul-subway-hours/2026-09.json) | 621 | 2026-09-01 – 2026-09-30 |
| [data/seoul-subway-hours/2026-10.csv](data/seoul-subway-hours/2026-10.csv) · [json](data/seoul-subway-hours/2026-10.json) | 622 | 2026-10-01 – 2026-10-31 |
| [data/seoul-subway-hours/2026-11.csv](data/seoul-subway-hours/2026-11.csv) · [json](data/seoul-subway-hours/2026-11.json) | 621 | 2026-11-01 – 2026-11-30 |
| [data/seoul-gu-visitors/2025-01.csv](data/seoul-gu-visitors/2025-01.csv) · [json](data/seoul-gu-visitors/2025-01.json) | 775 | 2025-01-01 – 2025-01-31 |
| [data/seoul-gu-visitors/2025-02.csv](data/seoul-gu-visitors/2025-02.csv) · [json](data/seoul-gu-visitors/2025-02.json) | 700 | 2025-02-01 – 2025-02-28 |
| [data/seoul-gu-visitors/2025-03.csv](data/seoul-gu-visitors/2025-03.csv) · [json](data/seoul-gu-visitors/2025-03.json) | 775 | 2025-03-01 – 2025-03-31 |
| [data/seoul-gu-visitors/2025-04.csv](data/seoul-gu-visitors/2025-04.csv) · [json](data/seoul-gu-visitors/2025-04.json) | 750 | 2025-04-01 – 2025-04-30 |
| [data/seoul-gu-visitors/2025-05.csv](data/seoul-gu-visitors/2025-05.csv) · [json](data/seoul-gu-visitors/2025-05.json) | 775 | 2025-05-01 – 2025-05-31 |
| [data/seoul-gu-visitors/2025-06.csv](data/seoul-gu-visitors/2025-06.csv) · [json](data/seoul-gu-visitors/2025-06.json) | 750 | 2025-06-01 – 2025-06-30 |
| [data/seoul-gu-visitors/2025-07.csv](data/seoul-gu-visitors/2025-07.csv) · [json](data/seoul-gu-visitors/2025-07.json) | 775 | 2025-07-01 – 2025-07-31 |
| [data/seoul-gu-visitors/2025-08.csv](data/seoul-gu-visitors/2025-08.csv) · [json](data/seoul-gu-visitors/2025-08.json) | 775 | 2025-08-01 – 2025-08-31 |
| [data/seoul-gu-visitors/2025-09.csv](data/seoul-gu-visitors/2025-09.csv) · [json](data/seoul-gu-visitors/2025-09.json) | 750 | 2025-09-01 – 2025-09-30 |
| [data/seoul-gu-visitors/2025-10.csv](data/seoul-gu-visitors/2025-10.csv) · [json](data/seoul-gu-visitors/2025-10.json) | 775 | 2025-10-01 – 2025-10-31 |
| [data/seoul-gu-visitors/2025-11.csv](data/seoul-gu-visitors/2025-11.csv) · [json](data/seoul-gu-visitors/2025-11.json) | 750 | 2025-11-01 – 2025-11-30 |
| [data/seoul-gu-visitors/2025-12.csv](data/seoul-gu-visitors/2025-12.csv) · [json](data/seoul-gu-visitors/2025-12.json) | 775 | 2025-12-01 – 2025-12-31 |
| [data/seoul-gu-visitors/2026-01.csv](data/seoul-gu-visitors/2026-01.csv) · [json](data/seoul-gu-visitors/2026-01.json) | 775 | 2026-01-01 – 2026-01-31 |
| [data/seoul-gu-visitors/2026-02.csv](data/seoul-gu-visitors/2026-02.csv) · [json](data/seoul-gu-visitors/2026-02.json) | 700 | 2026-02-01 – 2026-02-28 |
| [data/seoul-gu-visitors/2026-03.csv](data/seoul-gu-visitors/2026-03.csv) · [json](data/seoul-gu-visitors/2026-03.json) | 775 | 2026-03-01 – 2026-03-31 |
| [data/seoul-gu-visitors/2026-04.csv](data/seoul-gu-visitors/2026-04.csv) · [json](data/seoul-gu-visitors/2026-04.json) | 750 | 2026-04-01 – 2026-04-30 |
| [data/seoul-gu-visitors/2026-05.csv](data/seoul-gu-visitors/2026-05.csv) · [json](data/seoul-gu-visitors/2026-05.json) | 775 | 2026-05-01 – 2026-05-31 |
| [data/seoul-gu-visitors/2026-06.csv](data/seoul-gu-visitors/2026-06.csv) · [json](data/seoul-gu-visitors/2026-06.json) | 750 | 2026-06-01 – 2026-06-30 |
| [data/seoul-gu-visitors/2026-07.csv](data/seoul-gu-visitors/2026-07.csv) · [json](data/seoul-gu-visitors/2026-07.json) | 775 | 2026-07-01 – 2026-07-31 |
| [data/seoul-gu-visitors/2026-08.csv](data/seoul-gu-visitors/2026-08.csv) · [json](data/seoul-gu-visitors/2026-08.json) | 775 | 2026-08-01 – 2026-08-31 |
| [data/seoul-gu-visitors/2026-09.csv](data/seoul-gu-visitors/2026-09.csv) · [json](data/seoul-gu-visitors/2026-09.json) | 750 | 2026-09-01 – 2026-09-30 |
| [data/seoul-gu-visitors/2026-10.csv](data/seoul-gu-visitors/2026-10.csv) · [json](data/seoul-gu-visitors/2026-10.json) | 775 | 2026-10-01 – 2026-10-31 |

Row counts exclude the header. `datapackage.json` describes every CSV with its schema, size and SHA-256. Each `data/<dataset>/croissant.json` is [MLCommons Croissant 1.0](https://docs.mlcommons.org/croissant/docs/croissant-spec.html) metadata for that dataset (files, columns, types, checksums), loadable with `mlcroissant`.

## Incheon Airport security wait

Waits at the departure security areas of Incheon International Airport (Terminals 1 and 2), read every 10 minutes from the airport operator’s departure congestion API and summarised by Seoul date × terminal × hour. Page: https://imaseoul.com/records/airport?lang=en

### Incheon Airport security wait: by month

- Files: `data/incheon-security-wait/2026-11.csv`
- Period: 2026-11-05 – 2026-11-30
- Rows: 1212
- Unit: minutes; times are Korea time (KST, UTC+9)
- Source: Incheon International Airport Corporation — [Departure hall congestion (data.go.kr 15148225)](https://www.data.go.kr/data/15148225/openapi.do), [Departure hall congestion, Terminal 2 (data.go.kr 15161098)](https://www.data.go.kr/data/15161098/openapi.do)
- Updates: One file per month, added after the month ends. Files do not change once added.
- Definition: A 10-minute value is the wait at the slowest security area open at that time (the longest entrance when an area has several). Closed entrances and values older than 30 minutes are left out. Missed slots stay empty; a day has up to 144. These are waits measured by the operator, not forecasts. The operator’s values stop at 60 and pile up there, so 60 means 60 minutes or more.

| Column | Type | Description |
|---|---|---|
| `date` | date | Seoul date (YYYY-MM-DD). |
| `weekday` | string | Day of the week of date. Values: `Sun`, `Mon`, `Tue`, `Wed`, `Thu`, `Fri`, `Sat`. |
| `terminal` | string | Passenger terminal. Values: `T1`, `T2`. |
| `hour_kst` | integer | Hour of day in Korea time (KST, UTC+9), 0–23. |
| `slots` | integer | Number of 10-minute records in the hour (up to 6). |
| `longest_median_min` | integer | Median of the hour’s 10-minute values at the slowest open area, minutes. |
| `longest_max_min` | integer | Largest of those values, minutes. |
| `fastest_area` | integer | Departure area number with the lowest median wait in that hour, among areas open for at least half of its records. Empty when none qualifies. |
| `fastest_area_median_min` | integer | Median wait at fastest_area, minutes. Empty with fastest_area. |

Cite: imaseoul, “Incheon Airport security wait record 2026-11”, https://github.com/meilleur-art/imaseoul-data/blob/main/data/incheon-security-wait/2026-11.csv (source data: Incheon International Airport Corporation, data.go.kr), CC BY 4.0.

### Incheon Airport security wait: usual (weekday × hour)

- Files: `data/incheon-security-wait/usual.csv`
- Period: 2026-11-27 – 2026-12-24
- Rows: 336
- Unit: minutes; times are Korea time (KST, UTC+9)
- Source: Incheon International Airport Corporation — [Departure hall congestion (data.go.kr 15148225)](https://www.data.go.kr/data/15148225/openapi.do), [Departure hall congestion, Terminal 2 (data.go.kr 15161098)](https://www.data.go.kr/data/15161098/openapi.do)
- Updates: Replaced on each mirror run (weekly) with the last 28 days.
- Definition: Median and 90th percentile (nearest rank) of the 10-minute values for each terminal × weekday × hour over the last 28 days. shortest = the quickest open departure area, longest = the slowest. Cells with records on fewer than 2 days are left out. Not a forecast. The operator’s values stop at 60 and pile up there, so 60 means 60 minutes or more.

| Column | Type | Description |
|---|---|---|
| `terminal` | string | Passenger terminal. Values: `T1`, `T2`. |
| `weekday` | string | Day of the week. Values: `Sun`, `Mon`, `Tue`, `Wed`, `Thu`, `Fri`, `Sat`. |
| `hour_kst` | integer | Hour of day in Korea time (KST, UTC+9), 0–23. |
| `shortest_median_min` | integer | Median wait at the quickest open area, minutes. |
| `shortest_p90_min` | integer | 90th percentile at the quickest open area, minutes. |
| `longest_median_min` | integer | Median wait at the slowest open area, minutes. |
| `longest_p90_min` | integer | 90th percentile at the slowest open area, minutes. |
| `fastest_area` | integer | Departure area number with the lowest median wait in that hour, among areas open for at least half of its records. Empty when none qualifies. |
| `fastest_area_median_min` | integer | Median wait at fastest_area, minutes. Empty with fastest_area. |
| `days` | integer | Days with records in this cell. |
| `slots` | integer | 10-minute records in this cell. |

Cite: imaseoul, “Incheon Airport usual security wait by weekday and hour”, https://github.com/meilleur-art/imaseoul-data/blob/main/data/incheon-security-wait/usual.csv (source data: Incheon International Airport Corporation, data.go.kr), CC BY 4.0.

## Gimpo Airport domestic check-in to security

Gimpo International Airport domestic departures: the Korea Airports Corporation averages for check-in to ID check and ID check to security, read every 10 minutes from the operator’s airport process time API. The operator publishes no such value for Gimpo international. Page: https://imaseoul.com/records/airport?lang=en#gimpo-wait

### Gimpo Airport domestic check-in to security: by month

- Files: `data/gimpo-security-wait/2026-11.csv`
- Period: 2026-11-05 – 2026-11-30
- Rows: 1429
- Unit: seconds (_sec columns) and minutes (_min columns); times are Korea time (KST, UTC+9)
- Source: Korea Airports Corporation — [Airport process time (data.go.kr 15158950)](https://www.data.go.kr/data/15158950/openapi.do)
- Updates: One file per month, added after the month ends. Files do not change once added.
- Definition: One row per operator processing time (PRC_HR), counted once even when several 10-minute saves carried it, while the operator reports the airport open. The two sections are the operator’s published averages in seconds (STY_TCT_AVG_A, STY_TCT_AVG_B); total_min is their sum in minutes, rounded, at least 1. Averages, not one person’s wait. The operator publishes no upper limit.

| Column | Type | Description |
|---|---|---|
| `processed_at_kst` | string | Operator processing time, ISO 8601 with +09:00. |
| `weekday` | string | Day of the week of the processing time. Values: `Sun`, `Mon`, `Tue`, `Wed`, `Thu`, `Fri`, `Sat`. |
| `hour_kst` | integer | Hour of day in Korea time (KST, UTC+9), 0–23. |
| `checkin_to_id_check_sec` | integer | Operator average for check-in to ID check (section 1), seconds. |
| `id_check_to_security_sec` | integer | Operator average for ID check to security screening (section 2), seconds. |
| `total_min` | integer | Sum of the two sections, minutes, rounded, at least 1. |

Cite: imaseoul, “Gimpo Airport domestic check-in to security record 2026-11”, https://github.com/meilleur-art/imaseoul-data/blob/main/data/gimpo-security-wait/2026-11.csv (source data: Korea Airports Corporation, data.go.kr), CC BY 4.0.

### Gimpo Airport domestic check-in to security: usual (weekday × hour)

- Files: `data/gimpo-security-wait/usual.csv`
- Period: 2026-11-05 – 2026-12-24
- Rows: 109
- Unit: seconds (_sec columns) and minutes (_min columns); times are Korea time (KST, UTC+9)
- Source: Korea Airports Corporation — [Airport process time (data.go.kr 15158950)](https://www.data.go.kr/data/15158950/openapi.do)
- Updates: Replaced on each mirror run (weekly) with the last 56 days.
- Definition: Median and 90th percentile (nearest rank) of total_min, and the median of each section, for each weekday × hour of the processing time over the last 56 days. Cells with records on fewer than 5 days are left out. Not a forecast.

| Column | Type | Description |
|---|---|---|
| `weekday` | string | Day of the week. Values: `Sun`, `Mon`, `Tue`, `Wed`, `Thu`, `Fri`, `Sat`. |
| `hour_kst` | integer | Hour of day in Korea time (KST, UTC+9), 0–23. |
| `total_median_min` | integer | Median of total_min, minutes. |
| `total_p90_min` | integer | 90th percentile of total_min, minutes. |
| `checkin_to_id_check_median_sec` | integer | Median of the check-in to ID check average, seconds. |
| `id_check_to_security_median_sec` | integer | Median of the ID check to security average, seconds. |
| `days` | integer | Days with records in this cell. |
| `readings` | integer | Operator processing times in this cell. |

Cite: imaseoul, “Gimpo Airport domestic usual check-in to security time by weekday and hour”, https://github.com/meilleur-art/imaseoul-data/blob/main/data/gimpo-security-wait/usual.csv (source data: Korea Airports Corporation, data.go.kr), CC BY 4.0.

## Incheon Airport flight punctuality

For each flight number that departed from or arrived at Incheon International Airport, the usual delay against the schedule over the month, from the airport operator’s published flight times. Page: https://imaseoul.com/records/airport?lang=en#flights

### Incheon Airport flight punctuality: by month

- Files: `data/incheon-flight-punctuality/2026-11.csv`
- Period: 2026-11-09 – 2026-11-30
- Rows: 2634
- Unit: minutes; times are Korea time (KST, UTC+9)
- Source: Incheon International Airport Corporation — [Passenger flight operations (multilingual) (data.go.kr 15095093)](https://www.data.go.kr/data/15095093/openapi.do)
- Updates: One file per month, added after the month ends. Files do not change once added.
- Definition: delay_min = changed time minus scheduled time as published by the airport operator, for flights it marked Departure (departures) or Arrived (arrivals) on that Seoul date; negative means early. One record per flight number per day; codeshare flight numbers carry the operating flight’s times. Statistics are the median and 90th percentile (nearest rank) of those daily delays.

| Column | Type | Description |
|---|---|---|
| `side` | string | departure or arrival. Values: `departure`, `arrival`. |
| `flight` | string | Flight number as shown on the airport board (codeshares included). |
| `airline` | string | Airline name as published by the operator (latest day). |
| `airport` | string | IATA code of the other airport (latest day). |
| `terminal` | string | Operator terminal code (latest day): P01 Terminal 1, P02 Terminal 1 Concourse, P03 Terminal 2. |
| `days` | integer | Days on which the flight completed and its delay was counted. |
| `delay_median_min` | integer | Median daily delay, minutes. Negative means early. |
| `delay_p90_min` | integer | 90th percentile of daily delay, minutes. |
| `late_days` | integer | Days more than late_threshold_min (15) minutes late. |
| `cancelled_days` | integer | Days the operator marked the flight cancelled. |
| `first_date` | date | First Seoul date counted. |
| `last_date` | date | Last Seoul date counted. |

Cite: imaseoul, “Incheon Airport flight punctuality 2026-11”, https://github.com/meilleur-art/imaseoul-data/blob/main/data/incheon-flight-punctuality/2026-11.csv (source data: Incheon International Airport Corporation, data.go.kr), CC BY 4.0.

## Gimpo Airport international flight punctuality

For each flight number that departed from or arrived at Gimpo International Airport on an international route, the usual delay against the schedule over the month, from Korea Airports Corporation’s published flight times. Page: https://imaseoul.com/records/airport?lang=en#gimpo-flights

### Gimpo Airport international flight punctuality: by month

- Files: `data/gimpo-flight-punctuality/2026-11.csv`
- Period: 2026-11-30 – 2026-11-30
- Rows: 116
- Unit: minutes; times are Korea time (KST, UTC+9)
- Source: Korea Airports Corporation — [Real-time flight operations (data.go.kr 15158625)](https://www.data.go.kr/data/15158625/openapi.do)
- Updates: One file per month, added after the month ends. Files do not change once added.
- Definition: delay_min = changed time (etd) minus scheduled time (std) as published by the airport operator for Gimpo international flights, for flights it marked departed (departures) or arrived (arrivals) on that Seoul date; negative means early. One record per flight number per day; the operator does not mark codeshares, so flight numbers sharing the same times, airport and gate carry the same values. Statistics are the median and 90th percentile (nearest rank) of those daily delays.

| Column | Type | Description |
|---|---|---|
| `side` | string | departure or arrival. Values: `departure`, `arrival`. |
| `flight` | string | Flight number as published by the operator. The operator does not mark codeshares; numbers sharing the same times, airport and gate carry the same values. |
| `airline` | string | Airline name as published by the operator (latest day). |
| `airport` | string | IATA code of the other airport (latest day). |
| `terminal` | string | Empty: the operator does not publish a terminal for Gimpo. |
| `days` | integer | Days on which the flight completed and its delay was counted. |
| `delay_median_min` | integer | Median daily delay, minutes. Negative means early. |
| `delay_p90_min` | integer | 90th percentile of daily delay, minutes. |
| `late_days` | integer | Days more than late_threshold_min (15) minutes late. |
| `cancelled_days` | integer | Days the operator marked the flight cancelled. |
| `first_date` | date | First Seoul date counted. |
| `last_date` | date | Last Seoul date counted. |

Cite: imaseoul, “Gimpo Airport international flight punctuality 2026-11”, https://github.com/meilleur-art/imaseoul-data/blob/main/data/gimpo-flight-punctuality/2026-11.csv (source data: Korea Airports Corporation, data.go.kr), CC BY 4.0.

## Gimhae Airport international flight punctuality

For each flight number that departed from or arrived at Gimhae International Airport on an international route, the usual delay against the schedule over the month, from Korea Airports Corporation’s published flight times. Page: https://imaseoul.com/records/airport?lang=en#regional-flights

### Gimhae Airport international flight punctuality: by month

- Files: `data/gimhae-flight-punctuality/2026-11.csv`
- Period: 2026-11-30 – 2026-11-30
- Rows: 143
- Unit: minutes; times are Korea time (KST, UTC+9)
- Source: Korea Airports Corporation — [Real-time flight operations (data.go.kr 15158625)](https://www.data.go.kr/data/15158625/openapi.do)
- Updates: One file per month, added after the month ends. Files do not change once added.
- Definition: delay_min = changed time (etd) minus scheduled time (std) as published by the airport operator for Gimhae international flights, for flights it marked departed (departures) or arrived (arrivals) on that Seoul date; negative means early. One record per flight number per day; the operator does not mark codeshares, so flight numbers sharing the same times, airport and gate carry the same values. Statistics are the median and 90th percentile (nearest rank) of those daily delays.

| Column | Type | Description |
|---|---|---|
| `side` | string | departure or arrival. Values: `departure`, `arrival`. |
| `flight` | string | Flight number as published by the operator. The operator does not mark codeshares; numbers sharing the same times, airport and gate carry the same values. |
| `airline` | string | Airline name as published by the operator (latest day). |
| `airport` | string | IATA code of the other airport (latest day). |
| `terminal` | string | Empty: the operator does not publish a terminal for Gimhae. |
| `days` | integer | Days on which the flight completed and its delay was counted. |
| `delay_median_min` | integer | Median daily delay, minutes. Negative means early. |
| `delay_p90_min` | integer | 90th percentile of daily delay, minutes. |
| `late_days` | integer | Days more than late_threshold_min (15) minutes late. |
| `cancelled_days` | integer | Days the operator marked the flight cancelled. |
| `first_date` | date | First Seoul date counted. |
| `last_date` | date | Last Seoul date counted. |

Cite: imaseoul, “Gimhae Airport international flight punctuality 2026-11”, https://github.com/meilleur-art/imaseoul-data/blob/main/data/gimhae-flight-punctuality/2026-11.csv (source data: Korea Airports Corporation, data.go.kr), CC BY 4.0.

## Daegu Airport international flight punctuality

For each flight number that departed from or arrived at Daegu International Airport on an international route, the usual delay against the schedule over the month, from Korea Airports Corporation’s published flight times. Page: https://imaseoul.com/records/airport?lang=en#regional-flights

### Daegu Airport international flight punctuality: by month

- Files: `data/daegu-flight-punctuality/2026-11.csv`
- Period: 2026-11-30 – 2026-11-30
- Rows: 15
- Unit: minutes; times are Korea time (KST, UTC+9)
- Source: Korea Airports Corporation — [Real-time flight operations (data.go.kr 15158625)](https://www.data.go.kr/data/15158625/openapi.do)
- Updates: One file per month, added after the month ends. Files do not change once added.
- Definition: delay_min = changed time (etd) minus scheduled time (std) as published by the airport operator for Daegu international flights, for flights it marked departed (departures) or arrived (arrivals) on that Seoul date; negative means early. One record per flight number per day; the operator does not mark codeshares, so flight numbers sharing the same times, airport and gate carry the same values. Statistics are the median and 90th percentile (nearest rank) of those daily delays.

| Column | Type | Description |
|---|---|---|
| `side` | string | departure or arrival. Values: `departure`, `arrival`. |
| `flight` | string | Flight number as published by the operator. The operator does not mark codeshares; numbers sharing the same times, airport and gate carry the same values. |
| `airline` | string | Airline name as published by the operator (latest day). |
| `airport` | string | IATA code of the other airport (latest day). |
| `terminal` | string | Empty: the operator does not publish a terminal for Daegu. |
| `days` | integer | Days on which the flight completed and its delay was counted. |
| `delay_median_min` | integer | Median daily delay, minutes. Negative means early. |
| `delay_p90_min` | integer | 90th percentile of daily delay, minutes. |
| `late_days` | integer | Days more than late_threshold_min (15) minutes late. |
| `cancelled_days` | integer | Days the operator marked the flight cancelled. |
| `first_date` | date | First Seoul date counted. |
| `last_date` | date | Last Seoul date counted. |

Cite: imaseoul, “Daegu Airport international flight punctuality 2026-11”, https://github.com/meilleur-art/imaseoul-data/blob/main/data/daegu-flight-punctuality/2026-11.csv (source data: Korea Airports Corporation, data.go.kr), CC BY 4.0.

## Cheongju Airport international flight punctuality

For each flight number that departed from or arrived at Cheongju International Airport on an international route, the usual delay against the schedule over the month, from Korea Airports Corporation’s published flight times. Page: https://imaseoul.com/records/airport?lang=en#regional-flights

### Cheongju Airport international flight punctuality: by month

- Files: `data/cheongju-flight-punctuality/2026-11.csv`
- Period: 2026-11-30 – 2026-11-30
- Rows: 20
- Unit: minutes; times are Korea time (KST, UTC+9)
- Source: Korea Airports Corporation — [Real-time flight operations (data.go.kr 15158625)](https://www.data.go.kr/data/15158625/openapi.do)
- Updates: One file per month, added after the month ends. Files do not change once added.
- Definition: delay_min = changed time (etd) minus scheduled time (std) as published by the airport operator for Cheongju international flights, for flights it marked departed (departures) or arrived (arrivals) on that Seoul date; negative means early. One record per flight number per day; the operator does not mark codeshares, so flight numbers sharing the same times, airport and gate carry the same values. Statistics are the median and 90th percentile (nearest rank) of those daily delays.

| Column | Type | Description |
|---|---|---|
| `side` | string | departure or arrival. Values: `departure`, `arrival`. |
| `flight` | string | Flight number as published by the operator. The operator does not mark codeshares; numbers sharing the same times, airport and gate carry the same values. |
| `airline` | string | Airline name as published by the operator (latest day). |
| `airport` | string | IATA code of the other airport (latest day). |
| `terminal` | string | Empty: the operator does not publish a terminal for Cheongju. |
| `days` | integer | Days on which the flight completed and its delay was counted. |
| `delay_median_min` | integer | Median daily delay, minutes. Negative means early. |
| `delay_p90_min` | integer | 90th percentile of daily delay, minutes. |
| `late_days` | integer | Days more than late_threshold_min (15) minutes late. |
| `cancelled_days` | integer | Days the operator marked the flight cancelled. |
| `first_date` | date | First Seoul date counted. |
| `last_date` | date | Last Seoul date counted. |

Cite: imaseoul, “Cheongju Airport international flight punctuality 2026-11”, https://github.com/meilleur-art/imaseoul-data/blob/main/data/cheongju-flight-punctuality/2026-11.csv (source data: Korea Airports Corporation, data.go.kr), CC BY 4.0.

## Jeju Airport international flight punctuality

For each flight number that departed from or arrived at Jeju International Airport on an international route, the usual delay against the schedule over the month, from Korea Airports Corporation’s published flight times. Page: https://imaseoul.com/records/airport?lang=en#regional-flights

### Jeju Airport international flight punctuality: by month

- Files: `data/jeju-flight-punctuality/2026-11.csv`
- Period: 2026-11-30 – 2026-11-30
- Rows: 30
- Unit: minutes; times are Korea time (KST, UTC+9)
- Source: Korea Airports Corporation — [Real-time flight operations (data.go.kr 15158625)](https://www.data.go.kr/data/15158625/openapi.do)
- Updates: One file per month, added after the month ends. Files do not change once added.
- Definition: delay_min = changed time (etd) minus scheduled time (std) as published by the airport operator for Jeju international flights, for flights it marked departed (departures) or arrived (arrivals) on that Seoul date; negative means early. One record per flight number per day; the operator does not mark codeshares, so flight numbers sharing the same times, airport and gate carry the same values. Statistics are the median and 90th percentile (nearest rank) of those daily delays.

| Column | Type | Description |
|---|---|---|
| `side` | string | departure or arrival. Values: `departure`, `arrival`. |
| `flight` | string | Flight number as published by the operator. The operator does not mark codeshares; numbers sharing the same times, airport and gate carry the same values. |
| `airline` | string | Airline name as published by the operator (latest day). |
| `airport` | string | IATA code of the other airport (latest day). |
| `terminal` | string | Empty: the operator does not publish a terminal for Jeju. |
| `days` | integer | Days on which the flight completed and its delay was counted. |
| `delay_median_min` | integer | Median daily delay, minutes. Negative means early. |
| `delay_p90_min` | integer | 90th percentile of daily delay, minutes. |
| `late_days` | integer | Days more than late_threshold_min (15) minutes late. |
| `cancelled_days` | integer | Days the operator marked the flight cancelled. |
| `first_date` | date | First Seoul date counted. |
| `last_date` | date | Last Seoul date counted. |

Cite: imaseoul, “Jeju Airport international flight punctuality 2026-11”, https://github.com/meilleur-art/imaseoul-data/blob/main/data/jeju-flight-punctuality/2026-11.csv (source data: Korea Airports Corporation, data.go.kr), CC BY 4.0.

## Airport Railroad (AREX) punctuality

For trains between Seoul Station and Incheon Airport Terminal 1 station, the usual arrival delay at the end station by departure hour, from the airport operator’s Airport Railroad operation records. Page: https://imaseoul.com/records/airport?lang=en#arex

### Airport Railroad (AREX) punctuality: by month

- Files: `data/arex-punctuality/2026-11.csv`
- Period: 2026-11-25 – 2026-11-30
- Rows: 38
- Unit: minutes; times are Korea time (KST, UTC+9)
- Source: Incheon International Airport Corporation — [Airport Railroad operation information (data.go.kr 15098226)](https://www.data.go.kr/data/15098226/openapi.do)
- Updates: One file per month, added after the month ends. Files do not change once added.
- Definition: late_min = actual minus planned arrival at the end station of the trip, in whole minutes as shown on a station board (09:43:00 planned, 09:43:40 actual is 0), from the airport operator’s Airport Railroad operation records: Incheon Airport Terminal 1 station for trains from Seoul Station, Seoul Station for trains from Terminal 1. hour_kst is the planned departure hour at Seoul Station or Terminal 1 station. Trains that do not stop at both stations, and trains without an actual time, are not counted. Statistics are the median and 90th percentile (nearest rank) over trains.

| Column | Type | Description |
|---|---|---|
| `direction` | string | Direction of travel. Values: `seoul_station_to_t1`, `t1_to_seoul_station`. |
| `hour_kst` | integer | Planned departure hour at Seoul Station or Terminal 1 station, Korea time (KST, UTC+9). |
| `trains` | integer | Trains counted. |
| `days` | integer | Service days counted. |
| `late_median_min` | integer | Median arrival delay, minutes. |
| `late_p90_min` | integer | 90th percentile of arrival delay, minutes. |
| `late_max_min` | integer | Largest arrival delay, minutes. |
| `first_date` | date | First service day counted. |
| `last_date` | date | Last service day counted. |

Cite: imaseoul, “Airport Railroad (AREX) punctuality 2026-11”, https://github.com/meilleur-art/imaseoul-data/blob/main/data/arex-punctuality/2026-11.csv (source data: Incheon International Airport Corporation, data.go.kr), CC BY 4.0.

## Incheon Airport Terminal 1 arrival hall waiting count after landing

For flights landing at Incheon Airport Terminal 1, the minutes from the actual arrival time until the airport operator’s count of foreign and Korean passengers waiting in the arrival hall fell to half and one tenth of the flight’s peak, by arrival hour. A falling count, not the time any one passenger came out. Baggage claim is not included. Page: https://imaseoul.com/records/airport?lang=en#arrival-clear

### Incheon Airport Terminal 1 arrival hall waiting count after landing: by month

- Files: `data/incheon-arrival-clear/2026-11.csv`
- Period: 2026-11-09 – 2026-11-30
- Rows: 45
- Unit: minutes; times are Korea time (KST, UTC+9)
- Source: Incheon International Airport Corporation — [Arrival hall status (data.go.kr 15095061)](https://www.data.go.kr/data/15095061/openapi.do)
- Updates: One file per month, added after the month ends. Files do not change once added.
- Definition: From the airport operator’s Terminal 1 arrival hall status (data.go.kr 15095061), saved every 10 minutes: for each flight, the operator’s waiting count of Korean and foreign passengers at the arrival hall, and the flight’s actual arrival time (estimatedtime). to_half is the minutes from the actual arrival time to the first 10-minute record at or below half of that flight’s highest waiting count; to_tenth is the same for one tenth. These are times for the flight’s waiting count to fall, not the time any one passenger came out. Flights with fewer than 20 waiting passengers on that side, or first recorded more than 15 minutes after arrival, are not counted. hour_kst is the arrival hour. Statistics are medians and the 90th percentile (nearest rank) over flights; hours with fewer than 15 flights are left out. Baggage claim and walking are not included.

| Column | Type | Description |
|---|---|---|
| `hour_kst` | integer | Actual arrival hour, Korea time (KST, UTC+9), 0–23. |
| `passengers` | string | Which waiting count. Values: `foreign`, `korean`. |
| `flights` | integer | Flights counted. |
| `days` | integer | Seoul dates with counted flights. |
| `to_half_median_min` | integer | Median minutes from arrival until the waiting count fell to half of the flight’s peak. |
| `to_tenth_median_min` | integer | Median minutes from arrival until the waiting count fell to one tenth of the peak. |
| `to_tenth_p90_min` | integer | 90th percentile of those minutes (one tenth). |
| `first_date` | date | First Seoul date counted. |
| `last_date` | date | Last Seoul date counted. |

Cite: imaseoul, “Incheon Airport Terminal 1 arrival hall waiting count after landing 2026-11”, https://github.com/meilleur-art/imaseoul-data/blob/main/data/incheon-arrival-clear/2026-11.csv (source data: Incheon International Airport Corporation, data.go.kr), CC BY 4.0.

## Incheon Airport Terminal 1 landing to Seoul Station by flight

For each flight arriving at Incheon Airport Terminal 1, three airport operator records joined on the same day: the landing time (arrivals list, changed time once Arrived), the first 10-minute arrival hall record at which the flight’s foreign-passenger waiting count was at or below one tenth of its peak, and the Seoul Station arrival of the first Airport Railroad train that actually left Terminal 1 station 15 minutes or more after that and reached Seoul Station soonest. The 15 minutes for baggage claim and walking is a fixed allowance, not a record. Flights joined on fewer than 5 days are left out. Terminal 2 is not covered. Page: https://imaseoul.com/records/airport?lang=en#arrival-to-seoul

### Incheon Airport Terminal 1 landing to Seoul Station by flight: by month

- Files: `data/incheon-arrival-to-seoul/2026-11.csv`
- Period: 2026-11-25 – 2026-11-30
- Rows: 148
- Unit: minutes; times are Korea time (KST, UTC+9)
- Source: Incheon International Airport Corporation — [Passenger flight operations (multilingual) (data.go.kr 15095093)](https://www.data.go.kr/data/15095093/openapi.do), [Arrival hall status (data.go.kr 15095061)](https://www.data.go.kr/data/15095061/openapi.do), [Airport Railroad operation information (data.go.kr 15098226)](https://www.data.go.kr/data/15098226/openapi.do)
- Updates: One file per month, added after the month ends. Files do not change once added.
- Definition: Joins three Incheon International Airport Corporation records on the same date and flight, for flights arriving at Terminal 1. (1) Landing: the changed time of the flight on the arrivals list once its status is Arrived (data.go.kr 15095093, saved once a day). (2) Arrival hall clear: the first 10-minute record of the operator’s arrival hall status (data.go.kr 15095061) at which the flight’s waiting count of foreign passengers was at or below one tenth of its highest count. (3) Train: among Airport Railroad trains that actually left Incheon Airport Terminal 1 station at or after the clear time plus 15 minutes, the one that actually reached Seoul Station first (data.go.kr 15098226, actual stop times). The 15 minutes for baggage claim and walking to the station is a fixed allowance, not a record; no source measures it. Columns: flight (as listed, codeshares use the operating flight’s hall record); origin_iata; days (dates on which all three steps were found); land_to_clear_median_min (landing to arrival hall clear); land_to_seoul_median_min and land_to_seoul_p90_min (landing to Seoul Station arrival); scheduled_to_seoul_median_min and scheduled_to_seoul_p90_min (scheduled arrival to Seoul Station arrival, so delays are included); express_days (days the chosen train was an express); walk_margin_min; first_date and last_date (Seoul dates). Statistics are medians and the 90th percentile (nearest rank) over days. Flights with fewer than 5 joined days are left out. Terminal 2 is not covered because the arrival hall status lists Terminal 1 only. Days on which no train left within 3 hours (after the last train) are not counted. Recorded history, not a forecast, and not the time any one passenger arrived.

| Column | Type | Description |
|---|---|---|
| `flight` | string | Flight number as listed on the arrivals list (codeshares included). |
| `origin_iata` | string | Departure airport IATA code (latest day). |
| `days` | integer | Seoul dates on which landing, arrival hall and train were all found. |
| `land_to_clear_median_min` | integer | Median minutes from landing to the arrival hall record with the foreign-passenger waiting count at or below one tenth of its peak. |
| `land_to_seoul_median_min` | integer | Median minutes from landing to the chosen train’s actual Seoul Station arrival. |
| `land_to_seoul_p90_min` | integer | 90th percentile of those minutes. |
| `scheduled_to_seoul_median_min` | integer | Median minutes from the scheduled arrival to the chosen train’s actual Seoul Station arrival (delays included). |
| `scheduled_to_seoul_p90_min` | integer | 90th percentile of those minutes. |
| `express_days` | integer | Days on which the chosen train was an express. |
| `walk_margin_min` | integer | Fixed allowance for baggage claim and walking added before choosing the train, minutes. Not a record. |
| `first_date` | date | First Seoul date joined. |
| `last_date` | date | Last Seoul date joined. |

Cite: imaseoul, “Incheon Airport Terminal 1 arrival to Seoul Station by flight 2026-11”, https://github.com/meilleur-art/imaseoul-data/blob/main/data/incheon-arrival-to-seoul/2026-11.csv (source data: Incheon International Airport Corporation, data.go.kr), CC BY 4.0.

## Seoul places usual crowd level by weekday and hour

For Seoul city’s 121 major places, the crowd level Seoul city publishes in real time, recorded on the hour and summarised by place, weekday and hour: the middle level, the days at each level and the median estimated population range. Seoul city does not publish past values of this feed. Page: https://imaseoul.com/records/airport?lang=en#place-crowd

### Seoul places usual crowd level by weekday and hour: by month

- Files: `data/seoul-place-crowd/2026-11.csv`
- Period: 2026-11-03 – 2026-11-30
- Rows: 20328
- Unit: Seoul city crowd levels, days and people; times are Korea time (KST, UTC+9)
- Source: Seoul Metropolitan Government — [Seoul real-time population data (citydata_ppltn) (data.seoul.go.kr OA-21778)](https://data.seoul.go.kr/dataList/OA-21778/A/1/datasetView.do)
- Updates: One file per month, added after the month ends. Files do not change once added.
- Definition: From Seoul Metropolitan Government real-time city data (data.seoul.go.kr OA-21778, citydata_ppltn) for its 121 major places, saved every 10 minutes; only the record on the hour is used. usual_level is the middle of the crowd levels Seoul city published for that place on that weekday and hour (the higher of the two middle values when the count is even); the *_days columns count days at each level. Levels are Seoul city's own: relaxed (여유), normal (보통), slightly_crowded (약간 붐빔), crowded (붐빔); they compare the place with its own last 28 days, not a fixed number of people. people_low_median and people_high_median are the medians of the lower and upper ends of Seoul city's estimated population range. Short-stay foreigners (under 90 days) are not in the estimate. Weekday 0 is Sunday; hours are Korea time (KST, UTC+9). imaseoul pages show a cell only when it has at least 5 days, over the last 56 days.

| Column | Type | Description |
|---|---|---|
| `area_code` | string | Seoul city place code (AREA_CD), e.g. POI014. |
| `area_name_ko` | string | Seoul city place name in Korean (AREA_NM). |
| `area_name_en` | string | English place name used by imaseoul. |
| `weekday` | integer | Day of week in Korea time, 0 Sunday – 6 Saturday. |
| `hour_kst` | integer | Hour of day in Korea time (KST, UTC+9), 0–23. |
| `days` | integer | Days with a record on this hour. |
| `usual_level` | string | Middle of the recorded Seoul city levels (the higher of the two middle values when the count is even). Seoul city names: 여유, 보통, 약간 붐빔, 붐빔. Values: `relaxed`, `normal`, `slightly_crowded`, `crowded`. |
| `relaxed_days` | integer | Days at relaxed (여유). |
| `normal_days` | integer | Days at normal (보통). |
| `slightly_crowded_days` | integer | Days at slightly crowded (약간 붐빔). |
| `crowded_days` | integer | Days at crowded (붐빔). |
| `people_low_median` | integer | Median of the lower end of Seoul city’s estimated population range (people). |
| `people_high_median` | integer | Median of the upper end of Seoul city’s estimated population range (people). |
| `first_date` | date | First Seoul date counted. |
| `last_date` | date | Last Seoul date counted. |

Cite: imaseoul, “Seoul places usual crowd level by weekday and hour 2026-11”, https://github.com/meilleur-art/imaseoul-data/blob/main/data/seoul-place-crowd/2026-11.csv (source data: Seoul Metropolitan Government, data.seoul.go.kr), CC BY 4.0.

## Seoul places usual shop level by weekday and hour

For the 82 Seoul places where Seoul city publishes a real-time shop level from Shinhan Card payments by Korean cardholders, recorded hourly by Seoul city’s reference time and summarised by place, weekday and hour: the middle level, the days at each level, the median payment count and the medians of the payment amount range ends. Seoul city does not publish past values of this feed. Foreign cards are not included. Page: https://imaseoul.com/records/airport?lang=en#place-commerce

### Seoul places usual shop level by weekday and hour: by month

- Files: `data/seoul-place-commerce/2026-11.csv`
- Period: 2026-11-05 – 2026-11-30
- Rows: 12381
- Unit: Seoul city shop levels, days, payments and won; times are Korea time (KST, UTC+9)
- Source: Seoul Metropolitan Government — [Seoul real-time commercial area status (citydata_cmrcl) (data.seoul.go.kr OA-22385)](https://data.seoul.go.kr/dataList/OA-22385/A/1/datasetView.do), [Seoul real-time city data (citydata) (data.seoul.go.kr OA-21285)](https://data.seoul.go.kr/dataList/OA-21285/A/1/datasetView.do)
- Updates: One file per month, added after the month ends. Files do not change once added.
- Definition: From Seoul Metropolitan Government real-time city data (data.seoul.go.kr OA-21285 citydata, LIVE_CMRCL_STTS; the same values are published as OA-22385) for the 82 places where Seoul city publishes it, saved once an hour per place. Seoul city derives the level from Shinhan Card payments by Korean (domestic) cardholders in 15 consumer business types, aggregated every 10 minutes and released about 15 minutes later: it places the current payment amount within the range between the lowest and highest of the place's average amounts by weekday and time (±30 minutes) over the last four weeks. Levels are Seoul city's own: quiet (한산한 시간대, up to 30%), normal (보통 시간대, up to 60%), busy (바쁜 시간대, up to 90%), peak (분주한 시간대, above 90%). Cells use Seoul city's reference time for the reading (CMRCL_TIME) in Korea time (KST, UTC+9); when Seoul city repeats a reading, only the first one for that place, date and hour counts. usual_level is the middle of the recorded levels (the higher of the two middle values when the count is even); the *_days columns count days at each level. payments_median is the median payment count Seoul city published with the reading; amount_low_median_won and amount_high_median_won are the medians of the lower and upper ends of the payment amount range Seoul city published (Seoul city gives the amount only as a range); empty when Seoul city gave no value. Foreign cards and cash are not in the source. Weekday 0 is Sunday. imaseoul pages show a cell only when it has at least 5 days, over the last 56 days.

| Column | Type | Description |
|---|---|---|
| `area_code` | string | Seoul city place code (AREA_CD), e.g. POI003. |
| `area_name_ko` | string | Seoul city place name in Korean (AREA_NM). |
| `area_name_en` | string | English place name used by imaseoul. |
| `weekday` | integer | Day of week of Seoul city’s reference time (CMRCL_TIME), Korea time, 0 Sunday – 6 Saturday. |
| `hour_kst` | integer | Hour of Seoul city’s reference time, Korea time (KST, UTC+9), 0–23. |
| `days` | integer | Days with a reading in this hour. |
| `usual_level` | string | Middle of the recorded Seoul city shop levels (the higher of the two middle values when the count is even). Seoul city names: 한산한, 보통, 바쁜, 분주한 시간대 (Quiet, Normal, Busy, Peak Time). Values: `quiet`, `normal`, `busy`, `peak`. |
| `quiet_days` | integer | Days at quiet time (한산한 시간대). |
| `normal_days` | integer | Days at normal time (보통 시간대). |
| `busy_days` | integer | Days at busy time (바쁜 시간대). |
| `peak_days` | integer | Days at peak time (분주한 시간대). |
| `payments_median` | integer | Median payment count Seoul city published with the reading (AREA_SH_PAYMENT_CNT). Empty when Seoul city gave none. |
| `amount_low_median_won` | integer | Median of the lower end of the payment amount range Seoul city published (AREA_SH_PAYMENT_AMT_MIN), won. |
| `amount_high_median_won` | integer | Median of the upper end of the payment amount range Seoul city published (AREA_SH_PAYMENT_AMT_MAX), won. |
| `first_date` | date | First Seoul date counted. |
| `last_date` | date | Last Seoul date counted. |

Cite: imaseoul, “Seoul places usual shop level by weekday and hour 2026-11”, https://github.com/meilleur-art/imaseoul-data/blob/main/data/seoul-place-commerce/2026-11.csv (source data: Seoul Metropolitan Government, data.seoul.go.kr), CC BY 4.0.

## Seoul subway taps by station and hour

Seoul city’s monthly totals of transit card taps in and out for each subway line, station and clock hour, from January 2015, copied as published by Seoul Metropolitan Government (data.seoul.go.kr OA-12252, no restriction on use). Transfers count on the line where the card was tapped. Lines and sections outside Seoul city’s jurisdiction, such as Incheon Line 1, are not included. Page: https://imaseoul.com/records/airport?lang=en#subway-hours

### Seoul subway taps by station and hour: by month

- Files: `data/seoul-subway-hours/2020-12.csv`, `data/seoul-subway-hours/2021-01.csv`, `data/seoul-subway-hours/2021-02.csv`, `data/seoul-subway-hours/2021-03.csv`, `data/seoul-subway-hours/2021-04.csv`, `data/seoul-subway-hours/2021-05.csv`, `data/seoul-subway-hours/2021-06.csv`, `data/seoul-subway-hours/2021-07.csv`, `data/seoul-subway-hours/2021-08.csv`, `data/seoul-subway-hours/2021-09.csv`, `data/seoul-subway-hours/2021-10.csv`, `data/seoul-subway-hours/2021-11.csv`, `data/seoul-subway-hours/2021-12.csv`, `data/seoul-subway-hours/2022-01.csv`, `data/seoul-subway-hours/2022-02.csv`, `data/seoul-subway-hours/2022-03.csv`, `data/seoul-subway-hours/2022-04.csv`, `data/seoul-subway-hours/2022-05.csv`, `data/seoul-subway-hours/2022-06.csv`, `data/seoul-subway-hours/2022-07.csv`, `data/seoul-subway-hours/2022-08.csv`, `data/seoul-subway-hours/2022-09.csv`, `data/seoul-subway-hours/2022-10.csv`, `data/seoul-subway-hours/2022-11.csv`, `data/seoul-subway-hours/2022-12.csv`, `data/seoul-subway-hours/2023-01.csv`, `data/seoul-subway-hours/2023-02.csv`, `data/seoul-subway-hours/2023-03.csv`, `data/seoul-subway-hours/2023-04.csv`, `data/seoul-subway-hours/2023-05.csv`, `data/seoul-subway-hours/2023-06.csv`, `data/seoul-subway-hours/2023-07.csv`, `data/seoul-subway-hours/2023-08.csv`, `data/seoul-subway-hours/2023-09.csv`, `data/seoul-subway-hours/2023-10.csv`, `data/seoul-subway-hours/2023-11.csv`, `data/seoul-subway-hours/2023-12.csv`, `data/seoul-subway-hours/2024-01.csv`, `data/seoul-subway-hours/2024-02.csv`, `data/seoul-subway-hours/2024-03.csv`, `data/seoul-subway-hours/2024-04.csv`, `data/seoul-subway-hours/2024-05.csv`, `data/seoul-subway-hours/2024-06.csv`, `data/seoul-subway-hours/2024-07.csv`, `data/seoul-subway-hours/2024-08.csv`, `data/seoul-subway-hours/2024-09.csv`, `data/seoul-subway-hours/2024-10.csv`, `data/seoul-subway-hours/2024-11.csv`, `data/seoul-subway-hours/2024-12.csv`, `data/seoul-subway-hours/2025-01.csv`, `data/seoul-subway-hours/2025-02.csv`, `data/seoul-subway-hours/2025-03.csv`, `data/seoul-subway-hours/2025-04.csv`, `data/seoul-subway-hours/2025-05.csv`, `data/seoul-subway-hours/2025-06.csv`, `data/seoul-subway-hours/2025-07.csv`, `data/seoul-subway-hours/2025-08.csv`, `data/seoul-subway-hours/2025-09.csv`, `data/seoul-subway-hours/2025-10.csv`, `data/seoul-subway-hours/2025-11.csv`, `data/seoul-subway-hours/2025-12.csv`, `data/seoul-subway-hours/2026-01.csv`, `data/seoul-subway-hours/2026-02.csv`, `data/seoul-subway-hours/2026-03.csv`, `data/seoul-subway-hours/2026-04.csv`, `data/seoul-subway-hours/2026-05.csv`, `data/seoul-subway-hours/2026-06.csv`, `data/seoul-subway-hours/2026-07.csv`, `data/seoul-subway-hours/2026-08.csv`, `data/seoul-subway-hours/2026-09.csv`, `data/seoul-subway-hours/2026-10.csv`, `data/seoul-subway-hours/2026-11.csv`
- Period: 2020-12-01 – 2026-11-30
- Rows: 44365 (2020-12: 603, 2021-01: 604, 2021-02: 605, 2021-03: 606, 2021-04: 608, 2021-05: 608, 2021-06: 608, 2021-07: 607, 2021-08: 607, 2021-09: 607, 2021-10: 609, 2021-11: 609, 2021-12: 609, 2022-01: 610, 2022-02: 608, 2022-03: 609, 2022-04: 608, 2022-05: 615, 2022-06: 615, 2022-07: 615, 2022-08: 617, 2022-09: 615, 2022-10: 615, 2022-11: 613, 2022-12: 613, 2023-01: 612, 2023-02: 613, 2023-03: 617, 2023-04: 613, 2023-05: 614, 2023-06: 614, 2023-07: 616, 2023-08: 616, 2023-09: 616, 2023-10: 617, 2023-11: 617, 2023-12: 621, 2024-01: 619, 2024-02: 620, 2024-03: 622, 2024-04: 621, 2024-05: 620, 2024-06: 622, 2024-07: 621, 2024-08: 619, 2024-09: 621, 2024-10: 621, 2024-11: 621, 2024-12: 621, 2025-01: 621, 2025-02: 621, 2025-03: 621, 2025-04: 620, 2025-05: 621, 2025-06: 622, 2025-07: 623, 2025-08: 622, 2025-09: 620, 2025-10: 622, 2025-11: 622, 2025-12: 621, 2026-01: 621, 2026-02: 621, 2026-03: 620, 2026-04: 621, 2026-05: 620, 2026-06: 621, 2026-07: 621, 2026-08: 623, 2026-09: 621, 2026-10: 622, 2026-11: 621)
- Unit: transit card taps per month; times are Korea time (KST, UTC+9)
- Source: Seoul Metropolitan Government — [Seoul subway ridership by line, station and hour (CardSubwayTime) (data.seoul.go.kr OA-12252)](https://data.seoul.go.kr/dataList/OA-12252/S/1/datasetView.do)
- Updates: One file per month, added after Seoul city publishes it (around the 5th of the following month). Files do not change once added.
- Definition: From Seoul Metropolitan Government's subway ridership by line, station and hour (data.seoul.go.kr OA-12252, CardSubwayTime; transit card system, published around the 5th of the following month; no restriction on use). Each row is one line at one station; on_HH and off_HH are Seoul city's monthly totals of transit card taps in and out during clock hour HH, Korea time (on_04 means 04:00–04:59); in JSON, on and off are the same values as arrays indexed by hour 0–23. Values are copied as published; monthly totals from 1 to 4 are left empty. Transfers are counted on the line where the card was tapped. Seoul city covers lines and sections run under Seoul city's jurisdiction, so stations of Incheon Line 1 and some other lines are missing.

| Column | Type | Description |
|---|---|---|
| `month` | string | Month of use (YYYY-MM), Korea time. |
| `line` | string | Line as published by Seoul city (SBWY_ROUT_LN_NM), e.g. 2호선, 경부선, 공항철도 1호선. |
| `station` | string | Station as published by Seoul city (STTN), e.g. 잠실(송파구청). |
| `station_key` | string | Station name without the bracketed sub-name and a trailing 역; rows with the same key are one station on several lines. |
| `on_00` | integer | Taps in during 00:00–00:59 KST, monthly total. Empty when 1–4. |
| `on_01` | integer | Taps in during 01:00–01:59 KST, monthly total. Empty when 1–4. |
| `on_02` | integer | Taps in during 02:00–02:59 KST, monthly total. Empty when 1–4. |
| `on_03` | integer | Taps in during 03:00–03:59 KST, monthly total. Empty when 1–4. |
| `on_04` | integer | Taps in during 04:00–04:59 KST, monthly total. Empty when 1–4. |
| `on_05` | integer | Taps in during 05:00–05:59 KST, monthly total. Empty when 1–4. |
| `on_06` | integer | Taps in during 06:00–06:59 KST, monthly total. Empty when 1–4. |
| `on_07` | integer | Taps in during 07:00–07:59 KST, monthly total. Empty when 1–4. |
| `on_08` | integer | Taps in during 08:00–08:59 KST, monthly total. Empty when 1–4. |
| `on_09` | integer | Taps in during 09:00–09:59 KST, monthly total. Empty when 1–4. |
| `on_10` | integer | Taps in during 10:00–10:59 KST, monthly total. Empty when 1–4. |
| `on_11` | integer | Taps in during 11:00–11:59 KST, monthly total. Empty when 1–4. |
| `on_12` | integer | Taps in during 12:00–12:59 KST, monthly total. Empty when 1–4. |
| `on_13` | integer | Taps in during 13:00–13:59 KST, monthly total. Empty when 1–4. |
| `on_14` | integer | Taps in during 14:00–14:59 KST, monthly total. Empty when 1–4. |
| `on_15` | integer | Taps in during 15:00–15:59 KST, monthly total. Empty when 1–4. |
| `on_16` | integer | Taps in during 16:00–16:59 KST, monthly total. Empty when 1–4. |
| `on_17` | integer | Taps in during 17:00–17:59 KST, monthly total. Empty when 1–4. |
| `on_18` | integer | Taps in during 18:00–18:59 KST, monthly total. Empty when 1–4. |
| `on_19` | integer | Taps in during 19:00–19:59 KST, monthly total. Empty when 1–4. |
| `on_20` | integer | Taps in during 20:00–20:59 KST, monthly total. Empty when 1–4. |
| `on_21` | integer | Taps in during 21:00–21:59 KST, monthly total. Empty when 1–4. |
| `on_22` | integer | Taps in during 22:00–22:59 KST, monthly total. Empty when 1–4. |
| `on_23` | integer | Taps in during 23:00–23:59 KST, monthly total. Empty when 1–4. |
| `off_00` | integer | Taps out during 00:00–00:59 KST, monthly total. Empty when 1–4. |
| `off_01` | integer | Taps out during 01:00–01:59 KST, monthly total. Empty when 1–4. |
| `off_02` | integer | Taps out during 02:00–02:59 KST, monthly total. Empty when 1–4. |
| `off_03` | integer | Taps out during 03:00–03:59 KST, monthly total. Empty when 1–4. |
| `off_04` | integer | Taps out during 04:00–04:59 KST, monthly total. Empty when 1–4. |
| `off_05` | integer | Taps out during 05:00–05:59 KST, monthly total. Empty when 1–4. |
| `off_06` | integer | Taps out during 06:00–06:59 KST, monthly total. Empty when 1–4. |
| `off_07` | integer | Taps out during 07:00–07:59 KST, monthly total. Empty when 1–4. |
| `off_08` | integer | Taps out during 08:00–08:59 KST, monthly total. Empty when 1–4. |
| `off_09` | integer | Taps out during 09:00–09:59 KST, monthly total. Empty when 1–4. |
| `off_10` | integer | Taps out during 10:00–10:59 KST, monthly total. Empty when 1–4. |
| `off_11` | integer | Taps out during 11:00–11:59 KST, monthly total. Empty when 1–4. |
| `off_12` | integer | Taps out during 12:00–12:59 KST, monthly total. Empty when 1–4. |
| `off_13` | integer | Taps out during 13:00–13:59 KST, monthly total. Empty when 1–4. |
| `off_14` | integer | Taps out during 14:00–14:59 KST, monthly total. Empty when 1–4. |
| `off_15` | integer | Taps out during 15:00–15:59 KST, monthly total. Empty when 1–4. |
| `off_16` | integer | Taps out during 16:00–16:59 KST, monthly total. Empty when 1–4. |
| `off_17` | integer | Taps out during 17:00–17:59 KST, monthly total. Empty when 1–4. |
| `off_18` | integer | Taps out during 18:00–18:59 KST, monthly total. Empty when 1–4. |
| `off_19` | integer | Taps out during 19:00–19:59 KST, monthly total. Empty when 1–4. |
| `off_20` | integer | Taps out during 20:00–20:59 KST, monthly total. Empty when 1–4. |
| `off_21` | integer | Taps out during 21:00–21:59 KST, monthly total. Empty when 1–4. |
| `off_22` | integer | Taps out during 22:00–22:59 KST, monthly total. Empty when 1–4. |
| `off_23` | integer | Taps out during 23:00–23:59 KST, monthly total. Empty when 1–4. |
| `source_job_date` | date | Date Seoul city processed the month (JOB_YMD). |

Cite: imaseoul, “Seoul subway taps by station and hour 2026-11”, https://github.com/meilleur-art/imaseoul-data/blob/main/data/seoul-subway-hours/2026-11.csv (source data: Seoul Metropolitan Government, data.seoul.go.kr), CC BY 4.0.

## Seoul districts daily visitors (local, from other regions, foreign)

Daily visitors to each of Seoul’s 25 districts (gu) as published by the Korea Tourism Organization DataLab, copied as given. Visitors are people staying outside their usual living area, not only tourists; each person counts once per day (a 3-day stay counts 3). Figures are estimates from mobile network data (KT for Korean residents, SK Telecom for foreigners) and are published about a month after the day. District figures cannot be added up into a Seoul total. Page: https://imaseoul.com/records/airport?lang=en#gu-visitors

### Seoul districts daily visitors (local, from other regions, foreign): by month

- Files: `data/seoul-gu-visitors/2025-01.csv`, `data/seoul-gu-visitors/2025-02.csv`, `data/seoul-gu-visitors/2025-03.csv`, `data/seoul-gu-visitors/2025-04.csv`, `data/seoul-gu-visitors/2025-05.csv`, `data/seoul-gu-visitors/2025-06.csv`, `data/seoul-gu-visitors/2025-07.csv`, `data/seoul-gu-visitors/2025-08.csv`, `data/seoul-gu-visitors/2025-09.csv`, `data/seoul-gu-visitors/2025-10.csv`, `data/seoul-gu-visitors/2025-11.csv`, `data/seoul-gu-visitors/2025-12.csv`, `data/seoul-gu-visitors/2026-01.csv`, `data/seoul-gu-visitors/2026-02.csv`, `data/seoul-gu-visitors/2026-03.csv`, `data/seoul-gu-visitors/2026-04.csv`, `data/seoul-gu-visitors/2026-05.csv`, `data/seoul-gu-visitors/2026-06.csv`, `data/seoul-gu-visitors/2026-07.csv`, `data/seoul-gu-visitors/2026-08.csv`, `data/seoul-gu-visitors/2026-09.csv`, `data/seoul-gu-visitors/2026-10.csv`
- Period: 2025-01-01 – 2026-10-31
- Rows: 16725 (2025-01: 775, 2025-02: 700, 2025-03: 775, 2025-04: 750, 2025-05: 775, 2025-06: 750, 2025-07: 775, 2025-08: 775, 2025-09: 750, 2025-10: 775, 2025-11: 750, 2025-12: 775, 2026-01: 775, 2026-02: 700, 2026-03: 775, 2026-04: 750, 2026-05: 775, 2026-06: 750, 2026-07: 775, 2026-08: 775, 2026-09: 750, 2026-10: 775)
- Unit: Estimated visitors per day; times are Korea time (KST, UTC+9)
- Source: Korea Tourism Organization — [Korea Tourism Organization big data: visitors by region (DataLab) (data.go.kr 15101972)](https://www.data.go.kr/data/15101972/openapi.do)
- Updates: One file per month. The latest month grows as the Korea Tourism Organization publishes each day, about a month late; files of complete months do not change.
- Definition: From the Korea Tourism Organization (KTO) big data service “visitors by region” (data.go.kr 15101972, DataLabService locgoRegnVisitrDDList, basic local governments), saved once per Seoul date for Seoul's 25 districts (gu). KTO estimates visitors from mobile network data: Korean residents from KT, foreigners from SK Telecom. A visitor is someone who stayed in an area for a set time outside their everyday sphere (home, work, school); the purpose of the visit is unknown, so visitors are not the same as tourists. Counts are unique visitors per day: one person staying three days counts three times. KTO publishes each day about a month later. District and province figures use different counting bases, so district values must not be added up into a Seoul total. Values are KTO's estimates as published (with decimals), rounded to whole people here.

| Column | Type | Description |
|---|---|---|
| `date` | date | Day of the visits (baseYmd), Korea time. |
| `weekday` | integer | Day of week of the date, 0 Sunday – 6 Saturday. |
| `gu_code` | string | District code (signguCode), e.g. 11110 for Jongno-gu. |
| `gu_name_ko` | string | District name in Korean (signguNm). |
| `gu_name_en` | string | English district name used by imaseoul. |
| `local_visitors` | integer | Korean visitors living in the same region (touDivCd 1, 현지인), as published, rounded to a whole visitor. |
| `outsider_visitors` | integer | Korean visitors from other regions (touDivCd 2, 외지인), as published, rounded to a whole visitor. |
| `foreign_visitors` | integer | Foreign visitors (touDivCd 3, 외국인), as published, rounded to a whole visitor. |

Cite: imaseoul, “Seoul districts daily visitors (KTO DataLab estimate) 2026-10”, https://github.com/meilleur-art/imaseoul-data/blob/main/data/seoul-gu-visitors/2026-10.csv (source data: Korea Tourism Organization, data.go.kr), CC BY 4.0.

## License and attribution

The tables in this repository are licensed under [CC BY 4.0](LICENSE) by imaseoul. Credit imaseoul and name the source data: Incheon International Airport Corporation (data.go.kr), Korea Airports Corporation (data.go.kr) or Seoul Metropolitan Government (data.seoul.go.kr), as listed for each dataset. The source data are used under the terms published with each dataset (data.go.kr: no restriction on use; Seoul real-time city data: reuse with source credit); none of these bodies produced these tables. See [CITATION.cff](CITATION.cff).

Contact: contact@imaseoul.com
