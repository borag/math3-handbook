---
title: "Zayıf sınır"
source: content/N11-elliptic-equations/07-lp-estimates/03-ecz-weak-bound.md
source_hash: "b400aa03"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Operatör

$i$ ve $j$'yi sabit tutun. $T$, $-\Delta u = f$ olmak üzere $f$'yi $\partial_{ij} u$'ya götüren dönüşüm olsun. Fourier dönüşümü bunu kesinleştirir. @prop:fpde-laplacian-multiplier gereğince denklem $4\pi^2 |\xi|^2 \hat u = \hat f$'dir ve $\partial_{ij} u$'nun dönüşümü $-4\pi^2 \xi_i \xi_j \hat u$'dur. Bu yüzden $T$, $L^2(\mathbb{R}^n)$ üzerinde, [[fourier-multiplier|çarpanı]] şu olan operatör olsun:
$$ m(\xi) = -\frac{\xi_i \xi_j}{|\xi|^2} , \qquad \widehat{Tf} = m \hat f . $$ {#eq:ecz-multiplier}
Uzayda, $f$'nin desteğinden uzak noktalarda, aynı operatör $K = \partial_{ij} \Phi$ çekirdekli bir integraldir. $x \ne 0$ için
$$ K(x) = \frac{1}{n \omega_n} \Big( \frac{n x_i x_j}{|x|^{n+2}} - \frac{\delta_{ij}}{|x|^n} \Big) , \qquad |\nabla K(x)| \le \frac{C}{|x|^{n+1}} , $$ {#eq:ecz-kernel}
burada $\omega_n = |B_1|$'dir. Çekirdeğin büyüklüğü $|x|^{-n}$'dir ve çekirdek ne $0$'da ne de sonsuzda integrallenebilirdir. @fig:ecz-kernel içinde görüldüğü gibi, işaretleri her küre üzerinde dengelenir.

::: figure fig:ecz-kernel {fig=n11-ecz-kernel width=0.62}
Düzlemde $\partial_{12} \Phi = \frac{xy}{\pi r^4}$ çekirdeği, iki çeyrek düzlemde pozitif (kesiksiz düzey eğrileri), öteki ikisinde negatif (kesikli). Her çember üzerindeki integrali $0$'dır. Mutlak değerin her $\rho < r < 2\rho$ halkası üzerindeki integrali, her $\rho$ için $\frac{2}{\pi} \log 2$'dir.
:::

::: proposition prop:ecz-operator ($L^2$ üzerindeki operatör)
1. Gerçek $f, g \in L^2(\mathbb{R}^n)$ için $\lVert Tf \rVert_2 \le \lVert f \rVert_2$ ve $\int (Tf) g \, dx = \int f \, (Tg) \, dx$'tir ve $Tf$ gerçektir.
2. $u \in C_c^\infty(\mathbb{R}^n)$ için $\partial_{ij} u = -T(\Delta u)$'dur. $f$, kompakt destekli ve $C^1$ sınıfındansa ve $u$ onun Newton potansiyeliyse $Tf = \partial_{ij} u$'dur.
3. $f \in L^2(\mathbb{R}^n)$ bir $W$ açık kümesi üzerinde $0$ olsun. O zaman hemen her $x \in W$ için
$$ Tf(x) = \int_{\mathbb{R}^n} K(x - y) \, f(y) \, dy . $$ {#eq:ecz-off-support}
:::

::: proof
*Madde 1.* $|m| \le 1$'dir ve $m$ gerçektir ve çift fonksiyondur. Şimdi Plancherel teoremini (@thm:plch-plancherel) kullanın.

*Madde 2.* $u \in C_c^\infty$ için iki tarafın dönüşümünü alın. Şimdi $f$, kompakt destekli ve $C^1$ sınıfından olsun. @thm:pgn-newtonian gereğince $u$, $-\Delta u = f$ ile $C^2$ sınıfındandır. $f$'nin desteğinin dışında integralin altında türev alabiliriz, dolayısıyla $V = \partial_{ij} u$ süreklidir ve büyük $|x|$ için $|V(x)| \le C|x|^{-n}$'dir. Demek ki $V \in L^2$'dir. $\varphi \in C_c^\infty$ için
$$ \int V \, \Delta \varphi \, dx = \int \Delta u \, \partial_{ij} \varphi \, dx = -\int f \, \partial_{ij} \varphi \, dx = \int (Tf) \, \Delta \varphi \, dx . $$
Son adım Plancherel teoremidir: $m \hat f$ çarpı $-4\pi^2|\xi|^2 \, \overline{\hat\varphi}$, $\hat f$ çarpı $4\pi^2 \xi_i \xi_j \, \overline{\hat\varphi}$'dir. Demek ki $h = V - Tf$, $L^2$'dedir ve Weyl lemması (@thm:plp-weyl) gereğince harmoniktir. Ortalama değer özelliği ve Hölder eşitsizliği gereğince her $r$ için $|h(x)| \le |B_r|^{-1/2} \lVert h \rVert_2$'dir. Buradan $h = 0$ çıkar.

*Madde 3.* $B_{3\rho}(x_0) \subset W$ olan bir $B_\rho(x_0)$ yuvarını ele almak yeter. $f_k$'ler kompakt destekli ve $C^1$ sınıfından olsun, $B_{2\rho}(x_0)$ üzerinde $f_k = 0$ ve $L^2$'de $f_k \to f$ olsun. $f_k$ için formül, türevler integralin altında olmak üzere, 2. madde gereğince geçerlidir. $K$, $B_\rho$'nun dışında $L^2$'de olduğundan, integraller $B_\rho(x_0)$ üzerinde düzgün yakınsar. Sol taraflar $L^2$'de yakınsar.
:::

## Ortalaması sıfır olan bir fonksiyon

$b$, merkezi $y_Q$ ve kenarı $s$ olan bir $Q$ küpü üzerinde bir fonksiyon olsun ve $\int_Q b \, dx = 0$ olsun. $Q$'dan uzakta $Tb(x)$ integrali, $b$'yi, $y \in Q$ için neredeyse sabit olan $K(x - y)$'ye karşı toplar. Bir sabit hiçbir şey vermez. Demek ki yalnızca $K$'nin değişimi hesaba girer ve bu, $K$'den $\frac{s}{|x - y_Q|}$ çarpanıyla daha küçüktür (@fig:ecz-cancellation). Bu, $Tb$'yi sonsuzda integrallenebilir yapmaya yeter.

::: lemma lem:ecz-cancellation (Birbirini götürmeyle azalma)
$b \in L^2(\mathbb{R}^n)$, merkezi $y_Q$ ve kenarı $s$ olan $Q$ küpünün dışında $0$ olsun ve $\int b \, dx = 0$ olsun. $B$, $y_Q$ çevresindeki $s\sqrt n$ yarıçaplı yuvar olsun. O zaman
$$ \int_{\mathbb{R}^n \setminus B} |Tb| \, dx \le C \, \lVert b \rVert_1 , $$ {#eq:ecz-cancellation}
burada $C$ yalnızca $n$'ye bağlıdır.
:::

::: proof
$y \in Q$ için $|y - y_Q| \le \frac12 s \sqrt n$'dir. $x \notin B$ olsun. O zaman $x - y$'den $x - y_Q$'ya giden doğru parçasının her noktasının normu en az $\frac12 |x - y_Q|$'dur. @eq:ecz-kernel ile
$$ |K(x - y) - K(x - y_Q)| \le \frac{C \, |y - y_Q|}{|x - y_Q|^{n+1}} \le \frac{C s}{|x - y_Q|^{n+1}} . $$ {#eq:ecz-kernel-difference}
@eq:ecz-off-support ve $\int b \, dx = 0$ gereğince hemen her $x \notin B$ için $Tb(x) = \int_Q \big( K(x - y) - K(x - y_Q) \big) b(y) \, dy$'dir. Demek ki
$$ \int_{\mathbb{R}^n \setminus B} |Tb| \, dx \le \lVert b \rVert_1 \int_{|z| > s\sqrt n} \frac{Cs}{|z|^{n+1}} \, dz = C \, n \omega_n \, \frac{s}{s \sqrt n} \, \lVert b \rVert_1 . $$
:::

::: figure fig:ecz-cancellation {fig=n11-ecz-cancellation width=0.9}
Düzlemde $T = T_{12}$ için ve birim kare üzerindeki iki fonksiyon için, $(1, 1)$ yönündeki ışın boyunca, logaritmik ölçeklerde $T b$. Gösterge fonksiyonu için (kesikli) $|Tb|$, integrallenebilir olmayan $r^{-2}$ gibi düşer. Ortalaması $0$ olan bir fonksiyon için (kesiksiz) $r^{-3}$ gibi ya da daha hızlı düşer.
:::

## Teorem

::: theorem thm:ecz-weak-bound (Zayıf sınır)
Yalnızca $n$'ye bağlı, şunu sağlayan bir $C$ sabiti vardır:
$$ \big| \{ x : |Tf(x)| > t \} \big| \le \frac{C}{t} \, \lVert f \rVert_1 \qquad \text{şunların hepsi için: } f \in L^1(\mathbb{R}^n) \cap L^2(\mathbb{R}^n) , \ t > 0 . $$ {#eq:ecz-weak-bound}
:::

::: proof
$Q_k$'ler $f$'nin $t$ yüksekliğindeki durma küpleri olsun ve $f = g + b$, @lem:ecz-stopping-cubes lemmasındaki gibi olsun. $|Tf| > t$ olan yerde $|Tg|$ ve $|Tb|$'den en az biri $\frac t2$'nin üstündedir.

*İyi parça.* Markov eşitsizliği, @prop:ecz-operator önermesinin 1. maddesi ve @eq:ecz-good-l2 gereğince
$$ \big| \{ |Tg| > \tfrac t2 \} \big| \le \frac{4}{t^2} \lVert Tg \rVert_2^2 \le \frac{4}{t^2} \lVert g \rVert_2^2 \le \frac{2^{n+2}}{t} \lVert f \rVert_1 . $$

*Kötü parça.* $Q_k$ üzerinde $b_k = b$, başka yerlerde $b_k = 0$ olsun. $B_k$, @lem:ecz-cancellation lemmasının $Q_k$ için verdiği yuvar olsun ve $E = \bigcup_k B_k$ olsun. @eq:ecz-stop-volume gereğince
$$ |E| \le \sum_k |B_k| = \omega_n n^{n/2} \sum_k |Q_k| \le \frac Ct \lVert f \rVert_1 . $$
$E$'nin dışında integral alırız. $b \in L^2$ olduğundan ve $b_k$'ler ayrık kümeler üzerinde yaşadığından $L^2$'de $\sum_k b_k = b$'dir. Demek ki $L^2$'de $\sum_k T b_k = Tb$'dir ve hemen her yerde $|Tb| \le \sum_k |T b_k|$'dir. @eq:ecz-cancellation gereğince
$$ \int_{\mathbb{R}^n \setminus E} |Tb| \, dx \le \sum_k \int_{\mathbb{R}^n \setminus B_k} |T b_k| \, dx \le C \sum_k \lVert b_k \rVert_1 = C \lVert b \rVert_1 \le 2C \lVert f \rVert_1 . $$
Markov eşitsizliği gereğince, $E$'nin dışında $|Tb| > \frac t2$ olan kümenin ölçüsü en çok $\frac{4C}{t} \lVert f \rVert_1$'dir.
:::

İspat $T$ hakkında üç olgu kullanır: $L^2$'deki sınır, desteğin uzağında @eq:ecz-off-support formülü ve @eq:ecz-kernel-difference kestirimi. $K$ için olan formülü kullanmaz. Demek ki bu üç özelliği olan her operatör için işler.

::: check chk:ecz-weak-bound
1. @eq:ecz-kernel ile verilenleri $n = 2$, $i = 1$, $j = 2$ için doğrulayın.
2. $K = \frac{xy}{\pi r^4}$ için $\{ x : |K(x)| > t \}$'yi sabit bir çarpan farkıyla hesaplayın ve ölçüsünü @eq:ecz-weak-bound ile karşılaştırın.
3. İspat, $b$'nin ortalamasının yalnızca $\mathbb{R}^n$ üzerinde değil her küp üzerinde $0$ olduğunu nerede kullanır?
4. $T_{ii}$, $i = j$ olan operatör olmak üzere, neden $\sum_i T_{ii} f = -f$'dir?
:::
