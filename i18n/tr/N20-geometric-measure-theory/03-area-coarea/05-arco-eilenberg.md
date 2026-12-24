---
title: Eilenberg eşitsizliği
source: content/N20-geometric-measure-theory/03-area-coarea/05-arco-eilenberg.md
source_hash: "a43ed3aa"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Düzlemde alanı $1$ olan bir kümenin bazı uzun dilimleri olabilir, ama bunlar çok olamaz. Bir kümenin alanı, dilimlerinin uzunluklarının integralini sınırlar. Eilenberg eşitsizliği bunu, tam sayı olsun ya da olmasın, herhangi bir $s$ boyutundaki kümeler için ve herhangi bir Lipschitz dönüşümünün düzey kümeleriyle alınan dilimler için söyler. Küme keyfîdir, bu yüzden ölçülebilir olmayabilen fonksiyonlar için bir integrale ihtiyacımız var. $g \colon \mathbb{R}^k \to [0, \infty]$ için *üst integral* şudur:
$$ \int^* g(y) \, dy = \inf \Big\{ \int h(y) \, dy : h \ge g , \ h \text{ ölçülebilir} \Big\} . $$ {#eq:arco-upper-integral}
Ölçülebilir $g$ için bu, integralin kendisidir.

::: theorem thm:arco-eilenberg (Eilenberg eşitsizliği)
$k \ge 1$ bir doğal sayı ve $s \ge k$ bir gerçek sayı olsun. $A \subset \mathbb{R}^n$ herhangi bir küme ve $f \colon A \to \mathbb{R}^k$ Lipschitz olsun. O zaman şu eşitsizlik geçerlidir:
$$ \int^*_{\mathbb{R}^k} \mathcal{H}^{s-k} \big( A \cap f^{-1}(y) \big) \, dy \le \frac{\omega_{s-k} \, \omega_k}{\omega_s} \operatorname{Lip}(f)^k \, \mathcal{H}^s(A) . $$ {#eq:arco-eilenberg}
:::

Buna **Eilenberg eşitsizliği** (Eilenberg's inequality) denir. $s = k$ için $\mathcal{H}^0$ ölçüsü noktaları sayar ve $\omega_0 = 1$'dir, dolayısıyla sabit $1$'dir. Sağ tarafta $0 \cdot \infty = 0$ kabulünü kullanırız.

::: proof
$L = \operatorname{Lip}(f)$ olsun. $L = 0$ ise $f$ sabittir ve biri dışında bütün $y$'ler için dilim boştur. Her iki taraf da $0$'dır. $L > 0$ ve $\mathcal{H}^s(A) = \infty$ ise ispatlanacak bir şey yoktur. Bu yüzden $L > 0$ ve $\mathcal{H}^s(A) < \infty$ olsun.

Her $j \in \mathbb{N}$ için $A$'yı, çapları en çok $\frac1j$ olan ve aşağıdaki koşulu sağlayan sayılabilir sayıda $U_1, U_2, \dots$ kümesiyle örtelim:
$$ \frac{\omega_s}{2^s} \sum_i (\operatorname{diam} U_i)^s \le \mathcal{H}^s(A) + \frac1j . $$ {#eq:arco-eilenberg-cover}
$A$ ile kesişmeyen kümeleri dışarıda bırakabiliriz. $V_i$, $f(A \cap U_i)$ kümesinin $\mathbb{R}^k$ içindeki kapanışı olsun (@fig:arco-eilenberg). Bu küme kompakttır ve $\operatorname{diam} V_i \le L \operatorname{diam} U_i$ olur. Şimdi şu fonksiyonu tanımlayalım:
$$ g_j(y) = \frac{\omega_{s-k}}{2^{s-k}} \sum_i (\operatorname{diam} U_i)^{s-k} \, 1_{V_i}(y) , $$ {#eq:arco-eilenberg-function}
Bu, $\mathbb{R}^k$ üzerinde bir Borel fonksiyonudur. $y$'yi sabit tutalım. $A \cap f^{-1}(y)$ dilimi, $y \in V_i$ olan $U_i$ kümeleriyle örtülür. Dolayısıyla $\mathcal{H}^{s-k}_{1/j}(A \cap f^{-1}(y)) \le g_j(y)$ olur ve $j \to \infty$ için şunu elde ederiz:
$$ \mathcal{H}^{s-k}(A \cap f^{-1}(y)) \le \liminf_{j \to \infty} g_j(y) . $$
Sağ taraf $y$'nin bir Borel fonksiyonudur. Fatou lemması (@thm:mct-fatou) gereğince üst integral en çok $\liminf_j \int g_j$ olur.

$V_i$ kümesi $\mathbb{R}^k$ içindedir. İzodiyametrik eşitsizlik (@thm:hcov-isodiametric) $|V_i| \le \omega_k 2^{-k} (L \operatorname{diam} U_i)^k$ verir. Buradan şu çıkar:
$$ \int g_j \, dy \le \frac{\omega_{s-k} \, \omega_k}{2^s} L^k \sum_i (\operatorname{diam} U_i)^s \le \frac{\omega_{s-k} \, \omega_k}{\omega_s} L^k \Big( \mathcal{H}^s(A) + \frac1j \Big) . $$
$j \to \infty$ için @eq:arco-eilenberg eşitsizliğini elde ederiz.
:::

::: figure fig:arco-eilenberg {fig=n20-arco-eilenberg width=0.8}
$f(x, y) = x$ için ispatın fikri. $U_i$ kümeleri $A$ eğrisini örter, çubuklar da $A \cap U_i$ parçalarının $V_i$ gölgeleridir. Bir $y$ noktasının üzerindeki kesikli doğru $A$ ile yalnızca $y \in V_i$ olan $U_i$ kümelerinde kesişir. Dolayısıyla bu kümeler dilimi örter ve sayıları, $y$ üzerindeki gölgelerin sayısıdır.
:::

İspat, örten her kümeyi integralde gölgesinin büyüklüğüyle sayar. İki sonucu kullanırız.

- $\mathcal{H}^s(A) = 0$ ise hemen her $y$ için $\mathcal{H}^{s-k}(A \cap f^{-1}(y)) = 0$ olur.
- $\mathcal{H}^s(A) < \infty$ ise hemen her $y$ için $\mathcal{H}^{s-k}(A \cap f^{-1}(y)) < \infty$ olur.

Demek ki $s$ boyutlu bir kümenin hemen her $y$ üzerindeki dilimlerinin boyutu en çok $s - k$'dir. Tek başına alınan bir $y$ için bu doğru olmayabilir: bir doğru parçasının boyutu $1$'dir ve paralel doğrularla alınan dilimlerinden biri doğru parçasının tamamı olabilir.

::: example ex:arco-circle-slices (Bir doğru üzerinde çemberin noktaları)
$A$ birim çember ve $f(x, y) = x$ olsun, $s = k = 1$ alalım. $|x| < 1$ için dilimin iki noktası vardır. @eq:arco-eilenberg eşitsizliğinin sol tarafı $2 \cdot 2 = 4$, sağ tarafı ise $2\pi$'dir. Burada kesin eşitsizlik vardır, çünkü $f$ çemberin yatay olmayan kısımlarını kısaltır. Genel olarak, uzunluğu $\ell$ olan bir eğri, uzunluğu $w$ olan bir aralık üzerindeki düşey doğrularla ortalama en çok $\frac{\ell}{w}$ noktada kesişir.
:::

::: example ex:arco-nonmeasurable (Neden bir üst integral)
$E \subset [0, 1]$ Lebesgue ölçülebilir olmayan bir küme ve $A = E \times \{0\} \subset \mathbb{R}^2$ olsun. $f(x, y) = x$ ve $s = k = 1$ için dilim fonksiyonu $1_E$'dir ve bu fonksiyon ölçülebilir değildir. Üst integral, $E$'nin dış ölçüsüdür. Sağ tarafın değeri de aynıdır. Dolayısıyla @eq:arco-eilenberg eşitsizliğinde eşitlik geçerlidir.
:::

Ölçülebilir bir $A \subset \mathbb{R}^n$ kümesi ve $s = n$ için bir sonraki kısımdaki koalan formülü daha iyi bir sabit verir: $1$, $\frac{\omega_{n-k} \omega_k}{\omega_n}$ sabitinin yerini alır. O formülün ispatı Eilenberg eşitsizliğini gerektirir, ama onun kesin sabitini gerektirmez.

::: check chk:arco-eilenberg
1. İspat, hedefin daha büyük bir uzay değil de $\mathbb{R}^k$ olduğunu nerede kullanır?
2. $A \subset \mathbb{R}^2$ için $\mathcal{H}^{3/2}(A) < \infty$ olsun. $A$'nın $x_1 = c$ doğrularıyla kesişimleri hakkında ne biliyorsunuz?
3. Teorem $s = k$ için $f(A)$ hakkında ne söyler?
:::
