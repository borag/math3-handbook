---
title: Alıştırmalar
source: content/N20-geometric-measure-theory/11-minimizing-hypersurfaces/exercises.md
source_hash: "9cebaa7d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Her zaman $n \ge 2$ olsun; “en küçükleyen” sözü çevreyi en küçükleyen küme anlamına gelir.

::: exercise exr:mnsr-right-angle {level=1}
$90°$'lik bir köşeden eşit uzaklıklarda yapılan bir kesim, alanı $a$ olan bir üçgeni çıkarır. Bu kesim ne kadar uzunluk kazandırır?
:::

::: exercise exr:mnsr-half-space {level=1}
Sabit $X = \nu$ alanını kullanarak $H = \{ y \cdot \nu < 0 \}$ yarı uzayının $\mathbb{R}^n$ içinde bir en küçükleyen olduğunu gösterin.
:::

::: exercise exr:mnsr-complement {level=1}
$U$ içindeki bir en küçükleyenin tümleyeninin $U$ içinde bir en küçükleyen olduğunu gösterin. İki en küçükleyenin kesişimi de bir en küçükleyen midir?
:::

::: exercise exr:mnsr-saddle {level=1}
$x_1^2 - x_2^2$ fonksiyonunun $\{ |x| < \rho \}$ diski üzerindeki grafiğinin alanını ve bu alanın $\rho \to 0$ için, $\pi\rho^2$'den sonraki ilk terim dahil olmak üzere açılımını bulun.
:::

::: exercise exr:mnsr-two-planes {level=2}
$E = \{ 0 < x_n < d \} \subset \mathbb{R}^n$ olsun. $\{ |z| < R \} \times [0, d]$ silindirini çıkarın. Çevre hangi $R / d$ oranları için azalır?
:::

::: exercise exr:mnsr-upper-bound {level=2}
$E$, $U$ içinde bir en küçükleyen ve $\overline{B}(x, r) \subset U$ olsun. $P(E; B(x, r)) \le \frac12 n \omega_n r^{n-1}$ olduğunu gösterin. $n = 2$ için bu sınırı bir yarı uzayla karşılaştırın.
:::

::: exercise exr:mnsr-infinite-volume {level=2}
$E$, $\mathbb{R}^n$ içinde bir en küçükleyen ve $|E| > 0$ olsun. $|E| = \infty$ olduğunu gösterin.
:::

