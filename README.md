# Site Bridgebit

Site estático publicado no GitHub Pages em https://bridgebit.com.br.

## Arquivos

| Arquivo | Para que serve |
|---------|----------------|
| `index.html` | Página principal: serviços, preços, portfólio, garantias, dúvidas e contato |
| `politica-de-privacidade.html` | Política de privacidade (LGPD) |
| `404.html` | Página de endereço não encontrado |
| `estilo.css` | Estilo compartilhado por todas as páginas |
| `fonts/` | Fontes Instrument Sans e Sofia Sans Condensed (licença OFL), servidas pelo próprio site |
| `favicon.svg`, `apple-touch-icon.png` | Ícones do navegador e da tela inicial do celular |
| `og.png` | Imagem que aparece quando o link é compartilhado no WhatsApp e nas redes |
| `robots.txt`, `sitemap.xml` | Orientação para o Google |
| `CNAME` | Domínio próprio do GitHub Pages |

## Onde mudar as coisas mais comuns

- **Preços:** seção `id="precos"` do `index.html`, a pergunta frequente sobre suporte avulso e o `priceRange` nos dados estruturados do topo.
- **WhatsApp de suporte:** constantes `WHATSAPP` (só dígitos, com 55 e DDD) e `WHATSAPP_TXT` no script do `index.html`. Vazio esconde a linha.
- **E-mail de contato:** procure por `luciano@bridgebit.com.br` em todos os arquivos.
- **Nova página:** inclua também no `sitemap.xml`.

## DNS no registro.br (zona DNS, modo avançado)

| Tipo | Nome | Valor |
|------|------|-------|
| A | (vazio) | 185.199.108.153 |
| CNAME | www | bridgebit.com.br |
| MX | (vazio) | 10 mx.zoho.com · 20 mx2.zoho.com · 50 mx3.zoho.com |
| TXT | (vazio) | v=spf1 include:zohomail.com ~all |
| TXT | (vazio) | zoho-verification=… |
| TXT | zmail._domainkey | chave DKIM do Zoho |
| TXT | _dmarc | v=DMARC1; p=none; rua=mailto:luciano@bridgebit.com.br |

Opcional, para redundância: acrescentar mais três registros A, com 185.199.109.153, 185.199.110.153 e 185.199.111.153.

## Pendências

- Marcar "Enforce HTTPS" em Settings > Pages.
- Criar o apelido contato@bridgebit.com.br no Zoho e trocar o e-mail do site.
- Ligar o formulário a um serviço de envio. Hoje ele abre o aplicativo de e-mail do visitante, com a opção de copiar a mensagem.
