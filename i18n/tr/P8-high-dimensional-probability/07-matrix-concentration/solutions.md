---
title: Çözümler
source: content/P8-high-dimensional-probability/07-matrix-concentration/solutions.md
source_hash: "655b0fc0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:mci-opening
1. $f(A) = Q \operatorname{diag}(\lambda_i^2) Q^{\mathsf T} = Q \operatorname{diag}(\lambda_i) Q^{\mathsf T} \, Q \operatorname{diag}(\lambda_i) Q^{\mathsf T} = AA$, çünkü $Q^{\mathsf T} Q = I$.
2. $\lambda < 0$ için $e^{\lambda x}$ fonksiyonu azalandır. O zaman $\lambda_{\max}(S) \ge t$ olayı $e^{\lambda \lambda_{\max}(S)} \le e^{\lambda t}$ olayıdır ve Markov eşitsizliği böyle bir olay hakkında hiçbir şey söylemez.
3. $e^S$'nin bütün özdeğerleri eşit olmalıdır, yani bir $c$ sayısı ile $S = cI$ olur.
:::

::: answer chk:mci-order
1. $A = \operatorname{diag}(1, 0)$ ve $B = \operatorname{diag}(0, 1)$. $B - A$ matrisinin özdeğerleri $1$ ve $-1$'dir.
2. Birinci eşitsizlik @prop:mci-trace-monotone gereğince doğrudur, çünkü $x^3$ fonksiyonu $\mathbb{R}$ üzerinde artandır. İkincisi $A = -I$ ve $B = 0$ için yanlıştır. $A \succeq 0$ ise doğrudur.
3. Her ikisi de her simetrik $A$ için geçerlidir. Bunu, özdeğerler üzerinde $x \le \lVert A \rVert$ ve $1 + x \le e^x$ için @lem:mci-order-rules içindeki madde 3 verir.
:::

::: answer chk:mci-golden-thompson
1. Evet. Bu, pozitif tanımlı olan $e^{A/2} e^B e^{A/2}$ matrisinin izidir.
2. Simetrik $U$ ve $V$ için $UV - VU$ matrisinin devriği $VU - UV$'dir. Buna göre $0 \le \lVert UV - VU \rVert_F^2 = \operatorname{tr}\big( (VU - UV)(UV - VU) \big) = 2 \operatorname{tr}(U^2 V^2) - 2 \operatorname{tr}\big( (UV)^2 \big)$.
3. $k$'den $k - 1$'e geçiş adımında. Bu adım $r = q/2$ ile $Z^{2q}$'yu $(Z^2)^{2r}$ olarak yazar ve bunun $q = 1$'de bitmesi gerekir.
:::

::: answer chk:mci-ahlswede-winter
1. Her iki taraf da $n$'dir.
2. $\sum_i X_i$ matrisinin köşegen üzerindeki elemanları bağımsız sayıların toplamlarıdır. Buna göre $\mathbb{E} \operatorname{tr} \exp(\sum_i X_i) = \sum_j \prod_i \mathbb{E} e^{(X_i)_{jj}} = \operatorname{tr} \exp\big( \sum_i \log \mathbb{E} e^{X_i} \big)$ ve bu bir eşitliktir.
3. Öyle değillerse $\mathbb{E} e^{X_i}$ matrisi tanımlı değildir.
:::

::: answer chk:mci-lieb
1. $D(a \Vert b) = a \log \frac ab - a + b$. $\tau > 0$ değişkeninin $\tau h + a - D(\tau \Vert a) = \tau h - \tau \log \frac{\tau}{a} + \tau$ fonksiyonunun türevi $h - \log \frac \tau a$'dır. Buna göre maksimumu $\tau = a e^h$ noktasındadır ve değeri $a e^h = e^{h + \log a}$'dır.
2. $f(A) = \operatorname{tr} A$, doğrusal bir fonksiyon.
3. Hayır. $n = 1$ için bu, $a$'ya göre kesin dışbükey olan $e^{h + a}$'dır. @thm:mci-lieb içindeki logaritma gereklidir.
:::

