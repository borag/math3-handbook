---
title: Çözümler
source: content/G4-manifolds/06-vector-bundles/solutions.md
source_hash: "8a03438c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:vbd-pictures
1. Evet: $[t + 2\pi, -v] = [t, v]$ kuralına göre $[-\pi, -2] = [-\pi + 2\pi, 2] = [\pi, 2]$. Hayır: $[3\pi, 2] = [\pi, -2]$ ve bu $[\pi, 2]$ değildir.
2. Bir $f$ fonksiyonu, $[t + 2\pi, f(t + 2\pi)] = [t, f(t)]$ olduğunda, yani $f(t + 2\pi) = -f(t)$ olduğunda bir kesit verir. Bu, $(1, 0)$ noktasının üzerinde $t = 0$'da sıfır olan $\sin(t/2)$ için doğrudur. Periyodu $2\pi$ olan $\sin t$ için sağlanmaz.
3. $(0, 1)$ noktasında $\partial_\theta = (-y, x)$ alanı $(-1, 0)$'dır, bu yüzden $c = 3$.
:::

::: answer chk:vbd-definition
1. $\Phi_\alpha \circ \Phi_\beta^{-1}(p, v) = (p, v/2)$, bu yüzden $g_{\alpha\beta} = 1/2$.
2. $\lVert \mathbf{u} \rVert^2 = 4$ ve $\mathbf{u}\mathbf{u}^{\mathsf T} = \operatorname{diag}(4, 0)$ ile $g_{SN} = (4I - \operatorname{diag}(8, 0))/16 = \operatorname{diag}(-\tfrac14, \tfrac14)$. Determinantı $-\tfrac{1}{16} = -1/\lVert \mathbf{u} \rVert^4$'tür.
3. Yine Möbius şeridi. $\Phi_1$ yerine $-\Phi_1$ alın. Yeni geçiş fonksiyonu $-g_{12}$'dir. Bu fonksiyon $A$ üzerinde $1$, $B$ üzerinde $-1$'dir ve @eq:vbd-mobius-cocycle koçevrimini verir.
:::

::: answer chk:vbd-sections
1. $p = (\cos\theta, \sin\theta)$ noktasında $fs = (2 + \cos\theta)\,\partial_\theta$, bu yüzden $c(p) = 2 + \cos\theta$. Bu hiçbir yerde $0$ olmaz, dolayısıyla tek başına $fs$ kesiti, $TS^1$ doğru demetinin global bir çatısıdır.
2. $x = 0$ noktasında $x\,\partial/\partial y$ vektörü $0$'dır, bu yüzden ilk çift orada bir taban değildir. İkinci çift için bileşenlerin matrisi $\begin{pmatrix} 1 & x \\ 0 & 1 \end{pmatrix}$'tir ve determinantı her noktada $1$'dir.
3. $q = 1$ noktasında $X_1 = i$, $X_2 = j$, $X_3 = k$, yani $(0, 1, 0, 0)$, $(0, 0, 1, 0)$ ve $(0, 0, 0, 1)$. Bunlar $T_1S^3 = \{ x_1 = 0 \}$ uzayının bir tabanıdır.
:::

::: answer chk:vbd-constructions
1. Rankları $k + l$, $k$, $kl$ ve $kl$'dir.
2. $B$ üzerinde geçiş fonksiyonu $\operatorname{diag}(-1, 1)$'dir: $E_1$'in $-1$ bloğu ve $E_0$'ın $1$ bloğu.
3. $v \perp p = (0, 0, 1)$ olmak üzere $v + cp = (1, 2, 2)$ eşitliğinden $c = 2$ ve $v = (1, 2, 0)$ bulunur.
:::

::: answer chk:vbd-normal
1. $\mathbb{R}^3$ içindeki bir eğrinin normal demetinin rankı $3 - 1 = 2$'dir. $\mathbb{R}^4$ içindeki bir yüzeyin normal demetinin rankı $4 - 2 = 2$'dir.
2. Çatı $p \mapsto (p, p)$'dir, yani $x^2 + y^2$ gradyanının $2$'ye bölünmüşü. Burada $E(p, tp) = (1 + t)p$, $\lvert t \rvert < 1$ için birebirdir ve $S^2$'de olduğu gibi her daha büyük $\varepsilon$ için bozulur. Yani en büyük $\varepsilon$, eğrilik yarıçapı olan $1$'dir.
3. $\cos\tfrac{t + 2\pi}{2} = -\cos\tfrac{t}{2}$ ve $\sin\tfrac{t + 2\pi}{2} = -\sin\tfrac{t}{2}$, oysa $\cos t$ ve $\sin t$ değişmez. Böylece $\mathbf{n}$'nin her elemanı işaret değiştirir.
:::

