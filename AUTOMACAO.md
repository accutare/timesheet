# Rotina diária do Painel Timesheets

Roda todos os dias às 19h (horário de Brasília) como tarefa agendada do Claude.
Lê os timesheets que mudaram no Dropbox, atualiza os dados padronizados e republica o painel.

## Onde fica cada coisa

| O quê | Onde |
|---|---|
| Timesheets da equipe (fonte) | Pasta `!!!!Timesheets` no Dropbox (caminho completo no prompt da tarefa agendada) |
| Painel publicado | Artifact do claude.ai (URL no prompt da tarefa agendada) |
| Dados padronizados (estado) | Arquivos publicados junto com o painel, na pasta `state/` do artifact: `state/rows/<Pessoa>.csv`, `state/aliases.json`, `state/notes.json`, `state/processed.json` |
| Modelo do painel | `Sistema.html` (este repositório) |
| Scripts | `build.py` (painel), `build_master.py` (planilha no formato MASTER) |
| Regras de leitura dos timesheets | `docs/regras-extracao.md` |

Os dados reais (nomes de clientes, horas) **nunca** vão para o repositório. Eles ficam só no artifact (privado) e no Dropbox.

## Passo a passo

Trabalhe numa pasta temporária `W` (ex.: `$TMPDIR/painel`). Nunca altere nada no Dropbox: só leitura.

1. **Baixar o estado atual.** Com a ferramenta Artifact, `action: "read"` no URL do painel (obrigatório antes de republicar). Depois `action: "read"` com `paths` = todos os arquivos de `state/` (liste com `action: "list", scope: "files"`). Copie-os para `W/state/` mantendo a estrutura.
2. **Ver o que mudou.** `mcp__Dropbox__list_folder` recursivo, só arquivos, na pasta dos timesheets (pagine até `has_more=false`). Para cada `.xlsx`, compare `modified_time` com `state/processed.json`. Considere apenas:
   - arquivos novos ou com `modified_time` mais recente que o registrado;
   - ignore pastas que começam com `zz` (ex-funcionários), `!Timesheet template`, `Timesheet checker`, `Timesheet MASTER.xlsx` e qualquer arquivo com "Teste Ricardo" no nome;
   - ignore arquivos que só têm datas de anos anteriores ao ano corrente.
3. **Ler e padronizar cada arquivo alterado.** Use `mcp__Dropbox__fetch` e siga `docs/regras-extracao.md` (mesmas categorias de serviço, mesmo `kind`, horas decimais, datas `m/d/yy`).
   - No CSV da pessoa, **apague todas as linhas cujo `source` é esse arquivo** e grave as novas. Assim, reprocessar nunca duplica.
   - Arquivo de pessoa nova: crie `state/rows/<Pessoa>.csv` com o cabeçalho das regras.
   - Cópias em conflito / duplicadas do mesmo mês: mantenha um só conjunto de linhas por dia (regras, seção Duplicates). Se um arquivo antes "skipped" passou a ser o mais completo, troque.
   - Grafias novas de clientes já existentes: acrescente em `state/aliases.json` (`"grafia nova": "nome padrão"`). Nunca mude o nome padrão de um cliente já existente.
   - Atualize `state/processed.json` (`modified`, `file_id`, `status: used|skipped`) e `checked_at`.
4. **Gerar o painel.** `python3 build.py W/state/rows W/Painel.html W/state/aliases.json W/state/notes.json`
5. **Conferir antes de publicar.**
   - O build terminou sem erro e o total de lançamentos não caiu de forma inesperada (compare com o painel atual).
   - Dias acima de 10 h ou somas que não batem com o total escrito na planilha: registre em `state/notes.json` (`level: "warn"`, `title`/`detail` em PT e `title_en`/`detail_en` em EN, `month: "AAAA-MM"`).
   - Notas de meses antigos que já não se aplicam podem ser removidas.
6. **Publicar.** Artifact `publish` com `url` do painel, `file_path: W/Painel.html` e `files` com todos os arquivos de `W/state/` nos mesmos caminhos (`state/rows/<Pessoa>.csv` etc.). Não passe `icon`.
7. **Planilha MASTER (quando houver hospedagem no domínio).** `python3 build_master.py W/Painel.html "W/Timesheet MASTER - Teste Ricardo.xlsx"` e envie para o destino configurado.
8. **Resumo final** (é o que aparece para quem abre a execução): quantos arquivos mudaram, de quem, horas novas por pessoa, avisos novos da Conferência, e qualquer decisão que precise de um humano.

Se nada mudou no Dropbox, não republique; só informe "sem alterações".
