---
title: Çözümler
source: content/G9-differential-topology/04-oriented-intersection/solutions.md
source_hash: "72224fad"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:oint-opening
1. Yukarı doğru bir geçiş $+1$, aşağı doğru bir geçiş $-1$ sayılır. O hâlde eğri saat yönünün tersine $4 - 1 = 3$ kez dolanır.
2. Parite ayırt edemez. Küçük bir değişiklikten sonra $z^2$'nin iki sıfırı, $(x^2, y)$'nin ise iki sıfırı vardır ya da hiç sıfırı yoktur, bu yüzden her iki sayı da çifttir. Dönüş sayıları $2$ ve $0$'dır ve bunlar farklıdır.
3. Sayım, dönüşlerin toplamıdır. $z^2 - \varepsilon$ için bu toplam, $\varepsilon$'un her iki işareti için de $1 + 1 = 2$'dir. $(x^2 - \varepsilon, y)$ için iki sıfır varken $1 - 1 = 0$, sıfır yokken $0$'dır.
:::

::: answer chk:oint-orientation
1. Önce $T_xX$'in tabanı, sonra $\mathbf{e}_3$ gelir. $(\mathbf{e}_2, \mathbf{e}_1, \mathbf{e}_3)$'ün determinantı $-1$'dir, bu yüzden işaret $-1$'dir.
2. $H$ tümleyeni yönlendirmesini $Z$'den alır, bu yüzden aynı kalır. $T_xX = H \oplus T_xW$ gereğince $W$'nin oku ters döner. O hâlde noktanın $\partial W$ içindeki işareti $+1$'dir. $\partial X$ sınırı da yönlendirmesini değiştirir, bu yüzden $(\partial f)^{-1}(Z)$ içindeki işaret $-1$'dir.
3. Dışarı doğru vektör $-\mathbf{e}_2$'dir ve $(-\mathbf{e}_2, \mathbf{e}_1)$ pozitiftir. O hâlde $x$ ekseni, yarı düzlem solunda kalacak şekilde $\mathbf{e}_1$ yönünde ilerler.
:::

::: answer chk:oint-number
1. Derece üç işaretin toplamıdır, bu yüzden $3$, $1$, $-1$ ya da $-3$'tür.
2. Boyut $4$ iken çarpan $(-1)^{2 \cdot 2} = 1$'dir, bu yüzden sayılar eşittir. Bir yüzeydeki iki eğri için çarpan $(-1)^{1 \cdot 1} = -1$'dir, bu yüzden sayılar ters işaretlidir.
3. Yönlendirilmiş sınır, dış çember eksi iki iç çemberdir. @thm:oint-boundary gereğince $2 - 5 - d = 0$, dolayısıyla $d = -3$ olur. O zaman @thm:oint-hopf-degree gereğince $u$ genişler.
:::

::: answer chk:oint-hopf
1. $S^n$'nin antipodal dönüşümünün derecesi $(-1)^{n+1}$'dir. $n = 3$ için bu $1$'dir, bu yüzden dönüşüm özdeşliğe homotoptur. $n = 2$ için $-1$'dir, bu yüzden dönüşüm özdeşliğe homotop değildir.
2. $p$ ve $q$ iki delikteki noktalar olsun ve $u(z) = (z - p)(z - q)/|(z - p)(z - q)|$ olsun. Bu, $W$ üzerinde bir dönüşümdür. Saat yönünün tersi yönle derecesi dış çember üzerinde $2$, her iç çember üzerinde $1$'dir.
3. Sıfırlar hareket ederken. $n = 1$ için, iki ya da daha fazla nokta varsa, $f^{-1}(b)$'nin noktaları çıkarılmış çember bağlantılı değildir. Ayrıca bir doğru üzerindeki noktalar birbirini geçemez. Bu yüzden @prop:trnv-complement ve @lem:oint-move-points için $n \geq 2$ gerekir. $S^0 \to S^0$ dönüşümleri için iddia doğrudur ama tümevarımı oradan başlatamayız.
:::

::: answer chk:oint-index
1. $-V$ alanının yönü $-v/|v|$'dir, yani ardından $S^{m-1}$'in antipodal dönüşümü uygulanır. Bunun derecesi $(-1)^m$'dir. O hâlde indis $(-1)^m i$'dir.
2. İndislerin toplamı, $z^3$'ün çember üzerindeki derecesidir ve bu $3$'tür. Yozlaşmamış her sıfırın indisi $\pm 1$'dir, bu yüzden en az üç sıfır vardır. $c > 0$ olmak üzere $F(z) = z^3 - c(1 - |z|^2)$ alanının tam olarak üç sıfırı vardır. Bir sıfırda $z^3 = c(1 - |z|^2) > 0$ olur, dolayısıyla $r^3 = c(1 - r^2)$ eşitliğini sağlayan biricik $r \in (0, 1)$ ile $z = r e^{2\pi ij/3}$ olur. $z = r$'de türev $(a, b) \mapsto (3r^2a + 2cra, \, 3r^2b)$ dönüşümüdür ve determinantı pozitiftir. $F(e^{2\pi i/3}z) = F(z)$ olduğu için diğer iki sıfır da bir dönme farkıyla aynıdır.
3. $-w^2 \cdot w^{-2} \, \partial_w = -\partial_w$ elde ederiz. Bu alanın $w = 0$'da sıfırı yoktur. O hâlde $z^2 \partial_z$ alanı bütün küreye devam eder ve tek sıfırı, indisi $2 = \chi(S^2)$ olan $0$'dır.
:::