::: answer chk:vbd-tautological
1. $g_{12} = x^1/x^2 = 1/(-2) = -\tfrac12$.
2. Evet: $\mathbf{x}$ yerine $\lambda\mathbf{x}$ almak, $x^1 \mathbf{x}/\lvert \mathbf{x} \rvert^2$ ifadesini $\lambda^2/\lambda^2 = 1$ çarpanıyla değiştirir. Bu kesit, @prop:vbd-tautological-nontrivial önermesinin öngördüğü gibi, $\mathbb{R}P^{n-1}$'in bir kopyası olan $\{ x^1 = 0 \}$ kümesinde sıfır olur.
3. Rankı $2$'dir ve $\mathrm{Gr}(2, \mathbb{R}^4)$ tabanının boyutu $2 \cdot 2 = 4$'tür.
:::

::: answer chk:vbd-clutching
1. $0 \le s \le 1$ için $\operatorname{diag}(e^{s\cos\theta}, 1)\,R_3(\theta)$ döngüsü, $R_3$'ü verilen döngüye tersinir matrisler üzerinden deforme eder. Bu yüzden @lem:vbd-winding-homotopy gereğince dolanım sayısı $w(R_3) = 3$'tür.
2. $\epsilon(L) = (-1)(-1)(1) = 1$, bu yüzden $L$ aşikârdır, yani silindirdir.
3. Dönmeler açılarını topladığı için $R_m(\theta) R_l(\theta) = R_{m + l}(\theta)$'dır. Bu yüzden @ex:vbd-winding-examples gereğince $w(R_m R_l) = m + l$.
:::

## Alıştırmalar

::: solution exr:vbd-ts1-angle
Dönüşüm pürüzsüzdür, her lif üzerinde doğrusaldır ve her lif üzerinde birebir örtendir, çünkü $\partial_\theta|_p \ne 0$ vektörü $T_pS^1$ doğrusunu gerer. @lem:vbd-fibrewise-iso gereğince bu bir izomorfizmadır. Bu, $\partial_\theta$ çatısı için @thm:vbd-frame-trivial teoremindeki aşikârlaştırmadır. Tersi, $p = (x, y)$ için $(p, c) \mapsto (p, c(-y, x))$'tir ve $S^1 \times \mathbb{R}^2$ içine pürüzsüz bir dönüşümdür.
:::

::: solution exr:vbd-mobius-not-cylinder
1. $E_0 = S^1 \times \mathbb{R}$ içinde $v$'nin işareti, sıfır kesitin tümleyeni üzerinde sıfırı olmayan sürekli bir fonksiyondur. Bu yüzden her bileşen üzerinde sabittir ve iki işaret de görülür. $S^1 \times (0, \infty)$ ve $S^1 \times (-\infty, 0)$ kümelerinin her biri bağlantılıdır.
2. $0 \le \tau \le 2\pi$ için $\tau \mapsto [t + \tau, 1]$ yolu sıfır kesitten kaçınır ve $[t + 2\pi, 1] = [t, -1]$ noktasında biter. $v \ne 0$ olan her $[s, v]$ noktası, kendi lifindeki bir doğru parçasıyla $[s, \pm 1]$ noktasına, şerit boyunca da $[t, \pm 1]$ noktasına bağlanır. Böylece tümleyen bağlantılıdır.
3. Bir izomorfizma her lif üzerinde doğrusal olduğu için sıfır kesiti sıfır kesite götürür. Bu durumda $E_0$ içindeki tümleyeni $E_1$ içindeki tümleyene homeomorf olarak götürürdü. Madde 1 ve 2 gereğince bu imkânsızdır.
:::

::: solution exr:vbd-rank-sum
$TM \oplus T^*M$: rank $2n$, toplam uzayın boyutu $3n$. $\mathrm{Hom}(TM, TM)$: rank $n^2$, boyut $n + n^2$. $TM \otimes TM \otimes T^*M$: rank $n^3$, boyut $n + n^3$. $\gamma^1_n$: rank $1$, boyut $n + 1$. $\gamma^2(\mathbb{R}^5)$: boyutu $2 \cdot 3 = 6$ olan bir taban üzerinde rank $2$, yani boyut $8$. $\mathbb{R}^5$ içindeki bir yüzeyin normal demeti: rank $3$, boyut $5$, yani @thm:vbd-tubular teoreminin gerek duyduğu gibi $\mathbb{R}^5$ ile aynı.
:::

