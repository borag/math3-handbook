---
title: Küçük fazlalık pürüzsüzlüğü gerektirir
source: content/N20-geometric-measure-theory/11-minimizing-hypersurfaces/04-mnsr-epsilon.md
source_hash: "36a80889"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir en küçükleyenin sınırı, bir noktanın yakınında ne zaman bir Lipschitz fonksiyonunun grafiğidir? Bölüm 10'da varifoldlar için bir cevap vardır: Allard teoremi. Bu teorem küçük bir eğim fazlalığı ve tek bir düzlemin alanına yakın bir kütle ister. Bir en küçükleyen için, eğimi normalle ölçersek, ikinci koşul birincisinden çıkar.

::: definition def:mnsr-regular (Regüler ve tekil noktalar) {lean="none: Mathlib has no sets of finite perimeter"}
$E$, $U$ içinde bir en küçükleyen olsun. Bir $x \in U \cap \partial E$ noktasının, içinde $\partial E$'nin $C^\infty$ sınıfından bir hiperyüzey ve $E$'nin bu hiperyüzeyin bir yanı olduğu bir komşuluğu varsa, bu noktaya *regüler* denir. Regüler noktalar $\operatorname{reg}(E)$ kümesini oluşturur. $E$ için **en küçükleyenin tekil kümesi** (singular set of a minimizer) şudur:
$$ \operatorname{sing}(E) = (U \cap \partial E) \setminus \operatorname{reg}(E) . $$ {#eq:mnsr-singular-set}
:::

$\operatorname{reg}(E)$ kümesi $U \cap \partial E$ içinde açıktır, dolayısıyla $\operatorname{sing}(E)$, $U$ içinde kapalıdır. @thm:mnsr-lipschitz-smooth gereğince, bir noktanın regüler olması için $\partial E$'nin $x$ yakınında $C^1$ sınıfından bir hiperyüzey ya da bir yönde bir Lipschitz fonksiyonunun grafiği olması yeterlidir.

## Sınır durağan bir varifolddur

::: lemma lem:mnsr-varifold (Bir en küçükleyenin varifoldu) {lean="none: Mathlib has no varifolds"}
$E$, $U$ içinde bir en küçükleyen olsun. O zaman $V_E = \mathbf{v}(\partial^*E)$, $U$ içinde katlılığı $1$ olan bir integral varifolddur. Ağırlığı $|D1_E|$'dir, bunun desteği $U \cap \partial E$'dir ve varifold durağandır.
:::

::: proof
@thm:fper-degiorgi gereğince $\partial^*E$ kümesi $(n-1)$-doğrultulabilirdir ve $|D1_E| = \mathcal{H}^{n-1} \llcorner \partial^*E$, $U$'nun kompakt alt kümeleri üzerinde sonludur. Bu, birinci iddiadır; desteği de @eq:mnsr-boundary verir.

$X \in C_c^1(U; \mathbb{R}^n)$ alanının desteği $K$ kompakt kümesinin içinde olsun ve @thm:vrfd-first-variation içindeki gibi $\varphi_t(x) = x + t X(x)$ olsun. $F = \varphi_t(E)$ olsun. $E$ ve $F$ kümeleri $K$ dışında aynıdır. $K \subset W \Subset U$ olan bir $W$ açık kümesinde $u_h$ fonksiyonları $1_E$'ye @thm:fper-approximation içindeki gibi yaklaşıyorsa, $u_h \circ \varphi_t^{-1} \to 1_F$ olur ve toplam değişimler sınırlı kalır. Demek ki $F$'nin $W$ içinde çevresi sonludur ve $F$ bir rakiptir. $\varphi_t$ dönüşümü ve tersi $K$ üzerinde Lipschitz'dir. Dolayısıyla bir noktanın $E$ için yoğunluğu ancak ve ancak görüntüsünün $F$ için yoğunluğu $0$ ise $0$'dır ve aynısı tümleyenler için de geçerlidir. Buradan $\varphi_t(U \cap \partial^eE) = U \cap \partial^eF$ çıkar. @thm:fper-federer gereğince, $\mathcal{H}^{n-1}$'in bir sıfır kümesi farkıyla $\partial^*F = \varphi_t(\partial^*E)$ olur ve @prop:vrfd-image $(\varphi_t)_\# V_E = V_F$ eşitliğini verir. Şimdi şu geçerlidir:
$$ \lVert (\varphi_t)_\# V_E \rVert(K) = P(F; K) \ge P(E; K) = \lVert V_E \rVert(K) \qquad \text{her küçük değer için: } |t| . $$ {#eq:mnsr-stationary}
Sol tarafın $t = 0$'da bir minimumu vardır, dolayısıyla türevi olan $\delta V_E(X)$, $0$'dır.
:::

Yalnızca $\varphi_t(E)$ rakiplerini kullandık. Bir köşeyi kesip geçen bir kesim bu biçimde değildir. Bu yüzden durağan bir sınırın bir en küçükleyen olması gerekmez: @ex:mnsr-cross içindeki haç için varifold, @ex:vrfd-rays gereğince durağandır.

## İki tür fazlalık

$E$, $U$ içinde bir en küçükleyen, $B(x, r) \Subset U$ ve $\nu$ bir birim vektör olsun. *Yönlü fazlalık* şudur:
$$ \mathbf{e}(E; x, r, \nu) = r^{1-n} \int_{B(x, r)} |\nu_E - \nu|^2 \, d|D1_E| . $$ {#eq:mnsr-excess}
Homotetiler altında değişmez: $\mathbf{e}(E_{x,r}; 0, 1, \nu) = \mathbf{e}(E; x, r, \nu)$. Onu @def:vrfd-excess içindeki eğim fazlalığıyla karşılaştırın. $S = \nu_E^\perp$ ve $T = \nu^\perp$ düzlemleri ve $c = \nu_E \cdot \nu$ için $P_S - P_T = \nu \nu^T - \nu_E \nu_E^T$ olur ve şu geçerlidir:
$$ |P_S - P_T|^2 = 2 (1 - c^2) = (1 + c) \, |\nu_E - \nu|^2 \le 2 |\nu_E - \nu|^2 . $$ {#eq:mnsr-tilt}
Ters yönde bir sınır yoktur. $\nu_E = -\nu$ için sol taraf $0$'dır ve $|\nu_E - \nu|^2 = 4$ olur. $\{ 0 < x_n < d \}$ levhasının eğim fazlalığı her yuvarda $0$'dır ve $r \gg d$ için varifoldunun kütlesi neredeyse iki düzlemin kütlesi kadardır. Yönlü fazlalık, iki normalin ters yönlü olduğunu görür. Bu yüzden küçük bir yönlü fazlalık levhayı dışlar ve yanlış bir kütleyi de dışlar.

::: lemma lem:mnsr-mass (Küçük fazlalık kütleyi belirler) {lean="none: Mathlib has no sets of finite perimeter"}
Her $\delta > 0$ için, yalnızca $n$ ve $\delta$'ya bağlı olan ve şu özelliği taşıyan bir $\varepsilon > 0$ vardır. $E$, $B(x, r)$ içinde bir en küçükleyen, $x \in \partial E$ ve en az bir $\nu$ birim vektörü için $\mathbf{e}(E; x, r, \nu) \le \varepsilon$ olsun. O zaman $P(E; B(x, \frac r2)) \le (1 + \delta) \, \omega_{n-1} (\frac r2)^{n-1}$ olur.
:::

::: proof
$x = 0$ ve $r = 1$ alabiliriz ve bir dönmeden sonra hep aynı $\nu$'yü alabiliriz. İddianın bir $\delta$ için yanlış olduğunu varsayalım. O zaman $B = B(0, 1)$ içinde, $0 \in \partial E_j$ olan ve şunları sağlayan $E_j$ en küçükleyenleri vardır:
$$ \int_B |\nu_{E_j} - \nu|^2 \, d|D1_{E_j}| \le \tfrac1j , \qquad P(E_j; B(0, \tfrac12)) > (1 + \delta) \, \omega_{n-1} 2^{1-n} . $$
@thm:mnsr-compactness gereğince bir alt dizi, $B$ içinde $0 \in \partial E$ olan bir $E$ en küçükleyenine yakınsar. $\varphi \in C_c(B)$ ve $\varphi \ge 0$ olsun. $D1_E = -\nu_E |D1_E|$ olduğundan şu geçerlidir:
$$ \int \varphi \, |\nu_E - \nu|^2 \, d|D1_E| = 2 \int \varphi \, d|D1_E| + 2 \nu \cdot \int \varphi \, dD1_E . $$ {#eq:mnsr-excess-measure}
Sağ taraf, @thm:mnsr-compactness içindeki iki zayıf yıldız yakınsamaya göre süreklidir. Dolayısıyla sol taraf limit için $0$'dır ve $|D1_E|$'ye göre hemen her yerde $\nu_E = \nu$ olur.

$\rho_h$, desteği $B(0, h)$ içinde olan bir yumuşatıcı olsun. $B(0, 1 - h)$ içinde $v = 1_E * \rho_h$ fonksiyonunun gradyanı $-\nu \, (\rho_h * |D1_E|)$'dir. Demek ki $v$ yalnızca $y \cdot \nu$'ye bağlıdır ve ona göre artmaz. $h \to 0$ için aynısı $B$ içinde $1_E$ için hemen her yerde doğrudur. Değerleri $0$ ve $1$ olan bu türden bir fonksiyon, $y \cdot \nu < a$ için $1$ ve $y \cdot \nu > a$ için $0$'dır. $0 \in \partial E$ olduğundan $a = 0$ olur ve $E \cap B$ bir yarım yuvardır. $\nu^\perp \cap \partial B(0, \frac12)$ kümesi $\mathcal{H}^{n-1}$ için bir sıfır kümesidir. Dolayısıyla @thm:mnsr-compactness içindeki madde 3 gereğince $P(E_j; B(0, \frac12)) \to \omega_{n-1} 2^{1-n}$ olur; bu bir çelişkidir.
:::

## Teorem

::: theorem thm:mnsr-epsilon (Epsilon-düzgünlük teoremi) {lean="none: Mathlib has no sets of finite perimeter"}
Şu özelliği taşıyan bir $\varepsilon(n) > 0$ sayısı vardır. $E$, $U$ içinde bir en küçükleyen, $x \in \partial E$ ve $B(x, r) \Subset U$ olsun. Eğer
$$ \mathbf{e}(E; x, r, \nu) \le \varepsilon(n) $$ {#eq:mnsr-small-excess}
eşitsizliği en az bir $\nu$ birim vektörü için geçerliyse, $x$ bir regüler noktadır. Daha kesin olarak,
$$ Z = \{ x + z + t\nu : z \in \nu^\perp, \, |z| < \tfrac r8 , \, |t| < \tfrac r8 \} $$ {#eq:mnsr-cylinder}
silindirinde $E$ kümesi, bir sıfır kümesi farkıyla, $C^\infty$ sınıfından bir $f$ fonksiyonunun grafiğinin altındaki $\{ t < f(z) \}$ parçasıdır.
:::

Bu bir **epsilon-düzgünlük teoremi**dir (epsilon-regularity theorem): ölçekten bağımsız bir sayı *bir* yuvarda küçüktür ve o zaman nesne daha küçük bir yuvarda pürüzsüzdür.

::: proof
@thm:vrfd-allard içinde $\alpha = \frac12$ ve $m = n - 1$ alalım ve $\delta$ bu teoremin sabiti olsun. $\varepsilon(n)$; bu $\delta$ için @lem:mnsr-mass ile verilen sayıdan küçük, $2^{-n} \delta$'dan küçük ve $8^{1-n} \omega_{n-1}$'den küçük olsun. @thm:vrfd-allard teoreminin varsayımlarını $B(x, \frac r2)$ yuvarında $V_E$ için kontrol edelim. Varifold @lem:mnsr-varifold gereğince integral ve durağandır, dolayısıyla $\Lambda = 0$'dır ve $x$, ağırlığının desteğindedir. Kütle için sınır @lem:mnsr-mass ile verilir. @eq:mnsr-tilt gereğince $T = \nu^\perp$'e göre eğim fazlalığı en çok şudur:
$$ \big( \tfrac r2 \big)^{1-n} \int_{B(x, r/2)} 2 |\nu_E - \nu|^2 \, d|D1_E| \le 2^n \, \mathbf{e}(E; x, r, \nu) \le \delta . $$
Demek ki $\partial E \cap Z$, $\nu^\perp$ içindeki $\frac r8$ yarıçaplı disk üzerinde $C^{1,1/2}$ sınıfından bir $f$ fonksiyonunun grafiğidir. @eq:vrfd-allard-bound sınırı $f$'nin Lipschitz olduğunu gösterir. @thm:mnsr-lipschitz-smooth gereğince $f$, $C^\infty$ sınıfındandır ve $E$ grafiğin bir yanıdır.

Geriye hangi yan olduğunu bulmak kalır. $E$, $\{ t > f(z) \}$ yanı ise grafik üzerinde $\nu_E \cdot \nu < 0$ ve $|\nu_E - \nu|^2 > 2$ olur. Grafiğin alanı en az $\omega_{n-1} (\frac r8)^{n-1}$'dir ve $Z \subset B(x, r)$'dir. Dolayısıyla $\mathbf{e}(E; x, r, \nu) > 2 \cdot 8^{1-n} \omega_{n-1} > \varepsilon(n)$ olur; bu bir çelişkidir.
:::

::: corollary cor:mnsr-reduced-regular (Hemen her yerde regüler) {lean="none: Mathlib has no sets of finite perimeter"}
$E$, $U$ içinde bir en küçükleyen olsun. O zaman $\operatorname{reg}(E) = \partial^*E$ olur. Tekil küme $U$ içinde kapalıdır ve $\mathcal{H}^{n-1}(\operatorname{sing}(E)) = 0$'dır.
:::

::: proof
$x \in \partial^*E$ ve $\nu = \nu_E(x)$ olsun. @eq:fper-excess gereğince $|\nu_E - \nu|^2$'nin $\overline{B}(x, r)$ üzerindeki ortalaması $0$'a gider ve $r^{1-n} P(E; B(x, r))$, @prop:mnsr-density gereğince sınırlıdır. Dolayısıyla $\mathbf{e}(E; x, r, \nu) \to 0$ olur ve @thm:mnsr-epsilon gereğince $x$ regülerdir. Tersine, $x$ regüler olsun. @prop:fper-lipschitz gereğince $x$ yakınında normal, pürüzsüz bir hiperyüzey üzerinde sürekli bir fonksiyondur, dolayısıyla @eq:fper-normal-limit limiti vardır ve uzunluğu $1$'dir. Son iddia @cor:mnsr-boundary ile verilir.
:::

Demek ki $x$'te ölçü anlamında bir normal, sınırı $x$ yakınında pürüzsüz yapar. @fig:mnsr-blowup fazlalığın nasıl düştüğünü gösterir.

::: figure fig:mnsr-blowup {fig=n20-mnsr-blowup width=0.95}
Bir kümenin regüler bir noktadaki sınırı, $1$, $4$ ve $16$ çarpanlarıyla büyütülmüş olarak. Eğri, Scherk yüzeyinin bir kesitidir. Kesitin $1$ yarıçaplı diskteki yönlü fazlalığı, bir resimden sonrakine geçerken yaklaşık $16$'da birine iner.
:::

::: pitfall pit:mnsr-one-ball (Nokta sınırın üzerinde olmalıdır)
Teorem $x \in \partial E$ olmasını ister. $B(x, r)$, $\partial E$'nin hiçbir noktasını içermiyorsa fazlalık $0$'dır ve bir grafik yoktur. Bir noktada $B(x, r)$ içindeki fazlalık için bir sınır, yalnızca $x$ yakınında regüler noktalar verir. $B(x, r)$ içindeki başka bir $x' \in \partial E$ noktası için, $x'$ çevresindeki bir yuvardaki fazlalığa ihtiyacımız vardır. $|x' - x| < \frac r2$ için bu fazlalık $\mathbf{e}(E; x', \frac r2, \nu) \le 2^{n-1} \, \mathbf{e}(E; x, r, \nu)$ eşitsizliğini sağlar.
:::

::: check chk:mnsr-epsilon
1. Bir $\{ y \cdot \nu' < 0 \}$ yarı uzayının $B(0, 1)$ yuvarında $\nu$'ye göre yönlü fazlalığını hesaplayın. Ne zaman $0$'dır?
2. @ex:mnsr-cross içindeki haçın sınırı, katlılığı hemen her yerde $1$ olan durağan bir varifolddur. @thm:vrfd-allard teoreminin hangi varsayımı $0$'da sağlanmaz?
3. @lem:mnsr-mass için verilen ispat, $\varepsilon$ için bir değer verir mi?
:::
