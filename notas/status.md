# Status — AAA PUC-Rio (Alumni)

## Estado atual
Repositório criado para centralizar o trabalho da conta. Projeto ativo: "Jornada de Empreendedorismo e Inovação". Newsletter Radar Alumni de novembro/2026 ("Toda doação importa") com HTML final em `emails/2026-11-radar-alumni/newsletter.html`, aguardando teste no Zoho. E-mail "Encontro de fundadores 10/12" (grupo Inovação e Empreendedorismo) com HTML final em `emails/2026-12-encontro-fundadores/email.html`, aguardando teste no Zoho.

## Histórico de sessões

### 2026-12-17 — E-mail pós-encontro "Não foi ao encontro"
- Feito: mesmos ajustes dos e-mails 1 e 2 (topo e logos pelos links do WorkDrive, saudação `$[UD:FIRST_NAME|fundador(a)|]$`). A campanha "Encontro de fundadores - Não foi ao encontro" (rascunho) tinha uma cópia do conteúdo do e-mail 1; substituída pelo código novo e salva. Prévia conferida: 4 imagens no CDN do Zoho, tag correta, texto do e-mail 3.
- Arquivos alterados: emails/2026-12-pos-encontro/email3-nao-foi.html, notas/
- Próximo passo: definir destinatários (PARA vazio) e disparar e-mail de teste.

### 2026-12-17 — E-mail pós-encontro "Foi ao encontro e não respondeu"
- Feito: mesmos ajustes do e-mail "Compareceu e respondeu": topo com o link do WorkDrive de topo_grupo_inovacao.jpg (o mesmo do e-mail anterior), logos do rodapé (base64) trocados pelos links do WorkDrive já existentes, saudação `$[FNAME|fundador(a)]$` → `$[UD:FIRST_NAME|fundador(a)|]$`. Conteúdo colado e salvo na campanha "Encontro de fundadores - Foi ao encontro e não respondeu" (rascunho); prévia salva com as 4 imagens no CDN do Zoho e a tag correta.
- Arquivos alterados: emails/2026-12-pos-encontro/email2-foi-nao-respondeu.html, notas/
- Próximo passo: definir destinatários (PARA está vazio) e disparar e-mail de teste.

### 2026-12-17 — E-mail pós-encontro "Compareceu e respondeu"
- Feito: nova imagem de topo (topo_grupo_inovacao.jpg, 1920x1080) enviada à pasta "Imagens Email Encontro Fundadores" do WorkDrive com link público de download; HTML com o topo trocado para esse link, logos do rodapé (base64, que o Zoho descartava ao salvar) trocados pelos links do WorkDrive já existentes, saudação `$[FNAME|fundador(a)]$` → `$[UD:FIRST_NAME|fundador(a)|]$`. Conteúdo colado e salvo na campanha "Encontro de fundadores - Compareceu e respondeu" (rascunho) no Marketing Automation; ao salvar, o Zoho copia as imagens para o CDN próprio (stratus.campaign-image.com).
- Arquivos alterados: emails/2026-12-pos-encontro/email1-compareceu-respondeu.html, notas/
- Próximo passo: e-mail de teste e revisão do público (hoje o PARA está como Contact Email = thiago.loureiro@m2brnet.com).

### 2026-12-09 — E-mail "É amanhã" (lembrete do encontro de fundadores 10/12)
- Feito: HTML recebido com as 4 imagens em base64 (topo + 3 logos, idênticas às do e-mail de 01/12). Trocadas pelos mesmos links públicos do WorkDrive (`?directDownload=true`), conferidos no navegador antes da troca. Resto do código mantido exatamente como recebido.
- Arquivos alterados: emails/2026-12-encontro-fundadores/email-e-amanha.html, notas/
- Ajuste mobile (após print do Gmail no Android): horários 10h/18h ficam lado a lado em vez de empilhar; botão do Meet em tabela, centralizado no desktop e em largura total no celular; título e "10.12" menores no celular (antes vazavam 5 px a 375 px); logos com largura fixa e menores no celular. Desktop sem mudança visível.
- Ajuste modo escuro (print do Gmail no iPhone: vinho virou rosa, texto branco virou escuro): fundos vinho com imagem de 8 px (`fundo-vinho.png`, jsDelivr @ed8b9b0), que o Gmail não inverte; textos brancos/creme sobre vinho com o truque de `mix-blend-mode` (`u + .body .gb-s/.gb-d`, `<body class="body">`); meta `color-scheme: light only` para Apple Mail. Textos dourados ficaram sem o truque (com ele viram azulados); no Gmail escuro aparecem num dourado mais escuro. Larguras inline nos horários e na coluna dos círculos (Gmail iOS ignorou os atributos). Testado só em simulação; precisa de teste real no Gmail iOS.
- Pontos sinalizados ao Thiago, sem alteração: pré-header oculto de volta no código; links de descadastro em `{{Link_Desinscrever}}`/`{{Link_Preferencias}}`, que não são tags do Zoho (antes eram `$[LI:UNSUBSCRIBE]$`/`$[LI:SUB_PREF]$`); logos sem largura fixa (corrigido no ajuste mobile).

