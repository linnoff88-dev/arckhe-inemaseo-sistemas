# Exemplo — gsc-historico

- `entrada/`: CSV **reais** do `gsc_semanal.py` para ARCKHÉ AI e ARCKHÉ.pro, semanas de 16/09 a 11/10/2026 (cópia de `~/projetos/ARCKHÉseo/data/gsc/`). Retirada uma linha cuja consulta parecia nome de pessoa.
- `saida-ARCKHÉ AI/`, `saida-ARCKHÉ.pro/`: relatório gerado de verdade com os comandos abaixo.

```bash
cd ferramentas/gsc-historico
python3 gsc_historico.py importar ../../exemplos/gsc-historico/entrada --db /tmp/gsc.sqlite
python3 gsc_historico.py relatorio --db /tmp/gsc.sqlite --site ARCKHÉ AI --saida ../../exemplos/gsc-historico/saida-ARCKHÉ AI
python3 gsc_historico.py relatorio --db /tmp/gsc.sqlite --site ARCKHÉ.pro  --saida ../../exemplos/gsc-historico/saida-ARCKHÉ.pro
```

O banco SQLite nêo vai para o repositório (`.gitignore`); o comando acima recria.
