---
title: "Çözümler"
source: content/T2-algebraic-number-theory/05-geometry-of-numbers/solutions.md
source_hash: "cdec6298"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:geon-opening
1. Bu idealdeki normlar $3$'ün katlarıdır. $a^2 + 5b^2 = 3$ denkleminin çözümü yoktur, dolayısıyla $3$ ortaya çıkmaz. $1 + \sqrt{-5}$ elemanının normu $6$'dır ve bu, olanaklı en küçük normdur.
2. $\mathfrak{a}$'da, $\operatorname{N}(\alpha) \leq \frac4\pi\operatorname{N}\mathfrak{a} = 1.27\ldots \cdot \operatorname{N}\mathfrak{a}$ olan bir $\alpha \neq 0$ vardır. Oran pozitif bir tam sayıdır, dolayısıyla $1$'dir ve $\alpha$, $\mathfrak{a}$'yı üretir. Demek ki $\mathbb{Z}[i]$'nin her ideali esastır.
3. İki diskin örtüşmesi iki noktanın bir farkını verir. Bu, yalnızca küme farklar altında kapalı olduğunda kümenin bir noktasıdır. $a, b$ tam sayıları ile $(a + \frac12, b + \frac12)$ noktaları her birim kare için bir tanedir ve farkları $\mathbb{Z}^2$'dedir.
:::

::: answer chk:geon-lattices
1. Hayır. Determinant $1 \cdot 4 - 2 \cdot 3 = -2$'dir, dolayısıyla ürettikleri kafesin eş hacmi $2$ ve $\mathbb{Z}^2$'deki indeksi $2$'dir.
2. $(0, 1) = 2(\frac12, \frac12) - (1, 0)$ olduğundan $(1, 0)$ ve $(\frac12, \frac12)$ vektörleri $\Gamma$'yı üretir. Bağımsızdırlar, dolayısıyla $\Gamma$ bir kafestir ve eş hacmi $\frac12$'dir.
3. $n = 1$ ile @thm:geon-discrete gereğince bunlar $\{0\}$ ve $a > 0$ için $\mathbb{Z}a$ gruplarıdır.
:::

::: answer chk:geon-minkowski
1. Teorem $\pi r^2 > 4$'ü, dolayısıyla $r > 2/\sqrt\pi = 1.12\ldots$'yi gerektirir. Gerçekte kapalı bir disk $r \geq 1$ gerektirir.
2. Hayır. Üzerindeki bir $(x, y) \neq 0$ tam sayı noktası için $y = x\sqrt2$ olurdu ve $\sqrt2$ irrasyoneldir. Bu bir çelişki değildir, çünkü doğru parçasının alanı $0$'dır.
3. @lem:geon-blichfeldt gereğince $x - y \in \Lambda$ olan farklı $x, y \in S$ vardır. $S - y$ ötelemesi $0$'ı ve $x - y$'yi içerir.
:::

::: answer chk:geon-first-uses
1. $5^2 = 25 \equiv -1 \pmod{13}$'tür. $x = 2$ ve $y = 10 - 13 = -3$ olan nokta kafestedir ve $4 + 9 = 13$'tür.
2. O zaman $-1$, $p$ modülünde bir kare değildir, dolayısıyla $u$ yoktur. Sonuç da yanlıştır, çünkü iki karenin toplamı $4$ modülünde hiçbir zaman $3$ değildir.
3. Olanaklı cevaplar, hatası $\lvert 2\sqrt2 - 3 \rvert = 0.17\ldots$ olan $q = 2$, $p_1 = 3$ ve $\lvert 5\sqrt2 - 7 \rvert = 0.07\ldots$ olan $q = 5$, $p_1 = 7$'dir. Her ikisi de $\frac15$'ten küçüktür.
:::

::: answer chk:geon-embedding
1. $r_1 = 0$ ve $r_2 = 1$ ile $j_K(a + bi) = (a, b)$'dir. $(2 + i)$'nin normu $5$'tir ve $d_K = -4$'tür, dolayısıyla eş hacim $\frac12 \cdot 2 \cdot 5 = 5$'tir.
2. Bunlar $\frac12\sqrt3$ ve $\sqrt5$'tir.
3. $1$'in, $1$ dışında hiçbir beşinci kökü gerçek değildir, dolayısıyla $r_1 = 0$ ve $r_2 = 2$'dir. Eş hacim $\frac14\sqrt{125} = 2.79\ldots$'dur.
:::