::: answer chk:oint-duality
1. Şimdi $s = 0$'dır ve kapalı bir $0$-form $\omega$ her bileşen üzerinde sabittir. İşareti $+1$ olan bir $p$ noktası için kural $\omega(p) = \int_M \eta_S \, \omega$ olur. O hâlde $\eta_S$'nin $p$'nin bileşeni üzerindeki integrali $1$'dir.
2. $x$, $S^1 = \mathbb{R}/\mathbb{Z}$'nin koordinatı, $\sigma$ da $S^2$'nin alan formu olsun. Sınıflar $\eta_S$ için $\pm \sigma/4\pi$, $\eta_T$ için $\pm dx$'tir. O hâlde $S \cdot T = \int_S \eta_T = \pm 1$ olur. Çarpım yönlendirmeleriyle bütün işaretler $+1$'dir.
3. Yalnızca bir çarpım olan $E_{R_0}$. $m \neq 0$ için Euler sayısı $m \neq 0$'dır, bu yüzden her kesitin bir sıfırı vardır.
:::

::: answer chk:oint-poincare-hopf
1. Toplam $-2$'dir, bu yüzden $\chi = -2$ olur. Yüzey bağlantılıysa, cinsi $2$ olan yönlendirilmiş yüzeydir ya da dört projektif düzlemin bağlantılı toplamıdır.
2. İndisler $0$'da $1$, $\frac{1}{2}$'de $-1$'dir ve $\chi(S^1) = 0$'dır. $\theta_{-t}$ için iki sabit noktadaki işaretler $1$ ve $-1$'dir ve $L(\theta_{-t}) = L(\mathrm{id}) = 0$ olur.
3. Lefschetz sayısı $1 + \deg f$'dir. Derece $1$ için bu $2$'dir, bu yüzden @thm:lef-lefschetz gereğince bir sabit nokta vardır. Antipodal dönüşümün derecesi $-1$'dir ve sabit noktası yoktur.
:::

::: answer chk:oint-linking
1. $0$'dır. $L$'yi düzleme dik doğrultuda düzlemin dışına kaldırın. Eğriler ayrık kalır ve o zaman $K$ ile sınırlanan disk $L$ ile kesişmez.
2. Çarpan $(-1)^{(k+1)^2}$'dir. O hâlde sıra, ancak ve ancak $k$ çift ise önemlidir.
3. $L$ birim diskin içinden yukarı doğru üç kez geçer, bu yüzden $K$ saat yönünün tersine ilerliyorsa $\operatorname{lk}(K, L) = 3$ olur. $K$'nin yönü ters çevrilince $\operatorname{lk}(-K, L) = -3$ elde edilir.
:::

::: answer chk:oint-computing
1. Her iki yön de değişirse @eq:oint-crossing-sign içindeki her iki çarpan işaret değiştirir, bu yüzden geçiş pozitif kalır. Biri değişirse geçiş negatif olur. Aşağıdan bakınca üstteki ve alttaki eğri yer değiştirir, $z$ ekseninin yönü de değişir. Her ikisi de işareti değiştirir, bu yüzden geçiş pozitif kalır.
2. $K$'nin üstte olduğu geçişler üzerinden işaretlerin toplamı da $L$'nin üstte olduğu geçişler üzerinden toplam da $\operatorname{lk}(K, L)$'dir. $r$ tane işaretin toplamının paritesi $r$'nin paritesidir. O hâlde iki geçiş sayısının paritesi aynıdır ve toplamları çifttir.
3. $\operatorname{sign} Q(1) - \operatorname{sign} Q(0) = 1 - 1 = 0$ verir. Bu doğrudur, çünkü ok birinci bölgede kalır ve $x$ eksenini geçmez.
:::

## Alıştırmalar

::: solution exr:oint-sine
1. Her geçiş bir $x = n\pi$ noktasındadır. Teğet vektörler $X$ için $(1, \cos n\pi)$, $Z$ için $(1, 0)$'dır. Determinant $-\cos n\pi = (-1)^{n+1}$'dir. O hâlde işaret, grafiğin yukarı gittiği yerde $-1$, aşağı gittiği yerde $+1$'dir.
2. Geçişler $-3 \leq n \leq 3$ olanlardır. Bunların dördünde $n$ tek, üçünde $n$ çifttir, bu yüzden toplam $4 - 3 = 1$'dir. Bu parça kapalı bir eğri değildir ve uç noktaları vardır, bu yüzden @thm:oint-homotopy ona uygulanmaz. İşaretler grafik boyunca dönüşümlü olarak değişir, bu yüzden toplamları $-1$, $0$ ya da $1$'dir.
:::

::: solution exr:oint-double
1. $z = x + iy$ ile alan $z^2$'dir. $e^{is}$'de açısı $2s$'dir, bu yüzden indis $2$'dir.
2. Alan $z^2 - \varepsilon$'dur. Sıfırlar $\varepsilon > 0$ için $(\pm\sqrt{\varepsilon}, 0)$, $\varepsilon < 0$ için $(0, \pm\sqrt{-\varepsilon})$'dur. Türev $\begin{pmatrix} 2x & -2y \\ 2y & 2x \end{pmatrix}$ matrisidir ve determinantı $4(x^2 + y^2) > 0$'dır. O hâlde her iki sıfırın da indisi $1$'dir ve toplam, madde 1'deki gibi $2$'dir.
:::

