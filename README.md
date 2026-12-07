# 🎮 Mestre das Peças — Gaming Hardware E-commerce

> E-commerce Front-end de hardware gamer desenvolvido com **HTML5, CSS3 e JavaScript**, com carrinho de compras persistente via `localStorage` e deploy no GitHub Pages.

![HTML5](https://img.shields.io/badge/HTML5-Frontend-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-Styling-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?logo=javascript&logoColor=black)
![LocalStorage](https://img.shields.io/badge/Storage-localStorage-4CAF50)
![Responsive](https://img.shields.io/badge/Design-Responsive-7952B3)
![GitHub Pages](https://img.shields.io/badge/Deploy-GitHub%20Pages-222222?logo=github)
![AI Assisted](https://img.shields.io/badge/Development-AI%20Assisted-8A2BE2)
![Alura](https://img.shields.io/badge/Alura-Imers%C3%A3o%20Front--End-0A3871)
![Status](https://img.shields.io/badge/Status-Conclu%C3%ADdo-brightgreen)

## English Overview

Mestre das Peças is a front-end e-commerce simulation for gaming hardware. Built with HTML, CSS, and JavaScript, it demonstrates a storefront and a shopping cart persisted in browser storage.

---

## 📌 Sobre o Projeto

O **Mestre das Peças** é uma aplicação Front-end que simula um e-commerce especializado em hardware e periféricos para computadores gamers.

O projeto foi iniciado durante uma **Masterclass da Imersão Front-End com IA da Alura**, cujo desafio consistia em utilizar Inteligência Artificial para acelerar a criação de uma interface web.

A implementação evoluiu além da proposta visual inicial e passou a incorporar funcionalidades de e-commerce com JavaScript, incluindo:

- carrinho de compras;
- inclusão de produtos;
- controle de quantidades;
- cálculo automático do total;
- contador de itens;
- remoção de produtos;
- limpeza do carrinho;
- persistência de dados com `localStorage`;
- modal interativo;
- notificações ao usuário.

O resultado é um protótipo funcional que combina **Front-end Development, manipulação do DOM, persistência local e desenvolvimento assistido por IA**.

---

## 🌐 Live Demo

🚀 **[Acesse a aplicação](https://mclg1661.github.io/Site-de-Vendas/)**

---

## 🖥️ Preview

<p align="center">
  <img
    src="https://github.com/user-attachments/assets/2c3203a9-7fab-48c2-9096-c63697f17b3d"
    alt="Mestre das Peças — Gaming Hardware E-commerce"
    width="850"
  >
</p>

---

## 🎯 Objetivo

O projeto demonstra a construção de uma experiência de e-commerce utilizando tecnologias fundamentais do desenvolvimento Front-end, sem dependência de frameworks.

Entre os conceitos explorados estão:

- HTML semântico;
- CSS;
- JavaScript;
- DOM;
- eventos;
- classes em JavaScript;
- arrays e objetos;
- `localStorage`;
- manipulação dinâmica da interface;
- UI responsiva;
- prototipação rápida;
- desenvolvimento assistido por Inteligência Artificial.

---

# 🛒 Funcionalidades

## 📦 Catálogo de Produtos

A aplicação apresenta produtos distribuídos em diferentes categorias:

- Processadores;
- Placas de Vídeo;
- Memórias RAM;
- Armazenamento;
- Periféricos.

Cada produto possui informações como:

```text
Produto
├── Nome
├── Especificações
├── Preço
└── Comprar
```

---

## 🛒 Carrinho de Compras

Ao clicar em **COMPRAR**, o JavaScript identifica dinamicamente:

- nome do produto;
- preço;
- identificador do item.

Essas informações são utilizadas para adicionar o produto ao carrinho.

Fluxo:

```text
Produto
   ↓
COMPRAR
   ↓
Evento JavaScript
   ↓
Leitura do DOM
   ↓
Objeto do Produto
   ↓
Carrinho
```

---

## 🔢 Controle de Quantidade

Quando um produto já existe no carrinho, uma nova inclusão aumenta sua quantidade em vez de criar registros duplicados.

Dentro do modal também é possível utilizar os controles:

```text
−  quantidade  +
```

A alteração da quantidade provoca automaticamente a atualização:

```text
Quantidade
    ↓
Carrinho
    ↓
localStorage
    ↓
Contador
    ↓
Total
```

---

## 💰 Cálculo do Total

O valor total é calculado dinamicamente com base no preço e na quantidade de cada item.

Conceitualmente:

```text
Total = Σ (Preço × Quantidade)
```

O resultado é atualizado no modal do carrinho.

---

## 💾 Persistência com localStorage

Uma das principais funcionalidades do projeto é a persistência do carrinho no navegador.

O JavaScript utiliza:

```javascript
localStorage.setItem()
localStorage.getItem()
JSON.stringify()
JSON.parse()
```

Isso permite que os itens permaneçam armazenados mesmo depois que a página é atualizada.

Fluxo:

```text
Carrinho
   ↓
JSON.stringify()
   ↓
localStorage
   ↓
Atualização da página
   ↓
localStorage
   ↓
JSON.parse()
   ↓
Carrinho restaurado
```

---

## 🧮 Contador de Produtos

O botão flutuante do carrinho apresenta dinamicamente a quantidade total de itens adicionados.

```text
🛒 0
   ↓
Adicionar Produto
   ↓
🛒 1
```

O contador considera também múltiplas unidades do mesmo produto.

---

## 🪟 Modal do Carrinho

O carrinho é exibido através de um modal interativo.

O usuário pode:

- visualizar produtos;
- consultar preços;
- alterar quantidades;
- visualizar o total;
- remover itens reduzindo a quantidade;
- limpar completamente o carrinho.

O modal também pode ser fechado através do botão de fechamento ou clicando na área externa.

---

## 🔔 Feedback Visual

A aplicação gera notificações visuais para determinadas ações do usuário.

Exemplos:

```text
Produto adicionado
Produto removido
Carrinho limpo
```

Isso fornece feedback imediato durante a interação com a interface.

---

## 📊 Comparação de GPUs

A aplicação também apresenta uma tabela comparativa com diferentes placas de vídeo, permitindo visualizar:

- modelo;
- memória;
- resolução indicada;
- preço.

Essa seção demonstra também a utilização de tabelas HTML dentro da experiência de e-commerce.

---

## ✉️ Newsletter

O projeto inclui uma interface demonstrativa para cadastro em newsletter com:

- nome;
- e-mail;
- categoria de interesse;
- aceite para recebimento de ofertas.

> O formulário é demonstrativo e não está integrado a um backend ou serviço de e-mail.

---

# 🧠 Arquitetura Front-end

```text
┌─────────────────────────┐
│        index.html       │
│ Estrutura e Produtos    │
└────────────┬────────────┘
             │
             ├─────────────────────┐
             ▼                     ▼
┌─────────────────────────┐ ┌─────────────────────────┐
│        style.css        │ │        script.js        │
│ UI / Layout / Visual    │ │ Lógica / Interatividade│
└─────────────────────────┘ └────────────┬────────────┘
                                        │
                                        ▼
                              ┌─────────────────────┐
                              │   CarrinhoGamer    │
                              │      Class          │
                              └──────────┬──────────┘
                                         │
                    ┌────────────────────┼────────────────────┐
                    ▼                    ▼                    ▼
                 DOM / Events       localStorage          Modal
                    │                    │                    │
                    └────────────────────┼────────────────────┘
                                         ▼
                                  Experiência do
                                      Usuário
```

---

## ⚙️ Classe `CarrinhoGamer`

A lógica central do carrinho foi organizada através da classe:

```javascript
class CarrinhoGamer
```

Ela concentra responsabilidades relacionadas a:

```text
CarrinhoGamer
│
├── carregarDoStorage()
├── salvarNoStorage()
├── adicionarItem()
├── removerItem()
├── atualizarQuantidade()
├── calcularTotal()
├── limpar()
├── atualizarContador()
├── exibirNotificacao()
├── renderizarCarrinho()
└── adicionarListenersQtd()
```

Essa estrutura demonstra a utilização de **orientação a objetos em JavaScript** para encapsular o comportamento do carrinho.

---

## 🔄 Fluxo da Aplicação

```text
Usuário
   ↓
Catálogo
   ↓
Seleciona Produto
   ↓
COMPRAR
   ↓
Event Listener
   ↓
CarrinhoGamer
   ↓
┌───────────────┬────────────────┐
│               │                │
▼               ▼                ▼
DOM         localStorage      Contador
│               │                │
└───────────────┼────────────────┘
                ↓
          Modal do Carrinho
                ↓
       Quantidade / Total
                ↓
             Usuário
```

---

## 🤖 Desenvolvimento Assistido por IA

Um dos objetivos originais da Masterclass foi explorar como ferramentas de Inteligência Artificial podem acelerar a prototipação Front-end.

O processo pode ser representado por:

```text
Problema
   ↓
Prompt / Instrução
   ↓
IA Generativa
   ↓
Código Inicial
   ↓
Análise
   ↓
Testes
   ↓
Correções
   ↓
Evolução
   ↓
Aplicação Funcional
```

A IA foi utilizada como **acelerador do desenvolvimento**, não como substituto das etapas de análise, validação e evolução da aplicação.

---

## 🛠️ Tecnologias

| Tecnologia | Aplicação |
|---|---|
| **HTML5** | Estrutura semântica |
| **CSS3** | Layout, responsividade e identidade visual |
| **JavaScript ES6+** | Lógica e interatividade |
| **DOM API** | Manipulação dinâmica da página |
| **Web Storage API** | Persistência através de `localStorage` |
| **JSON** | Serialização dos dados do carrinho |
| **Git** | Versionamento |
| **GitHub** | Repositório |
| **GitHub Pages** | Deploy da aplicação |
| **IA Generativa** | Apoio à prototipação e desenvolvimento |

---

## 📂 Estrutura do Repositório

```text
Site-de-Vendas/
│
├── index.html
├── style.css
├── script.js
└── README.md
```

A estrutura foi mantida deliberadamente simples por se tratar de uma aplicação Front-end estática publicada diretamente pelo GitHub Pages.

---

# ▶️ Como Executar

## Opção 1 — Aplicação publicada

A forma mais simples é utilizar a versão disponível no GitHub Pages:

**https://mclg1661.github.io/Site-de-Vendas/**

---

## Opção 2 — Execução local

Clone o repositório:

```bash
git clone https://github.com/MCLG1661/Site-de-Vendas.git
```

Entre na pasta:

```bash
cd Site-de-Vendas
```

Abra:

```text
index.html
```

em um navegador moderno.

Não é necessário instalar dependências.

---

## 💡 Competências Demonstradas

### Front-end

- HTML5
- CSS3
- JavaScript ES6+
- Responsive Design
- DOM Manipulation
- Event Handling

### JavaScript

- Classes
- Objetos
- Arrays
- Template Literals
- Arrow Functions
- Event Listeners
- `reduce()`
- `find()`
- `findIndex()`
- manipulação dinâmica de elementos

### Persistência

- localStorage
- JSON
- Web Storage API
- persistência client-side

### UX

- feedback visual;
- modal;
- contador dinâmico;
- controle de quantidades;
- carrinho persistente;
- navegação por categorias.

### Engenharia

- Git
- GitHub
- GitHub Pages
- documentação técnica
- desenvolvimento assistido por IA

---

## 🚀 Possíveis Evoluções

O projeto pode evoluir para uma arquitetura de e-commerce mais completa.

### Produtos

- imagens dos produtos;
- busca;
- filtros;
- ordenação;
- página individual;
- produtos relacionados;
- estoque.

### Carrinho

- subtotal por produto;
- cálculo de frete;
- cupons;
- favoritos;
- checkout.

### Backend

```text
Front-end
    ↓
API
    ↓
Backend
    ↓
Banco de Dados
```

Possíveis tecnologias:

- Node.js;
- Python / FastAPI;
- PostgreSQL;
- MongoDB.

### Usuários

- cadastro;
- autenticação;
- login;
- histórico de pedidos;
- perfil do cliente.

### Analytics

Uma evolução particularmente interessante seria incorporar eventos de comportamento:

```text
Product View
Add to Cart
Remove from Cart
Begin Checkout
Purchase
```

Esses dados poderiam alimentar análises de:

- taxa de conversão;
- abandono de carrinho;
- produtos mais visualizados;
- produtos mais adicionados;
- ticket médio;
- comportamento por categoria.

---

## ⚠️ Limitações

O **Mestre das Peças** é um projeto educacional e demonstrativo.

Embora o carrinho seja funcional no Front-end, a aplicação não possui:

- backend;
- banco de dados;
- autenticação;
- estoque real;
- processamento de pagamento;
- checkout real;
- integração com transportadoras;
- integração real da newsletter.

Produtos, preços, empresa e dados de contato utilizados na interface são **demonstrativos**.

Nenhuma compra real é realizada.

---

## 🎓 Contexto Acadêmico

Projeto iniciado durante a **Masterclass da Imersão Front-End com IA — Alura**.

O desafio original consistia na construção rápida de uma aplicação Front-end utilizando Inteligência Artificial como ferramenta de apoio ao desenvolvimento.

A partir do protótipo inicial, o projeto foi posteriormente evoluído com funcionalidades adicionais em JavaScript.

---

## 🙏 Agradecimentos

- **Alura**
- **Prof. Guilherme Lima**

---

## 👨‍💻 Autor

**Marcus Guedes**

Marketing | Data Science | Inteligência Artificial | Gestão de Projetos

- **GitHub:** [MCLG1661](https://github.com/MCLG1661)
- **LinkedIn:** [Marcus Guedes](https://www.linkedin.com/in/marcusguedes/)

---

⭐ Se este projeto foi útil como referência para Front-end, JavaScript ou desenvolvimento assistido por IA, considere deixar uma estrela no repositório.

🎮 **Da ideia ao protótipo funcional: Front-end acelerado por Inteligência Artificial.**
