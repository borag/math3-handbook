---
title: "Alıştırmalar"
source: content/G14-cohomology-of-schemes/05-serre-duality/exercises.md
source_hash: "b8c99257"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu alıştırmalarda $k$ bir cisimdir ve $h^i(\mathcal{F})$, $H^i(X, \mathcal{F})$'nin $k$ üzerindeki boyutudur.

::: exercise exr:sdua-quintic {level=1}
$C \subset \mathbb{P}^2_k$, derecesi $5$ olan bir düzlem eğrisi olsun.

1. $\omega^\circ_C$'yi ve $\mathcal{O}_C(m)$ demetlerinin dualitesinde $m$'nin karşısında duran $m'$'yü bulun.
2. Bütün $m$'ler için $h^0(\mathcal{O}_C(m))$ ve $h^1(\mathcal{O}_C(m))$'yi bulun. $m \geq 3$ için $h^0(\mathcal{O}_C(m))$'yi bir polinom olarak yazın.
:::

::: exercise exr:sdua-point-extension {level=1}
$C$, cebirsel kapalı bir $k$ cismi üzerinde, tamlık şeması olan pürüzsüz bir projektif eğri ve $P$ kapalı bir nokta olsun.

1. $\operatorname{Ext}^i(k(P), \omega_C)$'nin boyutlarını @thm:sdua-duality ile bulun.
2. $\mathcal{E}xt^i(k(P), \mathcal{O}_C)$'yi $0 \to \mathcal{O}_C(-P) \to \mathcal{O}_C \to k(P) \to 0$ dizisinden, sonra da $\operatorname{Ext}^i(k(P), \mathcal{O}_C)$'nin boyutlarını bulun.
3. $k(P)$'nin $\mathcal{O}_C$ ile, parçalanmayan bir genişlemesini söyleyin.
:::

::: exercise exr:sdua-quadric {level=1}
$Q \subset \mathbb{P}^3_k$ bir kuadrik yüzey, yani derecesi $2$ olan bir formun sıfır şeması olsun.

1. $\omega^\circ_Q$'yu ve bütün $i$ ve $m$'ler için $h^i(\mathcal{O}_Q(m))$'yi bulun.
2. $\mathbb{P}^1_k \times \mathbb{P}^1_k$'nin Segre gömmesi altındaki görüntüsü olan $Q = V_+(x_0x_3 - x_1x_2)$ için $\omega_Q$'yu $\mathcal{O}(a, b)$ olarak bulun ve 1. maddedeki sayıları bir kez daha hesaplayın.
3. $x_0x_1 = x_2^2$ konisi için ve iki düzlemin birleşimi için 1. maddenin sonuçlarından hangileri değişir?
:::

::: exercise exr:sdua-dimension-zero {level=1}
$B \neq 0$ sonlu boyutlu bir $k$-cebiri ve $X = \operatorname{Spec} B$ olsun.

1. $(b\lambda)(c) = \lambda(bc)$ ile $B^\vee = \operatorname{Hom}_k(B, k)$ $B$-modülünün, $\lambda \mapsto \lambda(1)$ iziyle, $X$'in dualleyici demetini verdiğini gösterin.
2. $B = k[x]/(x^e)$ için $B^\vee \cong B$ olduğunu gösterin.
3. $B = k[x, y]/(x^2, xy, y^2)$ için $B^\vee$'nin $B$'ye izomorf olmadığını gösterin.
:::

::: exercise exr:sdua-simple-poles {level=1}
$k$ cebirsel kapalı olsun.

1. $\mathbb{P}^1$ üzerinde $\frac{dz}{z}$'nin ve, $k = \mathbb{C}$ için, $\frac{dz}{z^2 + 1}$'in bütün rezidülerini bulun.
2. $P_1, \dots, P_s$, $\mathbb{P}^1_k$'nin farklı noktaları ve $c_1, \dots, c_s \in k$ olsun. $P_i$'lerde en çok basit kutupları ve $\operatorname{Res}_{P_i} = c_i$ rezidüleri olan, başka kutbu olmayan bir rasyonel formun ancak ve ancak $\sum_i c_i = 0$ ise var olduğunu gösterin. Bu formun tek türlü belirli olduğunu gösterin.
:::

::: exercise exr:sdua-splitting {level=2}

