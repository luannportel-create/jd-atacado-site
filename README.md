# JD Mercado Atacado — site

Catálogo com pedido pelo WhatsApp. Publicado em https://www.jdmercado.com.br/

## Preço e estoque ao vivo (API do Hiper)
O site busca preço e estoque direto no Hiper, pela API da Loja Virtual (`netlify/functions/catalogo.mjs`, endereço `/api/catalogo`).
- A chave de segurança fica no Netlify, em **Project configuration → Environment variables → `HIPER_CHAVE`**. Ela nunca vai para o navegador.
- Uma **atualização agendada a cada 15 min** (`netlify/functions/atualizar-catalogo.mjs`, até 30 s) lê preço, estoque e reservas de todos os produtos e salva o catálogo pronto no Netlify Blobs; o site lê esse catálogo na hora. Se ele tiver mais de 3 h, o site consulta o Hiper ao vivo (limite de 10 s).
- O Netlify publica a pasta `dist/`, montada por `scripts/montar-site.js` (só arquivos públicos).
- A resposta fica guardada por 10 minutos: mudança de preço no Hiper aparece no site em até ~10 min, **sem republicar e sem gastar créditos de publicação**.
- Só aparecem produtos marcados para a loja virtual no Hiper, ativos e não removidos. Preço vem da tabela escolhida em Vendas → Loja virtual.
- Preço por quantidade (preço de atacado do Hiper) aparece no card e é aplicado no pedido.
- Se a API falhar ou vier quase vazia, o site usa o catálogo gravado (`catalogo.js`, gerado da última planilha).

## Pedidos entram no Hiper (`netlify/functions/pedido.mjs`, `/api/pedido`)
Ao clicar em "Enviar pedido pelo WhatsApp":
1. O site manda ao servidor só código e quantidade dos itens, com nome, CNPJ/CPF, WhatsApp e município (a forma de pagamento é combinada no atendimento).
2. O servidor busca os preços no Hiper (com o preço de atacado por quantidade) e cria o **pedido de venda em aberto** no Hiper no **cliente-coringa "PEDIDO DO SITE - TROCAR CLIENTE"** (CNPJ da JD). Motivo: a API do Hiper sobrescreve o cadastro do cliente com os dados do pedido, então dados de clientes reais nunca são enviados. A equipe troca o cliente no pedido antes de faturar. O número do site (ex.: `JD-261111-1430-AB`) vai no campo "número do pedido" e na observação.
3. O WhatsApp abre com o resumo (nome, CNPJ/CPF, telefone, município), que serve de alerta para a equipe: "✅ Lançado no Hiper … trocar cliente" ou "⚠️ NÃO registrado — lançar manualmente" se o Hiper falhar.
- A equipe confere estoque, frete e pagamento antes de faturar; para desistir, cancelar o pedido no Hiper.
- Trava de estoque: nenhum número aparece até o cliente tentar passar do disponível; aí surge "Só temos X unidades disponíveis" e o + trava (libera ao diminuir); na hora do envio o servidor confere o disponível atual no Hiper e, se passou, não cria o pedido e o carrinho é ajustado.
- Proteções: preço sempre do Hiper (o navegador não define preço), CNPJ/CPF validado, campo-isca contra robôs, até 5 pedidos por aparelho a cada 10 min.
- Os dados do cliente ficam salvos no aparelho dele para a próxima compra.

## Atualizar preços e estoque pela planilha (reserva, se a API estiver desligada)
1. No Hiper, exporte a **Listagem de produtos** em CSV (colunas: Produto; Preço de venda; Estoque; Código de barras).
2. No GitHub, abra este repositório → **Add file → Upload files** → arraste o arquivo `Listagemdeprodutos_....csv` → **Commit changes**.
3. O Netlify publica sozinho. O site usa sempre a planilha mais recente (maior número no nome do arquivo).

- Estoque zerado ou negativo → aparece como **Fora de estoque**, com foto fosca e botão "Avisar quando chegar".
- A quantidade em estoque não aparece no site, e a planilha não fica acessível pelo endereço do site.
- Cada envio gera uma publicação (15 créditos do plano grátis do Netlify): envie no máximo 1–2 vezes por semana.

## Nome, categoria e foto de cada produto
A **embalagem** segue o Hiper ao vivo (lida do fim do nome do produto, ex.: "... 18X350G"). Para manter a embalagem daqui, use `"embFixa": true` no produto.

Ficam em `dados/produtos.json`, pelo código do Hiper. Produto novo que ainda não está lá entra no site com o nome do Hiper na categoria "Outros". Ao cadastrar um produto novo aqui (código, nome, embalagem, categoria, foto), ele aparece assim que a API do Hiper o entregar, mesmo que não esteja na planilha.
Fotos ficam em `imagens/`, em `.webp`, 400×400 px.

Para testar localmente: `node scripts/gerar-catalogo.js` e abrir `index.html`.
