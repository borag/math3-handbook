---
title: Notlar
source: content/T4-elliptic-curves/07-cryptography/notes.md
source_hash: "b98e370b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Diffie ve Hellman, anahtarların açık bir kanalda değişimini 1976'da $(\mathbb{Z}/p\mathbb{Z})^\times$ grubunda önerdi [@diffie1976]. Miller [@miller1986] ve Koblitz [@koblitz1987], 1985'te birbirinden bağımsız olarak bunun yerine eğri gruplarını önerdi. Miller, indeks hesabının bir eğri üzerinde bilinen bir benzerinin olmadığına dikkat çekti.

Lenstra 1985'te çarpanlara ayırmanın eliptik eğri yöntemini buldu ve 1987'de yayımladı [@lenstra1987]. Yöntem Pollard'ın $p - 1$ yönteminden doğdu: $(\mathbb{Z}/p\mathbb{Z})^\times$ grubunun yerine, mertebesi değişen bir eğri grubu kondu. Montgomery yöntemi kullanışlı hâle getirdi [@montgomery1987]. $By^2 = x^3 + Ax^2 + x$ eğrilerini, $x$-koordinatları üzerinde çalışan merdiveni ve mertebede bir büyük asala izin veren ikinci bir aşamayı o getirdi. Brent de ECM için ikinci bir aşama verdi, Pollard'ın $p - 1$ yönteminde ise zaten bir ikinci aşama vardı.

Goldwasser ve Kilian asallık ispatlarını 1986'da duyurdu, tam makale 1999'da çıktı [@goldwasser1999]. Atkin ve Morain nokta sayımının yerine karmaşık çarpımlı eğrileri koydu. Yöntemleri, binlerce basamaklı sayıların asallığını ispatlar [@atkin1993]. Bernstein, hızlı ve güvenli değişim için Curve25519'u 2006'da tasarladı [@bernstein2006]. NIST eğrileri ve ECDSA, FIPS 186'da belirlenmiştir [@fips1864]. FIPS 186-4 2024'te yürürlükten kaldırıldı ve yerine P-256'yı ve ECDSA'yı koruyan FIPS 186-5 geldi.

## Buradan nereye

Bölüm 10, Atkin ve Morain'in kullandığı karmaşık çarpımlı eğrileri sınıf polinomlarından kurar. Bölüm 12, bu bölümdeki $L_x[\alpha, c]$ ile hiçbir ilgisi olmayan $L$-fonksiyonlarına döner. C9, kriptografiyi bütün ayrıntısıyla işler: güvenlik ispatları, eşleşmeler ve kuantum bilgisayarlarla yapılan saldırılar. Shor algoritması, bir eğri üzerindeki ayrık logaritmayı kuantum bilgisayarda polinom zamanda çözer. Bu yüzden eğriler, RSA gibi, kafeslere dayanan şemalarla değiştirilmektedir.

## Başka kitaplar

[@washington2008, Bölüm 5 ile 7 arası], eğriler üzerindeki ayrık logaritmayı, Weil eşleşmesiyle yapılan saldırıları, ECM'yi ve ECPP'yi bu bölümün düzeyinde ele alır. [@crandall2005, Bölüm 7], ECM'yi, ECPP'yi ve hızlı aritmetiği hesaplama tarafından, uygulamaya ilişkin pek çok ayrıntıyla işler. [@knuth1997, Kısım 3.1], rastgele dönüşümleri ve dolayısıyla rho yöntemini çözümler.

Mathlib'de [@mathlib2026] bir eğrinin noktaları `WeierstrassCurve.Affine.Point` yapısını oluşturur ve bu bir `AddCommGroup`'tur. Böylece $nP$, `nsmul` ile `n • P` olur. Jacobi koordinatları `WeierstrassCurve.Jacobian.Point` ile verilir. Bu bölümdeki ECM ve ECPP teoremleri henüz Mathlib'de yoktur.

## Bağlantılar

T1, Bölüm 1 ardışık kare almayı verir (@alg:zn-power-mod). T1, Bölüm 2, $(\mathbb{Z}/p\mathbb{Z})^\times$ içinde Diffie-Hellman'ı ve bebek adımları ile dev adımları verir (@alg:ord-bsgs). T1, Bölüm 11, Pollard'ın $p - 1$ ve rho yöntemlerini (@alg:prt-pollard-p-1, @alg:prt-pollard-rho) ve Pocklington testini (@thm:prt-pocklington) verir. F1, Bölüm 9, RSA'yı verir (@prop:pc-rsa-correct). D12, çalışma sürelerini, Kısım 7.7'nin kullandığı gibi, kelime RAM üzerinde ölçer. C9, kriptografi üzerine olan sonraki cilttir.
