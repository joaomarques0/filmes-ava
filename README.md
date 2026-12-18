# Pipoca Selvagem – Relatório do Projeto I

**Design Hipermédia** · João Marques, n.º _______

Site: https://joaomarques0.github.io/filmes-ava/

---

## 1. Introdução

A Pipoca Selvagem é um protótipo de uma aplicação de streaming parecida com a Netflix. É uma SPA (Single Page Application) feita só com HTML e CSS, sem JavaScript.

### 1.1 Âmbito

O site tem:
- landing page;
- menu que abre e fecha, com as categorias Séries, Filmes, Curtas, Originais e Documentários;
- mosaico com os vídeos;
- página de detalhe de cada vídeo, com sinopse, avaliação e ano;
- página de configurações com 5 toggles on/off, que não são funcionais.

## 2. Arquitetura

```
filmes-ava/
├── index.html      → página única
├── css/style.css   → estilos
├── img/            → imagens
└── relatorio/      → prints do W3C e do AccessMonitor (antes e depois)
```

Cada "página" é uma `<section>` com um `id` dentro do `<main>`. Os links apontam para esses `id`, e o CSS mostra só a secção escolhida com `:target` e `:has()`.

## 3. Metodologia

- **Mobile-first:** o CSS base é para 320 px. Os ecrãs maiores usam `@media (min-width: 768px)` e `(min-width: 1024px)`.
- **HTML semântico:** `header`, `nav`, `main`, `section`, `article` e `footer`.
- **CSS organizado** por secções comentadas, com variáveis (`--cor-fundo`, `--espaco`, …) e sem `!important`.
- **Testes:** validador W3C e AccessMonitor.

## 4. Desafios / Soluções

| Desafio | Solução |
|---|---|
| Mudar de página sem JavaScript | `:target` + `:has()` para mostrar só a secção ativa |
| Menu ocultável | `<details>` e `<summary>` |
| Estrelas da avaliação | Estrelas feitas em CSS, com `aria-label` para leitores de ecrã |
| Toggles on/off | Checkbox com `<label>`, estilizado com `appearance: none` |
| AccessMonitor: faltava link para saltar para o conteúdo | Adicionado o link "Saltar para o conteúdo" |
| AccessMonitor: `alt` com mais de 100 caracteres | `alt` encurtado |

### Validação W3C

![Validação W3C sem erros](relatorio/w3c.png)

### AccessMonitor – Antes (9.4)

![AccessMonitor antes](relatorio/antes-sumario.png)
![Avaliação antes 1](relatorio/antes-1.png)
![Avaliação antes 2](relatorio/antes-2.png)
![Avaliação antes 3](relatorio/antes-3.png)

### AccessMonitor – Depois (9.7)

![AccessMonitor depois](relatorio/depois-sumario.png)
![Avaliação depois 1](relatorio/depois-1.png)
![Avaliação depois 2](relatorio/depois-2.png)
![Avaliação depois 3](relatorio/depois-3.png)

## 5. Observações

O AccessMonitor ainda mostra um erro: "6 casos em que se usa JavaScript para remover o foco". O site não tem JavaScript. Os 6 casos devem ser os controlos nativos dos 6 vídeos, que são criados pelo browser e não pelo nosso código.

## 6. Conclusão

O site cumpre os requisitos pedidos só com HTML e CSS. Não tem erros no validador W3C. Depois das correções, a nota no AccessMonitor subiu de 9.4 para 9.7.
