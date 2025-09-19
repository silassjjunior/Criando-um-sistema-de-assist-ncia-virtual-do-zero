# Assistente Virtual com Comando de Voz para Google Colab

## 📖 Sobre o Projeto

Este projeto implementa um assistente virtual interativo com comando de voz, desenvolvido em Python e otimizado para execução no ambiente do Google Colab. O assistente é capaz de entender comandos em português, processá-los e responder com áudio, além de executar tarefas automatizadas como pesquisas online e abertura de links.

## ✨ Funcionalidades

O assistente pode executar as seguintes tarefas através de comandos de voz:

1.  **🗣️ Reconhecimento de Voz (Speech-to-Text):** Converte a fala do usuário em texto.
2.  **🔊 Síntese de Fala (Text-to-Speech):** Responde ao usuário com uma voz gerada.
3.  **⚕️ Localização de Farmácias:** Pede ao usuário sua cidade e abre o Google Maps com a localização de farmácias próximas.
    -   *Exemplo de comando: "Encontrar uma farmácia perto de mim"*  
4.  **▶️ Abertura do YouTube:** Abre o YouTube em um novo separador, com a opção de realizar uma pesquisa.
    -   *Exemplo de comando: "Pesquisar Imagine Dragons no YouTube"*
5.  **📚 Pesquisa na Wikipedia:** Busca um tópico na Wikipedia e lê um resumo do artigo.
    -   *Exemplo de comando: "Pesquisar na Wikipedia sobre inteligência artificial"*

## 🛠️ Tecnologias e Bibliotecas

-   **Linguagem:** Python 3
-   **Ambiente:** Google Colab
-   **Bibliotecas Principais:**
    -   `SpeechRecognition`: Para o reconhecimento de fala (usando a API do Google).
    -   `gTTS` (Google Text-to-Speech): Para a síntese de fala.
    -   `IPython`: Para reprodução de áudio e execução de JavaScript no Colab.
    -   `Wikipedia`: Para integração com a API da Wikipedia.
-   **Ferramentas Adicionais:**
    -   `ffmpeg`: Para conversão de formatos de áudio (de `.webm` para `.wav`).

## 🚀 Como Executar

1.  **Abra no Google Colab:**
    -   Clique no botão abaixo para abrir o notebook diretamente no Google Colab.
    -   [![Open In Colab](https://colab.research.google.com/drive/1wlz02j3TtX4EgiXyB3lozv61Y09LZagr?authuser=0#scrollTo=64qDo5xBYrKJ)

2.  **Execute a Célula:**
    -   No notebook aberto, execute a única célula de código clicando no ícone de "Play" (▶️) ou usando o atalho `Ctrl + Enter`.

3.  **Aguarde a Instalação:**
    -   A primeira execução levará um ou dois minutos para instalar todas as dependências necessárias.

4.  **Permita o Uso do Microfone:**
    -   Quando o assistente disser "Estou ouvindo...", seu navegador solicitará **permissão para usar o microfone**. Você **deve clicar em "Permitir"**.

5.  **Interaja com o Assistente:**
    -   Fale um dos comandos suportados e interaja com o assistente! Para encerrar, diga "parar" ou "encerrar".

## 🔧 Estrutura do Código

O código está contido em um único notebook para facilitar a execução no Colab, mas está organizado em seções lógicas:

1.  **Instalação de Dependências:** Célula que instala todas as bibliotecas e ferramentas necessárias.
2.  **Utilitários de Áudio e Fala:** Funções para `speak`, `record_audio` e `recognize_speech_from_file`.
3.  **Funções de Ação (Action Handlers):** Funções que executam as tarefas (`handle_wikipedia`, `handle_youtube`, etc.).
4.  **Lógica Principal:** O loop `while` que escuta os comandos e os direciona para a função correta.

## 📝 Licença

Este projeto está sob a licença MIT.
