# Site Bridgebit

Site estático (um único `index.html`) publicado no GitHub Pages no domínio bridgebit.com.br.

## DNS no registro.br (modo avançado da zona DNS)

| Tipo  | Nome | Valor |
|-------|------|-------|
| A     | (vazio) | 185.199.108.153 |
| A     | (vazio) | 185.199.109.153 |
| A     | (vazio) | 185.199.110.153 |
| A     | (vazio) | 185.199.111.153 |
| AAAA  | (vazio) | 2606:50c0:8000::153 |
| AAAA  | (vazio) | 2606:50c0:8001::153 |
| AAAA  | (vazio) | 2606:50c0:8002::153 |
| AAAA  | (vazio) | 2606:50c0:8003::153 |
| CNAME | www  | lubueno-infinitname.github.io |

Depois que o DNS propagar, marque "Enforce HTTPS" em Settings > Pages do repositório.

## Pendências
- Número de WhatsApp: preencher `WHATSAPP` e `WHATSAPP_TXT` no script do index.html (o botão fica escondido enquanto estiver vazio)
- Ligar o formulário de contato a um serviço de envio
