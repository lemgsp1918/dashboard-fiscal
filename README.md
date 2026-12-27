# dashboard-fiscal

Painel de acompanhamento das sprints: https://lemgsp1918.github.io/dashboard-fiscal/

```
Azure DevOps → rotina do Claude → dados.json (este repositório) → dashboard
```

| Arquivo | Função |
|---|---|
| `index.html` | A dashboard. Lê `dados.json` ao abrir e nos botões "Atualizar". |
| `dados.json` | Dados atuais, histórico e data da última atualização. Gerado; não edite à mão. |
| `tools/gerar_dados.py` | Calcula os indicadores e grava `dados.json`. Só usa a biblioteca padrão do Python 3.9+. |

## Atualizar os dados

A rotina do Claude faz tudo: lê o Azure DevOps, monta um `entrada.json` fora do repositório, gera, publica e confere a página.
A parte que roda aqui é:

```
git pull --ff-only
python tools/gerar_dados.py CAMINHO/entrada.json
git add dados.json
git commit -m "Dados da sprint"
git push
```

O formato do `entrada.json` está no início de `tools/gerar_dados.py`. Se alguma validação falhar, nada é gravado.
O GitHub Pages leva cerca de um minuto para publicar.

## Valores informados por pessoas

Não há regra que os calcule a partir do Azure DevOps. Informe o valor à rotina, que o grava pela chave `manuais`:
Cycle Time, Lead Time, meta de Features Entregues no Trimestre, Motivo do Carry-over, Capacidade, Alertas_Status, Config
(limites e feriados) e Horas Planejadas (sem valor informado, uma sprint nova começa com a soma das estimativas).

Os days off do time cadastrados na capacity do Azure DevOps entram sozinhos em `Feriados` e não contam como dia útil da sprint.

```json
"manuais": { "CycleTime": { "Dez": [45] }, "Sprint": { "Horas Planejadas": [364.5] } },
"motivos_carryover": { "10012": "Dependência" }
```

## Regras

- O histórico (Snapshots, Velocity, Cycle Time, Lead Time) vem do `dados.json` anterior. Não apague o arquivo.
- Sprints Anteriores é preenchido na virada: o item que não foi encerrado recebe o nome da sprint anterior.
- Dia útil sem execução fica sem ponto no burndown: a medição de um dia passado não é recriada.
- O repositório é público. O gerador remove e-mails e recusa gravar se sobrar algum; termos a esconder vão em `ocultar`.
- Para testar no computador: `python -m http.server` e abra `http://localhost:8000`.

## Features (aba Produto)

A atualização de hora em hora lê as Features da área do time e os cards filhos diretos. Completude da Feature = cards encerrados ÷ cards filhos, sem os removidos. Completude total = Features concluídas ÷ total. Entregues no trimestre = concluídas com data de conclusão no trimestre atual. Só a meta é informada à mão.