::: answer chk:geon-bodies
1. Lemma $2 \cdot \frac\pi2 \cdot \frac{t^3}{6} = \frac{\pi t^3}{6}$'yı verir. Her koninin taban alanı $\pi(t/2)^2$ ve yüksekliği $t$'dir, dolayısıyla iki koninin hacmi $2 \cdot \frac13 \cdot \frac{\pi t^2}{4} \cdot t$'dir ve bu aynıdır.
2. Hacim $2t^2$ ve eş hacim $\sqrt{40}$'tır. Demek ki $t^2 = 2\sqrt{40}$ ve $t = 3.55\ldots$'tir. $\alpha = a + b\sqrt{10}$ için iki mutlak değerin toplamı $2\max(\lvert a \rvert, \lvert b \rvert\sqrt{10})$'dur. Demek ki $b = 0$ ve $\lvert a \rvert \leq 1$'dir ve elemanlar $0, 1, -1$'dir.
3. Burada $r_2 = 0$'dır, dolayısıyla $c_1c_2 \geq \sqrt8$ gerekir ve $c_2 = 0.2829$ yeter. Bir örnek, eşleniği $3 - 2\sqrt2 = 0.17\ldots$ olan $\alpha = 3 + 2\sqrt2 = 5.82\ldots$'dir.
:::

::: answer chk:geon-bound
1. $M_K$; $\frac4\pi = 1.27\ldots$, $\sqrt2 = 1.41\ldots$ ve $\frac2\pi\sqrt7 = 1.68\ldots$'dir. Hepsi $2$'den küçüktür. Demek ki sıfırdan farklı her $\mathfrak{a}$ ideali, normu $\pm\operatorname{N}\mathfrak{a}$ olan bir eleman içerir ve esastır.
2. Normları $4$ ve $6$ olan $v = 2$ ve $w = 1 + \sqrt{-5}$ olsun. Oran $\operatorname{Re}(v\bar w)/\operatorname{N}(v) = \frac24$'tür, dolayısıyla $q = 1$'dir ve $w$, normu aynı olan $-1 + \sqrt{-5}$ olur. Oran şimdi $-\frac12$'dir ve $q = 0$'dır. Demek ki $2$, normu $4 = 2 \cdot 2$ olan en kısa bir elemandır. İdeal esas değildir.
3. $n = 3$ ile @eq:geon-lower gereğince sınır, $r_2 = 0$ için $(\frac{27}{6})^2 = 20.25$ ve $r_2 = 1$ için $\frac{\pi^2}{16} \cdot 20.25 = 12.49\ldots$'dur. Diskriminant bir tam sayıdır ve $r_2 = 0$ için pozitiftir.
:::

::: answer chk:geon-hermite
1. $\pi^n \leq 400$ gerekir. $\pi^5 = 306.0\ldots$ ve $\pi^6 = 961.3\ldots$ olduğundan yalnızca $n \leq 5$ olanaklıdır.
2. $\mathbb{Q}$'nun dışındaki bir eleman, $\mathbb{Q}$ ile $K$ arasındaki daha küçük bir cisimde bulunabilir. İspat, $\alpha$'nın $n$ farklı eşleniği olmasını gerektirir.
3. Karmaşık bir $\sigma_1$ için $\lvert\sigma_1(\alpha)\rvert > 1$ değeri $\bar\sigma_1$'de de ortaya çıkar, dolayısıyla $\sigma_1(\alpha)$ gerçek olabilir. $\mathbb{Q}(\zeta_5)$ cismi $\mathbb{Q}(\sqrt5)$'i içerir. $\alpha = \frac12(1 + \sqrt5)$ sayısı, her biri tek bir gömme çiftinde olmak üzere $1.61\ldots$ ve $-0.61\ldots$ değerlerini alır.
:::

## Alıştırmalar

::: solution exr:geon-covolume
Determinant $4 \cdot 3 - 1 \cdot 1 = 11$'dir, dolayısıyla eş hacim $11$'dir. $(5, 4) = (4, 1) + (1, 3)$ ve $(-3, 2) = -(4, 1) + (1, 3)$'tür. Taban değiştirmenin determinantı $1 \cdot 1 - 1 \cdot (-1) = 2$'dir. Demek ki iki vektör kafestedir, ama bir taban değildir. İndeksi $2$ olan bir alt kafes üretirler. Bunun eş hacmi $5 \cdot 2 + 4 \cdot 3 = 22$'dir.
:::

::: solution exr:geon-rotated-square
Döndürülmüş kare dışbükey ve simetriktir ve alanı $9 > 4 = 2^2\operatorname{covol}(\mathbb{Z}^2)$'dir. Demek ki @thm:geon-minkowski uygulanır.
:::

::: solution exr:geon-163
$M_K = \frac4\pi \cdot \frac12 \cdot \sqrt{163} = 8.127\ldots$'dir, dolayısıyla $k \leq 8$'dir. @prop:idfn-class-bound önermesinin ispatı $\operatorname{N}(\alpha) \leq \sqrt{163/3} \cdot \operatorname{N}\mathfrak{a} = 7.37\ldots \cdot \operatorname{N}\mathfrak{a}$'yı verir, dolayısıyla $k \leq 7$'dir.
:::