1. $\mathcal{E}$, $\mathbb{P}^1_k$ üzerinde sonlu ranklı yerel serbest bir demet olsun. $h^1(\mathcal{E}) = h^0(\mathcal{E}^\vee(-2))$'yi, dualiteyi kullanmadan, @thm:cpsp-splitting teoreminden ispatlayın.
2. $k$ cebirsel kapalı, $a \geq 0$ ve $\mathbb{P}^1_k$ üzerinde $D = a \cdot \infty$ olsun. $0 \leq j \leq a$ için $0$ noktasındaki $z^{-j-1}dz$ esas kısımlarının $H^1(\mathbb{P}^1, \Omega(-D))$'nin bir tabanını verdiğini gösterin. @eq:sdua-residue-pairing eşlemesi için $H^0(\mathbb{P}^1, \mathcal{O}(D))$'nin dual tabanını bulun.
:::

::: exercise exr:sdua-embedded-point {level=2}
$X \subset \mathbb{P}^2_k$, ideali $(x_0^2, x_0x_1)$ olan kapalı alt şema, $L = V_+(x_0)$ ve $P = (0 : 0 : 1)$ olsun.

1. Bir $0 \to k(P) \to \mathcal{O}_X \to \mathcal{O}_L \to 0$ tam dizisi kurun.
2. Bütün $q \geq 1$'ler için $h^0(\mathcal{O}_X(-q)) = 1$ olduğunu gösterin. @thm:sdua-duality, $k[x, y]/(x^2, xy)$ halkası hakkında orijinde ne söyler?
3. Bütün $\mathcal{E}xt^i(\mathcal{O}_X, \omega_{\mathbb{P}^2})$ demetlerini bulun. $X$ üzerindeki hangi fonksiyonlar $\omega^\circ_X$ üzerinde $0$ olarak etki eder?
:::

::: exercise exr:sdua-quartic-cone {level=2}
$B = k[s^4, s^3t, st^3, t^4] \subset k[s, t]$ olsun. Bu, Kısım 4.1'deki $C_4$ eğrisinin üzerindeki afin koninin halkasıdır. $\mathfrak{n}$, sabit terimi $0$ olan bütün elemanların ideali olsun.

1. $B/(s^4, t^4)$'ün $k$ üzerinde sonlu boyutlu olduğunu gösterin.
2. $t^4 \cdot (s^3t)^2 \in s^4B$, ama $(s^3t)^2 \notin s^4B$ olduğunu gösterin. $B_\mathfrak{n}$'nin Cohen-Macaulay olmadığını çıkarın.
3. $B$'nin öteki bütün $\mathfrak{p}$ maksimal idealleri için $B_\mathfrak{p}$'nin Cohen-Macaulay olduğunu gösterin.
:::

::: exercise exr:sdua-product {level=2}
$X$ ve $Y$, $k$ üzerinde göreli boyutları $m$ ve $n$ olan pürüzsüz ve boş olmayan projektif şemalar, $Z = X \times_k Y$ ve izdüşümleri $p$ ve $q$ olsun.

1. $\omega_Z \cong p^\ast\omega_X \otimes q^\ast\omega_Y$ olduğunu gösterin.
2. $\operatorname{tr}_X$ ve $\operatorname{tr}_Y$, $\omega_X$ ve $\omega_Y$ dualleyici demetlerinin izleri olsun. Künneth formülüyle, $\alpha \otimes \beta \mapsto \operatorname{tr}_X(\alpha)\operatorname{tr}_Y(\beta)$'nın $H^{m+n}(Z, \omega_Z)$ üzerinde bir doğrusal form olduğunu gösterin. $\mathcal{E}$ ve $\mathcal{E}'$ sonlu ranklı yerel serbest olmak üzere $\mathcal{F} = p^\ast\mathcal{E} \otimes q^\ast\mathcal{E}'$ olsun. Bu formun $\operatorname{Hom}(\mathcal{F}, \omega_Z)$ ile $H^{m+n}(Z, \mathcal{F})$'nin mükemmel bir eşlemesini verdiğini gösterin.
3. $Z = \mathbb{P}^1_k \times \mathbb{P}^1_k$'nin $h^q(\Omega^p_Z)$ Hodge sayılarını bulun.
:::

::: exercise exr:sdua-omega-endomorphisms {level=2}
$X$, $k$ üzerinde, bütün bileşenlerinin boyutu $n$ olan projektif bir Cohen-Macaulay şeması olsun.

1. $H^0(X, \mathcal{O}_X)$ ile $\operatorname{Hom}(\omega^\circ_X, \omega^\circ_X)$'in boyutlarının aynı olduğunu gösterin.
2. $H^0(X, \mathcal{O}_X) \to \operatorname{Hom}(\omega^\circ_X, \omega^\circ_X)$ çarpmasının bir izomorfizma olduğunu gösterin.
3. maddenin @exr:sdua-embedded-point alıştırmasındaki şema için yanlış olduğunu gösterin.
:::

