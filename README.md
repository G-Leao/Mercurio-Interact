# Mercúrio


# Mercúrio

Experiência web imersiva feita só com WebGL, shaders e JavaScript puro. O conceito é uma matéria que nunca decide ser sólida: metal líquido que segue o mouse, se separa em gotas e se desfaz em partículas conforme a página rola.

**Demo:** adicione aqui o link da Vercel depois do deploy.

## O que tem aqui

- **Metal líquido em raymarching.** Um fragment shader em GLSL desenha, pixel a pixel na GPU, esferas que se fundem com smooth-min. O shading usa reflexo de ambiente, Fresnel e iridescência, com grão e vinheta no final.
- **Sistema de partículas morfável.** Cerca de 12 mil pontos em Three.js (5 mil no celular) alternam entre quatro formas: esfera, o texto "MERCÚRIO" amostrado de um canvas, toroide e galáxia espiral. A interpolação roda inteira no vertex shader.
- **Interação.** As partículas fogem do cursor, o clique dispara uma explosão e o metal líquido segue o mouse em 3D.
- **Scroll cinematográfico.** O scroll suavizado controla a fusão das gotas, a forma das partículas, a paleta de cores e o movimento da câmera. Cada título tem parallax e skew próprios.
- **Tipografia cinética.** Cada letra entra em 3D, com atraso próprio, quando a seção aparece.
- **Cursor customizado e botão magnético.**
- **Otimização adaptativa.** Se o quadro passa de 24 ms, a resolução do raymarching cai sozinha. Quando a taxa se recupera, ela sobe de novo.
- **Acessibilidade.** Respeita `prefers-reduced-motion`, e os títulos mantêm `aria-label`.

## Tecnologias

| Camada | Tecnologia |
| --- | --- |
| Raymarching | WebGL 1 + GLSL (sem biblioteca) |
| Partículas | Three.js r128 + `ShaderMaterial` |
| Animação e scroll | JavaScript puro, `requestAnimationFrame` e lerp |
| Interface | HTML e CSS (Fraunces e Inter) |

Não há build nem dependências para instalar. O Three.js e as fontes vêm de CDN.

## Como rodar

1. Clone o repositório:
   ```bash
   git clone https://github.com/G-Leao/Mercurio-Interact.git
   ```
2. Abra o `index.html` no navegador. Precisa de internet para carregar o Three.js e as fontes.

Se preferir um servidor local:

```bash
npx serve .
```

## Ajustes rápidos

No `<script>` do `index.html`:

- **Quantidade de partículas:** `const N=innerWidth<700?5000:12000`
- **Suavidade do scroll:** o fator `.055` no `lerp` do `sm`
- **Comportamento do metal por seção:** as listas passadas para `kf(...)` em `U.K` (suavização) e `U.P` (espalhamento)
- **Formas das partículas:** o loop que preenche `A[0]` a `A[3]`

## Requisitos de desempenho

O projeto foi pensado para computadores com GPU dedicada ou integrada recente. A parte pesada é o raymarching, que roda por pixel, e por isso existe o ajuste automático de resolução. Em máquinas fracas ele reduz a qualidade para manter a fluidez.

## Estrutura

```
mercurio/
├── index.html   # HTML, CSS, shaders e JS num arquivo só
└── README.md
```

## Próximos passos

- Pós-processamento com bloom
- Física real nas gotas (verlet ou SPH)
- Trilha sonora reativa ao movimento
- Versão em React Three Fiber

## Autor

**Gustavo Leão** · [GitHub](https://github.com/G-Leao) · [LinkedIn](https://linkedin.com/in/Gustavo-leaodev) · [Portfólio](https://gustavol.vercel.app)