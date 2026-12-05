# AUDITORIA — Amostra de Efeitos SatoTech

Página: https://smsato80.github.io/amostra-efeitos/ (repo smsato80/amostra-efeitos)
Conteúdo 100% fictício de laboratório. Sem oferta comercial. noindex.

## Rodada 2 — Reconstrução anti-travamento + efeitos novos (05/12/2026)

**Motivo:** o Minoru abriu no Android dele e reportou "muito efeito travado e não funcionando". O SHA servido era idêntico ao validado na rodada 1 (`5c90ef01…`), ou seja, a falha era de EXECUÇÃO no aparelho, não de publicação. Diagnóstico estrutural confirmado no código: todos os efeitos viviam num ÚNICO `<script>` (IIFE), a rede final de 7s estava dentro do mesmo bloco (depois de muito código de setup) e a abertura só sumia via JS — um erro qualquer no navegador dele podia congelar o conjunto.

**Rota de trabalho:** rota segura autorizada pelo Minoru em 05/12/2026 13:41 JST — a pasta local está sob check de segurança; o trabalho foi feito em /tmp a partir dos bytes servidos e a publicação foi via API do GitHub (commit `2436f1b7`). A pasta local NÃO foi tocada.

**Novo SHA-256 servido = local validado:** `809898f4a9299c366ce037838658b70deee9039306c14a897d990e2c1592483e` (56.308 bytes).

### Nova arquitetura
1. **Rede de segurança externa:** script mínimo e separado no início do body, independente de tudo. Aos 2,5s e aos 6s, se o script principal não tiver sinalizado vida (`__fxAlive`), força o estado final global (classes `fx-all`/`fx2-all`/`net-done`) e remove a abertura.
2. **Sentinela final:** script independente no fim do body; aos 6,5s, se a rede interna dos reveals não tiver sido registrada (`__fxNet`), libera tudo à força.
3. **Isolamento por efeito:** o script principal virou módulos independentes, cada um dentro do seu próprio try/catch (`safe()`): progresso, abertura, feixe do hero, split, reveals, contadores, tilt, botão ímã, datilógrafo, álbum e replays. A falha de um não afeta os demais.
4. **Efeitos contínuos em CSS puro:** marquee, Ken Burns (hero e painel), pulso do botão e animações da abertura rodam por CSS; o JS só dá partidas pontuais (feixe, reveals). Sem JS, o conteúdo fica visível — nada nasce preso invisível além do instante inicial.
5. **Abertura à prova de falha:** auto-ocultação também por animação CSS (`opAutoHide`, ~3,6s, forwards), além do JS; toque, clique OU rolagem dispensam; sem JS nenhum, a abertura nem aparece.
6. **Reduced-motion = estado final** (regra global mantida e ampliada pros efeitos novos).

### Efeitos (19)
Rodada 1 (12): 01 Cascata de Entrada · 02 Revelação no Scroll · 03 Contadores Vivos · 04 Letreiro Contínuo · 05 Título Palavra por Palavra · 06 Cortina de Foto · 07 Cartão 3D Vivo · 08 Zoom Lento · 09 Feixe de Luz · 10 Barra de Progresso · 11 Botão Pulsante · 12 Abertura de Cinema.
Rodada 2 (7 novos, da CAIXA-DE-EFEITOS.md): 13 Botão Ímã (D2) · 14 Datilógrafo (B5) · 15 Texto em Curva (B4) · 16 Mosaico (A5) · 17 Arco (A6) · 18 Vidro sobre Foto (C4) · 19 Álbum Vivo (C2, com lightbox).
**Fora desta leva:** Filme Guiado (A2) — exige cena real em vídeo/frames do negócio de cada cliente (pré-carga de ~2–5 MB) e a página de laboratório usa conteúdo fictício em CSS puro, sem mídia externa; entra quando houver uma cena de cliente pra demonstrar. Registrado por decisão de escopo, não por falha.

### Validação ampliada (chrome-headless-shell 156 + CDP, sobre os bytes SERVIDOS — SHA conferido por curl; a suíte interativa roda sobre cópia byte a byte do servido porque o Chrome da VM não atravessa o proxy do ambiente até o github.io, limitação conhecida)
- **(a) Salto = 0 presos:** repouso e salto instantâneo pro fim da página, em 1280/390/360: 54 elementos `data-fx`, 0 presos no total e 0 na tela; cortina (1) liberada; palavras do split (7) liberadas; cascata (4) liberada. Contadores terminam exatamente em 128 / 4,9 / 19 (na leitura feita durante o salto aparecem em contagem, o que é o comportamento correto).
- **(b) Falha parcial:** erro injetado na primeira linha do script principal → o script morre (`__fxAlive` falso), a rede externa remove a abertura e força o estado final: 0 presos, contadores no valor final do HTML, título do split em texto puro visível. Página íntegra.
- **(c) Sem o script principal:** removido o bloco inteiro (ficam rede externa + sentinela): página completa e legível, 0 presos, abertura removida, contadores no valor final.
- **(d) Emulação Android intermediário:** UA Chrome/Android 13 (Pixel 7), toque, DPR 2,5, 390px, reduced-motion DESLIGADO (confirmado `reduce:false`): 0 presos, overflow 0, abertura oculta, contadores exatos.
- **(e) Conferências finais:** SHA servido = local (`809898f4…`); overflow horizontal zero (scrollWidth − innerWidth ≤ 0 nas 3 larguras); cabeçalho fixo opaco medido `rgb(15, 17, 21)` e `elementFromPoint` na faixa do cabeçalho retorna elemento do próprio cabeçalho.
- **Interações novas testadas:** datilógrafo digitou a frase completa ao entrar na tela ("Sites que vendem por você"); lightbox do Álbum Vivo abriu com o título certo e fechou pelo botão.

### NÃO VERIFICADO (declarado)
- Tilt 3D e Botão Ímã com mouse físico: validados por código, estilos computados e handlers; o headless não tem ponteiro fino real. No toque, o Ímã é inerte por desenho e o tilt responde com brilho (validado por pointer events na rodada 1).
- Google Fonts no QA local: o proxy da VM bloqueia o carregamento no Chrome headless (as capturas locais usam a fonte substituta do sistema); na internet aberta carrega Montserrat/Inter normalmente.
- Abertura em navegador real de celular: coberta por CSS auto-hide + 3 caminhos de dispensa + redes; o teste físico final é o do Minoru no aparelho dele.