::: exercise exr:sdua-torsion-free {level=2}
$X$, $k$ üzerinde, tamlık şeması olan, boyutu $n$ ve fonksiyon cismi $K$ olan bir projektif şema olsun.

1. $\omega^\circ_X$'in burulmasız olduğunu gösterin: $U \subseteq X$ açık ve afin, $a \in \mathcal{O}_X(U)$ ve $s \in \omega^\circ_X(U)$ ile $as = 0$ ise $a = 0$ ya da $s = 0$'dır.
2. $f : X \to \mathbb{P}^n_k$ sonlu bir morfizma olsun. $\omega^\circ_X$'in, $X$'in jenerik noktasındaki sapının $K$ üzerindeki boyutunun $1$ olduğunu gösterin.
:::

::: exercise exr:sdua-divisors-quadric {level=2}
$X = \mathbb{P}^1_k \times \mathbb{P}^1_k$ ve $D$, $X$ üzerinde, $\mathcal{O}_X(D) \cong \mathcal{O}(a, b)$ olan boş olmayan bir efektif Cartier böleni olsun; dolayısıyla $a, b \geq 0$'dır.

1. $h^0(\mathcal{O}_D)$'yi $h^1(\mathcal{O}(-a, -b))$'den bulun.
2. Hangi $(a, b)$ ve $(a', b')$ tipleri için, kesişmeyen ve boş olmayan $D$ ve $D'$ efektif bölenleri vardır?
3. @cor:sdua-connected, $X$ üzerindeki hangi bölenleri kapsar? Sonucun koşulu, bir bölenin bağlantılı olması için gerekli midir?
:::

::: exercise exr:sdua-monomial-ideals {level=2 compute=true}
$A$, $k$ üzerinde, geçen değişkenlere göre bir polinom halkası, $I$
$$ (x^2, xy) , \quad (x^2, xy, y^2) , \quad (xy, yz, zx) , \quad (xz, xw, yz, yw) , \quad (ab, bc, cd, de, ea) , $$
ideallerinden biri ve $B = A/I$ olsun. $m_1, \dots, m_r$ tek terimlileri için $B$'nin *Taylor çözülümü*, her $T \subseteq \{1, \dots, r\}$ için, $i \in T$ olan $m_i$'lerin en küçük ortak katı $m_T$'nin derecesinde bir $e_T$ taban vektörü olan serbest çözülümdür. Diferansiyeli, $e_{T \setminus i}$'deki katsayısı $m_T/m_{T \setminus i}$ olmak üzere, Koszul kompleksininkidir.

1. $a \in \mathbb{Z}^n$ bir üs olsun. Bu çözülümün $\operatorname{Hom}_A(-, A)$ kompleksinin $a$ dereceli parçasını betimleyin.
2. Beş ideal için $\operatorname{Ext}^i_A(B, A)$'nın dereceli parçalarının boyutlarını hesaplayın.
3. $B$ halkalarından hangileri orijinde Cohen-Macaulay'dir?
:::

::: exercise exr:sdua-finite-free {level=3}
$X$, $k$ üzerinde, bütün bileşenlerinin boyutu $n \geq 1$ olan bir projektif şema ve $\pi : X \to P = \mathbb{P}^n_k$ sonlu bir morfizma olsun.

1. $A$ düzenli bir yerel halka ve $M$, her $j > 0$ için $\operatorname{Ext}^j_A(M, A) = 0$ olan sonlu üreteçli bir $A$-modülü olsun. $M$'nin serbest olduğunu gösterin.
2. $X$'in ancak ve ancak $\pi_\ast\mathcal{O}_X$ yerel serbest ise Cohen-Macaulay olduğunu gösterin. $\pi^\ast\mathcal{O}(1)$ tersinir demetini ve @thm:sdua-duality teoreminin 2. koşulunu kullanın.
3. $X \subset \mathbb{P}^{n+1}_k$, $(0 : \dots : 0 : 1)$ noktasını içermeyen, derecesi $d$ olan bir hiperyüzey ve $\pi$ bu noktadan izdüşüm olsun. $\pi_\ast\mathcal{O}_X \cong \bigoplus_{j=0}^{d-1}\mathcal{O}(-j)$ olduğunu gösterin.
:::

::: exercise exr:sdua-normal-surface {level=3}
$X$, $k$ üzerinde, bütün bileşenlerinin boyutu $2$ olan normal bir projektif yüzey ve $\mathcal{L}$, $X$ üzerinde bol bir tersinir demet olsun.

