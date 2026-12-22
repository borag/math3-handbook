---
title: Çözümler
source: content/A2-advanced-linear-algebra/03-duality/solutions.md
source_hash: "13b501eb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:dual-functionals
1. $x_1 - 2x_3$ ve $0$ birer fonksiyoneldir. $x_1 x_2$ fonksiyonel değildir, çünkü vektör iki katına çıkınca değeri 4 katına çıkar. $x_2 + 1$ fonksiyonel değildir, çünkü sıfır vektöründeki değeri 1'dir.
2. $\varphi(x, y) = 3x - y$ olduğundan $\varphi(2, 5) = 6 - 5 = 1$. Çekirdek, $(1, 3)$'ün gerdiği $3x - y = 0$ doğrusudur.
3. $p = a + bx + cx^2$ için değer $(a + b + c) + b = a + 2b + c$ olur, bu yüzden satır $(1, 2, 1)$'dir.
:::

::: answer chk:dual-basis
1. Sütunları $b_1, b_2$ olan matris $\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$'dir ve tersi $\begin{pmatrix} 1 & -1 \\ 0 & 1 \end{pmatrix}$'dir. Satırları $\varphi_1 = x - y$ ve $\varphi_2 = y$ verir.
2. $\varphi_1(v) = 2$ ve $\varphi_2(v) = 3$. Gerçekten de $2(1, 0) + 3(1, 1) = (5, 3)$.
3. @eq:dual-expansions gereğince $\varphi = 2\varphi_1 + 0 \varphi_2 - \varphi_3 = 2\varphi_1 - \varphi_3$.
:::

::: answer chk:dual-double-dual
1. $\operatorname{ev}_v(\varphi) = \varphi(1, 2) = 3 - 2 = 1$.
2. İspat, @thm:dual-basis sonucundan gelen $\dim V^{**} = \dim V$ eşitliğini kullanır. $F[x]$ için koordinat fonksiyonelleri $V^{*}$ uzayını germez: $p \mapsto p(1)$ fonksiyoneli, yani bütün katsayıların toplamı, bunların sonlu bir bileşimi değildir. Bu yüzden boyut sayımı geçersizdir ve @prop:dual-double-dual-infinite gereğince sonuç da geçersizdir.
3. Evet: $(\operatorname{ev}_v + \operatorname{ev}_w)(\varphi) = \varphi(v) + \varphi(w) = \varphi(v + w)$. Bu, $E$'nin toplamları koruduğunu söyler; $E$'nin doğrusallığının yarısıdır.
:::

::: answer chk:dual-annihilators
1. $W$'nin boyutu 2 olduğundan $W^0$'ın boyutu 1'dir. $x - 2y + z$ fonksiyoneli $W$ üzerinde sıfırdır, bu yüzden $W^0$'ın bir tabanıdır.
2. İki vektör bağımsızdır, bu yüzden $\dim W = 2$ ve $\dim W^0 = 4 - 2 = 2$. Bir taban $x_1 - x_3$, $x_2 - x_4$'tür.
3. Her fonksiyonel 0'da sıfır olduğundan $\{0\}^0 = V^{*}$ ve $V^0 = \{0\}$. Formül $0 + n = n$ ve $n + 0 = n$ olarak okunur.
:::

::: answer chk:dual-map
1. $T'(\psi)(x, y) = (2x - y) + (x + 3y) = 3x + 2y$.
2. $x \mapsto Ax$ dönüşümü $F^5$'ten $F^3$'e gider, bu yüzden dual dönüşüm $(F^3)^{*}$'dan $(F^5)^{*}$'a gider. @thm:dual-map-matrix gereğince matrisi $5 \times 3$ boyutlu $A^{\mathsf T}$ matrisidir.
3. Her $\psi$ için $T'(\psi) = \psi \circ 0 = 0$, bu yüzden $T' = 0$.
:::

