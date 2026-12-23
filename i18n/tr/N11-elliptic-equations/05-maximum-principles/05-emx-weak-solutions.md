---
title: "Zayıf çözümler"
source: content/N11-elliptic-equations/05-maximum-principles/05-emx-weak-solutions.md
source_hash: "5317fd7c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir maksimumun yerine bir test fonksiyonu

$H^1(U)$'daki bir fonksiyonun bir noktada değeri yoktur, ikinci türevleri de yoktur. En büyük değer şimdi *esas supremum*dur: $\operatorname{ess\,sup}_U u$, hemen her yerde $u \le M$ olan en küçük $M \le \infty$'dur. $u$'nun büyük olduğu bir noktanın yerine $u > k$ olan kümeyi ve onun üzerinde yaşayan $(u - k)_+$ test fonksiyonunu kullanırız (@fig:emx-truncation).

$L$, @def:ewk-elliptic tanımındaki gibi diverjans biçiminde, @eq:ewk-form ile verilen $a(u, v)$ çift doğrusal formuyla birlikte olsun. $v \ge 0$ olan her $v \in H_0^1(U)$ için $a(u, v) \le \ell(v)$ ise $u \in H^1(U)$'nun $Lu \le \ell$'yi *zayıf anlamda* sağladığını söyleriz. Böyle bir $u$ bir *zayıf alt çözüm*dür. $\ge$ ile bir *zayıf üst çözüm*dür.

Sınır değerleri için @sec:esb-energy-space kısmının tanımını kullanırız: $\partial U$ üzerinde $u \le k$, $(u - k)_+ \in H_0^1(U)$ anlamına gelir.

::: figure fig:emx-truncation {fig=n11-emx-truncation width=0.95}
(a) Bir $u$ fonksiyonu ve bir $k$ düzeyi. Gölgeli alan $v = (u - k)_+$'nın integralidir. (b) $\nabla v$'nin karesi. $\{ u > k \}$ kümesinin dışında ve $u$'nun düz tepesinde de $0$'dır. $k$, $\sup u$'ya yaklaşınca $\{ \nabla v \ne 0 \}$ kümesi küçülür.
:::

$c \ge 0$ ve $b = 0$ ile, $v = (u - k)_+$ ile test etmek tek satırlık bir ispattır: $a_0 \lVert \nabla v \rVert^2 \le a(u, v) \le 0$. Bir sürüklenme terimi, işareti olmayan bir integral ekler. Belirleyici olan $\{ \nabla v \ne 0 \}$ kümesidir: küçük olamaz, ama $k$ supremuma giderken büzülüp yok olur.

::: theorem thm:emx-weak-solutions (Enerji uzayında zayıf maksimum ilkesi)
$U$ sınırlı olsun ve $L$ diverjans biçiminde, sınırlı ölçülebilir katsayılı, düzgün eliptik ve $c \ge 0$ olsun. $u \in H^1(U)$ zayıf anlamda $Lu \le 0$'ı sağlasın ve $k_0 \ge 0$, $\partial U$ üzerinde $u \le k_0$ ile verilsin. O zaman $U$'da hemen her yerde $u \le k_0$'dır.
:::