### 2026-12-04 — Radar Alumni repique (04/12): imagens hospedadas
- Feito: HTML do repique recebido com 7 imagens em base64 (2,7 mi de caracteres). Imagens extraídas na ordem do código, as maiores reduzidas a 1200 px de largura, hospedadas no repositório e servidas via jsDelivr @fc79616. Texto e estrutura do HTML mantidos exatamente como recebidos (12,6 mil caracteres).
- Arquivos alterados: emails/2026-12-radar-alumni-repique/ (HTML + 7 .jpg), notas/
- Atualização: no Zoho os botões ficaram brancos (mesmo problema de novembro: `var(--maroon)` apagado). O HTML foi refeito sobre a versão em tabelas de novembro, trocando só o 2º parágrafo da abertura ("Fortalecer a cultura de doação é um movimento contínuo.", negrito 17 px). Demais textos e links conferidos por diff: idênticos ao enviado. Fotos dos cards usam os `*-card.jpg` de novembro (legendas gravadas na imagem).
- Próximo passo: colar o novo HTML no Zoho e disparar teste (Gmail e Outlook).

### 2026-12-01 — E-mail Encontro de fundadores 10/12
- Feito: HTML recebido convertido para e-mail (tabelas com cellpadding/cellspacing, bgcolor, fonte inline em cada texto, botão em tabela, círculos e divisórias sem `div`, wrapper MSO de 700 px, correção de overflow no mobile). Saudação trocada para `$[UD:FIRST_NAME|Alumni|]$`. Imagens servidas por links de download públicos do Zoho WorkDrive (`?directDownload=true`); cópias no repositório via jsDelivr @824bc4e ficam como reserva.
- Arquivos alterados: emails/2026-12-encontro-fundadores/ (email.html + 4 imagens), notas/
- Próximo passo: colar o HTML no Zoho e disparar teste (Gmail e Outlook), conferindo se a saudação puxa o primeiro nome.

### 2026-11-27 — Radar Alumni nov/2026: visual do v1 e textos finais
- Feito: a versão em tabelas tinha trocado o nome sobre a foto do v1 por uma tarja preta. As quatro fotos com legenda foram renderizadas com o CSS do v1 (recorte, degradê e nome) e salvas como `*-card.jpg`, servidas via jsDelivr @48944a2. Aplicados os textos revisados enviados pelo Thiago (abertura, Medicina, Idjahure, Karen, Rede Brasileira, botão "Apoie os projetos") e o link do botão "Fazer meu cadastro".
- Arquivos alterados: emails/2026-11-radar-alumni/ (newsletter.html + 4 *-card.jpg), notas/
- Próximo passo: colar o HTML no Zoho e disparar teste (Gmail e Outlook).
<!-- Entrada mais recente no topo. Formato:

### AAAA-MM-DD — [tema da sessão]
- Feito: ...
- Arquivos alterados: ...
- Próximo passo: ...
-->

### 2026-11-27 — Newsletter Radar Alumni nov/2026 no Zoho
- Feito: HTML original (2,7 mi de caracteres, 7 imagens em base64) excedia o limite de 300 mil do Zoho. Imagens extraídas, redimensionadas (máx. 1200 px) e hospedadas no repositório, servidas via jsDelivr com commit fixo (@9cf90f1). Teste no Gmail mostrou botões invisíveis: o Zoho apagou `background:var(--maroon)` ao inlinar o CSS. HTML reescrito em tabelas, estilos inline e cores hex; barra "Assunto/Pré-header" de rascunho removida.
- Arquivos alterados: emails/2026-11-radar-alumni/ (newsletter.html + 7 .jpg), notas/decisoes.md
- Próximo passo: colar o novo HTML no Zoho, disparar novo teste (Gmail e Outlook) e definir o link do botão "Fazer meu cadastro" (hoje `#`).

### 2026-11-04 — Criação do repositório
- Feito: estrutura de handoff criada (CLAUDE.md e notas/)
- Próximo passo: preencher objetivo, ferramentas e identidade visual no CLAUDE.md e listar as pendências da Jornada
