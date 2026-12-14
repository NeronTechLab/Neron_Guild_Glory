# NERON GUILD GLORY

Branded edition of the supplied project.

## Run
1. Install the packages listed in `requirements.txt`.
2. Set the admin password before starting the server:
   `export NERON_ADMIN_PASSWORD='your-strong-password'`
3. Start the app with:
   `python app.py`

Open the local URL printed by the server. The admin page is available at
`/admin-panel`.

## Guest display name
New guest display names use the format `亗NGG⁰⁰⁰⁰¹` with a generated
five-digit superscript suffix.

## Notes
- The admin endpoint now rejects blank or incorrect passwords. Configure
  `NERON_ADMIN_PASSWORD` before opening the admin panel.
- Existing data files and application routes are retained.
