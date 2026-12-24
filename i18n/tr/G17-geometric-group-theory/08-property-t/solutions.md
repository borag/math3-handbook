---
title: Çözümler
source: content/G17-geometric-group-theory/08-property-t/solutions.md
source_hash: "bdd96611"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:kazh-opening
1. En büyüğü $\|\pi(3)f_n - f_n\|^2 = \frac6n$ değeridir. Bu değer ancak ve ancak $n > 600$ ise $\frac{1}{100}$'den küçüktür.
2. $v$'yi $|i - 1||v| = \sqrt2\,|v|$ kadar hareket ettirir. $4$'ün katları $v$'yi sabit bırakır.
3. $\bar v$ ortalaması sonlu bir toplamdır. Sonsuz bir grup için genel olarak bütün elemanlar üzerinden bir ortalama yoktur.
:::

::: answer chk:kazh-pairs
1. $\neq 0$ sabit vektörü olmayan bir temsilde $1$ elemanı $-1$ olarak etki eder. Bu yüzden $v$'yi $2\|v\|$ kadar hareket ettirir ve çiftler $\varepsilon \leq 2$ olanlardır. Bu, $\sqrt{2m/(m - 1)}$ sayısının $m = 2$ için değeridir.
2. Hiçbir $v$ vektörü $2\|v\|$'den fazla hareket ettirilmez. Bu yüzden $\varepsilon > 2$ için her $\neq 0$ vektör $(S, \varepsilon)$-değişmezdir ve $\neq 0$ bir uzay üzerindeki her temsilin $\neq 0$ bir sabit vektörü olurdu. Ama $G$'nin ötelemelerle etki ettiği $\ell^2(G)$ içinde, sabit vektörlerin tümleyeni böyle bir vektörü olmayan bir temsildir ve $0$ değildir, çünkü $G \neq 1$ için $\delta_1$ sabit değildir.
3. @lem:kazh-near gereğince, $\varepsilon = 1$ ve $\delta = \frac{1}{10}$ ile $\|v - Pv\| \leq \frac{1}{10}$ olur. Böylece $\|Pv\|^2 = 1 - \|v - Pv\|^2 \geq \frac{99}{100}$ ve $\|Pv\| \geq 0.994$ elde edilir.
:::

::: answer chk:kazh-first
1. Sonlu sayıda matrisin ve terslerinin elemanlarının paydalarını yalnızca sonlu sayıda asal böler. Aynı asallar bütün çarpımlar için yeterlidir, bu yüzden başka bir $p$ asalı ile $e_{12}(\frac1p)$ matrisi bunların bir çarpımı değildir. @thm:kazh-generated gereğince grup (T) özelliğine sahip değildir.
2. $\mathbb{Z}/2 \times \mathbb{Z}/3$ grubudur ve $6$ elemanı vardır.
3. Sonludur. Polinom büyümeli bir grubun sonlu üreteçli bir alt grubu olarak polinom büyümelidir, dolayısıyla amenabldır. $G$'nin bir bölümü olarak da (T) özelliğine sahiptir.
:::

::: answer chk:kazh-affine
1. $b(k) = kw$. Bütün $k$'ler için $x + kw = x$ ise $x$ noktası sabittir, bu yüzden ancak ve ancak $w = 0$ ise bir sabit nokta vardır. O zaman bütün noktalar sabittir.
2. Merkez orta noktadır ve orada $r = 1 = \varrho$ olur. $a$'da $r(a) = 2$ olur, ayrıca $r(b) = 2$'dir. Eşitsizlik $4 \leq 8 + 8 - 4 = 12$ der.
3. $\|u(x) - u(y)\|^2 = 2 - 2e^{-\ln 2} = 1$, yani uzaklık $1$'dir. $\|x - y\| \to \infty$ iken $e^{-\|x - y\|^2/2}$ iç çarpımı pozitiftir ve $0$'a gider.
:::

