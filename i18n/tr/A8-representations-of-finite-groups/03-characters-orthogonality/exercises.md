---
title: "Alıştırmalar"
source: content/A8-representations-of-finite-groups/03-characters-orthogonality/exercises.md
source_hash: "f210501d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:chor-regular-character {level=1}
$\chi_{\mathrm{reg}}$, $G$'nin düzenli temsilinin karakteri olsun.

1. @alg:rgal-regular algoritmasının matrislerini kullanarak $\chi_{\mathrm{reg}}(1) = |G|$ ve $g \ne 1$ için $\chi_{\mathrm{reg}}(g) = 0$ olduğunu gösterin.
2. $S_3$ için, üç indirgenemez karakterle $\langle \chi_{\mathrm{reg}}, \chi \rangle$ değerlerini hesaplayın ve sonucu her sınıfta kontrol edin.
3. $\langle \chi_{\mathrm{reg}}, \chi_{\mathrm{reg}} \rangle = |G|$ olduğunu gösterin.
:::

::: exercise exr:chor-s3-permutation {level=1}
$\pi$, $S_3$'ün $\{1, 2, 3\}$ üzerindeki karakteri olsun. $\langle \pi, \pi \rangle = 2$ ve $\langle \pi, 1 \rangle = 1$ olduğunu gösterin ve buradan $\pi - 1$'in düzlemin karakteri olduğunu çıkarın.
:::

::: exercise exr:chor-s4-exterior {level=1}
$V$, $S_4$'ün standart temsili olsun.

1. @fig:chor-eigenvalues içindeki özdeğerleri kullanarak her sınıfta $\sum_{i<j}\lambda_i\lambda_j$ toplamını hesaplayın.
2. Sonucu @prop:chor-sym-alt ile kontrol edin.
3. $\Lambda^2 V$'nin indirgenemez olduğunu ve karakterinin $\chi_3'$ olduğunu gösterin.
:::

::: exercise exr:chor-c4-table {level=1}
$C_4 = \langle g \rangle$ ve $k = 0, 1, 2, 3$ için $\chi_k(g^j) = i^{kj}$ olsun.

1. $\chi_k$'lerin ortonormal olduğunu gösterin.
2. Düzlemin dik açılı dönmesi $C_4$'ün bir temsilini verir. Karakterini bulun ve onu $\chi_k$'lerin bir toplamı olarak yazın.
:::

::: exercise exr:chor-basic-proof {level=2}
Bu alıştırma, @prop:chor-basic önermesinin 2. ve 3. maddelerini bir iç çarpımla ispatlar.

1. $(u, v)$, $V$ üzerinde bir Hermitsel iç çarpım olsun. $\langle u, v \rangle_G = \sum_g (\rho(g)u, \rho(g)v)$'nin, $\langle \rho(h)u, \rho(h)v \rangle_G = \langle u, v \rangle_G$ olan bir Hermitsel iç çarpım olduğunu gösterin.
2. Buradan, $\langle \cdot, \cdot \rangle_G$ için ortonormal olan bir tabanda her $\rho(g)$'nin üniter bir matris olduğunu çıkarın.
3. Buradan, $\rho(g)$'nin köşegenleştirilebilir ve özdeğerlerinin mutlak değerinin $1$ olduğunu ve $\chi(g^{-1}) = \overline{\chi(g)}$ olduğunu çıkarın.
:::

::: exercise exr:chor-sym-alt-proof {level=2}
@prop:chor-sym-alt önermesini özvektör kullanmadan ispatlayın. $T$, $\mathbb{C}^n \otimes \mathbb{C}^n$ üzerindeki yer değiştirme dönüşümü, $A$ da bir $n \times n$ matris olsun.

1. $\operatorname{tr}((A \otimes A)T) = \operatorname{tr}(A^2)$ olduğunu gösterin.
2. $\frac{1}{2}(1 + T)$'nin, $\mathrm{Alt}$ boyunca $\mathrm{Sym}$ üzerine izdüşüm olduğunu ve $A \otimes A$ ile değişmeli olduğunu gösterin.
3. Buradan $A \otimes A$'nın $\mathrm{Sym}$ ve $\mathrm{Alt}$ üzerindeki izini, böylece önermeyi çıkarın.
:::

::: exercise exr:chor-kernel {level=2}
$\rho$'nun karakteri $\chi$ olsun.

1. $\chi(g) = \chi(1)$ olmasının ancak ve ancak $\rho(g) = I$ ise geçerli olduğunu gösterin.
2. Buradan $\ker\rho = \{g : \chi(g) = \chi(1)\}$ olduğunu, yani karakterin çekirdeği bulduğunu çıkarın.
3. $S_4$'ün beş indirgenemez karakterinin çekirdeklerini bulun.
:::

