# 🎬 Video Deduplicator

> Encontre e remova vídeos duplicados da biblioteca do Fotos no macOS — e recupere seu espaço no iCloud.

**[Read in English 🇺🇸](README.md)**

![Platform](https://img.shields.io/badge/plataforma-macOS%2012%2B-blue)
![Architecture](https://img.shields.io/badge/arquitetura-somente%20Apple%20Silicon-orange)
![Version](https://img.shields.io/badge/vers%C3%A3o-1.0-green)
![License](https://img.shields.io/badge/licen%C3%A7a-MIT-lightgrey)

O Video Deduplicator varre sua biblioteca do Fotos, encontra **duplicatas exatas** (hash de conteúdo + fingerprint do Fotos) e **vídeos similares** (análise perceptual de frames — resoluções diferentes, reencodes, cópias cortadas) e ajuda você a revisar e removê-los. Como a biblioteca sincroniza com o iCloud Photos, apagar no Mac libera espaço em todos os dispositivos.

## ✨ Recursos

- **Dois motores de detecção** — duplicatas exatas via hash de conteúdo e fingerprint da Apple; similares via hash perceptual de frames amostrados
- **Pré-seleção inteligente** — a cópia de melhor qualidade de cada grupo é mantida automaticamente; você revisa tudo antes de qualquer coisa acontecer
- **Janela nativa** — UI moderna com modo claro/escuro automático, miniaturas, reprodução no app, estatísticas ao vivo
- **Cache de assinaturas** — a segunda varredura é muito mais rápida
- **Seguro por projeto** — o app nunca apaga nada sozinho; apenas monta um álbum de revisão no Fotos

## 🔒 Garantia de somente-leitura

**O app nunca modifica sua biblioteca, seus arquivos, seus metadados ou suas datas. A ordem cronológica é sempre preservada.**

| O quê | Como está protegido |
|---|---|
| Banco de dados do Fotos | Aberto somente-leitura via [osxphotos](https://github.com/RhetTbull/osxphotos) — nenhuma escrita, nunca |
| Arquivos de vídeo | Abertos apenas em modo de leitura binária; usados exclusivamente como *input* do ffmpeg |
| Datas de captura / cronologia | Ficam no banco do Fotos, no qual o app jamais escreve |
| Saída do app | Miniaturas e assinaturas vão para `~/.video_dupes_cache`, logs para `~/Library/Application Support/VideoDeduplicator` — sempre fora da biblioteca |
| Integração com o Fotos | Apenas cria um álbum e adiciona itens — pertencer a um álbum não altera metadado algum |
| Exclusão | Nunca programática. Você apaga manualmente dentro do Fotos, por design |

## 📦 Instalação

1. Baixe a versão mais recente e descompacte
2. Arraste **Video Deduplicator.app** para **Aplicativos**
3. 1ª abertura: **botão direito → Abrir → Abrir** (o app não é notarizado — o Gatekeeper pergunta só uma vez)
4. Na 1ª execução o app instala seus componentes automaticamente (~2 min, precisa de internet) e abre em seguida

**Requisitos:** macOS 12+, Apple Silicon (M1 ou superior), Ferramentas de Linha de Comando da Apple (o app oferece a instalação se faltarem).

## 🚀 Uso

1. Clique em **Varrer biblioteca**
2. Revise os grupos — a melhor cópia de cada grupo já vem mantida e o resto pré-marcado; clique em qualquer vídeo para inverter
3. Clique em **Enviar p/ álbum no Fotos** — os marcados vão para o álbum **"🗑 Duplicatas para apagar"**
4. No Fotos: abra o álbum → **⌘A** → **⌘⌫** → esvazie **Apagados Recentemente** para liberar o iCloud na hora

> A Apple não permite que nenhum app de terceiros apague itens do Fotos diretamente. O passo final é sempre seu — essa é a sua rede de segurança.

## 💡 Dicas

- **"Otimizar Armazenamento" ligado?** Vídeos que estão só no iCloud são comparados por fingerprint/metadados; a análise de similaridade exige o original local. Para varredura completa, ative temporariamente Fotos → Ajustes → *Baixar Originais para este Mac*.
- Rode antes o detector nativo do Fotos (Fotos → Utilitários → Duplicatas) — este app pega o que ele deixa passar.

## 🛠 Como funciona

1. **Metadados** — enumera todos os vídeos via osxphotos
2. **Duplicatas exatas** — agrupa por fingerprint do Fotos e por MD5 do início + fim do arquivo + tamanho
3. **Similaridade** — extrai 5 frames por vídeo (ffmpeg), calcula hashes perceptuais (pHash) e agrupa vídeos com distância média de Hamming ≤ 12 e razão de duração ≥ 85%
4. **Interface** — servidor Flask local renderizado em janela nativa WKWebView

## Considere apoiar
[via Paypal](https://www.paypal.com/paypalme/gustavosaez) ou [via Stripe](https://donate.stripe.com/bIYg0B4JL5xI0Vy4gl)

## 📄 Licença

MIT — © 2026 Gustavo Saez
