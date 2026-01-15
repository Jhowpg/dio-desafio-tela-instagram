# dio-desafio-tela-instagram

<p align="center">
  <img alt="Instagram Logo" src="https://upload.wikimedia.org/wikipedia/commons/thumb/e/e7/Instagram_logo_2016.svg/132px-Instagram_logo_2016.svg.png" width="80px" />
</p>

<h1 align="center">Instagram Login Page - Clone</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Status-Concluído-green?style=for-the-badge" alt="Status Concluído">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/Flexbox-Focus-ff69b4?style=for-the-badge" alt="Foco em Flexbox">
</p>

<p align="center">
  Replicando a interface de login do Instagram para dominar o posicionamento com CSS Flexbox.
</p>

---

## 📸 Preview

<p align="center">
  <img src="img/preview-login-instagram.png" alt="Demonstração da Tela de Login" width="700px">
</p>

---

## 🎯 O Objetivo (Desafio DIO)

Este projeto foi desenvolvido como parte de um desafio prático da **Digital Innovation One (DIO)**.

O grande objetivo aqui não foi apenas "copiar" o visual, mas sim **entender a lógica por trás do alinhamento**. Abandonei as margens aleatórias e foquei totalmente no poder do **Flexbox** para criar um layout fluido e organizado.

### 🧠 O que eu quis resolver?

1.  **Alinhamento Vertical e Horizontal:** Como centralizar a caixa de login exatamente no meio ou distribuir os links do rodapé sem usar "gambiarras".
2.  **Estrutura de Colunas:** Empilhar os inputs e botões de forma elegante.
3.  **Layout Responsivo:** Garantir que a caixa não quebre em telas menores.

---

## ✨ Funcionalidades e Destaques

Além do layout básico, implementei algumas técnicas avançadas de CSS puro:

- 🎨 **Floating Labels:** O efeito clássico do Instagram/Google onde o texto do placeholder "sobe" e fica pequeno quando você clica no campo.
- 📦 **Box Sizing & Reset:** Uso de boas práticas para evitar problemas de cálculo de largura (`border-box`).
- 📱 **Flexbox em tudo:**
  - `display: flex`: Para transformar os containers.
  - `flex-direction: column`: Para empilhar o formulário.
  - `justify-content`: Para alinhar o logo e o rodapé.
  - `gap`: Para dar o espaçamento perfeito entre os inputs.
- ➖ **Divisores Inteligentes:** Criação das linhas laterais do "OU" usando `::before` e `::after` com `flex: 1`.

---

## 🛠️ Tecnologias

- **HTML5 Semântico:** Uso correto de tags como, `<section>`, `<footer>` e `<nav>`.
- **CSS3:** Variáveis (`:root`), Flexbox, Pseudo-elementos e Pseudo-classes (`:focus`, `:placeholder-shown`).

---

## 🚀 Como testar este projeto

1.  Clone o repositório:
    ```bash
    git clone (https://github.com/Jhowpg/dio-desafio-tela-instagram.git)
    ```
2.  Entre na pasta do projeto.
3.  Abra o arquivo `index.html` no seu navegador favorito.

---

## 👨‍💻 Autor

Feito com dedicação por **Jhonata H A dos Santos**, durante a jornada de estudos na DIO.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/jhonata-aleixo-santos/)
[![GitHub](https://img.shields.io/badge/GitHub-100000?style=flat&logo=github&logoColor=white)](https://github.com/Jhowpg)

---
