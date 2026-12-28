---
title: Çözümler
source: content/S18-exponentials-and-logarithms/01-doubling/solutions.md
source_hash: "1d344419"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:dbl-chessboard
1. 10\. karede $2^9 = 512$ pirinç tanesi vardır. 1. kareden 10. kareye kadar toplam $2^{10} - 1 = 1023$ tane vardır.
2. $1024 = 2^{10}$ olduğu için toplam $1 + 2 + \dots + 2^{10} = 2^{11} - 1 = 2047$ olur.
3. $2^{30} = \left(2^{10}\right)^3 \approx 10^9$. $1024 > 1000$ olduğu için gerçek değer olan $1\,073\,741\,824$ daha büyüktür.
4. $n$ gün sonra $2^n - 1$ lirası olur. $2^9 - 1 = 511$ ve $2^{10} - 1 = 1023$ olduğu için para ilk kez 10. günde 1000 lirayı geçer.
:::

::: answer chk:dbl-growth-factor
1. $7 \cdot 2^n$ ve $7 \cdot 2^5 = 224$.
2. Oranlar $\frac64 = \frac96 = \frac{13.5}{9} = 1.5$'tir. Yani evet: $Q_n = 4 \cdot 1.5^n$.
3. $1.08$ ve $2$.
4. $1.05^2 = 1.1025$ olduğu için fiyat $\%10.25$ artmıştır.
:::

::: answer chk:dbl-halving
1. Azalma çarpanı $0.85$'tir, bu yüzden değer $1\,200\,000 \cdot 0.85^n$ lira olur.
2. Oranlar $\frac{54}{81} = \frac{36}{54} = \frac{24}{36} = \frac23$'tür. Yani $Q_n = 81 \cdot \left(\frac23\right)^n$.
3. $2^n > 1000$ olmalıdır. $2^9 = 512$ ve $2^{10} = 1024$ olduğu için on yarılanma gerekir.
4. $0.5$ ile çarpmanın ters işlemi $2$ ile çarpmaktır; bu da $\%100$'lük bir artıştır.
:::

::: answer chk:dbl-linear
1. $1000 + 50n$ ile $3^n$ sayısını karşılaştırırız. $n = 6$ için: $1300 > 729$. $n = 7$ için: $1350 < 2187$. İkinci dizi birinciyi 7. adımda geçer.
2. $1.5^4 = 5.0625$ ve $1 + 4 \cdot 0.5 = 3$. Aradaki fark $2.0625$'tir.
3. $(1 - 4)^3 = -27$ ve $1 + 3 \cdot (-4) = -11$. $-27 < -11$ olduğu için eşitsizlik $r = -4$ için sağlanmaz.
4. Evet. Burada $\frac{1}{0.9} = 1 + \frac19$ olduğu için $r = \frac19$'dir ve ispat $n > \frac{1}{r\varepsilon} = 9000$ ister. Yani $n = 9001$ işe yarar. Aslında $n = 66$ bile yeterlidir.
:::

::: answer chk:dbl-back-in-time
1. $640 \cdot 2^{-4} = 40$.
2. $\left(\frac13\right)^{-2} = 9$ ve $3^{-2} = \frac19$.
3. $1.02^{12} \approx 1.268$.
4. İki saat, 30 dakikalık 4 adımdır, bu yüzden çarpan $3^4 = 81$'dir. 15 dakika için $c^2 = 3$ olmalıdır; çarpan pozitif olduğundan $c = \sqrt3 \approx 1.732$.
:::

## Alıştırmalar

::: solution exr:dbl-squares
$n$. karede $2^{n-1}$ pirinç tanesi vardır: 5. karede 16, 12. karede $2^{11} = 2048$ ve 20. karede $2^{19} = 524\,288$. 1. kareden 20. kareye kadar toplam $2^{20} - 1 = 1\,048\,575$ tane vardır.
:::

::: solution exr:dbl-tables
(a) Oranlar 5: $Q_n = 2 \cdot 5^n$, bir büyümedir. (b) Oranlar $\frac34$: $Q_n = 64 \cdot 0.75^n$, bir azalmadır. (c) Oranlar önce 4, sonra $\frac94$: sabit bir çarpan yok. (d) Oranlar önce $0.7$, sonra $\frac47$: sabit bir çarpan yok. Farkların hepsi $-3$'tür, bu yüzden bu dizi doğrusaldır.
:::

::: solution exr:dbl-factors
(a) $1.12$, büyüme. (b) $0.88$, azalma. (c) $3$, büyüme. (d) $0.975$, azalma.
:::

::: solution exr:dbl-values
$P_0 = 3$, $P_4 = 48$, $P_{10} = 3072$. $R_0 = 50$, $R_1 = 40$, $R_3 = 50 \cdot 0.512 = 25.6$.
:::

::: solution exr:dbl-past
$Q(-1) = 24$, $Q(-3) = 6$ ve $Q(-4) = 3$. Bunlar, niceliğin 1, 3 ve 4 yıl önceki büyüklükleridir.
:::

::: solution exr:dbl-fold-metre
7 katlamadan sonra yığının kalınlığı $128 \cdot 0.1 = 12.8$ mm olur. $2^n \cdot 0.1 > 1000$, yani $2^n > 10\,000$ olmalıdır. $2^{13} = 8192$ ve $2^{14} = 16\,384$ olduğu için cevap 14 katlamadır.
:::

