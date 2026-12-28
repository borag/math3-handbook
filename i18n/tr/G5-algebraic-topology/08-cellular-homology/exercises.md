---
title: "Alıştırmalar"
source: content/G5-algebraic-topology/08-cellular-homology/exercises.md
source_hash: "666b8468"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:cell-power-map {level=1}
Bir $k$ tam sayısı için $S^1 \subseteq \mathbb{C}$ üzerinde $f_k(z) = z^k$ olsun.

1. $k \ge 1$ için $\deg f_k$'yi, @fig:cell-local-degree içindeki gibi, @lem:cell-local-sum ile bulun.
2. $k \le -1$ için $f_k$'yi, $r(z) = \bar{z}$ yansımasıyla $f_k = f_{-k} \circ r$ olarak yazın ve $\deg f_k$'yi @thm:cell-degree-properties ile bulun.
3. $\deg f_0$'ı ve $S f_k$ süspansiyonunun $S^2$ üzerindeki derecesini bulun.
:::

::: exercise exr:cell-platonic {level=1}
Bir düzgün çokyüzlünün yüzleri, $p, q \ge 3$ olmak üzere, her köşesinde $q$ tanesi buluşan düzgün $p$-genlerdir.

1. $2 E = p F = q V$ olduğunu gösterin.
2. Euler formülünü (@cor:cell-euler-polyhedra) kullanarak $\frac{1}{p} + \frac{1}{q} = \frac{1}{2} + \frac{1}{E}$ olduğunu gösterin.
3. Bütün $(p, q)$ ikililerini bulun ve @fig:cell-polyhedra içindeki sayıları kontrol edin.
:::

::: exercise exr:cell-s2-s1 {level=1}
$S^2 \times S^1$'e, $0$, $1$, $2$ ve $3$ boyutlarının her birinde bir hücresi olan çarpım yapısını verin.

1. Neden $d_1 = 0$ ve $d_2 = 0$ olduğunu açıklayın.
2. @sec:cell-computations kısmındaki yansıma argümanıyla $d_3 = 0$ olduğunu gösterin.
3. $H_k(S^2 \times S^1)$ ve $\chi(S^2 \times S^1)$'i yazın.
:::

::: exercise exr:cell-moore {level=1}
$k \ge 1$ olsun ve $X_k$, $z \mapsto z^k$ dönüşümüyle bir $2$-hücre yapıştırılmış çember olsun.

1. $X_k$'nin hücresel kompleksini ve homolojisini bulun.
2. Hangi $k$'ler için $X_k$, $\mathbb{R}P^2$'ye homeomorftur? Hangi $k$'ler için büzülebilirdir?
3. $\chi(X_k)$'yi bulun ve $X_k$ ile $X_l$'nin homolojilerinin yalnızca $k = l$ iken aynı olduğunu gösterin.
:::

::: exercise exr:cell-rp3 {level=2}
1. $H_*(\mathbb{R}P^3)$'ü @prop:cell-rpn ile ve bir kez daha $m = 2$ olan mercek uzaylarından hesaplayın.
2. $p \colon S^3 \to \mathbb{R}P^3$ bölüm dönüşümünün derecesinin, iki $H_3 \cong \mathbb{Z}$ grubunun üreteçleriyle, $\pm 2$ olduğunu gösterin. $\mathbb{R}P^3$'ün $\mathbb{R}P^3 / \mathbb{R}P^2 \cong S^3$ üzerine bir çökertmesinde @lem:cell-local-sum sonucunu ve @eq:cell-symmetric eşitliğini kullanın.
3. Aynı argümanın, $S^2 \to \mathbb{R}P^2$ ve ardından $\mathbb{R}P^2 / \mathbb{R}P^1$ üzerine çökertme için neden $0$ verdiğini açıklayın.
:::

::: exercise exr:cell-cpn-euler {level=2}
1. $\chi(\mathbb{C}P^n) = n + 1$ olduğunu hücrelerden ve Betti sayılarından gösterin.
2. Bir uzay üzerindeki her CW yapısı için $c_k \ge b_k$ olduğunu gösterin ve $\mathbb{C}P^n$ üzerindeki her CW yapısının en az $n + 1$ hücresi olduğu sonucunu çıkarın.
3. $n \ge 1$ için $\mathbb{R}P^n$ üzerindeki her CW yapısının en az iki hücresi olduğunu gösterin. $\mathbb{R}P^2$ üzerindeki bir yapının tam olarak iki hücresi olabilir mi?
:::

::: exercise exr:cell-even-sphere-fields {level=2}
$n$ çift olsun.

