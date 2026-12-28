---
title: Çözümler
source: content/S20-sequences-and-series/04-geometric-sequences/solutions.md
source_hash: "b5262fb4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:gsq-same-factor
1. (a) Geometrik, $r = 5$. (b) Geometrik değil: $4$ ve $\frac94$ oranları farklıdır. (c) Geometrik: $\frac{a_{n+1}}{a_n} = \frac{1}{-4}$, yani $r = -\frac14$.
2. $48, -24, 12, -6, 3$.
3. Hayır. $a_n = n^2 - n + 2$ kuralı da $2, 4, 8$ ile başlar ve sonraki terimi 14'tür.
4. $a_n^2 = a_n \cdot a_n$ dizisinin oranı $3 \cdot 3 = 9$'dur. Sabit 1 dizisinin (oranı 1) $a_n$ dizisine bölümünün oranı $\frac13$'tür.
:::

::: answer chk:gsq-nth-term
1. $r = 2$, yani $a_6 = \frac14 \cdot 2^5 = 8$.
2. $r^2 = \frac{10}{40} = \frac14$, yani $r = \frac12$ ya da $r = -\frac12$. O zaman $a_1 = \frac{40}{r^3}$ ya $320$ ya da $-320$'dir.
3. $r^2 = \frac{-20}{5} = -4$ gerekirdi ve hiçbir gerçek sayının karesi negatif değildir.
4. $a_n = 1.1^{n-1} > 100$ olması için $n - 1 > \frac{2}{\log 1.1} \approx 48.3$ gerekir, yani böyle ilk terim $a_{50} \approx 106.7$'dir.
:::

::: answer chk:gsq-ratio-sign
1. $a_1 = -6 < 0$ ve $r = 2 > 1$, yani dizi azalandır: $-6, -12, -24, \dots$.
2. $a_n$ dizisinin terimleri her adımda işaret değiştirir ve mutlak değerleri her düzeyi aşar. $b_n$ dizisinin terimleri her adımda işaret değiştirir ve mutlak değerleri istediğimiz kadar 0'a yaklaşır.
3. $n > \frac{\log 0.01}{\log 0.95} \approx 89.8$, yani $n = 90$'dan itibaren.
4. $r = \frac34$ ve $a_{100} = 4 \cdot 0.75^{99} \approx 1.7 \cdot 10^{-12}$, bu da 0.0001'den çok küçüktür.
:::

::: answer chk:gsq-middle
1. $x = \sqrt{3 \cdot 27} = 9$.
2. Hayır: $x^2 = -100$'ün çözümü yoktur. Evet: $x^2 = 100$, $r = -2$ ile $-5, 10, -20$ dizisini ve $r = 2$ ile $-5, -10, -20$ dizisini verir.
3. $2 + 9 = 4 + 7 = 1 + 10$, yani @prop:gsq-pairs gereğince iki çarpım da 50'dir.
4. $r^3 = \frac{40}{5} = 8$, yani $r = 2$ ve sayılar 10 ile 20'dir.
:::

::: answer chk:gsq-uses
1. A3, A0'dan üç kez yarıya bölünmüş hâldedir, yani alanı $\frac18 \text{ m}^2$'dir. Kenarları $2^{-7/4} \approx 0.297$ m ve $2^{-5/4} \approx 0.420$ m'dir, yani 297 mm ile 420 mm.
2. $2^{k/12} = 2^{1/3}$ denkleminden $k = 4$ yarım ses bulunur.
3. $50\,000 \cdot 1.02^n$. Oranı 1.02 olan bir geometrik dizidir.
4. Canan'ın $1000 + 50 \cdot 40 = 3000$ parası olur, Minh'in ise $1000 \cdot 1.05^{40} \approx 7039.99$.
:::

## Alıştırmalar

::: solution exr:gsq-which
(a) Geometrik, $r = 3$. (b) Geometrik değil: $\frac12$ ve $\frac23$ oranları farklıdır. (c) Geometrik, $r = -\frac12$. (d) Geometrik değil: $8$ ve $\frac{27}{8}$ oranları farklıdır. (e) $3^{2n} = 9^n$, $r = 9$ olan geometrik dizidir.
:::

::: solution exr:gsq-terms
(a) $3, 6, 12, 24, 48$ ve $a_{10} = 3 \cdot 2^9 = 1536$. (b) $1000, -100, 10, -1, 0.1$ ve $a_{10} = 1000 \cdot (-0.1)^9 = -0.000001$.
:::

::: solution exr:gsq-from-two
$r^3 = \frac{162}{6} = 27$, yani $r = 3$, $a_1 = \frac63 = 2$ ve $a_7 = 2 \cdot 3^6 = 1458$.
:::

::: solution exr:gsq-is-term
$a_n = 8 \cdot \left(\frac12\right)^{n-1} = 2^{4-n}$. $\frac{1}{1024} = 2^{-10}$ olduğundan $4 - n = -10$ bulunur, yani 14. terimdir. $\frac34$ sayısı 2'nin kuvveti değildir, bu yüzden bir terim değildir.
:::

