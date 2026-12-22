---
title: Çözümler
source: content/C1-numerical-analysis/06-quadrature/solutions.md
source_hash: "98233d8f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:qdr-differences
1. $\frac{h}{2} f''(\xi) \approx \frac{10^{-3}}{2} e = 1.36 \cdot 10^{-3}$.
2. $h = 10^{-12}$ için çıkarma yaklaşık 12 basamağı sadeleştirir ve $u e/h \approx 3 \cdot 10^{-4}$ yuvarlama hatası baskın olur. $h = 10^{-4}$ için $e h^{2}/6 \approx 4.5 \cdot 10^{-9}$ kesme hatası baskın olur.
3. $\operatorname{Im}(1 + 0.1i)^{3} = 0.3 - 0.001 = 0.299$, bu yüzden karmaşık adım $2.99 = 3 - h^{2}$ verir. $-\frac{h^{2}}{6} f'''(1) = -h^{2}$ öngörüsü de bunu söyler.
:::

::: answer chk:qdr-interpolatory
1. Simetriden $\alpha_0 = \alpha_3 = p$ ve $\alpha_1 = \alpha_2 = q$ olur. Ayrıca $2p + 2q = 3$ ve $9p + 5q = 9$ denklemleri geçerlidir. Buradan $p = \frac{3}{8}$ ve $q = \frac{9}{8}$ bulunur.
2. Kural $f = 1$ için kesindir, bu yüzden $\sum_j w_j = \int_a^b 1 = b - a$.
3. En çok $10^{-10} \sum_j \lvert w_j \rvert$: $n = 12$ için $7.5 \cdot 10^{-10}$, Simpson kuralı için $10^{-10}$.
:::

::: answer chk:qdr-peano
1. $0 < t \le 1$ için $K(t) = \int_0^1 (x - t)_+^{0} \, dx - (0 - t)_+^{0} = 1 - t$ ve $\int_0^1 K = \frac{1}{2}$. Böylece $E(f) = \frac{1}{2} f'(\xi)$.
2. @eq:qdr-peano formülünü $f = x^{m + 1}/(m + 1)!$ için uygulayın. Bu fonksiyonun $m + 1$. mertebeden türevi 1'dir.
3. $E(x^{4}) = \frac{243}{5} - \frac{3}{8}(0 + 3 + 48 + 81) = -0.9$ ve $-0.9/4! = -\frac{3}{80}$. Böylece $[0, 3]$ üzerinde $E(f) = -\frac{3}{80} f''''(\xi)$ olur.
:::

::: answer chk:qdr-euler-maclaurin
1. $B_3' = 3B_2$ eşitliğinden $B_3 = x^{3} - \frac{3}{2} x^{2} + \frac{1}{2} x + c$ bulunur ve $\int_0^1 B_3 = c = 0$.
2. $T_1(x^{2}) - \frac{1}{3} = \frac{1}{6}$ ve $\frac{B_2}{2}(f'(1) - f'(0)) = \frac{1}{12} \cdot 2 = \frac{1}{6}$.
3. Kural, birim köklerin toplamı olan $\frac{2\pi}{n} \sum_{j} e^{2\pi i jk/n}$ değerini verir. Bu toplam, $n$ sayısı $k$'yi bölmediğinde integral gibi 0'dır. Gerçek kısımları alın.
:::

::: answer chk:qdr-gauss
1. $\frac{a + b}{2} + \frac{b - a}{2} x_j$ düğümleri ve $\frac{b - a}{2} w_j$ ağırlıkları.
2. Bölüm 4'e göre $p_n$ polinomunun sıfırları $(a, b)$ içinde yer alır. Bu yüzden kural $x^{-1/2} \cos x$ fonksiyonunu hiçbir zaman 0'da hesaplamaz ama yavaş yakınsar.
3. Karakteristik polinom $\lambda(\lambda^{2} - \frac{1}{3} - \frac{4}{15}) = \lambda(\lambda^{2} - \frac{3}{5})$ olur ve sıfırları $0$ ile $\pm \sqrt{3/5}$ sayılarıdır.
:::