::: answer chk:mci-bernstein
1. $\sigma^2 = N \lVert \mathbb{E} X_1^2 \rVert$. $N$ ile bölündükten sonra sınır $\sqrt{2 \lVert \mathbb{E} X_1^2 \rVert \log(2n)/N} + \frac{M \log(2n)}{3N}$ olur.
2. Bu $t$ değerleri için üs en az $-\frac{t^2}{2\sigma^2} \ge -\log(2n)$'dir, dolayısıyla sınır en az $1$'dir.
3. O zaman $\mu_+ = 0$ olur. $\lambda_{\max}(S) \ge 0$ olayının olasılığı $1$'dir ve sınır $n$'dir.
:::

::: answer chk:mci-logarithm
1. $r(I) = n$. Rankı $k \ge 1$ olan bir izdüşüm için $k$'dir. Üçüncü matris için $1 + \frac12 + \frac14 + \frac18 = 1.875$'tir.
2. Geriye kalan, $D$ matrisidir. Buna göre $\sigma$, $\sqrt n$'den $1$'e iner; normun beklenen değeri de $\sqrt n$ mertebesinden $\sqrt{\log n}$ mertebesine iner. İkisinin oranı bir sabitten $\sqrt{2 \log n}$'ye büyür.
3. Her iki durumda $\lVert V \rVert = \sigma^2$'dir, dolayısıyla üsler eşittir. $\sigma^2 I$ için çarpan $8n$'dir ve bu $2n$'den kötüdür. $\sum_i \mathbb{E} X_i^2$ için, etkin rank $n/4$'ten küçükse çarpan $2n$'den iyidir, ama sınır yalnızca $t \ge \sigma + \frac M3$ için geçerlidir.
:::

::: answer chk:mci-uses
1. $A - \mathbb{E} A$ matrisinin köşegen dışındaki elemanları $\pm \frac12$'dir, dolayısıyla $M = \frac12$ ve $\sigma^2 = \frac{n-1}{4}$ olur. Beklenen değer $\frac12 (J - I)$'dır; burada $J$'nin bütün elemanları $1$'dir. Bunun normu $\frac{n-1}{2}$'dir.
2. $P$, beklenen değeri $BC$ olan $N$ bağımsız matrisin ortalamasıdır. Böyle bir ortalamanın hatası bir terimin varyansına ve $N$'ye bağlıdır, olası değerlerin sayısına bağlı değildir. $K$ terimin uzunlukları $p_k$ olasılıklarının ve $\lVert B \rVert_F$ ile $\lVert C \rVert_F$'nin içindedir.
3. $Y = A$ ve $\hat A = A$ olur, dolayısıyla hata $0$'dır. Sınır pozitiftir, çünkü ispat $\frac1q - 1$ yerine $\frac1q$ koyar.
:::

::: answer chk:mci-computing
1. Burada $\theta = 0$, $\tau = 1$ ve $\phi = \frac \pi4$'tür. $Re_1 = (1, -1)/\sqrt2$ ve $Re_2 = (1, 1)/\sqrt2$ vektörleri özvektördür ve $R^{\mathsf T} A R = \operatorname{diag}(1, 3)$ olur.
2. Karelerin toplamı $0$'dır, dolayısıyla döngü başlamaz. Algoritma $\operatorname{diag}(f(a_{11}), \ldots, f(a_{nn}))$ matrisini döndürür.
3. $1 - \frac{2}{n(n-1)}$ çarpanı $0$'dır. Buna göre bir dönme yeterlidir.
:::

## Alıştırmalar

::: solution exr:mci-signs
Bütün $A_i^2 = e_i e_i^{\mathsf T}$'dir, dolayısıyla $\sigma^2 = \lVert I \rVert = 1$ olur. $S$ matrisi köşegendir ve elemanları $\pm 1$'dir, dolayısıyla $\lVert S \rVert = 1$ olur. Birinci sınır $\sqrt{2 \log(2n)}$'dir. İkincisinde $M = 1$'dir ve bu sınır $\frac13 \log(2n)$ kadar daha büyüktür. Her ikisinde de bu örneğin gerektirmediği bir logaritma vardır.
:::

