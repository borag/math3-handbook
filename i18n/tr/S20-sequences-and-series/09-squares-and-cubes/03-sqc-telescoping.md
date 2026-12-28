---
title: "Bir teleskopik toplamdan formül"
source: content/S20-sequences-and-series/09-squares-and-cubes/03-sqc-telescoping.md
source_hash: "3676751b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@sec:sqc-squares-proof kısmındaki ispatlar formülden başlar. Burada formülü hiç tahmin etmeden buluyoruz. Araç, Bölüm 6'daki teleskopik toplamdır. Fikir @ex:sig-again-gauss örneğindeki fikirdir, yalnızca bir kuvvet yukarıda.

## Katlanan küpler

[[cube-of-sum|Toplamın küpü]] özdeşliğine göre her $k$ doğal sayısı için şu eşitlik geçerlidir:
$$ (k + 1)^3 - k^3 = 3k^2 + 3k + 1. $$
@fig:sqc-cube-shell içindeki resim bunu $k = 3$ için gösteriyor. Küçük küplerden oluşan, kenarı $k + 1$ olan bir küp alın. İçinde kenarı $k$ olan bir küp vardır. Geri kalan parçalar şunlardır: $k \times k \times 1$ boyutunda üç plaka, iki plakanın buluştuğu yerde $k \times 1 \times 1$ boyutunda üç çubuk ve üçünün birden buluştuğu köşede bir küçük küp.

::: figure fig:sqc-cube-shell {fig=s20-sqc-cube-shell width=0.85}
Kenarı 4 olan küp, parçalarına ayrılmış: kenarı 3 olan bir küp, her biri $3 \cdot 3$ küçük küpten oluşan üç plaka, her biri 3 küçük küpten oluşan üç çubuk ve bir küçük küp. Yani $4^3 = 3^3 + 3 \cdot 3^2 + 3 \cdot 3 + 1$, başka bir deyişle $64 = 27 + 27 + 9 + 1$.
:::

Şimdi bu eşitliği $k = 1, 2, \dots, n$ için yazıp toplayın. Sol taraf teleskopik bir toplamdır. $b_k = k^3$ ile @thm:sig-telescope gereğince şu eşitlik geçerlidir:
$$ \sum_{k=1}^{n} \left((k + 1)^3 - k^3\right) = (n + 1)^3 - 1. $$
Sağ taraf, @prop:sig-add, @prop:sig-factor ve @prop:sig-constant toplam kurallarıyla ayrılır:
$$ \sum_{k=1}^{n} \left(3k^2 + 3k + 1\right) = 3\sum_{k=1}^{n} k^2 + 3\sum_{k=1}^{n} k + n = 3P_n + 3T_n + n. $$
İki taraf eşittir, bu yüzden $3P_n = (n + 1)^3 - 1 - n - 3T_n$ olur. Bilinmeyen yalnızca $P_n$'dir ve eşitliği $P_n$ için çözeriz.

::: proposition prop:sqc-derive (Kareler toplamını türetme)
Her $n \ge 1$ doğal sayısı için $3P_n = (n + 1)^3 - (n + 1) - 3T_n$ olur, dolayısıyla $P_n = \frac{n(n + 1)(2n + 1)}{6}$ olur.
:::

::: proof
İlk eşitlik, yukarıdaki hesaptır; yalnızca $1 + n$ yerine $n + 1$ yazdık. Sağ tarafının her parçasında $n + 1$ çarpanı vardır:
$$ \begin{aligned} (n + 1)^3 - (n + 1) - \frac{3n(n + 1)}{2} &= (n + 1)\left((n + 1)^2 - 1 - \frac{3n}{2}\right) \\ &= (n + 1)\,\frac{2n^2 + 4n - 3n}{2} = \frac{(n + 1)\,n\,(2n + 1)}{2}. \end{aligned} $$
3'e bölün.
:::

::: example ex:sqc-fold-check (Katlanmayı sayılarla kontrol edin)
$n = 4$ için sol taraf $5^3 - 1 = 124$ olur. Sağ taraf $3 \cdot 30 + 3 \cdot 10 + 4 = 90 + 30 + 4 = 124$ olur.
:::

## Aynı yöntem her kuvvet için

Yöntem tahmin gerektirmez, bu yüzden daha yüksek kuvvetler için de işler. $(k + 1)^{m+1} - k^{m+1}$ ifadesini $k$'nin kuvvetlerinin toplamı olarak yazın, $k = 1$'den $n$'ye kadar toplayın ve sol tarafı katlayın. Sağ tarafta $(m + 1)\sum k^m$ ve daha düşük kuvvetlerin toplamları bulunur. Bunları zaten biliriz. Böylece kuvvetlerin toplamlarını art arda buluruz.

