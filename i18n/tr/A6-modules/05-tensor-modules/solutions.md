---
title: Çözümler
source: content/A6-modules/05-tensor-modules/solutions.md
source_hash: "b06f385c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:tnsm-balanced
1. Hayır. $a$'yı $4$ kadar değiştirmek $ab$ çarpımını $4b$ kadar değiştirir ve bu, $3$'ün katı olmak zorunda değildir. $b = 1$ için aynı sınıfın $a = 1$ ve $a = 5$ temsilcileri $3$ modülünde $1$ ve $5 \equiv 2$ verir.
2. Dengeli bir dönüşümde $\beta(0, n) = 0$ olur, ama $0 + 1 = 1 \neq 0$. $5mn$ dönüşümü her değişkende toplamsaldır ve $\mathbb{Z}$ üzerinde bu yeterlidir (@ex:tnsm-balanced örneğindeki 3. madde).
3. $xy$ çarpımı $x$ ve $y$ değişkenlerinin her birinde toplamsaldır ve matris çarpımları için birleşme özelliğiyle $(xB)y = x(By)$ olur.
4. $g = \beta(1, 1)$ alın, böylece $\beta(a, b) = ab\, g$ olur. O zaman $2g = \beta(2, 1) = \beta(0, 1) = 0$ ve $3g = \beta(1, 3) = \beta(1, 0) = 0$ olur, dolayısıyla $g = 3g - 2g = 0$.
:::

::: answer chk:tnsm-construction
1. $m = 1$ ve $n = n' = 0$ için ikinci türden bağıntı $[1, 0 + 0] - [1, 0] - [1, 0] = -[1, 0]$ olur. Yani $[1, 0] = -\bigl([1, 0 + 0] - [1, 0] - [1, 0]\bigr)$.
2. Bağıntılar $(-m) \otimes n' = -(m \otimes n')$ ve $m \otimes (-n) = -(m \otimes n)$ verir. Yani $(-m) \otimes (-n) = -(m \otimes (-n)) = -(-(m \otimes n)) = m \otimes n$.
3. Her saf tensör $a \otimes b = ab\,(1 \otimes 1)$ biçimindedir. Burada $3(1 \otimes 1) = 3 \otimes 1 = 0$ ve $5(1 \otimes 1) = 1 \otimes 5 = 0$ olur, dolayısıyla $1 \otimes 1 = 2 \cdot 3(1 \otimes 1) - 5(1 \otimes 1) = 0$.
4. $\mathbb{Z}/6$ içinde $4 \otimes 5 \mapsto 4 \cdot 5 = 20 \equiv 2$.
:::

::: answer chk:tnsm-over-z
1. $\mathbb{Z}/6 \otimes \mathbb{Z}/15 \cong \mathbb{Z}/3$ ve $2 \otimes 5 \mapsto 10 \equiv 1$; bunun mertebesi $3$'tür.
2. @prop:tnsm-unit gereğince $\mathbb{Q} \otimes \mathbb{Z} \cong \mathbb{Q}$ olur. @prop:tnsm-direct-sums ve @prop:tnsm-q-torsion gereğince $\mathbb{Q} \otimes (\mathbb{Z} \oplus \mathbb{Z}/5) \cong \mathbb{Q} \oplus 0 = \mathbb{Q}$.
3. $R = \mathbb{Z}[x]$, $I = (x)$ ve $M = \mathbb{Z}[x]/(x - 2)$ alın. $2$'deki değerlendirme $M \cong \mathbb{Z}$ verir ve $x$, $M$ üzerinde $2$ ile çarpma olarak etki eder. Böylece $IM = xM$, $2\mathbb{Z}$'ye gider ve $M/IM \cong \mathbb{Z}/2$ olur. Aynı biçimde $R/(I + J) = \mathbb{Z}[x]/(x, x - 2) = \mathbb{Z}[x]/(x, 2) \cong \mathbb{Z}/2$.
4. $\gcd(2, 6) = 2$ ve $\gcd(4, 6) = 2$, dolayısıyla değişmez çarpanlar $2, 2$'dir.
:::