::: answer chk:kazh-zuk
1. $1 - (-1) = 2$, $S$'nin içinde değildir, bu yüzden çizgenin iki köşesi vardır ve hiç ayrıtı yoktur. Bağlantılı değildir.
2. $2(2 - \frac{1}{\lambda_1}) = 1$ eşitliği $\lambda_1 = \frac23$ verir.
3. Ayrıtlar $\{ a^{-1}, a \}$, $\{ a^{-1}, b \}$ ve $\{ b^{-1}, a \}$'dır. Böylece çizge, $\lambda_1 = \frac12$ olan $b, a^{-1}, a, b^{-1}$ yoludur. Bağıntı $b = a^{-2}$ der, dolayısıyla grup $\mathbb{Z}$'dir. Bu, @ex:kazh-zuk-first içindeki ikinci durumdur.
:::

::: answer chk:kazh-sl3
1. $\mathbb{Z}^2$, $v$'yi sabit bırakıyorsa $\mu_v$'nin $0$ noktasında $\|v\|^2$ kütlesi vardır ve başka hiçbir yerde kütlesi yoktur. Özvektör için kütle $\theta_0$'dadır.
2. O zaman yalnızca $\mu(lE_+) = \mu_{\pi(u)v}(E_+)$ ile $\mu(E_+)$ karşılaştırılır ve ikinci bir ayrık görüntü yoktur. Hiçbir ispat var olamaz: $u^k$ matrisleri ve $\mathbb{Z}^2$, sonsuz bir çözülebilir $G$ grubu oluşturur. @thm:kazh-amenable teoreminin ispatı gereğince $\ell^2(G)$'nin hemen hemen değişmez vektörleri vardır. Bunlar $0$ ile genişletilince, aynı elemanlar için $\ell^2(\mathbb{Z}^2 \rtimes SL(2, \mathbb{Z}))$ içinde hemen hemen değişmezdir. Ama $\mathbb{Z}^2$ sonsuzdur ve orada $\neq 0$ hiçbir fonksiyonu sabit bırakmaz.
3. Matris $ul$'dir. $E_+$'yı $W_+$'nın içine gönderir, çünkü $l$ ve $u$, $W_+$'yı kendi içine götürür.
:::

::: answer chk:kazh-expanders
1. $\cos\frac{2\pi}{n} > 0.99$, $\frac{2\pi}{n} < 0.14154$ demektir, dolayısıyla $n \geq 45$ olur.
2. En az $\frac42 \cdot 0.1 \cdot 500 = 100$ ayrıt.
3. $\mathbb{Z}$'nin Kazhdan çifti yoktur. $\mathbb{Z}/n$ üzerinde toplamı $0$ olan fonksiyonların $\neq 0$ sabit vektörü yoktur, ama hiçbir $\varepsilon > 0$ bütün $n$'ler için işe yaramaz.
:::

::: answer chk:kazh-computer
1. $\Delta = 1 - s$ ve $\Delta^2 = 1 - 2s + s^2 = 2\Delta$. Böylece $\Delta^2 - \varepsilon\Delta = (2 - \varepsilon)\Delta = \frac{2 - \varepsilon}{2}\Delta^*\Delta$ olur. Bu, $\varepsilon \leq 2$ için bir kareler toplamıdır. $\varepsilon > 2$ için, $s \mapsto -1$ olan temsilde negatiftir.
2. Her $g$'nin $1$ olarak etki ettiği temsilde $b + R\Delta$ elemanı $b_g$'lerin toplamıdır. Toplam negatifse $b + R\Delta$ bir kareler toplamı değildir. Toplam hiçbir zaman pozitif değildir, çünkü $\xi_i$'lerin katsayı toplamlarının karelerinin toplamının eksi işaretlisidir. Bu yüzden ancak her $\xi_i$'nin katsayı toplamı $0$ ise $0$ olur.
3. $R \leq 10^{-6} \cdot 4^2 \cdot 10^4 = 0.16$.
:::

## Alıştırmalar

