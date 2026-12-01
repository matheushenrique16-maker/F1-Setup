# APEX · Setups F1 26

App de setups de volante para todos os GPs do F1 25 com o 2026 Season Pack: os 24 do calendário 2026 (com Madri) mais Ímola. Três abas: Corrida (seco), Chuva e Classificação. Vanilla HTML/JS, sem dependências, mobile-first para iPhone.

## Deploy no GitHub Pages

1. Suba estes arquivos na raiz: `index.html`, `manifest.json`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`.
2. Settings > Pages > Branch `main` > raiz > Save.
3. Abra a URL, toque em Compartilhar > Adicionar à Tela de Início no iPhone. Vira app.

## Fontes e método (dados de 01/12/2026)

Tudo vem do F1Laps, seção F1 26 (F1 25 com 2026 Season Pack), que liga cada setup a um tempo de volta real.

- **Corrida (seco):** Meta Setup do F1Laps, a mediana de cada ajuste entre os 100 setups mais rápidos da pista. O consenso não separa volante de controle.
- **Chuva:** Meta Setup de chuva do F1Laps. Em Bahrein, Arábia Saudita, Catar e Abu Dhabi o F1Laps não tem setups de chuva suficientes para gerar o consenso (de 3 a 7), então o app usa o setup de seco com o ajuste médio que os mais rápidos fazem na chuva nas outras 21 pistas (marcado como "estimado").
- **Classificação:** o setup exato da volta mais rápida confirmada no volante, com controle de tração desligado. Voltas com TC completo ou feitas no controle foram descartadas.
- **Arredondamento:** medianas quebradas (ex.: 92,5%) foram arredondadas para o passo do jogo. No empate, o lado mais estável: diferencial em aceleração para baixo, suspensão e barras mais macias, altura um pouco maior.

## Como editar setups

Tudo fica dentro do `index.html`, na seção marcada `DADOS` no `<script>`. Cada GP tem três listas (`race`, `wet`, `quali`) na ordem da tela do jogo:

asa diant, asa tras, dif. aceleração ativa, dif. aceleração inativa, cambagem diant, cambagem tras, convergência diant, convergência tras, suspensão diant, suspensão tras, barra diant, barra tras, altura diant, altura tras, pressão dos freios, balanceamento do freio diant, pneu DD, pneu DE, pneu TD, pneu TE.