::: answer chk:qdr-clenshaw-curtis
1. $b_1 = 1$ ile: $w_0 = w_2 = \frac{1}{2}(1 - \frac{1}{3}) = \frac{1}{3}$ ve $w_1 = 1 + \frac{1}{3} = \frac{4}{3}$. Bunlar Simpson ağırlıklarıdır.
2. $\frac{1 + 8 + 12 + 8 + 1}{15} = 2$.
3. Gauss'un yaklaşık yarı sayıda değere ihtiyaç duyduğu tam fonksiyon $e^{x}$ için. Diğer ikisinde hatalar birbirine yakındır ve Clenshaw-Curtis, $n$ iki katına çıktığında değerlerini yeniden kullanır.
:::

::: answer chk:qdr-adaptive
1. Yaklaşık $(0.74 - 0.75)/15 \approx -6.7 \cdot 10^{-4}$. İyileştirilmiş değer $0.7393$'tür.
2. Kabul edilen $J$ aralıklarının toleransları olan $\mathit{tol} \, \lvert J \rvert/(b - a)$ değerlerinin toplamı $\mathit{tol}$ etmesi için.
3. $\sin^{2}(4\pi x)$. Bu fonksiyon $0, \frac{1}{4}, \frac{1}{2}, \frac{3}{4}, 1$ noktalarında sıfırdır ve integrali $\frac{1}{2}$'dir.
4. $5^{12} \approx 2.4 \cdot 10^{8}$.
:::

## Alıştırmalar

::: hint exr:qdr-central-sin
Öngörülen hatalar $-0.0900 \, h^{2}$ değerleridir.
:::

::: solution exr:qdr-central-sin
Hatalar $-9.0005 \cdot 10^{-4}$, $-9.0050 \cdot 10^{-6}$ ve $-9.0050 \cdot 10^{-8}$'dir. $-\frac{1}{6} \cos 1 = -0.090050$ olduğundan öngörü $-9.0050 \cdot 10^{-4}$, $-9.0050 \cdot 10^{-6}$ ve $-9.0050 \cdot 10^{-8}$ olur.
:::

::: hint exr:qdr-midpoint-degree
$[-1, 1]$ üzerinde $1$, $x$ ve $x^{2}$ fonksiyonlarını deneyin. $P_1(x) = x$ Legendre polinomunun sıfırı $0$'dır.
:::

::: solution exr:qdr-midpoint-degree
1. $[-1, 1]$ üzerinde kural $2f(0)$ olur. $1$ ve $x$ için sırasıyla $2$ ve $0$ verir, bunlar doğrudur. $x^{2}$ için $0$ verir, oysa doğru değer $\frac{2}{3}$'tür. Derece 1'dir.
2. Tek düğümlü Gauss kuralında düğüm, $P_1$ polinomunun $0$ sıfırındadır ve ağırlık $\int_{-1}^{1} 1 = 2$'dir. Yani kural $2f(0)$'dır.
:::

::: hint exr:qdr-two-point-gauss
Üssü tek sayı olan kuvvetler simetri nedeniyle iki yanda da 0 verir.
:::

::: solution exr:qdr-two-point-gauss
1. $1$ için: $2 = \int 1$. $x$ ve $x^{3}$ için: iki taraf da 0'dır. $x^{2}$ için: $\frac{1}{3} + \frac{1}{3} = \frac{2}{3} = \int x^{2}$.
2. Kural $\frac{1}{9} + \frac{1}{9} = \frac{2}{9}$ verir ve hata $\frac{2}{5} - \frac{2}{9} = \frac{8}{45}$ olur.
3. Kural $2 \cosh(1/\sqrt{3}) = 2.342696$ verir ve $\int_{-1}^{1} e^{x} = 2 \sinh 1 = 2.350402$'dir. Kural $7.7 \cdot 10^{-3}$ kadar küçüktür.
:::

