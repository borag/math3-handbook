---
title: Çözümler
source: content/F14-monoidal-categories/04-hopf-algebras/solutions.md
source_hash: "01af8280"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:hpfm-monoids
1. Tek eleman birim dönüşüm olarak etki eder. Demek ki her kümenin böyle tam olarak bir yapısı vardır ve modüller kümelerdir.
2. Birinci resim, birim yasası gereğince $\mu$'ye eşittir. Demek ki büyüklükler $(2, 2)$'dir: dönüşüm 1 ve 2'yi 1'e, 3 ve 4'ü 2'ye gönderir.
3. Bir $n \to 1$ morfizması ve $n$ tane $1 \to n$ morfizması vardır.
:::

::: answer chk:hpfm-coalgebras
1. Bu, $i + j + k = 2$ üzerinden $d_i \otimes d_j \otimes d_k$'lerin toplamıdır. Altı terimin indisleri $(2, 0, 0)$, $(0, 2, 0)$, $(0, 0, 2)$, $(1, 1, 0)$, $(1, 0, 1)$ ve $(0, 1, 1)$'dir.
2. Bütün $i, j$'ler için $(f * g)(e_{ij}) = \sum_k f(e_{ik}) g(e_{kj}) = 2$ olur.
3. Hayır. $\Delta(e_{11}) = e_{11} \otimes e_{11} + e_{12} \otimes e_{21}$'dir.
:::

::: answer chk:hpfm-bialgebras
1. $\Delta(1) = 1 \otimes 1$ ve $\varepsilon(1) = 1$. Bunlar, $\eta$'nın bir kocebir morfizması olduğunu söyleyen iki aksiyomdur.
2. $\Delta(xy) = xy \otimes 1 + x \otimes y + y \otimes x + 1 \otimes xy$.
3. Hiç yoktur, çünkü $\varepsilon(x)$ grup benzeri bir eleman için 1, ilkel bir eleman için 0'dır.
:::

::: answer chk:hpfm-antipode
1. $S(vw) = S(w) S(v) = (-w)(-v) = wv$.
2. Madde 5, çünkü $K[G]$ kodeğişmelidir.
3. $\sum S(x_1) x_2 S(x_3) = \sum \varepsilon(x_1) S(x_2) = S(x)$.
:::

::: answer chk:hpfm-hopf-monoids
1. @prop:hpfm-set-comonoid kullanılırken: komonoid yapısı tektir ve her morfizma bir komonoid morfizmasıdır.
2. $\beta(g \otimes h) = g \otimes gh$ ve $\beta^{-1}(g \otimes h) = g \otimes g^{-1} h$.
3. $\beta(0 \otimes 0) = 0 \otimes 0$ ve $\beta(0 \otimes 1) = 0 \otimes 0$; burada 0, $M$'nin elemanıdır, sıfır vektörü değildir.
:::

::: answer chk:hpfm-taft
1. $c(2, 1) = 1 + q$ ve $c(3, 1) = 1 + q + q^2$. Birincisi $q = -1$ için 0'dır. İkincisi, ancak ve ancak $q$ ilkel bir üçüncü dereceden birim kök ise ya da karakteristik 3'te $q = 1$ ise 0'dır.
2. $AB = x \otimes xg$ ile $\Delta(x^2) = A^2 + (1 + q) AB + B^2 = 1 \otimes x^2 + (1 + q) \, x \otimes xg + x^2 \otimes g^2$ elde ederiz.
3. Orada $q^2 = 1$, $(q - 1)^2 = 0$ demektir, dolayısıyla $q = 1$'dir. İlkel bir ikinci dereceden birim kök yoktur.
:::

::: answer chk:hpfm-frobenius
1. $x^2, x, 1$'dir, çünkü ancak ve ancak $i + j = 2$ ise $\tau(x^i x^j) = 1$'dir.
2. Hayır. Çekirdeğini $x$ gerer ve bu bir idealdir.
3. Çözümler 0 ve $S_3 \to \mathbb{C}^\times$ homomorfizmalarıdır. Bunlar sabit 1 fonksiyonu ve işarettir.
:::

## Alıştırmalar