::: solution exr:oint-gradients
1. $xy$'nin gradyanı $(y, x)$'tir. Doğrusaldır ve determinantı $-1$'dir, bu yüzden indis $-1$'dir. $x^3 - 3xy^2$'nin gradyanı $(3x^2 - 3y^2, -6xy) = 3\bar{z}^2$'dir, bu yüzden indis $-2$'dir.
2. $f = \operatorname{Re} z^n$ olsun. Cauchy-Riemann denklemleri gereğince karmaşık türev $n z^{n-1} = f_x - i f_y$'dir. O hâlde $f_x + i f_y = n\bar{z}^{n-1}$ olur. @ex:oint-powers gereğince indis $1 - n$'dir.
3. Birim çember üzerinde $f = \cos ns$ olur. $f$, $n$ tane yay üzerinde negatiftir, bu yüzden $\mathbf{0}$'dan $n$ vadi aşağı iner ve $n$ sırt yukarı çıkar. İndis, $1$ eksi vadi sayısıdır. $n = 2$ için bu, sıradan bir eyerdir.
:::

::: solution exr:oint-square-plus-one
1. Her iki uçta $w = 1/z$ ile dönüşüm $w \mapsto w^2/(1 + w^2)$ olur ve bu $0$ yakınında pürüzsüzdür. $0$'ın ters görüntüleri $\pm i$'dir. Oradaki türev $2z \neq 0$ ile çarpmadır ve gerçek determinantı $|2z|^2 > 0$'dır. O hâlde derece $2$'dir.
2. Dönüşüm, $f$ ve ardından karmaşık eşlenik almadır; karmaşık eşlenik almanın küre üzerindeki derecesi $-1$'dir. O hâlde derece $-2$'dir.
3. $\infty$ noktası sabittir ve $w$ koordinatında $df = 0$'dır. O hâlde $\det(1 - df) = 1$ olur. Diğer sabit noktalar $z^2 - z + 1 = 0$ denklemini sağlar, dolayısıyla $z = (1 \pm i\sqrt{3})/2$ olur. Orada $1 - df$, $1 - 2z = \mp i\sqrt{3}$ ile çarpmadır ve determinantı $3 > 0$'dır. İşaretlerin toplamı $3$'tür ve $L(f) = 1 + \deg f = 3$ olur.
:::

::: solution exr:oint-lean-index
Çember üzerinde $z \neq 0$'dır, bu yüzden her $k$ tam sayısı için $(z^k)'/z^k = kz^{k-1}/z^k = k/z$ olur. $1/z$'nin çember üzerindeki integrali $2\pi i$'dir.

```lean
import Mathlib.MeasureTheory.Integral.CircleIntegral
import Mathlib.Analysis.Calculus.Deriv.ZPow

open Complex Real

example (k : ℤ) (R : ℝ) (hR : 0 < R) :
    (2 * π * I)⁻¹ * ∮ z in C(0, R), deriv (fun w : ℂ => w ^ k) z / z ^ k = k := by
  have h : ∀ z ∈ Metric.sphere (0 : ℂ) R,
      deriv (fun w : ℂ => w ^ k) z / z ^ k = k * (z - 0)⁻¹ := by
    intro z hz
    have hz0 : z ≠ 0 := by
      rintro rfl
      simp [hR.ne] at hz
    rw [deriv_zpow, zpow_sub_one₀ hz0, sub_zero]
    field_simp
  rw [circleIntegral.integral_congr hR.le h, circleIntegral.integral_const_mul,
    circleIntegral.integral_sub_center_inv 0 hR.ne']
  field_simp
```
:::

::: solution exr:oint-circle-self
1. Yüzey ve $C$ yönlendirilmiştir, bu yüzden $C$'nin normal demeti yönlendirilmiş bir doğru demetidir ve bir birim kesiti vardır. @lem:trnv-compact-tube gereğince $C$'nin bir komşuluğu $C \times (-1, 1)$'dir ve burada $C = C \times \{0\}$ olur. $C \times \{\frac{1}{2}\}$ eğrisi $C$'ye homotoptur ve onunla kesişmez. O hâlde $C \cdot C = 0$ olur.
2. $N \setminus C$ bağlantılı olsun. $C$'yi $+1$ işaretiyle bir kez geçen kısa bir yay alın ve uçlarını $N \setminus C$ içindeki bir yolla birleştirin. Bu, tek bir geçişi olan bir ilmektir, bu yüzden $I(f, C) = 1$ olur.
   Şimdi $N \setminus C$ bağlantılı olmasın. $N$ bağlantılı olduğu için her bileşen tüpün noktalarını içerir. $C \times (0, 1)$ ve $C \times (-1, 0)$ yanlarının ikisi de bağlantılıdır. O hâlde her yan için bir tane olmak üzere tam olarak iki bileşen, $U_+$ ve $U_-$, vardır. $C$'ye transversal olan bir $f$ ilmeği, işaretlerden birini taşıyan geçişlerde $U_-$'den $U_+$'ya geçer, diğer işareti taşıyan geçişlerde geri döner. Bunlar ilmek boyunca dönüşümlü olarak gelir, bu yüzden $I(f, C) = 0$ olur.
