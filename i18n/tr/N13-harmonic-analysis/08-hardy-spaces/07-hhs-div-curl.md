---
title: "Çarpımlar"
source: content/N13-harmonic-analysis/08-hardy-spaces/07-hhs-div-curl.md
source_hash: "a7a653a1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$E \in L^p$ ve $B \in L^{p'}$, $\mathbb{R}^n$ üzerinde vektör alanlarıysa $E \cdot B = \sum_i E_i B_i$, Hölder eşitsizliği gereğince $L^1$'dedir. $\operatorname{div} E = 0$ ve $B = \nabla v$ ise $E \cdot B = \operatorname{div}(vE)$'dir ve alanlar azalıyorsa integrali $0$'dır.

$L^p$'deki alanlar için iki koşulu da distribüsyonlar anlamında okuruz. $L^1_{\mathrm{loc}}$'daki $E = (E_1, \dots, E_n)$ ve $B = (B_1, \dots, B_n)$ için $\operatorname{div} E = 0$ koşulu, bütün $\psi \in C_c^\infty(\mathbb{R}^n)$'ler için $\int E \cdot \nabla \psi \, dx = 0$ demektir. $\operatorname{curl} B = 0$ koşulu, böyle bütün $\psi$'ler ve bütün $i, j$'ler için $\int (B_i \, \partial_j \psi - B_j \, \partial_i \psi) \, dx = 0$ demektir.