::: solution exr:gsq-mean
(a) $\sqrt{2 \cdot 50} = 10$ ve $2, 10, 50$ dizisinin her iki adımdaki oranı 5'tir. (b) $r^3 = \frac{192}{3} = 64$, yani $r = 4$ ve sayılar 12 ile 48'dir.
:::

::: solution exr:gsq-paper
A1'den A5'e 4 kez yarıya bölme vardır, yani bir A1 kâğıdından $2^4 = 16$ tane A5 kâğıdı çıkar. Her adım uzun kenarı $\sqrt2$'ye böler, yani oran $\left(\sqrt2\right)^4 = 4$'tür.
:::

::: solution exr:gsq-even-gap
$r^4 = \frac{80}{5} = 16$, yani $r = 2$ ya da $r = -2$ ve $a_1 = \frac{5}{r}$. Diziler $2.5, 5, 10, 20, 40, \dots$ ve $-2.5, 5, -10, 20, -40, \dots$ dizileridir.
:::

::: solution exr:gsq-medicine
Miktar $400 \cdot 0.85^n$ mg'dır. $0.85^n < 0.125$ olmalıdır. 0.85'in logaritması negatiftir, yani $n > \frac{\log 0.125}{\log 0.85} \approx 12.8$. 13 saat sonra yaklaşık 48.4 mg kalır. 12 saat sonra yaklaşık 56.9 mg kalmıştı.
:::

::: solution exr:gsq-ball
5\. sıçramadan sonra $3 \cdot 0.6^5 \approx 0.233$ m yükselir. $3 \cdot 0.6^k < 0.05$ olmalıdır, yani $k > \frac{\log(1/60)}{\log 0.6} \approx 8.02$. 8. sıçramadan sonra hâlâ yaklaşık 5.04 cm yükselir, 9. sıçramadan sonra yaklaşık 3.02 cm. Cevap 9. sıçramadır.
:::

::: solution exr:gsq-three-terms
@prop:gsq-middle gereğince $(x + 6)^2 = x(x + 18)$, yani $x^2 + 12x + 36 = x^2 + 18x$ ve $x = 6$. Dizi $r = 2$ ile $6, 12, 24$'tür.
:::

::: solution exr:gsq-arith-geo
Sayılar $4 - d$, 4, $4 + d$'dir. O zaman $5 - d$, 6, $10 + d$ geometriktir, yani $36 = (5 - d)(10 + d)$, yani $d^2 + 5d - 14 = 0$ ve $d = 2$ ya da $d = -7$. Üçlüler $2, 4, 6$ ($3, 6, 12$ verir) ve $11, 4, -3$ ($12, 6, 3$ verir) üçlüleridir.
:::

::: solution exr:gsq-product
Çarpıma $P$ deyin. Onu düz ve ters sırayla yazıp çarpın: $P^2 = (a_1 a_n)(a_2 a_{n-1}) \cdots (a_n a_1)$. @prop:gsq-pairs gereğince her parantez $a_1 a_n$'dir, yani $P^2 = (a_1 a_n)^n$. Terimler pozitiftir, yani $P = (a_1 a_n)^{n/2}$. Kontrol edin: $(2 \cdot 162)^{5/2} = 18^5 = 1\,889\,568 = 2 \cdot 6 \cdot 18 \cdot 54 \cdot 162$.
:::

::: solution exr:gsq-right-triangle
En uzun kenar $ar^2$ hipotenüstür, yani $a^2 + a^2 r^2 = a^2 r^4$ ve $r^4 - r^2 - 1 = 0$. Bu, $r^2$ için ikinci dereceden bir denklemdir ve pozitif çözümü $r^2 = \frac{1 + \sqrt5}{2}$'dir. Yani $r = \sqrt{\frac{1 + \sqrt5}{2}} \approx 1.272$. $\frac{1 + \sqrt5}{2}$ sayısı Bölüm 7'de yeniden karşımıza çıkar.
:::

::: hint exr:gsq-whole-ratio
(a) $2^4 = 16$ ile başlayın. (b) $r$ oranını, $q \ge 2$ olmak üzere sadeleşmiş $\frac{p}{q}$ kesri olarak yazın. O zaman $a_n = \frac{a_1 p^{n-1}}{q^{n-1}}$, yani her $n$ için $q^{n-1}$ sayısı $a_1$'i böler.
:::

::: hint exr:gsq-primes
$p, q, s$ böyle ardışık üç terim olan asal sayılarsa $q^2 = ps$ olur. $q$ asalı $ps$'yi böler, yani $p$'yi ya da $s$'yi böler.
:::

::: hint exr:gsq-two-three-five
$2 = a_k$, $3 = a_l$ ve $5 = a_m$ ise $\frac32 = r^{l-k}$ ve $\frac52 = r^{m-k}$ olur. Bunları uygun kuvvetlere yükseltip $u, v \ne 0$ tam sayılarıyla $\left(\frac32\right)^{u} = \left(\frac52\right)^{v}$ denklemini elde edin, sonra 3 ve 5 çarpanlarını karşılaştırın.
:::
