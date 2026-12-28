---
title: "Kongrüent sayılar ve Tunnell teoremi"
source: content/T4-elliptic-curves/11-congruent-numbers/index.md
source_hash: "1ff4830a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Hangi doğal sayılar, kenarları rasyonel olan dik üçgenlerin alanıdır? 3, 4, 5 üçgeninin alanı 6'dır. Alanı 5 ve 7 olan üçgenlerin kenarlarında kesirler vardır ve @fig:cnum-opening üçünü de aynı ölçekte çizer. Böyle hiçbir üçgenin alanı 1, 2 ya da 3 değildir.

::: figure fig:cnum-opening {fig=t4-cnum-opening width=0.95}
Kenarları $3/2$, $20/3$, $41/6$ (alanı 5), $3$, $4$, $5$ (alanı 6) ve $35/12$, $24/5$, $337/60$ (alanı 7) olan dik üçgenler, aynı ölçekte çizilmiştir. Alanı $n$ olan her üçgenin altında $(c/2)^2 - n$, $(c/2)^2$, $(c/2)^2 + n$ kareleri yazılıdır: $31/12$, $41/12$, $49/12$ sayılarının kareleri; $1/2$, $5/2$, $7/2$ sayılarının kareleri; $113/120$, $337/120$, $463/120$ sayılarının kareleri.
:::

Soru bin yıldan daha eskidir ve Aralık 2026 itibarıyla hakem değerlendirmesinden geçmiş tam bir yanıtı yoktur. Bu bölüm onu bir eliptik eğri, yani $y^2 = x^3 - n^2x$ eğrisi hakkında bir soruya dönüştürür. Alanı $n$ olan bir üçgen, bu eğrinin $y \neq 0$ olan bir noktasıyla aynı şeydir ve $n$ ancak ve ancak rank pozitifse kongrüenttir. Eğrinin burulması her zaman mertebesi en çok 2 olan dört noktadır, bu yüzden bir üçgen sonsuz çoklukta üçgen verir.

Sonra önceki bölümlerin araçları buluşur. $\mathbb{F}_p$ üzerinde nokta saymak, bu eğrilerin her birinin $y^2 = x^3 - x$ eğrisinin bir burgusu olduğunu gösterir. Kök numarası, $n \equiv 5, 6, 7 \pmod 8$ olan her $n$'nin kongrüent olduğunu öngörür. Tunnell teoremi soruyu iki elipsoit üzerindeki tam sayı noktalarının sayımına dönüştürür ve Bölüm 5'teki inişin başarısız olduğu $n = 17$ durumunu çözer.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- alanı $n$ olan dik üçgenler ile $y^2 = x^3 - n^2x$ eğrisinin noktaları arasında, kesin aritmetikle, iki yönde de geçiş yapmak;
- $n$'nin ancak ve ancak eğrinin rankı pozitifse kongrüent olduğunu ve eğrinin burulmasının mertebesinin 4 olduğunu ispatlamak;
- $y^2 = x^3 - n^2x$ eğrisinin $\mathbb{F}_p$ üzerindeki noktalarını, $y^2 = x^3 - x$ için bilinen sayıdan ve bir Legendre sembolünden saymak;
- verilen bir $n$ için Tunnell'in sayılarını hesaplamak ve bunları $n$'nin kongrüent olmadığını ispatlamak için kullanmak;
- kongrüent sayılar hakkındaki hangi sonuçların ispatlandığını, hangilerinin bir sanı altında ispatlandığını ve hangilerinin açık olduğunu söylemek.

## Ön koşullar

T1, Bölüm 9'dan [[congruent-number|kongrüent sayılar]] (@sec:dio-descent), Fermat'nın dik üçgen teoremi (@thm:dio-right-triangle) ve Pisagor üçlüleri (@thm:dio-pythagorean) gerekir. T1'den ayrıca [[legendre-symbol|Legendre sembolü]] (@def:qres-legendre) ve aritmetik dizilerdeki asallar hakkındaki Dirichlet teoremi (@thm:cheb-dirichlet) gerekir.

Bölüm 3'ten Nagell-Lutz teoremi (@thm:tors-nagell-lutz) ve [[reduction-of-curve|$p$ modülünde indirgeme]] (@thm:tors-reduction-injective) gerekir. Bölüm 4'ten [[rank-of-elliptic-curve|rank]] (@def:mord-rank) gerekir. Bölüm 5'ten $y^2 = x^3 - n^2x$ eğrisinin 2-inişi (@sec:tdsc-examples) ve [[selmer-group|Selmer grubu]] (@sec:tdsc-selmer) gerekir. Bölüm 6'dan $y^2 = x^3 - x$ eğrisinin nokta sayısı (@prop:ecff-x3-minus-x) gerekir.

A1'den [[quadratic-form|kuadratik formlar]] gerekir. N5, Bölüm 12'den [[theta-function|teta fonksiyonu]] (@def:gz-theta) gerekir; Kısım 11.5 onu yalnızca Tunnell'in sayılarının nereden geldiğini açıklamak için kullanır.