1. $i \leq 1$ ve bütün büyük $q$'lar için $H^i(X, \mathcal{L}^{-q}) = 0$ olduğunu gösterin.
2. $D_q$, $X$ üzerinde, $\mathcal{O}_X(D_q) \cong \mathcal{L}^q$ olan bir efektif Cartier böleni olsun. Bütün büyük $q$'lar için $H^1(X, \mathcal{O}_X) \to H^1(D_q, \mathcal{O}_{D_q})$ kısıtlamasının birebir olduğunu gösterin.
3. $\mathbb{P}^4_k$'de bir ortak noktası olan iki düzlemin birleşimi için 1. maddenin yanlış olduğunu gösterin. Hangi varsayım eksiktir?
:::

::: exercise exr:sdua-double-cover {level=3}
$k$, $\operatorname{char} k \neq 2$ olan cebirsel kapalı bir cisim, $f \in k[x]$, $k(x)$'te bir kare olmayan bir polinom ve $y^2 = f$ ile $K = k(x)(y)$ olsun. $C$, tamlık şeması olan ve fonksiyon cismi $K$ olan pürüzsüz projektif eğri, $\pi : C \to \mathbb{P}^1_k$ de $x$'in verdiği morfizma olsun. @thm:sdua-residues teoreminin 1. maddesini $C$ için, @lem:sdua-trace-residue lemmasını kullanmadan, şu adımlarla ispatlayın. $Q$'da bir $u$ parametresi ve $Q$'nun üstündeki bir $P$ noktası için $e_P$, $u$'nun $P$'deki mertebesi olsun. $Q$'nun üstündeki $e_P$ sayılarının toplamının $2$ olduğunu kullanabilirsiniz.

1. $\theta$, $\mathbb{P}^1_k$ üzerinde bir rasyonel form ve $Q \in \mathbb{P}^1$ olsun. $\sum_{\pi(P) = Q}\operatorname{Res}_P\pi^\ast\theta = 2\operatorname{Res}_Q\theta$ olduğunu gösterin.
2. $C$'nin, $\sigma(y) = -y$ olan $\sigma$ otomorfizmasını kullanarak $C$ üzerindeki her $\omega$ rasyonel formu için $\sum_P\operatorname{Res}_P\omega = 0$ olduğunu gösterin.
3. $f(a) = b^2 \neq 0$ olsun. $\frac{dx}{(x - a)y}$'nin, $x = a$ olan bütün noktalardaki rezidülerini bulun.
:::

::: exercise exr:sdua-gap-surface {level=3}
$i : \mathbb{P}^1_k \to \mathbb{P}^3_k$, görüntüsü Kısım 4.1'in $C_4$'ü olan kapalı daldırma olsun. $X \subset \mathbb{P}^7_k$, $\mathbb{P}^1_k \times \mathbb{P}^1_k$'nin, $i \times \operatorname{id}$ ve ardından $\mathbb{P}^3_k \times \mathbb{P}^1_k$'nin Segre gömmesi altındaki görüntüsü olsun. $\mathcal{I}$, $X$'in ideal demeti olsun.

1. $X$'in pürüzsüz ve Cohen-Macaulay olduğunu, $\mathcal{O}_X(m)$'nin $\mathbb{P}^1_k \times \mathbb{P}^1_k$ üzerinde $\mathcal{O}(4m, m)$ olduğunu ve bütün $m$'ler için $H^1(X, \mathcal{O}_X(m)) = 0$ olduğunu gösterin.
2. Bütün $m \in \mathbb{Z}$'ler için $h^1(\mathcal{I}(m))$'yi bulun.
3. $T$, $\mathbb{P}^7_k$ üzerindeki formların, $X$'in doygun ideali modülündeki halkası, $\mathfrak{n}$ de onun, koordinatların ürettiği ideali olsun. $T_\mathfrak{n}$'nin Cohen-Macaulay olmadığını gösterin. Demek ki pürüzsüz bir yüzey üzerindeki koni, tepe noktasında Cohen-Macaulay olmayabilir.
:::

::: exercise exr:sdua-linkage {level=4 source=migliorenagel2002}
$C \subset P = \mathbb{P}^3_k$, bütün bileşenlerinin boyutu $1$ olan kapalı bir Cohen-Macaulay alt şeması olsun. $X$, $C$'yi içeren ve $X \neq C$ olan, tipi $(a, b)$ olan bir tam kesişim olsun. $\mathcal{J} \subset \mathcal{O}_X$, $C$'nin $X$'teki ideal demeti ve $\mathcal{J}' = \mathcal{H}om_X(\mathcal{O}_C, \mathcal{O}_X)$ olsun. Bu, $X$ üzerinde $\mathcal{J}$'yi sıfırlayan fonksiyonların demetidir. $X$'in, ideal demeti $\mathcal{J}'$ olan $C'$ kapalı alt şemasına, $X$ aracılığıyla $C$ ile *bağlaşık* denir. $e = a + b - 4$ olsun. Bütün $m$'ler için, $\deg C$ pozitif bir tam sayı olmak üzere, $\chi(\mathcal{O}_C(m)) = m \deg C + 1 - p_a(C)$ olduğunu kullanabilirsiniz.