:::

::: solution exr:oint-symmetry-linear
1. $D$, ters görüntü yönlendirmesiyle $A \cap B$ uzayı olsun ve bir $\epsilon$ işaretiyle $B \cap A = \epsilon D$ olsun. Tanım gereğince $D$'nin $A$ içinde, $H \oplus B = V$ ve $A = H \oplus D$ olacak şekilde yönlendirilmiş bir $H$ tümleyeni vardır. Aynı şekilde $B$ içinde, $H' \oplus A = V$ ve $B = H' \oplus \epsilon D$ olacak şekilde bir $H'$ vardır. Burada $\dim H = \beta$ ve $\dim H' = \alpha$'dır. Dolayısıyla şunlar geçerlidir:
$$ V = H \oplus B = H \oplus H' \oplus \epsilon D , \qquad V = H' \oplus A = H' \oplus H \oplus D . $$
@eq:oint-swap gereğince $\epsilon = (-1)^{\alpha\beta}$ olur.
2. O zaman $D$ işaretli bir noktadır, $\dim A = \beta$ ve $\dim B = \alpha$'dır. Bu, madde 3'teki $Z \cdot S = (-1)^{pq} S \cdot Z$ kuralının bir geçişteki hâlidir.
3. $A \cap B$ için $B$'nin normal vektörü $\mathbf{e}_1$'dir, çünkü $(\mathbf{e}_1, \mathbf{e}_2, \mathbf{e}_3)$ pozitiftir. Bu vektör $A$'dadır ve $(\mathbf{e}_1, \mathbf{e}_2)$, $A$'da pozitiftir. O hâlde $A \cap B$'nin yönü $\mathbf{e}_2$'dir. $B \cap A$ için $A$'nın normal vektörü $\mathbf{e}_3$'tür, çünkü $(\mathbf{e}_3, \mathbf{e}_1, \mathbf{e}_2)$ pozitiftir. $B$'de $(\mathbf{e}_3, -\mathbf{e}_2)$ tabanı pozitiftir, bu yüzden yön $-\mathbf{e}_2$'dir. Bu, $(-1)^{1 \cdot 1}$ ile uyuşur.
:::

::: solution exr:oint-outward-ball
1. $\mathbf{x} \in \partial D$ ve $t \in [0, 1]$ için $(1 - t)V(\mathbf{x}) + t\mathbf{x}$ vektörünün $\mathbf{x}$ ile çarpımı pozitiftir. O hâlde bu vektör $\mathbf{0}$ değildir ve $V/|V|$, $\partial D$ üzerinde özdeşliğe homotoptur. Derece $1$'dir. $V$'nin sıfırı olmasaydı $V/|V|$, $D$'ye genişlerdi ve @thm:oint-boundary gereğince derece $0$ olurdu.
2. $t < 1$ için $(1 - t)V(\mathbf{x}) + t\mathbf{x}$ vektörü yalnızca $c = t/(1 - t) \geq 0$ ile $V(\mathbf{x}) = -c\mathbf{x}$ ise $\mathbf{0}$ olur. O hâlde madde 1'deki homotopi bu daha zayıf koşul altında da vardır.
3. $V(\mathbf{x}) = \mathbf{x} - f(\mathbf{x})$ olsun. $\partial D$'nin bir noktasında $c \geq 0$ ile $V(\mathbf{x}) = -c\mathbf{x}$ ise $f(\mathbf{x}) = (1 + c)\mathbf{x}$ olur. $|f(\mathbf{x})| \leq 1$ olduğu için $c = 0$'dır ve $\mathbf{x}$ bir sabit noktadır. Diğer durumda madde 2 gereğince $V$'nin bir sıfırı vardır ve bu bir sabit noktadır.
4. @lem:oint-direction gereğince toplam, sınır üzerindeki derecedir ve bu $1$'dir.
:::

::: solution exr:oint-hairy-sphere
1. Sıfırı olmayan bir alanın sonlu sayıda, yani $0$ tane sıfırı vardır ve bunlar üzerinden toplam $0$'dır. Ama $\chi(S^{2n}) = 2$'dir.
2. $\mathbb{C}$ üzerinde sabit $\partial_z$ alanını alın. @chk:oint-index içindeki kural gereğince bu alan $w = 1/z$ koordinatında $-w^2 \partial_w$ olur. O hâlde $S^2$'ye, $\infty$'da indisi $2$ olan tek bir sıfırla devam eder.
3. Her iki durumda da hayır. İndisi olan bir sıfır yalıtılmıştır, bu yüzden sonlu sayıda sıfır vardır. Toplamlar birinci durumda $\leq 0$ olan bir sayı, ikincisinde $3$ olurdu, ama toplam $2$'dir.
:::