::: solution exr:geon-congruence
$\mathbb{Z}^2 \to \mathbb{Z}/7\mathbb{Z}$, $(x, y) \mapsto x - 3y$ dönüşümü örten bir homomorfizmadır ve noktalar onun çekirdeğidir. Demek ki indeks $7$'dir. @prop:geon-index gereğince eş hacmi $7$ olan bir kafestirler. $(7, 0)$ ve $(3, 1)$ vektörleri onun içindedir. Determinantları $7$'dir, dolayısıyla indeksi $7/7 = 1$ olan bir alt kafes üretirler ve bir tabandırlar.
:::

::: solution exr:geon-bases
$B\mathbb{Z}^n = B'\mathbb{Z}^n$ olduğunu varsayalım. $B'$'nün her sütunu $B\mathbb{Z}^n$'dedir, dolayısıyla bir $U$ tam sayı matrisi ile $B' = BU$ olur. Aynı biçimde $U'$'de tam sayılar olmak üzere $B = B'U'$ olur. O zaman $B = BUU'$'dür ve $B$ tersinirdir, dolayısıyla $UU' = I$'dır. $U$ ve $U'$'nün determinantları, çarpımı $1$ olan tam sayılardır, dolayısıyla $\det U = \pm1$'dir.

Tersine, $U$'da tam sayılar ve $\det U = \pm1$ olmak üzere $B' = BU$ olsun. Ek matrisli formül gereğince $U^{-1}$'in elemanları tam sayıdır. Demek ki $U\mathbb{Z}^n \subseteq \mathbb{Z}^n$ ve $U^{-1}\mathbb{Z}^n \subseteq \mathbb{Z}^n$'dir; bu, $U\mathbb{Z}^n = \mathbb{Z}^n$'yi ve $B'\mathbb{Z}^n = BU\mathbb{Z}^n = B\mathbb{Z}^n$'yi verir.

$B$ ve $B'$ aynı kafesin tabanları ise $\lvert\det B'\rvert = \lvert\det B\rvert\lvert\det U\rvert = \lvert\det B\rvert$'dir.
:::

