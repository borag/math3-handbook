---
title: "Kuvvet yasaları ve log-log çizimler"
source: content/S24-precalculus/11-fitting-models/03-fit-power-laws.md
source_hash: "013e02a3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Açılış sorusundaki gezegenlere dönelim. Uzaklıkları $a$ eşit adımlarla artmaz, bu yüzden tablodaki farklar ve oranlar pek bir şey söylemez. $\frac{T}{a}$ oranları $0.62$, $0.85$, $1$, $1.23$, $2.28$ ve $3.09$'dur, yani $T$, $a$ ile orantılı değildir. Her iki niceliğin logaritmasını alınca kural ortaya çıkar.

## Kuvvet modelleri

::: definition def:fit-power-model (Kuvvet modeli)
$a > 0$ ve $k$ sabitleri olmak üzere $x > 0$ için şu biçimdeki bir fonksiyona **kuvvet modeli** denir:
$$ y = a\,x^k \qquad \text{koşul: } x > 0, $$
$k$ sayısı modelin *üssü*dür ve negatif ya da kesir olabilir.
:::

@sec:twf-powers kısmındaki kuvvet fonksiyonları, $a = 1$ olan kuvvet modelleridir. Bir karenin alanı $A = s^2$ ve bir kürenin hacmi $V = \frac43\pi r^3$, sırasıyla $k = 2$ ve $k = 3$ olan kuvvet modelleridir. Bir sarkacın salınım süresi, uzunluğun $k = \frac12$ olan kuvvet modelidir. Bir lambadan $r$ uzaklıktaki ışığın şiddeti, @sec:fit-laws kısmında gösterildiği gibi, $r$'nin $k = -2$ olan kuvvet modelidir.

Kuvvet modelinin kendine özgü bir testi vardır. Üstel model, $x$'e sabit bir miktar *eklediğimizde* $y$'yi sabit bir çarpanla çarpar. Kuvvet modeli ise $x$'i sabit bir çarpanla *çarptığımızda* $y$'yi sabit bir çarpanla çarpar.

::: proposition prop:fit-scaling (Kuvvet modelinde ölçekleme)
$y = a\,x^k$ ve $t > 0$ olsun. $x$, $t$ ile çarpılırsa $y$, $x$'in değeri ne olursa olsun $t^k$ ile çarpılır. Özel olarak, $x$'i iki katına çıkarmak $y$'yi $2^k$ ile çarpar.
:::

::: proof
Üs kurallarına göre $a\,(tx)^k = a\,t^k x^k = t^k \cdot a\,x^k$ olur.
:::

Dolayısıyla $x$ değerleri $1, 2, 4, 8$ gibi bir geometrik dizi oluşturan bir tabloda, kuvvet modelinin $y$ değerleri de bir geometrik dizi oluşturur. $y = 2x^3$ için bu değerler $2, 16, 128, 1024$'tür: $x$'in her iki katına çıkışı $y$'yi 8 ile çarpar.

## Log-log çizim

::: definition def:fit-loglog (Log-log çizim)
$(x_1, y_1), \dots, (x_n, y_n)$, her $x_i > 0$ ve her $y_i > 0$ olan veriler olsun. Verilerin **log-log çizimi**, $(\log x_i, \log y_i)$ noktalarının çizimidir. İki eksen de logaritma taşır.
:::

::: theorem thm:fit-loglog (Kuvvet modelleri log-log çizimde doğrudur)
$a > 0$ olsun. $x > 0$ olan $(x, y)$ noktaları, ancak ve ancak $(\log x, \log y)$ noktaları $c = \log a$ olmak üzere $Y = kX + c$ doğrusu üzerinde ise $y = a\,x^k$ kuvvet modelinin grafiği üzerinde yer alır. Tersine, bu noktalar $Y = kX + c$ doğrusu üzerindeyse $y = 10^c\,x^k$ olur.
:::