::: solution exr:hpfm-counit
$\Delta(c)$'ye $\varepsilon \otimes \varepsilon'$'nü uygulayın. $\sum \varepsilon(c_1) \varepsilon'(c_2) = \varepsilon\bigl( \sum c_1 \varepsilon'(c_2) \bigr) = \varepsilon(c)$ olur ve aynı biçimde bu, $\varepsilon'\bigl( \sum \varepsilon(c_1) c_2 \bigr) = \varepsilon'(c)$'dir. Bu, bir monoidin biriminin tek olduğunun ispatının baş aşağı hâlidir.
:::

::: solution exr:hpfm-ordinal-count
Bir $m \to n$ morfizması, toplamı $m$ olan $k_1, \dots, k_n \ge 0$ büyüklüklerinin bir listesidir. Onu, çubuklar grupları ayırmak üzere, $m$ nokta ve $n - 1$ çubuktan oluşan bir sıra olarak yazın. Böyle $\binom{m + n - 1}{m}$ sıra vardır. $m = 4$ ve $n = 3$ için bu $\binom{6}{4} = 15$'tir.
:::

::: solution exr:hpfm-two-variables
$\Delta(x^2 y) = (x^2 \otimes 1 + 2 x \otimes x + 1 \otimes x^2)(y \otimes 1 + 1 \otimes y)$. Bu şudur:
$$ x^2 y \otimes 1 + x^2 \otimes y + 2 xy \otimes x + 2 x \otimes xy + y \otimes x^2 + 1 \otimes x^2 y . $$
:::

::: solution exr:hpfm-cocommutative
Simetri $g \otimes g$'yi sabit bırakır, dolayısıyla $K[G]$'nin $G$ tabanı üzerinde $\sigma \circ \Delta = \Delta$ olur. $f \in K^G$ için $\sigma(\Delta(f))$ fonksiyonu $(g, h)$'yi $f(hg)$'ye gönderir. Demek ki $K^G$, ancak ve ancak bütün $f$, $g$ ve $h$ için $f(gh) = f(hg)$ ise kodeğişmelidir. $f$ olarak, $gh$'de 1, başka yerlerde 0 olan fonksiyonu alın. O zaman $gh = hg$ elde ederiz.
:::

::: solution exr:hpfm-matrix-dual
$f_{ij}$, $e_{ij}$'nin dual tabanı olsun. O zaman $(f_{ij} * f_{kl})(e_{ab}) = \sum_c f_{ij}(e_{ac}) f_{kl}(e_{cb})$ olur. Bir terim, ancak ve ancak $a = i$, $c = j = k$ ve $b = l$ ise 1'dir. Demek ki $f_{ij} * f_{kl}$, $j = k$ için $f_{il}$, diğer durumlarda 0'dır. Bu, $e_{ij}$ matrislerinin kuralıdır. Birim $\varepsilon = \sum_i f_{ii}$'dir.
:::

::: solution exr:hpfm-maps
1. $g \in G(C)$ için $\Delta(f(g)) = (f \otimes f)(g \otimes g) = f(g) \otimes f(g)$ ve $\varepsilon(f(g)) = \varepsilon(g) = 1$ olur.
2. Bir $G \to H$ homomorfizması bir $K[G] \to K[H]$ doğrusal dönüşümüne genişler ve bu dönüşüm taban üzerinde çarpımları, birimleri, koçarpımları ve kobirimleri korur. Tersine, bir bicebir dönüşümü, madde 1 ve @prop:hpfm-grouplike gereğince $G = G(K[G])$'yi $G(K[H]) = H$'ye gönderir ve çarpımları korur. $G$ bir taban olduğundan bu iki geçiş birbirinin tersidir.
:::

::: solution exr:hpfm-functions
1. $\delta_m \otimes \delta_n$ fonksiyonları $M \times M$ üzerindeki fonksiyonların bir tabanına karşılık gelir, dolayısıyla $K^M \otimes K^M$ bu fonksiyonların cebiridir. Kobirleşme yasasının her iki yanı $(l, m, n) \mapsto f(lmn)$'dir. Kobirim yasaları $f(1n) = f(n)$ ve $f(m1) = f(m)$'dir. Ayrıca $\Delta(f f')(m, n) = f(mn) f'(mn)$'dir, dolayısıyla $\Delta$ çarpımları korur ve sabit 1 fonksiyonunu 1'e gönderir. $\varepsilon$ dönüşümü 1'deki değerlendirmedir, yani bir homomorfizmadır.
2. $\Delta(f) = f \otimes f$, $f(mn) = f(m) f(n)$ olduğunu, $\varepsilon(f) = 1$ ise $f(1) = 1$ olduğunu söyler. Demek ki grup benzeri elemanlar, $M$'den, çarpmasıyla alınan $K$'ye giden homomorfizmalardır. @prop:hpfm-grouplike gereğince boyutu $|M|$ olan bir uzayda bağımsızdırlar.
:::

::: solution exr:hpfm-matrices
Bir bicebirde $\varepsilon \colon M_n(K) \to K$, $\varepsilon(1) = 1$ olan bir cebir homomorfizmasıdır. $i \neq j$ için $e_{ij}^2 = 0$'dır, dolayısıyla $\varepsilon(e_{ij})^2 = 0$ ve $\varepsilon(e_{ij}) = 0$ olur. O zaman her $i$ için, bir $j \neq i$ ile $\varepsilon(e_{ii}) = \varepsilon(e_{ij}) \varepsilon(e_{ji}) = 0$ olur. Demek ki $\varepsilon(1) = \sum_i \varepsilon(e_{ii}) = 0$'dır, bu bir çelişkidir.
:::

::: solution exr:hpfm-matrix-functions
1. $A$ cebiri bir polinom cebiridir, dolayısıyla $\Delta$ ve $\varepsilon$ homomorfizmalara genişler. Bir kocebirin yasaları @ex:hpfm-coalgebras gereğince değişkenler üzerinde geçerlidir ve bu yasalardaki bütün dönüşümler homomorfizmadır, dolayısıyla $A$ üzerinde geçerlidirler.
2. Değişmeli $A \otimes A$ halkası üzerindeki matrislerde $(\Delta(x_{ij}))$ matrisi, $(x_{ij} \otimes 1)$ ve $(1 \otimes x_{ij})$'nin çarpımıdır. Determinant çarpımları korur, dolayısıyla $\Delta(\det) = (\det \otimes 1)(1 \otimes \det) = \det \otimes \det$ olur. Ayrıca $\varepsilon(\det)$ birim matrisin determinantıdır, yani 1'dir. Bir Hopf cebirinde grup benzeri bir eleman tersinirdir. Ama bir cisim üzerindeki bir polinom halkasının tersinir elemanları sıfırdan farklı sabitlerdir ve $\det$ sabit değildir.
:::

::: solution exr:hpfm-sl2
$D = ad - bc$ olsun. @exr:hpfm-matrix-functions gereğince $\Delta(D) = D \otimes D$ ve $\varepsilon(D) = 1$'dir. $A \otimes A$ içinde $\Delta(D)$'nin görüntüsü $1 \otimes 1$'dir. Demek ki $\Delta$ ve $\varepsilon$, $A$ bölüm cebiri üzerinde tanımlıdır ve aksiyomlar orada geçerlidir.

Antipot ters matristen gelir: $S(a) = d$, $S(b) = -b$, $S(c) = -c$, $S(d) = a$. Bu, $ad - bc = 1$'i korur ve $A$ değişmelidir, dolayısıyla $S$, çarpımları ters de çeviren bir homomorfizmaya genişler. @lem:hpfm-generators gereğince üreteçleri kontrol ederiz. $a$ için $\Delta(a) = a \otimes a + b \otimes c$ ve $S(a) a + S(b) c = da - bc = 1 = \varepsilon(a)$ olur. $b$ için $\Delta(b) = a \otimes b + b \otimes d$ ve $S(a) b + S(b) d = db - bd = 0$ olur. $c$ ve $d$ üreteçleri ve öbür taraf, aynı iki matris çarpımının elemanlarıdır.
:::

::: solution exr:hpfm-dimension-two
$\ker \varepsilon = \mathbb{C} x$ olsun. Bu bir idealdir, dolayısıyla $x^2 = cx$'tir. $x$'i değiştirdikten sonra $x^2 = 0$ ya da $x^2 = x$ olur. Cebirin tabanı $1, x$'tir ve cebir değişmelidir. Kobirim yasaları gereğince $\varepsilon \otimes 1$ ve $1 \otimes \varepsilon$, $\Delta(x) - x \otimes 1 - 1 \otimes x$'i sıfıra gönderir. Demek ki bu, bir $t$ sayısı için $t \, x \otimes x$'tir.

$x^2 = 0$ ise $0 = \Delta(x)^2 = 2 \, x \otimes x$ olur, bu bir çelişkidir. Demek ki $x^2 = x$'tir ve $\Delta(x)^2 = x \otimes 1 + 1 \otimes x + (t^2 + 4t + 2) \, x \otimes x$ olur. Bu $\Delta(x)$ olmak zorundadır, dolayısıyla $t^2 + 3t + 2 = 0$ ve $t \in \{-1, -2\}$ olur.

$t = -1$ için $e = 1 - x$ elemanı $\Delta(e) = e \otimes e$ ve $\varepsilon(e) = 1$ eşitliklerini sağlar. Demek ki grup benzeridir ve dolayısıyla tersinirdir. Ama $e^2 = e$ eşitliği $e = 1$ verir, bu bir çelişkidir. $t = -2$ için $g = 1 - 2x$ elemanı, $g^2 = 1$ olan grup benzeri bir elemandır ve $1, g$ bir tabandır. Demek ki $H = \mathbb{C}[\mathbb{Z}/2]$'dir.
:::

::: solution exr:hpfm-lean
`left_inv_eq_right_inv` gereğince bir sol ters ile bir sağ ters eşittir. Sonra her iki dönüşümü $x \otimes y$'ye uygularız.

```lean
import Mathlib.RingTheory.HopfAlgebra.Convolution

open HopfAlgebra LinearMap TensorProduct WithConv

example {K H : Type*} [Field K] [Ring H] [HopfAlgebra K H]
    (hL : toConv (antipode K ∘ₗ mul' K H) * toConv (mul' K H) = 1)
    (hR : toConv (mul' K H) * toConv (mul' K H ∘ₗ
      map (antipode K) (antipode K) ∘ₗ (TensorProduct.comm K H H).toLinearMap) = 1)
    (x y : H) : antipode K (x * y) = antipode K y * antipode K x := by
  have h := left_inv_eq_right_inv hL hR
  have hxy := congrArg (fun f => f.ofConv (x ⊗ₜ[K] y)) h
  simpa using hxy
```

Mathlib'de sonuç, iki varsayım olmadan, `HopfAlgebra.antipode_mul_antidistrib` adıyla vardır.
:::

::: solution exr:hpfm-grouplike-taft
$x^i g^j$'ye $i$ derecesini, $x^i g^j \otimes x^k g^l$'ye $i + k$ derecesini verin. Çarpım derecelere saygı gösterir ve $\Delta(g)$ ile $\Delta(x)$'in dereceleri 0 ve 1'dir. Demek ki $\Delta$, derecesi $i$ olan bir elemanı derecesi $i$ olan bir elemana gönderir. $u$ grup benzeri olsun ve $N$, $u$'da geçen en büyük derece olsun. O zaman $\Delta(u)$'da yalnızca en çok $N$ olan dereceler bulunur. Ama $u \otimes u$'nun, derecesi $2N$ olan ve 0 olmayan bir parçası vardır: $u$'nun $N$ dereceli parçasının tensör karesi. Demek ki $2N \le N$ ve $N = 0$'dır. Buna göre $u$, $g$'nin kuvvetlerinin gerdiği uzaydadır. Bu uzay $K[\mathbb{Z}/n]$ kocebiridir ve @prop:hpfm-grouplike gereğince grup benzeri elemanları $g$'nin kuvvetleridir.
:::

::: solution exr:hpfm-frobenius-unique
$\Delta(a) = a \Delta(1)$ olduğundan $c = \Delta(1)$'i bulmak yeterlidir. $e_1, \dots, e_n$, $A$'nın bir tabanı olsun ve $c = \sum_i e_i \otimes w_i$ yazın. $\Delta(a) = c a$'dan ve kobirim yasasından bütün $a$'lar için $a = \sum_i e_i \tau(w_i a)$ elde ederiz. Demek ki $\tau(w_i a)$, $a$'daki $e_i$'nin katsayısıdır. $(x, y) \mapsto \tau(xy)$ formu dejenere değildir, dolayısıyla bu, her $w_i$'yi belirler.
:::

::: solution exr:hpfm-sub-bialgebra
Kocebir yasaları $B$ üzerinde geçerlidir ve $1 \in B$'dir, dolayısıyla $B$ bir bicebirdir. $B$'nin $\beta$ dönüşümü, $H$'nin $\beta$ dönüşümünün $B \otimes B$'ye kısıtlanışıdır. Bu dönüşüm @thm:hpfm-shear gereğince birebirdir ve $B \otimes B$ sonlu boyutludur, dolayısıyla birebir örtendir. Teorem gereğince $B$'nin bir $S_B$ antipodu vardır. $\operatorname{Hom}(B, H)$ monoidinde hem $S_B$ hem $S$'nin kısıtlanışı, içerme dönüşümünün tersidir; dolayısıyla eşittirler ve $S(B) \subseteq B$ olur.

$H = K[G]$ için $M$, $G$'nin sonlu bir alt monoidi ve $B = K[M]$ olsun. Sonuç, $M$'nin bir alt grup olduğunu söyler.
:::

::: hint exr:hpfm-commutative-pictures
$\operatorname{Hom}(H, H)$'nin $S * (S \circ S)$ elemanını çizin: bir koçarpım, soldaki ipte bir kutu, sağdaki ipte iki kutu ve bir çarpım. Önce $\mu \circ (S \otimes S) = S \circ \mu$ olduğunu gösterin. Bu, @thm:hpfm-antipode içindeki madde 2'dir; orada resimlerde bir çaprazlama vardır ve $\mu \circ \sigma = \mu$ onu kaldırır. Şimdi her ipten birer $S$ kutusunu çarpımın içinden aşağı çekin. Onun üstünde antipot aksiyomu kalır. Dual sonuç için her resmi baş aşağı çevirin.
:::