::: solution exr:dbl-half-sum
$1 + 2 + \dots + 2^{n-1} = 2^n - 1$ özdeşliğini $2^n$'ye bölün. Soldaki terimler $\frac{1}{2^n}, \frac{1}{2^{n-1}}, \dots, \frac12$ olur ve sağ taraf $1 - \frac{1}{2^n}$ olur.
:::

::: solution exr:dbl-triple-sum
(a) $S = 1 + 3 + \dots + 3^{n-1}$ olsun. O zaman $3S = 3 + 9 + \dots + 3^n$ ve $3S - S = 3^n - 1$ olur. Yani $2S = 3^n - 1$. (b) Aynı biçimde $bS - S = b^n - 1$, yani $(b - 1)S = b^n - 1$. $b - 1 \ne 0$ ile bölün.
:::

::: solution exr:dbl-two-values
$ab^2 = 18$ ve $ab^5 = 486$. Taraf tarafa bölünce $b^3 = 27$ olur, yani $b = 3$ ve sonra $a = \frac{18}{9} = 2$.
:::

::: solution exr:dbl-offers
$n + 1$. yılda A işi $40\,000 + 2000n$, B işi $40\,000 \cdot 1.04^n$ lira öder. $n = 11$ için: $62\,000$ ve yaklaşık $61\,578$. $n = 12$ için: $64\,000$ ve yaklaşık $64\,041$. B işi ilk kez 13. yılda daha çok öder.
:::

::: solution exr:dbl-up-down
İkisi de başlangıç değerinin $1.1 \cdot 0.9 = 0.9 \cdot 1.1 = 0.99$ katında biter, yani başlangıcın $\%1$ altında. Genel olarak $q = \frac{p}{100}$ için çarpan $(1 + q)(1 - q) = 1 - q^2 < 1$ olur, çünkü $q \ne 0$.
:::

::: solution exr:dbl-bernoulli-two
$n = 0$ için iki taraf da 1'dir. Sınırın $n$ için geçerli olduğunu varsayın. $1 + r \ge 1 > 0$ ile çarpın:
$$ (1 + r)^{n+1} \ge \left(1 + nr + \tfrac{n(n-1)}{2} r^2\right)(1 + r) = 1 + (n + 1)r + \left(\tfrac{n(n-1)}{2} + n\right) r^2 + \tfrac{n(n-1)}{2} r^3. $$
Burada $\frac{n(n-1)}{2} + n = \frac{(n+1)n}{2}$ ve son terim negatif değildir. Yani sınır $n + 1$ için de geçerlidir.
:::

::: solution exr:dbl-medicine-tenth
$0.7^n < 0.1$ olmalıdır. $0.7^6 \approx 0.118$ ve $0.7^7 \approx 0.082$ olduğu için cevap 7 saattir. Bu, dozdan bağımsızdır, çünkü $a \cdot 0.7^n < 0.1a$ eşitsizliğinde $a$ sadeleşir.
:::

::: solution exr:dbl-century
Bir yüzyıl, 25 yıllık 4 adımdır, bu yüzden çarpan $2^4 = 16$'dır. 2000 yılında: 16 milyon. İki adım geride kalan 1850 yılında: $10^6 \cdot 2^{-2} = 250\,000$.
:::

::: hint exr:dbl-rows
(a) 1. kareden $8k$. kareye ve 1. kareden $8k - 8$. kareye kadar olan toplamlar için @prop:dbl-sum önermesini kullanın ve çıkarın. (b) Son satırda $2^{64} - 2^{56}$ pirinç tanesi vardır. $2^{64} - 1$ ile karşılaştırın.
:::

::: hint exr:dbl-hanoi
En büyük diski serbest bırakmak için öbür $n$ diskin hepsi başka bir çubukta durmalıdır. Bu en az $M_n$ hamle sürer, sonra en büyük disk için bir hamle gerekir, sonra da diğerlerini onun üstüne taşımak için en az $M_n$ hamle daha gerekir. Sonra @prop:dbl-sum önermesinin ispatındaki yöntemi kullanın ya da $M_n + 1$ değerinin her adımda ikiye katlandığını gösterin.
:::

::: hint exr:dbl-equality
@prop:dbl-bernoulli ispatının attığı $nr^2$ terimine bakın. Önce $n = 0$, $n = 1$ ve $r = 0$ değerlerini deneyin.
:::

::: hint exr:dbl-slow-factor
$b = 1.01$, $c = 0$ ve $d = 1000$ alın. İspat $r^3, r^4, \dots$ içeren terimleri atar. $n$ büyüdüğünde ise asıl büyüklük bunlardan gelir: $n = 1424$ için $1 + nr + \frac{n(n - 1)}{2} r^2 \approx 117$ iken $1.01^n \approx 1\,424\,414$'tür.
:::

::: hint exr:dbl-squaring
(a) $\left(2^{k-1}\right)^2 = 2^{2k-2}$. (b) Zincir 2, 3, 5, 9, 17, 33'tür ve bir kez daha kare alınca $2^{64}$ elde edilir. (c) Beş kez kare almayı sayın, sonra altı çarpanın çarpımlarını sayın.
:::
