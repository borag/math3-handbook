---
title: "Temsil teoremi"
source: content/N12-spectral-theory/06-quadratic-forms/03-qfrm-representation.md
source_hash: "dc0fc3e4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kapalı bir formu öz-eşlenik bir operatöre **formlar için temsil teoremi** (representation theorem for forms) dönüştürür. İspatı, form tanım kümesindeki Riesz-Fréchet teoremidir.

::: theorem thm:qfrm-representation (Formlar için temsil teoremi)
$q$, $m$ ile alttan sınırlı kapalı bir form olsun. $D(A) \subset Q(q)$ olan ve şunu sağlayan yalnız bir öz-eşlenik $A$ operatörü vardır:
$$ q(u, v) = \langle u, A v \rangle \qquad (u \in Q(q), \ v \in D(A)) . $$
Ayrıca:

1. $A \ge m$ ve $\inf \sigma(A) = \inf \{ q(u) : u \in Q(q), \ \lVert u \rVert = 1 \}$'dir.
2. $D(A)$, $q$ formunun bir öz tanım kümesidir.
3. $Q(q) = D((A - m)^{1/2})$'dir ve $Q(q)$ üzerinde $q(u, v) = \langle (A - m)^{1/2} u, (A - m)^{1/2} v \rangle + m \langle u, v \rangle$'dir.
4. $D(A)$, bir $f \in \mathcal{H}$'nin bütün $u \in Q(q)$ için $q(u, v) = \langle u, f \rangle$ eşitliğini sağladığı $v \in Q(q)$'ların kümesidir ve o zaman $A v = f$'dir.

Tersine, her öz-eşlenik $A \ge m$ için 3. maddenin sağ tarafı $D((A - m)^{1/2})$ üzerinde kapalı bir formdur ve operatörü $A$'dır.
:::

::: proof
$q$'ya $(1 - m) \lVert u \rVert^2$ eklemek $A$'ya $1 - m$ ekler ve iddiaların hiçbirini değiştirmez, dolayısıyla $m = 1$ olduğunu varsayabiliriz. O zaman $\langle u, v \rangle_q = q(u, v)$ ve $\lVert u \rVert \le \lVert u \rVert_q$'dur.

*Ters.* $f \in \mathcal{H}$ için $|\langle f, u \rangle| \le \lVert f \rVert \lVert u \rVert_q$ olduğundan $u \mapsto \langle f, u \rangle$, $Q(q)$ Hilbert uzayı üzerinde sınırlı bir doğrusal fonksiyoneldir. @thm:hilb-riesz-frechet gereğince $\langle f, u \rangle = q(G f, u)$ olan yalnız bir $G f \in Q(q)$ vardır; yani şu geçerlidir:
$$ q(u, G f) = \langle u, f \rangle \qquad (u \in Q(q)) . $$ {#eq:qfrm-inverse}
$G$ doğrusaldır ve $u = G f$ almak $\lVert G f \rVert_q^2 = \langle G f, f \rangle \le \lVert G f \rVert_q \lVert f \rVert$ verir, dolayısıyla $\lVert G f \rVert \le \lVert G f \rVert_q \le \lVert f \rVert$'dir. $u = G g$ ile $\langle G g, f \rangle = q(G g, G f) = \langle g, G f \rangle$'dir, dolayısıyla $G$ öz-eşleniktir. $G f = 0$ ise $f \perp Q(q)$'dur, dolayısıyla $f = 0$'dır. $w \in Q(q)$, bütün $f$'ler için $q(w, G f) = \langle w, f \rangle = 0$ eşitliğini sağlıyorsa $w = 0$'dır. Demek ki $\operatorname{ran} G$, form normu için $Q(q)$'da ve ayrıca $\mathcal{H}$'de yoğundur.

*Operatör.* $D(A) = \operatorname{ran} G$ ile $A = G^{-1}$ olsun. $v = G f$ ve $v' = G f'$ için $\langle v, A v' \rangle = \langle G f, f' \rangle = \langle f, G f' \rangle = \langle A v, v' \rangle$'dür, dolayısıyla $A$ simetriktir ve görüntüsü $\mathcal{H}$'dir. $0$ gerçek noktasıyla @prop:sadj-real-point gereğince $A$ öz-eşleniktir. $v = G f$ ile @eq:qfrm-inverse, $q(u, v) = \langle u, A v \rangle$ özdeşliğidir.

*Madde 1, 2 ve 4.* $\langle v, A v \rangle = q(v) \ge \lVert v \rVert^2$'dir, dolayısıyla $A \ge 1$'dir. 2. madde $\operatorname{ran} G$'nin yoğunluğudur; onunla, $q(u)$'nun $Q(q)$'nun birim vektörleri üzerindeki infimumu $D(A)$ üzerindeki infimumuna eşittir ve bu, @eq:qfrm-bottom gereğince $\inf \sigma(A)$'dır. 4. madde için, bütün $u$'lar için $q(u, v) = \langle u, f \rangle$ ise bütün $u \in Q(q)$ için $q(u, v - G f) = 0$'dır ve $u = v - G f$ almak $A v = f$ ile $v = G f \in D(A)$ verir.

*Teklik.* $A'$, $D(A') \subset Q(q)$ ve $q(u, v) = \langle u, A' v \rangle$ olan öz-eşlenik bir operatörse 4. madde $A' \subset A$ verir ve @prop:sadj-maximal gereğince $A' = A$'dır.