::: answer chk:tnsm-right-exact
1. @prop:tnsm-unit ve @prop:tnsm-cyclic-groups gereğince dizi $\mathbb{Z}/3 \xrightarrow{3} \mathbb{Z}/3 \to \mathbb{Z}/3 \to 0$ olur. $\mathbb{Z}/3$ üzerinde $3$ ile çarpma sıfır dönüşümdür ve ikinci dönüşüm bir izomorfizmadır. Dizi tamdır, ama başına $0 \to$ eklenirse ilk terimde tamlık bozulur, çünkü sıfır dönüşüm birebir değildir.
2. Dizi $\mathbb{Z}/2 \xrightarrow{3} \mathbb{Z}/2 \to \mathbb{Z}/3 \otimes \mathbb{Z}/2 = 0 \to 0$ olur. $\mathbb{Z}/2$ üzerinde $3$ ile çarpma birim dönüşümdür, dolayısıyla $0 \to \mathbb{Z}/2 \to \mathbb{Z}/2 \to 0 \to 0$ tamdır.
3. $(1, 2) \otimes (3, 1) = 3\, e_1 \otimes f_1 + e_1 \otimes f_2 + 6\, e_2 \otimes f_1 + 2\, e_2 \otimes f_2$.
4. $\mathbb{Z} \otimes \mathbb{Z}/6 \oplus \mathbb{Z}/3 \otimes \mathbb{Z}/6 \cong \mathbb{Z}/6 \oplus \mathbb{Z}/3$.
:::

::: answer chk:tnsm-scalars
1. $\mathbb{Q}$ üzerinde: @prop:tnsm-q-torsion gereğince $0 \oplus \mathbb{Q} = \mathbb{Q}$. $\mathbb{F}_3$ üzerinde: $\mathbb{Z}/\gcd(3, 6) \oplus \mathbb{F}_3 \cong \mathbb{F}_3^2$.
2. Determinant $4 - 6 = -2$'dir, dolayısıyla baz değişimi ancak ve ancak $p \neq 2$ ise tersinirdir.
3. $a + bi \mapsto (a + 2b, a - 2b)$ ile $2 + i \mapsto (4, 0)$ ve $2 - i \mapsto (0, 4)$ olur. Çarpımları $(0, 0)$'dır ve gerçekten $\mathbb{Z}[i]/(5)$ içinde $(2 + i)(2 - i) = 5 = 0$.
:::

::: answer chk:tnsm-algebras
1. $\mathbb{Q} \to \mathbb{Q}[x]$ ve $\mathbb{Z}[x] \to \mathbb{Q}[x]$ içerme dönüşümleri, @thm:tnsm-algebra teoreminin 3. maddesi gereğince $h(q \otimes p) = qp$ olan bir halka homomorfizması $h$ verir. $1 \otimes x^j$ elemanları $\mathbb{Q} \otimes \mathbb{Z}[x]$ için $\mathbb{Q}$ üzerinde bir tabandır (@thm:tnsm-free) ve $\mathbb{Q}[x]$'in $x^j$ tabanına gider. Yani $h$ bir izomorfizmadır, tıpkı @ex:tnsm-polynomials içindeki son not gibi.
2. Satır $(2 - 1) \cdot 2 + 1 = 3$ ve sütun $(1 - 1) \cdot 2 + 2 = 2$'dir, dolayısıyla $\kappa(E_{21} \otimes E_{12}) = E_{32}$.
3. $\psi(i \otimes 1 - 1 \otimes i) = (i, i) - (i, -i) = (0, 2i)$ ve $\psi(i \otimes 1 + 1 \otimes i) = (2i, 0)$. Çarpım $(0 \cdot 2i, 2i \cdot 0) = (0, 0)$ olur.
:::

