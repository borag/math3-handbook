---
title: Düzey kümeleri ve tüpler
source: content/N20-geometric-measure-theory/03-area-coarea/07-arco-level-sets.md
source_hash: "eabf5267"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Gerçek değerli bir $u$ fonksiyonu için Jacobi determinantı $|Du|$'dur. Bu durumda koalan formülü $\{u = t\}$ *düzey kümeleri* üzerine bir önermedir ve en sık bu biçimde kullanılır.

::: proposition prop:arco-level-sets (Hemen her düzey kümesi)
$u \colon \mathbb{R}^n \to \mathbb{R}$ Lipschitz olsun.

1. Her ölçülebilir $A \subset \mathbb{R}^n$ kümesi için şu eşitlik geçerlidir:
$$ \int_A |Du| \, dx = \int_{-\infty}^\infty \mathcal{H}^{n-1} \big( A \cap \{u = t\} \big) \, dt . $$ {#eq:arco-level-sets}
2. Hemen her $t$ için $\{u = t\}$ kümesinin $\mathcal{H}^{n-1}$ ölçüsü her yuvarda sonludur. $\int |Du| < \infty$ ise hemen her $t$ için $\mathcal{H}^{n-1}(\{u = t\}) < \infty$ olur.
3. Hemen her $t$ için, $\{u = t\}$ kümesinin $\mathcal{H}^{n-1}$ ölçüsüne göre hemen her $x$ noktasında şu geçerlidir: $u$, $x$ noktasında türevlenebilirdir ve $Du(x) \ne 0$. $\{u = t\}$ kümesinin $x_j \ne x$ noktaları $x$'e yakınsıyor ve $\frac{x_j - x}{|x_j - x|}$ yönleri $v$'ye yakınsıyorsa $Du(x) \cdot v = 0$ olur.
:::

::: proof
Madde 1, @thm:arco-coarea teoreminin $k = 1$ durumudur. Madde 2 için bu teoremi, $|Du| \le \operatorname{Lip}(u)$ eşitsizliğini de kullanarak, $A = B(0, j)$, $j \in \mathbb{N}$ yuvarıyla ya da $A = \mathbb{R}^n$ ile uygulayın. Madde 3 için $Z$, $u$'nun türevlenebilir olmadığı ya da $Du = 0$ olan noktaların kümesi olsun. O zaman $\int_Z |Du| = 0$ olur. Böylece hemen her $t$ için $\mathcal{H}^{n-1}(Z \cap \{u = t\}) = 0$ olur. Diğer noktalarda $0 = u(x_j) - u(x) = Du(x) \cdot (x_j - x) + o(|x_j - x|)$ geçerlidir. $|x_j - x|$ ile bölün.
:::

Demek ki $\frac{Du}{|Du|}$ birim vektörü, hemen her düzey kümesinin hemen her noktasında bir normalidir. “Hemen her” sözü her iki yerde de gereklidir. Kapalı bir $F$ kümesiyle verilen $u = d(\cdot, F)$ fonksiyonu için $\{u = 0\}$ düzey kümesi $F$'nin kendisidir. Bu küme boş olmayan herhangi bir kapalı küme olabilir, ölçüsü sonsuz olabilir ve normalleri bulunmayabilir.

## Uzaklık fonksiyonu

$F \subset \mathbb{R}^n$ kapalı ve boş olmayan bir küme, $d(x)$ de $x$'ten $F$'ye uzaklık olsun. $\{d \le r\}$ kümesine $F$'nin çevresindeki $r$ yarıçaplı *tüp* denir.

::: proposition prop:arco-tubes (Bir tüpün hacmi)
$F \subset \mathbb{R}^n$ kapalı ve boş olmayan bir küme olsun ve $d(x) = d(x, F)$ olsun.

1. $\mathbb{R}^n \setminus F$ kümesinin hemen her noktasında $d$ fonksiyonu türevlenebilirdir ve $|Dd| = 1$ olur. Her ölçülebilir $g \ge 0$ için şu eşitlik geçerlidir:
$$ \int_{\mathbb{R}^n \setminus F} g \, dx = \int_0^\infty \Big( \int_{\{d = t\}} g \, d\mathcal{H}^{n-1} \Big) dt . $$ {#eq:arco-tube-integral}
2. $F$ kompakt ve $V(r) = |\{ d \le r \}|$ olsun. O zaman bütün $r \ge 0$ için şu geçerlidir:
$$ V(r) = |F| + \int_0^r \mathcal{H}^{n-1}(\{d = t\}) \, dt < \infty . $$ {#eq:arco-tube}
Böylece $V$, her $[0, R]$ aralığında mutlak süreklidir ve hemen her $r > 0$ için $V'(r) = \mathcal{H}^{n-1}(\{d = r\})$ olur. Bu, özellikle $t \mapsto \mathcal{H}^{n-1}(\{d = t\})$ fonksiyonunun sürekli olduğu her $r > 0$ noktasında geçerlidir.
3. Her $r > 0$ için $\{d = r\}$ kümesi, $\{d < r\}$ açık kümesinin sınırıdır.
:::

::: proof
$d$ fonksiyonunun Lipschitz sabiti $1$'dir. Bu fonksiyon hemen her yerde türevlenebilirdir ve @ex:lipf-distance gereğince böyle bir $x \notin F$ noktasındaki gradyanı bir birim vektördür. Böylece @cor:arco-coarea-change sonucunun $g \, 1_{\mathbb{R}^n \setminus F}$ fonksiyonu için söylediği, madde 1'dir. Madde 2 için $g$'yi, sınırlı bir küme olan $\{0 < d \le r\}$ kümesinin gösterge fonksiyonu olarak alın. Sonra @thm:ldiff-ftc teoremini, süreklilik noktalarında da kalkülüsün bilinen temel teoremini kullanın.

Madde 3 için $d(x) = r > 0$ olsun. O zaman $x$, $\{d < r\}$ açık kümesinde değildir. $p \in F$, $x$'e en yakın noktalardan biri olsun. $0 < \tau \le 1$ olmak üzere $x + \tau (p - x)$ noktalarının $p$'ye uzaklığı en çok $(1 - \tau) r$'dir. Böylece $x$, $d < r$ olan noktaların bir limitidir. Tersine, $d$ sürekli olduğu için $\{d < r\}$ kümesinin sınırında $d = r$ olur.
:::

$\{d = r\}$ kümesi, *kapalı* $\{d \le r\}$ tüpünün sınırı olmak zorunda değildir. Düzlemdeki $F$ birim çemberi için $\{d = 1\}$, $2$ yarıçaplı çemberden ve orijinden oluşur. Orijin, $\{d \le 1\}$ kümesinin bir iç noktasıdır. Sonraki örnekte böyle noktalar bir doğru parçası oluşturur.

::: example ex:arco-slot (Dolan bir yarık)
$F$, $[0, 3] \times [0, 2]$ dikdörtgeninden $(1, 2) \times (\frac12, 2]$ yarığının çıkarılmasıyla elde edilen küme olsun (@fig:arco-tubes). Alanı $\frac92$'dir. $P(r)$, $\{d = r\}$ kümesinin uzunluğu olsun. $0 < r < \frac12$ için düzey çizgisi, $r$ yarıçaplı altı çeyrek çemberden ve sekiz doğru parçasından oluşur. $r > \frac12$ için yarık doludur ve iki yay yarığın üstünde buluşur. Uzunluk şudur:
$$ P(r) = \begin{cases} 13 + (3\pi - 4) r , & 0 < r < \frac12 , \\ 9 + 2 \pi r + 2r \arcsin \frac{1}{2r} , & r > \frac12 . \end{cases} $$ {#eq:arco-slot}
$r \to \frac12$ için limitler soldan $11 + \frac{3\pi}{2}$, sağdan $9 + \frac{3\pi}{2}$'dir. $r = \frac12$ olduğunda yarığın iki yanı, $(\frac32, 1)$ noktasından $(\frac32, 2)$ noktasına uzanan $1$ uzunluğundaki doğru parçasında buluşur. Bu parça $\{d = \frac12\}$ kümesine aittir ve kapalı tüpün içinde yer alır, ama üst ucu dışında kapalı tüpün sınırında değildir. Böylece $P(\frac12) = 10 + \frac{3\pi}{2}$ olur. $V$ fonksiyonunun $\frac12$ noktasında birbirinden farklı iki tek yanlı türevi vardır ve bunların hiçbiri $P(\frac12)$'ye eşit değildir.
:::

::: figure fig:arco-tubes {fig=n20-arco-tubes width=0.95}
(a) @ex:arco-slot içindeki $F$ bölgesi ve $r = \frac14$, $\frac12$ ve $1$ için $d = r$ düzey çizgileri. (b) Düzey çizgisinin $P(r)$ uzunluğu. Uzunluk, yarığın dolduğu $r = \frac12$ noktasında $2$ kadar aşağı sıçrar. Nokta, $r = \frac12$ için değeri gösterir.
:::

$\mathbb{R}^3$ içindeki $C^\infty$ sınıfından kompakt bir yüzey ve küçük $r$ için @exr:arco-weyl alıştırması $V$'yi hesaplar.

## Yeniden kutupsal koordinatlar

$F = \{0\}$ olsun. O zaman $d(x) = |x|$ olur ve $\{d = r\}$, $r$ yarıçaplı küredir. @prop:arco-tubes önermesinin 1. maddesi şudur:
$$ \int_{\mathbb{R}^n} g \, dx = \int_0^\infty \Big( \int_{\{|x| = r\}} g \, d\mathcal{H}^{n-1} \Big) dr = \int_0^\infty \Big( \int_{S^{n-1}} g(r \xi) \, d\mathcal{H}^{n-1}(\xi) \Big) r^{n-1} \, dr , $$ {#eq:arco-polar}
çünkü $r$ ile ölçekleme $\mathcal{H}^{n-1}$ ölçüsünü $r^{n-1}$ ile çarpar (@prop:haus-scaling). @prop:arco-surfaces önermesinin 3. maddesiyle birlikte bu, N6'daki [[polar-integration-formula|kutupsal koordinatlar formülüdür]]. İlk biçim, kürenin bir parametrizasyonunu gerektirmez ve $\{0\}$ yerine ölçüsü $0$ olan, boş olmayan herhangi bir kapalı küme için geçerlidir.

::: check chk:arco-level-sets
1. $\mathbb{R}^3$'ün birim yuvarında $u(x) = |x|^2$ olsun. @eq:arco-level-sets eşitliğinin iki tarafını hesaplayın.
2. $\mathbb{R}^n$ içindeki $q$ noktadan oluşan sonlu bir $F$ kümesi ve küçük $r > 0$ için $V(r)$ nedir?
3. @prop:arco-tubes önermesinin 2. maddesi neden $0$'dan değil de $|F|$'den başlar?
:::
