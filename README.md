# Gabriel Berlofa: portfólio com um aquário em ASCII renderizado em WebGL2

> **Projeto pessoal.** O código-fonte é privado; aqui ficam o resultado, a arquitetura e trechos reais do código. Tudo o que está nesta página foi executado e medido na minha máquina (Windows 10, Chrome) em dezembro de 2026; o que não foi provado está na seção 4.

![React](https://img.shields.io/badge/React_19-149ECA?style=for-the-badge&logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript_strict-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![WebGL2](https://img.shields.io/badge/WebGL2-1_draw_call-0B1018?style=for-the-badge)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-396_testes-6E9F18?style=for-the-badge&logo=vitest&logoColor=white)
![FSD](https://img.shields.io/badge/Steiger_0.10-0_exce%C3%A7%C3%B5es-0B1018?style=for-the-badge)

![Primeira tela: o aquário de Okinawa em ASCII com o tubarão-baleia à direita](docs/readme/hero-v2.webp)

**Gabriel Berlofa** · Engenharia de Software · Back-end, dados e IA local · **[gabriel-nux.github.io](https://gabriel-nux.github.io)**

---

## Resumo em uma tela

- **O que é:** o site com os meus 11 projetos e estudos de caso, as competências em 7 frentes e a atividade real do GitHub, consultada ao vivo num endpoint serverless.
- **O fundo:** um vídeo do Aquário Churaumi de Okinawa convertido em ASCII a cada quadro por um shader WebGL2. **Uma chamada de desenho por quadro**, célula de 5 px e rampa de 22 glifos.
- **A rolagem:** a câmera do shader (zoom, paralaxe, reforço de bordas) é uma função pura de `model/`, do herói ao rodapé, e a rolagem continua livre.
- **As provas:** 126 competências em 7 abas, cada uma ligada aos projetos que a provam; passar o mouse num projeto acende tudo o que ele prova.
- **O rigor:** Feature-Sliced Design verificado pelo Steiger sem exceções, Zod 4 sem `eval` sob CSP estrita e axe-core com 0 violações em 3 larguras.
- **Entrega extra:** um `.exe` portátil para Windows, com servidor HTTP próprio que responde `Range` com `206`.

---

## Telas

|                                                                                                       |                                                                                                   |
| ----------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| ![Palco de projetos com o cartão ativo em preto e a água-viva em ASCII](docs/readme/stage-v2.webp)    | ![Engenharia com as abas, a nuvem de competências e o palco vivo](docs/readme/engenharia-v2.webp) |
| **Palco 2.5D:** mola própria, botões, seletor e arraste; a água-viva em ASCII vive só no cartão ativo | **Engenharia:** 7 abas e 126 competências; a competência em foco mostra a prova e os projetos     |
| ![Atividade do GitHub sobre o aquário](docs/readme/atividade-v2.webp)                                 |                                                                                                   |
| **Atividade:** contribuições por dia no último ano, ao vivo via endpoint serverless (só contagens)    |                                                                                                   |

---

## 1. Arquitetura e decisões

| Tema              | Decisão                                                                                                 | Por quê                                                   | Medido                                                     |
| ----------------- | ------------------------------------------------------------------------------------------------------- | --------------------------------------------------------- | ---------------------------------------------------------- |
| Fundo             | Shader WebGL2 num triângulo de tela cheia; 9 leituras `textureLod` por célula para Sobel e realce local | ASCII em alta densidade sem custo de DOM nem de canvas 2D | **1 chamada de desenho por quadro**                        |
| Ondas do ponteiro | Campo de ondas em 3 `Float32Array` alocados uma vez, passo fixo e teto de subpassos                     | O rastro do mouse não aloca nada por quadro               | 0 alocação no laço                                         |
| Câmera            | Função pura em `model/` calcula `uZoom`, `uPan`, `uDensityShift` e o véu por capítulo                   | Testável sem navegador e sem GPU                          | zoom 1,18 → 1,02 do herói ao rodapé; véu entre 0,56 e 0,74 |
| Palco             | Mola k 90 / c 17 (ζ ≈ 0,90)                                                                             | Desliza em vez de saltar, sem quicar                      | assenta a 2% em ~0,5 s                                     |
| Água-viva         | Vídeo de 501 KiB desenhado em ASCII num único canvas 2D sobre `#04060A`                                 | Detalhe vivo sem um segundo contexto WebGL                | ~112 colunas num cartão de 558 px                          |
| Arquitetura       | Feature-Sliced Design, verificado pelo Steiger 0.10                                                     | A regra de dependência não depende de revisão             | 0 erros, 0 exceções                                        |
| Dados             | Zod 4 com `jitless: true`                                                                               | A CSP não permite `unsafe-eval`                           | CSP com 0 violações                                        |
| Acessibilidade    | Foco, teclado nas abas e no palco, movimento reduzido respeitado                                        | rolagem e animação nunca escondem conteúdo                | axe-core 0 em 360, 768 e 1280 px                           |
| Desktop           | Launcher em C# compilado com o `csc.exe` do Windows, com o `dist/` embutido                             | Abrir o site offline, sem Node nem Electron               | 5,1 MB; `206 Partial Content` testado por HTTP real        |

## 2. Trechos reais

**A câmera do shader** (`pages/home/webgl/ascii.frag`): zoom e paralaxe são a mesma conta para todo pixel, sem passada extra.

```glsl
vec2 toSource(vec2 screen) {
  return ((screen - 0.5) / uZoom + 0.5 + uPan) * uCover.xy + uCover.zw;
}
```

```ts
// pages/home/webgl/ocean-ascii-controller.ts
gl.uniform1f(u.uZoom, this.camera.zoom);
gl.uniform2f(u.uPan, this.camera.panX, this.camera.panY);
gl.uniform1f(u.uDensityShift, this.camera.densityShift);
gl.drawArrays(gl.TRIANGLES, 0, 3);
```

**A câmera por capítulo** (`pages/home/model/choreography.ts`): entre dois quadros-chave a câmera interpola, e a paralaxe nunca passa da margem que o zoom libera.

```ts
const t = smoothstep01((y - a.at) / (b.at - a.at));
const mix = (p: number, q: number) => p + (q - p) * t;
const zoom = mix(a.camera.zoom, b.camera.zoom);
const m = safePan(zoom);
return {
  zoom,
  panX: Math.min(Math.max(mix(a.camera.panX, b.camera.panX), -m), m) + 0,
  panY: Math.min(Math.max(mix(a.camera.panY, b.camera.panY), -m), m) + 0,
  densityShift: mix(a.camera.densityShift, b.camera.densityShift),
  veilOpacity: mix(a.camera.veilOpacity, b.camera.veilOpacity),
};
```

**Zod sem `eval`** (`shared/config/zod.ts`), carregado antes de qualquer esquema:

```ts
z.config({ jitless: true });
```

## 3. Medido nesta versão

|                                  |                                                                        |
| -------------------------------- | ---------------------------------------------------------------------- |
| Testes                           | Vitest: 396                                                            |
| Arquitetura                      | Steiger 0.10: 0 erros, 0 exceções                                      |
| Bundle `boot`                    | 495,9 kB (158,1 kB gzip); 12 rotas pré-renderizadas com o CSS embutido |
| Desenho                          | 1 chamada por quadro no topo e no fim da página                        |
| Qualidade em 360 / 768 / 1280 px | axe-core 0, CSP 0, console 0, rolagem horizontal 0                     |
| Conteúdo                         | 11 projetos, 126 competências em 7 abas                                |
| Dependências                     | `npm audit`: 0                                                         |

## 4. O que não está provado

- O Lighthouse desta versão ainda não foi medido.
- A GPU usada foi uma RX 6800; Safari, Firefox, celular físico, GPU integrada e leitor de tela real não foram testados.
- A sensação da rolagem foi conferida no Chrome headless (~30 fps em SwiftShader), não num monitor de 120 Hz.
- O `.exe` não é assinado; o SmartScreen pode avisar na primeira execução.

---

## Projetos exibidos

| Projeto                | Estudo de caso                                                                                                                                        |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| Kuro NERV              | [kuro-agentic-workflow-case-study](https://github.com/Gabriel-nux/kuro-agentic-workflow-case-study)                                                   |
| Kuro SaaS              | [kuro-core-case-study](https://github.com/Gabriel-nux/kuro-core-case-study)                                                                           |
| Kuro Inventory Pricing | [kuro-inventory-pricing-vitrine](https://github.com/Gabriel-nux/kuro-inventory-pricing-vitrine)                                                       |
| Kuro Tracker           | [kuro-tracker-showcase](https://github.com/Gabriel-nux/kuro-tracker-showcase)                                                                         |
| Forno & Código         | [demo](https://gabriel-nux.github.io/Forno-e-C-digo/) · [código](https://github.com/Gabriel-nux/Forno-e-C-digo)                                       |
| Kuro Fighter           | [kuro-fighter-case-study](https://github.com/Gabriel-nux/kuro-fighter-case-study)                                                                     |
| Flappy Drone           | [flappy-drone-case-study](https://github.com/Gabriel-nux/flappy-drone-case-study)                                                                     |
| Kuro Context Engine    | [kuro-context-engine-showcase](https://github.com/Gabriel-nux/kuro-context-engine-showcase)                                                           |
| Kart Lap Timer         | [kart-lap-timer-showcase](https://github.com/Gabriel-nux/kart-lap-timer-showcase) · [ao vivo](https://gabriel-nux.github.io/kart-lap-timer-showcase/) |

berlofaspike@gmail.com · [LinkedIn](https://www.linkedin.com/in/gabriel-berlofa-b65a31431/) · [GitHub](https://github.com/Gabriel-nux)