::: exercise exr:chor-sum-squares-proof {level=2}
1. @cor:chor-sum-squares sonucunu @thm:chor-basis teoreminden ispatlayın: $\mathcal{C}(G)$'nin bir tabanının elemanlarını sayın ve $\chi_{\mathrm{reg}}$'i $\operatorname{Irr}(G)$ tabanında açın.
2. $D_4$ ve $Q_8$ gruplarının mertebesi $8$'dir ve $5$'er sınıfları vardır. İndirgenemez karakterlerinin derecelerini bulun.
:::

::: exercise exr:chor-dihedral-count {level=2}
$n \ge 3$ için $D_n = \langle r, s \rangle$ grubunun mertebesi $2n$ olsun; $r^n = s^2 = 1$ ve $srs^{-1} = r^{-1}$'dir.

1. $D_n$'nin sınıflarını bulun ve sayılarının, $n$ tek sayı ise $(n + 3)/2$, $n$ çift sayı ise $(n + 6)/2$ olduğunu gösterin.
2. $\rho_k$, $r$'yi $2\pi k/n$ açılı dönmeye, $s$'yi bir yansımaya göndersin. $0 < k < n/2$ olan $\rho_k$'lerin indirgenemez olduğunu ve hiçbir ikisinin denk olmadığını gösterin.
3. @cor:chor-sum-squares ile $D_n$'nin doğrusal karakterlerinin sayısını ve bütün indirgenemez karakterlerinin derecelerini bulun.
:::

::: exercise exr:chor-s3-class-sums {level=2}
$\mathbb{C}[S_3]$'te $z_1 = 1$, $z_2$ üç yansımanın toplamı ve $z_3 = r + r^2$ olsun.

1. $z_2^2 = 3z_1 + 3z_3$, $z_2z_3 = 2z_2$ ve $z_3^2 = 2z_1 + z_3$ olduğunu gösterin.
2. Kısım 3.6'nın üç merkezî karakterinin bu çarpımlara uyduğunu kontrol edin.
3. Üç merkezî idempotenti $z_1, z_2, z_3$ cinsinden yazın ve düzlem için $e_\chi^2 = e_\chi$ eşitliğini 1. madde yardımıyla kontrol edin.
:::

::: exercise exr:chor-cube-compute {level=2 compute=true}
@exr:rgal-cube-diagonals alıştırmasındaki gibi küpün $24$ dönmesini, $\{-1, 0, 1\}^3$'ün sıfırdan farklı $26$ vektörünün permütasyonları olarak kurun. Sıfırdan farklı bir elemanı olan $6$ vektör yüz merkezleri, iki elemanı olan $12$ vektör ayrıt orta noktaları, üç elemanı olan $8$ vektör köşelerdir. Her dönmeyi $S_4$'teki sınıfıyla eşlemek için köşegenler üzerindeki etkiyi kullanın. Sonra yüzler, ayrıtlar ve köşeler üzerindeki permütasyon karakterlerini hesaplayın ve @alg:chor-decompose ile ayrıştırın.
:::

::: exercise exr:chor-lean-char-one {level=2 lean=true}
Mathlib, sonlu boyutlu bir $\rho$ temsilinin karakterini `ρ.character` olarak, $g \mapsto \operatorname{tr}\rho(g)$ fonksiyonu olarak tanımlar. @prop:chor-basic önermesinin birinci iddiasını, $\chi(1) = \dim V$, `Representation.char_one` ile ya da tanımı açarak ispatlayın.

```lean
import Mathlib

example {k G V : Type*} [Field k] [Group G] [AddCommGroup V] [Module k V]
    [FiniteDimensional k V] (ρ : Representation k G V) :
    ρ.character 1 = Module.finrank k V := by
  sorry
```
:::

::: lean exr:chor-lean-char-one
:::

::: exercise exr:chor-orthogonality-proof {level=3}
@thm:chor-orthogonality teoremini değişmez vektörler yoluyla ispatlayın.

1. Bir $U$ temsili için $p = \frac{1}{|G|}\sum_g \rho_U(g)$'nin $U^G$ üzerine bir izdüşüm olduğunu, dolayısıyla $\dim U^G = \frac{1}{|G|}\sum_g \chi_U(g)$ olduğunu gösterin.
2. Buradan $\dim \operatorname{Hom}_G(V, W) = \langle \chi_W, \chi_V \rangle$ olduğunu çıkarın.
3. Schur lemmasını kullanarak indirgenemez $V$ ve $W$ için $\dim \operatorname{Hom}_G(V, W)$'yi bulun ve ispatı bitirin.
:::

::: exercise exr:chor-idempotents-proof {level=3}
@thm:chor-central-idempotents teoreminin 1. ve 3. maddelerini $\mathbb{C}[G]$ içinde hesap yaparak ispatlayın.

