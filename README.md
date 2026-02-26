# Asabot (Telegram bot)

Ushbu loyiha Kiril ↔ Lotin matn/fayl tarjima boti.

## 1) Lokal ishga tushirish

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r tgbotkrillotin/requirements.txt
```

`.env` fayl yarating:

```env
TOKEN=telegram_bot_token
OPENAI_API_KEY=openai_api_key
```

Ishga tushirish:

```bash
python tgbotkrillotin/main.py
```

## 2) Hostingga yuklash (Render)

### Variant A: Docker orqali (tavsiya)
1. Reponi GitHub'ga push qiling.
2. Render'da **New + > Blueprint** tanlang.
3. Repo'ni ulang — Render `render.yaml` ni o'qib worker yaratadi.
4. `TOKEN` va `OPENAI_API_KEY` env variable'larni kiriting.
5. Deploy qiling.

### Variant B: Manual Worker
1. Render'da **New + > Background Worker** oching.
2. Environment: **Docker**.
3. Build/source sifatida shu repodan foydalaning.
4. Env vars:
   - `TOKEN`
   - `OPENAI_API_KEY`
5. Deploy.

## 3) Tekshiruv

Deploydan keyin loglarda quyidagiga o'xshash yozuv chiqsa bot ishlayapti:

```text
✅ Bot ishga tushdi (AI + Limit versiyasi)...
```
