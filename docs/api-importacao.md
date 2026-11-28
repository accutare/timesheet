# Importação automática no site do Painel Timesheets

A rotina diária (19h de Brasília, ver `AUTOMACAO.md`) lê os timesheets no Dropbox, padroniza e gera um JSON com **todos** os lançamentos do ano. Ela precisa de um endereço no site para entregar esse JSON.

## Endpoint que o site precisa ter

```
POST /api/importar
Authorization: Bearer <TOKEN_DE_IMPORTACAO>
Content-Type: application/json
```

- **Autenticação por token fixo**, não por sessão de usuário (a rotina não faz login com e-mail/Google). O token fica guardado como segredo no ambiente da rotina; nunca aparece no código nem no repositório.
- **Corpo:** o JSON abaixo, completo. Cada envio **substitui** os dados anteriores (não é incremental), então reenviar nunca duplica.
- **Resposta esperada:** `200 {"ok": true, "lancamentos": <n>}`. Em erro, `4xx/5xx` com `{"ok": false, "erro": "..."}`.
- Limite de tamanho do corpo: pelo menos **5 MB** (hoje o arquivo tem ~370 KB para 11 meses).

## Formato do JSON

Gerado por `python3 build.py <state/rows> dados.json <aliases.json> <notes.json>`. É exatamente o objeto `DATA` que o painel (`Sistema.html`) usa.

```json
{
  "generated": "21/11/2026",
  "staff":    ["Carolina", "Claire", "..."],
  "clients":  ["193 Viagens", "A&F Solutions", "..."],
  "services": ["Accounts & CT", "Admin", "Bookkeeping", "..."],
  "rates":    {},
  "revenue":  {},
  "notes":    [{"level": "muted", "title": "...", "detail": "...", "title_en": "...", "detail_en": "...", "month": "2026-11"}],
  "companies": ["Brasil", "Bournemouth", "Londres", "Irlanda", "Portugal"],
  "clientCompany": {},
  "rows": [
    [0, "2026-01-05", 263, 1, 8.0, "i", "Caught up from Christmas, meeting with Vanusa"]
  ]
}
```

Cada item de `rows` é `[pessoa, data, cliente, serviço, horas, tipo, descrição]`:

| Posição | Campo | Formato |
|---|---|---|
| 0 | pessoa | índice em `staff` |
| 1 | data | `AAAA-MM-DD` |
| 2 | cliente | índice em `clients` (`"Internal"` para trabalho interno; `"Vários clientes (sem nome)"` para trabalho de cliente sem cliente específico) |
| 3 | serviço | índice em `services` |
| 4 | horas | decimal (1.25 = 1h15) |
| 5 | tipo | `"c"` = cliente, `"i"` = interno. Almoço e férias não vêm no arquivo |
| 6 | descrição | texto curto (até 120 caracteres) |

`rates` (preço por serviço, £/h), `revenue` (faturamento por mês, `"AAAA-MM": valor`) e `clientCompany` (`"cliente": "empresa"`) vêm vazios da rotina: são dados que o próprio site deve guardar e editar. O site não deve sobrescrevê-los com o que chega da rotina.

## O que a rotina faz depois de gerar o JSON

```bash
curl -sS -X POST https://<dominio>/api/importar \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  --data-binary @dados.json
```

Se a resposta não for `ok: true`, a rotina não tenta de novo em loop: registra o erro no resumo do dia.
