# MERCÚRIO

### Matéria que não decide.

<p align="center">
  <img src="https://img.shields.io/badge/EXPERIMENTAL-INTERACTIVE-00D9FF?style=for-the-badge" alt="Experimental e interativo" />
  <img src="https://img.shields.io/badge/GRAPHICS-WebGL%20%2B%20GLSL-151515?style=for-the-badge" alt="WebGL e GLSL" />
  <img src="https://img.shields.io/badge/STATUS-LIVE-00C853?style=for-the-badge" alt="No ar" />
</p>

<p align="center">
  Uma experiência digital sobre matéria, movimento e interação.
  <br />
  Cinco experimentos em uma única página, guiados pelo scroll.
</p>

<p align="center">
  <a href="https://mercurio-interact.vercel.app/">
    <strong>✦ EXPLORAR A EXPERIÊNCIA AO VIVO ↗</strong>
  </a>
</p>

---

## Sobre o projeto

**Mercúrio** é um laboratório visual interativo que transforma conceitos de
física e movimento em uma experiência digital. Ao rolar a página, uma massa de
metal líquido calculada na GPU e uma nuvem de partículas se transformam
continuamente, respondendo ao cursor, a cliques e a controles ajustáveis.

Não é apenas uma animação: é uma experiência que responde a você. Todo o
projeto vive em **um único arquivo** (`index.html`), sem build e sem
dependências instaladas — HTML, CSS e JavaScript puros, com shaders GLSL
escritos à mão e Three.js carregado via CDN para a camada de partículas.

## Os cinco experimentos

A página é dividida em cinco seções de tela cheia. O progresso do scroll
controla a transição entre os estados da matéria, e um indicador no topo
mostra em qual experimento você está (com o FPS atual).

### 01 — MERCÚRIO / Liquid Matter

Metal líquido calculado pixel a pixel na GPU, com raymarching sobre campos de
distância assinados (SDF) e fusão suave (*smooth-min*) entre a massa central,
uma esfera que segue o cursor e seis gotas orbitais. Mova o mouse e observe a
matéria acompanhar, reagir e se deformar em tempo real, com reflexos,
iridescência e brilho neon.

### 02 — ESTILHAÇO / Particle Formation

A nuvem de partículas se reorganiza na palavra **MERCÚRIO** (as posições são
amostradas de um texto desenhado em canvas). São **10.000 partículas** em
telas largas e **4.000** em telas com menos de 700 px de largura, para manter
a fluidez no celular.

- **Estilhaçar** — dispersa as partículas com uma explosão.
- **Cursor: repelir/atrair** — alterna se o cursor empurra ou puxa as
  partículas ao passar por elas.

### 03 — ÓRBITA / Matter Simulation

A matéria se separa em gotas que giram, se atraem e voltam a se fundir, e as
partículas assumem a forma de um toro. Um painel de vidro permite ajustar a
simulação ao vivo:

| Controle      | Faixa   | Efeito                                              |
|---------------|---------|-----------------------------------------------------|
| Fusão         | 30–200  | Intensidade da fusão suave entre as gotas           |
| Gotas         | 0–200   | Distância/amplitude das gotas orbitais              |
| Brilho neon   | 0–250   | Intensidade do brilho colorido nos reflexos         |
| Velocidade    | 0–300   | Velocidade global da animação                       |
| Cor           | —       | Ciano, Azul ou Aço (afeta reflexos e partículas)    |

### 04 — MARÉ / Particle Galaxy

As partículas formam uma galáxia espiral de três braços. Clique em qualquer
lugar da tela para detoná-la e ver os pontos se dispersarem e se
reorganizarem.

### 05 — REFLUXO / Timing Challenge

Tudo volta ao começo, inteiro de novo — mas antes, um minigame de precisão:
alvos surgem na arena com um anel que se fecha em cerca de 1,1 segundo.
Clique no alvo no momento em que o anel encosta nele para marcar mais pontos.

- Partidas de **20 segundos**, com pontos, combo (até **x5**) e recorde.
- Acertos mais precisos valem mais (100, 60 ou 30 pontos, multiplicados pelo
  combo); deixar um alvo expirar zera o combo.
- O recorde fica salvo no navegador (`localStorage`).
- O botão **Reconstruir** leva de volta ao início da experiência.

## Interação