::: proof
Çarpım ve kuvvet kurallarına göre $\log\left(a\,x^k\right) = \log a + k\log x$ olur. Yani $y = a\,x^k$ eşitliği, $X = \log x$, $Y = \log y$ ve $c = \log a$ ile $Y = kX + c$ verir. Tersine, $\log y = k\log x + c$ ise $y = 10^{k\log x + c} = 10^c \cdot \left(10^{\log x}\right)^k = 10^c\,x^k$ olur.
:::

Doğrunun eğimi $k$ üssüdür. Doğrunun $X = 0$ yani $x = 1$ noktasındaki yüksekliği ise $\log a$'dır. @fig:fit-powers içindeki resim beş kuvvet fonksiyonunu gösteriyor. Sıradan eksenlerde bunlar $(1, 1)$ noktasından geçen eğrilerdir. Log-log çizimde ise orijinden geçen doğrulardır ve eğimleri üsleridir.

::: figure fig:fit-powers {fig=s24-fit-powers width=0.9}
(a) $x^{-1}$, $x^{1/2}$, $x$, $x^2$ ve $x^3$ fonksiyonlarının grafiklerinin hepsi $(1, 1)$ noktasından geçer. (b) Log-log çizimde her biri orijinden geçen bir doğrudur ve eğimi $-1$, $\frac12$, 1, 2 ya da 3'tür.
:::

## Kepler'in üçüncü yasası

::: example ex:fit-kepler (Log-log çizimde gezegenler)
Altı gezegenin uzaklıklarının ve periyotlarının logaritmaları şöyledir.

| gezegen | Merkür | Venüs | Dünya | Mars | Jüpiter | Satürn |
|---|---|---|---|---|---|---|
| $\log a$ | $-0.412$ | $-0.141$ | 0 | 0.183 | 0.716 | 0.979 |
| $\log T$ | $-0.618$ | $-0.211$ | 0 | 0.274 | 1.074 | 1.469 |

Merkür ile Satürn'den geçen doğrunun eğimi şudur:
$$ k = \frac{1.469 - (-0.618)}{0.979 - (-0.412)} = \frac{2.087}{1.391} = 1.500. $$
Dünya orijindedir, yani doğru $(0, 0)$ noktasından geçer ve $c = 0$'dır. @thm:fit-loglog gereğince model $T = a^{3/2}$'dir. İki tarafın karesini almak şunu verir:
$$ T^2 = a^3. $$
Her gezegen için $T^2$ ile $a^3$ $\%0.3$ içinde uyuşur.
:::

Bu, Kepler'in üçüncü yasasıdır: periyotların kareleri, uzaklıkların küpleriyle aynı oranda olur. Kepler bunu 1618'de buldu ve bir yıl sonra yayımladı [@oconnor1999ke]. @sec:fdx-orbits kısmı bu yasayı Halley kuyruklu yıldızının periyodunu bulmak için kullandı. @fig:fit-kepler altı gezegeni, çok daha sonra bulunan Uranüs ve Neptün ile birlikte kendi doğruları üzerinde gösteriyor. Uranüs için $a = 19.19$'dur ve yasa $19.19^{3/2} = 84.1$ yıl öngörür, ölçülen periyot ise $84.0$ yıldır.

::: figure fig:fit-kepler {fig=s24-fit-kepler width=0.85}
Gezegenlerin log-log çizimi. Kepler'in bildiği altı gezegen, orijinden geçen ve eğimi $\frac32$ olan doğru üzerindedir. İçi boş çizilen Uranüs ve Neptün de öyledir.
:::

## Doğada ölçekleme

Üsleri basit kesirler olan kuvvet modelleri geometriden gelir. Katı bir cisim her yönde $t$ çarpanıyla büyütülürse her uzunluk $t$ ile, her alan $t^2$ ile, hacim de $t^3$ ile çarpılır. Bu yüzden aynı biçimdeki cisimlerde yüzey alanı, hacmin bir kuvvet modelidir: $S = c\,V^{2/3}$.

::: example ex:fit-giant (Devler neden kırılırdı)
Galileo, hayvanların ve ağaçların aynı biçimi koruyarak neden her boyuta ulaşamadığını sordu [@galilei1914]. Bir insandan on kat uzun ve aynı biçimde bir dev, $10^3 = 1000$ kat ağır olurdu. Kemikleri on kat kalın olurdu ve kesit alanı $10^2 = 100$ kat büyük olurdu. Kemiğin her santimetrekaresi $\frac{1000}{100} = 10$ kat yük taşırdı ve kemikler kırılırdı. Büyük hayvanların kemikleri, boylarına göre daha kalındır.
:::

