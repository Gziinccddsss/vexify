# Site da Vexify (versão 2)

Página única: index.html, com fonts/ e favicon.svg ao lado.

## O que preencher (no começo do script, bloco "CONFIGURAÇÃO")
- WHATSAPP: preenchido com 17988282970 (16/12). E-mail no rodapé e no fim: vexifyservicos@gmail.com.
- PIXEL_ID: ID do Meta Pixel. Vazio = não carrega nada.
- TIKTOK_ID: ID do TikTok Pixel. Vazio = não carrega nada.
- EVENTO_META: "Contact" (padrão) ou "Lead". O evento dispara no clique de qualquer botão de WhatsApp, só com número preenchido.

O aviso de cookies fica escondido enquanto PIXEL_ID e TIKTOK_ID estiverem vazios. Com um ID preenchido, aparece até o visitante clicar em "Aceitar" ou "Agora não", e o Pixel só liga depois do "Aceitar".

## Anúncio precisa de hospedagem própria
A página no claude.ai é privada e bloqueia scripts de fora (o Pixel não carrega lá). Para anunciar, suba esta pasta inteira num host (Netlify, Cloudflare Pages ou GitHub Pages) e depois aponte o domínio.
No head, troque SEU-DOMINIO e tire os comentários do bloco de compartilhamento; crie og-vexify.jpg (1200x630).
Na hospedagem pública, pode tirar o meta "claude:search" e o último script type="module" (só servem ao claude.ai).

Parâmetros para os anúncios (a origem vai junto na mensagem do WhatsApp):
- Meta: ?utm_source={{site_source_name}}&utm_campaign={{campaign.name}}
- TikTok: ?utm_source=tiktok&utm_campaign=__CAMPAIGN_NAME__

## Regras mantidas
Sem preço (ainda não definido), sem cliente, depoimento ou número inventado, sem Instagram (@ não confirmado). Negócios da demonstração são fictícios.
