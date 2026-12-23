---
title: "Aritmetik dizilerdeki asallar"
source: content/T3-analytic-number-theory/05-primes-in-progressions/index.md
source_hash: "34214b54"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sayıları, her turda sekiz sayı olacak biçimde, sekiz ışınlı bir sarmal üzerine yazın. O zaman bir ışın, 8 modülünde bir sınıftır. @fig:anpr-opening içinde 400'den küçük asallar işaretlidir. 2 asalından sonra hepsi, tek sayıların bulunduğu dört ışın üzerindedir.

::: figure fig:anpr-opening {fig=t3-anpr-opening width=0.7}
Sekiz ışınlı bir sarmal üzerinde 400'den küçük asallar; 8 modülündeki her sınıf için bir ışın vardır. İşaretler 1, 3, 5 ve 7 sınıflarını gösterir: daireler, kareler, eşkenar dörtgenler ve üçgenler. 2 asalı, çift sayıların bulunduğu bir ışın üzerindeki biricik asaldır.
:::

1, 3, 5 ve 7 sınıflarında 400'den küçük sırasıyla 15, 20, 22 ve 20 asal vardır. $10^6$'ya kadar bu sayılar 19 552, 19 653, 19 623 ve 19 669'dur. Bu dört liste sonsuza kadar sürer mi, uzunlukları da hep birbirine yakın kalır mı?

Dirichlet 1837'de böyle hiçbir listenin sona ermediğini ispatladı. İspatı soruyu tek bir noktaya taşır: Bölüm 4'teki her $\chi \ne \chi_0$ karakterinin bir $L(s, \chi)$ fonksiyonu vardır ve $L(1, \chi) \ne 0$ olduğu gösterilmelidir. Gerçek karakterler için bu, yeni bir fikir gerektirir ve $L(1, \chi)$ için açık bir alt sınır ispatlıyoruz.

Sonra sayıyoruz. $q$ ile aralarında asal olan sınıfların asallardaki payı limitte aynıdır. Ama aralarındaki küçük farklar rastgele değildir: tablolarımızda, içinde kare bulunmayan sınıflar zamanın büyük bölümünde öndedir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- her şeyin neden $L(1, \chi)$ sayılarına bağlı olduğunu söylemek;
- karmaşık ve gerçek karakterler için $L(1, \chi) \ne 0$ olduğunu ispatlamak;
- Dirichlet teoremini, $\frac{\log p}{p}$'nin bir sınıf üzerinden toplamıyla ispatlamak;
- bir sınıf için asal sayı teoremini çıkarmak;
- asalların karelerinin bazı sınıfları neden geride bıraktığını açıklamak;
- Legendre sembolleri verilmiş asallar bulmak;
- asalları bir elekle sınıflara göre saymak.

## Ön koşullar

Bölüm 4'ten karakterlerin diklik bağıntıları (@thm:anch-orthogonality), Pólya ve Vinogradov'un eşitsizliği (@thm:anch-polya-vinogradov) ve $L(s, \chi)$'nin ilk özellikleri (@prop:anch-l-basic, @prop:anch-continuation) gerekir. Bölüm 1 kısmi toplamayı, Landau lemmasını (@thm:ands-landau) ve Mertens teoremlerini (@thm:ands-mertens) verir. Kısım 5.6, Bölüm 3'teki Tauber teoremini (@thm:anpt-tauberian) kullanır. $p$ harfi her zaman bir asaldır ve $q \ge 1$ modüldür.
