# Bilgi Yarışması

Flutter ile geliştirilen; kategori, soru sayısı ve tema seçimi sunan mobil bilgi yarışması uygulaması.

## Özellikler

- JSON dosyasından yüklenen çoktan seçmeli sorular
- Tüm sorular veya belirli bir kategori ile yarışma
- 5, 10, 15, 20 ya da 25 soruluk oturum seçimi
- Her soru için 10 saniyelik geri sayım ve ilerleme çubuğu
- Doğru cevapta `+3`, yanlış cevapta `-1` puan
- Doğru, yanlış, boş ve başarı oranı istatistikleri
- Açık/koyu tema geçişi
- Soruların her oturumda karıştırılması

## Demo

![Uygulama demosu](https://github.com/user-attachments/assets/3fbe4bb8-b7e0-47ab-a731-80ceefac9dc3)

## Gereksinimler

- Flutter SDK (Dart `^3.5.3` ile uyumlu bir sürüm)
- Android Studio, VS Code veya tercih edilen başka bir Flutter IDE'si
- Çalıştırılacak platform için gerekli Android/iOS araçları

## Kurulum ve çalıştırma

```bash
git clone https://github.com/Unusuu/BilgiYarismasi.git
cd BilgiYarismasi
flutter pub get
flutter run
```

Statik analiz için:

```bash
flutter analyze
```

## Soru ekleme

Sorular `assets/questions.json` dosyasında tutulur. Her kayıt aşağıdaki alanları içerir:

```json
{
  "id": 1,
  "question": "Soru metni",
  "options": ["A", "B", "C", "D"],
  "correct_answer": "A",
  "category": "Kategori",
  "difficulty": "Kolay"
}
```

Yeni bir soru eklerken `correct_answer` değerinin seçeneklerden biriyle birebir eşleştiğinden emin olun.

## Proje yapısı

```text
lib/
├── main.dart                    # Uygulama başlangıcı ve tema sağlayıcısı
├── homepage.dart                # Kategori ve soru sayısı seçimi
├── yarisma_sayfasi.dart         # Yarışma akışı, sayaç ve skor
├── models/question.dart         # Soru modeli
├── services/question_service.dart
└── providers/theme_provider.dart
assets/questions.json            # Soru havuzu
```

## Lisans

Bu depoda henüz bir lisans dosyası bulunmuyor.
