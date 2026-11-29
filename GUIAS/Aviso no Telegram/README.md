# Aviso no Telegram

Um fluxo curto para o n8n mandar uma mensagem no seu Telegram quando chega um lead quente. Serve como integração externa do projeto da Rede Ritmo (R5). O Telegram é grátis e não tem plano de teste que acaba.

## O que faz

O Testar o aviso dispara o fluxo na mão. O Lead de exemplo cria um pedido com os campos do projeto (nome, whatsapp, email, unidade, modalidade e inicio). O É quente? confere se o inicio é esta-semana. Se for, o Avisar a recepção manda a mensagem para o Telegram.

## Antes de executar

1. No Telegram, busque o @BotFather, envie /newbot e siga as perguntas. No fim ele mostra o token do bot.
2. Abra a conversa com o seu bot e toque em Iniciar. Sem isso o bot não consegue falar com você.
3. Descubra o seu Chat ID. Mande uma mensagem ao bot e abra no navegador o endereço abaixo, trocando SEU_TOKEN pelo token.

```
https://api.telegram.org/botSEU_TOKEN/getUpdates
```

O número que aparece logo depois de `"chat":{"id":` é o seu Chat ID.

4. Importe o arquivo no n8n. No nó Avisar a recepção, crie a credencial colando o token em Access Token.
5. Troque CONFIGURAR_CHAT_ID pelo seu Chat ID.

O passo a passo completo e a lista de erros estão no Guia do Telegram, na página da turma no Notion.

## Como testar

Clique em Execute workflow. A mensagem chega no Telegram em poucos segundos.

Para ver o outro caminho, abra o Lead de exemplo e troque o inicio para este-mes. O fluxo para no É quente? e nada é enviado.

## No seu projeto

Apague o Testar o aviso e o Lead de exemplo. Ligue o É quente? depois do nó que padroniza os dados do formulário. Se o seu fluxo já tem um Switch com quente, morno e frio, ligue o Avisar a recepção direto na saída quente.

O texto da mensagem usa os nomes dos campos do projeto. Se no seu fluxo eles têm outro nome, arraste o campo da coluna da esquerda para dentro do texto.

## Erros comuns

Bad Request chat not found quer dizer que o Chat ID está errado ou que você não tocou em Iniciar na conversa com o bot.

Unauthorized quer dizer que o token está errado. Copie de novo do BotFather e atualize a credencial.

Se a mensagem chega com `{{ $json.nome }}` escrito, o campo Text ficou em Fixed. Troque para Expression.

O bot só manda mensagem para quem já abriu a conversa com ele. Ele serve para avisar você ou a equipe, e não para escrever a um cliente que nunca falou com o bot.

O token é a senha do bot. Não mostre no vídeo e não cole no texto de um nó. Se vazar, envie /revoke ao BotFather e gere outro.