::: solution exr:mci-projection
$P$'nin özdeğerleri, katlılığı $k$ olan $1$ ve katlılığı $n - k$ olan $0$'dır. Her iki sayıda $e^{sx} = 1 + (e^s - 1)x$ olur, dolayısıyla @eq:mci-function $e^{sP} = I + (e^s - 1)P$ verir. İz $n - k + k e^s$'dir. Aynı şekilde $x \in \{0, 1\}$ için $\log(1 + ax) = x \log(1 + a)$ olur, dolayısıyla $\log(I + aP) = \log(1 + a) \, P$ elde edilir.
:::

::: solution exr:mci-congruence
Evet. Pozitif yarı tanımlı bir matris simetriktir, dolayısıyla $CAC = CAC^{\mathsf T}$ olur ve @lem:mci-order-rules içindeki madde 1 uygulanır. İspat yalnızca $C$'nin simetrik olduğunu kullanır.
:::

::: solution exr:mci-number
$n = 100$ için $\log 200 = 5.298$'dir. Sınır $\sqrt{10.597} + 1.766 = 3.255 + 1.766 = 5.021$'dir. $n = 10^6$ için $5.387 + 4.836 = 10.223$'tür. Boyut $10^4$ katına çıkar, sınır ise yaklaşık $2$ katına çıkar.
:::

::: solution exr:mci-trace-monotone
$\alpha_1 \ge \cdots \ge \alpha_n$ ve $\beta_1 \ge \cdots \ge \beta_n$, $A$ ve $B$'nin özdeğerleri olsun. @lem:mci-order-rules içindeki madde 2 gereğince her $k$ için $\alpha_k \le \beta_k$ olur. Buna göre $\operatorname{tr} f(A) = \sum_k f(\alpha_k) \le \sum_k f(\beta_k) = \operatorname{tr} f(B)$.
:::

::: solution exr:mci-inverse
$z = A^{-1} x$ koyalım. O zaman $\langle x, y \rangle = \langle Az, y \rangle$ olur ve
$$ 2 \langle x, y \rangle - \langle y, Ay \rangle = \langle z, Az \rangle - \langle y - z, A(y - z) \rangle \le \langle z, Az \rangle = \langle x, A^{-1} x \rangle , $$
burada $y = z$ için eşitlik vardır. $A \preceq B$ ise $B$ pozitif tanımlıdır ve her $y$ için $B$'ye ait ifade en çok $A$'ya ait ifade kadardır. Buna göre $B$ için maksimum en çok $A$ için maksimum kadardır, yani $\langle x, B^{-1} x \rangle \le \langle x, A^{-1} x \rangle$ olur.
:::

::: solution exr:mci-rectangular
$X^\ast$ matrisinin karesi şudur:
$$ (X^\ast)^2 = \begin{bmatrix} XX^{\mathsf T} & 0 \\ 0 & X^{\mathsf T} X \end{bmatrix} , $$
dolayısıyla $\lVert X^\ast \rVert = \lVert X \rVert$ olur. $(u, v)$, $X^\ast$ matrisinin $\mu$ özdeğeri için bir özvektörü ise $(u, -v)$ de $-\mu$ için bir özvektördür. Buna göre özdeğerler $0$'ın çevresinde simetrik olarak yer alır ve $\lambda_{\max}(X^\ast) = \lVert X^\ast \rVert = \lVert X \rVert$ olur.

$X_i^\ast$ matrisleri bağımsızdır, simetriktir ve mertebeleri $m + n$'dir. Beklenen değerleri $0$, normları en çok $M$'dir. $\sum_i \mathbb{E} (X_i^\ast)^2$ matrisinin köşegen blokları $\sum_i \mathbb{E} X_i X_i^{\mathsf T}$ ve $\sum_i \mathbb{E} X_i^{\mathsf T} X_i$'dir, dolayısıyla normu $\sigma^2$'dir. $X_i^\ast$ matrislerinin toplamı $S^\ast$'dır ve $\lVert S \rVert = \lambda_{\max}(S^\ast)$ olur. Buna göre @eq:mci-bernstein-one ve @cor:mci-expectation içindeki $\mathbb{E} \lambda_{\max}$ sınırı, her ikisi de $m + n$ boyutunda alınarak, iddiayı verir.
:::

