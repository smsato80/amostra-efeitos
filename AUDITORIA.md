# AUDITORIA — Laboratório de Efeitos SatoTech (05/12/2026)

Página-vitrine interativa pra o Minoru experimentar, um por um, os 12 efeitos do repertório atual (todos já provados nas amostras Sato Advocacia e Marley; nenhum efeito novo inventado nesta rodada).

## Efeitos demonstrados
1. Cascata de Entrada (hero + demo com replay)
2. Revelação no Scroll (data-fx endurecido)
3. Contadores Vivos (terminam exatamente no texto final; replay)
4. Letreiro Contínuo (marquee, pausa no hover)
5. Título Palavra por Palavra (split reveal com máscara; replay)
6. Cortina de Foto (clip-path wipe; replay)
7. Cartão 3D Vivo (tilt + brilho que segue o ponteiro; no toque, brilho segue o dedo e acende no toque)
8. Zoom Lento (Ken Burns no hero e em painel próprio)
9. Feixe de Luz (hero + painel com disparo manual)
10. Barra de Progresso (ativa na página toda + mini comparativa na seção)
11. Botão Pulsante (pulso + brilho que atravessa no hover/toque)
12. Abertura de Cinema (overlay com marca, skip por toque, 1x por sessão, botão de rever)

## Validação (chrome-headless-shell + puppeteer-core, sobre os bytes locais idênticos aos publicados)
- Cabeçalho fixo: fundo medido rgb(15,17,21) = #0F1115 OPACO nas 3 larguras; elementFromPoint na faixa do cabeçalho retorna só elemento do cabeçalho.
- Contraste dos 12 títulos de seção × fundo: 17,21:1 a 18,9:1 (medidos).
- Teste do salto (scroll instantâneo pro fim): 0 elementos presos (reveals, palavras do split, cortina) em desktop, 390px e 360px — já no salto e também após a rede final de 7s.
- Overflow horizontal: zero nas 3 larguras (scrollWidth = innerWidth).
- Contadores: terminam exatamente em 128 / 4,9 / 12 (texto final conferido).
- Sem JS: abertura com display:none, os 12 títulos visíveis com opacidade 1, centro da tela não bloqueado.
- Reduced-motion: abertura oculta, 0 elementos escondidos, estado final imediato.
- Console: único erro = ERR_TUNNEL_CONNECTION_FAILED do Google Fonts (proxy da VM bloqueia; limitação conhecida, na internet aberta carrega normal).
- Capturas olhadas: topo, meio (seções 5–6) e fim (seção 12 + rodapé) em 390px; arquivos auditoria-*.png nesta pasta.

## Publicação
- Repo: smsato80/amostra-efeitos; URL: https://smsato80.github.io/amostra-efeitos/
- SHA-256 do index.html local = servido na URL pública: `5c90ef016b007ed7f5b63a627d3cb85f16783c2b26e9a78bd6e8dde0139da61d` (conferido por curl após o build do Pages).
- Re-render independente dos bytes servidos (390px): 0 presos no teste do salto, overflow 0, contadores exatos, cabeçalho opaco.

## NÃO VERIFICADO
- Tilt 3D com mouse físico (validado por código e estilos computados no headless; o brilho por ponteiro e o equivalente de toque estão implementados e o brilho responde a pointerdown/move).
- Google Fonts no QA local (proxy da VM); na internet aberta, carrega Montserrat/Inter.
