---
title: "Faz uzayında koordinat değiştirmek"
source: content/C8-classical-mechanics/08-canonical-transformations/01-cano-opening.md
source_hash: "28cd0c67"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$q = (q^1, \dots, q^n)$ ve $p = (p_1, \dots, p_n)$, $T^*Q$'nun doğal koordinatları olsun. Kanonik form $\omega = \sum_i dq^i \wedge dp_i$'dir (@thm:dfm-symplectic-canonical). Bir $H$ fonksiyonunun $X_H$ alanı $i_{X_H}\omega = dH$ ile tanımlanır ve integral eğrileri @eq:dfm-hamilton-equations Hamilton denklemlerinin çözümleridir. Demek ki denklemler koordinatlara yalnızca $\omega$ aracılığıyla bağlıdır. $\omega$'yı koruyan bir dönüşüm onların biçimini korumak zorundadır.

## Formu koruyan dönüşümler

::: definition def:cano-canonical-transformation (Kanonik dönüşüm) {lean="none: math3-lean has this definition for symplectic manifolds that are open sets of vector spaces, not yet for all symplectic manifolds"}
$(N, \omega)$ ve $(\bar{N}, \bar\omega)$, aynı $2n$ boyutlu simplektik manifoldlar olsun (@def:dfm-symplectic-form). Pürüzsüz bir $\Phi \colon N \to \bar{N}$ dönüşümü şunu sağlıyorsa bir **kanonik dönüşüm**dür (canonical transformation), başka bir deyişle kanoniktir:
$$ \Phi^*\bar\omega = \omega . $$ {#eq:cano-canonical}
:::

Sözcüğün bu bölümdeki anlamı budur. Bazı kitaplar, $c \ne 0$ sabitiyle $\Phi^*\bar\omega = c\,\omega$'ya da izin verir, bazıları da $\Phi$'nin $t$'ye bağlı olmasına izin verir. Bölüm 9 zamana bağlı dönüşümleri ele alır.

Kanonik bir dönüşüm bir [[local-diffeomorphism|yerel difeomorfizmadır]]. Gerçekten de $d\Phi_z(v) = 0$ ise bütün $w$'ler için $\omega_z(v, w) = \bar\omega(d\Phi_z v, d\Phi_z w) = 0$'dır, dolayısıyla $v = 0$'dır. Ama @ex:cano-polar örneğinin göstereceği gibi, birebir olması gerekmez. $(\Psi \circ \Phi)^* = \Phi^*\Psi^*$ olduğundan, kanonik dönüşümlerin bileşkeleri kanoniktir ve kanonik bir difeomorfizmanın tersi de kanoniktir.

::: definition def:cano-canonical-coordinates (Kanonik koordinatlar) {lean="none: math3-lean has this definition for a phase space that is an open set of a vector space, not yet for every symplectic manifold"}
$2n$ boyutlu bir simplektik manifoldun açık bir $U$ kümesi üzerindeki **kanonik koordinatlar** (canonical coordinates), $U$ üzerinde $\omega = \sum_i dq^i \wedge dp_i$ olan bir $(q^1, \dots, q^n, p_1, \dots, p_n)$ haritasıdır.
:::

Başka bir deyişle harita, standart formuyla $\mathbb{R}^{2n}$'ye kanonik bir dönüşümdür. $T^*Q$'nun doğal koordinatları, $Q$'nun her haritası için, kanonik koordinatlardır. Başka birçokları vardır.

::: example ex:cano-shears (Darbeler ve sürüklenmeler)
$U$ açık bir $W \subseteq \mathbb{R}^n$ kümesi üzerinde pürüzsüz bir fonksiyon, $T$ $\mathbb{R}^n$ üzerinde pürüzsüz bir fonksiyon ve $a \in \mathbb{R}$ olsun. $W \times \mathbb{R}^n$ üzerindeki $K_a$ darbesi ve $\mathbb{R}^n \times \mathbb{R}^n$ üzerindeki $L_a$ sürüklenmesi şunlardır:
$$ K_a(q, p) = \bigl( q, \; p - a\nabla U(q) \bigr) , \qquad L_a(q, p) = \bigl( q + a\nabla T(p), \; p \bigr) . $$ {#eq:cano-shears}
İkisi de kanoniktir. Darbe için
$$ \sum_i dq^i \wedge d\Bigl( p_i - a\frac{\partial U}{\partial q^i} \Bigr) = \omega - a\sum_{i, j} \frac{\partial^2U}{\partial q^i\,\partial q^j}\,dq^i \wedge dq^j = \omega , $$
çünkü ikinci türevler $i$ ve $j$'ye göre simetriktir, dış çarpım ise antisimetriktir. Sürüklenme benzerdir. Bir darbe bütün momentumları, yalnızca konuma bağlı bir miktar kadar değiştirir ve doğrusal olmaktan dilediğimiz kadar uzak olabilir.
:::

## Doğrusal dönüşümler

Doğrusal dönüşümler için koşul bir matris üzerinde bir koşula dönüşür. $2n$ uzunluğundaki bir sütun için $z = (q, p)$ yazın ve şöyle olsun:
$$ J = \begin{pmatrix} 0 & I \\ -I & 0 \end{pmatrix} , \qquad J^{\mathsf T} = J^{-1} = -J . $$ {#eq:cano-j}
O zaman, @def:lyap-hamiltonian tanımındaki gibi, $\omega(u, w) = u^{\mathsf T}Jw$ ve $X_H = J\nabla H$'dir.

::: proposition prop:cano-linear (Doğrusal kanonik dönüşümler)
Gerçek bir $2n \times 2n$ $P$ matrisi için şunlar denktir:

1. $\mathbb{R}^{2n}$'nin $z \mapsto Pz$ dönüşümü kanoniktir;
2. $P^{\mathsf T}JP = J$'dir;
3. $PJP^{\mathsf T} = J$'dir.

Bu durumda $P^{-1} = -JP^{\mathsf T}J$ ve $\det P = 1$'dir. $n = 1$ için $\det P = 1$ koşulu aynı zamanda yeterlidir.
:::

::: lean prop:cano-linear
:::

Bunu @exr:cano-linear alıştırmasında ispatlarsınız. $n \ge 2$ için determinant karar vermez: $(q^1, q^2, p_1, p_2)$ sırasıyla $\operatorname{diag}(2, \frac12, 1, 1)$'in determinantı $1$'dir, ama $dq^1 \wedge dp_1$'i $2\,dq^1 \wedge dp_1$'e çevirir. Lean'in Mathlib'inde `Matrix.J` matrisi $-J$'dir. 2 ve 3 koşulları $-J$ ve $J$ için aynıdır.

@fig:cano-linear düzlemin üç doğrusal kanonik dönüşümünü gösteriyor.

::: figure fig:cano-linear {fig=c8-cano-linear width=1.0}
Birim kare (kesikli) ve düzlemin üç doğrusal kanonik dönüşümü altındaki görüntüsü. (a) $(q + \frac35p, p)$ kayması, bir sürüklenme. (b) $35$ derecelik dönme. (c) $(\frac32q, \frac23p)$ sıkıştırması. Her görüntünün alanı $1$'dir.
:::

## Alanlar birlikte gider

::: proposition prop:cano-fields (Kanonik dönüşümler ve Hamilton alanları) {lean="none: math3-lean proves this for symplectic manifolds that are open sets of vector spaces, not yet for all symplectic manifolds"}
$\Phi \colon N \to \bar{N}$, aynı boyutlu simplektik manifoldlar arasında pürüzsüz bir dönüşüm olsun. O zaman $\Phi$, ancak ve ancak $\bar{N}$ üzerindeki her pürüzsüz $H$ için $N$ üzerindeki $X_{H \circ \Phi}$ alanı $X_H$ ile $\Phi$-ilişkiliyse kanoniktir:
$$ d\Phi_z\bigl( X_{H \circ \Phi}(z) \bigr) = X_H(\Phi(z)) , \qquad z \in N . $$ {#eq:cano-fields}
:::

::: proof
Her $z \in N$ ve $w \in T_zN$ için zincir kuralı şunu verir:
$$ \omega\bigl( X_{H \circ \Phi}, w \bigr) = d(H \circ \Phi)(w) = dH(d\Phi\,w) = \bar\omega\bigl( X_H, d\Phi\,w \bigr) . $$ {#eq:cano-fields-proof}
$\Phi$ kanonik olsun. Sol taraf $\bar\omega(d\Phi X_{H \circ \Phi}, d\Phi\,w)$'dir. $d\Phi_z$ bir izomorfizma olduğundan $d\Phi\,w$ her değeri alır ve $\bar\omega$ dejenere değildir. Demek ki @eq:cano-fields geçerlidir.

Şimdi @eq:cano-fields bütün $H$'ler için geçerli olsun. $\Phi(z)$'deki her kovektör bir $dH$'dir, dolayısıyla $\Phi(z)$'deki her teğet vektör bir $X_H(\Phi(z))$'dir. Buradan $d\Phi_z$'nin örten olduğu, boyutlar eşit olduğundan da bir izomorfizma olduğu çıkar. O zaman @eq:cano-fields gereğince $X_{H \circ \Phi}(z)$ vektörleri $T_zN$'yi doldurur. @eq:cano-fields ile @eq:cano-fields-proof, $v = X_{H \circ \Phi}(z)$ için $\omega(v, w) = \bar\omega(d\Phi\,v, d\Phi\,w)$ olarak okunur. Bunlar bütün $v$'lerdir, dolayısıyla $\Phi^*\bar\omega = \omega$'dır.
:::

@prop:vff-related-flows gereğince kanonik bir $\Phi$, $H \circ \Phi$ için her çözümü $H$ için bir çözüme taşır. Uygulamada: eski $H$ fonksiyonunu yeni kanonik koordinatlarda yazın; Hamilton denklemleri bu koordinatlarda geçerlidir.

::: pitfall pit:cano-one-hamiltonian (Bir Hamilton fonksiyonu yetmez)
$H = \frac12(q^2 + p^2)$ olsun. $\Phi(z) = 2z$ dönüşümü dönmelerle değişmelidir, dolayısıyla $H$ için çözümleri $H$ için çözümlere taşır. Ama $\Phi^*\omega = 4\omega$'dır ve $\Phi$ kanonik değildir. Kanonik bir dönüşüm denklemlerin biçimini her $H$ için korumalıdır.
:::

## Osilatör için kutupsal koordinatlar

::: example ex:cano-polar (Açı ve alan)
$(\varphi, I)$ koordinatları ve $d\varphi \wedge dI$ formuyla $\mathbb{R} \times (0, \infty)$ üzerinde $\Phi$ şöyle tanımlansın:
$$ \Phi(\varphi, I) = (q, p) = \bigl( \sqrt{2I}\sin\varphi, \; \sqrt{2I}\cos\varphi \bigr) . $$ {#eq:cano-polar}
O zaman
$$ dq \wedge dp = \Bigl( \sqrt{2I}\cos\varphi \cdot \frac{\cos\varphi}{\sqrt{2I}} + \frac{\sin\varphi}{\sqrt{2I}} \cdot \sqrt{2I}\sin\varphi \Bigr) d\varphi \wedge dI = d\varphi \wedge dI . $$
Demek ki $\Phi$ kanoniktir; konumun yerinde $\varphi$, momentumun yerinde $I$ vardır. $H = \frac12(q^2 + p^2)$ fonksiyonu $H \circ \Phi = I$ olur ve denklemler $\varphi' = 1$, $I' = 0$'dır. Hareket $q = \sqrt{2I}\sin(t + \varphi_0)$, $p = \sqrt{2I}\cos(t + \varphi_0)$'dır.

Bu örneğe ait dört açıklama vardır.

- $\varphi$ açısı $p$ ekseninden, hareketin yönünde, yani saat yönünde ölçülür. $q$ ekseninden saat yönünün tersine ölçülen $\theta$ açısıyla $dq \wedge dp = dI \wedge d\theta$ elde ederiz. O zaman konumun yerini $I$ alır.
- Alışılmış kutupsal koordinatlar kanonik değildir: $dq \wedge dp = r\,dr \wedge d\theta$.
- $\Phi$ dönüşümü birebir değildir, çünkü $\varphi$ ve $\varphi + 2\pi$ aynı noktayı verir. $\varphi$, $S^1$'de bir açıysa $\Phi$, orijini çıkarılmış düzlem üzerine bir difeomorfizmadır. Orijinde bu koordinatlar yoktur.
- $p\,dq$ formu korunmaz. Bir hesap $p\,dq - I\,d\varphi = d\bigl( \frac12I\sin 2\varphi \bigr)$ verir ve bunun türevi, olması gerektiği gibi, $0$'dır.
:::

$I$ enerjili çember $2\pi I$ alanını çevreler. Bölüm 10, her integrallenebilir sistem için böyle bir çift tanımlar.

::: check chk:cano-opening
1. $(q, p) \mapsto (aq + bp, cq + dp)$ hangi $a, b, c, d$ için kanoniktir?
2. $p > 0$ üzerinde, $\bar{p} = \frac12p^2$ ile $(\bar{q}, \bar{p})$ kanonik koordinatlar olacak biçimde bir $\bar{q}(q, p)$ fonksiyonu bulun. $H = \frac12p^2$ olan serbest bir parçacığın bu koordinatlardaki denklemleri nelerdir?
3. $c \ne 0$ sabitiyle $\Phi^*\bar\omega = c\,\omega$ olsun. $H \circ \Phi$'nin hangi katının alanı $X_H$ ile $\Phi$-ilişkilidir?
:::
