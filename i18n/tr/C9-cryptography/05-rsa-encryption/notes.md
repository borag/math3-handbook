---
title: Notlar
source: content/C9-cryptography/05-rsa-encryption/notes.md
source_hash: "d3b60fac"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Diffie ve Hellman açık anahtarlı kriptografiyi 1976'da önerdiler [@diffie1976]. Bir anahtar üzerinde anlaşmak için bir yöntem verdiler, ama şifreleme için bir şema vermediler. İlk şemayı 1978'de Rivest, Shamir ve Adleman, doğruluğunun Euler teoreminden gelen ispatıyla birlikte verdiler [@rivest1978]. Rabin, Ocak 1979 tarihli bir raporda $N$ modülünde karelerin tersini almanın $N$'yi çarpanlara ayırmak kadar zor olduğunu gösterdi [@rabin1979]; bu, RSA'da hâlâ eksik olan türden bir ispattır. Goldwasser ve Micali 1984'te anlamsal güvenliği tanımladılar ve bunun ispatı olan ilk şemayı karesel kalanlardan kurdular [@goldwassermicali1984].

Küçük üslere saldırılar bundan sonra geldi. Håstad, birkaç kullanıcıya birbiriyle ilişkili biçimlerde gönderilen mesajları ele aldı [@hastad1988], Wiener ise küçük gizli üsleri sürekli kesirlerle buldu [@wiener1990]. Coppersmith'in $N$ modülünde küçük kökler için yöntemi 1997'de geldi [@coppersmith1997]. Boneh'in 1999 tarihli derlemesi, Wiener teoreminin bir ispatı ve Coppersmith yönteminin bir taslağıyla birlikte bu saldırıları bir araya getirir [@boneh1999].

Bellare ve Rogaway 1994'te OAEP'yi önerdiler ve rastgele kâhin modelinde anlamsal güvenli olduğunu ispatladılar [@bellarerogaway1994]. Bleichenbacher 1998'de, PKCS #1 v1.5'in daha eski dolgusunun, yalnızca bir şifreli metnin doğru biçimde olup olmadığını öğrenen bir saldırgana yenildiğini gösterdi [@bleichenbacher1998]. Shoup 2001'de, onların seçilmiş şifreli metinler için argümanında, genel bir tuzak kapılı permütasyon için hiçbir kara kutu ispatının kapatamayacağı bir boşluk olduğunu gösterdi ve OAEP+'yı önerdi [@shoup2001]. Aynı yıl Fujisaki, Okamoto, Pointcheval ve Stern, RSA-OAEP'nin rastgele kâhin modelinde, RSA varsayımı altında, seçilmiş şifreli metinler altında güvenli olduğunu ispatladılar; dergi sürümü 2004'te çıktı [@fujisaki2004].

Karesel elek Pomerance'a aittir [@shoup2008, Kısım 15.5] ve 1996 tarihli makalesi karesel eleğin ve sayı cismi eleğinin tarihini anlatır [@pomerance1996]. RSA-129 Nisan 1994'te karesel elekle, yaklaşık 600 gönüllünün bilgisayarlarında çarpanlara ayrıldı [@atkins1995]. Sonra yerini sayı cismi eleği aldı: 2009'da RSA-768 [@kleinjung2010], 2019 ve 2020'de RSA-240 ve RSA-250 [@boudot2020]. Aynı ekip 2022'de son durumu derler [@boudot2022]. Shor'un algoritması 1994'te bir konferansta, 1997'de bir dergide yayımlandı [@shor1997].

## Buradan nereye

Bölüm 6 açılış sorusunu farklı bir yolla cevaplar: Diffie ve Hellman'ın yöntemiyle iki kişi bir anahtar üzerinde anlaşır ve zor problem ayrık logaritmadır. Bir kuantum bilgisayarda Shor'un algoritması o problemi de çözerdi [@shor1997]. Bölüm 7 ayrık logaritmayı bir eliptik eğrinin noktalarının grubuna taşır. Bölüm 8 bu bölümün tuzak kapılı permütasyonunu öbür yönde kullanır: $d$'nin sahibi imzalar, herkes $e$ ile kontrol eder.

@prop:rsac-coppersmith önermesinin ispatı, bu bölümün ele almadığı kafes indirgemesini kullanır. Boneh'in derlemesi onun bir taslağını verir [@boneh1999]. Bölüm 11, güvenliği çarpanlara ayırmaya dayanmayan, @def:rsac-kem anlamında anahtar kapsülleme mekanizmaları kurar. Ağustos 2024 tarihli ML-KEM standardı böyle bir mekanizmadır ve güvenliği kafesler hakkındaki problemlere dayanır [@fips203]. @sec:rsac-factoring kısmındaki kuantum bilgisayar, el kitabının daha sonraki bir cildinde ele alınır.

## Başka kitaplar

[@katzlindell2020, Bölüm 9, 10, 12 ve 15] RSA varsayımını, karesel elekle birlikte çarpanlara ayırma algoritmalarını, hibrit şemalarla birlikte açık anahtarlı şifrelemenin tanımlarını ve Goldwasser ile Micali'nin ve Rabin'in şemalarını verir. [@bonehshoup2023, Bölüm 10, 11 ve 12] açık anahtarlı kriptografinin araçlarını, açık anahtarlı şifrelemeyi ve seçilmiş şifreli metinler altında güvenliği ele alır. Kısım 12.3'ü RSA mekanizmasının bir şifreyle birlikte güvenliğini ispatlar, Kısım 12.8.4'ü OAEP hakkındaki sonucu ifade eder. Bölüm 16'sı sayılar teorisi varsayımlarına saldırıları ele alır. [@shoup2008, Bölüm 15] karesel eleğin sezgisel maliyetini türetir.