::: answer chk:dual-rank
1. Rank-sıfırlık teoremi gereğince rank $6 - 3 = 3$ olur, yani satır uzayının boyutu 3'tür. $A^{\mathsf T}$ matrisi rankı 3 olan $6 \times 4$ boyutlu bir matristir, bu yüzden sıfır uzayının boyutu $4 - 3 = 1$'dir.
2. Matrisin sıfır uzayı $(1, -1, 1)$ tarafından gerilir. @thm:dual-map-rank gereğince satırların bileşimleri, orada sıfır olan fonksiyonellerdir. $x - y$ fonksiyoneli $(1, -1, 1)$'de $1 + 1 = 2$ değerini aldığından satırların bir bileşimi değildir.
3. @eq:dual-kernel gereğince $\ker T' = (\operatorname{im} T)^0 = W^0 = \{0\}$.
:::

::: answer chk:dual-interpolation
1. $l_0 = 1 - x$ ve $l_1 = x$. $p(0) = 3$ ve $p(1) = 8$ olduğundan $p = 3 l_0 + 8 l_1$.
2. @eq:dual-lagrange-expansions gereğince katsayılar $l_0(2) = -1$ ve $l_1(2) = 2$'dir, bu yüzden $p(2) = -p(0) + 2p(1)$. $p = 3 + 5x$ için iki taraf da 13'tür.
3. $w_0 = \int_0^1 (1 - x) \, dx = \frac12$ ve $w_1 = \int_0^1 x \, dx = \frac12$. Bu, tek bir aralık üzerinde [[trapezoidal-rule>|yamuk kuralı]]dır.
:::

## Alıştırmalar

::: solution exr:dual-basis-r2
Sütunları $b_1, b_2$ olan $B$ matrisinin determinantı $4 - 6 = -2$'dir ve
$$ B^{-1} = \begin{pmatrix} -2 & \frac32 \\ 1 & -\frac12 \end{pmatrix} . $$
Böylece $\varphi_1 = -2x + \frac32 y$ ve $\varphi_2 = x - \frac12 y$. Değerler $\varphi_1(b_1) = -2 + 3 = 1$, $\varphi_1(b_2) = -6 + 6 = 0$, $\varphi_2(b_1) = 1 - 1 = 0$ ve $\varphi_2(b_2) = 3 - 2 = 1$'dir. $(5, 6)$ vektörünün koordinatları $\varphi_1(5, 6) = -1$ ve $\varphi_2(5, 6) = 2$'dir. Gerçekten de $-(1, 2) + 2(3, 4) = (5, 6)$.
:::

::: solution exr:dual-basis-r3
Dual taban $\varphi_1 = x - y$, $\varphi_2 = y - z$, $\varphi_3 = z$'dir. Örneğin $\varphi_2$, üç vektör üzerinde 0, 1, 0 değerlerini alır. $x + y + z$ fonksiyoneli taban üzerinde 1, 2, 3 değerlerini alır, bu yüzden @eq:dual-expansions gereğince $\varphi_1 + 2\varphi_2 + 3\varphi_3$'e eşittir. Açılınca $x - y + 2y - 2z + 3z = x + y + z$ olur.
:::

::: solution exr:dual-annihilator-compute
1. $ax + by + cz$ fonksiyoneli ancak ve ancak $a + 2b + 3c = 0$ ise $(1, 2, 3)$ üzerinde sıfırdır. Çözümlerin bir tabanı $(-2, 1, 0)$, $(-3, 0, 1)$'dir, bu yüzden $L^0$'ın tabanı $-2x + y$, $-3x + z$'dir.
2. $x + y + z$ fonksiyoneli düzlem üzerinde sıfırdır ve bir düzlemin sıfırlayanının boyutu $3 - 2 = 1$'dir. Bu yüzden $x + y + z$ bir tabandır.
3. Her iki durumda da $1 + 2 = 3$ ve $2 + 1 = 3$.
:::

::: solution exr:dual-functionals-polys
$p = a + bx + cx^2$ yazın.

