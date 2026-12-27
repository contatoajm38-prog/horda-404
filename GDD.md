# Jogo Cyberpunk de Hordas — Design (aguardando aprovação do Alisson)

Data: 2026-12-15. Jogo novo, do zero, sem reutilizar nada do Arena das Lendas.
Formato: HTML único, abre com dois cliques. Músicas via Suno na aba do Chrome do Alisson.

## Conceito (pedido do Alisson)
- Sobrevivência de hordas, estilo cyberpunk, visão isométrica pixel art.
- Movimento clicando no mapa, tipo LoL (sem WASD). Tecla Q para atirar.
- XP direto ao derrotar inimigos (sem orbes no chão).
- Horda de 6 minutos; depois aparece um BOSS com 4 minutos para derrotar.
  Quando o boss aparece, param de nascer inimigos novos até ele cair.
  O boss tem um set de skills próprio.
- Primeiro mapa: rua (street) cyberpunk, com caixas de lixo destrutíveis
  que têm chance de dropar ajuda: cura (% de vida), imã (barreira que impede
  inimigos melee de chegar perto por um tempo) e bomba (explode derrotando
  os inimigos mais fracos).

## Personagens (3)
1. Homem de dual pistola — rápido, cadência alta, crítico. Upgrade exemplo: ricochete.
2. Garota de fuzil — alcance longo, dano preciso. Upgrade exemplo: modo semiautomático
   (depois rajada/automático nos níveis altos).
3. Gordão de shotgun — alto dano em leque, só 2 tiros e recarrega.
   Upgrade exemplo: aumentar para 3 tiros antes de recarregar.

## Upgrades = chips
- Chips de status: só raridade normal (+dano, +vida, +velocidade, +cadência,
  +crítico, +armadura, +regen, +XP).
- Chips de aprimoramento de arma: 3 raridades — normal, épico, lendário —
  com efeito cada vez mais forte (ex.: ricochete 1x / 2x / 3x + dano no ricochete).
- Level up pausa o jogo e oferece escolha de 1 entre 3 chips.

## Propostas para aprovação (Muse)
- Controles: clique direito para andar (igual LoL), Q dispara na direção do mouse;
  segurar Q atira continuamente na cadência da arma.
- Nomes sugeridos: Vex (dual pistola), Nyra (fuzil), Bruto (shotgun).
- Inimigos: melee de rua, corredor rápido, atirador, explosivo, mech tanque e elites.
- Boss sem invocar adds (respeita a regra de parar os spawns): investida com
  telegraph no chão, chuva de mísseis em áreas marcadas, varredura de laser,
  escudo temporário e fúria com pouca vida.
- Se o tempo do boss acabar: derrota. Se derrotar: vitória da run (10 min no total),
  com opção de continuar em horda infinita mais difícil.
- Chance de raridade dos chips de arma: 70% normal / 25% épico / 5% lendário.
- Músicas Suno: menu synthwave, horda intensa, boss pesada; loop ajustado com ffmpeg.
- Render: canvas isométrico em baixa resolução ampliado sem borrar (pixel art nítido),
  câmera seguindo o personagem, mapa maior que a tela, chuva neon e poças refletindo.

## Produção multi-IA (pedido do Alisson, 2026-12-15)
Usar todo recurso disponível, cada IA no seu potencial:
- Muse: diretor, integração final do HTML, playtest jogando e correção de erros.
- Claude: narrativa, textos do menu, falas do locutor e descrição dos chips.
- GPT: arquitetura da engine e dos sistemas (hordas, chips, boss, drops).
- Gemini: direção visual pixel art, sprites dos 3 personagens/inimigos/boss e mapa street.
- DeepSeek: balanceamento (dano, vida, XP, curva da horda de 6 min e do boss de 4 min).
- Qwen: revisão crítica de UX, dificuldade e bugs prováveis.
- Suno (na aba do Chrome do Alisson): 3 trilhas instrumentais em loop — menu, horda e boss.
- ElevenLabs: narração da intro e voz do locutor nos eventos (início da horda, boss, vitória, derrota).
- HyperFrames: entrada cinematográfica do jogo e aviso animado de boss.
- Remotion: menu principal animado, seleção de personagem e tela de vitória/derrota.
- ffmpeg: loop e compressão das músicas, compressão dos vídeos de intro/menu para embutir no HTML.

## Pendente de decisão do Alisson
- Clique direito para andar está certo, ou prefere clique esquerdo?
- Segurar Q para atirar sem parar, ou apertar a cada tiro?
- Depois do boss: vitória e fim, ou continua horda infinita?
- Nomes dos personagens aprovados?

---

## Estado atual — HORDA 404 v7 (2026-12-15, aguardando veredito do Alisson)

O texto acima é o design original aprovado; o que segue substitui o que mudou
nas iterações v1–v7. Entrega: `HORDA-404.html` (arquivo único offline),
backups `HORDA-404-v1/v2/v3/v4/v6.html` ao lado (v5 foi rejeitada e revertida).

- Nome/personagens/boss (Claude): HORDA 404 — Kai "Duplo" Mori (dual pistola,
  ricochete), Nova Vega (fuzil), Bucho (shotgun 2 tiros + recarga); boss MAMA-CORE.
- Controles finais: clique direito anda (tipo LoL); **ataque automático** no
  inimigo mais próximo dentro do alcance (sem atirar no Q); andando atira a
  88% da velocidade. Q só alterna o modo do fuzil da Nova.
- Nova: **TAP** (62 dano, 1,1 tiro/s, alcance 756, perfura — 100% no 1º alvo,
  50% nos seguintes) ⇄ **RAJADA** (11 dano, 6 tiros/s, alcance 644, 30 disparos
  e recarga automática de 1,6s). Chips dela adaptados aos dois modos.
- Mapa: cidade cyberpunk **infinita** e limpa (quarteirões por hash, sem borda),
  prédios sólidos com deslize/contorno, spawn em anel fora da tela com viés à
  frente de quem corre. **Sem caixas de lixo/drops** (removidos na v3 a pedido
  dele; cura só por regen/chips).
- Câmera: ângulo mais alto (~37°), zoom **travado no Médio** (v7), sem opção
  no menu/pause; trava de só adquirir alvo visível (perfuração continua).
  Prédios altos só na altura (118–240, footprint igual), translúcidos quando
  o jogador passa atrás.
- Áudio: 3 trilhas Suno (menu/horda/boss) com crossfade no loop e entre
  estados; 6 falas ElevenLabs (chip cortada pra 2,02s — a gravação repetia
  a frase). Intro HyperFrames + menu Remotion embutidos.
- Playtest v7: 48/48, zero erros. Não registrar em PROJETOS PRONTOS até o
  Alisson aprovar a versão final.
- Propostas registradas e **não aprovadas** (não implementar sem ele pedir):
  lifesteal/micro-cura por abates, zoom adaptativo, dash com i-frames, zona
  que encolhe, drops voltando pelos inimigos, falas do Claude regravadas
  (~600 créditos ElevenLabs).
