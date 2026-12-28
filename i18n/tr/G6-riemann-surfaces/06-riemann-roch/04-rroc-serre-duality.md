---
title: "Serre dualitesi ve teorem"
source: content/G6-riemann-surfaces/06-riemann-roch/04-rroc-serre-duality.md
source_hash: "43c529d6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$D = 0$ için engeller holomorf diferansiyellerdir. Öteki bölenler için engeller, sıfırları ve kutupları $D$ ile belirlenmiş diferansiyellerdir.

## Rezidü eşleşmesi

$X$ üzerindeki bir $D$ böleni için şu küme verilsin:
$$ \Omega(D) = \{ \omega : \omega \text{, } X \text{ üzerinde sıfırdan farklı bir meromorf diferansiyel ve } \operatorname{div} \omega \geq D \} \cup \{ 0 \} . $$ {#eq:rroc-omega-space}
O zaman $\Omega(0) = \Omega(X)$'tir. Pozitif bir $D(p)$ sayısı bir sıfır ister, negatif bir sayı ise bir kutba izin verir. Bu, $L(D)$ için olan kuralın tersidir. $K = \operatorname{div} \omega_0$ olsun. Her meromorf diferansiyel, bir $f$ meromorf fonksiyonuyla $f \omega_0$'dır (@prop:sdf-quotient) ve $\operatorname{div}(f \omega_0) \geq D$, $\operatorname{div} f + K - D \geq 0$ demektir. Demek ki $f \mapsto f \omega_0$ bir $L(K - D) \to \Omega(D)$ izomorfizmasıdır ve
$$ \dim \Omega(D) = l(K - D) . $$ {#eq:rroc-omega-dimension}

::: definition def:rroc-residue-pairing (Rezidü eşleşmesi)
$r \in \mathcal{R}$ ve $X$ üzerindeki bir $\omega$ meromorf diferansiyeli için $\langle r, \omega \rangle$ şöyle tanımlansın:
$$ \langle r, \omega \rangle = \sum_{p \in X} \operatorname{Res}_p(r_p \, \omega) . $$ {#eq:rroc-residue-pairing}
$H^1(D)$ ile $\Omega(D)$'nin *rezidü eşleşmesi*, $r$'nin sınıfını ve $\omega \in \Omega(D)$'yi $\langle r, \omega \rangle$'ya gönderen bilineer dönüşümdür.
:::

::: lean def:rroc-residue-pairing
:::

Toplam sonludur, çünkü sonlu sayıda nokta dışında bütün noktalarda hem $r_p$ hem $\omega$ holomorftur. Eşleşme sınıflar üzerinde iyi tanımlıdır. $\omega \in \Omega(D)$ olsun. $r \in \mathcal{R}(D)$ ise $r_p \omega$'nın $p$'deki mertebesi en az $- D(p) + D(p) = 0$'dır, dolayısıyla rezidüsü yoktur. $r = f \in \mathcal{M}(X)$ ise $\langle f, \omega \rangle$, $f \omega$ meromorf diferansiyelinin bütün rezidülerinin toplamıdır ve bu, @thm:sdf-residue-theorem gereğince $0$'dır.

Bir aile tekrar tekrar kullanılır. $\omega \neq 0$ olsun, $k = \operatorname{ord}_p \omega$ olsun ve $z$, $p$ merkezli bir harita olsun. $\omega$'nın $p$'deki *test ailesinin* $p$'deki filizi $z^{-k - 1}$, başka yerlerdeki filizleri $0$'dır. $a \neq 0$ ile $\omega = (a z^k + \cdots) \, dz$ olduğundan bu ailenin $\omega$ ile eşleşmesi $a \neq 0$'dır.

::: example ex:rroc-pairing (Cins 2'de sonsuzdaki eşleşme)
$y^2 = x^5 - 1$ üzerinde, $\infty$'da $x = 1/u$, $y = v/u^3$ ve $v^2 = u - u^6$ olan $v$ haritasını kullanın. O zaman $u = v^2 + O(v^{12})$ olur ve
$$ \frac{dx}{y} = - \frac{u \, du}{v} = - 2 v^2 \big( 1 + O(v^{10}) \big) \, dv , \qquad \frac{x \, dx}{y} = - \frac{du}{v} = - 2 \big( 1 + O(v^{10}) \big) \, dv . $$
@fig:rroc-pairing, $n = 1, \dots, 5$ için, $\infty$'daki filizi $v^{-n}$ ve başka yerlerdeki filizleri $0$ olan ailelerle eşleşmeleri gösterir. Bunlardan yalnızca ikisi $0$ değildir. Demek ki $v^{-1}$ ve $v^{-3}$, $H^1(0)$'ın bir tabanını temsil eder. $v^{-2}$, $v^{-4}$ ve $v^{-5}$'in sınıfları $0$'dır ve gerçekten de $x$, $x^2$ ve $y$'nin $\infty$'daki esas kısımları bunlardır.
:::

::: figure fig:rroc-pairing {fig=g6-rroc-pairing width=0.8}
$D = 0$ için $y^2 = x^5 - 1$ üzerinde $\operatorname{Res}_\infty(v^{-n} \omega)$ sayıları. Satırlar $\Omega(X)$'in $dx/y$, $x \, dx/y$ tabanı, sütunlar $v^{-n}$ kuyruklarıdır. Son satır, varsa, esas kısmı bu olan bir fonksiyonun adını verir.
:::

## Serre dualitesi

::: theorem thm:rroc-serre-duality (Serre dualitesi) {lean="none: the proof needs the residue theorem on a compact surface for the residue pairing, which Mathlib does not have"}
$D$, kompakt bir $X$ Riemann yüzeyi üzerinde bir bölen olsun. Rezidü eşleşmesi, $\Omega(D)$'den $H^1(D)$'nin dual uzayına bir izomorfizma verir. Özel olarak
$$ h^1(D) = l(K - D) . $$ {#eq:rroc-serre-dimension}
:::

Bu, kompakt bir Riemann yüzeyi üzerindeki bölenler için **Serre dualitesi**dir (Serre duality). İspat için, $H^1(D)$ üzerindeki bir fonksiyoneli, $\mathcal{R}(D)$ üzerinde ve $\mathcal{M}(X)$ üzerinde $0$ olan bir $\varphi \colon \mathcal{R} \to \mathbb{C}$ doğrusal dönüşümü olarak görürüz. $f \in \mathcal{M}(X)$ ve böyle bir $\varphi$ için $f \varphi$ şöyle tanımlansın:
$$ (f \varphi)(r) = \varphi(f r) , \qquad r \in \mathcal{R} . $$
$f \in L(A)$ ve $r \in \mathcal{R}(D - A)$ ise $f r \in \mathcal{R}(D)$'dir, çünkü $-A(p) - (D(p) - A(p)) = -D(p)$'dir. Demek ki $f \varphi$, $\mathcal{R}(D - A)$ üzerinde ve $\mathcal{M}(X)$ üzerinde $0$'dır: $H^1(D - A)$ üzerinde bir fonksiyoneldir. Bir diferansiyelin $\varphi_\omega(r) = \langle r, \omega \rangle$ fonksiyoneli için $f \varphi_\omega = \varphi_{f \omega}$'dır.

::: lemma lem:rroc-functionals (İki fonksiyonel bir çarpan kadar farklıdır) {lean="none: the proof uses the first form of the Riemann-Roch theorem, which Mathlib does not have"}
$\varphi_1$ ve $\varphi_2$, $H^1(D)$ üzerinde sıfırdan farklı fonksiyoneller olsun. $f_1 \varphi_1 = f_2 \varphi_2$ olan, sıfırdan farklı $f_1, f_2 \in \mathcal{M}(X)$ vardır.
:::

::: proof
$p \in X$ olsun ve $n > \max(0, \deg D)$ olan bir $n$ tam sayısıyla $A = n p$ olsun. $H^1(D - A)$'nın dual uzayına giden
$$ L(A) \times L(A) \to H^1(D - A)^* , \qquad (f_1, f_2) \mapsto f_1 \varphi_1 - f_2 \varphi_2 , $$
dönüşümü doğrusaldır. $A$ efektif böleni için Riemann eşitsizliği gereğince sol tarafın boyutu en az $2(n + 1 - g)$'dir. $\deg(D - A) < 0$ olduğundan $l(D - A) = 0$'dır ve @thm:rroc-first-form sağ tarafın boyutunu verir:
$$ h^1(D - A) = - (\deg D - n + 1 - g) = n - \deg D - 1 + g . $$
Sol taraf $2n$ gibi, sağ taraf $n$ gibi büyür. $n > 3g - 3 - \deg D$ için sol taraf daha büyüktür, dolayısıyla $f_1 \varphi_1 = f_2 \varphi_2$ olan bir $(f_1, f_2) \neq (0, 0)$ vardır. $f_1 = 0$ olduğunu varsayın. O zaman $f_2 \neq 0$'dır ve her $r \in \mathcal{R}$ için $\varphi_2(f_2 r) = 0$'dır. Her $s \in \mathcal{R}$, $r = s/f_2$ ile $f_2 r$'dir, dolayısıyla $\varphi_2 = 0$ olur ve bu varsayıma aykırıdır. Demek ki $f_1 \neq 0$'dır ve aynı biçimde $f_2 \neq 0$'dır.
:::

::: proof (@thm:rroc-serre-duality teoreminin ispatı)
*Adım 1. Dönüşüm birebirdir.* $\omega \in \Omega(D)$ sıfırdan farklı olsun. $\omega$'nın herhangi bir noktadaki test ailesiyle eşleşmesi $0$ değildir. Demek ki $\varphi_\omega \neq 0$'dır.

*Adım 2. Tek bir diferansiyelle karşılaştırma.* $\varphi \neq 0$, $H^1(D)$ üzerinde bir fonksiyonel olsun. $\omega_0$, $X$ üzerinde sıfırdan farklı herhangi bir meromorf diferansiyel ve $K_0 = \operatorname{div} \omega_0$ olsun. $D_0$, $D_0(p) = \min(D(p), K_0(p))$ olan bölen olsun. O zaman $D_0 \leq D$ ve $D_0 \leq K_0$'dır, dolayısıyla $\varphi$ ile $\varphi_{\omega_0}$'ın ikisi de $\mathcal{R}(D_0)$ üzerinde ve $\mathcal{M}(X)$ üzerinde $0$'dır. $K_0$ böleni için adım 1 gereğince $\varphi_{\omega_0} \neq 0$'dır. $D_0$ için @lem:rroc-functionals gereğince $f_1 \varphi = f_2 \varphi_{\omega_0}$ olan, sıfırdan farklı $f_1, f_2 \in \mathcal{M}(X)$ vardır.

*Adım 3. $\varphi$'nin diferansiyeli.* $\omega = (f_2/f_1) \, \omega_0$ olsun. $s \in \mathcal{R}$ için
$$ \varphi(s) = (f_1 \varphi)(s/f_1) = (f_2 \varphi_{\omega_0})(s/f_1) = \varphi_{\omega_0}(f_2 s/f_1) = \langle s, \omega \rangle . $$ {#eq:rroc-representation}

*Adım 4. $\omega$'nın böleni en az $D$'dir.* Bir $p$ için $k = \operatorname{ord}_p \omega < D(p)$ olduğunu varsayın. $\omega$'nın $p$'deki $s$ test ailesinin $p$'deki mertebesi $-k - 1 \geq - D(p)$'dir, dolayısıyla $s \in \mathcal{R}(D)$ ve $\varphi(s) = 0$ olur. Ama $\langle s, \omega \rangle \neq 0$'dır ve bu, @eq:rroc-representation eşitliğine aykırıdır. Demek ki $\omega \in \Omega(D)$ ve $\varphi = \varphi_\omega$'dır.

Demek ki $\Omega(D)$'den $H^1(D)$'nin dual uzayına giden dönüşüm bir izomorfizmadır. @thm:rroc-first-form gereğince $H^1(D)$ sonlu boyutludur, dolayısıyla dual uzayının boyutu da aynıdır. @eq:rroc-omega-dimension ile bu, @eq:rroc-serre-dimension eşitliğidir.
:::

Adım 1 kolay yarıdır. $l(K - D) \leq h^1(D)$'yi verir. Öteki yarı, bir fonksiyonu diferansiyellerden başka hiçbir şeyin engelleyemeyeceğini söyler ve büyük $n$ için sayımı gerektirir.

## Teorem

::: theorem thm:rroc-riemann-roch (Riemann-Roch teoremi) {lean="none: Mathlib has no Riemann-Roch theorem for compact Riemann surfaces"}
$D$ bir bölen ve $K$ bir kanonik bölen olsun; ikisi de cinsi $g$ olan kompakt bir $X$ Riemann yüzeyi üzerinde olsun. O zaman
$$ l(D) - l(K - D) = \deg D + 1 - g . $$ {#eq:rroc-riemann-roch}
:::

::: proof
@thm:rroc-serre-duality içindeki $h^1(D) = l(K - D)$'yi @thm:rroc-first-form içinde yerine koyun.
:::

Bu, **Riemann-Roch teoremi**dir (Riemann-Roch theorem). Sol taraf fonksiyonlar ve diferansiyeller hakkındadır, sağ taraf ise yalnızca $D$'nin derecesine ve $X$'in topolojisine ihtiyaç duyar. Genel olarak soldaki iki terimin hiçbiri derecenin bir fonksiyonu değildir, ama farkları öyledir. Sözle, $D$ efektif olduğunda $l(K - D)$, $D$ üzerinde sıfır olan diferansiyellerin uzayının boyutudur.

İki özel durum formülün kontrolüdür. $D = 0$ için formül $1 - l(K) = 1 - g$ olduğunu söyler, dolayısıyla $l(K) = g$'dir. $D = K$ için $g - 1 = \deg K + 1 - g$ olduğunu söyler, dolayısıyla $\deg K = 2g - 2$'dir. Bu, zaten bildiğimiz @thm:sdf-degree teoremidir. Formül simetriktir: $D$'nin yerine $K - D$ konursa iki taraf da işaret değiştirir.

::: example ex:rroc-check-genus-two (Cins 2'de bütün terimler)
$y^2 = x^5 - 1$ üzerinde $K = 2 \infty$ alın. @ex:rroc-degree-two içindeki $D = Q_0 + \infty$ için teorem $l(K - D) = l(D) - 1 = 0$ verir. Demek ki $0$ dışında hiçbir holomorf diferansiyel hem $Q_0$'da hem $\infty$'da sıfır olmaz. Gerçekten $(a + b x) \, dx/y$, $\infty$'da yalnızca $b = 0$ için sıfır olur ve $dx/y$'nin $\infty$ dışında sıfırı yoktur. $D = 2 \infty$ için $l(K - D) = l(0) = 1$ buluruz ve bu, $dx/y$'nin kendisidir.
:::

::: check chk:rroc-serre-duality
1. $p \in X$ olsun. $h^1(-p)$'yi birinci biçimden bulun ve $l(K + p) = g$ olduğunu çıkarın. Bu, tek bir basit kutbu olan diferansiyeller hakkında ne söyler?
2. $\deg D = 2g - 2$ olsun. $D \sim K$ ise $l(D) = g$, aksi hâlde $l(D) = g - 1$ olduğunu gösterin.
3. Bir simit üzerinde, $a \neq b$ olmak üzere $D = [a] - [b]$ için @eq:rroc-riemann-roch eşitliğini kontrol edin.
:::
