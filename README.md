# APEX · Setups F1 26

App de setups de pista seca para todos os 24 GPs do F1 25: 2026 Season Pack (pos atualizacao de handling). Duas abas: Corrida e Classificacao. Vanilla HTML/JS, sem dependencias, mobile-first para iPhone.

## Deploy no GitHub Pages

1. Crie um repositorio novo (ex: `Apex`).
2. Suba estes arquivos na raiz: `index.html`, `manifest.json`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`.
3. Settings > Pages > Branch `main` > raiz > Save.
4. Abra a URL, toque em Compartilhar > Adicionar a Tela de Inicio no iPhone. Vira app.

## Como editar setups

Tudo fica dentro do `index.html`, na secao marcada `DADOS` no `<script>`. Cada GP e um objeto com `race` e `quali`. Campos:

| Campo | Significado |
|---|---|
| fw / rw | Asa dianteira / traseira |
| doff | Diferencial (aceleracao inativa) % |
| sf / sr | Suspensao dianteira / traseira |
| af / ar | Barra estabilizadora dianteira / traseira |
| hf / hr | Altura dianteira / traseira |
| bb | Balanceamento do freio dianteiro % |
| pf / pr | Pressao dos pneus dianteira / traseira (psi) |

Constantes iguais em todas as pistas ficam em `K` (diferencial ativo 80%, cambagem -3.50/-2.00, convergencia 0.00/0.10, pressao de freio 100%).

## Fontes e metodo

- Austria e Monza: setups oficiais gratuitos do SimRacingSetup (pos update de handling do Season Pack), valores exatos verificados.
- Madri: direcao de setup do guia SRS (sustentacao media, vies de freio levemente dianteiro), valores calibrados no template.
- Demais pistas: mesmo template SRS verificado, variando asas, diferencial inativo, vies de freio e pressoes conforme o perfil de cada circuito.
- Classificacao: derivada da corrida (asa dianteira +2, diferencial inativo -5, piso 30). Mais rotacao numa volta, menos estabilidade no longo prazo.
- Base feita no volante. No controle, se a traseira ficar nervosa, suba a asa traseira em 2 pontos antes de mexer em qualquer outra coisa.