::: solution exr:mci-expectation
1. $\sigma = 0$ ise hemen hemen kesin olarak $S = 0$'dır. $\sigma > 0$ olsun, dolayısıyla $M > 0$ olur. $n = 1$ ise $\mathbb{E} \lambda_{\max}(S) = \mathbb{E} S = 0$ olur ve bu, sınırın kendisidir. $n \ge 2$ ve $L = \log n > 0$ olsun. Dışbükey $e^{\lambda x}$ fonksiyonu için Jensen eşitsizliği (@prop:lsp-jensen) ve @eq:mci-bernstein-moment şunu verir:
$$ e^{\lambda \mathbb{E} \lambda_{\max}(S)} \le \mathbb{E} e^{\lambda \lambda_{\max}(S)} \le \mathbb{E} \operatorname{tr} e^{\lambda S} \le n e^{g \sigma^2} . $$
Logaritma alın ve $\lambda$ ile bölün. $\frac1\lambda = \frac M3 + \frac{\sigma}{\sqrt{2L}}$ için $\lambda < \frac3M$ ve $1 - \frac{\lambda M}{3} = \frac{\lambda \sigma}{\sqrt{2L}}$ olur. Buna göre
$$ \frac L\lambda + \frac{\lambda \sigma^2}{2(1 - \lambda M/3)} = \frac{ML}{3} + \frac{\sigma \sqrt{2L}}{2} + \frac{\sigma \sqrt{2L}}{2} = \sigma \sqrt{2L} + \frac M3 L . $$

2. $\tilde X_i$, köşegeninde $X_i$ ve $-X_i$ blokları bulunan $2n$ mertebeli matris olsun. Bu matrisler bağımsızdır ve beklenen değerleri $0$'dır, normları en çok $M$'dir ve $\sum_i \mathbb{E} \tilde X_i^2$ matrisinin iki eşit bloğu vardır, dolayısıyla $\sigma$ değişmez. Toplamlarının en büyük özdeğeri $\max(\lambda_{\max}(S), \lambda_{\max}(-S)) = \lVert S \rVert$'dir. Şimdi $2n$ boyutunda madde 1, @eq:mci-expectation ile aynıdır.
:::

::: solution exr:mci-commuting
1. $Ax = \alpha x$ ise $A(Bx) = BAx = \alpha Bx$ olur. Buna göre $B$, $A$'nın her özuzayını kendisine götürür ve orada simetriktir. Spektral teorem (@thm:spectral-real) gereğince $A$'nın her özuzayının, $B$'nin özvektörlerinden oluşan bir ortonormal tabanı vardır. Bunlar birlikte, $Au_i = \alpha_i u_i$ ve $Bu_i = \beta_i u_i$ olan bir $u_1, \ldots, u_n$ ortonormal tabanı oluşturur. Hem $e^{A+B}$ hem $e^A e^B$, $u_i$'yi $e^{\alpha_i + \beta_i} u_i$'ye götürür.
2. $e^A e^B$ matrisi şimdi simetriktir, dolayısıyla $e^A e^B = (e^A e^B)^{\mathsf T} = e^B e^A$ olur. $A = \log e^A$ matrisi $e^A$'nın bir polinomudur ve $B$, $e^B$'nin bir polinomudur. Buna göre $A$ ve $B$ değişmelidir.
:::

::: solution exr:mci-three
$A = sa$, $B = sb$ ve $C = sc$ yazalım. O zaman $a^2 = b^2 = c^2 = I$ ve $a + b + c = 0$ olur. Buna göre $e^A = (\cosh s) I + (\sinh s) a$ olur; $b$ ve $c$ için de aynı şekildedir. Üç matrisin hepsinin izi $0$, determinantı $-1$'dir. Köşegen üzerindeki elemanların hesabıyla, çarpımların izleri $\operatorname{tr}(ab) = \operatorname{tr}(ac) = \operatorname{tr}(bc) = -1$'dir.

$abc$ matrisi ortogonaldir ve determinantı $-1$'dir, dolayısıyla özdeğerleri $1$ ve $-1$ olan bir yansımadır ve izi $0$'dır. Üç üstelin çarpımının izi şudur:
$$ 2 \cosh^3 s + \cosh s \sinh^2 s \, (-1 - 1 - 1) = \cosh s \, (2 \cosh^2 s - 3 \sinh^2 s) = \cosh s \, (2 - \sinh^2 s) . $$

