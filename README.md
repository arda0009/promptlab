# PromptLab — AI Prompt Mühendisliği, A/B Test & Token Stüdyosu

PromptLab, yapay zekâ sistem komutlarını (System Prompt) yan yana **A/B karşılaştıran**, 5 eksenli kalite denetimi ve Prompt Injection kontrolü yapan, çoklu model maliyet hesaplayan ve isteğe bağlı **gerçek Gemini 2.5 Flash API** ile canlı yanıt testi çalıştıran geliştirici stüdyosudur.

## Özellikler
- **A vs B Yan Yana Karşılaştırma**: Ham komutu ve optimize edilmiş sürümü anlık puanlayıp tek tıkla (`A → B`) dönüştürür.
- **Gerçek Gemini 2.5 Flash Entegrasyonu**: Tarayıcıda girilen API anahtarıyla (yalnızca `localStorage`'da tutulur) iki promptu paralel çalıştırıp gecikme (`ms`) ve çıktıları kıyaslar; anahtar yoksa çevrimdışı simülatör devreye girer.
- **Çoklu Model Maliyet Hesabı**: Gemini 2.5 Flash, Gemini 2.5 Pro, GPT-4o ve Claude 3.7 Sonnet için 1.000 istek tahmini girdi maliyetini hesaplar.
- **Şablon Kütüphanesi & Markdown Raporu**: Hazır mühendislik şablonları ve `.md` dışa aktarma.

Canlı Demo: `https://ardakaya.tr/promptlab/`
