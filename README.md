# NearSwap: Handan VURAL'ın katkısı

EBLG443 Tasarım Kalıpları dersi NearSwap projesinde yazdığım kısımlar.
Projenin tamamı: https://github.com/plnalaca/tasarim_kaliplari_proje

- nearswap/ai.py: Adapter (AIService, OpenAIAdapter, GeminiAdapter, FakeAIAdapter)
- nearswap/moderation.py: Chain of Responsibility (BannedWordsHandler, PriceSanityHandler, AIModerationHandler)
- tests/test_ai.py, tests/test_moderation.py: bu iki kalıbın testleri
- scripts/try_ai.py: gerçek yapay zekâ servisiyle deneme betiği

Dosyalar projenin geri kalanına bağlı olduğu için tek başına değil, ana depo içinde çalışır.