$A + B + C = 0$ olduğu için öbür iz $2$'dir. $y = \cosh s \ge 1$ koyalım. $\lvert y(3 - y^2) \rvert < 2$ olması gerekir. $y > 1$ için $2 - y(3 - y^2) = (y - 1)^2 (y + 2) > 0$ ve $y < 2$ için $2 + y(3 - y^2) = (2 - y)(y + 1)^2 > 0$ olur. Buna göre cevap $1 < \cosh s < 2$, yani $0 < \lvert s \rvert < \log(2 + \sqrt3) = 1.317$'dir. $s = 1.146$ değeri bu aralıktadır.
:::

::: solution exr:mci-variational
$P = e^{H + \log A}$ olsun, dolayısıyla $\log P = H + \log A$ olur. Pozitif tanımlı bir $T$ için
$$ D(T \Vert P) = \operatorname{tr}(T \log T - TH - T \log A - T + P) . $$
Buna göre
$$ \operatorname{tr}(TH) + \operatorname{tr} A - D(T \Vert A) = \operatorname{tr}(TH - T \log T + T \log A + T) = \operatorname{tr} P - D(T \Vert P) . $$
@thm:mci-joint-convexity gereğince bu en çok $\operatorname{tr} P$'dir ve eşitlik yalnızca $T = P$ için vardır.
:::

::: solution exr:mci-root
Önce $B$ pozitif tanımlı olsun. @lem:mci-order-rules içindeki madde 1 gereğince $B^{-1/2} A B^{-1/2} \preceq I$ olur. $K = A^{1/2} B^{-1/2}$ için bu, $K^{\mathsf T} K \preceq I$ demektir, dolayısıyla $\lVert K \rVert \le 1$ olur. $D = B^{-1/4} A^{1/2} B^{-1/4}$ matrisi simetriktir ve $B^{1/4} D B^{-1/4} = A^{1/2} B^{-1/2} = K$ olur. Buna göre $D$'nin özdeğerleri $K$'nin özdeğerleridir. Bir özdeğerin mutlak değeri en çok $\lVert K \rVert \le 1$'dir, dolayısıyla $D \preceq I$ olur. $C = B^{1/4}$ ile lemmanın madde 1'i $A^{1/2} \preceq B^{1/2}$ verir.

Genel durumda $\eta > 0$ için $A \preceq B + \eta I$ olur ve bu matris pozitif tanımlıdır. Buna göre $A^{1/2} \preceq (B + \eta I)^{1/2}$ olur. Sağ tarafın özvektörleri $B$'nin özvektörleri, özdeğerleri $\sqrt{\beta_i + \eta}$'dır, dolayısıyla $\eta \to 0$ iken sağ taraf $B^{1/2}$'ye yakınsar. Sıralama limitte korunur, çünkü kuadratik formlar yakınsar.
:::

::: solution exr:mci-coupons
1. $j$ kuponu hiç çıkmazsa $I_j$ değeri $1$, aksi hâlde $0$ olsun, dolayısıyla $Z = \sum_j I_j$ olur. $j \ne k$ için
$$ \mathbb{E} I_j I_k = \Big( 1 - \frac2n \Big)^N \le \Big( 1 - \frac1n \Big)^{2N} = \mathbb{E} I_j \, \mathbb{E} I_k . $$
Buna göre kovaryanslar en çok $0$'dır ve $\operatorname{Var} Z \le \sum_j \operatorname{Var} I_j \le \mathbb{E} Z$ olur. $n \ge 2$ için $\log(1 - \frac1n) \ge -\frac1n - \frac{1}{n^2}$ olur. Buna göre
$$ \mathbb{E} Z = n \Big( 1 - \frac1n \Big)^N \ge n \exp\Big( - (1 - \eta) \Big( 1 + \frac1n \Big) \log n \Big) = n^{\eta - (1 - \eta)/n} \to \infty . $$
Chebyshev eşitsizliği (@thm:chebyshev-inequality) gereğince $\mathbb{P}(Z = 0) \le \operatorname{Var} Z/(\mathbb{E} Z)^2 \le 1/\mathbb{E} Z \to 0$ olur.