::: solution exr:oint-product-field
1. $(\theta, u)$'da birinci çarpanın $\partial_\theta$ birim vektörünü alın. Bunun sıfırı yoktur.
2. Her iki boyut da pozitif olsun. @thm:oint-hopf-field ispatı, yalnızca yozlaşmamış sıfırları olan $V$ ve $W$ alanlarını verir. $(V, W)$ alanı ancak ve ancak sıfırların $(p, q)$ ikililerinde $\mathbf{0}$ olur. Oradaki türev $\begin{pmatrix} dV_p & 0 \\ 0 & dW_q \end{pmatrix}$'dir, bu yüzden indis, indislerin çarpımıdır. Bütün ikililer üzerinden toplam, iki toplamın çarpımıdır. Bir çarpanın boyutu $0$ ise formül diğer çarpanın kopyalarını sayar.
3. Evet. Madde 2 gereğince $\chi(M)\chi(N) = 0$'dır, bu yüzden bir çarpanın Euler karakteristiği $0$'dır. Bu çarpanın boyutu pozitiftir ve @thm:oint-hopf-field gereğince sıfırı olmayan bir alanı vardır.
:::

::: solution exr:oint-link-direction
1. $K$'nin yönünü ters çevirmek $K \times L$'nin yönlendirmesini değiştirir, bu yüzden derece işaret değiştirir. Aynısı $L$ için de geçerlidir. Her ikisi de değişirse sayı aynı kalır.
2. $\rho$ dönüşümü, doğrusal kısmı $R$'nin determinantı $-1$ olan bir izometridir. $\rho(x)$'ten $\rho(y)$'ye yön $R\lambda(x, y)$'dir. $R \colon S^2 \to S^2$ dönüşümünün derecesi $-1$'dir, bu yüzden kenetlenme sayısı işaret değiştirir.
3. Hareket sırasında $K$ ve $L$'nin görüntüleri ayrık kalır, bu yüzden kenetlenme sayısı değişmez. Madde 2 ile $\operatorname{lk}(K, L) = -\operatorname{lk}(K, L)$ olur. O hâlde sayı $0$'dır. Örneğin Hopf halkası bu yönlerle ayna görüntüsüne hareket ettirilemez.
:::

::: solution exr:oint-surface-sphere
1. @lem:oint-degree-homology gereğince integral $4\pi \deg f$'dir. @thm:oint-hopf-degree madde 2 gereğince $f$, ancak ve ancak $\deg f = 0$ ise sabit bir dönüşüme homotoptur.
2. $V(x)$ vektörü $\mathbf{v}$'nin $n(x)$'e dik olan kısmıdır, bu yüzden $\Sigma$'ya teğettir. Ancak ve ancak $n(x) = \pm\mathbf{v}$ ise $\mathbf{0}$ olur. Böyle bir noktada $\mathbf{v} \cdot n$'nin $\Sigma$ üzerinde bir maksimumu ya da minimumu vardır, bu yüzden türevi $0$'dır. Dolayısıyla $dV = -(\mathbf{v} \cdot n) \, dn = \mp dn$ olur. Bu, $T_x\Sigma$'nın bir endomorfizmasıdır. $T_x\Sigma$ ve $T_{n(x)}S^2$ uzayları aynı yönlendirmeyle aynı düzlemdir, çünkü her iki durumda da önce $n(x)$ gelir. Boyut $2$'dir, bu yüzden $\det(\mp dn) = \det dn$ olur. $\pm\mathbf{v}$ regüler değerler olduğu için bu $0$ değildir. O hâlde sıfırlar yozlaşmamıştır ve indis, $x$'in $n$ altındaki bir ters görüntü olarak işaretidir. $\mathbf{v}$ üzerindeki noktaların toplamı $\deg n$'dir, $-\mathbf{v}$ üzerindeki noktalarınki de öyledir. @thm:oint-poincare-hopf gereğince $2 \deg n = \chi(\Sigma)$ olur.
3. Ancak ve ancak $\deg n = 0$ ise, yani $\chi(\Sigma) = 0$ ise. Bu, her gömme için simidin durumudur.
:::

::: solution exr:oint-gauss-random
1. Aşağıdaki iki fonksiyon eğrileri ve çokgenleri oluşturur. `Linking` ve `Gauss` fonksiyonları Kısım 4.9'daki ve dosyasındaki fonksiyonlardır. $1833$ tohumu ve $200$ köşeli çokgenler için kenetlenme sayısı $32$ çiftte $0$, $9$ çiftte $1$, $8$ çiftte $-1$ ve bir çiftte $2$'dir. Her eğri üzerinde $400$ nokta için integralin en büyük hatası $2 \cdot 10^{-7}$'dir.

```go file=examples/G9/index/index_test.go region=random
// fourier returns a random closed curve with the frequencies 1, 2 and 3.
func fourier(rng *rand.Rand) Curve {
    var a, b [4][3]float64
    for f := 1; f <= 3; f++ {
        for i := range a[f] {
            a[f][i] = rng.NormFloat64() / float64(f)
            b[f][i] = rng.NormFloat64() / float64(f)
        }
    }
    return func(t float64) (x, dx [3]float64) {
        for f := 1; f <= 3; f++ {
            w := float64(f)
            s, c := math.Sincos(w * t)
            for i := range x {
                x[i] += a[f][i]*c + b[f][i]*s
                dx[i] += w * (b[f][i]*c - a[f][i]*s)
            }
        }
        return x, dx
    }
}

// inscribe returns the polygon through n points of the curve, with the unit
// 1/10000.
func inscribe(c Curve, n int) Polygon {
    out := make(Polygon, n)
    for i := range out {
        x, _ := c(2 * math.Pi * float64(i) / float64(n))
        out[i] = round(x)
    }
    return out
}
```