1. Fonksiyoneldir: $p(2) = a + 2b + 4c$, satırı $(1, 2, 4)$'tür.
2. Fonksiyonel değildir: $p = 1$ için değer 1'dir, $2p$ için ise 4'tür.
3. Fonksiyoneldir: $p'(1) = b + 2c$, satırı $(0, 1, 2)$'dir.
4. Fonksiyoneldir: $\int_0^1 (ax + bx^2 + cx^3) \, dx = \frac{a}{2} + \frac{b}{3} + \frac{c}{4}$, satırı $(\frac12, \frac13, \frac14)$'tür.
5. Fonksiyonel değildir: $\deg x = 1$ ve $\deg 2x = 1$ olur, 2 olmaz.
:::

::: solution exr:dual-derivative
1. $p = a_0 + a_1 x + a_2 x^2 + a_3 x^3$ için $D'(\operatorname{ev}_1)(p) = p'(1) = a_1 + 2a_2 + 3a_3$. Böylece $D'(\operatorname{ev}_1) = \varphi_1 + 2\varphi_2 + 3\varphi_3$.
2. $D'(\varphi_k)(x^j) = \varphi_k(j x^{j - 1})$ değeri $j = k + 1$ olduğunda $j$, diğer durumlarda 0'dır. Böylece $k \le 2$ için $D'(\varphi_k) = (k + 1) \varphi_{k + 1}$ ve $D'(\varphi_3) = 0$. $D'$ matrisinin 1, 2, 3 elemanları köşegenin altındadır. $D$ matrisinde bunlar köşegenin üstündedir, bu yüzden iki matris birbirinin devriğidir.
3. $\varphi_1, 2\varphi_2, 3\varphi_3$ görüntüleri bağımsızdır, bu yüzden $D'$ dönüşümünün rankı 3'tür ve $\ker D'$, $\varphi_3$ tarafından gerilir. Diğer yandan $\operatorname{im} D = \mathcal{P}_2$ ve @eq:dual-kernel eşitliğinin söylediği gibi $\mathcal{P}_2^0$, $\varphi_3$ tarafından gerilir.
:::

::: solution exr:dual-lagrange-nodes
1. @eq:dual-lagrange gereğince $l_{-1} = \frac{x(x - 1)}{2}$, $l_0 = 1 - x^2$ ve $l_1 = \frac{x(x + 1)}{2}$.
2. $p = 2 l_{-1} + l_0 + 4 l_1 = (x^2 - x) + (1 - x^2) + (2x^2 + 2x) = 2x^2 + x + 1$. Bu polinom $-1, 0, 1$ noktalarında 2, 1, 4 değerlerini alır.
3. Katsayılar, fonksiyonelin $l_i$ üzerindeki değerleridir. $l_{-1}'(0) = -\frac12$, $l_0'(0) = 0$ ve $l_1'(0) = \frac12$ olduğundan $p'(0) = \frac{p(1) - p(-1)}{2}$ elde ederiz. Bu, merkezî fark bölümüdür ve $\mathcal{P}_2$ üzerinde kesindir.
:::

::: solution exr:dual-onto-injective
@thm:dual-map-rank gereğince $\operatorname{im} T' = (\ker T)^0$. @eq:dual-annihilator-dimension gereğince $\dim (\ker T)^0 = \dim V - \dim \ker T$. Böylece $T'$, boyutu $\dim V$ olan $V^{*}$ üzerine ancak ve ancak $\dim \ker T = 0$ ise, yani $T$ birebir ise örtendir.
:::

