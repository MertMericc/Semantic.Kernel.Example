SemanticKernel + DeepSeek-R1 ile .NET AI Entegrasyonu

Bu proje, Microsoft Semantic Kernel kütüphanesini DeepSeek R1 (7B) modeli ile entegre ederek .NET ortamında yapay zeka destekli uygulamalar geliştirme süreçlerini örnekleyen bir referans uygulamadır.

Yazılım dünyasında “LLM kullanımı” karmaşık altyapılar, API detayları ve bağlam yönetimi gibi zorluklar barındırır. Bu projenin amacı, bu zorlukları ortadan kaldırarak adım adım ilerleyen seviye örneklerle geliştiricilere rehberlik etmektir.

🚦 Seviye (Level) Bazlı Yaklaşım

Projede toplam 6 seviye bulunur. Her seviye, bir öncekinden daha gelişmiş AI senaryolarını kapsar:

Seviye	Odak Noktası	Açıklama
Level 1	Temel Soru-Cevap	Kullanıcıdan gelen soruyu modele iletip cevabı döndürme
Level 2	Prompt Fonksiyonu	Prompt şablonları ile dinamik input kullanımı
Level 3	Chat History	Çok turlu diyalog mantığı, geçmiş mesajları kullanma
Level 4	Streaming Yanıt	Cevapları token token almak, uzun cevaplarda akıcılık
Level 5	Rol & System Mesajı	Modelin davranışını system/user mesajları ile yönlendirme
Level 6	Karma Senaryo	Fonksiyon, chat, streaming gibi tüm bileşenlerin birleşimi
🧩 Özellikler ve Bileşenler

Plugin / Fonksiyon Mimarisi
Projeye özel yetenekleri Plugin yapıları ile tanımlayabilir, bunları Semantic Kernel’a entegre edebilirsin.

Prompt Şablonlama
Yer tutucular (örneğin {{$input}}) kullanarak esnek ve sürdürülebilir prompt’lar oluşturabilirsin.

Bellek ve Bağlam Yönetimi
ChatHistory ve memory mekanizmalarıyla modelin önceki adımları “hatırlaması” sağlanır.

Chaining & Koşullu Akışlar
Fonksiyon çıktıları ile akışı yönlendirme, modelin kararına göre farklı iş adımları izleme imkânı.

Kolay Entegrasyon
AddOllamaChatCompletion(...) gibi satırlar ile DeepSeek-R1 modelini doğrudan projene bağlayabilirsin.

🛠️ Gereksinimler & Başlangıç

.NET 8 SDK

Docker üzerinde Ollama ve DeepSeek-R1 modeli (örneğin: docker run …, docker exec ollama pull deepseek-r1:7b)

Microsoft.SemanticKernel ve Codeblaze.SemanticKernel.Connectors.Ollama NuGet paketleri

Projeyi klonladıktan sonra:

dotnet restore  
dotnet run  
