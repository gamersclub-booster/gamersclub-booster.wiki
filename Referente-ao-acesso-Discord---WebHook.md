Foi adicionado permissão nova pra poder enviar pro webhook, só vai ser utilizado se voce configurar o webhook, foi a única forma que encontramos, pode checar o manifest e ver que pede apenas acesso a **`discord.com/apis/webhooks`**, nada muito invasivo e bem restrito.

Infelizmente o navegador bloqueia a request sem isso!

O código está aberto e está aqui no github e os builds são automáticos, não tem alteração entre o que está lá e o que está nas lojas _**(chrome/firefox)**_ 

Aqui está a permissão, que é bem restrita aos webhooks: **https://github.com/gamersclub-booster/gamersclub-booster/blob/development/manifest.json#L15** _**(Só é utilizado caso você mesmo configure um webhook!)**_

![image](https://user-images.githubusercontent.com/32937653/219138432-85584749-291d-4860-89cc-f5c8194d5239.png)