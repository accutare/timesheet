# Timesheet extraction brief

Goal: convert staff timesheets (Excel files in Dropbox) into one normalized CSV per staff member, for a dashboard that measures hours per person / client / service.

## Reading files
Use the Dropbox MCP tool `mcp__Dropbox__fetch` (load it first with ToolSearch "select:mcp__Dropbox__fetch") with id = the ns_path given:
  <pasta !!!!Timesheets informada no prompt da tarefa agendada>/<relative path>
It returns the sheets as tab-separated text. Direct downloads (curl) are blocked; do not try them.
Read-only: never create, move or delete anything in Dropbox.
Dates in the text are US format m/d/yy (e.g. 11/18/26 = 18 Nov 2026). Times like 1:15 mean 1h15min.
Some files contain the same data twice (e.g. an English sheet and a Portuguese "(PT)" translation sheet) — count each entry ONCE (use the English one).
Ignore 2025 and earlier rows. Only rows dated in 2026.

## Output
Write state/rows/<Staff>.csv (see AUTOMACAO.md) (UTF-8, proper CSV quoting, header exactly):
staff,date,client,service,description,hours,kind,source
- staff: the folder name (e.g. "Maria Eduarda")
- date: YYYY-MM-DD
- client: the external client name as written, lightly cleaned (trim, fix obvious typos so the same client is spelled the same way within your files, e.g. "Noris Medical " -> "Noris Medical"). For internal work use "Internal".
- service: one of these categories (choose the best fit from the service column or the description):
  Bookkeeping, VAT, Payroll, Self Assessment, Accounts & CT, Company Secretarial, Client Contact, Invoicing & Payments, HMRC, Reports, Other Client Work, Admin, Training, Internal Meeting, Break, Holiday
- description: short original description (max ~120 chars), or empty
- hours: decimal hours, 2 decimals (1:15 -> 1.25). Use the row's Total if present, else Finish-Start.
- kind: client (work for an external client) | internal (emails, WhatsApp, admin, helping colleagues, meetings with Vanusa, desk moving, training) | break (lunch) | holiday (holiday/sick/day off)
  If an activity line names a client (e.g. "Helping Ilanah with El Murrino", "Phone HMRC regarding Flex Physio VAT"), it is client work for that client.
- source: the file's relative path

Skip blank rows, subtotal/total rows and weekly summary cells.

## Duplicates
Where a month has several versions (Dropbox "conflicted copy", "Copy", "OLD", two files for the same month), fetch them, compare, and keep ONE complete set of entries per day without double counting (prefer the most complete / most recent; merge only when they cover different dates, e.g. Hannah's two November halves).

## Report back (your final message, concise)
- Rows written and total hours per month (client vs internal), per staff
- Which files you used / skipped and why
- Anything odd (missing months, unreadable files, days with >10h, rows without client, ambiguous decisions)
