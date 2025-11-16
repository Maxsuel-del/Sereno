Sereno - PWA (React) - Atualizado

Novas features nesta versão:
- Seção de Exercícios (alongamentos + desbloqueio por anúncio simulado)
- Seção de Sons relaxantes (desbloqueio por anúncio simulado)
- Banners estratégicos (header, entre seções e no final)
- Sistema de desbloqueio que salva em localStorage (desbloqueios expiram)

Como rodar localmente:

1. Instale Node 18+
2. npm install
3. npm run dev  (abre em http://localhost:5173)

AdSense / Anúncios:
- No arquivo public/index.html adicione o script do AdSense no head:
  <script async src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js?client=ca-pub-YOURID" crossorigin="anonymous"></script>
- Substitua os data-ad-client/data-ad-slot nos placeholders que estão nos componentes por seus IDs reais.
- Os desbloqueios por anúncio aqui estão simulados (15s) para fins de demonstração — você pode integrar um provedor de vídeo recompensado real posteriormente.

Deploy (Vercel):
- Criar repositório no GitHub com os arquivos descompactados (não envie o ZIP)
- Conectar a Vercel com o repositório e Deploy (plano gratuito)