2. İkinci satırın $n$ yerine bir $C$ sabitiyle geçerli olduğunu varsayalım. $\delta = \frac12$ ve $N = \lfloor \frac12 n \log n \rfloor$ alalım. O zaman $\mu_-/M = N/n \to \infty$ olur ve $e^{-1/2}/(1/2)^{1/2} = 0.858$ tabanı $1$'den küçüktür. Buna göre $\mathbb{P}(\lambda_{\min}(S) \le \frac{N}{2n}) \to 0$ olur. Ama $\eta = \frac12$ ile madde 1 gereğince $\lambda_{\min}(S) = 0$ olasılığı $1$'e yakınsar. Bu bir çelişkidir.
:::

::: solution exr:mci-khinchin
$\lambda > 0$ olsun. İşaretler için, $\cosh x \le e^{x^2/2}$ olduğundan, @lem:mci-order-rules içindeki madde 3 gereğince $\mathbb{E} e^{\lambda \varepsilon_i A_i} = \cosh(\lambda A_i) \preceq e^{\lambda^2 A_i^2/2}$ olur. Dağılımı $N(0, 1)$ olan $g_i$ için, $A_i$'nin her $x$ özdeğerinde $\mathbb{E} e^{\lambda g_i x} = e^{\lambda^2 x^2/2}$ olur, dolayısıyla $\mathbb{E} e^{\lambda g_i A_i} = e^{\lambda^2 A_i^2/2}$ elde edilir. Her iki durumda elemanlar integrallenebilirdir ve @thm:mci-log-monotone gereğince beklenen değerin logaritması $\preceq \frac{\lambda^2}{2} A_i^2$ olur. $S$ toplam olsun. O zaman @thm:mci-master ve @prop:mci-trace-monotone şunu verir:
$$ \mathbb{E} \operatorname{tr} e^{\lambda S} \le \operatorname{tr} \exp\Big( \frac{\lambda^2}{2} \sum_i A_i^2 \Big) \le n e^{\lambda^2 \sigma^2/2} . $$

*Kuyruk.* $t > 0$ için @prop:mci-laplace içinde $\lambda = t/\sigma^2$ alalım. Bu, $\mathbb{P}(\lambda_{\max}(S) \ge t) \le n e^{-t^2/(2\sigma^2)}$ verir. $-S$ matrisinin dağılımı $S$'ninkiyle aynıdır ve birleşim sınırı $2n$ çarpanını verir. $t = 0$ için sınır $2n \ge 1$'dir.

*Beklenen değer.* $A_i$ yerine, köşegeninde $A_i$ ve $-A_i$ blokları bulunan $2n$ mertebeli matrisi koyalım. Bu, $\sigma$'yı değiştirmez ve yeni toplamın en büyük özdeğeri $\lVert S \rVert$'dir. @exr:mci-expectation alıştırmasında olduğu gibi, Jensen eşitsizliği $\mathbb{E} \lVert S \rVert \le \frac{\log(2n)}{\lambda} + \frac{\lambda \sigma^2}{2}$ verir. $\lambda = \sqrt{2 \log(2n)}/\sigma$ için bu $\sigma \sqrt{2 \log(2n)}$'dir.
:::

::: solution exr:mci-lower
$v_i = A_i x$ ve $s = \sum_i \lvert v_i \rvert^2$ olsun. O zaman $\lvert Sx \rvert^2 = \sum_{i,j} \varepsilon_i \varepsilon_j \langle v_i, v_j \rangle = s + 2 \sum_{i<j} \varepsilon_i \varepsilon_j \langle v_i, v_j \rangle$ olur. Farklı $i < j$ ikilileri için $\varepsilon_i \varepsilon_j$ çarpımlarının beklenen değeri $0$, karesi $1$, ikisinin çarpımının beklenen değeri $0$'dır. Buna göre $\mathbb{E} \lvert Sx \rvert^2 = s$ ve
$$ \mathbb{E} \lvert Sx \rvert^4 = s^2 + 4 \sum_{i<j} \langle v_i, v_j \rangle^2 \le s^2 + 2 \sum_{i \ne j} \lvert v_i \rvert^2 \lvert v_j \rvert^2 \le 3s^2 . $$

