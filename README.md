# Site da loja RockKids

Site estático da loja RockKids, publicado pelo GitHub Pages em https://nogran.github.io/rockkids/.
Gerado por `docs/site-loja/gerar_site.py` do orquestrador a partir do perfil da loja; para
mudar nome, cores ou logo, altere o perfil em Configurações e gere de novo.

`/callback` é a Redirect URI do app do Mercado Livre **desta loja**. O ML só aceita endereço
HTTPS, então esta página recebe `code` e `state` e os repassa na hora ao backend local
(`http://127.0.0.1:8765/api/mercadolivre/callback`). O backend acha a conta pelo `state` e
troca o código só com o app dessa conta. A página não guarda nem envia nada a outro lugar.
O código sozinho não dá acesso à conta: vale uma vez, por poucos minutos, e só junto com o
Client Secret, que fica no servidor local.
