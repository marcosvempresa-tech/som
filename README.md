# Site — Repertório atualizado

Versão estática exportada do site, com identidade visual independente e efeitos visuais adicionados.

## Estrutura

```
/
├── index.html             # Página de entrada
├── .htaccess              # Regras para hospedagem Apache/cPanel
├── css/
│   └── styles-BPJ_zQ_o.css
├── js/
│   ├── index-BsWvdFsP.js
│   ├── client-WeQElTa0.js
│   ├── admin-Dr8nPVVX.js
│   ├── order-rules-B2VngJ6S.js
│   ├── orders.functions-DYrA2kuz.js
│   └── demais módulos JS
├── images/                # Imagens, ícones e favicon
└── media/                 # Arquivos de áudio e mídia
```

## Publicação em hospedagem cPanel / Apache

1. Faça backup do conteúdo atual da pasta pública do domínio.
2. No Gerenciador de Arquivos da hospedagem, abra a pasta raiz do domínio (normalmente `public_html`; em domínios adicionais pode ser outra pasta).
3. Envie o conteúdo desta pasta do repositório para a raiz do domínio. Envie `index.html`, `.htaccess` e as pastas `css`, `js`, `images` e `media` diretamente — não coloque tudo dentro de uma pasta extra.
4. Preserve os nomes dos arquivos e das pastas. Os nomes dos arquivos JS/CSS são referenciados pelo HTML.
5. Ative SSL/HTTPS no domínio e teste a página inicial, imagens, vídeo e botões.

O site está configurado para ser servido na raiz do domínio (por exemplo, `https://seudominio.com/`), não dentro de uma subpasta.

## Outras hospedagens

- **Nginx:** configure o fallback de rotas do frontend com `try_files $uri $uri/ /index.html;`. Não encaminhe `/_serverFn/` para o HTML; essa rota precisa de um backend próprio.
- **Hospedagem estática:** envie os mesmos arquivos e configure o fallback de rotas para `index.html`, se a hospedagem oferecer essa opção.

## Importante: backend e funções do servidor

Este repositório contém os arquivos compilados do frontend, mas não contém o projeto-fonte, `package.json`, código-fonte do servidor nem a implementação implantável das funções de servidor. O JavaScript chama endpoints em `/_serverFn/` para operações de pedidos. Uma hospedagem que sirva apenas arquivos estáticos não executa essas funções; recursos administrativos e operações de pedidos que dependam delas podem não funcionar até que o backend seja migrado e implantado separadamente.

O cliente também usa atualmente uma instância Supabase já configurada no bundle. Para independência completa, crie/defina seu próprio projeto Supabase e migre banco, autenticação, políticas (RLS), funções e dados. Depois, atualize as credenciais no build do frontend e valide os fluxos. Não substitua a URL do banco por tentativa: isso pode interromper login, pedidos e área administrativa.

## Testes depois do envio

- [ ] A página inicial abre com HTTPS.
- [ ] CSS, imagens, favicon e arquivos de mídia carregam.
- [ ] O vídeo incorporado abre.
- [ ] Os links de compra/WhatsApp estão corretos.
- [ ] Rotas internas abrem diretamente e ao atualizar a página.
- [ ] Login, área administrativa e pedidos foram testados com o backend migrado.

## Observações

- O arquivo `.htaccess` é para Apache/cPanel. Em Nginx, use as regras equivalentes no painel/configuração do servidor.
- Não publique chaves secretas no frontend. A chave Supabase pública (`publishable`) é própria para uso no cliente, mas deve estar protegida por políticas RLS corretas.
