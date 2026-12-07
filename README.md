# 🎾 Arena 7 — Gerenciador de Torneios de Beach Tennis

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

Aplicação web para organizar torneios de beach tennis da Arena 7: cadastro de duplas, sorteio de grupos, distribuição de partidas pelas quadras, registro de placares e chaveamento eliminatório até a final.

Tudo roda em **um único arquivo HTML**, sem servidor e sem dependências — os dados ficam salvos no navegador (`localStorage`).

<p align="center">
  <img src="docs/quadras.jpg" alt="Painel de quadras com partidas em andamento e fila" width="760">
</p>

## ✨ Funcionalidades

- Criação de torneios por categoria, com duplas fixas ou **sorteio aleatório de duplas** a partir dos jogadores
- Sorteio automático de grupos (1 a 4 grupos, conforme o número de duplas) com partidas em todos-contra-todos
- **Painel de quadras**: mostra quais quadras estão livres ou em jogo e distribui a próxima partida da fila automaticamente, sem escalar uma dupla que já está jogando
- Registro de resultado por placar de sets ou apenas vencedor, além de W.O.
- Classificação dos grupos calculada automaticamente
- Mata-mata gerado a partir dos classificados (oitavas → quartas → semi → final) com campeão destacado

<p align="center">
  <img src="docs/grupos.jpg" alt="Classificação dos grupos" width="760">
</p>

## 🚀 Como usar

1. Baixe o arquivo [`arena7.html`](arena7.html)
2. Abra no navegador (Chrome, Edge, Firefox ou Safari)

Não é preciso instalar nada. Os torneios ficam salvos no próprio navegador.

> 💡 Para publicar online gratuitamente, ative o **GitHub Pages** em *Settings → Pages* (branch `main`, pasta raiz) e acesse `https://fabiovaleriano013.github.io/arena7/arena7.html`.

## 🛠 Tecnologias

- HTML5, CSS3 (variáveis CSS, layout responsivo) e JavaScript puro (sem frameworks)
- `localStorage` para persistência dos dados

## 🗺 Próximos passos

- [ ] Exportar/importar torneios em JSON
- [ ] Separar CSS e JavaScript em arquivos próprios
- [ ] Sincronização entre dispositivos (backend)

## 👤 Autor

**Fábio Valeriano** — [github.com/fabiovaleriano013](https://github.com/fabiovaleriano013)
