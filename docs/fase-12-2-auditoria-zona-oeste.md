# Fase 12.2 — Auditoria de /sao-paulo/zona-oeste (site publicado)

Fonte: HTML renderizado de https://www.tahcozinhaarabe.com.br/sao-paulo/zona-oeste, lido em 2026-12-01.
Limite: o site publicado é um app Next.js. O código-fonte dele **não está neste repositório nem no deploy `src/` da Vercel** (que é um site estático antigo). Nada foi alterado, nada foi publicado.

## O que já está bem (preservar)
- Title: "Comida árabe para Pinheiros e a Zona Oeste | Tah, em Suzano". Description de 166 caracteres, canonical, Open Graph, Twitter Card e `max-image-preview:large` presentes.
- Honestidade geográfica: a FAQ diz que o Tah tem uma única casa, em Suzano, e não tem unidade em Pinheiros.
- JSON-LD: Restaurant (endereço, CEP 08671-430, horários, `hasMenu`, `sameAs`), Person (chef), BookSeries com 3 Books, WebPage, BreadcrumbList e FAQPage.
- Seções por bairro (Pinheiros, Vila Madalena, Jardins, Itaim, Perdizes/Lapa, Alto de Pinheiros/Butantã), rotas de carro e de trem, 8 artigos de "Do Líbano à Nossa Mesa" linkados, link para /imprensa e /chef-erik-sales.
- Vinho da Ishtar Winery citado na seção de fim de semana.

## Lacunas encontradas
| # | Achado | Ação proposta |
|---|---|---|
| 1 | Jardim América, Jardim Europa e Jardim Paulistano não aparecem. Jardim Paulista e Oscar Freire aparecem (2 e 3 vezes) | Ampliar a seção "Jardins" com esses bairros, sem criar página nova |
| 2 | Faria Lima aparece só como estação da Linha 4-Amarela | Citar no texto de Pinheiros/Itaim para quem trabalha na região (almoço, confraternização, encomenda) |
| 3 | Shish Barak e Kibe Labanieh não aparecem. Mil-folhas árabe não aparece. Aysha al Saraya aparece uma vez | Confirmar com o chef que os pratos estão no cardápio e incluir; conferir no MenuDino |
| 4 | Ishtar Winery só em 1 parágrafo | Uma seção curta de vinho libanês Ishtar, com as safras reais da carta. Dados da vinícola só com fonte oficial |
| 5 | Trilogia citada em 1 frase, sem detalhe | Manter só "Mezze, Pratos Principais e Sobremesas". Não inserir ISBN, editora nem ano |
| 6 | "Pedidos e entrega": "disponibilidade depende do endereço e é consultada no MenuDino" | Você pediu para não divulgar entrega em Pinheiros/Jardins. O texto é condicional e não promete, mas decida se mantém, ou se troca por "peça para retirada" e reserva até você confirmar |
| 7 | Horários na página: seg-qua 17h-21h, qui 17h-21h30, sex-dom com almoço e jantar. "Fechado no último domingo de cada mês" | Você pediu os horários "atualizados de dezembro". Não há texto de dezembro nesta página. Confirmar se esta grade é a vigente, e conferir o schema `openingHoursSpecification` |
| 8 | Restaurant sem `areaServed` | Não adicionar enquanto não confirmar entrega |
| 9 | Link externo para `instagram.com/yallasolucoesia` | Verificar se é o crédito de agência; se for, deixar como está |
| 10 | Schema da home usa `og-image.jpg` em `/img/`, e `logo-tah.png` sem `/img/` | Conferir se os dois caminhos respondem 200 |

## Implementação: bloqueada
Para editar eu preciso do repositório Next.js do site (ou do projeto exportado). Sem ele eu não consigo editar, rodar build, fazer backup nem testar. Ações que dependem de você:
1. Enviar o código-fonte do app (pasta do projeto, sem `node_modules`) para esta branch, ou anexar o repositório à sessão.
2. Responder: entrega em Pinheiros/Jardins (sim ou não), grade de horários de dezembro, pratos confirmados (Shish Barak, Kibe Labanieh, mil-folhas), rótulos da Ishtar na carta.

## Não será feito
Entrega divulgada em Pinheiros/Jardins, endereços ou filiais fictícias, páginas novas por bairro, anúncios, backlinks comprados e mensagens à imprensa.