::: theorem thm:hhs-div-curl ($H^1$'de div-curl teoremi) {lean="none: new; Mathlib has no Hardy spaces of functions on the space"}
$n \ge 2$ ve $1 < p < \infty$ olsun. Distribüsyonlar anlamında $\operatorname{div} E = 0$ olan $E \in L^p(\mathbb{R}^n; \mathbb{C}^n)$ ve $\operatorname{curl} B = 0$ olan $B \in L^{p'}(\mathbb{R}^n; \mathbb{C}^n)$ alın. O zaman $E \cdot B \in H^1(\mathbb{R}^n)$ ve
$$ \lVert E \cdot B \rVert_{H^1} \le C \, \lVert E \rVert_p \, \lVert B \rVert_{p'} $$ {#eq:hhs-div-curl}
olur; burada $C$ yalnızca $n$ ve $p$'ye bağlıdır.
:::

Buna **$H^1$'de div-curl teoremi** (div-curl theorem in $H^1$) denir [@coifmanlions1993]. @thm:hhs-maximal gereğince $E \cdot B$'nin pürüzsüz ağırlıklarla ortalamalarını sınırlamalıyız. Kısmi integral alırız. Sıradaki eşitsizlik o zaman, Hölder eşitsizliğinin gerektirdiğinden daha küçük bir üsle, $|\nabla v|$'nin bir ortalamasını geri verir, dolayısıyla maksimal teoremi kullanabiliriz.

::: lemma lem:hhs-poincare (Bir yuvar üzerinde Sobolev-Poincaré eşitsizliği) {lean="none: Mathlib has Sobolev inequalities for functions with compact support, but no version with a mean over a ball"}
$1 < r < n$ ve $\frac1q = \frac1r - \frac1n$ olsun. Yalnızca $n$ ve $r$'ye bağlı, şu özelliği taşıyan bir $C$ vardır. $D$, yarıçapı $t$ olan bir yuvar, $v$, $\overline D$'nin bir komşuluğu üzerinde $C^1$ sınıfından ve $v_D$, $v$'nin $D$ üzerindeki ortalaması olsun. O zaman
$$ \Big( \frac{1}{|D|} \int_D |v - v_D|^q \, dx \Big)^{1/q} \le C \, t \, \Big( \frac{1}{|D|} \int_D |\nabla v|^r \, dx \Big)^{1/r} . $$ {#eq:hhs-poincare}
:::

::: proof
$D$ üzerinde $F = |\nabla v|$, başka yerde $F = 0$ olsun. $x, y \in D$ ve $|\theta| = 1$ olmak üzere $y = x + \rho \theta$ olsun. $x$'ten $y$'ye doğru parçası $D$'nin içindedir, dolayısıyla $|v(y) - v(x)| \le \int_0^\infty F(x + s \theta) \, ds$'dir. $\rho < 2t$ olan kutupsal koordinatlarda (@thm:cvar-polar) $y \in D$ üzerinden ortalama alırız:
$$ |v(x) - v_D| \le \frac{1}{|D|} \int_0^{2t} \rho^{n-1} \, d\rho \int_{|\theta| = 1} \int_0^\infty F(x + s \theta) \, ds \, d\sigma(\theta) = \frac{2^n}{n \omega_n} \int_{\mathbb{R}^n} \frac{F(w)}{|x - w|^{n-1}} \, dw . $$
Son integral, $a = 1$ ile @thm:hip-hls teoremindeki $T_1 F(x)$'tir. Demek ki $\lVert (v - v_D) 1_D \rVert_q \le C \lVert F \rVert_r$'dir. $|D|^{1/q}$'ya bölün; burada $|D|^{-1/q} = |D|^{1/n} |D|^{-1/r} = \omega_n^{1/n} \, t \, |D|^{-1/r}$'dir.
:::

::: proof (@thm:hhs-div-curl teoreminin ispatı)
*Üsler.* Şunu sağlayan bir $s$ seçin:
$$ \max \Big( \frac1p, \frac1n \Big) < \frac1s < \min \Big( 1, \frac1p + \frac1n \Big) , \qquad \text{ve şöyle olsun: } \quad \frac1r = 1 + \frac1n - \frac1s . $$ {#eq:hhs-exponents}
$p > 1$ ve $n \ge 2$ olduğundan böyle bir $s$ vardır. O zaman $1 < s < p$'dir. $\frac1s < 1$ ve $\frac1s > \frac1n$'den $1 < r < n$ elde ederiz ve $\frac1s < \frac1p + \frac1n$, $\frac1r > 1 - \frac1p = \frac{1}{p'}$ verir, dolayısıyla $r < p'$'dür. Üstelik $\frac1r - \frac1n = 1 - \frac1s = \frac{1}{s'}$'dür.

*Pürüzsüz alanlar.* Önce $E$ ve $B$ ayrıca $C^\infty$ sınıfından olsun. O zaman her noktada $\operatorname{curl} B = 0$'dır. @thm:poincare-lemma teoremini $B$'nin gerçek ve sanal kısmı için kullanırız ve $v \in C^\infty(\mathbb{R}^n)$ ile $B = \nabla v$ elde ederiz. $\int \Phi = 1$ olan $\Phi \in C_c^\infty(\mathbb{R}^n)$, $B_1(0)$ yuvarının dışında $0$ olsun. $x$ ve $t > 0$'ı sabit tutalım, $D$, $B_t(x)$ yuvarı ve $c = v_D$ olsun. $\operatorname{div} E = 0$ olduğundan $E \cdot B = \operatorname{div}((v - c) E)$'dir. Kısmi integral alırız:
$$ (E \cdot B) * \Phi_t(x) = \frac1t \int_D (v(y) - c) \, E(y) \cdot (\nabla \Phi)_t(x - y) \, dy . $$
$|(\nabla \Phi)_t| \le \frac{C}{|D|}$ olduğundan $s$ ve $s'$ ile Hölder eşitsizliği ve $q = s'$ ile @lem:hhs-poincare şunu verir:
$$ |(E \cdot B) * \Phi_t(x)| \le C \Big( \frac{1}{|D|} \int_D |E|^s \Big)^{1/s} \Big( \frac{1}{|D|} \int_D |B|^r \Big)^{1/r} . $$ {#eq:hhs-local}
Buradan her noktada $M_\Phi(E \cdot B) \le C \, (M|E|^s)^{1/s} (M|B|^r)^{1/r}$'dir. $s < p$ ve $r < p'$ olduğundan $M$, $L^{p/s}$ ve $L^{p'/r}$ üzerinde sınırlıdır (@prop:ldiff-maximal-lp). Demek ki Hölder eşitsizliği gereğince
$$ \lVert M_\Phi (E \cdot B) \rVert_1 \le C \, \big\lVert (M|E|^s)^{1/s} \big\rVert_p \, \big\lVert (M|B|^r)^{1/r} \big\rVert_{p'} \le C \, \lVert E \rVert_p \, \lVert B \rVert_{p'} . $$ {#eq:hhs-div-curl-smooth}

*Bütün alanlar.* $\varphi$ bir yumuşatıcı, $E^k = E * \varphi_{1/k}$ ve $B^k = B * \varphi_{1/k}$ olsun. Bu alanlar $C^\infty$ sınıfındandır ve $\psi(y) = \varphi_{1/k}(x - y)$ ile tanım gereğince $\operatorname{div} E^k = 0$ ve $\operatorname{curl} B^k = 0$'ı sağlarlar. @prop:lsp-mollify gereğince $L^p$'de $E^k \to E$ ve $L^{p'}$'de $B^k \to B$'dir. Demek ki $L^1$'de $E^k \cdot B^k \to E \cdot B$'dir ve bütün $x$ ve $t$ için $(E^k \cdot B^k) * \Phi_t(x) \to (E \cdot B) * \Phi_t(x)$'tir. Buradan $M_\Phi(E \cdot B) \le \liminf_k M_\Phi(E^k \cdot B^k)$'dir. Fatou lemması (@thm:mct-fatou) gereğince @eq:hhs-div-curl-smooth, sağ tarafı $E^k$ ve $B^k$ için olmak üzere, $E$ ve $B$ için de geçerlidir; oradaki normlar en çok $\lVert E \rVert_p$ ve $\lVert B \rVert_{p'}$'dür. Şimdi @thm:hhs-maximal teoremini kullanın.
:::

## Determinantlar

::: corollary cor:hhs-jacobian (Jacobi determinantları) {lean="none: new; Mathlib has no Hardy spaces of functions on the space"}
$n \ge 2$ olsun ve $u_i \in W^{1,n}(\mathbb{R}^n)$ gerçek olmak üzere $u = (u_1, \dots, u_n)$ olsun. O zaman $\det Du \in H^1(\mathbb{R}^n)$ ve $\lVert \det Du \rVert_{H^1} \le C_n \prod_{i=1}^n \lVert \nabla u_i \rVert_n$'dir.
:::

::: proof
Önce $u_i$'ler ayrıca $C^\infty$ sınıfından olsun. Birinci satıra göre açılım $\det Du = E \cdot \nabla u_1$'dir; burada $E_j$, $\partial_j u_1$'in kofaktörüdür ve $|E| \le C \prod_{i \ge 2} |\nabla u_i|$'dir. Demek ki Hölder eşitsizliği gereğince $E \in L^{n/(n-1)}$'dir. $\operatorname{div} E = 0$ olduğunu ileri sürüyoruz. $\sum_j \partial_j E_j$ toplamı şu terimlerden oluşur:
$$ \operatorname{sgn}(\pi) \; \partial_{\pi(1)} \partial_{\pi(i)} u_i \prod_{m \ne 1, i} \partial_{\pi(m)} u_m , \qquad \pi \text{ bir permütasyon}, \; i \ge 2 . $$
$\pi(1)$ ve $\pi(i)$ değerlerinin yerlerini değiştirirsek işaret değişir, geri kalanı değişmez. Demek ki terimler ikişer ikişer birbirini götürür. $\operatorname{curl} \nabla u_1 = 0$ olduğundan $p = \frac{n}{n-1}$ ile @thm:hhs-div-curl iddiayı verir.

Bütün $u_i \in W^{1,n}$'ler için yumuşatırız. $u^k = u * \varphi_{1/k}$'nin determinantları $L^1$'de $\det Du$'ya yakınsar ve önceki gibi $M_\Phi$ için Fatou lemmasını kullanırız.
:::

$n = 2$ için $E = (\partial_2 u, -\partial_1 u)$ ve $B = \nabla v$ alanlarının çarpımı $E \cdot B = - \det D(u, v)$'dir.

::: example ex:hhs-determinant (İki işareti de olan bir çarpım)
Düzlemde $u = x_1 e^{-|x|^2/2}$ ve $v = x_2 e^{-|x|^2/2}$ olsun. O zaman
$$ - E \cdot B = \det D(u, v) = e^{-|x|^2} \big( (1 - x_1^2)(1 - x_2^2) - x_1^2 x_2^2 \big) = (1 - |x|^2) \, e^{-|x|^2} . $$
Determinant birim diskin içinde pozitif, dışında negatiftir (@fig:hhs-div-curl). İki parçanın integralleri $\frac{\pi}{e}$ ve $- \frac{\pi}{e}$'dir.
:::

::: figure fig:hhs-div-curl {fig=n13-hhs-div-curl width=0.95}
@ex:hhs-determinant örneğinin alanları. Solda: $u$'nun düzey eğrileri olan, $E$ alanının eğrileri ve $v$'nin düzey eğrileri (kesikli). Sağda: $12$ noktada $E$'nin (kalın oklar) ve $B$'nin yönleri. Birim diskin içinde $E \cdot B < 0$, dışında $E \cdot B > 0$'dır. Birim çember üzerinde iki eğri ailesi birbirine teğettir.
:::

Bir yuvar üzerinde $\det Du \ge 0$ ise @exr:hhs-positive gereğince $\det Du \cdot \log^+ \det Du$, daha küçük her eşmerkezli yuvar üzerinde integrallenebilirdir.

::: check chk:hhs-div-curl
1. İspat $n \ge 2$'yi nerede kullanır?
2. $n = 2$ ve $p = 2$ olsun. @eq:hhs-exponents içinde hangi $s$'lere izin vardır? $s = \frac43$ için $r$'yi bulun.
3. $L^2(\mathbb{R}^2; \mathbb{R}^2)$'de $\operatorname{div} E = 0$ ve $E \cdot B \notin H^1$ olan $E$ ve $B$ bulun.
:::
