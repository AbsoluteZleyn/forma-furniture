# forma | Made-to-fit sofas

[Live demo / Открыть демо](https://velar-trio-lab.vshu2025.chatgpt.site/forma/)

![forma](media/10.webp)

Will this sofa fit the room?

**Try it**  Set wall width to 240 cm and compare Duna with Milo to see remaining clearance.

**Scope**  Checks wall width only. 

**Built with**  React · TypeScript · React · Three.js

## Run locally

Node.js 24 and Python 3.11+. The demo uses Russian UI and fictional data.

```sh
npm ci
npm run build
npm test
python -m http.server 8080 --directory dist
```

Open http://localhost:8080. Publish the contents of dist on a static host. Keep private credentials outside the web build.

## Подбор дивана по размеру

Диван должен поместиться в комнате.

Задайте ширину стены 240 см и сравните Duna и Milo. Посмотрите, сколько места останется.

Учитывается ширина стены, без расчёта дверных проёмов. Данные демонстрационные. Для локального запуска выполните команды выше.