1. Her $f \colon S^n \to S^n$ dönüşümü için $f(x) = x$ ya da $f(x) = -x$ olan bir $x$ noktası bulunduğunu gösterin. @prop:cell-antipodal önermesini kullanın.
2. @prop:cell-hairy-ball önermesindeki gibi, $S^n$'nin sıfırı olmayan sürekli bir teğet alanı olmadığı sonucunu çıkarın.
3. Sabit noktası olmayan bir $S^n \to S^n$ dönüşümü ve $f(x) = -x$ olan hiçbir $x$ noktası bulunmayan bir dönüşüm bulun.
:::

::: exercise exr:cell-covering-euler {level=2}
1. @prop:cell-covering-euler önermesini $S^{2n} \to \mathbb{R}P^{2n}$ örtüsü için kontrol edin. $\mathbb{R}P^{2n}$ sonlu bir CW kompleksini $k$ yaprakla örtüyorsa $k = 1$ olduğunu gösterin.
2. $M_g$, $N_h$'yi $k$ yaprakla örtsün. $2 - 2 g = k (2 - h)$ olduğunu gösterin ve $k = 2$ ise $g = h - 1$ olduğu sonucunu çıkarın. Formül $h = 2$ için neye izin verir?
3. $F_2$ serbest grubunda indeksi $3$ olan bir alt grubun rankını bulun ve onu gerçekleyen bir Schreier çizgesi çizin.
:::

::: exercise exr:cell-surface-degree {level=2}
$T^2 = S^1 \times S^1$, bir köşeli, iki ayrıtlı ve bir $2$-hücreli çarpım yapısını taşısın ve $k$ ve $l$ tam sayıları için $f(z, w) = (z^k, w^l)$ olsun.

1. $f$'nin hücresel olduğunu gösterin.
2. İki tarafta da @prop:cell-surfaces önermesindeki $[T^2]$ üreteciyle, $f$'nin derecesinin $k l$ olduğunu gösterin. $f_2$ zincir dönüşümünü ve açık $2$-hücre üzerindeki yerel dereceleri kullanın.
3. Simidin her dereceden kendisine bir dönüşümü olduğu, buna karşılık her $S^2 \to T^2$ dönüşümünün derecesinin $0$ olduğu sonucunu çıkarın.
:::

::: exercise exr:cell-lean-rank-nullity {level=2 lean=true}
@thm:cell-euler-invariance ispatı her derecede $c_k = z_k + r_k$'yi kullanır. $\mathbb{Q}$ üzerinde rank-sıfırlık teoremini, sonra da boyutların tam sayı olduğu ve görüntüye göre bölüm uzayının göründüğü biçimi Lean'de ispatlayın.

```lean
import Mathlib.LinearAlgebra.FiniteDimensional.Lemmas

open Module

example {V W : Type*} [AddCommGroup V] [Module ℚ V] [AddCommGroup W] [Module ℚ W]
    [FiniteDimensional ℚ V] (f : V →ₗ[ℚ] W) :
    finrank ℚ (LinearMap.range f) + finrank ℚ (LinearMap.ker f) = finrank ℚ V := by
  sorry

example {V W : Type*} [AddCommGroup V] [Module ℚ V] [AddCommGroup W] [Module ℚ W]
    [FiniteDimensional ℚ V] [FiniteDimensional ℚ W] (f : V →ₗ[ℚ] W) :
    (finrank ℚ W : ℤ) - finrank ℚ V =
      (finrank ℚ (W ⧸ LinearMap.range f) : ℤ) - finrank ℚ (LinearMap.ker f) := by
  sorry
```
:::

::: lean exr:cell-lean-rank-nullity
:::

::: exercise exr:cell-compute-projective {level=2 compute=true}
`examples/G5/cellular/cellular.go` dosyasındaki `RPn`, `CPn`, `Homology`, `EulerCells` ve `EulerBetti` fonksiyonlarını kullanın.

1. $n \le 10$ için $\mathbb{R}P^n$ ve $\mathbb{C}P^n$'nin sınır matrislerini ve homolojisini yazdırın ve @prop:cell-rpn ile @prop:cell-cpn önermelerini kontrol edin.
2. $\chi(\mathbb{R}P^n)$'nin $n$ çift iken $1$, $n$ tek iken $0$ olduğunu iki fonksiyonla da kontrol edin.
3. `Product` ile $H_*(\mathbb{R}P^2 \times \mathbb{R}P^2)$'yi hesaplayın. Betti sayılarının neden bir noktanınkiler olduğunu ve neden $\chi = 1 = \chi(\mathbb{R}P^2)^2$ olduğunu açıklayın.
:::

