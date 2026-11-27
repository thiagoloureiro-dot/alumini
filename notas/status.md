# Status — AAA PUC-Rio (Alumni)

## Estado atual
Repositório criado para centralizar o trabalho da conta. Projeto ativo: "Jornada de Empreendedorismo e Inovação". Newsletter Radar Alumni de novembro/2026 ("Toda doação importa") com HTML corrigido em `emails/2026-11-radar-alumni/newsletter.html`, aguardando novo teste no Zoho Marketing Automation.

## Histórico de sessões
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
