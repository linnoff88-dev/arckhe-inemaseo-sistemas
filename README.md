ï»¿# inemaseo-sistemas

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


[![inemaseo-sistemas](guia/assets/banner.jpg)](https://inematds.github.io/inemaseo-sistemas/guia/)

**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

## O que êÂ©

O inemaseo-sistemas êÂ© um conjunto de cinco programas gratuitos para cuidar do SEO (como o site aparece no Google e nas IAs) do **seu prêÂ³prio** site. Serve para quem tem um site e quer saber o que estêÂ¡ quebrado, quem te encontra, quais robêÂ´s de IA leem as pêÂ¡ginas e se o site estêÂ¡ pronto para agentes de IA. Tudo roda no seu computador, com o Python 3.10 ou mais novo, usando sêÂ³ dado grêÂ¡tis: o site, o log do servidor e os arquivos que o Search Console e o Bing Webmaster deixam baixar.

## ê°Å¸ââ Guia de uso

Guia completo (landing + passo a passo): **https://inematds.github.io/inemaseo-sistemas/guia/**

ê°Å¸Å½Â¬ VêÂ­deo: https://www.youtube.com/watch?v=R5jHoJJzi4I

O "Semrush aberto" do **seu prêÂ³prio site**: 5 ferramentas de linha de comando que rodam no seu computador, sêÂ³ com Python 3.10+ (biblioteca padrêÂ£o), sem API paga e sem conta em serviêÂ§o nenhum alêÂ©m do Search Console e do Bing Webmaster, que sêÂ£o grêÂ¡tis. LicenêÂ§a MIT.

Faz parte do [inemaSEO](https://eventos.inema.pro/inemaseo/) e êÂ© a base do curso 7 da FormaêÂ§êÂ£o inemaSEO.

| ferramenta | o que responde | de onde vem o dado |
|---|---|---|
| [gsc-historico](ferramentas/gsc-historico/) | quantas buscas **sem a sua marca** te acharam, semana a semana, para sempre (o Search Console sêÂ³ guarda 16 meses) | CSV do `gsc_semanal.py` (Search Console) |
| [bing-ia](ferramentas/bing-ia/) | quais pêÂ¡ginas o Copilot/Bing citou e se elas tambêÂ©m têÂªm clique no Google | export do Bing Webmaster AI Performance |
| [botlog](ferramentas/botlog/) | quais robêÂ´s de IA leram o site de verdade, por finalidade (busca, pedido do usuêÂ¡rio, treino), e quais sêÂ£o falsos | log de acesso do seu servidor + listas oficiais de IP |
| [auditor](ferramentas/auditor/) | o que estêÂ¡ quebrado no HTML que o servidor entrega (canêÂ´nico, hreflang, sitemap, robots por finalidade, bloqueio de CDN, êÂ³rfêÂ£s) | o seu site, rastreado com educaêÂ§êÂ£o |
| [agente-ready](ferramentas/agente-ready/) | nota 0ê¢â¬â100 de prontidêÂ£o para IA e agentes, com pesos pêÂºblicos | o seu site |

## ComeêÂ§ar
```bash
git clone https://github.com/inematds/inemaseo-sistemas && cd inemaseo-sistemas
python3 ferramentas/auditor/auditor.py https://seusite.com --max 50
python3 ferramentas/agente-ready/agente-ready.py https://seusite.com
```
Cada pasta tem o prêÂ³prio README com todos os comandos, o limite honesto da ferramenta e as fontes. Exemplos reais (sites do INEMA, 19/10/2026) em [exemplos/](exemplos/).

## O que dêÂ¡ e o que nêÂ£o dêÂ¡ para fazer de graêÂ§a
DêÂ¡: auditoria têÂ©cnica, histêÂ³rico do Search Console, citaêÂ§êÂµes oficiais do Bing, robêÂ´s de IA no log, nota de prontidêÂ£o. **NêÂ£o dêÂ¡** sem dado pago: volume exato de busca, dificuldade de palavra-chave, SERP de concorrente, backlinks completos e monitor automêÂ¡tico das respostas das IAs. Para isso existem DataForSEO, Firecrawl, Apify, Semrush e Ahrefs ê¢â¬â opcionais, fora deste repo. Comparativo em [docs/ESPEC.md](docs/ESPEC.md).

## Testes
```bash
for t in ferramentas/*/; do [ -d $t/tests ] && python3 -m unittest discover -s $t/tests; done
```

---
**English:** [README.en.md](README.en.md) êÂ· guide: https://inematds.github.io/inemaseo-sistemas/guia/en/
**EspaêÂ±ol:** [README.es.md](README.es.md) êÂ· guêÂ­a: https://inematds.github.io/inemaseo-sistemas/guia/es/

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>