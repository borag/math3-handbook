---
title: Çözümler
source: content/S18-exponentials-and-logarithms/04-exponential-functions/solutions.md
source_hash: "458f26cf"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:expf-definition
1. $y = 4^x$ ve $y = 0.3^x$. $x^4$ kuvvetinde değişken tabandadır, 1 tabanı dışarıda bırakılır ve $(-2)^x$ çoğu $x$ için tanımsızdır.
2. $\frac{1}{9}$, $\frac{1}{3}$, $1$, $3$ ve $27$.
3. $Q(1.25) = 500 \cdot 2^{5/4} = 1000 \cdot 2^{1/4} \approx 1189$.
4. $y$ ekseninin solunda küçük olan taban daha yüksek eğriyi verir. Gerçekten de $1.5^{-2} = \frac{4}{9} \approx 0.44$ ve $5^{-2} = 0.04$, yani $1.5^{-2}$ daha büyüktür.
:::

::: answer chk:expf-properties
1. @prop:expf-left önermesinden $3^{-n} < \frac{1}{2n}$ elde edilir, bu yüzden $n = 500$ işe yarar. $3^7 = 2187 > 1000$ olduğu için $n = 7$ zaten işe yarar.
2. $5^x$ ifadesinin her değeri pozitiftir, bu yüzden $-2$ bir değer değildir. @thm:expf-range gereğince 2 değerini alır ve $5^x$ birebir olduğu için yalnızca bir kez alır.
3. $3^2 = 9 < 20 < 27 = 3^3$ olduğundan çözüm $[2, 3]$ aralığındadır. $3^{2.5} \approx 15.6 < 20$ olduğundan çözüm $[2.5, 3]$ aralığındadır.
4. $0.8 < 1$ olduğu için azalandır. Eğri sağda $x$ eksenine yaklaşır.
:::

::: answer chk:expf-moving
1. $3^h = 5$. $3 < 5 < 9$ olduğundan $h$, 1 ile 2 arasındadır.
2. Asimptot $y = -1$, görüntü kümesi $y > -1$ ve $y$-keseni $2^3 - 1 = 7$.
3. $y$ eksenine göre yansıma, çünkü $\left(\frac{1}{4}\right)^x = 4^{-x}$. Ve 2 çarpanıyla yatay uzatma, çünkü $2^x = 4^{x/2}$.
4. $\left(\frac{1}{2}\right)^x$ fonksiyonunun grafiğinin $x$ eksenine göre yansıtılıp 1 birim yukarı ötelenmiş hâlidir. Sağda asimptot $y = 1$'dir, görüntü kümesi $y < 1$'dir ve grafik $x$ ekseniyle $(0, 0)$ noktasında kesişir.
:::

::: answer chk:expf-two-points
1. $a = 5$ ve $b^2 = 9$, yani $y = 5 \cdot 3^x$.
2. $b^2 = \frac{1}{4}$, yani $b = \frac{1}{2}$ ve $a = 1 \cdot 2^2 = 4$. $y = 4 \cdot \left(\frac{1}{2}\right)^x$ eğrisi üstel azalmayı gösterir.
3. $P(t) = 8000 \cdot 1.025^t$ ve $P(10) \approx 10\,241$.
4. Oranların hepsi $1.2$'dir, farklar ise büyür. $50 \cdot 1.2^t$ modeli uyar.
:::

::: answer chk:expf-vs-powers
1. $2^3 = 8 < 9$, buna karşılık $32 > 25$, $64 > 36$ ve $128 > 49$.
2. İlk basamak $81 > 64$'tür. $n \ge 4$ için $\frac{(n + 1)^3}{n^3} \le \left(\frac{5}{4}\right)^3 < 2 < 3$, bu yüzden $3^{n + 1} = 3 \cdot 3^n > 3n^3 > (n + 1)^3$.
3. $c = 4^{1/2} = 2$.
4. $1.01^{1000} \approx 20\,959$, yani $1000^2 = 1\,000\,000$ daha büyüktür.
:::

