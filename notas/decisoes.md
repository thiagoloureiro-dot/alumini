# Decisões

<!-- Uma entrada por decisão, mais recente no topo. Formato:

### AAAA-MM-DD — [decisão em uma linha]
- Motivo: ...
- Alternativas descartadas: ...
- Quem decidiu: [Thiago / cliente / equipe]
-->

### 2026-12-01 — Imagens do e-mail Encontro de fundadores hospedadas no Zoho WorkDrive
- Motivo: pedido do Thiago. As imagens já estavam na pasta "Imagens Email Encontro Fundadores" do WorkDrive. Para cada uma foi criado um "Novo link de download" (público, nome "Email fundadores 10-12"). O endereço precisa terminar em `/download?directDownload=true`: sem o parâmetro, o WorkDrive responde 503 quando o link é carregado como imagem.
- Alternativas descartadas: jsDelivr via GitHub (@824bc4e, ainda funciona e fica como reserva); permalink do WorkDrive (exige login).
- Quem decidiu: Thiago

### 2026-12-01 — Saudação personalizada com `$[UD:FIRST_NAME|Alumni|]$`
- Motivo: o Zoho Marketing Automation da conta recusou `$[UD:FIRSTNAME]$` ("Invalid/Deleted Tags: [FIRSTNAME]"), embora seja a tag da documentação oficial. O formato que o editor do Zoho gera é `$[UD:FIRST_NAME||]$`; o valor entre os pipes (`Alumni`) é o texto usado quando o contato não tem primeiro nome. Versão final definida pelo Thiago: `$[UD:FIRST_NAME|Alumni|]$`. Na dúvida, inserir pelo botão Merge Tag do editor e copiar o código gerado.
- Alternativas descartadas: `$[FNAME|Alumni]$` (formato antigo do Zoho Campaigns), `$[UD:FIRSTNAME]$` (recusada pela conta).
- Quem decidiu: Thiago

### 2026-11-27 — Nome e degradê do v1 gravados nas fotos dos cards
- Motivo: a reescrita em tabelas (commit 239bf11) trocou o nome sobre a foto do v1 por uma tarja preta abaixo dela. O visual do v1 depende de CSS que Gmail e Outlook ignoram (position absolute, ::after, object-fit). As fotos de Medicina, Idjahure Kadiwel, Karen Franquini e Bolsa Chico Müssnich foram renderizadas com o próprio CSS do v1 (recorte de 300 px, degradê e legenda) e salvas como `*-card.jpg` (1152 px, 2x). O HTML continua em tabelas.
- Alternativas descartadas: voltar ao v1 + links (3c8df73), em que os botões somem no Gmail; rótulo de texto dentro do card (muda o visual do v1).
- Quem decidiu: Thiago

### 2026-11-27 — Imagens de e-mail hospedadas no GitHub e servidas via jsDelivr
- Motivo: o Zoho Marketing Automation limita o HTML a 300 mil caracteres; com imagens embutidas em base64, a newsletter de novembro tinha 2,7 milhões. Os links usam o commit fixo (@hash) para não mudarem com edições futuras.
- Alternativas descartadas: Vercel (repositório não está ligado a um projeto e a conta não estava conectada); base64 inline.
- Quem decidiu: Thiago

