# TinyHouseApp

Tiny house kiralama ve rezervasyon yönetimi için Windows masaüstü uygulaması. C# ve Windows Forms ile ekip projesi olarak geliştirildi.

## Roller

| Rol | Yapabildikleri |
|---|---|
| Kiracı | Evleri görüntüleme, rezervasyon, ödeme kaydı, puan ve yorum |
| Ev sahibi | İlan ekleme, düzenleme ve silme; rezervasyon onaylama veya reddetme |
| Yönetici | Kullanıcı, rol, ev, rezervasyon ve yorum listelerini görüntüleme; rol ekleme |

## Teknolojiler

- .NET 8, C#, Windows Forms
- SQL Server Express
- Microsoft.Data.SqlClient, saklı yordamlar ve SQL fonksiyonları

## Proje yapısı

| Klasör | İçerik |
|---|---|
| `TinyHouseApp/Forms` | Uygulama ekranları |
| `TinyHouseApp/Models` | Veri modelleri |
| `TinyHouseApp/Helpers` | Veritabanı erişimi (`DBHelper`) |

## Kurulum

Gereksinimler: Windows, .NET 8 SDK ve SQL Server Express.

1. SQL Server Express üzerinde `TinyHouseDB` veritabanını oluştur.
2. Farklı bir sunucu kullanıyorsan `TinyHouseApp/App.config` içindeki bağlantı cümlesini değiştir.
3. Uygulamayı çalıştır:

   ```bash
   dotnet run --project TinyHouseApp
   ```

> **Not:** Tablo, saklı yordam ve fonksiyon betikleri bu depoda bulunmuyor. Uygulamanın çalışması için veritabanı şemasının ayrıca kurulması gerekir.

## Bilinen sınırlar

Bu bir eğitim projesidir. Parolalar veritabanında özetlenmeden (hash) karşılaştırılır, ödeme ekranı gerçek tahsilat yapmaz. Gerçek kullanıcı verisiyle kullanılmamalıdır.
