# Kodli Kino Bot

Telegram kino boti, `pyTelegramBotAPI` asosida.

## O'rnatish va ishga tushirish

1. Bog'liqliklarni o'rnating:

   ```powershell
   python -m pip install -r requirements.txt
   ```

2. Bot tokeni va administrator ID(lar)ini muhit o'zgaruvchilariga kiriting:

   ```powershell
   $env:BOT_TOKEN = "BotFather bergan yangi token"
   $env:ADMIN_IDS = "123456789"
   ```

   Bir nechta administrator uchun ID'larni vergul bilan ajrating:

   ```powershell
   $env:ADMIN_IDS = "123456789,987654321"
   ```

3. Botni ishga tushiring:

   ```powershell
   python bot.py
   ```

Token va administrator ID'larini kod yoki GitHub'ga joylamang. Bot ishlashi uchun
kerakli kanallarga botni administrator qilib qo'shing.
