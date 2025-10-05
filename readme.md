# Fundo Mágico ✨

Um gerador de backgrounds com IA que transforma suas ideias em código HTML e CSS. Este projeto foi desenvolvido durante a "Semana do Zero ao Programador Contratado".

![Demonstração do Fundo Mágico](src/images/bg.JPG)

## 🚀 Sobre o Projeto

O Fundo Mágico é uma aplicação web simples que permite aos usuários descreverem um estilo de background que imaginam. A aplicação envia essa descrição para uma API que utiliza inteligência artificial para gerar o código HTML e CSS correspondente, aplicando o estilo dinamicamente na página e exibindo o código para o usuário.

### ✨ Funcionalidades

-   **Geração via IA:** Descreva o background que você quer e a IA o criará para você.
-   **Preview em Tempo Real:** Veja o resultado do background gerado aplicado instantaneamente.
-   **Código Fonte:** Tenha acesso imediato aos códigos HTML e CSS gerados para usar em seus próprios projetos.
-   **Design Responsivo:** Interface adaptável para uso em desktops e dispositivos móveis.

## 🛠️ Tecnologias Utilizadas

-   **Frontend:** HTML5, CSS3, JavaScript
-   **Backend/Automação:** n8n (para orquestrar a chamada à API de IA)
-   **Fontes:** Google Fonts (Roboto Mono)

## ⚙️ Como Usar

1.  Clone o repositório:
    ```sh
    git clone https://github.com/seu-usuario/fundo-magico.git
    ```
2.  Abra o arquivo `index.html` em seu navegador de preferência.

## 🔧 Como Funciona

1.  O usuário insere uma descrição no campo de texto e clica em "Gerar Background Mágico".
2.  O JavaScript ([src/js/index.js](src/js/index.js)) captura o evento, previne o recarregamento da página e envia o texto para um webhook do n8n.
3.  O fluxo de trabalho no n8n recebe a descrição, processa-a (provavelmente fazendo uma chamada a uma API de IA como a do GPT) e retorna um objeto JSON contendo o código HTML e CSS.
4.  De volta ao frontend, o JavaScript recebe a resposta, exibe os códigos nos campos apropriados, cria uma tag `<style>` dinamicamente e a injeta no `<head>` do documento para aplicar o background.