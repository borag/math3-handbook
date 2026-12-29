---
title: "Bağlantı: doğrusal cebir ve kayan noktalı sayılar"
source: content/N24-integral-equations/12-numerical-methods/10-nyst-link-c3.md
source_hash: "d84eb25a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım bölümü, C1 ve C3 ciltlerindeki sayısal doğrusal cebire bağlar. Sonraki hiçbir şey ona dayanmaz.

Bir integral denklem bir doğrusal sistemle biter. C1 ve C3 böyle sistemleri nereden geldiklerini sormadan ele alır. Burada sistemin nereden geldiğini biliyoruz ve bu, genel bir matris için zor olan üç soruyu cevaplar. Yuvarlama kaç basamağı yok eder? Bir yineleme kaç adım gerektirir? Yoğun bir matrisin maliyeti nedir?

## Koşul sayısı denklemin bir özelliğidir {#sec:nyst-link-condition link=C3}

Bilgisayar her sayıyı en çok $1.1 \cdot 10^{-16}$ bağıl hatayla saklar. Bir sistemin elemanlarının bağıl hataları $\varepsilon$ ise, matrisin [[condition-number|koşul sayısı]] $\kappa$ olmak üzere, çözümün bağıl hatası en çok $\frac{2 \varepsilon \kappa}{1 - \varepsilon \kappa}$'dır (@thm:cond-perturbation). Demek ki $\kappa = 10^k$ olan bir sistem, on altı basamağın yaklaşık $k$'sini yitirebilir.

Bir integral denklemden gelen bir matris için $\kappa$'nın büyüklüğü denklemin türüne bağlıdır ve üç durum gördük. Tabloda maksimum normundaki koşul sayıları vardır.

| denklem | matris | $\kappa$ | değerler |
| --- | --- | --- | --- |
| ikinci tür | @sec:nyst-opening kısmının $I - A$'sı, Gauss kuralları | 5.05, 6.28, 6.47 | $n = 4$, 8, 10 |
| birinci tür, logaritma | elips üzerinde @alg:nyst-symm | 18.2, 50.4, 1001 | $N = 16$, 48, 1000 |
| birinci tür, pürüzsüz çekirdek | @sec:nyst-opening kısmının $A$'sı, $I$ olmadan | $2.6 \cdot 10^4$, $1.4 \cdot 10^{12}$, $2.6 \cdot 10^{16}$ | $n = 4$, 8, 10 |

Birinci satırda sayılar, @prop:nyst-system ve @thm:nyst-anselone gereğince, bütün $n$'ler için sınırlıdır. İkinci satırda $N$ gibi büyürler, çünkü operatörün tersi bir türev alır. Üçüncü satırda on düğüm bütün basamakları yitirmek için yeterlidir. Oradaki çekirdek analitiktir, dolayısıyla tekil değerleri her geometrik diziden daha hızlı azalır (@sec:hske-analytic) ve tersinin onlara bölmesi gerekir. Daha çok düğüm yardımcı olmaz. Denklem bir düzenlileştirme gerektirir (@sec:hske-tikhonov).

## Hangi matrisler GMRES için iyidir {#sec:nyst-link-gmres link=C3}

[GMRES]{.idx} yöntemi (@alg:gmr-gmres), matriste küçük olan bir polinom bulur. İyi koşullu bir özvektör tabanı olan bir matris için polinomun bütün özdeğerlerde küçük olması yeterlidir (@thm:gmr-diagonalizable). Ama özdeğerler her şeyi söylemez. Greenbaum, Pták ve Strakoš'un bir teoremi gereğince, sıfırdan farklı özdeğerlerin her seçimi için, azalan her artık dizisi ortaya çıkar (@thm:gmr-any-curve). Döngüsel kaydırma için son adıma kadar hiçbir şey olmaz (@prop:gmr-stagnation).

Nyström yönteminin $I - A$ matrisleri bu kötü türden değildir. @thm:nyst-krylov gereğince tek bir polinom hepsinde küçüktür ve ispat için özvektörler gerekmez. C3'ün diliyle, böyle bir matris $I$ artı düşük ranklı bir matrise yakındır. C3'teki bir ön koşullandırıcının amacı bir sistemi bu biçime getirmektir. Kısmi diferansiyel denklemler için bu, emek ister. İkinci türden bir integral denklem baştan bu biçimdedir ve bu, bir diferansiyel denklemi sınırına indirgemek için bir nedendir.

## Yoğun bir matrisin bedeli {#sec:nyst-link-dense link=C1}

Yok etme, daha küçük terimler dışında, $\frac23 N^3$ işlem gerektirir (@prop:dls-flops). $N = 10^5$ için bu $6.7 \cdot 10^{14}$'tür. Saniyede $10^{10}$ işlem yapan bir işlemciye 18 saatten çok süre gerekir ve matris 80 gigabayt yer tutar. Aynı bölgedeki bir diferansiyel denklemin çok daha fazla bilinmeyeni vardır, ama matrisinin her satırında yalnızca birkaç elemanı vardır.

Bir integral denklemin matrisinin başka türden bir basitliği vardır: uzak yerler için bloklarının sayısal rankı düşüktür. Birim karede 1000 rastgele $z_i$ noktası ve merkezinin birinci merkeze uzaklığı 2 olan bir birim karede 1000 rastgele $\zeta_j$ noktası alın. Elemanları $\log |z_i - \zeta_j|$ olan matrisin bir milyon elemanı vardır. Ama tekil değerlerinin yalnızca 4 tanesi, en büyüğünün $10^{-3}$ katından büyüktür. $10^{-6}$ için sayı 9, $10^{-10}$ için 16'dır. Her karede 250 noktayla sayılar hemen hemen aynıdır. @thm:eckart-young gereğince bu sayılar, en iyi yaklaşımların gerektirdiği ranklardır. @sec:nyst-multipole kısmının açılımları, karmaşık sayılarla, rankı $p + 1$ olan matrisleri açık formüllerle verir.

Düşük rankı, çekirdek için hiçbir formül olmadan kullanan yöntemler vardır. Bunlar her uzak bloğun düşük ranklı bir yaklaşımını onun birkaç satırından ve sütunundan bulur ve yaklaşık bir ters de hesaplayabilir. Planlanan C26 Rastgeleleştirilmiş Sayısal Doğrusal Cebir cildi bunları ele alır.