$(k + 1)^4 - k^4 = 4k^3 + 6k^2 + 4k + 1$ ile yöntem küplerin toplamını verir. Aynı toplamı @sec:sqc-cubes kısmında başka bir yolla buluyoruz. @exr:sqc-cubes-fold alıştırması sizden onu bu yöntemle bulmanızı ister. $(k + 1)^5 - k^5$ ile yöntem şu sonucu verir:
$$ \sum_{k=1}^{n} k^4 = \frac{n(n + 1)(2n + 1)(3n^2 + 3n - 1)}{30}, $$
@exr:sqc-fourth alıştırması da bu işlemleri sizden ister. Formüller her kuvvette uzar ama yöntem aynı kalır.

## Toplam ne kadar büyüktür?

Formül $P_n = \frac{n^3}{3} + \frac{n^2}{2} + \frac{n}{6}$ eşitliğini verir. Büyük bir $n$ için ilk kısım diğer ikisinden çok daha büyüktür. Tabanı kenarı $n$ olan bir kare ve yüksekliği $n$ olan bir piramidin hacmi, S12'deki [[volume-of-pyramid|piramidin hacmi]] formülüne göre $\frac13 n^2 \cdot n = \frac{n^3}{3}$ olur. Yani $n$ katlı bir top yığınında yaklaşık olarak, içi dolu piramitteki birim küp sayısı kadar top vardır.

::: proposition prop:sqc-bounds (Toplam iki piramit arasında kalır)
Her $n \ge 1$ doğal sayısı için şu eşitsizlik geçerlidir:
$$ \frac{n^3}{3} < P_n < \frac{(n + 1)^3}{3}. $$
:::

::: proof
@thm:sqc-squares gereğince $P_n - \frac{n^3}{3} = \frac{n^2}{2} + \frac{n}{6} > 0$ olur. Ayrıca $\frac{(n + 1)^3}{3} = \frac{n^3}{3} + n^2 + n + \frac13$ olduğundan şu eşitsizlik geçerlidir:
$$ \frac{(n + 1)^3}{3} - P_n = \frac{n^2}{2} + \frac{5n}{6} + \frac13 > 0. $$
:::

@fig:sqc-volume içindeki resim, iki sınırı $n = 6$ için gösteriyor. Yükseklikleri $1, 4, \dots, 36$ ve genişlikleri 1 olan sütunların toplam alanı $P_6 = 91$'dir. (a) resminde sütunlar 0'dan 6'ya kadar olan aralıkların üzerinde durur ve her sütun $y = x^2$ eğrisinin üstüne taşar. (b) resminde aynı sütunlar bir birim sağda, 1'den 7'ye kadar durur ve her sütun eğrinin altında kalır. N1 Analiz'de eğrinin altında 0'dan $a$'ya kadar kalan alanın $\frac{a^3}{3}$ olduğunu öğreneceksiniz. Böylece resim $72 < 91 < 114\frac13$ sonucunu verir.

::: figure fig:sqc-volume {fig=s20-sqc-volume width=0.95}
Yükseklikleri $1, 4, 9, 16, 25, 36$ olan sütunlar ve $y = x^2$ eğrisi. (a) resminde sütunlar 0'dan 6'ya kadar olan aralıkların üzerinde durur ve eğrinin üstüne taşar. (b) resminde 1'den 7'ye kadar olan aralıkların üzerinde durur ve eğrinin altında kalır.
:::

Arşimet, doğru parçalarıyla yazılmış kareler toplamı formülünü spirallerin alanlarını ve cisimlerin hacimlerini bulmak için kullandı [@heath1897, s. 107-109 ve 162]. Onun sınırları da @prop:sqc-bounds önermesindeki türdendi.

::: check chk:sqc-telescoping
1. $(k + 1)^3 - k^3 = 3k^2 + 3k + 1$ eşitliğini $k = 5$ için kontrol edin.
2. $\sum_{k=1}^{10} \left((k + 1)^3 - k^3\right)$ toplamını iki yolla hesaplayın.
3. @prop:sqc-bounds önermesini $n = 10$ için kontrol edin.
4. $1^2 + 2^2 + \dots + 100^2$ ile $350\,000$ sayılarından hangisi daha büyüktür? Formülü kullanmadan, @prop:sqc-bounds ile cevaplayın.
:::