::: solution exr:vbd-frames
1. Bileşenler şu matrisi oluşturur:
$$ g(p) = \begin{pmatrix} x/r & -y \\ y/r & x \end{pmatrix} , \qquad \det g(p) = \frac{x^2 + y^2}{r} = r > 0 . $$
Böylece $M$ üzerinde pürüzsüz olan iki alan her noktada bir tabandır.
2. $\Phi^{-1}(p, \mathbf{c}) = c^1 X_1 + c^2 X_2$'dir ve standart çatıdaki bileşenleri $g(p)\mathbf{c}$'dir. Bu yüzden $\Psi \circ \Phi^{-1}(p, \mathbf{c}) = (p, g(p)\mathbf{c})$, yukarıdaki matrisle, ve $\det g = r$.
3. Birim çember üzerinde ilk sütun $(\cos\theta, \sin\theta)$'dır, bu yüzden dolanım sayısı $1$'dir. @lem:vbd-winding-homotopy gereğince bu döngü $\mathrm{GL}(2, \mathbb{R})$ içinde bir sabite deforme edilemez.
:::

::: solution exr:vbd-tt2
1. @eq:smf-torus içindeki $\mathbf{x}_u$ ve $\mathbf{x}_v$ kısmi türevleri $u$ ve $v$ bakımından $2\pi$-periyodiktir, bu yüzden bir noktadaki değerleri seçilen açılara bağlı değildir. Her noktanın yakınında $(u, v)$, pürüzsüz tersi $\mathbf{x}$ olan bir haritadır ve bu haritada alanlar, pürüzsüz olan $\partial/\partial u$ ve $\partial/\partial v$ koordinat alanlarıdır.
2. $\mathbf{x}_u = (a + b\cos v)(-\sin u, \cos u, 0)$ ve $\mathbf{x}_v = b(-\sin v\cos u, -\sin v\sin u, \cos v)$. Bunlar ortogonaldir ve $a + b\cos v \ge a - b > 0$ ile $b$ uzunlukları pozitiftir. Böylece her teğet düzlemin bir tabanıdır ve @thm:vbd-frame-trivial uygulanır.
3. $T^n$ üzerinde, $m$ çarpanının dönme alanı olan $\partial_{\theta_m}$ alanları pürüzsüzdür ve her noktada $T_p T^n = T_{p_1}S^1 \oplus \dots \oplus T_{p_n}S^1$ uzayının bir tabanıdır.
:::

::: solution exr:vbd-tm-cocycle
1. $U_\alpha \cap U_\beta \cap U_\gamma$ üzerinde, $\varphi_\gamma(p)$ yakınında $\varphi_\alpha \circ \varphi_\gamma^{-1} = (\varphi_\alpha \circ \varphi_\beta^{-1}) \circ (\varphi_\beta \circ \varphi_\gamma^{-1})$'dir. Zincir kuralı, $\varphi_\gamma(p)$ noktasındaki Jacobi matrisini, ilk çarpanın $\varphi_\beta(p)$ noktasındaki Jacobi matrisi ile ikincinin $\varphi_\gamma(p)$ noktasındaki Jacobi matrisinin çarpımı olarak verir, yani $g_{\alpha\gamma} = g_{\alpha\beta} \, g_{\beta\gamma}$. Ayrıca $g_{\alpha\alpha}$, birim dönüşümün Jacobi matrisi olan $I$'dır.
2. $h_{\alpha\beta} h_{\beta\gamma} = (g_{\alpha\beta}^{-1})^{\mathsf T}(g_{\beta\gamma}^{-1})^{\mathsf T} = \big( g_{\beta\gamma}^{-1} g_{\alpha\beta}^{-1} \big)^{\mathsf T} = \big( (g_{\alpha\beta} g_{\beta\gamma})^{-1} \big)^{\mathsf T} = h_{\alpha\gamma}$.
3. $\det$ çarpımsaldır, bu yüzden $\det g_{\alpha\beta} \det g_{\beta\gamma} = \det g_{\alpha\gamma}$. Stereografik haritalar için, yalnızca @chk:vbd-definition içindeki noktada değil, her $\mathbf{u} \ne \mathbf{0}$ için $\det g_{SN} = -1/\lVert \mathbf{u} \rVert^4$'tür. Gerçekten de @eq:vbd-ts2-transition gereğince $g_{SN} = (\lVert \mathbf{u} \rVert^2 I - 2\mathbf{u}\mathbf{u}^{\mathsf T})/\lVert \mathbf{u} \rVert^4$'tür. Paydaki matrisin özdeğerleri $\mathbf{u}$ üzerinde $-\lVert \mathbf{u} \rVert^2$, $\mathbf{u}^\perp$ üzerinde $\lVert \mathbf{u} \rVert^2$'dir, bu yüzden determinantı $-\lVert \mathbf{u} \rVert^4$'tür. $2 \times 2$ bir matrisi $\lVert \mathbf{u} \rVert^4$'e bölmek determinantı $\lVert \mathbf{u} \rVert^8$'e böler. Böylece determinant bütün kesişimde negatiftir. Bölüm 9 bu işareti okur: iki haritanın yönlendirmesi zıttır.
:::