::: hint exr:qdr-second-difference-step
Pay, katsayıları $1, -2, 1$ olan üç yuvarlanmış değer içerir, bu yüzden hatası en çok $4 \varepsilon M_0$'dır.
:::

::: solution exr:qdr-second-difference-step
1. Hesaplanan pay $f(x + h)(1 + \delta_+) - 2f(x)(1 + \delta_0) + f(x - h)(1 + \delta_-)$ olur ve kesin paydan en çok $(1 + 2 + 1) \varepsilon M_0$ kadar farklıdır. $h^{2}$'ye bölün ve @prop:qdr-central-error içindeki $\frac{h^{2}}{12} f^{(4)}(\xi)$ kesme hatasını ekleyin.
2. $g(h) = \frac{M_4 h^{2}}{12} + \frac{4 \varepsilon M_0}{h^{2}}$ olsun. O zaman $g'(h) = \frac{M_4 h}{6} - \frac{8 \varepsilon M_0}{h^{3}}$ ifadesi $h_*^{4} = 48 \varepsilon M_0/M_4$ noktasında sıfır olur. Orada $g$ fonksiyonunun iki terimi eşittir ve $g(h_*) = \frac{8 \varepsilon M_0}{h_*^{2}} = \frac{2}{\sqrt{3}} \sqrt{\varepsilon M_0 M_4}$ olur. Bu, $\sqrt{\varepsilon}$ mertebesindedir.
3. $\varepsilon = u = 1.1 \cdot 10^{-16}$ ve $M_0 = M_4 = e$ ile: $h_* = (48u)^{1/4} \approx 2.7 \cdot 10^{-4}$ ve sınır $\frac{2}{\sqrt{3}} e \sqrt{u} \approx 3.3 \cdot 10^{-8}$ olur. Yani ikinci fark, $f''$ için yaklaşık 8 basamak verir.
:::

::: hint exr:qdr-open-two
$[0, 3]$ üzerinde $h = 1$ ve $1$, $2$ düğümleriyle çalışın. Çekirdek için $[0, 1]$, $[1, 2]$, $[2, 3]$ aralıklarını ayrı ayrı ele alın.
:::

::: solution exr:qdr-open-two
1. $[0, 3]$ üzerinde moment denklemleri $w_1 + w_2 = 3$ ve $w_1 + 2w_2 = \frac{9}{2}$ olur, bu yüzden $w_1 = w_2 = \frac{3}{2}$. $3h$ genişliğine ölçeklemek $\frac{3h}{2}$ verir.
2. Kural $1$ ve $x$ için kesindir. $x^{2}$ için $\frac{3}{2}(1 + 4) = 7.5$ verir, oysa doğru değer $9$'dur. Derece 1'dir.
3. $K(t) = \frac{(3 - t)^{2}}{2} - \frac{3}{2} \bigl( (1 - t)_+ + (2 - t)_+ \bigr)$. $[0, 1]$ üzerinde bu, $\frac{(3 - t)^{2}}{2} - \frac{3}{2}(3 - 2t) = \frac{t^{2}}{2}$ olur. $[1, 2]$ üzerinde $\frac{(3 - t)^{2}}{2} - \frac{3}{2}(2 - t) = \frac{t^{2} - 3t + 3}{2}$ olur ve $9 - 12 < 0$ olduğundan pozitiftir. $[2, 3]$ üzerinde $\frac{(3 - t)^{2}}{2}$ olur. Böylece $K \ge 0$ olur ve @eq:qdr-peano-mean gereğince $E(f) = \frac{E(x^{2})}{2} f''(\xi) = \frac{9 - 7.5}{2} f''(\xi) = \frac{3}{4} f''(\xi)$. $3h$ genişliğindeki bir aralıkta çekirdek $h^{2}$ ile, integral $h$ ile ölçeklenir ve $\frac{3h^{3}}{4} f''(\xi)$ elde edilir.
:::

