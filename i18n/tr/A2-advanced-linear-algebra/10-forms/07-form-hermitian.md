---
title: Hermitsel formlar
source: content/A2-advanced-linear-algebra/10-forms/07-form-hermitian.md
source_hash: "fd4d3b80"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Eşlenik simetrik formlar

Karmaşık bir uzayda çift doğrusal bir form uzunlukları ölçemez. Bu formda $B(cv, cv) = c^2B(v, v)$ olur ve $c^2 = i$ olan bir $c$ sayısı için iki taraf yalnızca $B(v, v) = 0$ olduğunda gerçektir. Bu yüzden $\mathbb{C}$ üzerinde uzunluklar ve enerjiler için kullanılan formlar Bölüm 8'dekilerdir: ikinci değişkende doğrusal, birinci değişkende eşlenik doğrusal.

::: definition def:form-hermitian (Hermitsel form)
$V$ karmaşık bir vektör uzayı olsun. $V$ üzerinde bir **Hermitsel form** (Hermitian form), ikinci değişkende doğrusal olan ve her $u$ ile $v$ için $H(v, u) = \overline{H(u, v)}$ koşulunu sağlayan bir $H : V \times V \to \mathbb{C}$ dönüşümüdür.
:::

::: lean def:form-hermitian
:::

İki koşul birlikte $H$'yi birinci değişkende eşlenik doğrusal yapar: $H(cu, v) = \overline{c}H(u, v)$. Ayrıca her $v$ için $H(v, v)$ gerçek olur. Hermitsel iç çarpım (@def:cip-hermitian-inner-product), her $v \neq 0$ için $H(v, v) > 0$ olan bir Hermitsel formdur. $\mathbb{C}^2$ üzerindeki $H(z, w) = \overline{z_1}w_1 - \overline{z_2}w_2$ formu Hermitseldir ve $H(z, z) = |z_1|^2 - |z_2|^2$ her iki işareti de alır.

$v_1, \dots, v_n$ tabanında, $a_{jk} = H(v_j, v_k)$ elemanlarından oluşan $A$ matrisi Hermitseldir, $A^* = A$, ve $x$ ile $y$ koordinat vektörleri için $H(u, v) = x^*Ay$ olur. $P$'nin sütunları ikinci bir tabanı veriyorsa yeni matris $P^*AP$'dir. Eşlenik, birinci değişken eşlenik doğrusal olduğu için ortaya çıkar. $V$'nin bir iç çarpımı varsa ve taban ortonormal ise, matrisi $A$ olan $T$ operatörü için $H(u, v) = \langle u, Tv \rangle$ olur ve $T$ öz-eşleniktir.

## Eylemsizlik

::: theorem thm:form-hermitian-inertia (Hermitsel formlar için Sylvester yasası) {lean="none: Mathlib has the signature of a real quadratic form, but not the law of inertia for Hermitian forms"}
$H$, $n$ boyutlu karmaşık bir $V$ uzayında bir Hermitsel form olsun. O zaman $V$'nin, $j \neq k$ için $H(v_j, v_k) = 0$ olan ve her $H(v_k, v_k)$ değeri $1$, $-1$ ya da $0$ olan bir $v_1, \dots, v_n$ tabanı vardır. Bu değerlerin her birinin kaç kez geçtiğini gösteren $n_+$, $n_-$ ve $n_0$ sayıları tabana bağlı değildir. $H$'nin her $A$ matrisi için $n_+$ ve $n_-$, $A$'nın pozitif ve negatif özdeğerlerini katlılıklarıyla birlikte sayar.
:::

::: proof
$A$ matrisi normaldir, bu yüzden @thm:spec-complex gereğince $U$ üniter ve $D$ köşegen olmak üzere $A = UDU^*$ olur ve @thm:cip-self-adjoint-real gereğince $D$'nin köşegen elemanları gerçektir. $U^* = U^{-1}$ olduğundan $D = U^*AU$ matrisi, $U$'nun sütunlarından oluşan tabanda $H$'nin matrisidir. $d_k \neq 0$ olan her taban vektörünü $\sqrt{|d_k|}$ sayısına bölelim. Bu, teoremdeki tabanı verir ve bu tabandaki sayılar, özdeğerlerin işaretlerinin sayılarıdır. @thm:form-sylvester teoreminin ispatı, $H(u, u)$ gerçek olduğu için karmaşık alt uzaylara kelimesi kelimesine uygulanır. Böylece $n_+$, her $u \neq 0$ için $H(u, u) > 0$ olan bir alt uzayın en büyük boyutudur ve aynısı $n_-$ için de geçerlidir.
:::

