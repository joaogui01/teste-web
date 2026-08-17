# 💻 Saudação Dinâmica com JavaScript

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Status](https://img.shields.io/badge/Status-Concluído-brightgreen?style=for-the-badge)
![License](https://img.shields.io/badge/Licença-MIT-blue?style=for-the-badge)

Página web interativa e responsiva construída com **HTML, CSS e JavaScript puro**, criada para praticar manipulação do DOM. Ao clicar em um botão, o texto de saudação é atualizado dinamicamente, sem necessidade de recarregar a página.

---

## 📑 Sumário

- [Demonstração](#-demonstração)
- [Funcionalidades](#-funcionalidades)
- [Tecnologias Utilizadas](#-tecnologias-utilizadas)
- [Estrutura do Projeto](#-estrutura-do-projeto)
- [Como Executar](#-como-executar)
- [Paleta de Cores](#-paleta-de-cores)
- [Aprendizados](#-aprendizados)
- [Possíveis Melhorias](#-possíveis-melhorias)
- [Autor](#-autor)
- [Licença](#-licença)

---

## 🖼️ Demonstração

| Estado inicial | Após clicar no botão |
| :---: | :---: |
| "Olá, visitante!" | "Olá, João" |

> A troca de texto ocorre instantaneamente via JavaScript, sem reload da página.

---

## 🚀 Funcionalidades

- **Interatividade em tempo real** — o conteúdo da saudação é alterado dinamicamente ao clicar no botão.
- **Design responsivo** — layout adaptável para desktop e dispositivos móveis usando `flexbox` e `max-width`.
- **Feedback visual** — efeito de transição (*hover*) no botão para melhorar a experiência do usuário.
- **Código enxuto** — sem dependências externas ou frameworks; apenas HTML, CSS e JS nativos.

---

## 🛠️ Tecnologias Utilizadas

| Tecnologia | Finalidade |
| :--- | :--- |
| **HTML5** | Estruturação semântica da página |
| **CSS3** | Estilização, responsividade e efeitos visuais |
| **JavaScript (Vanilla)** | Manipulação do DOM e interatividade |

---

## 📂 Estrutura do Projeto

```
teste-web/
├── index.html      # Estrutura da página e lógica de interação
├── style.css        # Estilização e responsividade
└── README.md        # Documentação do projeto
```

---

## ▶️ Como Executar

Não é necessário nenhum passo de build ou instalação de dependências.

1. Clone o repositório:
   ```bash
   git clone https://github.com/seu-usuario/teste-web.git
   ```
2. Acesse a pasta do projeto:
   ```bash
   cd teste-web
   ```
3. Abra o arquivo `index.html` diretamente no navegador (duplo clique) ou utilize uma extensão como o **Live Server** no VS Code para recarregamento automático.

---

## 🎨 Paleta de Cores

Identidade visual construída com contrastes de tons terrosos e quentes:

| Elemento | Cor | Amostra |
| :--- | :---: | :--- |
| Fundo da página | `#331F19` | 🟫 Marrom escuro |
| Container central | `#CBBBA7` | 🟤 Bege claro |
| Botão (padrão) | `#60041A` | 🟥 Vinho / Borgonha |
| Botão (hover) | `#A34743` | 🟥 Terracota |

---

## 🧠 Aprendizados

Este projeto foi desenvolvido para consolidar conceitos fundamentais de desenvolvimento web front-end:

1. **Manipulação do DOM** — uso de `document.getElementById().textContent` para atualizar conteúdo dinamicamente.
2. **Eventos em HTML** — atribuição do atributo `onclick` para disparar funções JavaScript.
3. **Layout com Flexbox** — centralização de elementos com `display: flex`, `justify-content` e `align-items`.
4. **Boas práticas de UI** — uso de sombras, bordas arredondadas e transições para uma interface mais agradável.

---

## 🔧 Possíveis Melhorias

- [ ] Permitir que o usuário digite o próprio nome em um campo de input.
- [ ] Adicionar `addEventListener` no JavaScript em vez de `onclick` inline, separando estrutura e comportamento.
- [ ] Extrair o script para um arquivo `script.js` externo, seguindo boas práticas de organização de código.
- [ ] Corrigir o atributo `id="menssagemsaudação"` para `mensagemSaudacao` (ajuste ortográfico e de convenção camelCase).
- [ ] Adicionar testes de acessibilidade (contraste de cores, `aria-label` no botão).

---

## 👤 Autor

Desenvolvido como projeto de estudo de manipulação do DOM com JavaScript.

---

## 📄 Licença

Este projeto está sob a licença MIT. Sinta-se livre para utilizá-lo e modificá-lo.