::: solution exr:kazh-integers
$M \geq 1$, $k \in S$ olan bütün $|k|$'lerden büyük olsun. $|e^{ix} - 1| \leq |x|$ olduğundan her $k \in S$, $1$'i en çok $M|\theta|$ kadar hareket ettirir. $\theta = \min(1, \frac{\varepsilon}{2M})$ alalım. O zaman $M|\theta| < \varepsilon$ olur, dolayısıyla $v = 1$ vektörü $(S, \varepsilon)$-değişmezdir. $0 < \theta < 2\pi$ olduğundan $e^{i\theta} \neq 1$ olur ve $1 \in \mathbb{Z}$ yalnızca $0$'ı sabit bırakır. Demek ki hiçbir $(S, \varepsilon)$ çifti $\mathbb{Z}$'nin bir Kazhdan çifti değildir.
:::

::: solution exr:kazh-free
*Bir bölüm.* $a \mapsto 1$ ve $b \mapsto 0$ olan $F_2 \to \mathbb{Z}$ dönüşümü örtendir. @cor:kazh-abelian gereğince $F_2$, (T) özelliğine sahip değildir.

*Bir ağaç.* $F_2$, bir ağaç olan Cayley çizgesi üzerinde soldan etki eder. $s \in \{ a, b \}$ olmak üzere $x$'ten $xs$'ye giden bir ayrıt, $gx$'ten $gxs$'ye giden ayrıta gider. Bu yüzden yön korunur ve ters çevirme yoktur. Yalnızca $1$ bir köşeyi sabit bırakır. Demek ki $F_2$, FA özelliğine sahip değildir ve @cor:kazh-fa gereğince (T) özelliğine de sahip değildir.
:::

::: solution exr:kazh-complete
$f$'nin toplamı $0$ olsun. O zaman $(Af)(x) = \frac{1}{n - 1}\sum_{y \neq x} f(y) = -\frac{f(x)}{n - 1}$ olur. Böylece $1 - A$'nın, basit özdeğer $0$ dışındaki bütün özdeğerleri $1 + \frac{1}{n - 1} = \frac{n}{n - 1}$'dir ve aralık budur. Bu, bütün $n$'ler için $1$'den büyüktür. Ama bir köşedeki ayrıtların sayısı olan $n - 1$ sınırlı değildir, bir genişletici ailesinde ise bu sayı sabit bir $d$ sayısıdır.
:::

::: solution exr:kazh-constant-one
$\varepsilon = \sqrt{2(2 - 1)} = \sqrt2$. Tam iki parçalı çizgede $(Af)(x)$, $f$'nin öbür taraf üzerindeki ortalamasıdır. Bu yüzden $A$'nın rankı $2$'dir ve $A$, her bir tarafta ortalaması $0$ olan fonksiyonlar üzerinde $0$'dır. Sabit fonksiyon, $A$'nın $1$ özdeğerine sahiptir. Bir tarafta $1$, öbür tarafta $-1$ olan fonksiyon $-1$ özdeğerine sahiptir. Böylece $1 - A$'nın özdeğerleri $0$, $1$ ($2m - 2 \geq 2$ katlılığıyla) ve $2$'dir ve $\lambda_1 = 1$ olur.
:::

::: solution exr:kazh-generators
Her $s \in S$, $S'$'nün elemanlarının ve terslerinin bir çarpımıdır. $m \geq 1$, her $s \in S$ için en çok $m$ çarpanın yeterli olduğu bir sayı olsun. $\varepsilon' = \frac{\varepsilon}{m}$ alalım. $v$, bir $\pi$ temsilinin $(S', \varepsilon')$-değişmez bir vektörü olsun. Bir ters, $v$'yi aynı uzunluk kadar hareket ettirir: $\|\pi(t^{-1})v - v\| = \|v - \pi(t)v\|$. Bir çarpım için $\|\pi(gh)v - v\| \leq \|\pi(g)v - v\| + \|\pi(h)v - v\|$ olur. Böylece her $s \in S$, $v$'yi $m\varepsilon'\|v\| = \varepsilon\|v\|$'den az hareket ettirir. Dolayısıyla $\pi$'nin $\neq 0$ bir sabit vektörü vardır.
:::

