# Mercúrio

Experiência web imersiva feita só com WebGL, shaders e JavaScript puro. O conceito é uma matéria que nunca decide ser sólida: metal líquido que segue o mouse, se separa em gotas e se desfaz em partículas conforme a página rola.

A identidade visual é azul, neon e cinza aço. Além de assistir, dá para brincar: tem um laboratório para controlar a matéria e um minigame de timing.

**Demo:** adicione aqui o link da Vercel depois do deploy.

## O que tem aqui

**Visual**

- **Metal líquido em raymarching.** Um fragment shader em GLSL desenha, pixel a pixel na GPU, esferas que se fundem com smooth-min. O shading usa reflexo de ambiente, Fresnel e iridescência azul-ciano, com luz neon, grão e vinheta no final.
- **Sistema de partículas morfável.** Cerca de 10 mil pontos em Three.js (4 mil no celular) alternam entre quatro formas: esfera, o texto "MERCÚRIO" amostrado de um canvas, toroide e galáxia espiral. A interpolação roda inteira no vertex shader.
- **Scroll cinematográfico.** O scroll suavizado controla a fusão das gotas, a forma das partículas, a cor e o movimento da câmera. Cada título tem parallax e skew próprios.
- **Tipografia cinética.** Cada letra entra em 3D, com atraso próprio, quando a seção aparece.

**Interação e atividades**

- **Mouse.** As partículas fogem do cursor, o clique dispara uma explosão e o metal líquido segue o mouse em 3D.
- **Estilhaço.** Um botão estilhaça a nuvem sob demanda, e outro alterna o cursor entre repelir e atrair as partículas.
- **Laboratório (seção Órbita).** Quatro sliders controlam o shader em tempo real: Fusão, Gotas, Brilho neon e Velocidade. Três paletas (Ciano, Azul e Aço) trocam a cor do metal e das partículas com transição suave.
- **Sincronia (seção Refluxo).** Minigame de 20 segundos: clique no alvo quando o anel encostar nele. Acertos seguidos multiplicam os pontos (combo até x5), cada acerto sacode as partículas, e o recorde fica salvo no `localStorage`.
- **Cursor customizado e botão magnético.**

**Qualidade**

- **Otimização adaptativa.** Se o quadro passa de 24 ms, a resolução do raymarching cai sozinha. Quando a taxa se recupera, ela sobe de novo. O FPS aparece no canto superior direito.
- **Acessibilidade.** Respeita `prefers-reduced-motion`, e os títulos mantêm `aria-label`.

## Tecnologias

| Camada            | Tecnologia                                      |
| ----------------- | ----------------------------------------------- |
| Raymarching       | WebGL 1 + GLSL (sem biblioteca)                 |
| Partículas        | Three.js r128 + `ShaderMaterial`                |
| Animação e scroll | JavaScript puro, `requestAnimationFrame` e lerp |
| Interface         | HTML e CSS (Fraunces e Inter), glassmorphism    |

Não há build nem dependências para instalar. O Three.js e as fontes vêm de CDN.

## Como rodar

1. Clone o repositório:

   ```
   git clone https://github.com/G-Leao/Mercurio-Interact.git
   ```

2. Abra o `index.html` no navegador. Precisa de internet para carregar o Three.js e as fontes.

Se preferir um servidor local:

```
npx serve .
```

## Ajustes rápidos

No `<script>` do `index.html`:

- **Quantidade de partículas:** `const N=innerWidth<700?4000:10000`
- **Suavidade do scroll:** o fator `.055` no `lerp` do `sm`
- **Comportamento do metal por seção:** as listas passadas para `kf(...)` no `loop` (fusão em `U.K`, espalhamento em `U.P`)
- **Formas das partículas:** o loop que preenche `A[0]` a `A[3]`
- **Valores iniciais do Laboratório:** o objeto `L` (fusão, gotas, brilho, velocidade, cursor e cor)
- **Paletas:** o atributo `data-c` de cada botão de cor, em RGB de 0 a 1
- **Minigame:** `left=20` (duração em segundos) e `1100` (tempo do anel, em ms, no JS e na animação `rg` do CSS)

## Requisitos de desempenho

O projeto foi pensado para computadores com GPU dedicada ou integrada recente. A parte pesada é o raymarching, que roda por pixel, e por isso existe o ajuste automático de resolução. Em máquinas fracas ele reduz a qualidade para manter a fluidez.

## Estrutura

```
Mercurio-Interact/
├── index.html   # HTML, CSS, shaders e JS num arquivo só
└── README.md
```

## Próximos passos

- Pós-processamento com bloom (`EffectComposer` e `UnrealBloomPass`)
- Física real nas gotas (verlet ou SPH)
- Trilha sonora reativa ao movimento
- Ranking online para o minigame
- Versão em React Three Fiber

## Autor

**Gustavo Leão** · [GitHub](https://github.com/G-Leao) · [LinkedIn](https://linkedin.com/in/Gustavo-leaodev) · [Portfólio](https://gustavol.vercel.app)