::: answer chk:tnsm-fields
1. Burada $f = x^2 + 1$ polinomunun gerçek kökü yoktur, dolayısıyla $\mathbb{R}$ üzerinde indirgenemezdir ve $\mathbb{Q}(i) \otimes_{\mathbb{Q}} \mathbb{R} \cong \mathbb{R}[x]/(x^2 + 1) \cong \mathbb{C}$ olur; bu bir cisimdir.
2. Rasyonel $a$ ve $b$ için $(a + b\sqrt 3)^2 = 2$ ise $2ab = 0$ ve $a^2 + 3b^2 = 2$ olur; ne $a = 0$ ne de $b = 0$ işe yarar. Yani $x^2 - 2$ polinomu $\mathbb{Q}(\sqrt 3)$ üzerinde indirgenemezdir ve @thm:tnsm-fields gereğince tensör çarpımı bir cisimdir. Bir cisimde $e^2 = e$ ise $e(e - 1) = 0$ olur, dolayısıyla $e = 0$ ya da $e = 1$.
3. $s = -1$ için kökler $\gamma_{ij} = \alpha_i - \alpha_j$ olur ve $m \geq 2$ tane $i$ değerinin her biri için $\gamma_{ii} = 0$'dır. Yani $0$, $h$ polinomunun katlı köküdür.
:::

## Alıştırmalar

::: solution exr:tnsm-cyclic-pairs
1. @prop:tnsm-cyclic-groups gereğince: $\mathbb{Z}/4$, $0$ ve $\mathbb{Z}/5$.
2. $\mathbb{Z}/4$ içinde $3 \otimes 5 \mapsto 15 \equiv 3$ olur; mertebesi $4$'tür.
3. $a \otimes b$ tensörü, $4 \mid ab$ olduğunda $0$'dır. $a \in \{0, 4\}$ ise $b$'nin $12$ değerinin hepsi uyar; $a \in \{2, 6\}$ ise $6$ çift $b$ uyar; $a$ tek sayıysa $b$'nin $4$'ün katı olan $3$ değeri uyar. Yani $2 \cdot 12 + 2 \cdot 6 + 4 \cdot 3 = 48$ tanesi $0$'dır.
:::

::: solution exr:tnsm-q-qz
1. $\mathbb{Q}/\mathbb{Z}$ içindeki her $c/n + \mathbb{Z}$ elemanı için $n(c/n + \mathbb{Z}) = 0$ olur, dolayısıyla $\mathbb{Q}/\mathbb{Z}$ bir burulma grubudur ve @prop:tnsm-q-torsion, $\mathbb{Q} \otimes \mathbb{Q}/\mathbb{Z} = 0$ verir.
2. $\mathbb{Q} \otimes (\mathbb{Z}^2 \oplus \mathbb{Z}/7) \cong \mathbb{Q}^2$. $\mathbb{Q}/\mathbb{Z}$ içindeki her eleman, bir elemanın $7$ katıdır, dolayısıyla @prop:tnsm-q-torsion ispatı $\mathbb{Q}/\mathbb{Z} \otimes \mathbb{Z}/7 = 0$ verir.
:::

::: solution exr:tnsm-reals
1. Zorn lemmasıyla $\mathbb{R}$'nin $\mathbb{Q}$ üzerinde bir tabanı $(b_\lambda)$ vardır ve bu taban sonsuzdur, çünkü $\mathbb{Q}^n$ sayılabilirdir. O zaman $\mathbb{R} = \bigoplus_\lambda \mathbb{Q} b_\lambda$ olur, dolayısıyla @prop:tnsm-direct-sums ve @prop:tnsm-unit, $\mathbb{R} \otimes_{\mathbb{Q}} \mathbb{R} \cong \bigoplus_\lambda \mathbb{R}$ verir; bu, sonsuz boyutludur.
2. $\sqrt 2$ irrasyonel olduğundan $b_1 = 1$ ve $b_2 = \sqrt 2$ seçebiliriz. $b_\lambda \otimes b_\mu$ tensörleri $\mathbb{Q}$ üzerinde bir tabandır (@thm:tnsm-free) ve $\sqrt 2 \otimes 1 = b_2 \otimes b_1$ ile $1 \otimes \sqrt 2 = b_1 \otimes b_2$ iki farklı taban elemanıdır. $2$ skaleri $\mathbb{Q}$ içindedir, dolayısıyla $2 \otimes 1 = 1 \otimes 2$.
:::