::: solution exr:geon-index
$\Lambda = B\mathbb{Z}^n$ olsun ve $\Lambda'$'nün indeksi $m$ olsun. $\lambda \in \Lambda$ için $m\lambda$ elemanı, mertebesi $m$ olan $\Lambda/\Lambda'$ grubunda $0$'dır, dolayısıyla $m\Lambda \subseteq \Lambda'$'dür. Demek ki $\Lambda'$, $\mathbb{R}^n$'yi gerer. $\Lambda$'nın bir alt grubu olarak ayrıktır. @thm:geon-discrete gereğince bir kafestir. $B'$, $\Lambda'$'nün bir tabanının matrisi olsun. $\Lambda' \subseteq \Lambda$ olduğundan bir $A$ tam sayı matrisi ile $B' = BA$ ve $\det A \neq 0$'dır. $x \mapsto Bx$ dönüşümü, $\mathbb{Z}^n$'den $\Lambda$'ya, $A\mathbb{Z}^n$'yi $\Lambda'$'ne gönderen bir izomorfizmadır. Demek ki $m$, $A\mathbb{Z}^n$'nin $\mathbb{Z}^n$'deki indeksidir. Bu, $A$'nın sütunlarının, yani devrik matrisin satırlarının ürettiği alt gruptur. @prop:fab-index-det gereğince $m = \lvert\det A\rvert$'dır. Demek ki şu geçerlidir:
$$ \operatorname{covol}(\Lambda') = \lvert\det B'\rvert = \lvert\det A\rvert\lvert\det B\rvert = m\operatorname{covol}(\Lambda) . $$
$\Lambda' \subseteq \Lambda$ iki kafes ise yine $\det A \neq 0$ ile $B' = BA$'dır ve $\lvert\det A\rvert$ indeksi sonludur.
:::

::: solution exr:geon-compact
$C$ kompakt, dışbükey ve simetrik olsun ve $v(C) \geq 2^n\operatorname{covol}(\Lambda)$ olsun. $k \geq 1$ için $C_k = (1 + \frac1k)C$ olsun. Bu küme sınırlı, dışbükey ve simetriktir ve $v(C_k) = (1 + \frac1k)^nv(C) > 2^n\operatorname{covol}(\Lambda)$'dır. Teorem gereğince $C_k \cap \Lambda$'da bir $\lambda_k \neq 0$ vardır. Bütün $\lambda_k$'ler sınırlı $2C$ kümesindedir, çünkü $C$, $0$'ı içerir ve dışbükeydir. Demek ki sonlu sayıda değerleri vardır ve bir $\lambda$ değeri sonsuz sayıda $k$ için ortaya çıkar. Bu $k$'ler için $\lambda/(1 + \frac1k)$ noktası $C$'dedir. Bu noktalar $\lambda$'ya yakınsar ve $C$ kapalıdır, dolayısıyla $\lambda \in C$'dir.
:::

::: solution exr:geon-x2-2y2
$-2$ için kural gereğince (T1, @thm:qres-supplements) $u^2 \equiv -2 \pmod p$ olan bir $u$ tam sayısı vardır. $x \equiv uy \pmod p$ olan $(x, y) \in \mathbb{Z}^2$ noktaları, eş hacmi $p$ olan bir kafestir. Bunlar için $x^2 + 2y^2 \equiv (u^2 + 2)y^2 \equiv 0 \pmod p$'dir. $x^2 + 2y^2 < 2p$ kümesi, yarı eksenleri $\sqrt{2p}$ ve $\sqrt p$ olan bir elipsin içidir, dolayısıyla alanı $\pi\sqrt2\,p = 4.44\ldots p > 4p$'dir. Dışbükey ve simetriktir. Demek ki kafesin $0$'dan başka bir noktasını içerir. Orada $x^2 + 2y^2$, $p$'nin $0$ ile $2p$ arasındaki bir katıdır, dolayısıyla $p$'dir.
:::

::: solution exr:geon-real-quadratic
Burada $n = 2$ ve $r_2 = 0$'dır, dolayısıyla @eq:geon-lower $\lvert d_K \rvert \geq (\frac{4}{2})^2 = 4$'ü verir. Diskriminant pozitiftir, çünkü işareti $(-1)^{r_2}$'dir. @thm:nrmd-stickelberger gereğince $4$ modülünde $0$ ya da $1$'dir, dolayısıyla $4$'tür ya da en az $5$'tir. @eq:nrmd-quadratic gereğince $4$ değeri $K = \mathbb{Q}(\sqrt1) = \mathbb{Q}$'yu gerektirirdi ve bu cisim kuadratik değildir. Demek ki $d_K \geq 5$'tir. $\mathbb{Q}(\sqrt5)$ cismi için $d_K = 5$'tir.
:::

::: solution exr:geon-short-plane
$r^2 = 4\operatorname{covol}(\Lambda)/\pi$ olsun. $\lvert x \rvert \leq r$ kapalı diski kompakt, dışbükey ve simetriktir ve alanı $\pi r^2 = 4\operatorname{covol}(\Lambda)$'dır. @cor:geon-compact gereğince $\Lambda$'nın bir $v \neq 0$ vektörünü içerir. Demek ki $\frac4\pi = 1.27\ldots$ ile $\lvert v \rvert^2 \leq \frac4\pi\operatorname{covol}(\Lambda)$'dır. A7'nin lemmasındaki sabit $\frac2{\sqrt3} = 1.15\ldots$'tir ve bu daha iyidir. @exr:geon-dense gereğince bu sabit olanaklı en iyisidir.
:::

::: solution exr:geon-linear-forms
$A = (a_{ij})$ olsun, öyle ki $L(x) = Ax$'in bileşenleri $L_i(x)$'tir. $0 < \varepsilon \leq 1$ için, $\lvert L_1(x) \rvert < (1 + \varepsilon)c_1$ ve $i \geq 2$ için $\lvert L_i(x) \rvert < c_i$ olan $x \in \mathbb{R}^n$'lerin $C_\varepsilon$ kümesini düşünün. Bu, merkezi $0$ olan bir açık kutunun $A^{-1}$ altındaki görüntüsüdür, dolayısıyla sınırlı, dışbükey ve simetriktir ve hacmi şudur:
$$ \frac{1}{\lvert D \rvert}\,2(1 + \varepsilon)c_1 \cdot 2c_2 \cdots 2c_n \geq 2^n(1 + \varepsilon) > 2^n = 2^n\operatorname{covol}(\mathbb{Z}^n) . $$
@thm:geon-minkowski gereğince $x_\varepsilon \neq 0$ olan bir $x_\varepsilon \in \mathbb{Z}^n$ içerir. Bütün bu noktalar sınırlı $C_1$ kümesindedir. Demek ki $\varepsilon = 1, \frac12, \frac13, \dots$ için bir $x$ noktası sonsuz kez ortaya çıkar. $i \geq 2$ için $\lvert L_i(x) \rvert < c_i$'yi ve istenildiği kadar küçük $\varepsilon$'lar için $\lvert L_1(x) \rvert < (1 + \varepsilon)c_1$'i sağlar. Demek ki $\lvert L_1(x) \rvert \leq c_1$'dir.
:::

::: solution exr:geon-volume
$B_{r_1,r_2}(t)$'nin hacmi için $V_{r_1,r_2}(t)$ yazın. Bu dışbükey cismin hacmi vardır, çünkü sınırlı ve dışbükeydir. Tümevarım tek bir koordinatla başlar. $B_{1,0}(t)$, uzunluğu $2t$ olan $[-t, t]$ aralığıdır ve $2^1t^1/1! = 2t$'dir. $B_{0,1}(t)$, alanı $\frac{\pi t^2}{4}$ olan $\lvert z \rvert \leq t/2$ diskidir ve $\frac\pi2 \cdot \frac{t^2}{2!}$ aynıdır.

$n = r_1 + 2r_2$ olmak üzere formül $(r_1, r_2)$ için geçerli olsun ve $F = 2^{r_1}(\frac\pi2)^{r_2}$ olsun. Yeni bir gerçek $x$ koordinatı için, dışbükey cisim üzerinde $1$ ve dışında $0$ olan fonksiyona ardışık integraller (N2, @thm:fubini-box) uyguluyoruz. $\lvert x \rvert \leq t$ olan sabit bir $x$ için öteki koordinatlar $B_{r_1,r_2}(t - \lvert x \rvert)$'i dolaşır. $\lvert x \rvert = t$ için bu, hacmi $0$ olan $0$ noktasıdır. Demek ki şu geçerlidir:
$$ V_{r_1+1,r_2}(t) = \int_{-t}^{t} F\,\frac{(t - \lvert x \rvert)^n}{n!}\,dx = 2F\int_0^t \frac{(t - x)^n}{n!}\,dx = 2F\,\frac{t^{n+1}}{(n+1)!} . $$
Yeni bir karmaşık $z = x + iy$ koordinatı için $\lvert z \rvert \leq t/2$ diski üzerinde integral alıyoruz. $z$'nin $F(t - 2\lvert z \rvert)^n/n!$ fonksiyonu orada süreklidir ve kutupsal koordinatlar (N2, @thm:polar-integral) şunu verir:
$$ V_{r_1,r_2+1}(t) = \int_0^{t/2} F\,\frac{(t - 2\rho)^n}{n!}\,2\pi\rho\,d\rho = \frac\pi2 F\int_0^t \frac{(t - s)^n}{n!}\,s\,ds , $$
burada $s = 2\rho$'dur, dolayısıyla $2\pi\rho\,d\rho = \frac\pi2s\,ds$'dir. Kısmi integrasyon şunu verir:
$$ \int_0^t \frac{(t - s)^n}{n!}\,s\,ds = \Bigl[ -\frac{(t - s)^{n+1}}{(n+1)!}\,s \Bigr]_0^t + \int_0^t \frac{(t - s)^{n+1}}{(n+1)!}\,ds = \frac{t^{n+2}}{(n+2)!} . $$
Demek ki $V_{r_1,r_2+1}(t) = \frac\pi2F\,\frac{t^{n+2}}{(n+2)!}$ olur. Her $(r_1, r_2) \neq (0, 0)$ çiftine $(1, 0)$'dan ya da $(0, 1)$'den böyle adımlarla ulaşılır ve formül hepsi için geçerlidir.
:::

::: solution exr:geon-circle
$V = \operatorname{covol}(\Lambda)$ olsun, $P$ bir tabanın hücresi olsun ve $\delta > 0$, bütün $p \in P$'ler için $\lvert p \rvert \leq \delta$ olan bir sayı olsun. $U$, $\lambda \in \Lambda$ ve $\lvert\lambda\rvert \leq R$ olan $\lambda + P$ hücrelerinin birleşimi olsun. Bu hücreler ayrıktır, dolayısıyla $U$'nun alanı $N(R)V$'dir. $U$'nun her $\lambda + p$ noktasının uzunluğu en çok $R + \delta$'dır. Demek ki $N(R)V \leq \pi(R + \delta)^2$'dir.

$R \geq \delta$ ve $\lvert x \rvert \leq R - \delta$ olsun. @eq:geon-tiling gereğince $x = \lambda + p$ ve $\lvert\lambda\rvert \leq \lvert x \rvert + \lvert p \rvert \leq R$'dir. Demek ki $U$, yarıçapı $R - \delta$ olan diski içerir ve $N(R)V \geq \pi(R - \delta)^2$'dir. Birlikte şu elde edilir:
$$ \lvert N(R)V - \pi R^2 \rvert \leq \pi(2R\delta + \delta^2) \leq \pi(2\delta + \delta^2)R \qquad (R \geq 1, \; R \geq \delta) . $$
$1 \leq R < \delta$ için $N(R)V$'nin üst sınırı yine geçerlidir ve $\pi R^2 - N(R)V \leq \pi R^2 \leq \pi\delta R$'dir. Demek ki $c = \pi(2\delta + \delta^2)/V$ olanaklı bir sabittir.
:::

::: solution exr:geon-growth
@thm:geon-ramified-prime teoreminin ispatında $\lvert d_K \rvert \geq a_n$ ve $a_{n+1}/a_n = \frac\pi4(1 + \frac1n)^{2n}$'dir. $(1 + \frac1n)^n$, $e$'ye yakınsadığından oranlar $\frac{\pi e^2}{4} = \bigl( \frac{e\sqrt\pi}{2} \bigr)^2$'ye yakınsar. $c < c' < \frac{e\sqrt\pi}{2}$ olan bir $c'$ seçin. Bütün $n \geq m$'ler için $a_{n+1}/a_n \geq c'^2$ olan bir $m$ vardır. Demek ki $n \geq m$ için $a_n \geq a_mc'^{2(n-m)}$'dir ve şu geçerlidir:
$$ \frac{\sqrt{\lvert d_K \rvert}}{c^n} \geq \frac{\sqrt{a_n}}{c^n} \geq \sqrt{a_m}\,c'^{-m}\Bigl( \frac{c'}{c} \Bigr)^n . $$
Sağ taraf sonsuza ıraksar, dolayısıyla bütün büyük $n$'ler için $1$'den büyüktür.