::: proof
*Adım 1: test.* $M = \operatorname{ess\,sup}_U u$ olsun ve $k_0 < M \le \infty$ olduğunu varsayın. $k_0 \le k < M$ için $v_k = \big( (u - k_0)_+ - (k - k_0) \big)_+$ fonksiyonu @prop:esb-zero-rules gereğince $H_0^1(U)$'dadır ve $v_k \ne 0$'dır. @lem:esb-truncation gereğince $\{ u > k \}$ üzerinde hemen her yerde $\nabla v_k = \nabla u$'dur ve geri kalanda hemen her yerde $\nabla v_k = 0$'dır. $k \ge 0$ olduğundan $c u v_k \ge 0$'dır. Demek ki $a(u, v_k) \le 0$ şunu verir:
$$ a_0 \lVert \nabla v_k \rVert^2 \le \int_U A \nabla v_k \cdot \nabla v_k \, dx \le -\int_U (b \cdot \nabla v_k) \, v_k \, dx \le \lVert b \rVert_\infty \, \lVert \nabla v_k \rVert \, \lVert v_k \rVert . $$ {#eq:emx-energy-step}
$\nabla v_k \ne 0$'dır, çünkü $v_k \ne 0$, $H_0^1(U)$'dadır. Buradan $\beta = \lVert b \rVert_\infty / a_0$ ile $\lVert \nabla v_k \rVert \le \beta \lVert v_k \rVert$'dir.

*Adım 2: küçük olmayan bir küme.* $E_k = \{ \nabla v_k \ne 0 \}$ olsun. $n \ge 2$ için @eq:emx-volume-step eşitsizlikleri, $E$'nin yerine $E_k$ kümesi konarak $v_k$ için geçerlidir, çünkü yalnızca gradyanın kümenin dışında $0$ olduğunu kullanırlar. $n = 1$ için $|v_k| \le \int_{E_k} |v_k'| \, dx \le |E_k|^{1/2} \lVert v_k' \rVert$'dir. Demek ki
$$ \lVert v_k \rVert \le C_n |E_k|^{1/n} \lVert \nabla v_k \rVert \ \ (n \ge 2) , \qquad \lVert v_k \rVert \le |U|^{1/2} |E_k|^{1/2} \lVert v_k' \rVert \ \ (n = 1) . $$ {#eq:emx-gradient-set}
1\. adımla birlikte bu, $1 \le \beta C_n |E_k|^{1/n}$'yi, $n = 1$ için ise $1 \le \beta |U|^{1/2} |E_k|^{1/2}$'yi verir. Her durumda, $k$'ye bağlı olmayan bir $\delta > 0$ sayısıyla $|E_k| \ge \delta$'dır. $b = 0$ için bu zaten bir çelişkidir.

*Adım 3: düzey supremuma gider.* $k_j$ artarak $M$'ye yakınsasın. Sıfır ölçülü kümeler dışında $E_{k_j} \subset \{ k_j < u < M \}$'dir: $M < \infty$ ise @lem:esb-truncation gereğince $\{ u = M \}$ üzerinde hemen her yerde $\nabla u = 0$'dır, $M = \infty$ ise hemen her yerde $u < M$'dir. $\{ k_j < u < M \}$ kümeleri azalır, kesişimleri boştur ve $|U| < \infty$'dur. Demek ki ölçüleri $0$'a yakınsar. Bu, $|E_{k_j}| \ge \delta$ ile çelişir. Buradan $M \le k_0$'dır.
:::

$c = 0$ ise $k_0$ sayısı negatif olabilir: teoremi, aynı eşitsizliği sağlayan $u - k_0$ için kullanın. $b$ üzerindeki koşul zayıflatılabilir, ama $b \in L^2$'ye kadar değil (notlara bakın).

## Teklik ve varlık

::: corollary cor:emx-solvability (c ≥ 0 için Dirichlet problemi)
$U$ ve $L$, @thm:emx-weak-solutions teoremindeki gibi olsun.

1. $u, v \in H^1(U)$ zayıf anlamda $Lu \le Lv$'yi sağlarsa, yani $H_0^1(U)$'daki her $w \ge 0$ için $a(u - v, w) \le 0$ ise, ve $\partial U$ üzerinde $u \le v$ ise $U$'da hemen her yerde $u \le v$'dir.
2. Her $\ell \in H^{-1}(U)$ için $Lu = \ell$'nin tek bir $u \in H_0^1(U)$ zayıf çözümü vardır ve $\lVert u \rVert_{H^1(U)} \le C \lVert \ell \rVert_{H^{-1}(U)}$'dur. Burada $C$ yalnızca $U$'ya ve $L$'nin katsayılarına bağlıdır.
:::

::: proof
*Madde 1.* Teoremi $u - v$ ve $k_0 = 0$ için kullanın.

*Madde 2.* $u \in H_0^1(U)$, $Lu = 0$'ın bir zayıf çözümü olsun. $u$ ve $0$ için iki sırada da 1. madde gereğince $u = 0$'dır. Demek ki @thm:ewk-fredholm teoreminin $N$ uzayı $\{ 0 \}$'dır. O teoremin 1. ve 4. maddeleri iddiayı verir.
:::

Bölüm 3 $b = 0$'ı ya da büyük bir ek $\mu u$ terimini gerektiriyordu. Şimdi her sınırlı sürüklenmeye izin vardır ve @cor:edq-classical sonucundaki teklik koşulu her $c \ge 0$ için sağlanır. Teklik maksimum ilkesinden geldi ve *teklik varlığı verir*.

::: example ex:emx-outward (Soğuğu dışarıda tutan bir sürüklenme)
$U = (-1, 1)$ üzerinde, $\beta > 0$ ile, $x > 0$ için $b(x) = \beta$ ve $x < 0$ için $b(x) = -\beta$ olsun. Bu sürüklenme $0$'da sıçrar. @cor:emx-solvability gereğince $-u'' + b u' = 1$ denkleminin $H_0^1(U)$'da tek bir zayıf çözümü vardır. $u(-x)$ fonksiyonu da bir çözümdür, dolayısıyla $u$ çift fonksiyondur ve $u'(0) = 0$'dır. $x > 0$ için $u'' = \beta u' - 1$'dir, dolayısıyla
$$ u'(x) = -\frac{e^{\beta x} - 1}{\beta} , \qquad u(0) = \int_0^1 \frac{e^{\beta x} - 1}{\beta} \, dx = \frac{e^\beta - 1 - \beta}{\beta^2} . $$
$\beta \to 0$ için bu, $\frac12$'ye yakınsar. $\beta = 10$ için $220.2$'dir. Burada $u'' = -e^{\beta |x|}$ süreklidir, dolayısıyla $u$, $C^2$ sınıfındandır ve @prop:emx-bound uygulanır. Demek ki onun sabitindeki üstel gereklidir.
:::

::: check chk:emx-weak-solutions
1. $u \in H^1(U)$, $\bar U$ üzerinde sürekli olsun ve $\partial U$ üzerinde her noktada $u \le 0$ olsun. Bizim anlamımızda $\partial U$ üzerinde $u \le 0$ mıdır?
2. @thm:emx-weak-solutions teoreminin ispatı $k \ge 0$'ı nerede kullanır?
3. Eşlenik operatör $L^* v = -\operatorname{div}(A^T \nabla v + b v) + cv$'dir. $c = 0$ olsun. Her $\ell$ için $L^* v = \ell$'nin $H_0^1(U)$'da tek bir zayıf çözümü mü vardır?
4. @ex:emx-outward örneğinde $\beta$'nın işaretini değiştirin. Büyük $|\beta|$ için $u(0)$ nedir?
:::