::: solution exr:dual-rules
1. $W^{*}$ içindeki $\psi$ ve $V$ içindeki $v$ için $(S + T)'(\psi)(v) = \psi(Sv + Tv) = \psi(Sv) + \psi(Tv)$ olur ve bu $(S'\psi + T'\psi)(v)$'dir. Aynı biçimde $\psi(cTv) = c \psi(Tv)$ eşitliği $(cT)' = cT'$ verir.
2. Madde 1, $T \mapsto T'$ dönüşümünün toplamları ve katları koruduğunu söyler.
3. $T' = 0$ olsun. O zaman her $\psi$ ve $v$ için $\psi(Tv) = 0$ olur. $W$'ye uygulanan @prop:dual-evaluation-injective gereğince her $Tv$ sıfırdır, bu yüzden $T = 0$. Sonlu boyutta iki uzayın da boyutu $\dim V \cdot \dim W$'dir, bu yüzden dönüşüm bir izomorfizmadır. Tabanlarda bu dönüşüm @thm:dual-map-matrix gereğince $A \mapsto A^{\mathsf T}$'dir.
:::

::: solution exr:dual-quadrature-compute
Program $\frac38, \frac98, \frac98, \frac38$ ağırlıklarını verir. Örneğin $l_0 = -\frac16 (x - 1)(x - 2)(x - 3)$ polinomunun integrali $-\frac16 \cdot (-\frac94) = \frac38$'dir. Bu, Simpson'ın sekizde üç kuralıdır. Kural $x^3$ üzerinde $\frac{9 + 72 + 81}{8} = \frac{81}{4}$ verir ve bu $\int_0^3 x^3 \, dx$ değeridir. $x^4$ üzerinde $\frac{9 + 144 + 243}{8} = \frac{99}{2}$ verir, integral ise $\frac{243}{5}$'tir. Hata $\frac{9}{10}$'dur.
:::

::: solution exr:dual-lean
```lean
import Mathlib

open Module

variable {K V W : Type*} [Field K] [AddCommGroup V] [Module K V]
  [AddCommGroup W] [Module K W]

example {ι : Type*} [DecidableEq ι] [Finite ι] (b : Basis ι K V) (i j : ι) :
    b.dualBasis i (b j) = if j = i then 1 else 0 :=
  b.dualBasis_apply_self i j

example (f : V →ₗ[K] W) (ψ : Dual K W) (v : V) :
    f.dualMap ψ v = ψ (f v) :=
  rfl

example [FiniteDimensional K V] (U : Subspace K V) :
    finrank K U + finrank K U.dualAnnihilator = finrank K V :=
  U.finrank_add_finrank_dualAnnihilator_eq
```
Birinci önerme @eq:dual-delta eşitliğidir. İkincisi dual dönüşümün tanımıdır, bu yüzden `rfl` onu ispatlar. Üçüncüsü @eq:dual-annihilator-dimension eşitliğidir.
:::

::: solution exr:dual-annihilator-basis-proof
$j > k$ için $\varphi_j$ fonksiyoneli $b_1, \dots, b_k$ üzerinde sıfırdır, bu yüzden onların gerdiği $W$ üzerinde de sıfırdır ve $W^0$ içinde yer alır. $\varphi_j$'ler $V^{*}$ uzayının bir tabanının parçası olduklarından bağımsızdır. $W^0$'ı gererler: $\psi$, $W^0$ içindeyse @eq:dual-expansions gereğince $\psi = \sum_i \psi(b_i) \varphi_i$ olur ve $i \le k$ için $\psi(b_i) = 0$'dır. Böylece $\dim W^0 = n - k$.
:::

::: solution exr:dual-trace-form
Bir $A$ matrisi için $\tau_A(X) = \operatorname{tr}(AX)$ olsun. Her $\tau_A$ bir fonksiyoneldir ve $A \mapsto \tau_A$ doğrusaldır. $A E_{ji}$ matrisinin $(r, s)$ elemanı $s = i$ olduğunda $a_{rj}$, diğer durumlarda 0'dır, bu yüzden $\tau_A(E_{ji}) = a_{ij}$. Dolayısıyla $\tau_A = 0$ yalnızca $A = 0$ için olur. $F^{n \times n}$ ve duali $n^2$ boyutludur, bu yüzden $A \mapsto \tau_A$ bir izomorfizmadır.