Tümüyle gerçek bir cisim için $r_2 = 0$ ve $\sqrt{\lvert d_K \rvert} \geq n^n/n!$'dir. Burada ardışık iki terimin oranı $(1 + \frac1n)^n$'dir ve $e$'ye yakınsar. Aynı argüman $1 < c < e = 2.71\ldots$ olan her $c$'ye izin verir.
:::

::: solution exr:geon-good-basis
$v$, $\Lambda$'nın sıfırdan farklı en kısa bir vektörü olsun. $\Lambda$ ayrık olduğu için böyle bir vektör vardır. $\Lambda \cap \mathbb{R}v$ grubu ayrıktır, dolayısıyla bir $v'$ için $\mathbb{Z}v'$'dür. $v = kv'$'dür ve $v$ en kısadır, dolayısıyla $k = \pm1$ ve $\Lambda \cap \mathbb{R}v = \mathbb{Z}v$'dir. @thm:geon-discrete teoreminin ispatı, $\Lambda \cap \mathbb{R}v$'nin tabanı olarak $v$ alınınca, $v, w$'nin $\Lambda$'nın bir tabanı olduğu bir $w$ vektörü verir.

$q$, $v \cdot w/\lvert v \rvert^2$'ye en yakın bir tam sayı olsun ve $w$'nin yerine $w - qv$ koyun. O zaman $v, w$ yine bir tabandır ve $\lvert v \cdot w \rvert \leq \frac12\lvert v \rvert^2$'dir. Ayrıca $v$ en kısa olduğundan $\lvert v \rvert \leq \lvert w \rvert$'dir. Demek ki $\lvert v \cdot w \rvert \leq \frac12\lvert v \rvert\lvert w \rvert$'dir. Eş hacmin karesi şudur:
$$ \lvert v \rvert^2\lvert w \rvert^2 - (v \cdot w)^2 \geq \tfrac34\lvert v \rvert^2\lvert w \rvert^2 . $$
Bunun karekökü, iddia edilen eşitsizliktir.
:::

