# Site do CHERP (cherp.com.br)

Site estático: basta servir esta pasta. Não precisa de build.

- `index.html`: conteúdo e estilos
- `site.js`: planos, clientes, vídeos, telas e formulário
- `img/`: imagens

## Formulário

Os pedidos vão por POST para a constante `ROTA_LEAD`, no começo do `site.js`:
`https://api.clubedebeneficios.online/api/publico/leads`

Essa rota precisa estar no ar antes da publicação. Se ela falhar, o site
mostra um aviso com o botão do WhatsApp. O envio só acontece em
cherp.com.br; em outros endereços o formulário apenas simula.

## Onde mudar

- WhatsApp: constante `ZAP` no `site.js` e os links `wa.me` no `index.html`
- Preços: seção `PLANOS` no `site.js`
- Clientes: lista `M` (marca) e lista `K` (ordem) no `site.js`
- Vídeos: lista `V` no `site.js` (código do reel e capa em `img/v-CODIGO.jpg`)