::: exercise exr:mnsr-revolution {level=2}
$\rho > 0$, bir aralık üzerinde $C^2$ sınıfından bir fonksiyon olsun. $\{ x_1^2 + x_2^2 = \rho(x_3)^2 \}$ dönel yüzeyinin alanı $2\pi \int \rho \sqrt{1 + \rho'^2} \, ds$ olur.

1. $\rho$'nun kompakt destekli bütün değişimleri için alanın türevinin $0$ olduğunu varsayın. $\rho \rho'' = 1 + \rho'^2$ olduğunu ve çözümlerin $a > 0$ olmak üzere $\rho(s) = a \cosh \frac{s - b}{a}$ olduğunu gösterin.
2. $E$, $\rho(s) = \cosh s$, $s \in \mathbb{R}$ yüzeyinin içinde kalan küme olsun. $E$, $\mathbb{R}^3$ içinde bir en küçükleyen midir?
:::

::: exercise exr:mnsr-arc {level=2}
$0 < \theta \le 2\pi$ olsun.

1. Hangi $\lambda$ değerleri için $(0, \theta)$ üzerindeki $-g'' = \lambda g$ denkleminin, $g(0) = g(\theta) = 0$ koşuluyla, bir $g > 0$ çözümü vardır?
2. $u(r, \varphi) = r^\alpha g(\varphi)$, açısı $\theta$ olan daire diliminde harmonik ve pozitif olsun, dilimin iki ışını üzerinde de $0$ değerini alsın. $\alpha$'yı bulun. Hangi $\theta$ için $u$, $1$. dereceden homojendir?
:::

::: exercise exr:mnsr-plane {level=2}
$E$, $\mathbb{R}^2$ içinde $\partial E \ne \emptyset$ olan bir en küçükleyen olsun. Uzaktan küçültme kullanmadan $E$'nin bir yarı düzlem olduğunu gösterin. @cor:mnsr-low içindeki madde 1'i ve @ex:mnsr-strip örneğini kullanın.
:::

::: exercise exr:mnsr-difference {level=2}
$u, v \in C^2(D)$ minimal yüzey denkleminin çözümleri olsun ve $w = v - u$ olsun. $\operatorname{div}(A \nabla w) = 0$ eşitliğini sağlayan simetrik pozitif tanımlı bir $A(z)$ matrisi bulun.
:::

::: exercise exr:mnsr-limit {level=2}
$R_j \to \infty$ olsun ve $E_j$, $B(0, R_j)$ içinde $0 \in \partial E_j$ olan bir en küçükleyen olsun.

1. Bir alt dizinin $\mathbb{R}^n$ içindeki bir $E$ en küçükleyenine yakınsadığını ve $E$ ile tümleyeninin sonsuz hacimli olduğunu gösterin.
2. Sınırları pürüzsüz olan, $0 \in \partial E_j$ ve $P(E_j) \to 0$ koşullarını sağlayan ve $|E| = 0$ veren $E_j$ kümeleri bulun.
:::

::: exercise exr:mnsr-ball-almost {level=2}
$B = B(0, \rho)$ olsun. $B$'nin $\mathbb{R}^n$ içinde bir en küçükleyen olmadığını, ama $\Lambda = \frac n\rho$ ve $r_0 = \infty$ ile bir hemen hemen en küçükleyen olduğunu gösterin. $r_0 = \infty$ için daha küçük hiçbir $\Lambda$'nın işe yaramadığını gösterin. $|y| \le \rho$ için $X(y) = \frac y\rho$ ve $|y| > \rho$ için $X(y) = \frac{y}{|y|}$ olan alanı kullanın.
:::

::: exercise exr:mnsr-scherk-newton {level=2 compute=true}
@alg:mnsr-newton algoritmasını $[-L, L]^2$ üzerindeki Scherk yüzeyi için $L = 1.3$ ve $L = 1.5$ ile, her kenarda $8$, $16$ ve $32$ adımla çalıştırın. Hataları $L = 1$ için bulunan hatalarla karşılaştırın ve farkı açıklayın.
:::

::: exercise exr:mnsr-monotone {level=3}
$E$, $\mathbb{R}^n$ içinde $0 \in \partial E$ olan bir en küçükleyen olsun ve $\partial E \setminus \{ 0 \}$ pürüzsüz olsun. $p(r) = P(E; B(0, r))$ olsun. $B(0, r)$ içinde $E$'yi, $E \cap \partial B(0, r)$ üzerindeki koniyle karşılaştırın. Hemen her $r$ için $p(r) \le \frac{r}{n-1} p'(r)$ olduğunu ve $r^{1-n} p(r)$'nin azalmadığını gösterin.
:::

::: exercise exr:mnsr-density-gap {level=3}
Yalnızca $n$'ye bağlı öyle bir $\varepsilon > 0$ olduğunu gösterin ki $\Theta(E, x) \ge 1 + \varepsilon$ eşitsizliği, $\mathbb{R}^n$'nin açık bir alt kümesindeki her $E$ en küçükleyeni ve her $x \in \operatorname{sing}(E)$ için sağlansın.
:::

::: exercise exr:mnsr-lean {level=3 lean=true}
$a, b > 0$ ve $c > -1$ olsun. $\sqrt{a^2 + b^2 - 2abc} < a + b$ olduğunu Lean'de ispatlayın. Bu, bir köşeden geçen kesim hakkında ne söyler?
:::

::: exercise exr:mnsr-plane-of-singular-points {level=4}
$N \ge 3$, @thm:mnsr-dimension-reduction içindeki gibi olsun ve $C$, $\mathbb{R}^N$ içinde tekil bir en küçükleyen koni olsun. $E = C \times \mathbb{R}^2 \subset \mathbb{R}^{N+2}$ olsun.

1. $\operatorname{sing}(E)$ kümesini ve $\mathcal{H}^2\big( \operatorname{sing}(E) \cap \overline{B}(0, 1) \big)$ değerini bulun. Teoremdeki sınıra ulaşılır mı?
2. $E$'nin, $q \in \mathbb{R}^2$ olmak üzere $(0, q)$ noktalarındaki ve $y \in \partial C$ ile $y \ne 0$ olmak üzere $(y, q)$ noktalarındaki bütün büyütme konilerini bulun.
3. Şimdi $K$, $\mathbb{R}^{N+2}$ içinde $\mathcal{H}^2(\operatorname{sing}(K)) > 0$ olan herhangi bir en küçükleyen koni olsun. İki büyütme daha yapılarak $K$'den bir $C' \times \mathbb{R}^2$ konisine ulaşıldığını gösterin; burada $C'$, $\mathbb{R}^N$ içinde tekil bir en küçükleyen konidir.
4. Yalnızca $\operatorname{sing}(K) \ne \emptyset$ olduğunu biliyorsanız, madde 3 için verdiğiniz ispat nerede başarısız olur?
:::

## Konuşalım

1. Durağan bir yüzey dengededir, bir en küçükleyenin ise alanı en küçüktür. Bu bölümün hangi adımları ikinci özelliği gerektirir?
2. $\varepsilon(n)$ sayısı çelişkiyle yapılan bir ispattan gelir. Verilen bir yüzeyin pürüzsüz olduğunu kontrol etmek için @thm:mnsr-epsilon kullanılabilir mi?
3. $\mathbb{R}^3$ içindeki konilerle ilgili tek bir olgu, neden $\mathbb{R}^{100}$ içindeki tekil kümeler hakkında bir şey söyler?

Proje: kareli kâğıda, bir disk içinde veri olarak kullanılmak üzere köşeleri olan bir çokgen çizin. Bölüm 6'daki en küçük kesimle, dört komşu ve sekiz komşu kullanarak en düşük maliyetli kümeleri bulun ve bunların köşelerini @sec:mnsr-computing kısmıyla karşılaştırın.
