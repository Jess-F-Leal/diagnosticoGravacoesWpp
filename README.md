# Automação de Envio de Gravações (Google Apps Script)

Script em Google Apps Script que busca gravações recentes no Google Drive, identifica o cliente pelo nome do arquivo ou pelo evento correspondente na agenda e enfileira o link da gravação para envio via WhatsApp Web.

## Funcionalidades
- Busca vídeos recentes em pasta configurada, arquivos próprios ou títulos com identificador configurado.
- Extração e limpeza do nome do cliente, com fallback na agenda quando o arquivo tem código genérico de reunião.
- Filtro de eventos internos/bloqueios e controle para evitar envios duplicados.
- Funções auxiliares de diagnóstico, limpeza de fila pendente e reset de memória de gravações.

## Configuração
1. Crie um repositório no GitHub e adicione este script (ex.: `gravacoes.gs`) e este `README.md`.
2. No Google Apps Script, utilize em conjunto com a configuração/funções auxiliares (`CONFIG_USUARIO`, `limparTituloParaCliente` e `resolverNomeGrupoWpp`) ou adapte conforme necessário.
3. Configure um acionador de tempo para `verificarGravacoesParaWpp`.
