# NexaDesk — Central de suporte

Aplicação web acadêmica para gerenciamento de chamados técnicos.

## Tecnologias
- Node.js 22 ou superior
- Express 4
- HTML, CSS e JavaScript no frontend
- Persistência em arquivo JSON (`data/chamados.json`)

## Executar localmente
```bash
npm install
npm start
```
Acesse `http://localhost:3000`. O servidor usa `PORT` (padrão 3000) e `DATA_FILE` (padrão `data/chamados.json`).

## API
- `GET /api/health` — verificação de saúde
- `GET /api/chamados` — listar chamados
- `POST /api/chamados` — cadastrar chamado (título, descrição e prioridade: Baixa, Média ou Alta)
- `PATCH /api/chamados/:id` — atualizar status (Aberto, Em atendimento ou Resolvido)
- `DELETE /api/chamados/:id` — excluir chamado

## Publicação no Render com armazenamento persistente
O arquivo `render.yaml` configura um serviço Node e um disco persistente montado em `/var/data`. No painel do Render, crie um Blueprint a partir deste repositório e confirme os recursos/custos exibidos antes de provisionar. O plano precisa oferecer Persistent Disk; o plano gratuito não preserva arquivos gravados no disco local entre reinícios/deploys.

A variável `DATA_FILE=/var/data/chamados.json` grava os chamados no volume. O disco persistente deve permanecer anexado ao serviço durante novas publicações. Faça backup periódico do arquivo de dados.

## Validação após deploy
1. Abra `/api/health` e confirme `{"status":"ok"}`.
2. Cadastre três chamados com prioridades diferentes.
3. Altere status, exclua um chamado e confira os indicadores.
4. Atualize a página e confirme que os dados restantes continuam listados.
5. Faça novo deploy e repita a consulta para verificar a persistência do volume.

## Limitações e segurança
Este é um projeto didático sem autenticação, autorização, proteção contra abuso ou trilha de auditoria. Não insira dados pessoais ou informações reais de clientes. Para uso real, implemente controles de acesso, validação reforçada, logs, backups e monitoramento.
