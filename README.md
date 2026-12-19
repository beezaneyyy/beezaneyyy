# Beezaney

I build backends, mostly in Python and Java. Build it, break it, learn why, rebuild it.

Software Engineering student in São Paulo, working as a backend intern. Most of what I know came from picking up a project, running into a problem I didn't see coming, and doing it properly on the second try. Sometimes the third.

[Portfolio](https://beeezdev.vercel.app/en) · [LinkedIn](https://www.linkedin.com/in/beeezdev/)

<br>

## [MyTCG](https://www.mytcgbr.com/app)

<a href="https://www.mytcgbr.com/app"><img src="assets/mytcg-sale.webp" width="100%" alt="A real sale page on MyTCG: a photo of a Natu card listed for R$ 5.00, with the price by Pix and by card. The seller's name is blurred."></a>

A marketplace where Brazilian Pokémon TCG collectors trade and sell cards. It's live, and that's a real listing. I work on the backend: the API, the business rules and the integrations.

The interesting part is the money. A sale has to survive a buyer who never pays, a seller who never ships, and a card that shows up different from the photo. So each order moves like this:

```
listed ─► reserved ─► paid ─► shipped ─► received ─► payout by Pix
  ▲          │         └──── money held ────┘
  └──────────┘
   not paid in time
```

<sub>FastAPI · PostgreSQL · WebSockets · React · TypeScript · Docker. The code is private.</sub>

<br>

## [NutriSnap](https://github.com/beezaneyyy/projeto)

Take a photo of your plate and get the foods and an estimate of the calories. A Node API owns the login, the rules and the data. A separate Python service only looks at photos.

The photo itself is never stored, only its hash. Send the same one again and you get the earlier answer back:

```ts
const imageSha256 = createHash('sha256').update(photo).digest('hex');

const modelVersion = this.ia.currentModelVersion;
if (!fields.userHint && modelVersion) {
  const previous = await this.repo.findLatestAnalysisForImage(userId, imageSha256, modelVersion);
  if (previous) return this.rebuild(userId, previous, fields.mealType ?? null, fallbackMealType);
}
```

What it said about the four test photos, mistakes included:

| Photo | Answer |
|:--|:--|
| Bananas | Banana |
| Fries | Fries, with a hidden calories warning |
| Spaghetti | Pasta. Also carrot, which wasn't there |
| A keyboard | Rejected, not food |

<sub>Node.js · Express · Prisma · PostgreSQL · FastAPI · CLIP · Expo</sub>

<br>

## [Curriculum Builder](https://github.com/beezaneyyy/job/tree/main/curriculum-builder)

<a href="https://github.com/beezaneyyy/job/tree/main/curriculum-builder"><img align="right" width="420" src="assets/curriculum-output.webp" alt="A résumé for a fictional person, Carla Moreira, rendered by Curriculum Builder's own template"></a>

Fill in a form, get a résumé PDF that matches a reference template in layout, type and spacing.

It renders HTML through a real Chromium instead of a PDF library, because the template needs flexbox and grid. The price is a heavier Docker image.

This page came out of the project's own template, using its test data. Carla isn't real.

<sub>FastAPI · Jinja2 · Playwright · React · TypeScript · Docker</sub>

<br clear="all">

## [Airframe](https://github.com/beezaneyyy/cam)

Control live video with your hands through a webcam: draw frames in the air, cut out stickers, paint. It all runs locally, on the CPU.

Detecting a pinch is easy. Detecting it once is harder:

```python
class PinchDetector:
    """Turns a noisy pinch ratio into clean start/end transitions.

    * Hysteresis: engage under ``on``, release only above ``off`` (> ``on``).
    * Debounce: the condition must hold for N consecutive samples, so a single
      noisy frame never starts or ends an interaction.
    """
```

<sub>Python · MediaPipe</sub>

<br>

## Tools

**I use:** Python, Java, FastAPI, Spring Boot, Kafka, PostgreSQL, MongoDB, Docker, Linux, React, TypeScript

**I'm exploring:** Clojure

<br>

<a href="https://beeezdev.vercel.app/en"><img src="assets/portfolio.webp" width="100%" alt="The home page of my portfolio: a star map with six destinations around Bizzy, a small bee"></a>

<sub>The bee is Bizzy. She lives on <a href="https://beeezdev.vercel.app/en">my portfolio</a>.</sub>
