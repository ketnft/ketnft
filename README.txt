MEOWKET: КАК ЗАПУСТИТЬ

1. Зарегистрируйся на netlify.com (бесплатно, карта не нужна).
2. Распакуй этот архив. Зайди в Netlify на страницу "Add new site" -> "Deploy manually".
3. Перетащи туда ПАПКУ meowket (где лежит index.html).
4. Netlify даст адрес, например https://meowket-abc123.netlify.app
5. Открой tonconnect-manifest.json в блокноте. Замени ТВОЙ-ДОМЕН на этот адрес
   (без https:// в конце, как в примере ниже):

   {
     "url": "https://meowket-abc123.netlify.app",
     "name": "Meowket",
     "iconUrl": "https://meowket-abc123.netlify.app/icon.png"
   }

6. Снова перетащи папку в Netlify (раздел Deploys), чтобы обновить сайт.
7. Открой сайт, нажми "Подключить кошелёк", выбери Tonkeeper или Telegram Wallet.

ВАЖНО
- Seed-фразу никому и никуда не вводи. Сайт её не спрашивает.
- Сейчас сайт только показывает NFT из кошелька. Покупка и продажа будут позже.