::: hint exr:qdr-midpoint-kernel
$K(t) = \int_0^1 (x - t)_+ \, dx - (\frac{1}{2} - t)_+$.
:::

::: solution exr:qdr-midpoint-kernel
$\int_0^1 (x - t)_+ \, dx = \frac{(1 - t)^{2}}{2}$. $t \ge \frac{1}{2}$ için ikinci terim 0'dır, bu yüzden $K(t) = \frac{(1 - t)^{2}}{2}$. $t < \frac{1}{2}$ için $K(t) = \frac{(1 - t)^{2}}{2} - (\frac{1}{2} - t) = \frac{t^{2}}{2}$. İki parça da pozitiftir ve $\int_0^1 K = 2 \int_0^{1/2} \frac{t^{2}}{2} \, dt = \frac{1}{24}$. Ayrıca $E(x^{2})/2 = (\frac{1}{3} - \frac{1}{4})/2 = \frac{1}{24}$. Böylece $E(f) = \frac{1}{24} f''(\xi)$ olur. Bu, dışbükey $f$ için pozitiftir: orta nokta kuralı gerçek değerden küçük kalır.
:::

::: hint exr:qdr-simpson-kernel
$t \ge 0$ için yalnızca $1$ düğümü $(x - t)_+^{3}$ için sıfırdan farklı bir değer verir. Simetri için $(x - t)^{3} = (x - t)_+^{3} - (t - x)_+^{3}$ eşitliğini ve $E$ ifadesinin üçüncü dereceden polinomlarda sıfır olduğunu kullanın.
:::

::: solution exr:qdr-simpson-kernel
1. $0 \le t \le 1$ için $\int_{-1}^{1} (x - t)_+^{3} \, dx = \frac{(1 - t)^{4}}{4}$ ve kural $\frac{1}{3}(1 - t)^{3}$ verir. Böylece $K(t) = \frac{1}{6} \Bigl( \frac{(1 - t)^{4}}{4} - \frac{(1 - t)^{3}}{3} \Bigr) = \frac{(1 - t)^{3}}{6} \cdot \frac{3(1 - t) - 4}{12} = -\frac{(1 - t)^{3}(1 + 3t)}{72}$.
2. $E$, $(x - t)^{3}$ kübik polinomunda sıfır olduğundan $E((x - t)_+^{3}) = E((t - x)_+^{3})$. Kural ve integral $x \mapsto -x$ dönüşümü altında değişmez, bu yüzden $E((t - x)_+^{3}) = E((x + t)_+^{3})$ ve bu $6K(-t)$'dir. Böylece $K(t) = K(-t)$. Sonra $s = 1 - t$ ile $\int_{-1}^{1} K = -\frac{2}{72} \int_0^{1} s^{3}(4 - 3s) \, ds = -\frac{2}{72} \cdot \frac{2}{5} = -\frac{1}{90}$.
:::

::: hint exr:qdr-bernoulli-small
@eq:qdr-bernoulli-recurrence bağıntısını sırayla $k = 1, 2, 3, 4$ için yazın. Her adımda yeni bir bilinmeyen vardır.
:::

::: solution exr:qdr-bernoulli-small
1. $k = 1$: $1 + 2B_1 = 0$, yani $B_1 = -\frac{1}{2}$. $k = 2$: $1 + 3B_1 + 3B_2 = 0$, yani $B_2 = \frac{1}{6}$. $k = 3$: $1 + 4B_1 + 6B_2 + 4B_3 = 4B_3 = 0$, yani $B_3 = 0$. $k = 4$: $1 + 5B_1 + 10B_2 + 10B_3 + 5B_4 = \frac{1}{6} + 5B_4 = 0$, yani $B_4 = -\frac{1}{30}$.
2. $B_4(x) = x^{4} - 2x^{3} + x^{2} - \frac{1}{30}$ ve $\int_0^1 B_4 = \frac{1}{5} - \frac{1}{2} + \frac{1}{3} - \frac{1}{30} = 0$.
3. $B_5 = 0$ ile $k = 6$ durumu $1 - \frac{7}{2} + 21 \cdot \frac{1}{6} - 35 \cdot \frac{1}{30} + 7B_6 = -\frac{1}{6} + 7B_6 = 0$ olur, yani $B_6 = \frac{1}{42}$.
:::