2. Eğriler arasındaki uzaklığın $\delta$ olduğu yerde integrali alınan fonksiyonun, yüksekliği $1/\delta^2$ mertebesinde ve genişliği $\delta$ mertebesinde olan bir tepesi vardır. Parametrenin adımı $\delta$'dan çok daha küçük değilse kural tepeyi kaçırır ya da onu gereğinden fazla sayar. O hâlde $\delta$ adıma yaklaştığında hata hızla büyür.
   Çokgen için, eğrinin her noktasını düz bir yol üzerinde, çokgenin aynı parametreli noktasına hareket ettirin. $|x''| \leq C$ ve adım $h$ ise bu yolun uzunluğu en çok $Ch^2/8$'dir. Her iki eğri için bu sınırların toplamı eğrilerin uzaklığından küçükse, eğriler yol boyunca ayrık kalır ve kenetlenme sayıları eşittir.
:::

::: solution exr:oint-torus-fixed
1. $f_A$'dan $f$'ye bir homotopiyi, $x \mapsto Ax$ ile başlayarak $\mathbb{R}^n$'ye yükseltin. Bu, $F_0(x) = Ax$ olan $F_t$'yi verir. $k \in \mathbb{Z}^n$ için $F_t(x + k) - F_t(x)$ vektörü $\mathbb{Z}^n$'dedir ve $t$ ile $x$'e göre süreklidir, bu yüzden bütün $t$'ler için $Ak$'dir. $F = F_1$ ve $g(x) = F(x) - Ax$ olsun. O zaman $g(x + k) = g(x)$ olur.
2. Denklem $x = (1 - A)^{-1}(g(x) - c)$'dir. $g$ fonksiyonu sürekli ve periyodiktir, bu yüzden sınırlıdır. Sağ taraf $\mathbb{R}^n$'den kapalı bir yuvara sürekli bir dönüşümdür ve bu yuvarı kendisine götürür. Brouwer teoremi gereğince bir sabit noktası vardır.
3. $x$ denklemi $c$ için, $x' = x + k$ da $c'$ için çözsün. O zaman $c' = F(x + k) - x - k = c + (A - 1)k$ olur. O hâlde $c$ ve $c'$ için çözümler, yalnızca $c - c' \in (1 - A)\mathbb{Z}^n$ ise $T^n$'nin aynı noktasını verir. Bu alt grubun $\mathbb{Z}^n$ içindeki indeksi $|\det(1 - A)|$'dır. O hâlde en az bu kadar sabit nokta vardır.
4. @thm:oint-lefschetz-count gereğince toplam $L(f) = L(f_A)$'dır. $f_A$'nın $|\det(1 - A)|$ tane sabit noktasının hepsinin işareti $\det(1 - A)$'nın işaretidir. O hâlde toplam $\det(1 - A)$'dır.
:::

::: solution exr:oint-odd-euler
1. $V$, sonlu sayıda sıfırı olan bir alan olsun. $-V$ alanının sıfırları aynıdır ve @chk:oint-index gereğince her indis $(-1)^m$ ile çarpılır. @thm:oint-poincare-hopf gereğince her iki toplam da $\chi(M)$'dir. O hâlde $\chi(M) = (-1)^m \chi(M)$ olur ve tek $m$ için $\chi(M) = 0$'dır. İndis ve teorem yönlendirme gerektirmez.
2. Köşegen, özdeşliğin grafiğidir, bu yüzden @thm:oint-lefschetz-count gereğince $\Delta \cdot \Delta = L(\mathrm{id}) = \chi(M)$ olur. Tek $m$ için $\Delta$, boyutu $2m$ olan bir manifoldun, boyutu tek sayı olan bir altmanifoldudur. @prop:oint-symmetry madde 4 gereğince $\Delta \cdot \Delta = 0$ olur.
3. $F_j$, $t = 2^{-j}$ için $\phi_t$'nin sabit noktalarının kümesi olsun. $\phi_t$ dönüşümü özdeşliğe homotoptur, bu yüzden $L(\phi_t) = \chi(M) \neq 0$ olur ve @thm:lef-lefschetz gereğince $F_j$ boş değildir. $F_j$ kapalıdır ve $\phi_{2t} = \phi_t \circ \phi_t$ olduğu için $F_{j+1} \subseteq F_j$ olur. Manifold kompakttır, bu yüzden bütün $F_j$'lerde bulunan bir $x$ noktası vardır. Bu nokta, $r \in \mathbb{Z}$ olmak üzere bütün $t = r \, 2^{-j}$ için $\phi_t$ altında sabittir. Bu sayılar $\mathbb{R}$'de yoğundur, bu yüzden süreklilik gereğince bütün $t$'ler için $\phi_t(x) = x$ olur.
:::