::: solution exr:tnsm-pure-tensor
1. Katsayılar matrisi $\begin{pmatrix} 2 & 3 \\ 4 & 6 \end{pmatrix} = \begin{pmatrix} 1 \\ 2 \end{pmatrix} \begin{pmatrix} 2 & 3 \end{pmatrix}$ olur, dolayısıyla tensör $(1, 2) \otimes (2, 3)$'tür.
2. $x \otimes y$ tensörünün katsayılar matrisi $xy^{\mathsf T}$'dir ve determinantı $0$'dır. $\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$ matrisinin determinantı $-1$'dir.
3. $2I_2$ matrisinin determinantı $4 \neq 0$'dır, dolayısıyla tensör saf değildir. Bunun $(\mathbb{Z}/2)^2 \otimes (\mathbb{Z}/2)^2$ içindeki görüntüsü $0 = 0 \otimes 0$'dır.
:::

::: solution exr:tnsm-base-change-group
$\mathbb{Q}$ üzerinde burulma gider, dolayısıyla boyut $2$'dir. $\mathbb{F}_p$ üzerinde $\mathbb{Z}/a$, $\mathbb{Z}/\gcd(p, a)$ verir ve $\mathbb{Z}$, $\mathbb{F}_p$ verir. Yani boyutlar $p = 2$ için $1 + 1 + 2 = 4$, $p = 3$ için $0 + 1 + 2 = 3$ ve $p = 5$ için $2$'dir.
:::

::: solution exr:tnsm-poly-mod-n
1. $R = \mathbb{Z}$ ve $I = n\mathbb{Z}$ ile @thm:tnsm-quotient gereğince $\mathbb{Z}/n \otimes \mathbb{Z}[x] \cong \mathbb{Z}[x]/n\mathbb{Z}[x]$ olur ve katsayıları indirgemek $\mathbb{Z}[x]/n\mathbb{Z}[x] \cong (\mathbb{Z}/n)[x]$ verir. $\bar r \otimes p \mapsto r\bar p$ bileşkesi saf tensörler üzerinde çarpımsaldır, dolayısıyla bir halka izomorfizmasıdır. Çarpanların yerini $a \otimes b \mapsto b \otimes a$ ile değiştirin.
2. @ex:tnsm-gaussian-mod-p içindeki gibi $A \otimes \mathbb{F}_p \cong \mathbb{F}_p[x]/(x^2 + x + 1)$ olur. $p = 2$ için polinomun kökü yoktur, dolayısıyla halka $4$ elemanlı bir cisimdir. $p = 3$ için $x^2 + x + 1 = (x - 1)^2$ olur ve $x - 1$'in sınıfı sıfırdan farklı bir nilpotent elemandır. $p = 7$ için $x^2 + x + 1 = (x - 2)(x - 4)$ olur ve halka, $a + b\bar x \mapsto (a + 2b, a + 4b)$ ile $\mathbb{F}_7 \times \mathbb{F}_7$'dir. İdempotent elemanlar $e = 2 + 3\bar x \mapsto (1, 0)$ ve $1 - e = 6 + 4\bar x \mapsto (0, 1)$'dir.
:::

::: solution exr:tnsm-groups-two
1. En büyük ortak bölenler $\gcd(6, 4) = 2$, $\gcd(6, 24) = 6$, $\gcd(36, 4) = 4$ ve $\gcd(36, 24) = 12$'dir. $2$'nin üsleri $2, 2, 1, 1$, $3$'ün üsleri $1, 1$'dir, dolayısıyla değişmez çarpanlar $2, 2, 12, 12$ olur ve mertebe $2 \cdot 6 \cdot 4 \cdot 12 = 576$'dır. `examples/A6/tensor` içindeki `TestExercises` testi bu sayıları kontrol eder.
2. Bir $p$ asalı hem $|A|$ hem $|B|$ sayısını bölüyorsa en büyük değişmez çarpanlar $a_s$ ve $b_t$ sayılarını da böler ve $\mathbb{Z}/\gcd(a_s, b_t) \neq 0$ bir toplam terimidir. Mertebeler aralarında asalsa her $\gcd(a_i, b_j)$, $1$'dir.
3. $\mathbb{Z}/n \otimes \mathbb{Z}/n \cong \mathbb{Z}/n$. $A = \mathbb{Z}/2 \oplus \mathbb{Z}/2$ için $A \otimes A \cong (\mathbb{Z}/2)^4$.
:::