::: solution exr:kazh-plane
$B$, her nokta için bir satırı ve her doğru için bir sütunu olan, nokta doğrunun üzerindeyse elemanı $1$ olan matris olsun. $BB^{\mathsf T}$'nin iki noktaya karşılık gelen elemanı, her ikisinden geçen doğruların sayısıdır. Böylece $BB^{\mathsf T} = qI + J$ olur; burada $J$'nin bütün elemanları $1$'dir. Özdeğerleri, sabit vektör için bir kez $q + (q^2 + q + 1) = (q + 1)^2$ ve $q^2 + q$ katlılığıyla $q$'dur.

Bütün köşelerin $q + 1$ komşusu vardır, bu yüzden $A = \frac{1}{q + 1}\begin{pmatrix} 0 & B \\ B^{\mathsf T} & 0 \end{pmatrix}$ olur. $B$ matrisi karedir ve tersinirdir. $\sigma > 0$ ve $x \neq 0$ olmak üzere $BB^{\mathsf T}x = \sigma^2x$ ise $\big( x, \pm\frac1\sigma B^{\mathsf T}x \big)$ vektörleri blok matrisin $\pm\sigma$ için özvektörleridir. $x$ özvektörlerinden oluşan bir ortonormal taban, bu yolla çizgenin köşe sayısı kadar bağımsız vektör verir. Böylece $A$'nın özdeğerleri, birer kez $\pm1$ ve $\pm\frac{\sqrt q}{q + 1}$'dir. $1$ özdeğeri basittir, dolayısıyla çizge bağlantılıdır ve şu geçerlidir:
$$ \lambda_1 = 1 - \frac{\sqrt q}{q + 1} . $$
$\frac{\sqrt q}{q + 1} < \frac12$ eşitsizliği $(\sqrt q - 1)^2 > 0$ eşitsizliğine denktir ve bu, bütün $q \geq 2$ için geçerlidir.
:::

::: solution exr:kazh-index
@thm:kazh-generated gereğince $G$ sonlu üreteçlidir, dolayısıyla $H$ de öyledir (@thm:wmet-finite-index). @thm:kazh-delorme-guichardet gereğince $H$'nin (FH) özelliğine sahip olduğunu göstermek yeterlidir. $\alpha$, $H$'nin bir gerçek $\mathcal{H}$ Hilbert uzayı üzerinde bir afin izometrik etkisi olsun.

$\mathcal{K}$, bütün $g \in G$ ve $h \in H$ için $f(gh) = \alpha(h)^{-1}f(g)$ koşulunu sağlayan $f \colon G \to \mathcal{H}$ dönüşümlerinin kümesi olsun. $G = g_1H \sqcup \dots \sqcup g_nH$ olacak şekilde $g_1, \dots, g_n$ seçelim. Bir $f \in \mathcal{K}$ dönüşümü $f(g_1), \dots, f(g_n)$ değerleriyle belirlenir ve bu değerler keyfî olabilir. Böylece $\mathcal{K}$, $\mathcal{H}^n$ Hilbert uzayının bir kopyasıdır.

$G$, $\mathcal{K}$ üzerinde $(\gamma f)(x) = f(\gamma^{-1}x)$ ile etki eder. $\mathcal{H}^n$'nin koordinatlarında, $h \in H$ olmak üzere $\gamma^{-1}g_i = g_jh$ yazalım. O zaman $(\gamma f)(g_i) = f(g_jh) = \alpha(h)^{-1}f(g_j)$ olur. $i \mapsto j$ dönüşümü bir permütasyondur. Böylece $\gamma$, $n$ koordinatın yerlerini değiştirir ve her birine bir afin izometri uygular. Bu, $G$'nin $\mathcal{H}^n$ üzerinde bir afin izometrik etkisidir. $G$, (FH) özelliğine sahip olduğundan bir $f \in \mathcal{K}$, $G$ tarafından sabit bırakılır. O zaman $f$, değeri bir $z$ olan sabit bir dönüşümdür ve bütün $h \in H$ için $z = f(h) = \alpha(h)^{-1}f(1) = \alpha(h)^{-1}z$ olur. Demek ki $z$, $\alpha$'nın bir sabit noktasıdır.
:::

::: solution exr:kazh-one-end
$G$, (T) özelliğine sahip sonsuz bir grup olsun. Sonlu üreteçlidir, bu yüzden @thm:gend-number gereğince bir, iki ya da sonsuz sayıda ucu vardır. Sonsuz bir grubun uç sayısı $0$ değildir.

