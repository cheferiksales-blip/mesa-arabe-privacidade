# Fase 12.2 (complemento) — Estratégia de descoberta editorial espontânea

Status: estratégia e recomendações. **Nada foi alterado no site, nada foi publicado, nenhuma mensagem foi enviada.** A implementação continua bloqueada pela falta do código-fonte do app Next.js.
Base: leitura do HTML publicado de `/sao-paulo/zona-oeste`, `/imprensa` e `/chef-erik-sales` em 2026-12-01.

## 1. Princípio

O Tah tem uma única casa, em Suzano, com 20 lugares e reserva. A descoberta por jornalistas e críticos de São Paulo deve vir de **fatos verificáveis, fáceis de citar e de achar**, e não de páginas por bairro. A tese editorial honesta é: *cozinha libanesa feita à mão, de autor, fora da capital, a uma viagem de trem da Zona Oeste*. Nada de endereço, filial ou entrega em bairros da capital.

## 2. Estado atual (o que já ajuda)

- `/imprensa` tem: apresentação, fatos rápidos, horários, biografia oficial (versão longa e curta), trilogia, fotos com crédito e regras de uso, pautas, novidades e contato. Schema: Restaurant, Person, BookSeries, 3 Books, WebPage, BreadcrumbList.
- `/chef-erik-sales` tem ProfilePage e texto de autoridade (gastronomia desde 1999, cozinha árabe desde 2008, trilogia).
- Todas as páginas têm `max-image-preview:large`, canonical e Open Graph.
- Texto factual forte: 20 lugares, coalhada seca feita na casa, capelettis do shish barak artesanais, baklawa folha por folha.

## 3. Lacunas e recomendações (por prioridade)

| # | Lacuna | Recomendação |
|---|---|---|
| 1 | Nenhuma `<link rel="alternate" type="application/rss+xml">` encontrada nas páginas lidas | Publicar um feed RSS/Atom de "Do Líbano à Nossa Mesa" e da central de imprensa (itens com título, data, resumo, imagem). Ajuda Bing, leitores de feed e agregadores |
| 2 | `og:type` é `website` em `/imprensa` e `/chef-erik-sales` | Chef: `profile`. Artigos: `article` com `article:published_time`, `article:modified_time`, `article:author` |
| 3 | OG de `/imprensa` e `/chef-erik-sales` usa foto do chef; zona-oeste usa `/img/og-image.jpg` | Validar que cada URL de imagem responde 200, tem 1200×630 ou maior e pesa pouco. Usar imagem própria por artigo, de preferência com largura ≥ 1200 px (requisito do Discover) |
| 4 | Livros: "dados editoriais: fale com a casa" | Correto, não inventar ISBN, editora ou ano. Quando o chef confirmar, preencher `isbn`, `publisher` e `datePublished` no schema `Book` |
| 5 | Fotos do kit: crédito e regras claros, mas sem metadados | Incluir IPTC/EXIF de crédito e copyright nos arquivos originais; manter `alt` descritivo. Ajuda Google Imagens ("Licenciável"/crédito) |
| 6 | Kit de imprensa só em português | Adicionar bloco em inglês dentro de `/imprensa` (mesma URL, com `hreflang` só se virar página própria), útil para guias internacionais e IA |
| 7 | Artigos: não auditados individualmente | Checar `Article`/`BlogPosting` com `author` (Person do chef), `datePublished`, `dateModified`, `publisher`, `image` |
| 8 | "Pautas" existem, mas não achei datas | Mostrar data e "última atualização" em Pautas e Novidades. Conteúdo datado é mais citável |
| 9 | Contato de imprensa por WhatsApp | Adicionar e-mail de imprensa, se existir, e nome do responsável |

## 4. Mapa de intenções de busca → onde já existe conteúdo

Não criar páginas novas. Cada intenção usa páginas existentes, com ajuste de texto, links internos e FAQ.