::: solution exr:tnsm-qi-qi
1. $\mathbb{Q}(i)$ üzerinde $x^2 + 1 = (x - i)(x + i)$ olur, dolayısıyla @thm:tnsm-fields, @ex:tnsm-sqrt2 içindeki gibi $a \otimes b \mapsto (ab, \bar a b)$ ile $\mathbb{Q}(i) \otimes \mathbb{Q}(i) \cong \mathbb{Q}(i) \times \mathbb{Q}(i)$ verir. O zaman $1 \otimes 1 \mapsto (1, 1)$ ve $i \otimes i \mapsto (-1, 1)$ olur, dolayısıyla idempotent elemanlar $\frac12(1 \otimes 1 - i \otimes i) \mapsto (1, 0)$ ve $\frac12(1 \otimes 1 + i \otimes i) \mapsto (0, 1)$'dir.
2. $\mathbb{Q}(\sqrt 2) \subseteq \mathbb{R}$ olduğundan $x^2 + 1$ onun üzerinde indirgenemezdir ve tensör çarpımı, derecesi $4$ olan $\mathbb{Q}(\sqrt 2)[x]/(x^2 + 1)$ cismidir. @alg:tnsm-fields, $s = 1$ ile indirgenemez $h = t^4 - 2t^2 + 9$ polinomunu bulur.
3. $\mathbb{R}[x]/(x^2 + 1) \cong \mathbb{C}$ ve $\mathbb{C}[x]/((x - i)(x + i)) \cong \mathbb{C} \times \mathbb{C}$.
:::

::: solution exr:tnsm-compute
`FieldFactors` aşağıdakileri verir ve `TestExercises` testi dereceleri kontrol eder.

1. $s = 2$ için $h = (t^4 - 2)(t^4 - 162)(t^8 + 28t^4 + 2500)$ olur, dolayısıyla $[F : \mathbb{Q}] = 8$ olmak üzere $K \otimes K \cong K \times K \times F$. $\alpha_i + 2\alpha_j$ kökleri bunu açıklar: $\alpha_j = \alpha_i$, $t^4 - 162$'nin kökleri olan $3\alpha_i$ değerlerini verir; $\alpha_j = -\alpha_i$, $-\alpha_i$ verir; $\alpha_j = \pm i\alpha_i$ ise $x^4 - 2$ polinomunun parçalanma cismi $F$'yi üreten $(1 \pm 2i)\alpha_i$ verir.
2. $s = 2$ için $h = (t^4 + 1)(t^4 + 81)(t^4 - 8t^2 + 25)(t^4 + 8t^2 + 25)$ olur, dolayısıyla $K \otimes K \cong K^4$.
3. $s = 1$ için $h = t^6 + 9t^4 - 4t^3 + 27t^2 + 36t + 31$ indirgenemezdir, dolayısıyla $\mathbb{Q}(\sqrt[3]{2}) \otimes \mathbb{Q}(\sqrt{-3})$, derecesi $6$ olan bir cisimdir. $s = 1$ için $h = t^8 + 4t^6 + 2t^4 + 28t^2 + 1$ indirgenemezdir, dolayısıyla $\mathbb{Q}(i) \otimes \mathbb{Q}(\sqrt[4]{2})$, derecesi $8$ olan bir cisimdir.
4. 3\. maddedeki iki çarpım da cisimdir. 2. madde $K$'nin dört kopyasını verir. 1. madde, @ex:tnsm-cube-root içindeki gibi, $K$'nin iki kopyasını ve daha büyük bir cismi verir.
:::