::: solution exr:geon-dense
*Düzlem.* @exr:geon-good-basis gereğince $\operatorname{covol}(\Lambda) \geq \frac{\sqrt3}{2}\lvert v \rvert\lvert w \rvert \geq \frac{\sqrt3}{2}$ olan bir $v, w$ tabanı vardır. Tabanı $(1, 0)$, $(\frac12, \frac{\sqrt3}{2})$ olan kafesin eş hacmi budur. $x(1, 0) + y(\frac12, \frac{\sqrt3}{2})$'nin uzunluğunun karesi $x^2 + xy + y^2$'dir ve bu, $(x, y) \neq 0$ için pozitif bir tam sayıdır. Demek ki en küçük eş hacim $\frac{\sqrt3}{2} = 0.86\ldots$'dır.

*Uzay, taban.* $a$, $\Lambda$'nın sıfırdan farklı en kısa bir vektörü olsun. $b$, $a, b$ bir tabanın parçası olacak biçimde en kısa bir vektör olsun ve $c$, $a, b, c$ bir taban olacak biçimde en kısa bir vektör olsun. Önceki çözümdeki gibi $a$, $\Lambda \cap \mathbb{R}a$'yı üretir. @thm:geon-discrete teoreminin ispatı onu bir tabana genişletir, dolayısıyla $b$ ve $c$ vardır. Şöyle olsun:
$$ A = \lvert a \rvert^2, \quad B = \lvert b \rvert^2, \quad C = \lvert c \rvert^2, \quad f = b \cdot c, \quad g = a \cdot c, \quad h = a \cdot b . $$
$b$ ve $c$ önceki adımda da olanaklı olduğundan $A \leq B \leq C$'dir. $b \pm a$ vektörleri $b$'nin yerine olanaklıydı, dolayısıyla $\lvert b \pm a \rvert^2 \geq B$'dir ve bu, $2\lvert h \rvert \leq A$'dır. Aynı biçimde $c \pm a$ ve $c \pm b$, $2\lvert g \rvert \leq A$ ve $2\lvert f \rvert \leq B$'yi verir. Ayrıca $\lvert c + a + b \rvert^2 \geq C$'dir, dolayısıyla şu geçerlidir:
$$ A + B + 2(f + g + h) \geq 0 . $$
$a$, $b$ ya da $c$'nin işaretini değiştirebiliriz ve böyle her değişiklik $f, g, h$ sayılarından ikisinin işaretini çevirir. Demek ki iki durumdan birine ulaşabiliriz. Ya üçü de pozitiftir ya da üçü de en çok $0$'dır. Vektörler en küçük olma özelliklerini korur, dolayısıyla bütün eşitsizlikler yine geçerlidir.