::: solution exr:oint-hopf-map
1. Lifler, $0$ üzerinde $L = \{(0, w) : |w| = 1\}$ ve $\infty$ üzerinde $K = \{(z, 0) : |z| = 1\}$'dir. Şu diski alalım:
$$ D = \{ (e^{i\theta}\sin\varphi, \, \cos\varphi) : 0 \leq \varphi \leq \pi/2 \} \subset S^3 $$
Bu diskin sınırı $K$'dir. Disk $L$ ile yalnızca $(0, 1)$'de kesişir. Orada $D$'nin teğet uzayı $z$ düzlemidir ve $L$'nin teğeti $(0, i)$'dir. O hâlde geçiş transversaldir. $D$ ve $L$'nin dışında olan $(1, -1)/\sqrt{2}$ noktasından izdüşüm alın. @prop:oint-linking-bound gereğince kenetlenme sayısı $\pm 1$'dir. *Herhangi iki lif.* Lifler, $c \in S^3$ olmak üzere $e^{is}c$ çemberleridir. $S^2$ bağlantılı olduğu için, artan $s$ yönü ya bütün liflerin ters görüntü yönlendirmesidir ya da hiçbirinin değildir. @lem:oint-move-points gereğince $S^2$'nin, $0$ ve $\infty$'u verilen iki farklı noktaya, $a_t \neq b_t$ olan pürüzsüz yollar üzerinde hareket ettiren bir difeomorfizma ailesi vardır. $p$ bir lif demeti olduğu için $S^2$'deki bir yol $S^3$'teki bir yola yükselir. O hâlde $a_t$ ve $b_t$ üzerindeki lifler sürekli olarak hareket eder ve ayrıktır. @thm:pou-sard gereğince yollar $S^2$'yi doldurmaz, bu yüzden yol boyunca hiçbir lifin değmediği bir noktadan izdüşüm alabiliriz. Dolayısıyla kenetlenme sayısı aynı kalır.
2. $q^{-1}(a) = \{a_1, \dots, a_r\}$ ve işaretleri $\alpha_i$, $q^{-1}(b) = \{b_1, \dots, b_s\}$ ve işaretleri $\beta_j$ olsun. $a$'nın $q \circ p$ altındaki ters görüntüsü $p^{-1}(a_i)$ liflerinin birleşimidir. $dq$ dönüşümü lifin normal uzayını $T_aS^2$'ye taşır ve yönlendirmeyi $\alpha_i$ ile çarpar. O hâlde $p^{-1}(a_i)$'nin $(q \circ p)^{-1}(a)$ içindeki yönlendirmesi, madde 1'dekinin $\alpha_i$ katıdır. Ayrık bir birleşim üzerindeki bir dönüşümün derecesi, derecelerin toplamıdır. Bütün $a_i$ ve $b_j$ noktaları farklıdır. O hâlde kenetlenme sayısı şudur:
$$ \sum_{i, j} \alpha_i \beta_j h = \Bigl( \sum_i \alpha_i \Bigr) \Bigl( \sum_j \beta_j \Bigr) h = d^2 h . $$
:::

::: solution exr:oint-cp2-maps
1. Bir sabit noktayı, bir koordinatı $1$ olacak şekilde ölçekleyin. O zaman $[x^d, y^d, z^d] = [x, y, z]$, diğer her koordinatın $0$ olduğunu ya da $x^{d-1} = 1$ eşitliğini sağladığını söyler. $0$ olmayan koordinatlarının sayısı bir olan $3$ nokta, iki olan $3(d - 1)$ nokta ve üç olan $(d - 1)^2$ nokta vardır. Toplam $d^2 + d + 1$'dir. $z = 1$ haritasında dönüşüm $(x, y) \mapsto (x^d, y^d)$'dir. Bir sabit noktada türevi, elemanları $dx^{d-1}$ ve $dy^{d-1}$ olan köşegen matristir ve her eleman $0$ ya da $d$'dir. O hâlde $1 - df$, köşegeninde $1$ ya da $1 - d \neq 0$ elemanları olan karmaşık bir matristir. Gerçek determinantı pozitiftir ve işaret $+1$'dir.
2. Lefschetz sayısı $L(f) = 1 + d + d^2$'dir. Her $d$ tam sayısı için tektir, bu yüzden $0$ değildir ve $f$'nin bir sabit noktası vardır. $d \neq 0, -1$ için $1 + d + d^2 \geq 3$ olur. @eq:oint-lefschetz gereğince işaretlerin toplamı en az $3$'tür, bu yüzden en az üç nokta vardır.
3. Derece, $H^4$ üzerindeki çarpandır ve bu $d^2 \geq 0$'dır. O hâlde hiçbir zaman $-1$ değildir. Özel olarak $\mathbb{C}P^2$'nin hiçbir difeomorfizması yönlendirmeyi ters çevirmez.
:::

::: solution exr:oint-calugareanu
1. $q(s, t) = \int_0^1 x'(s + r(t - s)) \, dr$ olsun; bu pürüzsüzdür. O zaman $x(t) - x(s) = (t - s) q(s, t)$ ve $q(s, s) = T(s)$ olur. Eğrinin çift noktası yoktur, bu yüzden $s \leq t < s + \ell$ için $q(s, t) \neq \mathbf{0}$ olur. O hâlde orada, $t = s$ için de, $e = q/|q|$'dur. $t = s + \ell$ yakınında, negatif bir çarpanla $x(t) - x(s) = (t - s - \ell) \, q(s + \ell, t)$ olur. O hâlde $e = -q(s + \ell, t)/|q(s + \ell, t)|$ olur; bu pürüzsüzdür ve $t = s + \ell$ için değeri $-T(s)$'dir.
   @eq:oint-gauss hesabı gereğince $e^*\sigma(\partial_s, \partial_t)$, $\operatorname{Wr}$'nin integrali alınan fonksiyonudur. $A$ kümesi kompakttır ve eğrinin farklı noktalarından oluşan her ikiliyi bir kez örter. O hâlde integral sonludur ve $4\pi \operatorname{Wr}$'dir.