::: solution exr:tnsm-lean
İlk dönüşüm $R = \mathbb{Z}$ ile `TensorProduct.lid` dönüşümüdür ve ikinci ifade, $m$ ve $r = 3$ ile `TensorProduct.lid_tmul` ifadesidir.

```lean
open scoped TensorProduct

example (M : Type*) [AddCommGroup M] : ℤ ⊗[ℤ] M ≃ₗ[ℤ] M :=
  TensorProduct.lid ℤ M

example (M : Type*) [AddCommGroup M] (m : M) :
    TensorProduct.lid ℤ M ((3 : ℤ) ⊗ₜ m) = (3 : ℤ) • m :=
  TensorProduct.lid_tmul m 3
```
:::

::: solution exr:tnsm-quaternions
1. $\rho$, $\mathbb{R}$-doğrusaldır ve $\rho(1) = I_2$'dir. $\rho(i)^2 = \rho(j)^2 = -I_2$, $\rho(k) = \rho(i)\rho(j) = \begin{pmatrix} 0 & -i \\ -i & 0 \end{pmatrix}$ ve $\rho(j)\rho(i) = \begin{pmatrix} 0 & i \\ i & 0 \end{pmatrix} = -\rho(k)$ hesaplanır. $1, i, j, k$ çarpımları $i^2 = j^2 = -1$, $k = ij = -ji$ ve birleşme özelliğinden çıkar, görüntüler de aynı kurallara uyar. Yani taban elemanları üzerinde $\rho(qq') = \rho(q)\rho(q')$ olur ve çift doğrusallıkla her yerde geçerlidir.
2. $(z, q) \mapsto z\rho(q)$ dönüşümü $\mathbb{R}$-çift doğrusaldır, dolayısıyla @thm:tnsm-universal, $\mathbb{R}$-doğrusal bir $h$ verir. Bir $z'I_2$ skaler matrisi her matrisle değişmelidir, dolayısıyla
$$ h\bigl((z \otimes q)(z' \otimes q')\bigr) = zz'\rho(q)\rho(q') = z\rho(q)\, z'\rho(q') = h(z \otimes q)\, h(z' \otimes q') . $$
$h(ww') = h(w)h(w')$ eşitliğinin iki tarafı da çift doğrusaldır, dolayısıyla kural bütün $w, w'$ için geçerlidir. Ayrıca $h(1 \otimes 1) = I_2$.
3. $a, b \in \mathbb{C}$ için $a\rho(1) + b\rho(i) = \operatorname{diag}(a + bi, a - bi)$ olur, yani herhangi bir köşegen matris; $c\rho(j) + d\rho(k) = \begin{pmatrix} 0 & -c - di \\ c - di & 0 \end{pmatrix}$ olur, yani köşegeni sıfır olan herhangi bir matris. Dolayısıyla $h$ örtendir. İki tarafın da $\mathbb{R}$ üzerinde boyutu $2 \cdot 4 = 8$'dir (@thm:tp-basis), dolayısıyla $h$ bir izomorfizmadır.
:::

::: solution exr:tnsm-number-fields-reals
1. @thm:tnsm-fields gereğince $K \otimes \mathbb{R} \cong \mathbb{R}[x]/(f)$ olur. $\mathbb{R}$ üzerinde $f$, $r$ tane doğrusal çarpanın ve her eşlenik kök çifti için bir tane olmak üzere $c$ tane indirgenemez ikinci dereceden çarpanın çarpımıdır. Çarpanlar farklıdır, çünkü $f$, $\mathbb{Q}$ üzerinde indirgenemezdir ve bu yüzden $f'$ ile aralarında asaldır. @thm:tnsm-fields teoreminin 3. maddesi ve $\mathbb{R}[x]/(q) \cong \mathbb{C}$ ile $\mathbb{R}^r \times \mathbb{C}^c$ elde edilir.
2. $x^3 - 2$: $r = 1$, $c = 1$. $x^4 - 2$: $r = 2$, $c = 1$. $x^4 + 1$: $r = 0$, $c = 2$.
:::