1. @thm:chor-orthogonality teoreminin ispatındaki, matris elemanları arasındaki bağıntıları kullanarak $\chi, \psi \in \operatorname{Irr}(G)$ ve $g \in G$ için şunu gösterin:
$$ \frac{1}{|G|}\sum_{h \in G}\chi(h)\psi(h^{-1}g) = \begin{cases} \chi(g)/\chi(1) & \text{eğer } \psi = \chi, \\ 0 & \text{değilse.} \end{cases} $$
2. Buradan $\psi \ne \chi$ için $e_\chi e_\psi = 0$ ve $e_\chi^2 = e_\chi$ olduğunu çıkarın.
3. @cor:chor-regular ile $\sum_\chi e_\chi = 1$ olduğunu gösterin.
4. $e_\chi$'nin merkezî olduğunu gösterin.
:::

::: exercise exr:chor-fourier-proof {level=3}
1. $f$ bir sınıf fonksiyonu, $\rho$ da karakteri $\chi$ olan indirgenemez bir temsil olsun. $\hat{f}(\rho)$'nun $\frac{|G|}{\chi(1)}\langle f, \overline{\chi} \rangle$ skaleri olduğunu gösterin.
2. Buradan, sınıf fonksiyonları için @thm:chor-fourier-inversion teoreminin ters çevirme formülünün $f = \sum_{\chi}\langle f, \chi \rangle\chi$ olduğunu çıkarın.
3. $S_3$ üzerinde yansımalarda $1$, başka her yerde $0$ olan fonksiyon için Plancherel formülünü kontrol edin.
:::

::: exercise exr:chor-virtual-proof {level=3}
1. Bir $\theta$ sınıf fonksiyonunun ancak ve ancak her $\chi \in \operatorname{Irr}(G)$ için $\langle \theta, \chi \rangle \in \mathbb{Z}$ ise $R(G)$ içinde olduğunu gösterin.
2. $\theta \in R(G)$ ve $\langle \theta, \theta \rangle = 2$ olsun. İki farklı indirgenemez karakter için $\theta = \pm\chi \pm \psi$ olduğunu gösterin.
3. $S_4$ için, yalnızca @prop:chor-virtual-irreducible önermesini ve $\chi_2$ ile $\chi_3$'ün değerlerini kullanarak $\theta = \chi_3^2 - 1 - \chi_2 - \chi_3$'ün indirgenemez bir karakter olduğunu gösterin.
:::

::: exercise exr:chor-group-determinant {level=4 source=frobenius1896b}
Her $g \in G$ için bir $x_g$ değişkeni alın. Grup determinantı $\Theta(G) = \det(x_{gh^{-1}})_{g, h \in G}$'dir.

1. $(x_{gh^{-1}})$ matrisinin $\sum_g x_g\rho_{\mathrm{reg}}(g)$ olduğunu gösterin.
2. @cor:chor-regular ile $\Theta(G) = \prod_\rho \det\bigl(\sum_g x_g\rho(g)\bigr)^{d_\rho}$ olduğunu gösterin; burada indirgenemez temsillerin her denklik sınıfından bir $\rho$ alınır.
3. Buradan Dedekind'in sonucunu çıkarın: değişmeli $G$ için $\Theta(G)$, $\lambda$ doğrusal karakterleri üzerinden $\sum_g \lambda(g)x_g$ doğrusal formlarının çarpımıdır.
4. $S_3$ için $\Theta(S_3)$'ün çarpanlarını ve derecelerini bulun. Her $g$ yansıması için $x_g = 0$ iken, derecesi $2$ olan çarpanın $(x_1 + \omega x_r + \omega^2 x_{r^2})(x_1 + \omega^2 x_r + \omega x_{r^2})$ olduğunu gösterin.
:::

::: exercise exr:chor-basis-fourier {level=4 source=serre1977}
@thm:chor-basis teoremini A6 olmadan ispatlayın.

1. $\varphi \in \mathcal{C}(G)$, $\rho$ da derecesi $n$ ve karakteri $\chi$ olan indirgenemez bir temsil olsun. $\rho_\varphi = \sum_g \overline{\varphi(g)}\rho(g)$'nin $\frac{|G|}{n}\langle \chi, \varphi \rangle$ skaleri olduğunu gösterin.
2. $\varphi$'nin her indirgenemez karaktere ortogonal olduğunu varsayın. Her $\sigma$ temsili için $\sum_g \overline{\varphi(g)}\sigma(g) = 0$ olduğunu gösterin.
3. 2\. maddeyi düzenli temsile ve $1 \in \mathbb{C}[G]$ vektörüne uygulayın ve $\operatorname{Irr}(G)$'nin $\mathcal{C}(G)$'yi gerdiği sonucuna varın.
:::