$G$'nin iki ucu olduğunu varsayalım. @thm:gend-two gereğince $G$'nin $\mathbb{Z}$'ye izomorf olan sonlu indeksli bir alt grubu vardır. @exr:kazh-index gereğince $\mathbb{Z}$, (T) özelliğine sahip olurdu; bu bir çelişkidir.

$G$'nin sonsuz sayıda ucu olduğunu varsayalım. @thm:bsth-stallings gereğince $G$, $C \neq A$ ve $C \neq B$ olan bir $A *_C B$ birleştirilmiş serbest çarpımıdır ya da bir HNN genişlemesidir. İlk durumda @thm:bsth-fa, $G$'nin FA özelliğine sahip olmadığını gösterir. Bir HNN genişlemesinin $\mathbb{Z}$'ye, kararlı harfi $1$'e gönderen örten bir homomorfizması vardır, bu yüzden aynı teorem uygulanır. Her iki durum da @cor:kazh-fa ile çelişir.
:::

::: solution exr:kazh-extension
Her iki grup da @thm:kazh-generated gereğince sonlu üreteçlidir. $N$'nin üreteçleri, $G/N$'nin her üreteci için $G$'nin bir elemanıyla birlikte $G$'yi üretir. @thm:kazh-delorme-guichardet gereğince $G$'nin (FH) özelliğine sahip olduğunu göstermek yeterlidir.

$\alpha$, $G$'nin $\mathcal{H}$ üzerinde, doğrusal kısmı $\pi$ olan bir afin izometrik etkisi olsun. $N$ grubu (FH) özelliğine sahiptir, bu yüzden $N$'nin sabit bıraktığı noktaların $\mathcal{F}$ kümesi boş değildir. $z \in \mathcal{F}$ olsun. $y \in \mathcal{H}$ ve $n \in N$ için $\alpha(n)y - \alpha(n)z = \pi(n)(y - z)$ olur. Böylece ancak ve ancak $y - z$, $\pi(N)$'nin sabit bıraktığı vektörlerin kapalı $\mathcal{H}^N$ alt uzayında ise $y \in \mathcal{F}$ olur ve $\mathcal{F} = z + \mathcal{H}^N$ elde edilir.

$N$ normal olduğundan $G$, $\mathcal{F}$'yi kendi üzerine örten olarak götürür: $y \in \mathcal{F}$ için $\alpha(n)\alpha(g)y = \alpha(g)\alpha(g^{-1}ng)y = \alpha(g)y$ olur. $N$ alt grubu $\mathcal{F}$ üzerinde özdeşlik olarak etki eder, dolayısıyla $G/N$, $\mathcal{F}$ üzerinde etki eder. $z$'yi $\mathcal{F}$'nin orijini olarak alalım. O zaman $\mathcal{F}$, $\mathcal{H}^N$ Hilbert uzayıdır ve $G/N$ onun üzerinde $x \mapsto \pi(g)x + (\alpha(g)z - z)$ ile etki eder; bu bir afin izometrik etkidir. $G/N$'nin (FH) özelliği gereğince bu etkinin bir sabit noktası vardır ve bu, $G$'nin bir sabit noktasıdır.
:::

::: solution exr:kazh-embedding
$V$ köşelerin kümesi, $\varphi \colon V \to \mathcal{H}$ ve $m = \frac1n\sum_x \varphi(x)$ olsun. $\mathcal{H}$ yerine değerlerin sonlu boyutlu germesini, ortonormal koordinatlarla alabiliriz. Her koordinat için, dolayısıyla $\varphi$'nin kendisi için de şu geçerlidir:
$$ \lambda_1 \sum_x \|\varphi(x) - m\|^2 \leq \frac1d \sum_{\{x,y\}} \|\varphi(x) - \varphi(y)\|^2 , $$
burada sağdaki toplam ayrıtlar üzerindendir. $\frac{dn}{2}$ ayrıt vardır ve her birinin $\mathcal{H}$ içindeki uzunluğu en çok $b$'dir. Böylece sağ taraf en çok $\frac{nb^2}{2}$ olur. Bu yüzden bütün $(x, y) \in V \times V$ ikilileri üzerinden ortalama şudur:
$$ \frac{1}{n^2} \sum_{x,y} \|\varphi(x) - \varphi(y)\|^2 = \frac2n \sum_x \|\varphi(x) - m\|^2 \leq \frac{b^2}{\lambda_1} . $$

