# AGENTS.md — HORDA 404 (refino)

Retomada em 2026-12-27 a pedido do Alisson ("esse joguinho era bom, só
faltava um refino"). Base: `HORDA-404.html` final do top-down (arquivo único
offline, ~13 MB, assets embutidos), restaurado da limpeza de 2026-12-22.
Cópia de trabalho aqui; entregas vão para `D:\HORDA-404-REFINO` no PC dele.
O original restaurado em `D:\HORDA-404` é backup intocado — nunca editar
por cima dele.

For any game-development task, load the `router` skill first and follow the
skill it points to. Skills em `.agents/skills/` (recorte do
awesome-gamedev-agent-skills + gsap-skills já instalados no NEON PROTOCOL):
`game-feel`, `roguelike`, `game-ui-ux`, `game-visuals`, `audio-design`,
`performance-optimization`, `save-systems`, `web-game-playtest`,
`physics-tuning`, `camera-systems`, `input-systems`, workflows
`game-loop`/`prototype-fast`/`game-docs` e `gsap-*`. São referência para
agentes, não dependência do jogo — o HTML continua único e offline.

## Anti over-engineering (regra central, pedido dele)

- **Não criar abstração para problema que o jogo ainda não tem.** Sistema
  mais abstrato ou complexo só pode ser implementado se estiver
  explicitamente mapeado para uma fase futura, com gatilho objetivo.
  Sem mapeamento + gatilho atingido = não implementar.
- Interpretar o pedido pela **experiência** que ele propôs, não pelo sistema
  literalmente descrito. Especificação ditada como regra é travada e literal.
- **Não inferir se uma mecânica é positiva ou negativa por si só.** Em
  dúvida, pesquisar precedentes da temática **mecânica** (horde survival /
  bullet heaven: Vampire Survivors, Brotato, Halls of Torment, Soulstone
  Survivors) antes de decidir, e citar o precedente na entrega.
- Refino é parte da entrega: funcionar não basta — juice, animação, som,
  cenário e UI com referência de verdade, nunca entregar cru seguindo a
  receita. Biblioteca nova: fonte, custo, licença e o que substitui, antes
  de instalar. Se o código atual resolve, não instalar.
- **BOBOX** é o código pra começar a construir; antes dele, só conversa e
  perguntas uma de cada vez. "Hora da verificação" = o que ele achou bom,
  item por item, sem recriar até novo BOBOX.

## O jogo como ele parou (não reabrir sem ele pedir)

- Top-down cyberpunk isométrico pixel art, mapa infinito limpo aprovado,
  câmera Média travada sem opção no menu.
- Clique direito anda (sem WASD), ataque automático, dash no Espaço,
  pause só no Esc. Prédio sólido bloqueia movimento e tiro (sniper é a
  exceção) e fica translúcido com alguém atrás.
- Sem personagens, só o tipo de arma (Dual Pistola/Sniper/Shotgun, árvore
  de 36 talentos). Fases em loop de 6 min + boss, 6 mutadores, bosses de
  mutador + MAMA-CORE, ciberpsicose em 3 estágios, loja permanente com
  reset 100%, chips de level-up só de atributos, sinergia só por carta
  INFECTADA (15%).
- Assets e execução aprovados por ele; sprites das folhas antigas dele
  foram rejeitados e removidos — não reutilizar. Áudio padrão: música 20%,
  efeitos 50%, narrador 20%.
- Balanceamento entregue foi por simulação, sem veredito jogando — tratar
  como proposta, não como travado.

## Entrega e prova

- Arquivo único de dois cliques, offline, na pasta `D:\HORDA-404-REFINO`.
- Abrir e jogar de verdade antes de entregar (menu → partida → level-up →
  boss → vitória/derrota → save), com clique real nos botões/cartas.
- Entrega diz o que mudou, o que foi testado de verdade e o que ficou sem
  prova. Correção publicada não é problema resolvido até o reteste dele.