::: solution exr:tnsm-whitney1938
1. @cor:snf-abelian-groups gereğince $A \cong \mathbb{Z}^r \oplus A_t$ ve $B \cong \mathbb{Z}^s \oplus B_t$ olur. @prop:tnsm-direct-sums ile açın ve $\mathbb{Z}^r \otimes \mathbb{Z}^s \cong \mathbb{Z}^{rs}$, $\mathbb{Z}^r \otimes B_t \cong B_t^r$ ve $A_t \otimes \mathbb{Z}^s \cong A_t^s$ eşitliklerini kullanın (@thm:tnsm-free).
2. $x = \sum_i a_i \otimes b_i$ yazın ve $A'$ ile $B'$, $a_i$ ve $b_i$ elemanlarının ürettiği gruplar olsun. İkinci iddia için $A' \times B'$ üzerindeki serbest grubun bir $y'$ elemanı $x'$'i temsil etsin. $A \times B$ üzerindeki serbest grupta $y'$, $K$ içindedir, dolayısıyla @eq:tnsm-relations üreteçlerinin sonlu bir birleşimidir. Bunlar $A$ ve $B$ içinden yalnızca sonlu sayıda eleman içerir. $A''$ ve $B''$, $A'$, $B'$ ve bu elemanlar tarafından üretilsin. Aynı üreteçler $A'' \otimes B''$ için $K''$ alt grubundadır, dolayısıyla $y' \in K''$.
3. $n \geq 1$ için $nx = 0$ olsun. 2. maddedeki gibi $x' \in A' \otimes B'$ seçin. O zaman $nx'$, $A \otimes B$ içinde $0$'a gider, dolayısıyla bir $A'' \otimes B''$ içinde $0$'a gider. Orada $A''$ ve $B''$ sonlu üreteçli ve burulmasızdır, yani serbesttir ve 1. madde gereğince $A'' \otimes B''$ serbesttir. Dolayısıyla $x'$'in görüntüsü $x''$, $nx'' = 0$ olduğundan $0$'dır ve görüntüsü $x$ de öyledir.
:::

::: solution exr:tnsm-lam1999
1. $\sum_i q_i \otimes y_i$ ifadesini, ortak paydayla $q_i = c_i/n$ olarak yazın. O zaman $q_i \otimes y_i = \frac1n \otimes c_iy_i$ olur ve toplam $\frac1n \otimes \sum_i c_i y_i$ olur.
2. $ky = 0$ ise $\frac1n \otimes y = \frac{k}{kn} \otimes y = \frac{1}{kn} \otimes ky = 0$ olur, tıpkı @prop:tnsm-q-torsion içindeki gibi. Tersine, $N_{\mathbb{Q}}$, $n \geq 1$ için $y/n$ çiftleri olsun; bir $k \geq 1$ için $k(n'y - ny') = 0$ ise $y/n = y'/n'$ olsun ve $y/n + y'/n' = (n'y + ny')/(nn')$ olsun. Kontroller kesirlerdekiyle aynıdır, yalnızca fazladan $k$ çarpanı vardır. $(c/e, y) \mapsto cy/e$ dönüşümü iyi tanımlıdır ve her değişkende toplamsaldır, ayrıca $(\frac1n, y)$ çiftini $y/n$ değerine gönderir. Yani $\frac1n \otimes y = 0$ ise $y/n = 0/1$ olur, yani bir $k \geq 1$ için $ky = 0$.
3. 1\. madde gereğince $\mathbb{Q} \otimes M$ içindeki bir eleman $\frac1n \otimes m$ biçimindedir. $(1 \otimes f)(\frac1n \otimes m) = \frac1n \otimes f(m) = 0$ ise 2. madde gereğince bir $k \geq 1$ için $k f(m) = f(km) = 0$ olur. $f$ birebir olduğundan $km = 0$ olur ve 2. madde $\frac1n \otimes m = 0$ verir.
:::