## Alıştırmalar

::: solution exr:expf-which
(a) taban 7, (c) taban $\frac{1}{3}$, (d) taban $\frac{1}{2}$, çünkü $2^{-x} = \left(\frac{1}{2}\right)^x$, (e) taban $\pi$. $x^7$ üstel fonksiyon değildir, $(-3)^x$ çoğu $x$ için tanımsızdır ve $1^x$ sabittir.
:::

::: solution exr:expf-values
$f$ fonksiyonu $\frac{1}{16}$, $\frac{1}{2}$, $1$, $2$ ve $8$ değerlerini verir. $g(x) = 4^{-x} = f(-x)$ olduğundan $g$ fonksiyonu $16$, $2$, $1$, $\frac{1}{2}$ ve $\frac{1}{8}$ değerlerini verir.
:::

::: solution exr:expf-moves
(a) $y = 3$, görüntü kümesi $y > 3$, $y$-keseni 4. (b) $y = 5$, görüntü kümesi $y < 5$, $y$-keseni 4. (c) $y = 0$, görüntü kümesi $y < 0$, $y$-keseni $-2$. (d) $y = -4$, görüntü kümesi $y > -4$, $y$-keseni $-3$.
:::

::: solution exr:expf-through
(a) $a = 3$ ve $b^2 = 4$, yani $y = 3 \cdot 2^x$. (b) $b^2 = \frac{2.5}{10} = \frac{1}{4}$, yani $b = \frac{1}{2}$ ve $a = 20$: $y = 20 \cdot \left(\frac{1}{2}\right)^x$. (c) $b^3 = 64$, yani $b = 4$ ve $a = \frac{1}{2} \cdot 4 = 2$: $y = 2 \cdot 4^x$.
:::

::: solution exr:expf-percent
(a) $P(t) = 400 \cdot 1.04^t$ ve $P(5) \approx 486.66$. (b) $A(t) = 50 \cdot 0.94^t$ ve $A(5) \approx 36.7$ $\text{km}^2$.
:::

::: solution exr:expf-tables
$P$ satırında her oran $0.75$'tir, yani $P = 80 \cdot 0.75^t$. $R$ satırında her fark $-15$'tir, yani $R = 80 - 15t$.
:::

::: solution exr:expf-shift
(a) $8 \cdot 2^x = 2^3 \cdot 2^x = 2^{x + 3}$. (b) $3^{x - 2} = 3^{-2} \cdot 3^x = \frac{1}{9} \cdot 3^x$. (c) $4 \cdot 2^x = 2^{x + 2}$. @thm:tr-horizontal gereğince $y = f(x + 2)$ fonksiyonunun grafiği, $f$ fonksiyonunun grafiğinin 2 birim sola ötelenmiş hâlidir.
:::

::: solution exr:expf-stretch
(a) $9^x = 3^{2x}$, yani grafik, $f(x) = 3^x$ olmak üzere $y = f(2x)$ fonksiyonunun grafiğidir. @thm:tr-horizontal-stretch gereğince her $(p, q)$ noktası $\left(\frac{p}{2}, q\right)$ noktasına gider. (b) $8^x = 2^{3x}$: 3 çarpanıyla sıkıştırma. (c) $\sqrt{2}^{\,x} = 2^{x/2}$: 2 çarpanıyla uzatma.
:::

::: solution exr:expf-gap
(a) $2^{-n} < \frac{1}{n}$, yani $n = 1000$ işe yarar. $2^{10} = 1024 > 1000$ ve $2^9 = 512 < 1000$ olduğundan en küçük $n$ 10'dur. (b) $0.9^x = \left(\frac{10}{9}\right)^{-x}$ ve $\frac{10}{9} - 1 = \frac{1}{9}$. Bu yüzden $x \ge n$ için $0.9^x \le \left(\frac{10}{9}\right)^{-n} < \frac{9}{n}$ olur ve $n = 900$ işe yarar. Hesap makinesi $0.9^{43} \approx 0.0108$ ve $0.9^{44} \approx 0.0097$ verir, yani en küçük $n$ 44'tür.
:::