::: hint exr:qdr-three-point-gauss
$\pm \sqrt{3/5}$ noktalarındaki ağırlıklar simetri nedeniyle eşittir.
:::

::: solution exr:qdr-three-point-gauss
1. $5x^{3} - 3x = x(5x^{2} - 3)$ ve sıfırları $0$ ile $\pm \sqrt{3/5}$'tir.
2. $w_0$, 0'daki ağırlık; $w_1$ ise diğer ikisinin ağırlığı olsun. O zaman $w_0 + 2w_1 = 2$ ve $2w_1 \cdot \frac{3}{5} = \frac{2}{3}$, yani $w_1 = \frac{5}{9}$ ve $w_0 = \frac{8}{9}$.
3. Kural $\frac{1}{9}(8 + 5e^{\sqrt{0.6}} + 5e^{-\sqrt{0.6}}) = 2.350337$ verir. Bu değer $6.5 \cdot 10^{-5}$ kadar küçüktür.
:::

::: hint exr:qdr-gauss-weights
$1/\sqrt{3}$ düğümü için $\ell(x) = (\sqrt{3} x + 1)/2$.
:::

::: solution exr:qdr-gauss-weights
1. $\int_{-1}^{1} \ell = 1$ ve $\int_{-1}^{1} \ell^{2} = \frac{1}{4} \int (3x^{2} + 2\sqrt{3} x + 1) = \frac{1}{4}(2 + 2) = 1$.
2. $\ell_0(x) = \frac{x(x - 1)}{2}$. O zaman $\int_{-1}^{1} \ell_0 = \frac{1}{3}$ olur, bu ağırlıktır. Ama $\int_{-1}^{1} \ell_0^{2} = \frac{1}{4} \int (x^{4} - 2x^{3} + x^{2}) = \frac{1}{4} \bigl( \frac{2}{5} + \frac{2}{3} \bigr) = \frac{4}{15}$. $\ell_0^{2}$ polinomunun derecesi 4'tür ve Simpson kuralı yalnızca 3. dereceye kadar kesindir. Bu yüzden @prop:qdr-gauss-weights-positive içindeki argüman uygulanamaz.
:::

::: hint exr:qdr-adaptive-hand
$\sqrt{0.25} = 0.5$, $\sqrt{0.125} = 0.353553$, $\sqrt{0.375} = 0.612372$, $\sqrt{0.625} = 0.790569$ ve $\sqrt{0.875} = 0.935414$ değerlerini kullanın.
:::

::: solution exr:qdr-adaptive-hand
1. $S_1 = \frac{1}{6}(0 + 4 \cdot 0.707107 + 1) = 0.638071$. Yarı aralıklar $0.225592$ ve $0.430934$ verir, bu yüzden $S_2 = 0.656526$ ve $\delta = 0.018455 > 15 \cdot 10^{-3}$. Aralığı bölün.
2. $[0, \frac{1}{2}]$ üzerinde: $S_1 = 0.225592$, $S_2 = 0.232117$, $\delta = 0.006525 \le 15 \cdot 5 \cdot 10^{-4} = 0.0075$. $0.232117 + 0.006525/15 = 0.232552$ değerini kabul edin. $[\frac{1}{2}, 1]$ üzerinde: $\delta = 2.8 \cdot 10^{-5}$, $0.430964$ değerini kabul edin. Sonuç $0.663516$ olur.
3. Hata $\frac{2}{3} - 0.663516 = 3.2 \cdot 10^{-3}$ olur, yani toleransın üç katıdır. Hemen hemen hepsi $[0, \frac{1}{2}]$ aralığından gelir. Orada $S_2$ ifadesinin gerçek hatası $3.6 \cdot 10^{-3}$, $\delta/15$ kestirimi ise yalnızca $4.4 \cdot 10^{-4}$'tür. Kestirim, aralığı yarıya bölmenin hatayı 16'ya böldüğünü varsayar. $[0, h]$ üzerinde $\sqrt{x}$ için Simpson hatası, $h^{3/2}$ ile bir sabitin çarpımıdır, bu yüzden yarıya bölmek hatayı yalnızca $2^{3/2} \approx 2.8$'e böler.
:::