1. $\mathcal{J}' \cong \omega^\circ_C(-e)$ olduğunu gösterin.
2. $C'$'nün Cohen-Macaulay olduğunu ve bütün bileşenlerinin boyutunun $1$ olduğunu gösterin. $C$'nin, $X$ aracılığıyla $C'$ ile bağlaşık olduğunu gösterin.
3. $\deg C + \deg C' = ab$ ve $p_a(C) - p_a(C') = \frac{e}{2}(\deg C - \deg C')$ olduğunu gösterin.
4. Bütün $m$'ler için $H^1(P, \mathcal{I}_C(m))$ ile $H^1(P, \mathcal{I}_{C'}(e - m))$'nin birbirinin duali olduğunu gösterin.
5. $C = C_4$ ve $(a, b) = (2, 3)$ olsun. Bütün $m$'ler için $\deg C'$, $p_a(C')$ ve $h^1(\mathcal{I}_{C'}(m))$'yi bulun. Derecesi $2$ olan ve sayıları bunlar olan bir eğri söyleyin.
:::

::: exercise exr:sdua-lean {level=2 lean=true}
$f, g$ bir düzenli dizi ise $f, g$ elemanlarının $0 \to R \to R^2 \to R$ Koszul kompleksinin ilk iki yerde tam olduğunu Lean'de ispatlayın. Sonra $x_0, x_1$'in bir polinom halkasında böyle bir dizi olduğunu gösterin. Mathlib, $(f, g) \neq R$ istemediğinde `IsWeaklyRegular` der.

```lean
import Mathlib.RingTheory.Regular.RegularSequence
import Mathlib.Algebra.MvPolynomial.Division
import Mathlib.Algebra.Exact.Basic
import Mathlib.Tactic.LinearCombination

open RingTheory.Sequence MvPolynomial

theorem weaklyRegular_pair {R : Type*} [CommRing R] {f g : R} :
    IsWeaklyRegular R [f, g] ↔
      (∀ a, f * a = 0 → a = 0) ∧ ∀ a b, g * a = f * b → ∃ c, a = f * c := by
  sorry

theorem koszul_exact {R : Type*} [CommRing R] {f g : R}
    (h : IsWeaklyRegular R [f, g]) :
    Function.Injective (fun c : R => (-(g * c), f * c)) ∧
      Function.Exact (fun c : R => (-(g * c), f * c))
        (fun p : R × R => f * p.1 + g * p.2) := by
  sorry

theorem X_X_weaklyRegular (K : Type*) [Field K] :
    IsWeaklyRegular (MvPolynomial (Fin 2) K) [(X 0 : MvPolynomial (Fin 2) K), X 1] := by
  sorry
```

Önce kâğıt üzerinde yapın. Birinci teorem için tanımı `isWeaklyRegular_cons_iff` ile açın. Sonuncusu için `X 0`'ın asal olduğunu (`prime_X`) kullanın.
:::

## Konuşalım

1. Bir ortak noktası olan iki düzlem zararsız görünür. Bu bölümün üç testinden hangisi bu noktada neyin yanlış olduğunu en iyi gösterir ve neden?
2. Dualleyici demet bir özellikle tanımlanır ve bir gömmeden kurulur. Bu bölümde özelliğe nerede, kuruluşa nerede ihtiyacınız oldu?
3. Karakteristik $0$ iken, kompakt bir Riemann yüzeyi üzerindeki rezidü teoremi Stokes teoreminden çıkar. Bizim ispatımızda Stokes'un yerini ne tutar?

Proje: üçgenlenmiş projektif düzlemin altı köşesini ve yüz olmayan köşe kümelerinin tek terimlilerinin idealini alın. Programla, bu ideale göre bölüm halkasının $\mathbb{F}_3$ üzerinde Cohen-Macaulay olduğunu, ama $\mathbb{F}_2$ üzerinde olmadığını gösterin. Sonra başka üçgenlenmiş yüzeylere ve uzaylara bakın ve uzayın hangi özelliğinin belirleyici olduğunu tahmin edin.