::: solution exr:expf-halving
$2^3 = 8 < 10 < 16$. Sonra $2^{3.5} \approx 11.3 > 10$ olduğundan $[3, 3.5]$, $2^{3.25} \approx 9.51 < 10$ olduğundan $[3.25, 3.5]$ ve $2^{3.375} \approx 10.37 > 10$ olduğundan $[3.25, 3.375]$ aralığı bulunur. Çözüm yaklaşık $3.32$'dir.
:::

::: solution exr:expf-colony
$b^2 = \frac{4800}{1200} = 4$, yani $b = 2$ ve $a = \frac{1200}{2^3} = 150$. Model $Q(t) = 150 \cdot 2^t$'dir ve koloni 150 hücreyle başlamıştır. $150 \cdot 2^t = 19\,200$ denkleminden $2^t = 128 = 2^7$ bulunur, yani $t = 7$ saattir.
:::

::: solution exr:expf-cube
İlk basamak: $2^{10} = 1024 > 1000 = 10^3$. Adım: $2^n > n^3$ olacak şekilde $n \ge 10$ alın. O zaman $\frac{(n + 1)^3}{n^3} = \left(1 + \frac{1}{n}\right)^3 \le 1.1^3 = 1.331 < 2$. Bu yüzden $2^{n + 1} = 2 \cdot 2^n > 2n^3 > (n + 1)^3$.
:::

::: solution exr:expf-paper
$0.1 \cdot 2^x > 1000$ ifadesi $2^x > 10^4$ demektir. $2^{13} = 8192$ ve $2^{14} = 16\,384$ olduğundan 14 katlama gerekir. 100 km $= 10^8$ mm için $2^x > 10^9$ gerekir ve $2^{29} \approx 5.4 \cdot 10^8$ iken $2^{30} \approx 1.07 \cdot 10^9$'dur. Yani 30 katlama gerekir. Model, her katlamanın kâğıdın uzunluğunu yarıya indirdiğini unutur. Kısa sürede kâğıdın kalınlığı uzunluğunu geçer ve kâğıt artık bükülemez.
:::

::: solution exr:expf-world
$b^{37} = 2$, yani $b = 2^{1/37} \approx 1.0189$ ve $P(t) = 2.5 \cdot 2^{t/37}$ milyar. 2022 için $t = 72$ ve $P(72) \approx 9.6$ milyardır. Modelin verdiği değer, gerçek değerden yaklaşık $\%20$ fazladır. Nüfusun büyüme çarpanı sabit kalmadı: 1960'lardan sonra düştü.
:::

::: hint exr:expf-three
Eğri bu noktalardan geçiyorsa $\frac{y_2}{y_1}$ ve $\frac{y_3}{y_2}$ oranlarının ikisi de $b^d$'ye eşittir. Karşıtı için @thm:expf-two-points teoremini kullanarak ilk iki noktadan geçen eğriyi alın ve onun $x_3$ noktasındaki değerini hesaplayın.
:::

::: hint exr:expf-near-four
$1.6^4 = 6.5536 < 8$, yani $2^{3/4} > 1.6$ ve $2^{4.75} > 25.6$. Aralıkta $2^x \ge 2^{4.75}$ ve $x^2 \le 25$.
:::

::: hint exr:expf-slow
$N = 13$ deneyin: $1.5^{13} \approx 194.6 > 169$, buna karşılık $1.5^{12} \approx 129.7 < 144$. Adım için $\left(\frac{14}{13}\right)^2 < 1.17 < 1.5$ eşitsizliğini kullanın.
:::