::: solution exr:vbd-tautological-rp1
1. $U_1 = \{ [x^1 : x^2] : x^1 \ne 0 \}$ ve $U_2 = \{ x^2 \ne 0 \}$. Kesişimleri, $x^1$-ekseni ya da $x^2$-ekseni olmayan doğruların kümesidir. $x^1/x^2$ fonksiyonu burada sürekli ve sıfırsızdır. $[1 : 1]$ ve $[1 : -1]$ noktalarında iki işareti de alır, bu yüzden kesişim bağlantılı değildir. $\{ x^1/x^2 > 0 \}$ ve $\{ x^1/x^2 < 0 \}$ olmak üzere iki bileşeni vardır ve her biri açılardan oluşan bir açık aralığın kopyasıdır.
2. Bu, madde 1'deki bileşenlerin tarifidir.
3. $h$ altında $(\cos t, \sin t)$ noktası $[\cos\tfrac{t}{2} : \sin\tfrac{t}{2}]$ noktasına gider ve $x^1/x^2 = \cot\tfrac{t}{2}$'dir. Bu, $0 < t < \pi$ için, yani üst yay $A$ üzerinde pozitif; $\pi < t < 2\pi$ için, yani alt yay $B$ üzerinde negatiftir. Ayrıca $h^{-1}(U_1) = \{ t \ne \pi \}$ ve $h^{-1}(U_2) = \{ t \ne 0 \}$, yani @prop:vbd-mobius önermesindeki $U_2$ ve $U_1$ kümeleri ters sırada. $A$ üzerinde $+$, $B$ üzerinde $-$ işaretleriyle geri çekilen koçevrim, @prop:vbd-tautological-mobius önermesinin öngördüğü gibi, pozitif çarpanlar farkıyla @eq:vbd-mobius-cocycle koçevrimidir.
:::

::: solution exr:vbd-pullback-double
1. $f^*E_1$'in $q$ noktasındaki lifi, $E_1$'in $f(q) = (\cos 2s, \sin 2s)$ noktasındaki lifidir ve bu lif $[2s, 1]$'i içerir. $s$ açısı $2\pi$ farkıyla tanımlıdır ve $s + 2\pi$, $[2s + 4\pi, 1] = [2s + 2\pi, -1] = [2s, 1]$ verir. Böylece $\sigma$ iyi tanımlıdır. Yerel olarak $s$, $q$'nun pürüzsüz bir fonksiyonu olduğu için $\sigma$ pürüzsüzdür.
2. $\sigma$'nın sıfırı yoktur, bu yüzden @thm:vbd-frame-trivial gereğince $f^*E_1$ aşikârdır.
3. Hayır. $f(z) = z^3$ için bir kesit $q \mapsto (q, [3s, \lambda(s)])$'dir ve $[3s + 6\pi, \lambda] = [3s, -\lambda]$'dır. Böylece $\lambda(s + 2\pi) = -\lambda(s)$ olur ve @ex:vbd-mobius-section örneğindeki gibi ara değer teoremi gereğince $\lambda$'nın bir sıfırı vardır. Genel olarak $f(z) = z^m$ için $f^*E_1$, ancak ve ancak $m$ çiftse aşikârdır.
:::

::: solution exr:vbd-normal-level-set
1. Bu, @prop:vbd-normal-subbundle önermesinin yerel dönüşüm yerine global $F$ dönüşümüyle ispatıdır. $c$ bir regüler değer olduğundan $DF(p)$'nin satırları her $p \in M$ için doğrusal bağımsızdır ve $(\ker dF_p)^\perp = N_pM$ uzayını gerer.
2. $\mathbb{R}^n$ üzerinde $F = \lvert \mathbf{x} \rvert^2$ ile $S^{n-1} = F^{-1}(1)$ için çatı $\nabla F = 2p$'dir. Simit için, $\rho = \sqrt{x^2 + y^2}$ ve $F = (\rho - 2)^2 + z^2$ ile, çatı $\nabla F = 2\big( (\rho - 2)x/\rho, \ (\rho - 2)y/\rho, \ z \big)$'dir ve bu simit üzerinde sıfır değildir.
3. $s = 0$ için
$$ \mathbf{x}_t \times \mathbf{x}_s = 2\big( \cos t \sin\tfrac{t}{2}, \ \sin t \sin\tfrac{t}{2}, \ -\cos\tfrac{t}{2} \big) , $$
uzunluğu $2$ olan bir vektördür. $t \mapsto t + 2\pi$ değişimi $\sin\tfrac{t}{2}$ ve $\cos\tfrac{t}{2}$'nin işaretlerini değiştirir, bu yüzden $\mathbf{N}(t + 2\pi) = -\mathbf{N}(t)$. Yüzey bir $c$ regüler değeri için $F^{-1}(c)$ olsaydı, $\nabla F / \lvert \nabla F \rvert$ onun üzerinde sürekli bir birim normal olurdu. $\mathbf{x}(t, 0)$ noktasında $t \mapsto \mathbf{N}(t) \cdot \nabla F / \lvert \nabla F \rvert$ fonksiyonu $\pm 1$ değerlerini alır ve süreklidir, bu yüzden sabittir. Ama aynı noktada $t$ ve $t + 2\pi$ için değerleri zıttır.
:::