Bir $Y \ge 0$ rastgele değişkeni için $\frac32$ ve $3$ üsleriyle Hölder eşitsizliği (@thm:lsp-holder) $\mathbb{E} Y^2 = \mathbb{E} Y^{2/3} Y^{4/3} \le (\mathbb{E} Y)^{2/3} (\mathbb{E} Y^4)^{1/3}$ verir. $Y = \lvert Sx \rvert$ ile bu $s \le (\mathbb{E} Y)^{2/3} (3s^2)^{1/3}$ olur, dolayısıyla $\mathbb{E} \lvert Sx \rvert \ge \sqrt{s/3}$ elde edilir. $x$, $\sum_i A_i^2$ matrisinin en büyük özdeğeri $\sigma^2$ için bir birim özvektörü olsun. O zaman $s = \sum_i \langle x, A_i^2 x \rangle = \sigma^2$ ve $\mathbb{E} \lVert S \rVert \ge \mathbb{E} \lvert Sx \rvert \ge \sigma/\sqrt3$ olur.
:::

::: solution exr:mci-schatten
1. $q = 1$ için her iki taraf $2 \operatorname{tr} A^2$'dir. $q \ge 3$ olsun. Teleskopik bir toplam $W^q - Z^q = \sum_{j=0}^{q-1} W^j (W - Z) Z^{q-1-j} = 2 \sum_j W^j A Z^{q-1-j}$ verir. $w_k$, $u_k$ sırasıyla $W$'nin özdeğerleri ve ortonormal özvektörleri, $z_l$, $v_l$ de $Z$'ninkiler olsun. O zaman
$$ \operatorname{tr}(A W^j A Z^{q-1-j}) = \sum_{k,l} w_k^j \, z_l^{q-1-j} \, \langle u_k, A v_l \rangle^2 . $$
Ağırlıklı ortalamalar eşitsizliği gereğince $\lvert w \rvert^j \lvert z \rvert^{q-1-j} \le \frac{j}{q-1} \lvert w \rvert^{q-1} + \frac{q-1-j}{q-1} \lvert z \rvert^{q-1}$ olur. Birinci ağırlıkların $j$ üzerinden toplamı $\frac q2$'dir, ikincilerin toplamı da öyledir. $q - 1$ çift olduğu için mutlak değerleri atabiliriz ve
$$ \operatorname{tr}\big( A(W^q - Z^q) \big) \le 2 \cdot \frac q2 \sum_{k,l} (w_k^{q-1} + z_l^{q-1}) \langle u_k, A v_l \rangle^2 = q \operatorname{tr}\big( A^2 (W^{q-1} + Z^{q-1}) \big) . $$

2. $q = 2p - 1$ olsun. O zaman $\operatorname{tr} S^{2p} = \sum_i \varepsilon_i \operatorname{tr}(A_i S^q)$ olur. $i$'yi ve öbür bütün işaretleri sabit tutalım; $W$ ve $Z$, $S$'nin $\varepsilon_i = 1$ ve $\varepsilon_i = -1$ için değerleri olsun. Buna göre $W - Z = 2A_i$ olur ve madde 1 gereğince $\varepsilon_i$ üzerinden beklenen değer şudur:
$$ \frac12 \operatorname{tr}\big( A_i (W^q - Z^q) \big) \le q \cdot \frac12 \operatorname{tr}\big( A_i^2 (W^{q-1} + Z^{q-1}) \big) , $$
sağ taraf, $\operatorname{tr}(A_i^2 S^{q-1})$'in $\varepsilon_i$ üzerinden beklenen değerinin $q$ katıdır. Öbür işaretler üzerinden beklenen değer alın ve $i$ üzerinden toplayın.

