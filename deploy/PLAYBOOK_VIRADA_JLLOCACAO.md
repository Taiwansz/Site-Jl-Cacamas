# Playbook de Virada de Producao — jllocacao.com.br

Documento operacional para a publicacao definitiva do novo site da **JL Cacambas e Munck** (`https://jllocacao.com.br/`) com preservacao integral dos servicos de e-mail (`jlcacambas@jllocacao.com.br`) e hospedagem legada no servidor HostGator (`50.116.87.114`).

---

## 1. Dados de Referencia

- **Dominio canonico:** `https://jllocacao.com.br/` (non-www, HTTPS obrigatorio)
- **Empresa:** JL Cacambas e Munck (CNPJ `19.810.393/0001-27` | CCM `139.7421`)
- **E-mail corporativo:** `jlcacambas@jllocacao.com.br`
- **Servidor HostGator atual (E-mail / cPanel / FTP):** `50.116.87.114`
- **Repositorio de producao:** `https://github.com/Taiwansz/Site-Jl-Cacamas` (branch `main`)
- **Rotas legadas do WordPress cobertas por Redirect 301 para `/`:**
  - `/sobre-nos` e `/sobre-nos/`
  - `/galeria` e `/galeria/`
  - `/contato` e `/contato/`
  - `/politica-deprivacidade` e `/politica-deprivacidade/`
  - `/author/jllocacao` e `/author/jllocacao/`

---

## 2. Tabela Exata de DNS para Enviar a WTOM Tecnologia

> **Regra Inviolavel:** NENHUM registro de e-mail ou acesso administrativo (`MX`, `mail`, `webmail`, `cpanel`, `ftp`, `TXT/SPF`, `DKIM`, `DMARC`) deve ser removido ou apontado fora da HostGator (`50.116.87.114`). Antes da virada, reduzir o TTL dos registros web (`@` e `www`) para `300` segundos com 24h de antecedencia para garantir rollback em menos de 5 minutos.

### 2.1 Registros Obrigatoriamente Preservados (NAO ALTERAR — HostGator `50.116.87.114`)

| Tipo | Host / Nome | Valor / Destino | Prioridade | Proxy (se Cloudflare) | Finalidade |
| --- | --- | --- | --- | --- | --- |
| `MX` | `@` (`jllocacao.com.br`) | `mail.jllocacao.com.br` | `0` (ou atual) | N/A (DNS only) | Entrega de e-mails corporativos |
| `A` | `mail` | `50.116.87.114` | - | **DNS only (cinza)** | Servidor IMAP/POP/SMTP |
| `A` | `webmail` | `50.116.87.114` | - | **DNS only (cinza)** | Acesso ao Webmail cPanel |
| `A` | `cpanel` | `50.116.87.114` | - | **DNS only (cinza)** | Painel cPanel HostGator |
| `A` | `ftp` | `50.116.87.114` | - | **DNS only (cinza)** | Acesso FTP legado |
| `TXT` | `@` | Manter registro `v=spf1 ... ip4:50.116.87.114 ...` atual | - | N/A | SPF (anti-spam / entregabilidade) |
| `TXT` | `default._domainkey` | Manter chave `v=DKIM1; k=rsa; p=...` atual do cPanel | - | N/A | Assinatura DKIM do e-mail |
| `TXT` | `_dmarc` (se existir) | Manter registro DMARC atual | - | N/A | Politica DMARC |

### 2.2 Registros Web (`@` e `www`) — Alterar Conforme Cenario Escolhido

| Cenario | Tipo | Host | Valor / Destino | TTL | Observacao |
| --- | --- | --- | --- | --- | --- |
| **A1 — Cloudflare Pages** (zona DNS na Cloudflare) | `CNAME` (Flattening) | `@` | `<projeto>.pages.dev` | Auto | Gerenciado ao adicionar Custom Domain no Pages (Proxy ativo) |
| **A1 — Cloudflare Pages** (zona DNS na Cloudflare) | `CNAME` | `www` | `<projeto>.pages.dev` | Auto | Criar regra de redirect 301 `www` -> `https://jllocacao.com.br` |
| **A2 — Vercel** (DNS permanece na WTOM/HostGator) | `A` | `@` | `76.76.21.21` (ou IP exibido no painel Vercel) | `300` | Nao exige troca de nameservers; e-mail 100% intocado |
| **A2 — Vercel** (DNS permanece na WTOM/HostGator) | `CNAME` | `www` | `cname.vercel-dns.com.` (ou alvo exibido na Vercel) | `300` | Redirecionamento automatico `www` -> apex na Vercel |
| **B — HostGator cPanel** | `A` | `@` | `50.116.87.114` | Atual | Sem alteracao de DNS; troca ocorre nos arquivos de `public_html/` |
| **B — HostGator cPanel** | `CNAME` ou `A` | `www` | `jllocacao.com.br.` ou `50.116.87.114` | Atual | `.htaccess` forca redirect 301 para `https://jllocacao.com.br/` |