::: solution exr:vbd-tsn-sum
@prop:vbd-ts2-sum önermesinin ispatı kelimesi kelimesine işler: $v \perp p$ ve $\lvert p \rvert = 1$ olmak üzere $v + cp = 0$ ise $c = 0$ ve $v = 0$'dır, ve iki lifin de boyutu $n + 1$'dir. $NS^n$, $p \mapsto (p, p)$ çatısıyla aşikâr doğru demeti olduğundan $TS^n \oplus NS^n \cong TS^n \oplus \varepsilon^1$ aşikârdır. Böylece $TS^n$ kararlı biçimde aşikârdır. $n = 1$ ve $n = 3$ için @sec:vbd-sections gereğince, $n = 7$ için oktonyonlarla aşikârdır; orada anılan Bott, Milnor ve Kervaire teoremi gereğince başka hiçbir $n \ge 1$ için aşikâr değildir. Bu bölüm $TS^2$'nin aşikâr olmadığını ispatlar.
:::

::: solution exr:vbd-ts3-quaternion
1. $ji = -k$ ve $ki = j$ olduğundan $qi = (x_1 + x_2 i + x_3 j + x_4 k)i = -x_2 + x_1 i + x_4 j - x_3 k$. Aynı biçimde $qj = -x_3 - x_4 i + x_1 j + x_2 k$ ve $qk = -x_4 + x_3 i - x_2 j + x_1 k$. Böylece
$$ Y_1 = (-x_2, x_1, x_4, -x_3) , \quad Y_2 = (-x_3, -x_4, x_1, x_2) , \quad Y_3 = (-x_4, x_3, -x_2, x_1) . $$
@prop:vbd-ts3-trivial önermesindeki gibi, $\lvert q \rvert = 1$ için $\langle qa, qb \rangle = \operatorname{Re}(qa\bar{b}\bar{q}) = \operatorname{Re}(a\bar{b})$'dir, bu yüzden $q, qi, qj, qk$ ortonormaldir ve $Y_1, Y_2, Y_3$ global bir çatıdır.
2. $e_m \in \{ i, j, k \}$ için $q e_m = (q e_m \bar{q}) q$'dur ve $q e_m \bar{q}$, $\sum_l A_{lm} e_l$ biçiminde bir sanal kuaterniyondur. Böylece $Y_m = \sum_l A_{lm} e_l q = \sum_l A_{lm} X_l$.
3. $q = \cos\alpha + i\sin\alpha$ ile: $qi\bar{q} = i$, $qj\bar{q} = \cos 2\alpha \, j + \sin 2\alpha \, k$ ve $qk\bar{q} = -\sin 2\alpha \, j + \cos 2\alpha \, k$. Böylece
$$ A(q) = \begin{pmatrix} 1 & 0 & 0 \\ 0 & \cos 2\alpha & -\sin 2\alpha \\ 0 & \sin 2\alpha & \cos 2\alpha \end{pmatrix} , $$
bu, $i$ ekseni etrafında $2\alpha$ açısıyla dönmedir. İki çatı $q = \pm 1$ noktalarında çakışır ve $q$ hareket ettikçe birbirine göre $q$'nun hareketinin iki katı hızla döner.
:::