::: hint exr:qdr-midpoint-euler-maclaurin
$T_{2n}$ kuralı, $h/2$ adımıyla eski düğümleri ve orta noktaları kullanır.
:::

::: solution exr:qdr-midpoint-euler-maclaurin
1. $T_{2n} = \frac{h}{2} \bigl( \frac{1}{2} f(a) + \sum_{k = 1}^{n - 1} f(a + kh) + \frac{1}{2} f(b) \bigr) + \frac{h}{2} \sum_{k = 0}^{n - 1} f(a + (k + \frac{1}{2})h) = \frac{1}{2}(T_n + M_n)$.
2. $\Delta_k = f^{(2k - 1)}(b) - f^{(2k - 1)}(a)$ yazın. @thm:qdr-euler-maclaurin teoremini $h/2$ ve $h$ adımlarıyla uygulayınca
$$ M_n - I = 2(T_{2n} - I) - (T_n - I) = \sum_{k = 1}^{m} \frac{B_{2k}}{(2k)!} \bigl( 2 \cdot 2^{-2k} - 1 \bigr) h^{2k} \Delta_k + 2R_m(h/2) - R_m(h) . $$
Kalan en çok $C_m (b - a) \max \lvert f^{(2m)} \rvert \bigl( 2 \cdot 2^{-2m} h^{2m} + h^{2m} \bigr) \le 3 C_m (b - a) h^{2m} \max \lvert f^{(2m)} \rvert$ olur.
3. $k = 1$ için $2^{-1} - 1 = -\frac{1}{2}$ çarpanı, yamuk katsayısı $\frac{B_2}{2}$ ile çarpılır. Böylece $M_n$ ifadesinin baş hatası $-\frac{h^{2}}{24} \Delta_1$ olur. Bu, $T_n$ ifadesinin $\frac{h^{2}}{12} \Delta_1$ baş hatasının eksi yarısıdır.
:::

::: hint exr:qdr-no-degree-2n
Madde 2 için düğüm polinomunu $n$'den küçük dereceli bir polinomla çarpın ve kuralı uygulayın.
:::

::: solution exr:qdr-no-degree-2n
1. $q(x) = \prod_j (x - x_j)^{2}$ olsun, derecesi $2n$'dir. $q$ her düğümde sıfır olduğundan kural $0$ verir. Ama $q \ge 0$ ve $n$ nokta dışında pozitiftir, bu yüzden $\int \omega q > 0$.
2. $r(x) = \prod_j (x - x_j)$ olsun ve $p$ polinomunun derecesi $n$'den küçük olsun. O zaman $rp$ polinomunun derecesi en çok $2n - 1$'dir, bu yüzden $\int \omega rp = \sum_j w_j r(x_j) p(x_j) = 0$. Yani $r$, daha düşük dereceli bütün polinomlara ortogonal, $n$. dereceden monik bir polinomdur ve Bölüm 4'teki teklik sonucuna göre $p_n$'dir. Düğümler $p_n$ polinomunun sıfırlarıdır ve kural her $\ell_j$ için kesindir, bu yüzden $w_j = \int \omega \ell_j$ olur: kural Gauss kuralıdır.
:::

