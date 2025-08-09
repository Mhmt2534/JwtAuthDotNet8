## 📌 Repo Hakkında

Bu proje, **.NET 8** kullanılarak geliştirilmiş basit bir **JWT Authentication** örneğidir.
Amaç, **kullanıcı girişi (Login)** ve **token üretme** süreçlerini öğrenmek ve uygulamaktır.
Projede **access token** ve **refresh token** mantıkları işlenmiştir.

---

## 🚀 Özellikler

* Kullanıcı kayıt (Register)
* Kullanıcı girişi (Login)
* JWT Access Token üretimi
* Refresh Token ile yeni Access Token alma
* Yetkilendirme (Authorization) örnekleri
* Rol bazlı erişim kontrolü

---

## 🛠 Kullanılan Teknolojiler

* **.NET 8**
* **ASP.NET Core Web API**
* **Entity Framework Core**
* **PostgreSQL**
* **JWT (JSON Web Token)**

---

## 📥 Kurulum ve Çalıştırma

1. Repoyu klonla

   ```bash
   git clone https://github.com/Mhmt2534/JwtAuthDotNet8.git
   ```
2. Proje klasörüne gir

   ```bash
   cd JwtAuthDotNet8
   ```
3. `appsettings.json` dosyasındaki veritabanı bağlantı bilgilerini düzenle
4. Migration oluştur ve veritabanını güncelle

   ```bash
   dotnet ef database update
   ```
5. Projeyi çalıştır

   ```bash
   dotnet run
   ```

---

## 🔑 Kullanım

### Token Alma

* `/api/Auth/Register` endpoint ile kayıt ol.
* `/api/Auth/login` endpoint’i ile giriş yap.
* Response içinden `accessToken` değerini kopyala.

### Yetkili Endpoint’e Erişim

* İstek atarken `Authorization` başlığına şu şekilde ekle:

  ```
  Bearer {accessToken}
  ```

---

## 📚 Öğrenilenler

* JWT mantığı
* Token payload, header, signature yapısı
* Access Token – Refresh Token farkı
* .NET 8 ile Authentication & Authorization yapılandırması


