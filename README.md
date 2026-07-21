# 🎣 Pescaria das Lembranças — *FishGame*

> Um joguinho web romântico e retrô: você pesca peixes que brilham e, a cada acerto, **desbloqueia uma lembrança** do casal. No final, o **peixe dourado** revela uma surpresa especial. 💛

Feito pra ser um presente: é **um único arquivo HTML**, funciona **offline** (é só dar dois cliques) e você personaliza tudo — perguntas, fotos, músicas e a surpresa final — editando um bloco de configuração no topo do arquivo.

<p align="center">
  <img alt="HTML5" src="https://img.shields.io/badge/HTML5-canvas-e34f26?logo=html5&logoColor=white">
  <img alt="Sem dependências" src="https://img.shields.io/badge/depend%C3%AAncias-zero-2ea44f">
  <img alt="Offline" src="https://img.shields.io/badge/funciona-offline-blue">
  <img alt="Feito com amor" src="https://img.shields.io/badge/feito%20com-%F0%9F%92%9B-ff69b4">
</p>

---

## ✨ O que tem no jogo

- 🐟 **Pescaria com anzol** num cenário de praia pixel-art, mar, céu e barquinho.
- ❓ **Perguntas sobre o casal** em 3 formatos: **múltipla escolha**, **escrever a resposta** e **livre** (opinião — qualquer resposta vale).
- 🖼️ **Cartão de lembrança** com foto + frase a cada acerto.
- ❤️ **Vidas e dificuldade crescente**: peixes rápidos em zigue-zague, **iscas falsas** (peixe com a cor trocada) e **gatinhos** que você não pode fisgar.
- ⚡ **Power-ups**: coração extra e turbo do barquinho.
- 🔥 **Sequência de acertos (combo)**: acertou várias seguidas → "em chamas" e coração de bônus.
- 🎊 **Comemoração** com confete a cada lembrança desbloqueada.
- 🏆 **Tela de conquista + álbum**: no fim, "Você desbloqueou X/X lembranças!" com a galeria de todas as fotos.
- 🎁 **Peixe dourado final** que revela a surpresa (ex.: um convite pra jantar).
- 🔊 **Sons** de acerto, erro, combo e uma fanfarra na conquista.

## 🎮 Como jogar

- Use as **setas ← →** (ou **A / D**) pra mover o barquinho.
- **Clique** (ou **espaço**) pra soltar o anzol e fisgar o peixe que **brilha ⭐**.
- Acertou o peixe? Responda a pergunta pra **desbloquear a lembrança**.
- Cuidado com os **gatinhos** e as **iscas falsas** — eles custam um coração!
- Complete todas as lembranças pra fisgar o **peixe dourado** e ver a surpresa.

## 🛠️ Como personalizar

Abra o arquivo `index.html` num editor de texto e edite o bloco **`CONFIG`** lá no topo:

```js
const CONFIG = {
  jogador: "Fulano",       // quem vai jogar
  autora:  "Fulana",       // quem preparou a surpresa
  momentosPorPartida: 8,   // quantas perguntas pra ganhar
  momentos: [ /* suas perguntas + fotos + frases */ ],
  reserva: { /* os dados da surpresa final */ },
  fotos:  { /* ... */ }, audios: { /* ... */ }, videos: { /* ... */ }
}
```

Cada **momento** vira uma pergunta + um cartão. Escolha o tipo:

```js
// múltipla escolha
{ emoji:"🍕", pergunta:"...", opcoes:["A","B","C"], correta:0, titulo:"...", frase:"..." }
// escrever a resposta (aceita variações; ignora acentos/maiúsculas)
{ emoji:"🎬", pergunta:"...", resposta:["resposta","variação"], titulo:"...", frase:"..." }
// livre (opinião — qualquer resposta vale)
{ emoji:"💬", pergunta:"...", livre:true, titulo:"...", frase:"..." }
```

### Colocando suas fotos, músicas e vídeo

O jogo é **autocontido**: as mídias entram como **[data URI](https://developer.mozilla.org/pt-BR/docs/Web/HTTP/Basics_of_HTTP/Data_URIs) base64** dentro do próprio arquivo (assim ele funciona offline, sem pastas). Em cada momento você adiciona `foto:"data:image/jpeg;base64,...."`, e em `CONFIG.fotos/audios/videos` as demais mídias. Se deixar vazio (`""`), o jogo simplesmente não mostra aquela mídia.

> 💡 Dica: pra gerar o `data:` de uma imagem, dá pra usar qualquer conversor "image to base64" ou um scriptzinho.

## 🚀 Rodando

Não precisa de servidor nem instalação: **abra o `index.html` no navegador** (duplo clique). Pra publicar online, dá pra usar **GitHub Pages** apontando pro `index.html`.

## 🔒 Privacidade

Este repositório contém um **template com perguntas de exemplo e sem nenhuma mídia** — nada pessoal. A versão personalizada (com as fotos e lembranças reais) fica **só no computador**, fora do controle de versão (veja o `.gitignore`).

## 🧰 Tecnologia

HTML5 **`<canvas>`** puro + JavaScript, sem nenhuma dependência ou build. Renderização consciente de DPI, sons via Web Audio API e mídias embutidas em base64.

---

<p align="center">Feito com 💛 pra transformar lembranças em jogo.</p>