::: exercise exr:cell-compute-polytopes {level=2 compute=true}
Dışbükey bir politopun $f_0, \ldots, f_{d-1}$ yüz sayılarını alan ve @eq:cell-euler-poincare eşitliğindeki alterne toplamı döndüren bir fonksiyon yazın.

1. Onu beş Platon cisminde ve $d \le 8$ için $d$-simplekste, $d$-küpte ve $d$ boyutlu çapraz politopta kontrol edin. $d$-küp için $f_k = 2^{d-k} \binom{d}{k}$, $d$-simpleks için $f_k = \binom{d+1}{k+1}$'dir.
2. Onu $4$ boyutlu düzgün politoplardan, yüz sayıları $(24, 96, 96, 24)$, $(120, 720, 1200, 600)$ ve $(600, 1200, 720, 120)$ olanlarda kontrol edin.
3. Formülü $d$-küp ve $d$-simpleks için binom teoremiyle ispatlayın.
:::

::: exercise exr:cell-cellular-proof {level=3}
Bu alıştırma @thm:cell-cellular-singular teoremini tamamlar.

1. $f \colon X \to Y$ hücresel bir dönüşüm olsun. $H^{\mathrm{CW}}_n \cong H_n$ izomorfizmasının, $f$'nin indüklediği dönüşümlerle değişmeli olduğunu gösterin. $H_n(X^{n+1}) \cong H_n(X)$ için @lem:cell-skeleta lemmasının 3. maddesini kullanarak, ispattaki dört izomorfizmanın her birini, boyutu ne olursa olsun her $X$ için kontrol edin.
2. Bir Delta kompleksinin, hücreleri simplekslerinin hücreleri olan hücresel kompleksinin, üreteçlerin işaretleri farkıyla, Bölüm 6'daki simpleksel zincir kompleksi olduğunu gösterin.
:::

::: exercise exr:cell-antipodal-proof {level=3}
Bu alıştırma @prop:cell-antipodal önermesinin 1. maddesini hücrelerle, $n$ üzerinde tümevarımla ispatlar. $S^n$'ye, her $k \le n$ boyutunda $e^k_+$ ve $e^k_-$ olmak üzere iki hücresi olan yapıyı verin; bunlar $S^k \subseteq S^n$'nin açık üst ve alt yarım küreleridir. $D^k$ üzerinde $\Phi_\pm(y) = (y, \pm \sqrt{1 - |y|^2})$ olsun.

1. $k$ boyutlu iki hücrenin de $S^{k-1}$'in birim dönüşümüyle yapıştırıldığını, dolayısıyla $d(e^k_+) = d(e^k_-)$ olduğunu gösterin. $k \ge 1$ için $z_k = e^k_+ - e^k_-$'nin $k$ dereceli çevrimleri ürettiğini gösterin.
2. $a$ antipodal dönüşümünün hücresel olduğunu ve $a \circ \Phi_+ = \Phi_- \circ (-\mathrm{id}_{D^k})$ olduğunu gösterin.
3. $S^{k-1}$ üzerinde $\deg a = (-1)^k$ tümevarım varsayımını kullanarak $a_k(e^k_+) = (-1)^k e^k_-$ ve $a_k(e^k_-) = (-1)^k e^k_+$ olduğunu gösterin.
4. $a$'nın $z_n$ üzerinde $(-1)^{n+1}$ ile etki ettiği sonucunu çıkarın ve ispatı bitirin.
:::

::: exercise exr:cell-lens {level=3}
$L$, @prop:cw-lens önermesindeki, boyutu $2 n - 1$ olan mercek uzayı olsun.

1. @prop:cw-lens önermesinin 3. maddesini kullanarak $2 \le k \le n$ için $d_{2k-1} = 0$ olduğunu gösterin. $u \le 0$ ve $u \ge 0$ yarım küreleri, biri $\rho$ dönmesinden sonra olmak üzere, $(2k - 2)$-hücre üzerine gider ve $u \mapsto -u$ yansıması onların yerlerini değiştirir.
2. $L(m, r)$'nin ve $m = 3$ olan $5$ boyutlu mercek uzayının homolojisini yazın.
3. $L(m, r)$ ile $\mathbb{R}P^3$'ün homolojilerinin yalnızca $m = 2$ için aynı olduğunu ve $L(m, r)$'nin hiçbir zaman $S^3$'e homotopi denk olmadığını gösterin.
:::

::: exercise exr:cell-free-action {level=3}
$G$, $S^{2n}$ üzerinde homeomorfizmalarla serbest etki eden bir grup olsun; yani her $g \neq 1$ ve her $x$ için $g(x) \neq x$ olsun.

