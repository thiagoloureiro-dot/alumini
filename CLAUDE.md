# AAA PUC-Rio (Alumni) — Contexto do repositório

## Sobre a conta
- Cliente: AAA PUC-Rio (Associação dos Antigos Alunos da PUC-Rio)
- Agência: M2BR
- Responsável: Thiago Loureiro
- Escopo: e-mail marketing e CRM
- Contato no cliente: Barbara Cristhian, Presidente Executiva (barbara.cristhian@aaa.puc-rio.br)
- Projeto em andamento: "Jornada de Empreendedorismo e Inovação"
- Objetivo atual: [preencher: ex.: inscrições na Jornada, engajamento da base de ex-alunos]

## Estrutura do repositório
- `notas/status.md`: estado atual do trabalho e últimas sessões
- `notas/decisoes.md`: decisões tomadas e o motivo de cada uma
- `notas/pendencias.md`: o que falta fazer, com prioridade
- `emails/`: [templates e peças de e-mail marketing]
- `relatorios/`: [relatórios de desempenho]
- `dados/`: [exportações de base/CRM — não versionar dados pessoais de contatos]

## Padrões
- Idioma: português do Brasil, incluindo todas as entregas para o cliente
- Texto: conciso e profissional, sem analogias
- Relatórios: HTML convertido em PDF, sem páginas decorativas ou de enchimento
- Gráficos: SVG estático inline quando bibliotecas como Chart.js não estiverem disponíveis
- Ferramentas: [preencher: plataforma de e-mail/CRM usada]
- Identidade visual: [preencher: cores, fontes e logos da AAA PUC-Rio, ou onde encontrar]

## Rotina obrigatória de cada sessão

### Ao iniciar
1. Ler `notas/status.md`, `notas/pendencias.md` e `notas/decisoes.md` antes de qualquer outra ação.
2. Resumir em 3 linhas o estado atual e confirmar com o usuário em qual pendência trabalhar.

### Durante
- Ao tomar uma decisão relevante (abordagem, ferramenta, mudança de escopo), registrar em `notas/decisoes.md`.
- Não refazer o que já consta como concluído em `notas/status.md` sem confirmar com o usuário.

### Ao encerrar (ou quando o usuário disser "fechar sessão")
1. Adicionar uma entrada no topo do histórico em `notas/status.md`, no formato definido lá.
2. Atualizar `notas/pendencias.md`: marcar o que foi concluído e incluir o que surgiu.
3. Fazer commit com a mensagem `handoff: [resumo curto da sessão]` e push.