---

## 3. Passo a Passo — Cenario A (Recomendado: Edge CDN)

Arquivos ja configurados na raiz do repositorio:
- Cloudflare Pages: `_redirects`, `_headers`, `robots.txt`, `sitemap.xml`
- Vercel: `vercel.json`, `.vercelignore`, `robots.txt`, `sitemap.xml`

### Opcao A1: Cloudflare Pages

1. **Pre-requisito DNS (WTOM Tecnologia):** Caso optem por delegar os nameservers do dominio no Registro.br para a Cloudflare, importar **100% dos registros da Secao 2.1** antes da troca de NS, garantindo que `mail`, `webmail`, `cpanel` e `ftp` fiquem marcados como **DNS only (nuvem cinza)** apontando para `50.116.87.114`.
2. No painel **Cloudflare Pages**, criar projeto conectado ao GitHub `Taiwansz/Site-Jl-Cacamas`:
   - **Production branch:** `main`
   - **Build command:** *(deixar vazio)*
   - **Build output directory:** `/`
3. Aguardar o primeiro deploy validar a leitura de `_headers` e `_redirects`.
4. Em **Custom domains**, adicionar `jllocacao.com.br` e `www.jllocacao.com.br`.
5. Em **SSL/TLS**, garantir modo **Full (strict)** e **Always Use HTTPS** habilitado.
6. Em **Rules > Redirect Rules**, adicionar regra 301 de `www.jllocacao.com.br/*` para `https://jllocacao.com.br/${1}`.

### Opcao A2: Vercel (Menor Atrito com DNS Atual na WTOM/HostGator)

1. Na **Vercel**, importar o repositorio `Taiwansz/Site-Jl-Cacamas` (Framework Preset: `Other`, sem build command, Output Directory raiz).
   - O arquivo `.vercelignore` ja exclui `blender/`, `deploy/`, `research/`, `screenshots_audit/`, `scripts/` e `README.md` do bundle publico.
   - O arquivo `vercel.json` ja aplica MIME `model/gltf-binary`, cache imutavel de 1 ano para `.glb` e `/assets/vendor/*`, cache de 30 dias para `/assets/img/*`, `no-cache` para `/index.html`, headers de seguranca e redirects permanentes das 5 rotas legadas do WordPress.
2. Em **Project Settings > Domains**:
   - Adicionar `jllocacao.com.br` como dominio primario.
   - Adicionar `www.jllocacao.com.br` configurado como **Redirect 301/308 para `jllocacao.com.br`**.
3. Solicitar a **WTOM Tecnologia** a alteracao exclusiva dos registros web (`A` de `@` e `CNAME` de `www`) indicados no painel da Vercel (Secao 2.2), mantendo todos os registros da Secao 2.1 inalterados em `50.116.87.114`.
4. Aguardar emissao automatica do certificado TLS/SSL na Vercel.

---

## 4. Passo a Passo — Cenario B (Contingencia: HostGator cPanel / Apache)

Usar caso a contratante prefira manter hospedagem web e e-mail consolidados no servidor `50.116.87.114` sem alteracao de DNS.

1. **Backup Integral (Obrigatorio antes de alterar qualquer arquivo):**
   - No cPanel (`50.116.87.114`), acessar **Backup** e gerar backup completo da conta (arquivos + banco de dados MySQL do WordPress atual).
   - No **Gerenciador de Arquivos**, compactar todo o conteudo atual de `public_html/` em um `.zip` fora da pasta publica (ex: `/home/<usuario>/backup_wp_jllocacao.zip`).