::: hint exr:qdr-golub-welsch-weights
$PP^{T} = I$ olan bir kare matris tersinirdir ve tersi $P^{T}$'dir.
:::

::: solution exr:qdr-golub-welsch-weights
1. $k, l < n$ için $\pi_k \pi_l$ polinomunun derecesi en çok $2n - 2$'dir, bu yüzden kural kesindir: $\sum_j w_j \pi_k(x_j) \pi_l(x_j) = \int \omega \pi_k \pi_l = \delta_{kl}$. Sol taraf $(PP^{T})_{kl}$ değeridir.
2. $P$ matrisi $n \times n$ boyutundadır ve $PP^{T} = I$, bu yüzden $P^{T} = P^{-1}$ ve $P^{T}P = I$. $P^{T}P$ matrisinin $j$. köşegen elemanı $w_j \sum_k \pi_k(x_j)^{2}$ olur, yani 1'dir.
3. $\lVert \pi(x_j) \rVert^{2} = \sum_k \pi_k(x_j)^{2} = 1/w_j$ ve $\pi_0 = (\int \omega)^{-1/2}$. Böylece $v^{(j)}_1 = \pi_0 \sqrt{w_j}$ ve $(v^{(j)}_1)^{2} = w_j/\int \omega$.
:::

::: hint exr:qdr-complex-step-error
$f^{(k)}(x)$ türevleri gerçektir ve $i^{2j + 1} = (-1)^{j} i$.
:::

::: solution exr:qdr-complex-step-error
1. $0 < h < r$ için $f(x + ih) = \sum_k f^{(k)}(x) (ih)^{k}/k!$ Taylor serisi yakınsar ve katsayıları gerçektir. Sanal kısım tek sayı olan $k = 2j + 1$ terimlerinden gelir: $\operatorname{Im} f(x + ih) = \sum_{j \ge 0} (-1)^{j} f^{(2j + 1)}(x) h^{2j + 1}/(2j + 1)!$. $h$'ye bölün.
2. Hata $\sum_{j \ge 1} (-1)^{j} f^{(2j + 1)}(x) h^{2j}/(2j + 1)!$ olur ve her terimin büyüklüğü en çok $M h^{2j}/r^{2j + 1}$'dir. Geometrik toplam $\frac{M}{r} \cdot \frac{h^{2}/r^{2}}{1 - h^{2}/r^{2}} = \frac{M h^{2}}{r^{3}(1 - h^{2}/r^{2})}$ olur.
:::

::: hint exr:qdr-compute-gauss-cc
Madde 2 için $z = i/4$ noktasında $\rho = \lvert z + \sqrt{z^{2} - 1} \rvert$ değerini kullanın ve kökü $\rho > 1$ verecek şekilde seçin.
:::

::: solution exr:qdr-compute-gauss-cc
1. $n = 64$ için Gauss hatası yaklaşık $2 \cdot 10^{-14}$ olur, yani yuvarlama düzeyindedir. Clenshaw-Curtis hatası $9.5 \cdot 10^{-13}$'tür. $n = 128$ için iki hata da yuvarlama düzeyindedir: $10^{-16}$'nın birkaç katı ile $10^{-15}$ arasındadır.
2. $\sqrt{z^{2} - 1} = i\sqrt{17}/4$, bu yüzden $\rho = \frac{1 + \sqrt{17}}{4} \approx 1.281$. O zaman $\rho^{-2n}$ değeri $n = 8, 16, 32$ için $0.019$, $3.6 \cdot 10^{-4}$ ve $1.3 \cdot 10^{-7}$ olur. Bunlar Gauss hatalarına, yani $2.3 \cdot 10^{-2}$, $4.4 \cdot 10^{-4}$ ve $1.6 \cdot 10^{-7}$ değerlerine yakındır. Clenshaw-Curtis de burada $\rho^{-2n}$ değerini izler ve $n = 32$ için $\rho^{-n} = 3.6 \cdot 10^{-4}$ değerinin çok altındadır.
:::
