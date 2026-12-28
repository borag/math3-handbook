---
title: Notlar
source: content/C9-cryptography/04-hash-functions/notes.md
source_hash: "10aac5c7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Carter ve Wegman özet fonksiyonlarının evrensel ailelerini 1979'da ortaya koydular [@carter1979] ve 1981'de bunlardan, süresi sınırlanmamış saldırganlara karşı güvenli kodlar kurdular [@wegman1981]. Merkle ve Damgård'ın her biri 1989'da, çakışmaya dirençli bir sıkıştırma fonksiyonunun herhangi uzunluktaki metinler için çakışmaya dirençli bir özet fonksiyonu verdiğini gösterdi [@merkle1989; @damgard1989]. Merkle aynı yıl, birçok mesajı herkese açık tek bir değerle imzalamanın bir yolu olarak özet ağaçlarını yayımladı [@merkle1989b].

Bellare, Canetti ve Krawczyk 1996'da HMAC'i bir güvenlik ispatıyla birlikte önerdiler [@bellarecanettikrawczyk1996]; Şubat 1997 tarihli RFC 2104 ayrıntıları sabitledi [@rfc2104]. Makalelerinin Haziran 1996 tarihli tam sürümü, $\texttt{36}$ baytlarından oluşan bloğa opad, $\texttt{5c}$ baytlarından oluşan bloğa ipad der [@bellarecanettikrawczyk1996]. RFC 2104 ve bu bölüm adları ters biçimde kullanır; standardı RFC belirler [@rfc2104, Kısım 2]. Bellare ve Rogaway rastgele kâhin modelini 1993'te ifade ettiler [@bellarerogaway1993]. Canetti, Goldreich ve Halevi 2004'te bazı şemaların modelde güvenli, her gerçeklemede ise güvensiz olduğunu gösterdiler [@canettigoldreichhalevi2004].

Joux, Merkle-Damgård zincirinin çoklu çakışmalarını 2004'te buldu [@joux2004b]. Wang ve ortak yazarları MD5'in çakışmalarını 2005'te yayımladı [@wang2005], Stevens ve ortak yazarları ise SHA-1'in ilk çakışmasını 2017'de yayımladı [@stevens2017]. NIST, Kasım 2007'den Ekim 2012'ye kadar yeni bir özet fonksiyonu için herkese açık bir yarışma yürüttü ve Keccak'ı seçti; Ağustos 2015 tarihli FIPS 202 onu SHA-3 yaptı [@fips202, Kısım 1]. NIST, GCM'yi Kasım 2007'de standartlaştırdı [@dworkin2007]. Haziran 2018 tarihli RFC 8439, ChaCha20-Poly1305'i [@rfc8439], Haziran 2013 tarihli RFC 6962 ise Merkle ağaçlı herkese açık sertifika günlüklerini betimler [@rfc6962].

Boneh ve Shoup, GCM'nin son bloğundaki iki uzunluğu bayt cinsinden yazar [@bonehshoup2023, Kısım 9.7]. Standart onları bit cinsinden yazar [@dworkin2007, Kısım 7.1]; @alg:hmsg-gcm ve bu bölümün, testleri Go'nun `crypto/cipher` paketiyle uyuşan paketi de öyle yapar.

## Buradan nereye

Bölüm 8 mesajın yerine mesajın özetini imzalar, bu yüzden özet fonksiyonunun bir çakışması taklit bir imza verirdi. Oradaki ispatların bazıları Kısım 4.7'deki rastgele kâhin modelini kullanır. Bir ağdaki protokoller verilerini Kısım 4.8'deki gibi doğrulamalı şifrelemeyle gönderir. Örneğin TLS 1.3 her kaydı bu türden bir şifreyle şifreler ve nonce'u 64 bitlik bir sıra numarasından alır [@bonehshoup2023, Kısım 9.8]. Bu bölümde iki taraf gizli bir anahtarı paylaşır. Bölüm 5, hiç karşılaşmamış iki tarafın böyle bir anahtar üzerinde nasıl anlaştığını gösterir.

## Başka kitaplar

[@katzlindell2020, Bölüm 4, 5 ve 6] kodları, doğrulamalı şifrelemeyi ve özet fonksiyonlarını tam ispatlarla ele alır; bunların arasında sabit tek bir uzunluktaki mesajlar için CBC-MAC'in güvenliği de vardır. [@bonehshoup2023, Bölüm 6-9] bu bölümün kodları, Carter-Wegman yapısı ve GCM için kesin sınırlar verir. [@flajolet2009] doğum günü problemini ve rastgele dönüşümlerin biçimini, yani rho yönteminin kuyruğunu ve döngüsünü çözümler. [@fips180] ve [@fips202] standartları SHA-256 ve SHA-3'ü test değerleriyle birlikte tanımlar.
