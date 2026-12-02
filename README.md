# TesteXCIPTV — teste iptv xciptv

Site estático de **teste iptv xciptv**, com ativação e atendimento pelo WhatsApp.

> ⚠️ **Domínio a confirmar/trocar:** o canonical e o sitemap usam o domínio sugerido **`https://testeiptvxciptv.space`**. Confirme se esse é o domínio final; se for outro, troque em: `index.html` e demais páginas (`canonical`, `og:url`, JSON-LD), `sitemap.xml`, `robots.txt` e `manifest.webmanifest`. Não use o title/H1 da home em nenhum outro site — são únicos deste site.

- **Home title:** Teste IPTV XCIPTV: Teste Grátis no App XCIPTV Player | TesteXCIPTV
- **Home H1:** Teste IPTV no XCIPTV: grátis, rápido e sem cartão
- **WhatsApp (todos os CTAs):** https://api.whatsapp.com/send?phone=5562982658713&text=Olá,%20Gostaria%20de%20falar%20sobre%20o%20teste%20iptv%20xciptv
- **Planos:** Mensal R$35 / Trimestral R$90 / Semestral R$170 / Anual R$280
- **Identidade:** violeta escuro com rosa, gradientes CSS e SVG inline/locais, sem imagens externas. Nenhuma imagem TMDB foi usada.

## Estrutura

- `index.html` — Home
- `planos/`, `como-funciona/`, `teste/`, `faq/` (10 perguntas, Schema FAQPage)
- `blog/` + 2 artigos completos:
- `como-configurar-xciptv-player` (completo)
- `xciptv-na-smart-tv` (completo)
- `blog/` + 3 rascunhos com estrutura pronta:
- `xciptv-erros-comuns` (rascunho)
- `xciptv-vs-smarters-comparativo` (rascunho)
- `xciptv-no-celular` (rascunho)
- Páginas extras:
- `como-testar-iptv-no-xciptv/` — Como Testar IPTV no XCIPTV: Passo a Passo Completo | TesteXCIPTV
- `xciptv-vs-smarters/` — XCIPTV vs Smarters: Qual App Usar no Teste IPTV? | TesteXCIPTV
- `contato/`, `politica-de-privacidade/`, `termos-de-uso/`
- `assets/css/style.css` (único CSS), `assets/js/main.js` (menu mobile + acordeão FAQ)
- `favicon.svg`, `sitemap.xml` (16 URLs), `robots.txt`, `manifest.webmanifest`, `Dockerfile`

## Rodar localmente

```bash
cd teste-iptv-xciptv
python3 -m http.server 8000
# abrir http://localhost:8000
```

Ou com Docker:

```bash
docker build -t teste-iptv-xciptv .
docker run -p 8080:80 teste-iptv-xciptv
# abrir http://localhost:8080
```

## Deploy no EasyPanel (Dockerfile)

1. Crie um novo repositório no GitHub (dono `kegino`, repositório novo — não altere os sites existentes) e envie este diretório.
2. No EasyPanel, crie um novo **App / Service a partir do Dockerfile** apontando para esse repositório.
3. O `Dockerfile` usa `nginx:alpine` e serve os arquivos estáticos na porta **80** — configure a porta do serviço como 80.
4. Aponte o domínio (a confirmar, ver aviso acima) para o serviço no EasyPanel e ative o HTTPS.
5. Confira: home abre, CSS carrega, links internos funcionam e o botão do WhatsApp abre a conversa certa.

## Verificação no Google Search Console

1. Adicione a propriedade com o domínio final (confirmado) no Google Search Console.
2. Confirme a propriedade (DNS ou arquivo HTML, conforme o Search Console indicar).
3. Envie o sitemap: `https://testeiptvxciptv.space/sitemap.xml` (troque o domínio se necessário).
4. Solicite a indexação da home e das páginas principais e acompanhe erros de rastreamento e de dados estruturados (FAQPage, Organization, WebSite, BreadcrumbList).
5. Valide o JSON-LD das páginas com FAQ no validador de resultados ricos do Google antes de publicar.

## Pendências marcadas com `Confirme no WhatsApp antes de assinar.` no site indicam dado real que falta e não foi inventado: depoimentos/avaliações, duração do teste grátis, limite de telas simultâneas, grade exata de canais, formas de pagamento/prazo de ativação/reembolso, e-mail e horário de atendimento, e dados de LGPD (DPO). Completar antes de divulgar como definitivo.