*Uzay, eşitsizlik.* Eş hacmin karesi iç çarpımların determinantıdır:
$$ D = ABC + 2fgh - Af^2 - Bg^2 - Ch^2 . $$
$2D \geq ABC$ olduğunu iddia ediyoruz. $E = 2D - ABC = ABC + 4fgh - 2Af^2 - 2Bg^2 - 2Ch^2$ olsun.

Birinci durum. $(f, g, h)$ noktası $0 \leq f \leq \frac B2$, $0 \leq g \leq \frac A2$, $0 \leq h \leq \frac A2$ kutusundadır. $E$, tek tek her değişkende içbükey bir fonksiyondur. Demek ki $E$'yi büyütmeden, koordinatları birbiri ardına aralıklarının bir ucuna taşıyabiliriz ve köşelere bakmak yeter. $h = 0$ olan köşelerde $E \geq ABC - \frac12AB^2 - \frac12A^2B = \frac12AB(2C - A - B) \geq 0$'dır. $f = 0$ olan köşelerde $E \geq ABC - \frac12A^2B - \frac12A^2C = \frac12A\bigl( B(C - A) + C(B - A) \bigr) \geq 0$'dır. $f = \frac B2$, $g = 0$, $h = \frac A2$ için şu geçerlidir:
$$ E = ABC - \tfrac12AB^2 - \tfrac12A^2C = \tfrac12A\bigl( B(C - B) + C(B - A) \bigr) \geq 0 . $$
$f = \frac B2$, $g = h = \frac A2$ için $4fgh = \frac12A^2B$ terimi $2Bg^2$'yi götürür ve $E$ yine aynı değeri alır. Bu değere $E_0$ deyin.

İkinci durum. $f = -f'$, $g = -g'$, $h = -h'$ koyun. O zaman $(f', g', h')$ aynı kutudadır, $c + a + b$ için olan eşitsizlik gereğince $f' + g' + h' \leq \frac12(A + B)$'dir ve $E = ABC - 4f'g'h' - 2Af'^2 - 2Bg'^2 - 2Ch'^2$'dir. $E$ fonksiyonu tek tek her değişkende içbükeydir. Üzerinde bir koordinatın sabit, öteki ikisinin toplamının da sabit olduğu her doğru boyunca da içbükeydir. $h'$'nün sabit olduğu bir doğru için parametrenin karesinin katsayısı $4h' - 2A - 2B \leq -2B < 0$'dır. Sabit $g'$ için $4g' - 2A - 2C < 0$, sabit $f'$ için $4f' - 2B - 2C \leq -2C < 0$'dır. Politopumuzun boyutu en az $1$ olan her yüzü, iç noktalarının her birinden geçen ve bu doğrultulardan birinde olan bir doğru parçası içerir. Doğru parçasının bir ucunda $E$ daha büyük değildir ve uç, boyutu daha küçük olan bir yüzdedir. Demek ki yine köşelere bakmak yeter.

