# Agente de IA integrado ao WhatsApp (n8n + WAHA)

Projeto que conecta um agente de IA (Google Gemini) ao WhatsApp, usando n8n para orquestrar o fluxo e WAHA como ponte de comunicação com o WhatsApp. Tudo rodando localmente via Docker, sem custo de API paga para hospedagem.

Segui um tutorial em vídeo como base e adaptei/testei cada etapa no meu próprio ambiente.

## Stack usada

- **Docker + Docker Compose** — sobe todos os containers de uma vez
- **n8n** — orquestra o fluxo (recebe mensagem, chama o agente de IA, responde)
- **WAHA** — API que conecta a uma sessão real do WhatsApp
- **Redis** — guarda a memória de conversa do agente
- **Postgres** — banco de dados do n8n

## Como funciona o fluxo

```
Webhook (recebe mensagem do WhatsApp via WAHA)
  → Set (extrai campos relevantes: chatId, mensagem, remetente, etc.)
  → Switch (segue só se o evento for do tipo "message")
  → AI Agent (Google Gemini + memória via Redis)
  → WAHA (envia a resposta gerada de volta pro WhatsApp)
```

## Pré-requisitos

- Docker Desktop instalado
- Uma chave de API gratuita do [Google AI Studio](https://aistudio.google.com/app/apikey) (Gemini)
- Um segundo número de WhatsApp para testar o envio de mensagens (não funciona testando com o mesmo número da sessão conectada)

## Como rodar

1. Clone este repositório
2. Rode `docker-compose up -d` na pasta do projeto
3. Acesse o WAHA (porta 3000) e conecte sua sessão do WhatsApp escaneando o QR Code
4. Acesse o n8n (porta 5678), crie sua conta e instale o community node `n8n-nodes-waha`
5. Importe o `workflow.json` deste repositório
6. Configure suas próprias credenciais (Gemini API key, conexão do Redis) diretamente no n8n — **nenhuma chave vem incluída no repositório**
7. Configure o webhook do WAHA apontando para a URL gerada pelo node de Webhook do n8n

## Aviso de segurança

Este repositório **não contém nenhuma chave de API**. Todas as credenciais precisam ser configuradas manualmente por quem for rodar o projeto, direto no painel do n8n.

O `docker-compose.yml` usa senhas padrão (`default`) para Redis e Postgres, pensadas apenas para rodar localmente na sua própria máquina. Se for expor esses serviços além do `localhost` ou usar em produção, troque essas senhas antes.

## Créditos

Projeto baseado num tutorial em vídeo de Guilherme Lazarotto ([@guilherme_laz](https://www.youtube.com/@guilherme_laz)), com curso completo em [curson8n.com.br](https://www.curson8n.com.br).