Böylece iki Hermitsel matris, $A' = P^*AP$ anlamında ancak ve ancak imzaları aynıysa kongrüenttir. Simetrik yok etme bir değişiklikle çalışır. $a_{ki}$ elemanını sıfırlamak için $v_i$ yerine $v_i - (a_{ki}/a_{kk})v_k$ alın; sütun işlemi, satır işleminin eşleniğidir. Sıfır pivotun onarımı dikkat ister, çünkü $H(v_k + v_j, v_k + v_j) = a_{kk} + a_{jj} + 2\operatorname{Re}a_{kj}$ olur ve $\operatorname{Re}a_{kj}$ 0 olabilir. O zaman bunun yerine $v_k + iv_j$ işe yarar.

Bir Hermitsel form, $q(v) = H(v, v)$ gerçek değerleri tarafından belirlenir. @eq:cip-operator-polarization eşitliğinin ispatı şunu verir:
$$ H(u, v) = \frac14\sum_{k=0}^{3} i^k\,q(i^ku + v) . $$ {#eq:form-hermitian-polarization}
Bu, @eq:form-polarization eşitliğinin rolünü oynar ve cisim üzerinde hiçbir koşul gerektirmez.

## Gerçek bakış

$n$ boyutlu karmaşık bir $V$ uzayı aynı zamanda $2n$ boyutlu gerçek bir uzaydır. Bir Hermitsel form, bu uzayda $H = S + i\,\omega$ olarak iki gerçek forma ayrılır. Gerçek kısım $S(u, v) = \operatorname{Re}H(u, v)$, $\mathbb{R}$ üzerinde simetrik bir çift doğrusal formdur. Sanal kısım $\omega(u, v) = \operatorname{Im}H(u, v)$ alternedir, çünkü $H(v, v)$ gerçektir. İki kısım $\omega(u, v) = S(iu, v)$ ile bağlıdır. $\mathbb{C}^n$'nin standart iç çarpımını alın ve $z_k = x_k + iy_k$ yazın. O zaman gerçek kısım $\mathbb{R}^{2n}$'nin standart iç çarpımıdır, sanal kısım ise @sec:form-alternating kısmındaki standart $\omega$ formudur; $x_k$ konumlar, $y_k$ momentumlardır. Böylece kitabın bu kesimindeki üç yapı birbirine uyar: bir iç çarpım, bir simetrik form ve bir simplektik form. $S$'nin imzası @exr:form-hermitian-real-part alıştırmasında hesaplanır.

Hermitsel $2 \times 2$ matrisler ikinci bir bağ verir. Bunlar 4 boyutlu gerçek bir uzay oluşturur; bu uzayın koordinatları şu ifadedeki $t$, $x$, $y$ ve $z$ sayılarıdır:
$$ X = \begin{pmatrix} t + x & y - iz \\ y + iz & t - x \end{pmatrix}, \qquad \det X = t^2 - x^2 - y^2 - z^2 . $$ {#eq:form-hermitian-det}
Yani determinant, imzası $(1, 3)$ olan gerçek bir kuadratik formdur: uzay ve zaman formu. @thm:form-hermitian-inertia gereğince $X$'in Hermitsel form olarak imzası, $\det X > 0$ ve $t > 0$ iken $(2, 0)$, $\det X > 0$ ve $t < 0$ iken $(0, 2)$, $\det X < 0$ iken $(1, 1)$'dir. @fig:form-hermitian-cone içindeki resim, $z = 0$ durumunu, yani gerçek simetrik matrisleri gösterir.

::: figure fig:form-hermitian-cone {fig=a2-form-hermitian-cone width=0.75}
$\begin{pmatrix} t + x & y \\ y & t - x \end{pmatrix}$ gerçek simetrik $2 \times 2$ matrisleri $(x, y, t)$ noktaları olarak. $t^2 = x^2 + y^2$ konisi, tekil matrislerin kümesidir. Üst yarısının içinde (renkli) matris pozitif tanımlı, alt yarısının içinde (gri) negatif tanımlıdır; koninin dışında imzası $(1, 1)$'dir. Bölüm 9'daki pozitif operatörler kapalı üst yarıyı doldurur.
:::

::: check chk:form-hermitian
Matrisi $\begin{pmatrix} 1 & 2i \\ -2i & 1 \end{pmatrix}$ olan Hermitsel form için $\mathbb{C}^2$'nin ortogonal bir tabanını ve formun imzasını bulun.
:::
