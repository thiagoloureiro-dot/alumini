# Decisões

<!-- Uma entrada por decisão, mais recente no topo. Formato:

### AAAA-MM-DD — [decisão em uma linha]
- Motivo: ...
- Alternativas descartadas: ...
- Quem decidiu: [Thiago / cliente / equipe]
-->

### 2026-11-27 — Imagens de e-mail hospedadas no GitHub e servidas via jsDelivr
- Motivo: o Zoho Marketing Automation limita o HTML a 300 mil caracteres; com imagens embutidas em base64, a newsletter de novembro tinha 2,7 milhões. Os links usam o commit fixo (@hash) para não mudarem com edições futuras.
- Alternativas descartadas: Vercel (repositório não está ligado a um projeto e a conta não estava conectada); base64 inline.
- Quem decidiu: Thiago