Bir köşeden en çok $r$ uzaklıkta en çok $1 + d + \dots + d^r < d^{r+1} \leq \frac n2$ köşe vardır. Böylece bütün ikililerin en az yarısı için $d(x, y) > r$ olur ve bunlar için $\|\varphi(x) - \varphi(y)\| \geq ar$ geçerlidir. Ortalama en az $\frac12a^2r^2$'dir. Dolayısıyla $\frac12a^2r^2 \leq b^2/\lambda_1$ olur; bu da $\frac ba \geq r\sqrt{\lambda_1/2}$ eşitsizliğidir.

Bir genişletici ailesinde $\lambda_1 \geq c$ olur ve $d$ sabittir. En büyük $r$ yaklaşık $\log n/\log d$'dir, bu yüzden $\frac ba$ oranı en az bir sabit çarpı $\log n$ gibi büyür. Hiçbir sayı, ailenin bütün çizgeleri için yeterince büyük değildir.
:::

::: solution exr:kazh-free-pair
@thm:kazh-relative teoreminin ispatını, $|x|, |y| < \frac16$ olan noktaların $Q$ karesiyle izleriz. $|x| \geq \frac16$ için $|e(x) - 1|^2 = 4\sin^2\pi x \geq 1$ olur. Böylece $\mu(|x| \geq \frac16) \leq \varepsilon^2$ olur ve $Q$'nun tümleyeninin ölçüsü en çok $2\varepsilon^2$'dir.

$(x, y) \in Q$ için $u^2(x, y) = (x + 2y, y)$ ve $l^2(x, y) = (x, 2x + y)$ noktalarının koordinatları mutlak değerce $\frac36 = \frac12$'den küçüktür, bu yüzden simidin çevresinde dolanma yoktur. $x > 0$, $y \geq 0$ için birinci görüntünün birinci koordinatı ikinci koordinatından büyüktür, ikinci görüntüde ise durum tersinedir. Böylece $u^2E_+$ ve $l^2E_+$, $W_+$'nın ayrık alt kümeleridir. $x \leq 0$, $y > 0$ için terslerin altındaki görüntüler $(x - 2y, y)$ ve $(x, y - 2x)$'tir. Bunlar $W_-$ içindedir; birincisinde $|x - 2y| > |y|$, ikincisinde $|y - 2x| > |x|$ olur. Demek ki bu görüntüler de ayrıktır.

$u^2$'nin devrik matrisi $l^2$'dir, bu yüzden @eq:kazh-transpose ve @lem:kazh-measure önceki gibi $\mu(E_\pm) \leq 2\varepsilon + r_\pm$ verir; şimdi $r_+ + r_- \leq 2\varepsilon^2$'dir. Birlikte şunu verirler:
$$ 1 \leq 4\varepsilon + r_+ + r_- + 2\varepsilon^2 \leq 4\varepsilon + 4\varepsilon^2 . $$
$\varepsilon = \frac15$ için sağ taraf $0.96$'dır; bu bir çelişkidir.
:::

::: solution exr:kazh-explicit
*Borel kümeleri için izdüşümler.* Polarizasyonla @lem:kazh-measure, $\mathbb{T}^2$ üzerinde $\langle \pi(m)v, w \rangle = \int e(m \cdot \theta) \, d\mu_{v,w}(\theta)$ olan karmaşık $\mu_{v,w}$ ölçülerini verir. Böyle başka ölçü yoktur, bu yüzden $\mu_{v,w}$, $v$'ye göre doğrusal ve $w$'ye göre eşlenik doğrusaldır ve $\mu_{v,v} = \mu_v$'nin toplam kütlesi $\|v\|^2$'dir. Dolayısıyla $\mathbb{T}^2$ üzerindeki her sınırlı Borel fonksiyonu $f$, $\langle E(f)v, w \rangle = \int f \, d\mu_{v,w}$ olan sınırlı bir $E(f)$ operatörü verir ve $E(\bar f) = E(f)^*$ olur.

