---
title: Dilimleme
source: content/N20-geometric-measure-theory/08-currents/07-curr-slicing.md
source_hash: "9939bf95"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir düzlem bir yüzeyi bir eğri boyunca keser. Bir akımın kesiştirilecek noktaları yoktur, ama onu bir $\{f \le r\}$ kümesiyle kesebiliriz. Sınırın yeni parçası dilimdir.

Bu kısımda $T \in \mathcal{D}_m(U)$, $m \ge 1$ olmak üzere bir normal akım, $f \colon U \to \mathbb{R}$ ise sabiti $L$ olan bir Lipschitz fonksiyonudur.

::: definition def:curr-slice (Dilim)
$T$'nin $f$ ile $r$ değerindeki dilimi, yani bu değerdeki **akımın dilimi** (slice of a current), şu akımdır:
$$ \langle T, f, r \rangle = \partial \big( T \llcorner \{ f \le r \} \big) - (\partial T) \llcorner \{ f \le r \} $$ {#eq:curr-slice}
ve boyutu $m - 1$'dir.
:::

İkinci terim eski sınırı çıkarır. İşaret için $f$ pürüzsüz olsun. @eq:curr-product-rule gereğince dilim, $T \llcorner (\frac1h df)$ akımının $\{r < f \le r + h\}$ ince katmanları üzerindeki limitidir. Böylece, sınırda dış normalin önce gelmesi gibi, $df$ önce, dilim ikinci gelir.

::: example ex:curr-disc-slices (Bir diskin dilimleri)
$D$, $\mathbb{R}^2$ içindeki birim disk, $T = [\![D]\!]$ ve $f(x, y) = x$ olsun. $|r| < 1$ ve $s = \sqrt{1 - r^2}$ olsun. $T \llcorner \{x \le r\}$ akımının sınırı, çemberin bir yayından ve $x = r$ üzerindeki, dış normali $e_1$ olan kirişten oluşur. Yay, $(\partial T) \llcorner \{x \le r\}$ akımıdır. Buna göre
$$ \langle T, f, r \rangle = [\![(r, -s), (r, s)]\!] , \qquad \int_{-1}^1 \mathbf{M}(\langle T, f, r \rangle) \, dr = \int_{-1}^1 2 \sqrt{1 - r^2} \, dr = \pi = \mathbf{M}(T) . $$
@fig:curr-slice içinde kiriş yukarı doğru gider. Yay $(r, s)$ noktasından sol taraf üzerinden $(r, -s)$ noktasına gider, dolayısıyla $\langle \partial T, f, r \rangle = [\![(r, -s)]\!] - [\![(r, s)]\!]$ olur. Bu, kirişin sınırının eksi işaretlisidir.
:::

::: figure fig:curr-slice {fig=n20-curr-slice width=0.95}
(a) $x = r$ boyunca kesilmiş disk. Kiriş dilimdir, yay ise $\partial [\![D]\!]$ sınırına aittir. (b) $r$'nin bir fonksiyonu olarak dilimin uzunluğu.
:::

::: theorem thm:curr-slicing (Dilimleme) {lean="none: Mathlib has no currents"}
$T$ ve $f$ yukarıdaki gibi olsun.

1. $\operatorname{supp} \langle T, f, r \rangle \subset \operatorname{supp} T \cap \{f = r\}$ olur ve $m \ge 2$ ise $\partial \langle T, f, r \rangle = - \langle \partial T, f, r \rangle$ olur.
2. Her $r$ için $\mathbf{M}(\langle T, f, r \rangle) \le L \liminf_{h \to 0, \, h > 0} \frac1h \lVert T \rVert \big( \{ r < f \le r + h \} \big)$.
3. $r \mapsto \mathbf{M}(\langle T, f, r \rangle)$ fonksiyonu ölçülebilirdir ve $a < b$ için
$$ \int_a^b \mathbf{M}(\langle T, f, r \rangle) \, dr \le L \, \lVert T \rVert \big( \{ a < f \le b \} \big) . $$ {#eq:curr-slicing}
Özel olarak $\int_{-\infty}^\infty \mathbf{M}(\langle T, f, r \rangle) \, dr \le L \, \mathbf{M}(T)$ olur ve hemen her dilim bir normal akımdır.
:::

::: proof
1. $\omega$'nın desteği $\{f = r\}$ ile kesişmesin. O zaman $\mathbf{1}_{\{f \le r\}} \, \omega$ pürüzsüzdür ve $\langle T, f, r \rangle(\omega) = T(d(\mathbf{1}_{\{f \le r\}} \omega)) - \partial T(\mathbf{1}_{\{f \le r\}} \omega) = 0$ olur. $\omega$'nın desteği $\operatorname{supp} T$ ile kesişmiyorsa, @eq:curr-slice içindeki her iki terim de $0$'dır. Sınır için $A = \{f \le r\}$ olsun. $\partial \partial = 0$ olduğundan
$$ \partial \langle T, f, r \rangle = - \partial \big( (\partial T) \llcorner A \big) = - \Big( \partial \big( (\partial T) \llcorner A \big) - (\partial \partial T) \llcorner A \Big) = - \langle \partial T, f, r \rangle . $$

2. $\omega \in \mathcal{D}^{m-1}(U)$, $\sup \lVert \omega \rVert \le 1$ koşulunu sağlasın ve $h, \kappa > 0$ olsun. Küçük bir $\delta > 0$ ile, $s \le r + \delta$ için $1$ ve $s \ge r + h - \delta$ için $0$ olan, $|\gamma'| \le (1 + \kappa)/h$ koşulunu sağlayan pürüzsüz, azalan bir $\gamma \colon \mathbb{R} \to [0, 1]$ alalım. $\operatorname{supp} \omega$ yakınında $f_\varepsilon$, $f$'nin yumuşatmaları olsun. Bunlar $\operatorname{supp} \omega$ üzerinde $f$'ye düzgün yakınsar ve $|df_\varepsilon| \le L$ olur. @eq:curr-product-rule gereğince
$$ T(\gamma(f_\varepsilon) \, d\omega) - \partial T(\gamma(f_\varepsilon) \, \omega) = - T(\gamma'(f_\varepsilon) \, df_\varepsilon \wedge \omega) . $$
@prop:curr-comass-rules önermesinin 4. maddesi gereğince sağ taraf en çok, $(1 + \kappa) \frac{L}{h}$ ile $\operatorname{supp} \omega$ kümesinin $r + \delta \le f_\varepsilon \le r + h - \delta$ olan parçasının $\lVert T \rVert$ ölçüsünün çarpımıdır. Küçük $\varepsilon$ için bu parça $\{r < f \le r + h\}$ içinde kalır. Sol tarafta, baskın yakınsaklık ile, $\varepsilon \to 0$ alalım:
$$ T(\gamma(f) \, d\omega) - \partial T(\gamma(f) \, \omega) \le (1 + \kappa) \frac{L}{h} \, \lVert T \rVert \big( \{ r < f \le r + h \} \big) . $$
Şimdi $\kappa \to 0$ ile birlikte, alt limiti veren bir dizi boyunca $h \to 0$ alalım. O zaman her noktada $\gamma(f) \to \mathbf{1}_{\{f \le r\}}$ olur ve sol taraf $\langle T, f, r \rangle(\omega)$ değerine yakınsar.

3. $\omega$'yı sabit tutalım. $\langle T, f, r \rangle(\omega)$ sayısı $\{f \le r\}$ üzerindeki iki integralin farkıdır, dolayısıyla $r$'ye göre ölçülebilirdir. $\mathcal{B}$, $\sup \lVert \omega \rVert \le 1$ koşulunu sağlayan $\omega \in \mathcal{D}^{m-1}(U)$ formlarının kümesi olsun. Bu küme $C^1$ normuyla ayrılabilir bir metrik uzaydır. Bu normda $\omega_j \to \omega$ ise $\langle T, f, r \rangle(\omega_j) \to \langle T, f, r \rangle(\omega)$ olur, çünkü $T$ ve $\partial T$ sonlu kütlelidir. Böylece dilimin kütlesi, $\mathcal{B}$'nin sayılabilir yoğun bir alt kümesi üzerinden alınan supremumdur ve ölçülebilirdir. $F(r) = \lVert T \rVert(\{f \le r\})$ fonksiyonu artan ve sınırlıdır. Madde 2, $F$'nin türevlenebilir olduğu her yerde $\mathbf{M}(\langle T, f, r \rangle) \le L F'(r)$ verir. @thm:ldiff-monotone gereğince bu hemen her yerde geçerlidir ve $\int_a^b F' \, dr \le F(b) - F(a)$ olur. Son olarak $a \to -\infty$ ve $b \to \infty$ alalım. Madde 1 gereğince bir dilimin sınırı, işaret farkıyla, $\partial T$'nin bir dilimidir, dolayısıyla hemen her $r$ için onun da kütlesi sonludur.
:::

Eşitsizlik kesin olabilir: $f$'nin bir düzey kümesi içindeki bir eğrinin yalnızca $0$ dilimleri vardır. Doğrultulabilir akımlar için neyin kaybolduğunu koalan formülü söyler.

::: proposition prop:curr-integral-slices (İntegral akımların dilimleri) {lean="none: Mathlib has no currents and no coarea formula"}
$T$, $E, \theta, \tau$ ile verilen, doğrultulabilir ve normal bir akım olsun. $\nabla^E f(x) \in T_xE$, $f$'nin $E$ boyunca gradyanı olsun. Hemen her $r$ için $\langle T, f, r \rangle$ dilimi, $E_r = \{x \in E : f(x) = r, \ \nabla^E f(x) \ne 0\}$ üzerindeki, katlılığı $\theta$ olan ve $\tau_r$ yönlendirmesi şu eşitliği sağlayan doğrultulabilir akımdır:
$$ \frac{\nabla^E f}{|\nabla^E f|} \wedge \tau_r = \tau . $$ {#eq:curr-slice-orientation}
Ayrıca $\int_{-\infty}^\infty \mathbf{M}(\langle T, f, r \rangle) \, dr = \int_E |\nabla^E f| \, \theta \, d\mathcal{H}^m$ olur. $T$ bir integral akım ise hemen her dilim de bir integral akımdır.
:::

::: proof
$\omega \in \mathcal{D}^{m-1}(U)$ ve $\psi \in C_c^\infty(\mathbb{R})$ olsun ve $\Psi(s) = \int_s^\infty \psi(r) \, dr$ koyalım. O zaman $\int \psi(r) \mathbf{1}_{\{f(x) \le r\}} \, dr = \Psi(f(x))$ olur. Fubini teoremi gereğince
$$ \int_{-\infty}^\infty \psi(r) \, \langle T, f, r \rangle(\omega) \, dr = T(\Psi(f) \, d\omega) - \partial T(\Psi(f) \, \omega) . $$
$f_j$, $f$'nin $\operatorname{supp} \omega$ yakınındaki yumuşatmaları olsun. Bunlar için sağ taraf, @eq:curr-product-rule gereğince $T(\psi(f_j) \, df_j \wedge \omega)$ olur, çünkü $\Psi' = -\psi$. İddiamız, $j \to \infty$ için şudur:
$$ T(\psi(f_j) \, df_j \wedge \omega) \to \int_E \psi(f) \, \langle d^E f \wedge \omega, \tau \rangle \, \theta \, d\mathcal{H}^m . $$ {#eq:curr-slice-limit}
$E$'nin bir $K = g(A)$ parçası üzerinde sol taraf, $j$'ye bağlı olmayan $b_i \in L^1(A)$ fonksiyonlarıyla yazılan $\int_A \partial_i(f_j \circ g) \, \psi(f_j \circ g) \, b_i \, du$ terimlerinin toplamıdır. $f_j \circ g$ fonksiyonları düzgün yakınsar, dolayısıyla $\psi(f_j \circ g) \, b_i$ çarpımı $L^1$ içinde yakınsar. Bu fonksiyonların ortak bir Lipschitz sabiti vardır, dolayısıyla türevleri $L^\infty$ içinde $f \circ g$'nin türevlerine zayıf yıldız yakınsar; bu, $L^1$ içinde yoğun olan $C_c^\infty$ fonksiyonlarına karşı kısmi integrasyonla görülür. Böylece her terim yakınsar. Parçalar üzerindeki toplam da yakınsar, çünkü toplamda uzakta kalan parçaların kütlesi küçüktür.

@eq:curr-wedge-one içindeki hesap gereğince $\langle d^E f \wedge \omega, \tau \rangle = |\nabla^E f| \, \langle \omega, \tau_r \rangle$ olur. $f$'nin $E$ boyunca Jacobi determinantı $|\nabla^E f|$'dir. Böylece koalan formülü (@thm:rcfb-coarea, $k = 1$ ile) @eq:curr-slice-limit içindeki limiti şuna dönüştürür:
$$ \int_{-\infty}^\infty \psi(r) \int_{E_r} \langle \omega, \tau_r \rangle \, \theta \, d\mathcal{H}^{m-1} \, dr . $$
Bu, her $\psi$ için geçerlidir. Dolayısıyla hemen her $r$ için dilimin $\omega$'daki değeri içteki integraldir. Önce $\mathcal{D}^{m-1}(U)$ içinde $C^1$ normuna göre yoğun olan sayılabilir bir kümedeki bütün $\omega$'ları alalım. Hemen her $r$ için her iki taraf sonlu kütlelidir ya da bu normda süreklidir, dolayısıyla eşitlik bütün $\omega$'lar için geçerlidir. @thm:rcfb-coarea gereğince $E_r$, hemen her $r$ için $T_xE_r = \ker d^E f(x)$ olmak üzere $(m-1)$-doğrultulabilirdir. $\tau_r$'nin düzlemi bu çekirdektir. $m = 1$ için $E_r$ kümesi hemen her $r$ için sonludur, çünkü $\int \sum_{E_r} \theta \, dr < \infty$. Kütle formülü, $h = \theta$ ile @eq:rcfb-coarea formülüdür. $T$ bir integral akım ise @thm:curr-slicing teoreminin 1. maddesi gereğince bir dilimin sınırı, sınırı $0$ olan doğrultulabilir $\partial T$ akımının bir diliminin eksi işaretlisidir.
:::

Bölüm 9, dilimleri boyut üzerinde tümevarım için kullanır. $f(x) = |x - a|$ ile @eq:curr-slicing eşitsizliği, $T$'yi küçük bir dilimde kesen yuvarlar bulur.

::: check chk:curr-slicing
1. $[\![ [0, 1]^2 ]\!]$ akımının $f(x, y) = x + y$ ile dilimlerini $0 < r < 1$ için yönlendirmesiyle birlikte hesaplayın. Kütlelerin $0 < r < 2$ üzerindeki integralini $L \, \mathbf{M}(T)$ ile karşılaştırın.
2. $\operatorname{supp} T$ üzerinde $f \le r$ ise $\langle T, f, r \rangle$ nedir?
3. @eq:curr-slice içinde $\{f \le r\}$ yerine $\{f > r\}$ koyarsak hangi işaret değişir?
:::
