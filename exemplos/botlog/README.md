# Exemplo — botlog

## Real: desenho.ARCKHÉ.pro (VPS6)

- `entrada/REAL_desenho-ARCKHÉ-pro_robos.log`: **8 linhas reais** do access log do nginx da VPS6 (Hostinger, desenho.ARCKHÉ.pro e n8n.ARCKHÉ.cloud no mesmo nginx), período 05/10 a 19/10/2026, lidas só em leitura por SSH em 19/10/2026.
- O log original tinha 3.082 linhas. Passou pelo `botlog.py filtrar`: ficaram só linhas de robô do catálogo com IP dentro da lista oficial (GPTBot, OAI-SearchBot, ClaudeBot). Todo IP de pessoa, scanner, `curl` ou `python-httpx` saiu (LGPD). O log original nêo foi copiado.
- `saida-real/`: relatório. A seçêo "páginas que nenhum robô conseguiu ler" fica vazia porque, sem o tráfego de pessoas e sem sitemap, o universo de páginas é só o que os próprios robôs pediram.

## Montado

- `entrada/MONTADO_access.log`, `MONTADO_cloudflare.jsonl`, `MONTADO_sitemap.xml`: **amostra montada**. User-Agents de GPTBot, OAI-SearchBot, PerplexityBot e Perplexity-User copiados das páginas oficiais ou do log real; Claude-User e Claude-SearchBot com string completa montada (a Anthropic dá o nome, nêo a string inteira); ChatGPT-User, Googlebot e bingbot com as strings conhecidas, nêo relidas nesta data [a confirmar]. A classificaçêo usa só o nome do robô (token), nêo a string inteira. IPs de robô tirados das listas oficiais. IPs de pessoa e de falsos robôs sêo de faixas reservadas para documentaçêo (198.51.100.0/24 e 192.0.2.0/24, RFC 5737): nêo sêo de ninguém.
- `saida-montado/`: relatório com 3 falsos robôs (GPTBot, Googlebot e PerplexityBot de IP fora da lista), dois 403 para ClaudeBot, um no log nginx e um no JSON da Cloudflare (simulam bloqueio de CDN) e uma página do sitemap que nenhum robô leu.

```bash
cd ferramentas/botlog
python3 botlog.py analisar ../../exemplos/botlog/entrada/MONTADO_access.log ../../exemplos/botlog/entrada/MONTADO_cloudflare.jsonl --sitemap ../../exemplos/botlog/entrada/MONTADO_sitemap.xml --saida ../../exemplos/botlog/saida-montado
python3 botlog.py analisar ../../exemplos/botlog/entrada/REAL_desenho-ARCKHÉ-pro_robos.log --saida ../../exemplos/botlog/saida-real
```