$f$ ve $h$, $e(m \cdot \theta)$ fonksiyonlarının bileşimleri ise $E(fh) = E(f)E(h)$ olur. $h$'yi sabit tutarsak bu, $h\mu_{v,w}$ ve $\mu_{E(h)v,w}$ ölçülerinin bu $f$ fonksiyonları için aynı integralleri verdiğini söyler. Demek ki bu ölçüler eşittir ve formül bütün sınırlı Borel fonksiyonları $f$ için geçerlidir. Şimdi böyle bir $f$'yi sabit tutalım. Formül, $f\mu_{v,w}$ ve $\mu_{v,E(f)^*w}$ ölçülerinin $h$ bileşimleri üzerinde aynı olduğunu söyler. Demek ki bunlar da eşittir ve formül bütün $f$ ve $h$ için geçerlidir.

Bir $B$ Borel kümesi için $E(B)$, kümenin gösterge fonksiyonunun operatörü olsun. O zaman $E(B)^2 = E(B) = E(B)^*$ olur, dolayısıyla $E(B)$ bir ortogonal izdüşümdür ve $\|E(B)v\|^2 = \mu_v(B)$ geçerlidir. Ayrık kümeler için izdüşümlerin çarpımı $0$'dır, bu yüzden bir vektörün bu kümelerdeki parçaları ortogonaldir. @eq:kazh-transpose gereğince şu geçerlidir:
$$ E(B)\pi(g) = \pi(g)E(g^{\mathsf T}B) , \qquad \text{dolayısıyla} \qquad \|E(B)\pi(g)v\| = \|E(g^{\mathsf T}B)v\| . $$

*Eşitsizlik.* $v$, $e_1, e_2, u, l$ elemanlarının en çok $\varepsilon < \frac12$ kadar hareket ettirdiği bir birim vektör olsun ve $\mathbb{Z}^2$'nin $\neq 0$ hiçbir vektörü sabit bırakmadığını varsayalım. Metindeki gibi $Q$ ve $E_\pm = W_\pm \cap Q$ kümelerini kullanırız. $p_\pm = \|E(E_\pm)v\|$ olsun. $Q$'nun tümleyeninin ölçüsü en çok $\varepsilon^2$'dir, dolayısıyla şu geçerlidir:
$$ p_+^2 + p_-^2 \geq 1 - \varepsilon^2 . $$
$w = \pi(l)v - v$ olsun, yani $\|w\| \leq \varepsilon$ olur. $l^{\mathsf T} = u$ olduğundan yukarıdaki formül, $B = E_+$ ve $B = u^{-1}E_-$ ile şunları verir:
$$ \begin{aligned} \|E(uE_+)v\| &= \|E(E_+)(v + w)\| \geq p_+ - \|E(E_+)w\| , \\ p_- = \|E(E_-)v\| &= \|E(u^{-1}E_-)(v + w)\| \leq \|E(u^{-1}E_-)v\| + \|E(u^{-1}E_-)w\| . \end{aligned} $$
$E_+ \subseteq W_+$ ve $u^{-1}E_- \subseteq W_-$ kümeleri ayrıktır, bu yüzden $w$'nin bu kümelerdeki parçaları ortogonaldir ve uzunluklarının karelerinin toplamı en çok $\varepsilon^2$'dir. $\mathbb{R}^2$'deki üçgen eşitsizliği gereğince şu geçerlidir:
$$ \big( \|E(uE_+)v\|^2 + \|E(u^{-1}E_-)v\|^2 \big)^{1/2} \geq (p_+^2 + p_-^2)^{1/2} - \varepsilon \geq \sqrt{1 - \varepsilon^2} - \varepsilon > 0 . $$
Aynısı $lE_+$ ve $l^{-1}E_-$ için $\pi(u)$ ile geçerlidir. $uE_+$, $lE_+$, $u^{-1}E_-$, $l^{-1}E_-$ kümelerinin dördü ayrıktır. Böylece şu elde edilir:
$$ 1 \geq 2\big( \sqrt{1 - \varepsilon^2} - \varepsilon \big)^2 . $$