| Intenção | Página existente | Ajuste |
|---|---|---|
| Gastronomia libanesa diferenciada em SP | Home, /imprensa, /sao-paulo/zona-oeste | Frase-resumo citável: "cozinha libanesa feita à mão, 20 lugares, Suzano" |
| Restaurante intimista, tesouro gastronômico | /imprensa, /grande-sao-paulo | Destacar 20 lugares e reserva. Sem superlativos sem fonte |
| Especialista em culinária libanesa | /chef-erik-sales | Linha do tempo (1999, 2008), trilogia, aprendizado com chef libanesa |
| Gastronomia autoral | /chef-erik-sales, artigos | "Clássicos, releituras e criações autorais" com exemplos reais da carta |
| Cultura dos vinhos libaneses | Home (#vinhos), zona-oeste | Parágrafo editorial sobre Ishtar Winery. Citar Roséa 2025 e Aurum 2019 só no texto, sem tocar na carta. Dados de safra e uva só de fonte oficial |
| Sobremesas árabes contemporâneas | Artigo "Doces árabes: baklawa, ninhos de knefe e aysha al saraya" | Incluir Mil-folhas Árabe se estiver no cardápio |
| Experiência fora da capital | /alto-tiete, /grande-sao-paulo, zona-oeste | Rota de trem (Linha 11-Coral, Calmon Viana) já existe. Reforçar como "viagem gastronômica" |
| Bairros: Pinheiros, Jardins, Oscar Freire, Faria Lima, Itaim, Vila Madalena, Moema, Vila Olímpia | zona-oeste e zona-sul | Moema é zona sul: tratar em `/sao-paulo/zona-sul`, sem página nova. Vila Olímpia e Itaim já estão em zona-oeste. Cada bairro: tempo e rota reais |

## 5. GEO e AEO (mecanismos de IA e respostas diretas)

- Frases autocontidas e citáveis no topo das páginas-chave, por exemplo: "O Tah Cozinha Árabe é um restaurante de cozinha libanesa em Suzano (SP), com 20 lugares, comandado pelo chef Erik Sales."
- FAQ com perguntas reais e respostas curtas (já existe FAQPage). Acrescentar: "Quem é o chef?", "O Tah tem unidade em São Paulo?", "Como chegar de trem?".
- Entidade consistente: mesmo nome, endereço e telefone em site, Google Business Profile, Instagram, MenuDino, TripAdvisor, iFood.
- `sameAs` já inclui Instagram, TripAdvisor, Restaurant Guru, Maps, iFood e MenuDino. Incluir `@cheferiksales` no `Person.sameAs`.
- `llms.txt` existia no deploy estático antigo. Verificar se o app atual serve `/llms.txt` e mantê-lo alinhado com os fatos oficiais.
- Fontes e método (já há seção em zona-oeste) aumentam a chance de citação por IA.
- Permitir crawlers de busca e de IA no `robots.txt`, se essa for a sua decisão.

## 6. Descoberta por canal

- **Google Search:** schema válido, títulos únicos, links internos entre chef, imprensa, artigos e regiões, Search Console com sitemap enviado.
- **Google Discover:** imagens grandes (≥ 1200 px), títulos informativos sem exagero, `max-image-preview:large` (já presente), conteúdo editorial com data e autor, Core Web Vitals bons. O Discover não é controlável, mas esses são os requisitos.
- **Google Imagens:** nomes de arquivo descritivos, `alt` com contexto ("Shish barak do Tah, em Suzano"), crédito IPTC, `ImageObject` no kit de imprensa.
- **Bing:** Bing Webmaster Tools, sitemap, IndexNow (já implementado), RSS.
- **IA:** frases citáveis, FAQ, dados estruturados, consistência de entidade.

## 7. Oportunidades externas legítimas (sem contato automático)

Todas só com sua aprovação. Eu **não enviei** nada.
- Cadastro/atualização de perfil: Google Business Profile, TripAdvisor, Restaurant Guru, iFood, MenuDino.
- Guias com canal oficial de indicação ou cadastro (Guia da Semana, BaresSP, Michelin Guide Brasil), seguindo a regra de cada um.
- Publicações da comunidade árabe e do vinho libanês, por exemplo ANBA, se você quiser fazer a abordagem pessoalmente.
- Roteiros e imprensa do Alto Tietê, onde "viagem gastronômica" tem apelo local.
- Pautas já prontas para o kit (a validar com o chef): cozinha libanesa feita à mão e a coalhada seca da casa; shish barak com capelettis artesanais; aysha al saraya e sobremesas contemporâneas; vinhos Ishtar à mesa libanesa; trem da Barra Funda a Suzano.

## 8. Não será feito
Páginas por bairro, endereços ou filiais fictícias, entrega divulgada em Pinheiros/Jardins, avaliações ou reportagens fictícias, backlinks comprados, anúncios, mensagens à imprensa.

## 9. Pendências para implementar
Código-fonte do app Next.js; grade de horários de dezembro; confirmação dos pratos (Shish Barak, Kibe Labanieh, Mil-folhas) e dos vinhos (Ishtar Roséa 2025 e Aurum 2019) no cardápio e na carta; e-mail de imprensa, se houver; dados editoriais dos livros, quando o chef confirmar.
