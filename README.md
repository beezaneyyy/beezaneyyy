# Beezaney

Faço backend, principalmente em Python e Java. Constrói, quebra, aprende, reconstrói.

Estudo Engenharia de Software em São Paulo e sou estagiário de backend. A maior parte do que sei veio de pegar um projeto, bater de cara num problema que eu não esperava e refazer do jeito certo na segunda tentativa. Às vezes na terceira.

[Portfólio](https://beeezdev.vercel.app/pt) · [LinkedIn](https://www.linkedin.com/in/beeezdev/)

<br>

## [MyTCG](https://www.mytcgbr.com/app)

<a href="https://www.mytcgbr.com/app"><img src="assets/mytcg-sale.webp" width="100%" alt="Página de uma venda real na MyTCG: foto de uma carta do Natu por R$ 5,00, com o preço no Pix e no cartão. O nome do vendedor está borrado."></a>

Marketplace onde colecionadores de Pokémon TCG trocam e vendem cartas. Está no ar, e esse anúncio aí em cima é real. Eu cuido do backend: API, regras de negócio e integrações.

A parte interessante é o dinheiro. A venda precisa sobreviver ao comprador que não paga, ao vendedor que não envia e à carta que chega diferente da foto. Por isso, cada pedido anda assim:

```
anunciada ─► reservada ─► paga ─► enviada ─► recebida ─► repasse por Pix
    ▲            │          └── dinheiro retido ──┘
    └────────────┘
   não pagou no prazo
```

<sub>FastAPI · PostgreSQL · WebSockets · React · TypeScript · Docker. O código é privado.</sub>

<br>

## [NutriSnap](https://github.com/beezaneyyy/projeto)

Você tira uma foto do prato e recebe os alimentos e uma estimativa das calorias. Uma API em Node cuida do login, das regras e dos dados. Um serviço separado em Python só olha as fotos.

A foto nunca é guardada, só o hash dela. Se você mandar a mesma de novo, volta a análise que já foi feita:

```ts
const imageSha256 = createHash('sha256').update(photo).digest('hex');

const modelVersion = this.ia.currentModelVersion;
if (!fields.userHint && modelVersion) {
  const previous = await this.repo.findLatestAnalysisForImage(userId, imageSha256, modelVersion);
  if (previous) return this.rebuild(userId, previous, fields.mealType ?? null, fallbackMealType);
}
```

O que ele respondeu para as quatro fotos de teste, com os erros junto:

| Foto | Resposta |
|:--|:--|
| Bananas | Banana |
| Batata frita | Batata frita, com aviso de calorias ocultas |
| Espaguete | Macarrão. E cenoura, que não estava lá |
| Um teclado | Rejeitada, não é comida |

<sub>Node.js · Express · Prisma · PostgreSQL · FastAPI · CLIP · Expo</sub>

<br>

## [Curriculum Builder](https://github.com/beezaneyyy/job/tree/main/curriculum-builder)

<a href="https://github.com/beezaneyyy/job/tree/main/curriculum-builder"><img align="right" width="420" src="assets/curriculum-output.webp" alt="Currículo de uma pessoa fictícia, Carla Moreira, gerado com o template do Curriculum Builder"></a>

Você preenche um formulário e recebe um currículo em PDF fiel a um template de referência: layout, tipografia e espaçamento.

Quem renderiza é um Chromium de verdade, e não uma biblioteca de PDF, porque o template usa flexbox e grid. O preço é uma imagem Docker mais pesada.

Essa página saiu do template do próprio projeto, com os dados de teste. A Carla não existe.

<sub>FastAPI · Jinja2 · Playwright · React · TypeScript · Docker</sub>

<br clear="all">

## [Airframe](https://github.com/beezaneyyy/cam)

Controla o vídeo da webcam com as mãos: dá pra desenhar molduras no ar, recortar adesivos e pintar. Roda tudo local, na CPU.

Detectar uma pinça é fácil. Detectar uma vez só é mais difícil:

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

## Ferramentas

**Uso:** Python, Java, FastAPI, Spring Boot, Kafka, PostgreSQL, MongoDB, Docker, Linux, React, TypeScript

**Explorando:** Clojure

<br>

<a href="https://beeezdev.vercel.app/pt"><img src="assets/portfolio.webp" width="100%" alt="Página inicial do meu portfólio: um mapa de estrelas com seis destinos em volta da Bizzy, uma abelhinha"></a>

<sub>A abelha é a Bizzy. Ela mora no <a href="https://beeezdev.vercel.app/pt">meu portfólio</a>.</sub>