Bir köşede $f' + g' + h' < \frac12(A + B)$ ise o, kutunun bir köşesidir. $(\frac B2, \frac A2, \frac A2)$ köşesi politopta değildir ve ötekilerde birinci durum gereğince $E \geq 0$'dır. Toplam $\frac12(A + B)$ ise iki koordinat aralıklarının uçlarındadır ve üçüncüsü belirlenir. Bir koordinat $0$ ise ötekiler en çok üst uçları kadardır. O zaman $\frac12(A + B)$ toplamı $(\frac B2, \frac A2, 0)$'ı, $(\frac B2, 0, \frac A2)$'yi ya da $A = B$ ile $(0, \frac A2, \frac A2)$'yi verir ve bunlar kutunun köşeleridir. Değilse hiçbir koordinat $0$ değildir ve ikisi üst uçlarındadır. Bunlardan biri $f' = \frac B2$ ise üçüncü koordinat $0$'dır. Demek ki $g' = h' = \frac A2$ ve $f' = \frac12(B - A)$'dır. Orada
$$ E = A\Bigl( BC - \tfrac12A(B - A) - \tfrac12(B - A)^2 - \tfrac12AB - \tfrac12AC \Bigr) = A\bigl( BC - \tfrac12B^2 - \tfrac12AC \bigr) , $$
olur ve bu, birinci durumdaki $E_0 \geq 0$'dır. Demek ki bütün durumlarda $E \geq 0$'dır.

*Uzay, sonuç.* Sıfırdan farklı bütün vektörlerin uzunluğu en az $1$ ise $D \geq \frac12ABC \geq \frac12$'dir ve eş hacim en az $\frac{1}{\sqrt2} = 0.70\ldots$'dir. Bu değer alınır. $\Lambda$, toplamı çift olan $x, y, z$ tam sayıları ile $\frac{1}{\sqrt2}(x, y, z)$ vektörlerinin kümesi olsun. Toplamı çift olan tam sayı noktalarının $\mathbb{Z}^3$'teki indeksi $2$'dir, dolayısıyla $\operatorname{covol}(\Lambda) = 2 \cdot 2^{-3/2} = \frac1{\sqrt2}$'dir. $(x, y, z) \neq 0$ için $x^2 + y^2 + z^2$ sayısı çift ve pozitiftir, dolayısıyla en az $2$'dir ve uzunluk en az $1$'dir.
:::

::: solution exr:geon-thousand
$1$ ve $2$'nin her ikisi de $500$ kez ortaya çıkar. Oran pozitif bir tam sayıdır ve en çok $M_K = 2.847$'dir, dolayısıyla başka hiçbir değer olanaklı değildir. Ancak ve ancak esas idealler için $1$'dir. Sınıf grubunun mertebesi $2$'dir (A7, @prop:dede-class-z-sqrt-5), dolayısıyla oranı $2$ olan idealler öteki sınıftaki ideallerdir. Hesabı `examples/T2/lattice` içindeki `TestThousand` testi yapar.
:::

::: solution exr:geon-lean
Mathlib'de bir kafes bir alt gruptur, burada standart tabanın $\mathbb{Z}$ üzerinde gerdiği alt gruptur, hücre ise `ZSpan.fundamentalDomain`'dir. Hacmi $1$'dir. Teorem bu alt grubun bir noktasını verir ve `Module.Basis.mem_span_iff_repr_mem` onu iki tam sayıya dönüştürür.

```lean
import Mathlib.MeasureTheory.Group.GeometryOfNumbers
import Mathlib.MeasureTheory.Measure.Lebesgue.EqHaar
import Mathlib.Algebra.Module.ZLattice.Basic

open MeasureTheory in
example (C : Set (Fin 2 → ℝ))
    (hsym : ∀ x ∈ C, -x ∈ C) (hconv : Convex ℝ C)
    (hvol : 4 < volume C) :
    ∃ a : Fin 2 → ℤ, a ≠ 0 ∧ (fun i => (a i : ℝ)) ∈ C := by
  let b := Pi.basisFun ℝ (Fin 2)
  have hfund := ZSpan.isAddFundamentalDomain b volume
  have hcell : volume (ZSpan.fundamentalDomain b) = 1 := by
    rw [ZSpan.fundamentalDomain_pi_basisFun, volume_pi_pi]
    simp
  have hC : volume (ZSpan.fundamentalDomain b) *
      2 ^ Module.finrank ℝ (Fin 2 → ℝ) < volume C := by
    rw [hcell]
    norm_num
    exact hvol
  have : Countable (Submodule.span ℤ (Set.range b)).toAddSubgroup :=
    inferInstanceAs (Countable (Submodule.span ℤ (Set.range b)))
  obtain ⟨x, hx0, hxC⟩ :=
    exists_ne_zero_mem_lattice_of_measure_mul_two_pow_lt_measure
      (L := (Submodule.span ℤ (Set.range b)).toAddSubgroup) hfund hsym hconv hC
  have hx := (b.mem_span_iff_repr_mem ℤ (x : Fin 2 → ℝ)).mp x.2
  choose a ha using hx
  have hax : (fun i => (a i : ℝ)) = (x : Fin 2 → ℝ) := by
    ext i
    simpa [b] using ha i
  refine ⟨a, ?_, hax ▸ hxC⟩
  rintro rfl
  apply hx0
  ext i
  simpa using (congrFun hax i).symm
```
:::