::: solution exr:vbd-tube-curve
1. $T \cdot T = 1$ olduğundan $(U \cdot T)' = U' \cdot T + U \cdot T' = -(U \cdot T') + U \cdot T' = 0$. Yani $U \cdot T = 0$. Sonra $(U \cdot U)' = 2U \cdot U' = -2(U \cdot T')(U \cdot T) = 0$. $W$ için: $U'$, $T$'ye paralel olduğundan $W' = T' \times U + T \times U' = T' \times U$. $T' \perp T$ olduğundan geçerli olan $T' = (T' \cdot U)U + (T' \cdot W)W$ yazılışıyla $T' \times U = (T' \cdot W)\,W \times U = -(T' \cdot W)\,T$.
2. $U(L)$, $T(L) = T(0)$'a ortogonal bir birim vektördür ve $U(0), W(0)$ bu düzlemin ortonormal bir tabanıdır.
3. Teklik gereğince, $L$'nin ötesine devam ettirilen $U$ çözümü $U(t + L) = \cos\alpha \, U(t) + \sin\alpha \, W(t)$ ve $W(t + L) = -\sin\alpha \, U(t) + \cos\alpha \, W(t)$ eşitliklerini sağlar, çünkü iki taraf da $t = 0$'daki değerleri aynı olan, aynı doğrusal denklemin çözümleridir. Sonra toplam formülleri gereğince şu eşitlik elde edilir:
$$ V(t + L) = \cos(\tfrac{\alpha t}{L} + \alpha)\big( \cos\alpha \, U + \sin\alpha \, W \big) - \sin(\tfrac{\alpha t}{L} + \alpha)\big( -\sin\alpha \, U + \cos\alpha \, W \big) = V(t) , $$
Böylece $V$, $C$ üzerinde pürüzsüz bir birim normal alandır ve $V, T \times V$, $NC$'nin ortonormal bir çatısıdır.
4. Çatı, $Z = T \times V$ ile $NC \cong C \times \mathbb{R}^2$, $(p, aV + bZ) \mapsto (p, (a, b))$ aşikârlaştırmasını verir. Bu, $NC_\varepsilon$'u $C \times \{ a^2 + b^2 < \varepsilon^2 \}$ üzerine, yani $S^1 \times D^2$'nin bir kopyasına gönderir. @thm:vbd-tubular gereğince küçük $\varepsilon$ için $E$, $NC_\varepsilon$'u $U_\varepsilon$ tüpü üzerine difeomorf olarak gönderir.
:::

::: solution exr:vbd-line-bundles
1. $(\Phi_\alpha)$, $U_\alpha$ üzerindeki aşikârlaştırmalar ve $\sigma_\alpha = \Phi_\alpha^{-1}(\cdot, 1)$ olsun. @thm:pou-partition-exists gereğince $\operatorname{supp}\psi_\alpha \subseteq U_\alpha$ olan pürüzsüz bir birimin ayrışımı $(\psi_\alpha)$ alın ve $s = \sum_\alpha \psi_\alpha \sigma_\alpha$ olsun; bu, yerel sonlu bir toplamdır. $p \in U_\beta$ noktasında $\Phi_\beta(s(p)) = (p, \sum_\alpha \psi_\alpha(p) g_{\beta\alpha}(p))$'dir. Bu, negatif olmayan terimlerin toplamıdır ve en az bir terimi pozitiftir. Böylece $s$'nin sıfırı yoktur.
2. $L$'nin geçiş fonksiyonları $g_{\alpha\beta}$ ise $L \otimes L$'ninkiler $g_{\alpha\beta}^2 > 0$'dır, bu yüzden madde 1 uygulanır.
3. $t + 2\pi$ noktasında $(\cos\tfrac{t + 2\pi}{2}, \sin\tfrac{t + 2\pi}{2})$ vektörü $-(\cos\tfrac{t}{2}, \sin\tfrac{t}{2})$'dir, bu yüzden $s_1[t + 2\pi] = [t + 2\pi, -(\cos\tfrac{t}{2}, \sin\tfrac{t}{2})] = s_1[t]$. Aynısı $s_2$ için de geçerlidir. İki vektör ortonormaldir, bu yüzden $s_1, s_2$ global bir çatıdır ve @thm:vbd-frame-trivial gereğince $E_1 \oplus E_1$ aşikârdır. $t$ çemberi dolaştıkça çatı yarım tur döner; bu, $E_1$'in her kopyasının ihtiyaç duyduğu bükülmenin ta kendisidir.
:::

::: solution exr:vbd-clutching-ts2
1. $\varphi_N$'den $\bar\varphi_S$'ye geçiş $\rho \circ (\mathbf{u} \mapsto \mathbf{u}/\lVert \mathbf{u} \rVert^2)$'dir ve $\rho$ doğrusal olduğundan Jacobi matrisi $\rho \, g_{SN}$'dir. Ekvator üzerinde
$$ \rho \, c_{TS^2}(\theta) = \begin{pmatrix} -\cos 2\theta & -\sin 2\theta \\ \sin 2\theta & -\cos 2\theta \end{pmatrix} , $$
bu, $\cos\alpha = -\cos 2\theta$ ve $\sin\alpha = \sin 2\theta$ olan $\alpha$ açısıyla, yani $\alpha = \pi - 2\theta$ ile dönmedir.
2. İlk sütunu $(\cos(\pi - 2\theta), \sin(\pi - 2\theta))$ saat yönünde iki kez döner, bu yüzden dolanım sayısı $-2$'dir ve bir dönmenin determinantı $1$'dir.
3. $BA$'nın ilk sütunu, $B$'nin $A$'nın ilk sütununa uygulanmasıdır. Bir yansıma dönmenin yönünü tersine çevirir, bu yüzden $w(BA) = -w(A)$. $AB$'nin ilk sütunu $A(B\mathbf{e}_1)$'dir. $A(\theta)\mathbf{v}$ döngüsünün dolanım sayısı, sabit $\mathbf{v} \ne \mathbf{0}$ vektörüne bağlı değildir: $\mathbf{e}_1$'i, $\mathbf{0}$'dan kaçınan bir $\mathbf{v}_s$ yolu boyunca $\mathbf{v}$'ye götürün. $A(\theta)\mathbf{v}_s$ döngüleri $\mathbf{0}$'dan kaçınır ve @lem:vbd-winding-homotopy ispatı onlara uygulanır. Böylece $w(AB) = w(A)$. Dolanım sayısının işareti, onu okuyan haritanın yönlendirmesine bağlıdır.
4. $1/u$'nun türevi $-1/u^2$'dir ve $u = e^{i\theta}$ üzerinde bu $-e^{-2i\theta} = e^{i(\pi - 2\theta)}$'dir. $e^{i\alpha}$ ile çarpma $\alpha$ kadar dönmedir ve bu, madde 1 ile uyuşur.
:::

::: solution exr:vbd-steenrod
Steenrod, Kısım I'de bir koordinat demetini; bir demet uzayı $B$, bir taban uzayı $X$, bir izdüşüm $p$, bir lif $Y$ ve $Y$'nin homeomorfizmalarından oluşan bir $G$ grubuyla tanımlar. Ayrıca $X$'in $V_j$ açık kümeleriyle bir örtüsü ve $\phi_j \colon V_j \times Y \to p^{-1}(V_j)$ koordinat fonksiyonları vardır. $x \in V_i \cap V_j$ üzerinde $g_{ji}(x) = \phi_{j, x}^{-1} \phi_{i, x}$ dönüşümü $G$'nin bir elemanıdır ve $x$'e sürekli bağlıdır. Bu koordinat dönüşümleri üçlü kesişimlerde $g_{kj}(x) g_{ji}(x) = g_{ki}(x)$ eşitliğini sağlar; bu, $\mathrm{GL}(k, \mathbb{R})$ yerine $G$ grubu ve indisler diğer sırada olmak üzere @eq:vbd-cocycle eşitliğidir. Varlık teoreminde demet uzayını, $V_j \times Y$ kümelerinin ayrık birleşiminden, aynı $x$ üzerindeki noktaları koordinat dönüşümleriyle yapıştırarak kurar; bu, @thm:vbd-cocycle teoreminin kurulumudur. Kısım II'de bir $S^n$ küresini, kesişimi $S^{n-1}$ ekvatorunu içeren iki kümeyle örter. Demet, $S^{n-1}$ ekvatoru üzerindeki tek bir koordinat dönüşümüyle belirlenir ve Steenrod bu türden bir $T \colon S^{n-1} \to G$ dönüşümüne onun karakteristik dönüşümü der. $n = 2$ ve $G = \mathrm{GL}(k, \mathbb{R})$ için bu, @def:vbd-clutching tanımındaki yapıştırma fonksiyonudur ve Steenrod, $S^n$ üzerindeki demetleri, $G$'nin bileşenlerinin etkisi farkıyla, karakteristik dönüşümlerin homotopi sınıflarıyla sınıflandırır.
:::

::: solution exr:vbd-milnorstasheff
Kısım 2, gerçek bir vektör demetini bir toplam uzay, bir taban uzayı, bir izdüşüm ve her lif üzerinde bir vektör uzayı yapısıyla, yerel aşikârlıkla birlikte tanımlar. İlk örnekler aşikâr demet, bir Öklid uzayındaki pürüzsüz bir manifoldun teğet demeti ve normal demeti ile $\mathbb{R}P^n$ üzerindeki kanonik doğru demeti $\gamma^1_n$'dir; bu, @def:vbd-tautological tanımındaki demettir. $\gamma^1_n$'nin $n \ge 1$ için aşikâr olmadığının ispatı, @prop:vbd-tautological-nontrivial ispatıdır: bir kesit, $S^n$ üzerinde $t(-x) = -t(x)$ olan sürekli bir fonksiyon verir ve $S^n$ bağlantılı olduğundan bu fonksiyonun bir sıfırı vardır. Ayrıca rankı $n$ olan bir demetin, ancak ve ancak her noktada doğrusal bağımsız $n$ kesiti varsa aşikâr olduğunu ispatlarlar (@thm:vbd-frame-trivial). Kısım 3 yeni demetler kurar: bir alt kümeye kısıtlama, $f^*\xi$ indüklenmiş demeti, $B_1 \times B_2$ üzerinde $\xi_1 \times \xi_2$ Kartezyen çarpımı ve Whitney toplamı. $B$ üzerindeki iki demetin Whitney toplamı, $d(b) = (b, b)$ köşegen dönüşümüyle $\xi_1 \times \xi_2$'nin geri çekmesidir. $b$ üzerindeki lifi, çarpımın $(b, b)$ üzerindeki lifidir, yani $F_b(\xi_1) \times F_b(\xi_2)$; bu, @def:vbd-whitney-sum tanımındaki toplamdır. Yerel aşikârlaştırmalarda geçiş fonksiyonları @eq:vbd-sum-transition blok matrisleridir, bu yüzden iki tanım izomorf demetler verir.
:::

::: solution exr:vbd-compute
1. Bir örnekten sonrakine gerçek adım $4\pi/n$'dir ve kod bunu $(-\pi, \pi]$ içinde okur. $n = 5$, $8$ ve $100$ için gerçek adım $\pi$'den küçüktür, kod onu doğru okur ve $n$ adımın toplamı $4\pi$ olur, bu yüzden çıktı $2$'dir. $n = 3$ için gerçek $4\pi/3$ adımı $4\pi/3 - 2\pi = -2\pi/3$ diye okunur ve bu tür üç adım $-2\pi$ verir, bu yüzden çıktı $-1$'dir. $n = 4$ için gerçek adım tam olarak $\pi$'dir, yani aralığın kenarıdır. Burada iki örneğin vektörel çarpımı kesin aritmetikte $0$'dır ve yuvarlamadan sonraki işareti adımın $\pi$ mi yoksa $-\pi$ mi okunacağını belirler. Test çalıştırmasında çıktı $2.000000$'dır, ama bu güvenilir bir cevap değil, şanstır. Bu döngü gibi sabit hızla dönen bir döngü için kural, $n$'nin dolanım sayısının iki katından büyük olması gerektiğidir. Başka döngüler için $n$ çok daha büyük olmalıdır.
2. `func(t float64) Mat2 { return Mul(Mat2{{1, 0}, {0, -1}}, TS2Clutching(1)(t)) }` döngüsü, @exr:vbd-clutching-ts2 alıştırmasındaki gibi, $n = 100$ için determinant işareti $1$ ile `-2.000000000000` verir. `TestWinding` testi bu değeri kontrol eder.
3. $R_1 \operatorname{diag}(1, -1) R_1^{-1}$ döngüsü, $\theta$ açılı doğruya göre yansımadır, yani $\begin{pmatrix} \cos 2\theta & \sin 2\theta \\ \sin 2\theta & -\cos 2\theta \end{pmatrix}$ matrisidir. İlk sütunu $(\cos 2\theta, \sin 2\theta)$ iki kez döner, bu yüzden `Winding` $-1$ işaretiyle $2$ döndürür. Bu, $-c_{TS^2}$'dir, yani @eq:vbd-ts2-clutching yapıştırma fonksiyonunun $\pi$ kadar dönme olan sabit $-I$ matrisi ile çarpımı. Sabit bir dönme her ilk sütunu aynı açıyla döndürür, bu yüzden dolanım sayısını değiştirmez.
:::

::: solution exr:vbd-lean
Mathlib'deki `Bundle.Trivial.vectorBundle` örneği önermeyi ispatlar ve `inferInstance` onu bulur.

```lean
example (B F : Type*) [TopologicalSpace B] [NormedAddCommGroup F] [NormedSpace ℝ F] :
    VectorBundle ℝ F (Bundle.Trivial B F) :=
  Bundle.Trivial.vectorBundle ℝ B F
```

Çarpım demetinin, tüm $B$ üzerinde tek bir aşikârlaştırması vardır: `Bundle.Trivial.trivialization B F`. Kendisiyle koordinat değişimi, $F$'nin birim dönüşümüdür; bu, @ex:vbd-product örneğindeki sabit $I$ koçevrimidir. $B$ bir manifold olduğunda pürüzsüz sürüm `Bundle.Trivial.contMDiffVectorBundle` örneğidir.
:::
