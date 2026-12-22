---
title: Çözümler
source: content/A2-advanced-linear-algebra/02-quotients/solutions.md
source_hash: "7fea5c37"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:quo-cosets
1. $(5, 5) - (3, 1) = (2, 4) = 2(1, 2)$ farkı $W$ içinde olduğundan ilk iki yan küme eşittir. $(4, 4) - (3, 1) = (1, 3)$ farkı $(1, 2)$'nin katı değildir, bu yüzden son ikisi eşit değildir.
2. Bunlar, $z = 0$ düzleminin her $(a, b)$ noktası için bir tane olmak üzere $\{(a, b, t) : t \in \mathbb{R}\}$ düşey doğrularıdır.
3. Alt uzayda $2^2 = 4$ vektör vardır ve yan kümeler $\mathbb{F}_2^4$ içindeki 16 vektörü, her biri 4 vektörlü $16/4 = 4$ yan kümeye ayırır.
:::

::: answer chk:quo-quotient-space
1. Doğrunun basamak biçimindeki tabanı $(1, 1, 1)$'dir ve pivot 1. sütundadır. Normal biçim $(2, 3, 5) - 2(1, 1, 1) = (0, 1, 3)$'tür ve $\dim \mathbb{R}^3/W = 3 - 1 = 2$ olur.
2. @prop:quo-coset-equal gereğince, ancak ve ancak $v - 0 = v$, $W$ içindeyse $v + W = 0 + W$ olur. $0 + W$ da $V/W$'nin sıfırıdır.
:::

::: answer chk:quo-first-isomorphism
1. $\ker T$, $(1, -1, 1)$'in gerdiği alt uzaydır. Yan kümeler ona paralel doğrulardır. İzomorfizma $v$'den geçen doğruyu $T(v)$'ye gönderir. $T(1, 0, 0) = (1, 0)$ ve $T(0, 0, 1) = (0, 1)$ olduğundan $T$, $\mathbb{R}^2$ üzerine örtendir. Böylece $\mathbb{R}^3/\ker T \cong \mathbb{R}^2$.
2. $W$, $y$ ekseniyse $T$, $W$ üzerinde sıfırdır, bu yüzden $\mathbb{R}^2/W$ üzerinden çarpanlara ayrılır. $W$, $x$ ekseniyse ayrılmaz, çünkü $T(1, 0) = 1 \neq 0$.
:::

::: answer chk:quo-more-isomorphisms
1. $U \cap W$, $e_2$'nin gerdiği alt uzay; $U + W$ ise $e_1, e_2, e_3$'ün gerdiği alt uzaydır. İki tarafın da boyutu $2 - 1 = 3 - 2 = 1$'dir.
2. @thm:quo-correspondence gereğince, $\mathbb{R}^3$'ün $W$'yi içeren alt uzayları şunlardır: $\{0\}$'ı veren $W$ düzleminin kendisi ve bütün $\mathbb{R}^3/W$ doğrusunu veren $\mathbb{R}^3$.
:::

