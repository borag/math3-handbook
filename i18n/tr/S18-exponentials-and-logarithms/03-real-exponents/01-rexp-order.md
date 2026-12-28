---
title: "Taban 1'den büyükse büyük üs, büyük kuvvet verir"
source: content/S18-exponentials-and-logarithms/03-real-exponents/01-rexp-order.md
source_hash: "6d53bc04"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 2'de her $b > 0$ tabanı ve her rasyonel $r$ üssü için $b^r$ ifadesine bir anlam verdik. Örneğin $2^{1/2} = \sqrt{2} \approx 1.414$, $2^{2/3} = \sqrt[3]{4} \approx 1.587$ ve $2^{3/4} = \sqrt[4]{8} \approx 1.682$ olur. Üsler büyür, $\frac{1}{2} < \frac{2}{3} < \frac{3}{4}$, kuvvetler de büyür. Bu kısımda, taban 1'den büyük olduğunda bunun her zaman gerçekleştiğini ispatlayacağız. Bu sıralama kuralı, bölümün tamamının aracıdır.

## Dörtte birlik adımlarla 2'nin kuvvetleri

@fig:rexp-ladder, $k = -4, -3, \ldots, 8$ için $2^{k/4}$ kuvvetlerini gösterir. Sağa doğru atılan her $\frac{1}{4}$'lük adım yüksekliği aynı $2^{1/4} \approx 1.189$ sayısıyla çarpar, çünkü rasyonel üsler için üs kurallarına göre $2^{(k+1)/4} = 2^{k/4} \cdot 2^{1/4}$ olur. 1'den büyük bir çarpan, her sütunu kendinden önceki sütundan daha yüksek yapar.

::: figure fig:rexp-ladder {fig=s18-rexp-ladder width=0.85}
$k = -4$ ile $8$ arasında $2^{k/4}$ kuvvetleri, sütunlar olarak. Her sütun, solundaki sütunun $2^{1/4} \approx 1.189$ katıdır. Dört adım yüksekliği iki katına çıkarır: 0, 1 ve 2 konumundaki sütunların yükseklikleri 1, 2 ve 4'tür.
:::

Resim kuralı düşündürür. İspat için iki adım gerekir. Önce, 1'den büyük bir tabanın üssü pozitif ve rasyonel olan her kuvvetinin 1'den büyük olduğunu gösteririz. Sonra iki kuvveti bölümleriyle karşılaştırırız.