*Açı.* $0 \leq \varphi < 30^\circ$ olmak üzere $\varepsilon = \sin\varphi$ olsun. O zaman $\sqrt{1 - \varepsilon^2} - \varepsilon = \cos\varphi - \sin\varphi = \sqrt2\cos(\varphi + 45^\circ)$ olur. Eşitsizlik $\cos(\varphi + 45^\circ) \leq \frac12$ der, dolayısıyla $\varphi \geq 15^\circ$ olur.

Şimdi $v$, $(S, \sin 15^\circ)$-değişmez bir birim vektör olsun. $S$'nin sonlu sayıdaki elemanı onu en çok bir $\varepsilon < \sin 15^\circ$ kadar hareket ettirir. Demek ki $\mathbb{Z}^2$, $\neq 0$ bir vektörü sabit bırakır. [@shalom1999] kaynağındaki sayı $\frac{1}{10}$'dur.
:::

::: solution exr:kazh-frobenius
*En iyi sayı.* $\mathbb{R}[G]$ üzerinde $\Delta$ ile çarpmanın matrisi simetriktir ve öbür taraftan çarpmalarla değişmelidir. $\varepsilon$, bu matrisin en küçük pozitif özdeğeri $\varepsilon_0$'dan büyük değilse $c = \Delta^2 - \varepsilon\Delta$'nın matrisi pozitif yarı tanımlıdır. Karekökü bu matrisin bir polinomudur, bu yüzden $\mathbb{R}[G]$'nin bir $q = q^*$ elemanıyla çarpmadır ve $c = q^*q$ olur. $\varepsilon > \varepsilon_0$ ise $c$'nin bu temsilde negatif bir özdeğeri vardır, dolayısıyla $c$ bir kareler toplamı değildir. Program $\varepsilon_0 = 1.835752$ verir.

Bunu elle kontrol edebiliriz. $a \mapsto 1$ olan ve $0$ ile $4 - 2 - 2\cos\frac{2\pi}{3} = 3$ veren temsillerin yanında, boyutu $3$ olan iki temsil vardır. Orada $a$, $\zeta = e^{2\pi i/7}$ ya da bunun tersi olmak üzere, elemanları $\zeta, \zeta^2, \zeta^4$ olan köşegen matristir ve $t$ koordinatların yerlerini değiştirir. Böylece $t + t^{-1} = J - I$ ve $\Delta = 5 - (C + J)$ olur; burada $C$, $j = 1, 2, 4$ için $2\cos\frac{2\pi j}{7}$ sayılarının köşegen matrisidir. Bu sayılar $h(y) = y^3 + y^2 - 2y - 1$ polinomunun kökleridir. $C + J$'nin karakteristik polinomu $h(y) - h'(y) = y^3 - 2y^2 - 4y + 1$'dir. En büyük kökü $3.164248$'dir ve $\varepsilon_0 = 5 - 3.164248$ olur.

*Sertifikalar.* `Certificate` fonksiyonu şunları verir:

| payda | $10^2$ | $10^3$ | $10^6$ |
|---|---|---|---|
| $\varepsilon'$ | 0.0864 | 1.6859 | 1.8348 |

Üçü de kesin kesirlerle yapılmış ispatlardır. Demek ki iki ondalık basamak bile (T) özelliğini ispatlar, ama zayıf bir sabitle. Sonlu bir grup bu özelliğe zaten sahiptir. Arama için bir programla birlikte aynı adımlar sonsuz gruplar için de işe yarar.
:::

::: solution exr:kazh-lean-gap
Eşitsizlik $\sqrt2 < \frac32$ eşitsizliğine denktir ve bu, $(\frac32)^2 = \frac94 > 2$ olduğundan geçerlidir.

```lean
theorem seven_generators_gap : (1 : ℝ) / 2 < 1 - √2 / 3 := by
  have h : √2 < 3 / 2 := (Real.sqrt_lt' (by norm_num)).mpr (by norm_num)
  linarith
```
:::