*Madde 3.* $B = A^{1/2}$ olsun (@def:spub-functional-calculus). @prop:spub-integral gereğince $D(A) \subset D(B)$'dir, $u, v \in D(A)$ için $\langle B u, B v \rangle = \langle u, A v \rangle = q(u, v)$'dir ve $x \in D(B)$ için $\lVert B x \rVert^2 = \int \lambda \, d\mu_x \ge \lVert x \rVert^2$'dir. $D(A)$, $B$'nin bir öz tanım kümesidir: $x \in D(B)$ için $x_n = E([0, n]) x \in D(A)$'dır, $x_n \to x$ ve $B x_n = E([0, n]) B x \to B x$'tir. Demek ki $D(B)$ ve, 2. madde gereğince, $Q(q)$, $D(A)$'nın aynı normdaki tamlamalarıdır; ikisi de aynı Cauchy dizilerinin $\mathcal{H}$'deki limitlerinden oluşur. Demek ki $Q(q) = D(B)$'dir ve orada $q(u, v) = \langle B u, B v \rangle$'dir. $\int (\lambda + 1 - m) \, d\mu_x = \int (\lambda - m) \, d\mu_x + \lVert x \rVert^2$ olduğundan kaydırmayı geri almak 3. maddeyi verir.

*Karşıt.* $A \ge m$ için 3. maddedeki formun form normu, kapalı $(A - m)^{1/2}$ operatörünün grafik normudur, dolayısıyla form kapalıdır. $(A - m)^{1/2}$ öz-eşlenik olduğundan $u \in D((A - m)^{1/2})$ ve $v \in D(A)$ için $\langle (A - m)^{1/2} u, (A - m)^{1/2} v \rangle = \langle u, (A - m) v \rangle$'dir, dolayısıyla formun $(u, v)$'deki değeri $\langle u, A v \rangle$'dir ve teklik, operatörünün $A$ olduğunu gösterir.
:::

Demek ki kapalı formlar ile alttan sınırlı öz-eşlenik operatörler birbirine birebir karşılık gelir. $A$'ya $q$'nun operatörü, $q$'ya da $A$'nın kapalı formu deriz; $Q(A) = Q(q)$, $A$'nın form tanım kümesidir. İspattaki $G$ dönüşümü, $Q(q)$ Hilbert uzayında Lax ve Milgram teoreminin (@thm:hilb-lax-milgram) çözüm operatörüdür.

## Limit olarak form

Kapalı formu $q$ olan $A \ge 0$ için ısı operatörleri $q$'yu geri verir. $u \in \mathcal{H}$ ve $t > 0$ olsun. @prop:spub-integral gereğince şu geçerlidir:
$$ \frac1t \langle u, (1 - e^{-tA}) u \rangle = \int \frac{1 - e^{-t\lambda}}{t} \, d\mu_u(\lambda) . $$
$(1 - e^{-s})/s$, $s > 0$ için azaldığından, $t \downarrow 0$ iken integrali alınan fonksiyon artarak $\lambda$'ya yakınsar. Monoton yakınsaklık (@thm:mct-monotone) ve 3. madde gereğince şu geçerlidir:
$$ \lim_{t \to 0} \frac1t \langle u, (1 - e^{-tA}) u \rangle = \int \lambda \, d\mu_u = \begin{cases} q(u) , & u \in Q(q) , \\ \infty , & u \notin Q(q) , \end{cases} $$ {#eq:qfrm-form-limit}
ve limit artarak elde edilir. @sec:qfrm-positivity bunu kullanır.

::: check chk:qfrm-representation
1. $A$, $\ell^2$'nin $k$-inci koordinatı üzerinde, $k \ge 1$, $(k\pi)^2$ ile çarpma olsun. Kapalı formunu ve form tanım kümesini bulun.
2. 1\. maddenin formu için, $m = 1$'e kaydırmadan sonra, ispattaki $G$ operatörünü bulun.
:::