Şimdi $f$, $f(XY) = f(YX)$ koşulunu sağlasın ve $f = \tau_A$ yazalım. O zaman $\operatorname{tr}(AXY) = \operatorname{tr}(AYX) = \operatorname{tr}(XAY)$ olur, yani her $Y$ için $\tau_{AX - XA}(Y) = 0$. Dolayısıyla her $X$ için $AX = XA$. $i \neq j$ için $X = E_{ij}$ alınınca $(i, j)$ elemanı $a_{ii} = a_{jj}$ verir ve $k \neq i$ için $(k, j)$ elemanı $a_{ki} = 0$ verir. Böylece $A = cI$ ve $f = c \operatorname{tr}$.
:::

::: solution exr:dual-gauss-two-point
1. 1 üzerinde kesinlik $w_0 + w_1 = 2$ verir. $x$ üzerinde kesinlik $s(w_1 - w_0) = 0$ verir, bu yüzden $w_0 = w_1 = 1$.
2. İki taraf da doğrusaldır, bu yüzden kural, ancak ve ancak $1, x, x^2, x^3$ üzerinde kesinse $\mathcal{P}_3$ üzerinde kesindir. $x^3$ üzerinde bu fonksiyon tek fonksiyon ve düğümler simetrik olduğundan iki taraf da 0'dır. $x^2$ üzerinde kural $2s^2$ verir ve integral $\frac23$'tür. Böylece $s^2 = \frac13$.
3. $q = (x - t_0)^2 (x - t_1)^2$ polinomunun derecesi 4'tür ve iki düğümde de sıfırdır, bu yüzden kural 0 verir. Ama $q \ge 0$ ve $q$ düğümlerin dışında pozitiftir, bu yüzden $\int_{-1}^{1} q > 0$.
:::

::: solution exr:dual-intersection-annihilator
$W_1$ üzerinde sıfır olan bir fonksiyonel $W_1 \cap W_2$ üzerinde de sıfırdır, bu yüzden $W_1^0 \subseteq (W_1 \cap W_2)^0$. Aynısı $W_2$ için de geçerlidir ve bir alt uzay, kendi iki alt uzayının toplamını içerir. Böylece $W_1^0 + W_2^0 \subseteq (W_1 \cap W_2)^0$. $n = \dim V$ ve $d_i = \dim W_i$ olsun. İlk formül ve @eq:dual-annihilator-dimension gereğince
$$ \dim(W_1^0 + W_2^0) = (n - d_1) + (n - d_2) - \big(n - \dim(W_1 + W_2)\big) = n - \dim(W_1 \cap W_2) , $$
olur; son adım $\dim(W_1 + W_2) = d_1 + d_2 - \dim(W_1 \cap W_2)$ eşitliğini kullanır. Bu, $\dim (W_1 \cap W_2)^0$ değeridir, bu yüzden içerme bir eşitliktir.
:::

::: solution exr:dual-span-criterion
$\varphi = \sum_i c_i \varphi_i$ ise $\varphi$, bütün $\varphi_i$'lerin sıfır olduğu yerde sıfırdır. Tersine, $\Phi$'nin çekirdeği $\ker \varphi_1 \cap \dots \cap \ker \varphi_m$'dir, bu yüzden $\ker \Phi \subseteq \ker \varphi$. $\operatorname{im} \Phi$ üzerinde $\lambda$'yı $\lambda(\Phi(v)) = \varphi(v)$ ile tanımlayın. Bu iyi tanımlıdır: $\Phi(v) = \Phi(w)$ ise $v - w$, $\ker \Phi$ içindedir, bu yüzden $\varphi(v) = \varphi(w)$. Doğrusaldır. $\operatorname{im} \Phi$ uzayının bir tabanını $F^m$ uzayının bir tabanına genişletin ve $\lambda$ yeni vektörler üzerinde 0 olsun. O zaman $\lambda$, $F^m$ üzerinde bir fonksiyoneldir, bu yüzden $\lambda(y) = \sum_i c_i y_i$. Dolayısıyla $\varphi(v) = \lambda(\Phi(v)) = \sum_i c_i \varphi_i(v)$.
:::

