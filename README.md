# SHARE

## Memos

Run `docker compose up -d`, then open http://localhost:5230 and create the first admin account. Set `MEMOS_PORT` in `.env` to use a different host port.

Memos loads [memos/tables.css](memos/tables.css) at startup. Edit the file,
run `docker compose restart memos`, and refresh the page to see your changes.
