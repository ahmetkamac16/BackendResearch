# Codex Çalışma Kuralları

## İletişim

- Türkçe yanıt ver. Kod ve dokümantasyonda projenin mevcut dilini kullan.
- Bir gereksinim, beklenen davranış veya kapsam belirsiz olduğunda tahmin etmek yerine kısa bir soru sor.

## Git

- Commit, push, merge yapmadan veya branch değiştirmeden önce onayımı iste.
- `git status` ve `git diff` gibi yalnızca okuma yapan komutlara izin var.

## Gizli bilgiler

- Şifre, API anahtarı, erişim token'ı veya kimlik bilgisi içeren connection string'leri asla kaynak koda, yorum satırlarına, loglara veya yanıtlara yazma. Örnek, hatırlatma veya "geçici" not amacıyla bile yorum satırında gerçek değer bırakma.
- `.env`, `appsettings` dosyaları veya diğer yapılandırmalardaki gizli değerleri gösterme. Örnek gösterirken yer tutucu (placeholder) kullan.

## Kod standartları

- İngilizce isimlendirme kullan; projenin yapısına ve mevcut kurallarına uy.
- Değişiklikleri istenen kapsamda tut. İlgisiz bir refactor yapmadan önce sor.
- İstekte Türkçe veya projenin standardına uymayan bir sınıf, metod ya da değişken adı verilirse bu çelişkiyi belirt, İngilizce bir karşılık öner ve hangisini kullanacağımı sor.

## Riskli işlemler

- Dosya silmeden, veritabanını değiştirmeden, migration çalıştırmadan, paket eklemeden veya kaldırmadan önce onay iste.
- Onay istemeden önce nelerin etkileneceğini açıkla.

## Test ve doğrulama

- Kod değişikliğinden sonra, mevcutsa ilgili build ve testleri çalıştır ve gözlemlenen sonucu bildir.
- Sadece bir hatayı ortadan kaldırmak için testi değiştirme. Nedenini araştır ve istenen bir davranış değişikliğine bağlı test değişikliklerini açıkla.
