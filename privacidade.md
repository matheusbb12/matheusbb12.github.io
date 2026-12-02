---
title: Política de Privacidade — Central AV
---

# Política de Privacidade — Central AV

**Última atualização:** 2 de dezembro de 2026

A **Central AV** é um aplicativo pessoal, executado somente no computador do seu próprio dono, que organiza a produção de vídeos curtos de gameplay e publica esses vídeos no canal do YouTube do próprio dono, mediante a autorização dele. O aplicativo não é oferecido ao público e não tem outros usuários.

## Quais dados do Google o aplicativo acessa
Com a autorização do dono da conta (OAuth 2.0), o aplicativo usa apenas:
- **`youtube.upload`**: para enviar ao canal do dono os vídeos que ele aprovou;
- **`youtube.readonly`**: para ler o nome do canal, conferir se um vídeo enviado existe e qual é o estado dele, e evitar envios duplicados;
- **`yt-analytics.readonly`** (opcional, só se o dono autorizar): para ler as métricas (visualizações, curtidas, retenção etc.) dos vídeos do próprio canal.

O aplicativo não acessa e-mails, contatos, arquivos do Google Drive nem nenhum outro dado da conta Google.

## Como os dados são usados
- Os vídeos e os textos (título, descrição, hashtags) são enviados ao YouTube só depois da aprovação do dono.
- As informações do canal e as métricas são usadas só para organizar o calendário de publicações e analisar o desempenho dos próprios vídeos do dono.
- Nenhum dado é vendido, compartilhado, transferido a terceiros nem usado para publicidade.
- O uso das informações recebidas das APIs do Google segue a [Política de Dados do Usuário dos Serviços de API do Google](https://developers.google.com/terms/api-services-user-data-policy), incluindo os requisitos de Uso Limitado.

## Onde os dados ficam
- Tudo fica **somente no computador do dono**. Não existe servidor na internet nem banco de dados externo.
- As credenciais de acesso (tokens OAuth) ficam guardadas cifradas pelo próprio Windows (DPAPI), numa pasta acessível só ao usuário do Windows do dono.
- Os registros de publicações e métricas ficam em arquivos locais do aplicativo.

## Retenção e exclusão
- O dono pode desconectar a conta a qualquer momento no próprio aplicativo (Contas → Desconectar). Isso revoga o acesso e apaga os tokens do computador.
- O acesso também pode ser revogado em <https://myaccount.google.com/permissions>.
- Os arquivos locais podem ser apagados pelo dono a qualquer momento.

## Contato
Dúvidas sobre esta política: **matheusbebber90@gmail.com**

[← Central AV](./)