3. $V$ ve $T$ pozitif yarı tanımlı, özdeğerleri $\nu_k$ ve $\tau_l$, ortonormal özvektörleri $x_k$ ve $y_l$ olsun. $c_{kl} = \langle x_k, y_l \rangle^2$ ağırlıklarının toplamı hem $k$ üzerinden hem $l$ üzerinden $1$'dir. $p > 1$ ve $p' = \frac{p}{p-1}$ için, $(k, l)$ ikililerinin sonlu kümesinde bu ağırlıklarla @thm:lsp-holder şunu verir:
$$ \operatorname{tr}(VT) = \sum_{k,l} c_{kl} \nu_k \tau_l \le \Big( \sum_{k,l} c_{kl} \nu_k^p \Big)^{1/p} \Big( \sum_{k,l} c_{kl} \tau_l^{p'} \Big)^{1/p'} = (\operatorname{tr} V^p)^{1/p} (\operatorname{tr} T^{p'})^{1/p'} . $$
$p = 1$ için madde 2 iddianın kendisidir. $p > 1$ için $T = S^{2p-2}$ alalım, dolayısıyla $T^{p'} = S^{2p}$ olur. $m = \mathbb{E} \operatorname{tr} S^{2p}$ ve içbükey $x^{1/p'}$ fonksiyonu için Jensen eşitsizliği ile madde 2, $m \le (2p - 1) (\operatorname{tr} V^p)^{1/p} m^{1/p'}$ verir. $m > 0$ ise $m^{1/p'}$ ile bölün ve $p$'nci kuvveti alın. $m = 0$ ise ispatlanacak bir şey yoktur.

4. $\lVert S \rVert^{2p} \le \operatorname{tr} S^{2p}$ ve $\operatorname{tr} V^p \le n \sigma^{2p}$ olduğu için $\mathbb{E} \lVert S \rVert \le m^{1/(2p)} \le \sqrt{2p - 1} \; n^{1/(2p)} \sigma$ elde ederiz. $p = \max(1, \lceil \log n \rceil)$ için $n^{1/(2p)} \le \sqrt e$ ve $2p - 1 \le 1 + 2 \log n$ olur. Buna göre $\mathbb{E} \lVert S \rVert \le \sqrt{e(1 + 2 \log n)} \, \sigma$ olur.

Buchholz, $(2p - 1)^p$ yerine $(2p - 1)!! = 1 \cdot 3 \cdots (2p - 1)$ konabileceğini Gauss değişkenleri için [@buchholz2001] ve işaretler için [@buchholz2005] ispatladı. Daha küçük hiçbir sabit bütün $N$ için geçerli değildir. $n = 1$ ve $A_i = N^{-1/2}$ alalım. $N \to \infty$ iken sol taraf, bir $N(0, 1)$ değişkeninin $2p$ mertebeli momentine yakınsar ve bu moment $(2p - 1)!!$'dir.
:::

::: solution exr:mci-families
Paketin testi $100$ çekiliş yapar. Toeplitz ailesi için $\sigma = 3.317, 4.796, 6.856$, dolu aile için $\sigma = \sqrt n$'dir.

| $n$ | köşegen | Toeplitz | dolu | sınır $\sqrt{2 \log(2n)}$ |
| --- | --- | --- | --- | --- |
| $8$ | $1$ | $1.56$ | $1.63$ | $2.35$ |
| $16$ | $1$ | $1.67$ | $1.78$ | $2.63$ |
| $32$ | $1$ | $1.80$ | $1.85$ | $2.88$ |

Köşegen aile için norm her çekilişte $\sigma$'dır. Buna göre bu aile işaretler için logaritma gerektirmez, ama Gauss değişkenleri için gerektirir (@ex:mci-gaussian-diagonal). Dolu aile için oran, @ex:mci-gaussian-full içindeki ispatın işaretlerle yapılmasıyla, sınırlıdır. Toeplitz ailesinin sayıları dolu ailenin sayılarına yakındır ve Toeplitz ailesi için oranın büyük $n$'de sınırlı olup olmadığını bize söyleyemez. Sınırlı değildir. Mark Meckes'in bir teoremi [@meckes2007] gereğince normun beklenen değeri $\sqrt{n \log n}$ mertebesindedir ve $\sigma \le \sqrt{2n}$'dir.
:::

::: solution exr:mci-lean-congruence
Sıralama, $B - A$'nın pozitif yarı tanımlı olduğunu söyler. Mathlib'de kongrüans, solda $C$ ve sağda eşlenik devrik ile vardır. Gerçek simetrik bir matris için bu yine $C$'dir.

```lean
open scoped MatrixOrder

example {n : Type*} [Fintype n] (A B C : Matrix n n ℝ) (hC : C.IsSymm) (h : A ≤ B) :
    C * A * C ≤ C * B * C := by
  rw [Matrix.le_iff] at h ⊢
  have h1 := h.mul_mul_conjTranspose_same C
  rw [Matrix.conjTranspose_eq_transpose_of_trivial, hC.eq] at h1
  rwa [Matrix.mul_sub, Matrix.sub_mul] at h1
```
:::
