---
title: Notlar
source: content/T1-elementary-number-theory/11-primality-factoring/notes.md
source_hash: "2e93a04c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Sarrus, 1820'de 341'in 2 tabanına göre bir sahte asal olduğunu buldu. Bu, $2^{n-1} \equiv 1 \pmod n$ koşulunun asalları belirlediği yolundaki eski inanca aykırıydı [@sarrus1820]. Korselt ölçütünü 1899'da ortaya koydu [@korselt1899]. Carmichael 1910'da 561'i ve başka örnekleri buldu [@carmichael1910]. Alford, Granville ve Pomerance 1994'te sonsuz sayıda Carmichael sayısı olduğunu ispatladı [@alford1994].

Lucas 1876'da $M_{127}$'nin asal olduğunu elle ispatladı. 1878 tarihli makalesi, $n - 1$'in çarpanlarına ayrıldığı $n$ sayıları için testi ve Mersenne sayıları için testi içerir [@lucas1878]. Pépin, Fermat sayıları için testini 1877'de verdi [@pepin1877]. Lehmer, Mersenne testine 1930'da son biçimini verdi [@lehmer1930]. Robinson testi 1952'de bir bilgisayarda çalıştırdı. Pocklington'ın testi 1914 tarihlidir [@pocklington1914].

Rastgele tabanlar kullanan testler 1970'lerde geldi. Miller'ın 1976 tarihli testi, genelleştirilmiş Riemann hipotezi altında deterministiktir [@miller1976]. Solovay ve Strassen testlerini 1977'de yayımladı [@solovay1977]. Rabin ve Monier, dörtte birlik sınırı 1980'de ispatladı [@rabin1980; @monier1980]. Jaeschke ve daha sonra Sorenson ile Webster, ilk asal tabanlara göre en küçük güçlü sahte asalları buldu [@jaeschke1993; @sorenson2017]. Agrawal, Kayal ve Saxena 2002'de polinom zamanda çalışan deterministik bir test buldu [@agrawal2004].

Pollard, $p - 1$ yöntemini 1974'te, rho yöntemini 1975'te verdi [@pollard1974; @pollard1975]. Pomerance'ın karesel kalburu ve 1990'ların sayı cismi kalburu bunları izledi. Pomerance bunu [@pomerance1996] içinde anlatır. Rivest, Shamir ve Adleman RSA'yı 1978'de yayımladı [@rivest1978]. Meydan okuma sayıları 1991'den 2020'ye kadar çarpanlarına ayrıldı ve RSA-250'ye ulaşıldı [@boudot2020]. Shor'un kuantum algoritması 1994'te ortaya çıktı [@shor1997]. NIST, FIPS 203 standardını Ağustos 2024'te yayımladı [@fips203].

## Buradan nereye

Birimsel elemanların mertebeleri ve Çin kalan teoremi, bu bölümdeki her testi taşır. T4 eliptik eğrileri getirir. Bunlar, bir $p$ asal çarpanını yalnızca $p$'ye bağlı bir sürede bulan bir çarpanlara ayırma yöntemi verir. Ayrıca $n \pm 1$ için işe yarar çarpanı olmayan sayıların asallık ispatlarını da verir. C9 kriptografiyi işler: RSA için dolgu, imzalar, ayrık logaritmalar ve FIPS 203'ün arkasındaki kafesler. Lucas-Lehmer testindeki $X$ halkası, $q^2$ elemanlı bir sonlu cismin ilk örneğidir. A3 bunu genel olarak kurar.

## Başka kitaplar

[@crandall2005], bu bölümdeki bütün testleri ve çarpanlara ayırma yöntemlerini kapsar. Karesel kalbur ve sayı cismi kalburu da içindedir, Rabin ve Monier sınırının ispatı eksiksizdir. [@knuth1997], aritmetiğin maliyetini, Miller-Rabin testini ve Pollard'ın rho yöntemini çözümler. [@irelandrosen1990] ve [@hardy2008], Fermat ve Mersenne sayılarını işler.