2. $c_\varphi = -\sin\varphi \, u + \cos\varphi \, T$'dir, bu yüzden $c_\varphi \times c = T \times u$ olur. Dolayısıyla şu geçerlidir:
$$ c^*\sigma(\partial_s, \partial_\varphi) = \det(c, c_s, c_\varphi) = (T \times u) \cdot c_s = \cos\varphi \, \det(T, u, u') + \sin\varphi \, \det(T, u, T') . $$
$|\varphi| \leq \pi/2$ üzerindeki integral $2\det(T, u, u')$'dür ve $s$ üzerinden integral $4\pi \operatorname{Tw}$'dir.
3. Küçük $\varepsilon$ için $\operatorname{lk}(K, K_\varepsilon)$ sayısı $\varepsilon$'a bağlı değildir ve $4\pi \operatorname{Lk} = \int \lambda_\varepsilon^* \sigma$ olur; burada $\lambda_\varepsilon$ şudur:
$$ \lambda_\varepsilon(s, t) = \frac{x(t) + \varepsilon u(t) - x(s)}{|x(t) + \varepsilon u(t) - x(s)|} . $$

*$|t - s| \geq h$ kısmı.* Orada $|x(t) - x(s)|$'nin pozitif bir minimumu vardır. O hâlde $\varepsilon \to 0$ için $\lambda_\varepsilon$ ve türevleri, $e$'ye ve türevlerine düzgün yakınsar. Limit, $e^*\sigma$'nın bu kısım üzerindeki integralidir. $e^*\sigma$ sınırlı olduğu için bu limit $4\pi \operatorname{Wr}$'den en çok $C_1h$ kadar farklıdır.

*Şerit.* $|r| \leq h/\varepsilon$ olmak üzere $t = s + \varepsilon r$ koyun. Bu, yönlendirmeyi korur. O zaman $\lambda_\varepsilon = G/|G|$ olur ve $G$ şudur:
$$ G(s, r) = r \, q(s, s + \varepsilon r) + u(s + \varepsilon r) . $$
İntegrali alınan fonksiyon, @eq:oint-gauss içindeki gibi $\det(G, G_s, G_r)/|G|^3$'tür. Küçük $h$ için $q$ ve $u$ vektörleri, ortogonal birim vektörler olan $T(s)$ ve $u(s)$'ye yakındır. O hâlde $|G| \geq (1 + |r|)/4$ olur. $q(s, s + \varepsilon r)$'nin $s$'ye göre türevi sınırlıdır, bu yüzden $|G_s| \leq C(1 + |r|)$ olur. $|R| \leq C(1 + |r|)$ olmak üzere $G_r = q + \varepsilon R$ ve $G \times q = u \times q$'dur. O hâlde $|G \times G_r| \leq C(1 + \varepsilon(1 + |r|)^2)$ olur. Bunlar birlikte, integrali alınan fonksiyonun en çok şu kadar olduğunu verir:
$$ C' \bigl( (1 + |r|)^{-2} + \varepsilon \bigr) . $$
$\varepsilon$ terimi integrale en çok $2C'\ell h$ katar. Diğer terimin bütün $r$'ler üzerinden integrali sonludur, bu yüzden baskın yakınsaklık gereğince $\varepsilon \to 0$ limitini integralin altında alabiliriz. Limitte $G = rT + u$ olur. $r = \tan\varphi$ ile $G$'nin yönü $\cos\varphi \, u + \sin\varphi \, T$, yani madde 2'deki $c$ dönüşümüdür; $r$'nin $-\infty$'dan $\infty$'a gitmesi $\varphi$'nin $-\pi/2$'den $\pi/2$'ye gitmesidir. O hâlde şerit üzerindeki integral, $\varepsilon \to 0$ limitinde $4\pi \operatorname{Tw}$'den en çok $C_2h$ kadar farklıdır.

*Son.* Bütün küçük $h$'ler için $|4\pi \operatorname{Lk} - 4\pi \operatorname{Wr} - 4\pi \operatorname{Tw}| \leq (C_1 + C_2)h$ olur. O hâlde formül geçerlidir.

4. Bir düzlemde determinanttaki üç vektör bağımlıdır, bu yüzden $\operatorname{Wr} = 0$ olur ve $\operatorname{Tw} = \operatorname{Lk}$ bir tam sayıdır. Genel olarak yalnızca $\operatorname{Lk}$ bir tam sayıdır. Yalnızca $\operatorname{Wr}$, $x$ eğrisi tarafından belirlenir; $\operatorname{Lk}$ ve $\operatorname{Tw}$ kurdeleye bağlıdır. O hâlde aynı eğri üzerindeki bütün kurdelelerin $\operatorname{Lk} - \operatorname{Tw}$ farkı aynıdır. Fuller bunu kıvrılmanın tanımı olarak alır [@fuller1971].
:::
