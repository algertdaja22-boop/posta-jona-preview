
# Posta JONA — Preview (Minimal UI)

Kjo është një **preview minimal** i UI (stil minimalist) për platformën "Posta JONA".
Qëllimi është ta ngresh **falas** në një PaaS si **Koyeb** dhe të shohësh pamjen (landing + mock screens).
Funksionalitetet e plota (auth, porosi, ledger) do lidhen në fazën tjetër mbi këtë scaffold.

## Si ta nisesh lokalisht (pa DB)
1. Installo varësitë:
   ```bash
   pip install -r requirements.txt
   ```
2. Inico serverin dev:
   ```bash
   python manage.py runserver
   ```
3. Hape në browser http://127.0.0.1:8000

## Deploy falas në Koyeb (preview me Docker)
1. Ngarko këtë repo në GitHub.
2. Krijo llogari te Koyeb (Starter **free**). Dokumentim zyrtar për Django: https://www.koyeb.com/docs/deploy/django
3. Create Web Service -> Git -> zgjidh repo -> branch `main` -> Dockerfile (auto-detected).
4. Environment:
   - `DJANGO_SECRET_KEY` = gjenero një string të gjatë
   - `DJANGO_DEBUG` = `false`
   - `ALLOWED_HOSTS` = `*` (për test)
5. Deploy. Koyeb do japë një URL. Hape URL-në.

> Shënim: Ky është **preview i UI**. Për DB/Postgres do lidhim **Neon Free** në hapin tjetër.
