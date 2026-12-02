# ЛР4-5. AES-CBC та AES-GCM

Python 3.10+. Підготовка й перевірка:

    python -m pip install -r requirements.txt
    python -m unittest -v

У режимі GCM використовується 96-бітний nonce; у CBC випадковий 128-бітний IV, PKCS#7 та HMAC-SHA256 за схемою encrypt-then-MAC. Розмір блока AES завжди 128 біт. Ключі AES 128/192/256 біт генеруються через системний CSPRNG. PBKDF2-SHA256 (600 000 ітерацій) захищає сховище; HKDF із випадковою сіллю та міткою режиму дає різні ключі для кожного контейнера. Старі ключі доступні для читання після ротації.

    python lab_aes.py --bits 256 rotate
    python lab_aes.py --mode gcm seal input.txt input.gcm
    python lab_aes.py open input.gcm output.txt
    python lab_aes.py shell
    python bench_aes.py

У shell команди: `mode cbc`, `seal input.txt input.cbc`, `mode gcm`, `open input.cbc output.txt`, `exit`. Тест змінює останній байт тега в обох режимах і перевіряє відмову. Журнал CLI: events.log. Не зберігайте пароль разом зі сховищем; резервуйте сховище й не редагуйте його паралельно. Порівняння часу та пам'яті Python у aes-results.json.