::: answer chk:quo-codimension
1. $p \mapsto (p(0), p'(0))$ ile $\mathbb{R}^2$'ye giden dönüşüm doğrusaldır ve örtendir; $1 \mapsto (1, 0)$ ve $x \mapsto (0, 1)$. Çekirdeği bu alt uzaydır, bu yüzden koboyut 2'dir.
2. $x^4 + x + 1 = (x^2 + 1)(x^2 - 1) + x + 2$. Kalan $x + 2$'dir, bu yüzden yan küme $2 \cdot (1 + (x^2 + 1)) + 1 \cdot (x + (x^2 + 1))$ ile verilir.
:::

::: answer chk:quo-exact-sequences
1. Evet. İlk dönüşüm birebirdir, ikincisi örtendir ve $(x, y) \mapsto x - y$ dönüşümünün çekirdeği $x = y$ doğrusudur, bu da ilk dönüşümün görüntüsüdür.
2. $s(t) = (t, 0)$ ve $s(t) = (0, -t)$. İkisi de $g(s(t)) = t$ verir.
:::

## Alıştırmalar

::: solution exr:quo-cosets-r3
1. Evet: $(1, 2, 3) - (3, 2, 1) = (-2, 0, 2) = -2(1, 0, -1)$.
2. Hayır: $(1, 0, 1)$, $(1, 0, -1)$'in katı değildir.
3. Bu, $(0, 1, 0)$'dan geçen ve $W$'ye paralel olan $\{(t, 1, -t)\}$ doğrusudur. 0'ı içermediği için alt uzay değildir.
:::

::: solution exr:quo-equal-cosets
1. $u + W = v + W$ ise $u = u + 0$ ifadesi $v + W$ içindedir. Tersine, $u = v + w$ ise $u - v = w$ ifadesi $W$ içindedir ve @prop:quo-coset-equal, $u + W = v + W$ verir.
2. $x$ ikisinde de bulunuyorsa, madde 1 $x + W = u + W$ ve $x + W = v + W$ verir.
3. Bir alt uzay 0'ı içerir. $0 \in v + W$ ise madde 1 $v + W = 0 + W = W$ verir, bu yüzden $v \in W$ olur. Tersine, $v \in W$ iken $v + W = W$ olur.
:::

::: solution exr:quo-basis-r3
1. İkinci satırı birinciden çıkarmak $(1, 0, -1)$ ve $(0, 1, 1)$ verir; pivotlar 1. ve 2. sütundadır.
2. $(1, 2, 3) - 1 \cdot (1, 0, -1) = (0, 2, 4)$, sonra $(0, 2, 4) - 2 \cdot (0, 1, 1) = (0, 0, 2)$.
3. Sütun 3 bir pivot sütunu değildir, bu yüzden $e_3 + W$ bir tabandır. $(1, 2, 3) + W$'nin koordinatı, normal biçiminin üçüncü elemanı olan 2'dir. Kontrol edin: $(1, 2, 3) - (0, 0, 2) = (1, 1, 0) + (0, 1, 1)$ ifadesi $W$ içindedir.
:::

::: solution exr:quo-affine
1. $W$, $x + 2y + z = 0$ düzlemidir ve $v = (4, 0, 0)$ bir çözümdür. @thm:solution-structure gereğince çözümler $v + W$'dir.
2. $Ax_0 = b$ ise ancak ve ancak $A(x - x_0) = 0$ olduğunda $Ax = b$ olur, bu yüzden çözüm kümesi $x_0 + \ker A$'dır. $b$ ve $b'$ aynı yan kümeyi veriyorsa, bu yan kümedeki bir $x$ için $b = Ax = b'$ olur.
:::

::: solution exr:quo-polynomials-mod-p
1. $x^3 - 2$ modülünde $x^3$'ün yan kümesi 2'ninkiyle, $x^4$'ünki $2x$'inkiyle aynıdır. Böylece yan küme $3 + 2x$'inkidir ve koordinatları $(3, 2, 0)$'dır.
2. $x^2 \equiv -2x - 3$, bu yüzden $x^3 \equiv -2x^2 - 3x \equiv -2(-2x - 3) - 3x = x + 6 = x + 1$. Kontrol edin: $\mathbb{F}_5$ üzerinde $(x^2 + 2x + 3)(x - 2) = x^3 - x - 6 = x^3 - x - 1$.
3. @prop:quo-polys-mod-p gereğince 2 yan kümeden oluşan bir tabanı vardır, bu yüzden $5^2 = 25$ elemanı vardır.
:::

::: solution exr:quo-induced-maps
1. $q \circ T \colon V \to V/W$ dönüşümü doğrusaldır ve $T(w) \in W$ olduğundan $W$ üzerinde sıfırdır. @thm:quo-universal gereğince $\bar{T} \circ q$ biçiminde çarpanlara ayrılır; formül budur.
2. $T(t, 0, 0) = (t, 0, 0)$, bu yüzden $T(W) \subseteq W$. Sonra $T(e_2) = (1, 1, 0) = e_2 + e_1$, bu yüzden $\bar{T}(e_2 + W) = e_2 + W$ ve $\bar{T}(e_3 + W) = 2e_3 + W$. Matris $\begin{bmatrix} 1 & 0 \\ 0 & 2 \end{bmatrix}$'dir.
3. Burada $e_1 + W = 0 + W$ ama $T(e_1) + W = e_2 + W$ ile $T(0) + W = W$ farklıdır, bu yüzden formül bir dönüşüm vermez.
:::

::: solution exr:quo-hamming
1. $H$'nin 1, 2 ve 4. sütunları $e_1$, $e_2$, $e_3$'tür (düşük basamaktan başlayan ikilik basamaklar), bu yüzden $H$'nin rankı 3'tür. O zaman $\dim C = 7 - 3 = 4$ ve $C$'nin $2^4 = 16$ kod kelimesi vardır.
2. $H \colon \mathbb{F}_2^7 \to \mathbb{F}_2^3$ örtendir ve çekirdeği $C$'dir, bu yüzden $\bar{H}$ bir $\mathbb{F}_2^7 / C \cong \mathbb{F}_2^3$ izomorfizmasıdır. $Hx$ değeri $x + C$ yan kümesini adlandırır ve iki vektör ancak ve ancak $Hx = Hy$ ise aynı yan kümededir.
3. 0 vektörünün sendromu 0'dır ve $e_j$'nin sendromu, $j$'nin ikilik basamakları olan $j$. sütundur. Bu 8 sendromun hepsi farklıdır ve 8 yan küme vardır, bu yüzden her yan küme 8 vektörden tek birini içerir.
4. $c$ gönderilip $c + e_j$ alınırsa sendrom $H(c + e_j) = He_j$'dir, yani $j$'nin ikilik basamaklarıdır. Demek ki sendrom hatanın konumudur ve $e_j$ eklemek hatayı düzeltir.
:::

::: solution exr:quo-second-iso-example
1. $U \cap W$, $e_3$'ün gerdiği alt uzaydır ve $U + W = \mathbb{R}^4$.
2. $e_1 + U \cap W$ ve $e_2 + U \cap W$, $U/(U \cap W)$'nin bir tabanını; $e_1 + W$ ve $e_2 + W$ ise $\mathbb{R}^4/W$'nin bir tabanını oluşturur. İzomorfizma, $i = 1, 2$ için $e_i + U \cap W$'yi $e_i + W$'ye gönderir.
:::

::: solution exr:quo-universal-unique
$Q$'nun özelliğini, $W$ üzerinde sıfır olan $T = q$ dönüşümüne uygulayın: $\psi \circ p = q$ olan tek bir $\psi \colon Q \to V/W$ vardır. @thm:quo-universal, $p$'ye uygulanırsa $\varphi \circ q = p$ olan tek bir $\varphi \colon V/W \to Q$ vardır. O zaman $\psi \circ \varphi \circ q = q$ ve ayrıca $\mathrm{id} \circ q = q$ olur, bu yüzden @thm:quo-universal teoremindeki teklik $\psi \circ \varphi = \mathrm{id}$ verir. Aynı biçimde $\varphi \circ \psi \circ p = p = \mathrm{id} \circ p$ olur ve $Q$'nun özelliği $\varphi \circ \psi = \mathrm{id}$ verir. Yani $\varphi$ bir izomorfizmadır. Tektir, çünkü $\varphi \circ q = p$ onu her yan kümede belirler.
:::

::: solution exr:quo-alternating-proof
$K_i = \ker f_i$ olsun; $f_n$, $V_n$ üzerinde sıfır dönüşüm olsun, yani $K_n = V_n$ ve $K_1 = 0$. Tamlık $\operatorname{im} f_i = K_{i+1}$ verir. Rank-sıfırlık teoremi $i < n$ için $\dim V_i = \dim K_i + \dim K_{i+1}$ ve $\dim V_n = \dim K_n$ verir. Dönüşümlü toplamda $2 \leq j \leq n$ olan her $\dim K_j$, $V_{j-1}$'den ve $V_j$'den olmak üzere ters işaretlerle iki kez görünür. Böylece toplam $\pm \dim K_1 = 0$ olur.
:::

::: solution exr:quo-continuous-mod-zero
1. $f \mapsto (f(0), f(1))$ dönüşümü doğrusaldır ve çekirdeği $W_1$'dir. Örtendir, çünkü $f(x) = a + (b - a)x$, $(a, b)$'ye gider. Böylece $\operatorname{codim} W_1 = 2$.
2. $[0, \tfrac12]$ üzerine kısıtlama $R$ doğrusaldır ve çekirdeği $W_2$'dir. Örtendir: $[0, \tfrac12]$ üzerinde sürekli bir $g$'yi $g(\tfrac12)$ sabitiyle genişletin. @thm:quo-first-isomorphism gereğince $V/W_2 \cong C[0, \tfrac12]$. Bu uzay $1, x, x^2, \dots$ bağımsız fonksiyonlarını içerir, bu yüzden sonsuz boyutludur.
:::

::: solution exr:quo-sequences-mod-finite
Farklı $\ell_1, \dots, \ell_m$ asalları için $\sum_{k=1}^m c_k a_{\ell_k}$ ifadesinin $W$ içinde olduğunu ve $c_1 \neq 0$ olduğunu varsayın. $n = \ell_1^j$ noktasındaki terim her $j \geq 1$ için $c_1$'dir, çünkü $\ell_1^j$, $\ell_1$'in katıdır ve diğer $\ell_k$'lerin hiçbirinin katı değildir. Böylece dizinin sonsuz sayıda sıfırdan farklı terimi vardır; bu bir çelişkidir. O hâlde bütün $c_k = 0$'dır. Sonsuz sayıda asal olduğundan $V/W$ sonsuz boyutludur.
:::

::: solution exr:quo-correspondence-count
@thm:quo-correspondence gereğince $W \mapsto W/U$, $W \supseteq U$ olan alt uzaylardan $\mathbb{F}_q^n / U$'nun alt uzaylarına birebir örten bir dönüşümdür. @thm:quo-dimension gereğince $\dim W/U = m - k$ ve $\mathbb{F}_q^n/U \cong \mathbb{F}_q^{n-k}$. $q = 2$, $n = 4$, $k = 1$, $m = 2$ için $\mathbb{F}_2^3$'ün doğrularını sayarız: $(2^3 - 1)/(2 - 1) = 7$ tane $\mathbb{F}_2^4$ düzlemi verilen bir doğruyu içerir.
:::

::: solution exr:quo-cardinal-dimension
1. $W$'nin bir $(w_j)_{j \in J}$ tabanını, yeni $(v_k)_{k \in K}$ vektörleriyle $V$'nin bir tabanına genişletin (@thm:fld-basis-exists). @thm:quo-dimension gereğince $v_k + W$ yan kümeleri $V/W$'nin bir tabanıdır, bu yüzden $\dim V = |J| + |K| = \dim W + \dim V/W$.
2. $\dim V/W$ sonluysa ve $\dim V$ sonsuzsa $\dim W$ sonsuzdur. Sonsuz bir $\kappa$ kardinali ve sonlu bir $n$ için $\kappa + n = \kappa$ olduğundan $\dim V = \dim W + n = \dim W$.
3. $1, x^2, x^4, \dots$'in gerdiği çift polinomlar $W$'dir. Üssü tek sayı olan kuvvetler $V/W$'nin $x + W, x^3 + W, \dots$ tabanını verir ve iki boyut da sayılabilirdir.
:::

::: solution exr:quo-modules
Yan kümenin, bölüm modülünün ve $q$'nun tanımları yalnızca toplamları ve katları kullanır, bu yüzden aynen geçerli olur. @thm:quo-universal, @thm:quo-first-isomorphism ve ikinci ile üçüncü izomorfizma teoremlerinin ispatları yalnızca çekirdeği, görüntüyü ve bir alt modülün kapalılığını kullanır. Hiçbiri bir skalerin tersini kullanmaz, bu yüzden modüller için de geçerlidirler. @thm:quo-dimension geçerli değildir. $2\mathbb{Z}$ alt modülünün $\{2\}$ tabanı vardır ve bu taban $\mathbb{Z}$'nin hiçbir tabanının parçası değildir, çünkü $\mathbb{Z}$'nin her tabanı $\{1\}$ ya da $\{-1\}$'dir. Ayrıca $\mathbb{Z}/2\mathbb{Z}$'nin iki elemanı vardır ama hiç tabanı yoktur, çünkü her $x$ elemanı için $2x = 0$'dır. @prop:quo-split, $0 \to 2\mathbb{Z} \to \mathbb{Z} \to \mathbb{Z}/2\mathbb{Z} \to 0$ için geçerli değildir. Bir $s$ kesiti, 1'in sınıfını $2n = s(0) = 0$ olan bir $n$ tam sayısına gönderirdi, bu yüzden $n = 0$ olur. O zaman $g(s(1)) = 0 \neq 1$.
:::

::: solution exr:quo-normal-form-compute
Basamak biçiminin satırları $(1, 0, 1, 2)$ ve $(0, 1, 1, 1)$'dir; pivotlar 1. ve 2. sütundadır. Bir normal biçim $(0, 0, a, b)$'dir ve bu türden 25 vektörün hepsi ortaya çıkar. Böylece her biri 25 vektörlü 25 yan küme vardır ve @thm:quo-dimension teoreminin dediği gibi $25 = 5^{4 - 2}$ olur.
:::

::: solution exr:quo-lean-first-iso
```lean
import Mathlib

variable {K V W : Type*} [Field K] [AddCommGroup V] [Module K V]
  [AddCommGroup W] [Module K W]

example (f : V →ₗ[K] W) :
    Nonempty ((V ⧸ LinearMap.ker f) ≃ₗ[K] LinearMap.range f) :=
  ⟨f.quotKerEquivRange⟩

example (f : V →ₗ[K] W) (v : V) :
    f.quotKerEquivRange (Submodule.Quotient.mk v) = ⟨f v, LinearMap.mem_range_self f v⟩ :=
  rfl

example [FiniteDimensional K V] (U : Submodule K V) :
    Module.finrank K (V ⧸ U) + Module.finrank K U = Module.finrank K V :=
  Submodule.finrank_quotient_add_finrank U
```

İlk örnek izomorfizmanın kendisini verir. İkincisi `rfl` ile geçerlidir: Mathlib, `quotKerEquivRange`'i @thm:quo-first-isomorphism içindeki formülle tanımlar. Üçüncüsü, terimleri başka bir sırayla yazılmış @eq:quo-dimension eşitliğidir.
:::