1. $g \mapsto \deg g$'nin bir $G \to \{ \pm 1 \}$ homomorfizması olduğunu gösterin.
2. @prop:cell-antipodal önermesinin 2. maddesini kullanarak bu homomorfizmanın birebir olduğunu gösterin. $G$'nin mertebesinin $1$ ya da $2$ olduğu sonucunu çıkarın.
3. $G$ sonlu, etki bir örtü uzayı etkisi ve yörünge uzayı sonlu bir CW kompleksi ise, @prop:cell-covering-euler ve $S^{2n}/G$ yörünge uzayıyla $|G| \le 2$ olduğunu bir kez daha gösterin.
4. Her sonlu devirli grubun $S^{2n-1}$ üzerinde serbest etki ettiğini gösterin.
:::

::: exercise exr:cell-hopf1927 {level=4 source=hopf1927}
Hopf'un 1927 tarihli makalesi indeks toplamını her boyuttaki manifoldlar üzerindeki vektör alanlarına genişletir. Bu alıştırma tek bir alanı kontrol eder. $n \ge 2$ olsun ve $\sigma \colon S^n \setminus \{ N \} \to \mathbb{R}^n$, $N$ kuzey kutbundan stereografik izdüşüm olsun.

1. $e$, $\mathbb{R}^n$'nin bir birim vektörü olsun. $S^n \setminus \{ N \}$ üzerindeki $v = (d \sigma)^{-1} e$ alanının $v(N) = 0$ ile $S^n$'ye sürekli olarak genişlediğini ve $N$'nin onun tek sıfırı olduğunu gösterin.
2. $N$ yakınında, $x = \sigma(p)$ olmak üzere, $w = x / |x|^2$ haritasını kullanın. $u \in S^{n-1}$ ve $t > 0$ küçük olmak üzere, alanın orada $w = t u$ noktasında $e - 2 (u \cdot e) u$ yönünü gösterdiğini gösterin.
3. $S^{n-1}$ üzerinde $g(u) = e - 2 (u \cdot e) u$ olsun. $g(u) = g(-u)$ olduğunu, $-e$'nin tam olarak $\pm e$ olmak üzere iki ters görüntüsü olduğunu ve $g$'nin derecesinin $\pm (1 + (-1)^n)$ olduğunu gösterin. @eq:cell-symmetric eşitliğini ve @prop:cell-antipodal önermesini kullanın.
4. $v$'nin sıfırının indeksinin, Hopf'un teoremine uygun olarak, $\pm \chi(S^n)$ olduğu sonucuna varın ve $n = 2$ için @fig:cell-hairy-ball ile karşılaştırın.
:::

::: exercise exr:cell-whitehead1949 {level=4 source=whitehead1949}
Whitehead, CW komplekslerine adlarını, hücrelere bölünmüş bir uzay üzerindeki iki koşuldan verdi. Her hücrenin kapanışı yalnızca sonlu sayıda hücreyle kesişir; bu *kapanış sonluluğu*dur. Bir küme, her kapalı hücreyle kesişimi kapalı bir küme olduğunda kapalıdır; bu *zayıf topoloji*dir.

1. @def:cw-complex tanımındaki anlamda bir CW kompleksinin iki özelliği de taşıdığını gösterin. @thm:cw-compact-finite teoremini ve @lem:cw-topology lemmasının 3. maddesini kullanın.
2. $Y$, $m \ge 1$ için $0$'dan $\mathbb{R}^2$'nin $(1, 1/m)$ noktalarına giden doğru parçalarının, $\mathbb{R}^2$'nin alt uzay topolojisiyle birleşimi olsun. Onu $0$ köşesine, uç noktalara ve açık doğru parçalarına bölün. Kapanışı sonlu olduğunu gösterin. $B$, her $m$ için, $m$-inci doğru parçasının $0$'dan $1/m$ uzaklıktaki noktasını içersin. $B$'nin her kapalı hücreyle kesişiminin kapalı bir küme olduğunu, ama $B$'nin $Y$'de kapalı olmadığını gösterin.
3. $D^2$ diskini açık diske ve her biri bir $0$-hücre olan $S^1$ noktalarına bölün. Zayıf topolojinin sağlandığını ve kapanış sonluluğunun sağlanmadığını gösterin. $0$-hücrelerin birleşiminin $H_0$ grubunun $\mathbb{Z}$ olduğunu, dolayısıyla @lem:cell-skeleta lemmasının bu bölme için geçerli olmadığını gösterin.
:::