| Interação              | Comportamento                                             |
|------------------------|-----------------------------------------------------------|
| Scroll                 | Transforma a matéria entre os cinco estados               |
| Movimento do mouse     | Deforma o metal líquido e desloca as partículas           |
| Cliques                | Explosões de partículas                                   |
| Botões magnéticos      | Botões que se inclinam em direção ao cursor               |
| Controles deslizantes  | Ajustes de fusão, gotas, brilho e velocidade              |
| Seleção de cores       | Ciano, Azul ou Aço                                        |
| Precisão de tempo      | Minigame Refluxo, com combo e recorde local               |

Detalhes de acabamento: tipografia cinética (cada letra dos títulos entra com
atraso próprio), parallax dos títulos durante o scroll, cursor personalizado
que reage a elementos interativos, barra de progresso e painéis com efeito de
vidro (*glassmorphism*).

## Como funciona

Duas camadas gráficas em tela cheia, sobrepostas, renderizam ao mesmo tempo:

1. **Metal líquido (WebGL + GLSL puro)** — um fragment shader faz raymarching
   (até 64 passos) sobre uma cena SDF: esfera central, esfera do cursor e seis
   gotas orbitais fundidas com *smooth-min*. Normais, reflexão de ambiente,
   iridescência, vinheta e grão de filme são calculados no shader.
2. **Partículas (Three.js)** — um `THREE.Points` com shader próprio interpola
   entre quatro formas pré-calculadas conforme o scroll: esfera → texto
   "MERCÚRIO" → toro → galáxia espiral (e de volta à esfera no Refluxo), com
   dispersão nas transições e repulsão/atração ao redor do cursor.

O scroll é suavizado (interpolação) antes de alimentar os dois shaders, o que
dá a sensação de matéria fluindo entre um estado e outro. Para manter a
fluidez, a resolução do raymarching é **adaptativa**: se o tempo de quadro
passa de ~24 ms, ela é reduzida automaticamente (e volta a subir quando há
folga), com o pixel ratio limitado a 1,5.

## Stack

- **HTML5, CSS3 e JavaScript puro** — sem framework e sem etapa de build
- **WebGL + GLSL** — raymarching de metal líquido em shader próprio
- **Three.js (r128, via CDN)** — camada de partículas com `ShaderMaterial`
- **Google Fonts** — Fraunces (títulos) e Inter (texto)
- **Vercel** — hospedagem da versão ao vivo

## Estrutura

```text
Mercurio-Interact/
├── index.html   # a experiência inteira: marcação, estilos,
│                # shaders GLSL, partículas e minigame
└── README.md
```

## Como rodar localmente

Não há nada para instalar nem compilar. Basta servir a pasta com qualquer
servidor estático:

```bash
git clone https://github.com/G-Leao/Mercurio-Interact.git
cd Mercurio-Interact
python3 -m http.server 8000
# abra http://localhost:8000
```

Abrir o `index.html` diretamente no navegador também funciona. É preciso
**conexão com a internet** na primeira carga, porque o Three.js e as fontes
são carregados via CDN, e um navegador com **WebGL** habilitado.

Não há variáveis de ambiente nem chaves de API.

## Acessibilidade e dispositivos

- Em dispositivos sem mouse (`hover: none`), o cursor personalizado é
  desativado e o cursor do sistema volta.
- Com `prefers-reduced-motion`, as transições de entrada são desligadas e o
  scroll deixa de ser suavizado.
- Em telas estreitas, a nuvem usa 4.000 partículas em vez de 10.000.

Limitações conhecidas: a experiência depende de WebGL e dos CDNs (Three.js e
Google Fonts) — sem eles, a página não renderiza as camadas gráficas. Não há
fallback estático.

## Conceito

O objetivo é explorar a relação entre:

- **Movimento** — como elementos respondem a estímulos;
- **Física** — como partículas e SDFs simulam comportamentos naturais;
- **Interação** — como o usuário influencia o ambiente;
- **Visualização** — como conceitos abstratos viram experiência visual.

## Status

**No ar e funcional** em
[mercurio-interact.vercel.app](https://mercurio-interact.vercel.app/).
Projeto experimental de portfólio, feito para estudar gráficos em tempo real
na web (WebGL, GLSL e Three.js) em um único arquivo.

## Autor

**Gustavo Leão Mota** — [github.com/G-Leao](https://github.com/G-Leao)

---

<p align="center">
  <strong>MERCÚRIO — MATÉRIA QUE NÃO DECIDE.</strong>
  <br />
  <sub>Um experimento sobre movimento, interação e transformação.</sub>
</p>
