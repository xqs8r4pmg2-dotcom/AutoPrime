# 🚗 AutoPrime — Atendimento Online

Um atendente virtual com IA (o "Max") para uma loja de estética automotiva: responde dúvidas, mostra preços e ajuda a agendar, em português, japonês e inglês.

**🔗 Abrir o app:** [https://xqs8r4pmg2-dotcom.github.io/AutoPrime/](https://xqs8r4pmg2-dotcom.github.io/AutoPrime/)

<img src="screenshot.jpg" alt="Tela do AutoPrime no celular" width="300">

## O que ele faz

- Chat com assistente virtual de IA que conversa com o cliente
- Tabela rápida de serviços e preços (polimento, coating, PPF, detalhamento, higienização)
- Botões de atalho: serviços, coating, agendar, dúvida técnica
- Pedido de agendamento pelo chat
- Troca de idioma com bandeirinhas: 🇧🇷 português, 🇯🇵 japonês, 🇬🇧 inglês
- Botão para falar com uma pessoa pelo WhatsApp
- Feito para o celular

## Como usar

1. Abra o link acima no celular.
2. Escolha o idioma pela bandeirinha.
3. Toque num atalho ou escreva sua pergunta.
4. No iPhone, dá para tocar em **Compartilhar → Adicionar à Tela de Início** e usar como um app.

## Tecnologia

- HTML, CSS e JavaScript puro, num único arquivo (`index.html`)
- Site publicado no GitHub Pages
- O chat conversa com um servidor próprio na Cloudflare (Workers), que fala com a IA (Claude). As chaves ficam guardadas no servidor, não no código.

---

### In English

AutoPrime is an AI customer-service chat for a car detailing shop in Japan. It answers questions, shows prices and takes booking requests in Portuguese, Japanese and English. Single-file HTML/JS front end on GitHub Pages, with a Cloudflare Worker back end that talks to Claude.