Bir hayvanın dinlenirken enerji kullanma hızı, yani metabolizma hızı $P$, kütlesi $m$'ye bağlıdır. Bir cisim ısıyı yüzeyinden kaybeder, bu yüzden $P = a\,m^{2/3}$ kuvvet modeli beklenebilir. Max Kleiber 1932'de sıçanlardan öküzlere kadar hayvanların verilerini log-log çizimde karşılaştırdı ve bunun yerine $\frac34$'e yakın bir eğim buldu [@kleiber1932].

::: example ex:fit-kleiber (Fare ve fil)
Kleiber yasası çoğunlukla $P \approx 70\,m^{3/4}$ biçiminde yazılır; burada $m$ kilogram, $P$ günde kilokalori cinsindendir. $0.02$ kg'lık bir fare için $70 \cdot 0.02^{3/4} \approx 3.7$ kilokalori/gün bulunur, 4000 kg'lık bir fil için yaklaşık $35\,000$ bulunur. Filin kütlesi farenin $200\,000$ katıdır ama @prop:fit-scaling gereğince yalnızca $200\,000^{3/4} \approx 9500$ katı enerji kullanır. Kilogram başına fare, filin yaklaşık $200\,000^{1/4} \approx 21$ katı kadar enerji yakar.
:::

::: pitfall pit:fit-straight-piece (Kısa bir doğru parçası çok az şey ispatlar)
$x$'in kısa bir aralığında birçok eğri, sıradan eksenlerde olduğu gibi log-log çizimde de doğru görünür. En büyük $x$ değeri en küçüğünün yalnızca 2 katı olan veriler, bir kuvvet modelini pek sınamaz. Kepler'in gezegenleri uzaklıkta 25 çarpanlık, Kleiber'in hayvanları kütlede $10\,000$'den fazla çarpanlık bir aralığı kapsar. Üstel bir model de log-log çizimde yukarı doğru bükülür.
:::

## Hangi çizim hangi modeli doğrultur

Üç çeşit çizim üç aileyi sınar. Sıradan eksenlerde bir doğru doğrusal modeli, yarı logaritmik çizimde bir doğru üstel modeli, log-log çizimde bir doğru kuvvet modelini gösterir. Dördüncü bir durum örüntüyü tamamlar: $y$'nin $\log x$'e göre çiziminde bir doğru, $y = c + k\log x$ modelini, yani $x$'i bir çarpanla çarpmanın $y$'ye sabit bir miktar eklediği logaritmik modeli gösterir.

| $x$'in değişimi | $y$'nin değişimi | model | doğru veren çizim |
|---|---|---|---|
| $h$ ekleyin | $d$ ekleyin | $y = mx + c$ | $x$'e göre $y$ |
| $h$ ekleyin | $r$ ile çarpın | $y = a\,b^x$ | $x$'e göre $\log y$ |
| $t$ ile çarpın | $t^k$ ile çarpın | $y = a\,x^k$ | $\log x$'e göre $\log y$ |
| $t$ ile çarpın | $k\log t$ ekleyin | $y = c + k\log x$ | $\log x$'e göre $y$ |

::: check chk:fit-power-laws
1. Bir verinin log-log çizimi $\log y = 2\log x + 0.5$ doğrusu üzerindedir. Modeli bulun.
2. $y = 5x^3$ için $x$ iki katına çıkınca $y$ hangi çarpanla değişir? $x$, 10 ile çarpılınca?
3. Tabloda $x = 1, 2, 4, 8$ ve $y = 3, 12, 48, 192$ var. Model üstel mi, kuvvet modeli mi? Modeli bulun.
4. Bir gezegen, Güneş gibi bir yıldızın çevresinde, Dünya'nın Güneş'e uzaklığının 4 katı uzaklıkta dolanıyor. Periyodunu bulun.
:::
