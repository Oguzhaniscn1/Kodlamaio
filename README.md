# Northwind API

Northwind veritabanı üzerinde, kurumsal katmanlı mimariyi uygulayarak geliştirdiğim ASP.NET Core Web API. Kodlama.io eğitimi sırasında yazıldı. Arayüzü [FrontAngularJsKodlamaio](https://github.com/Oguzhaniscn1/FrontAngularJsKodlamaio) reposunda.

![.NET 7](https://img.shields.io/badge/.NET%207-512BD4?style=flat-square&logo=dotnet&logoColor=white) ![C#](https://img.shields.io/badge/C%23-239120?style=flat-square&logo=csharp&logoColor=white) ![Entity Framework](https://img.shields.io/badge/Entity%20Framework-512BD4?style=flat-square&logo=dotnet&logoColor=white) ![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white) ![JWT](https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white)

## Özellikler

- Ürün ve kategori uç noktaları
- JWT ile kayıt ve giriş
- Autofac ile AOP: doğrulama ve önbellek yönetimi
- Merkezi hata yakalama katmanı
- İş kurallarını ayrı ve okunur parçalar hâlinde çalıştıran `BusinessRules`

## Kurulum

```bash
git clone https://github.com/Oguzhaniscn1/Kodlamaio.git
cd "Kodlamaio"
dotnet user-secrets set "TokenOptions:SecurityKey" "$(openssl rand -hex 64)" --project WebAPI
dotnet run --project WebAPI --launch-profile https
```

Swagger arayüzü: `https://localhost:7037/swagger`

LocalDB üzerinde Microsoft'un örnek `Northwind` veritabanı kurulu olmalıdır.

> Bağlantı ayarı SQL Server LocalDB kullanır, bu yüzden varsayılan hâliyle Windows gerekir. Başka bir ortamda bağlantı cümlesini kendi SQL Server adresinle değiştir.