::: solution exr:dual-erdos-kaplansky
1. $\psi \mapsto \psi|_B$ kısıtlaması doğrusaldır. Birebirdir, çünkü bir doğrusal dönüşüm bir taban üzerindeki değerleriyle belirlenir. @thm:fld-free-on-basis gereğince örtendir, çünkü $B$ üzerindeki her fonksiyon bir doğrusal dönüşüme genişler.
2. Her vektör, bir $B$ tabanının sonlu bir $S$ alt kümesinin bir bileşimidir. $B$ sonsuz olduğundan $B$'nin $|B|$ tane sonlu alt kümesi vardır ve her biri en çok $\max(|F|, \aleph_0)$ vektör verir. Böylece $|V| \le |B| \cdot \max(|F|, \aleph_0) = \max(|F|, |B|)$. Tersine, $V$ içinde $B$ vardır ve bir taban vektörünün $cb$ katları da vardır, bu yüzden $|V| \ge \max(|F|, |B|)$.
3. $a_1, \dots, a_k$ farklı olsun ve $\sum_j c_j u_{a_j} = 0$ olsun. İlk $k$ koordinat, matrisi $a_j$'lerin Vandermonde matrisi olan bir doğrusal denklem sistemi verir. Bu matris tersinirdir, bu yüzden bütün $c_j = 0$. Dolayısıyla $\dim F^B \ge |F|$. Birim diziler de bağımsızdır, bu yüzden $F^B$ sonsuz boyutludur. Madde 2 gereğince $|F^B| = \max(|F|, \dim F^B) = \dim F^B$. Ama $|F^B| = |F|^{\aleph_0}$, bu yüzden $\dim V^{*} = \dim F^B = |F|^{\aleph_0} \ge 2^{\aleph_0} > \aleph_0 = \dim V$.
:::

::: solution exr:dual-trace-form-field
1. $c = a + b\sqrt 2$ ile çarpma, $1$'i $a + b\sqrt 2$'ye ve $\sqrt 2$'yi $2b + a\sqrt 2$'ye gönderir. Matrisi $\begin{pmatrix} a & 2b \\ b & a \end{pmatrix}$'dir ve izi $2a$'dır.
2. $c = u + v\sqrt 2$ ve $x = a + b\sqrt 2$ için $cx$ çarpımının rasyonel kısmı $ua + 2vb$'dir, bu yüzden $\operatorname{Tr}(cx) = 2ua + 4vb$. $K$'den dualine giden $c \mapsto \operatorname{Tr}(c \, \cdot)$ dönüşümü doğrusaldır. Birebirdir: her $x$ için $\operatorname{Tr}(cx) = 0$ ise $x = 1$ için $u = 0$ ve $x = \sqrt 2$ için $v = 0$ elde ederiz. İki uzayın da boyutu 2'dir, bu yüzden bir izomorfizmadır. $a + b\sqrt 2 \mapsto b$ fonksiyoneli için $2u = 0$ ve $4v = 1$ gerekir, yani $c = \frac{\sqrt 2}{4}$.
3. $s$ ile çarpmanın $1, s$ tabanındaki matrisi $\begin{pmatrix} 0 & t \\ 1 & 0 \end{pmatrix}$'dir ve izi 0'dır. $F$ içinde $a$ ile çarpmanın izi $2a = 0$'dır, çünkü $F$ içinde $2 = 0$. Böylece $\operatorname{Tr}$, $K$ üzerinde sıfırdır ve her $c$ için $x \mapsto \operatorname{Tr}(cx)$ sıfırdır. $K$'nin sıfırdan farklı fonksiyonelleri bu biçimde değildir. Bunun olduğu cisimlere ayrılabilir olmayan genişlemeler denir.
:::
