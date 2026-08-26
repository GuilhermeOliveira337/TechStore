# TechStore

Loja virtual de produtos de tecnologia construída em **JavaScript puro**, sem framework. O carrinho, a busca e os filtros funcionam de verdade — não são maquete.

**[▶ Ver no ar](https://guilhermeoliveira337.github.io/TechStore/)**

![Preview do TechStore](./preview.png)

## O que funciona

- **Carrinho completo** — adicionar, remover, alterar quantidade e recalcular o total
- **Busca por produto** filtrando a listagem em tempo real conforme você digita
- **Filtro por categoria** com atualização imediata da grade
- **Catálogo** montado a partir de uma estrutura de dados em JavaScript, renderizado dinamicamente no DOM
- **Layout responsivo** para desktop, tablet e celular

## Por que sem framework

Este projeto veio antes do React. A ideia era entender na mão o que uma biblioteca faz por baixo: manipular o DOM, manter estado em memória, re-renderizar a lista quando o estado muda e manter a interface consistente com os dados.

São 487 linhas de JavaScript escritas para resolver exatamente isso. Quando depois construí o [Vitrine](https://github.com/GuilhermeOliveira337/vitrine-react) em React, cada conceito do framework já tinha um equivalente que eu tinha implementado à mão.

## Tecnologias

`HTML5` · `CSS3` · `JavaScript (ES6)` · `Git`

## Rodando localmente

```bash
git clone https://github.com/GuilhermeOliveira337/TechStore.git
cd TechStore
```

Abra o `index.html` no navegador — não há dependências nem build.

## Estrutura

```
TechStore/
├── index.html    # estrutura da página
├── styles.css    # layout, grade de produtos e responsividade
├── script.js     # catálogo, carrinho, busca e filtros
└── assets/       # imagens
```

---

Desenvolvido por **Guilherme Oliveira** · [LinkedIn](https://www.linkedin.com/in/guilherme-oliveira-frontend)