::: proposition prop:rexp-above-one (1'den büyük bir tabanın üssü pozitif olan kuvvetleri)
$b > 1$ olsun ve $q > 0$ rasyonel bir sayı olsun. O zaman $b^q > 1$ olur.
:::

::: proof
$q = \frac{m}{n}$ yazın; burada $m \ge 1$ ve $n \ge 1$ doğal sayılardır. $c = b^{1/n}$ olsun, yani $b$'nin pozitif [[nth-root|$n$. dereceden kökü]]. $c \le 1$ olduğunu varsayalım. Her biri en çok 1 olan $n$ pozitif çarpanın çarpımı en çok 1'dir, yani $c^n \le 1$ olur. Ama $c^n = b > 1$ olduğundan bu bir çelişkidir. Demek ki $c > 1$ olur. O zaman $c^m$, 1'den büyük $m$ çarpanın çarpımıdır ve $b^q = c^m > 1$ olur.
:::

::: proposition prop:rexp-order (Rasyonel üsler için sıralama kuralı)
$b > 1$ olsun ve $r < s$ rasyonel sayılar olsun. O zaman $b^r < b^s$ olur.
:::

::: proof
$s - r$ sayısı rasyonel ve pozitiftir, bu yüzden @prop:rexp-above-one gereği $b^{s - r} > 1$ olur. Rasyonel üsler için çarpım kuralına göre $b^s = b^r \cdot b^{s - r}$ olur. Burada $b^r > 0$ ve onu 1'den büyük bir sayıyla çarpıyoruz. Demek ki $b^s > b^r$ olur.
:::

@fig:rexp-order-proof ispatı bir resim olarak gösterir. $r$ üssünden daha büyük $s$ üssüne geçmek için yüksekliği, 1'den büyük olan $b^{s - r}$ çarpanıyla çarparız.

::: figure fig:rexp-order-proof {fig=s18-rexp-order-proof width=0.7}
$b = 2$, $r = \frac{1}{2}$ ve $s = \frac{3}{2}$ için @prop:rexp-order ispatı. $s$ üssündeki noktanın yüksekliği, $r$ üssündeki noktanın yüksekliğinin $2^{s - r} = 2$ katıdır.
:::

S17'nin diliyle kural şunu söyler: $b > 1$ olduğunda rasyonel sayılar üzerinde $r \mapsto b^r$ fonksiyonu [[increasing-function|artandır]].

::: example ex:rexp-order-use
$5^{0.7}$ ile $5^{3/4}$ sayılarından hangisi daha büyüktür? $0.7 = \frac{7}{10} < \frac{3}{4}$ ve $5 > 1$ olduğundan sıralama kuralı $5^{0.7} < 5^{3/4}$ verir. Kuvvetlerden hiçbirini hesaplamadık.
:::

## 0 ile 1 arasındaki tabanlar

$0 < b < 1$ olan bir taban için sıralama tersine döner. $\frac{1}{2}$'nin $\frac{1}{4}$'lük adımlarla kuvvetleri, @fig:rexp-ladder içindeki sütunların sağdan sola okunmasıdır, çünkü $\left(\frac{1}{2}\right)^r = 2^{-r}$ olur.

::: proposition prop:rexp-order-small (1'den küçük taban için sıralama kuralı)
$0 < b < 1$ olsun ve $r < s$ rasyonel sayılar olsun. O zaman $b^r > b^s$ olur.
:::

::: proof
$c = \frac{1}{b}$ olsun. O zaman $c > 1$ olur ve üs kurallarına göre $b^r = c^{-r}$ ve $b^s = c^{-s}$ olur. $r < s$ olduğundan $-s < -r$ elde ederiz. $c$ tabanı için @prop:rexp-order gereği $c^{-s} < c^{-r}$ olur, yani $b^s < b^r$ olur.
:::

$b = 1$ tabanı için her kuvvet 1'dir, bu yüzden hiçbir sıralama yoktur. @fig:rexp-two-bases iki durumu yan yana gösterir.

::: figure fig:rexp-two-bases {fig=s18-rexp-two-bases width=1}
$-2$ ile $2$ arasındaki $r = \frac{k}{4}$ değerleri için $(r, b^r)$ noktaları. (a) $b = 2$ için noktalar soldan sağa yükselir. (b) $b = \frac{1}{2}$ için alçalır. Her resim, ötekinin $y$ eksenine göre yansımasıdır.
:::

::: pitfall pit:rexp-larger-exponent (Daha büyük üs her zaman daha büyük kuvvet verir)
Canan şöyle diyor: “$0.5^3$, $0.5^2$'den büyüktür, çünkü 3, 2'den büyüktür.” Ama $0.5^3 = 0.125$ ve $0.5^2 = 0.25$ olur. “Daha büyük üs, daha büyük kuvvet” kuralı, 1'den büyük bir taban ister. 0 ile 1 arasındaki bir tabanda daha büyük üs, daha küçük kuvvet verir.
:::

## Tabanı aynı olan eşit kuvvetlerin üsleri eşittir

Sıralama kuralının yararlı bir sonucu vardır. Taban 1 olmadığı sürece, birbirinden farklı iki rasyonel üs birbirinden farklı iki kuvvet verir.

::: proposition prop:rexp-equal (Eşit kuvvetler, eşit üsler)
$b > 0$ ve $b \ne 1$ olsun. $r$ ve $s$ rasyonel sayılar olsun ve $b^r = b^s$ olsun. O zaman $r = s$ olur.
:::

::: proof
$r \ne s$ olduğunu varsayalım, örneğin $r < s$ olsun. $b > 1$ ise @prop:rexp-order gereği $b^r < b^s$ olur. $0 < b < 1$ ise @prop:rexp-order-small gereği $b^r > b^s$ olur. Her iki durumda da $b^r \ne b^s$ olur ve bu yanlıştır. Demek ki $r = s$ olur.
:::

::: example ex:rexp-equal-use
$8^r = 2^{5/2}$ denklemini rasyonel bir $r$ için çözün. $8 = 2^3$ olduğundan sol taraf $2^{3r}$ olur. @prop:rexp-equal gereği $3r = \frac{5}{2}$ olur, yani $r = \frac{5}{6}$ bulunur.
:::

::: check chk:rexp-order
1. Hesap makinesi kullanmadan $3^{0.6}$, $3^{2/3}$ ve $3^{0.65}$ sayılarını en küçükten en büyüğe sıralayın.
2. $0.8^{1/3}$ ile $0.8^{1/2}$ sayılarından hangisi daha büyüktür? Bir gerekçe verin.
3. $9^r = 3^{-1/2}$ eşitliğini sağlayan rasyonel $r$ sayısını bulun.
4. @prop:rexp-above-one ispatını kullanarak her $b > 1$ için $b^{1/3} > 1$ olduğunu açıklayın.
:::