2. **Limpeza Controlada de `public_html/`:**
   - Remover arquivos e pastas do WordPress legado (`wp-admin`, `wp-content`, `wp-includes`, `wp-*.php`, `index.php`, `.htaccess` antigo).
   - **NAO REMOVER** a pasta `public_html/.well-known/` nem pasta `cgi-bin/` caso exista (essenciais para AutoSSL).
3. **Upload dos Arquivos Estaveis de Producao:**
   - Enviar para `public_html/` **apenas** os arquivos de producao do repositorio:
     - `index.html`
     - `robots.txt`
     - `sitemap.xml`
     - `assets/` (completo: `css/`, `img/`, `js/`, `models/jl_cacamba.glb`, `vendor/`)
   - **Nao enviar** para `public_html/`: `blender/`, `scripts/`, `deploy/`, `research/`, `screenshots_audit/`, `.git/`, `vercel.json`, `_headers`, `_redirects`.
4. **Aplicacao do `.htaccess`:**
   - Copiar o arquivo `deploy/htaccess-hostgator` deste repositorio para `public_html/.htaccess`.
   - Confirmar que permissoes de arquivos estao em `0644` e diretorios em `0755`.
5. **Validacao SSL no cPanel:**
   - Em **SSL/TLS Status**, confirmar que o AutoSSL esta ativo para `jllocacao.com.br` e `www.jllocacao.com.br`.

---

## 5. Checklist de Verificacao Pos-Virada (Smoke Test)

Executar imediatamente apos a propagacao:

1. **HTTPS e Canonico:**
   - `http://jllocacao.com.br/` -> redireciona 301 para `https://jllocacao.com.br/`.
   - `https://www.jllocacao.com.br/` -> redireciona 301 para `https://jllocacao.com.br/`.
2. **Ativos Criticos e MIME Types (HTTP 200):**
   - `https://jllocacao.com.br/` -> `200 OK`, `Cache-Control: no-cache`, `X-Content-Type-Options: nosniff`.
   - `https://jllocacao.com.br/robots.txt` -> `200 OK`, referencia `https://jllocacao.com.br/sitemap.xml`.
   - `https://jllocacao.com.br/sitemap.xml` -> `200 OK`, `<loc>https://jllocacao.com.br/</loc>`.
   - `https://jllocacao.com.br/assets/models/jl_cacamba.glb` -> `200 OK`, `Content-Type: model/gltf-binary`, `Cache-Control: public, max-age=31536000, immutable`.
   - `https://jllocacao.com.br/assets/img/cacamba-3d-cutout.png` -> `200 OK`.
3. **Redirects 301 das 5 Rotas WordPress:**
   - Testar `/sobre-nos`, `/sobre-nos/`, `/galeria`, `/galeria/`, `/contato`, `/contato/`, `/politica-deprivacidade`, `/politica-deprivacidade/`, `/author/jllocacao`, `/author/jllocacao/` -> todas retornando redirect permanente para `https://jllocacao.com.br/`.
4. **Integridade do E-mail Corporativo:**
   - Enviar e-mail de teste externo para `jlcacambas@jllocacao.com.br` e responder de volta confirmando recebimento, envio, SPF e DKIM.
5. **Renderizacao e Open Graph:**
   - Abrir em desktop e celular reais verificando a cacamba 3D WebGL, Showroom Split e link do WhatsApp `(19) 98968-9696`.
   - Compartilhar `https://jllocacao.com.br/` no WhatsApp / Meta Sharing Debugger para confirmar carregamento da imagem `og:image` absoluta (`cacamba-3d-cutout.png`).
6. **Indexacao:**
   - Submeter `https://jllocacao.com.br/sitemap.xml` no Google Search Console.

---

## 6. Plano de Rollback (< 5 Minutos)

- **Cenario A (Cloudflare Pages / Vercel):** Reverter os registros `A` (`@`) e `CNAME`/`A` (`www`) para `50.116.87.114` com TTL `300`. O WordPress antigo permanece intacto na HostGator enquanto o Cenario A estiver ativo.
- **Cenario B (HostGator cPanel):** Limpar `public_html/` (preservando `.well-known/`) e descompactar `/home/<usuario>/backup_wp_jllocacao.zip` em `public_html/`.
