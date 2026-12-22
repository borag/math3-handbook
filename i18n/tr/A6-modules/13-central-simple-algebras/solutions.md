---
title: Çözümler
source: content/A6-modules/13-central-simple-algebras/solutions.md
source_hash: "605daaca"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:csa-quaternions
1. $(i + j)^2 = i^2 + ij + ji + j^2 = 2 + 3 = 5$, çünkü $ji = -ij$. @eq:csa-norm eşitliğinden $N(1 + i + j) = 1 - 2 - 3 = -4$ bulunur.
2. $N(2 + ij) = 4 + 1 = 5$, bu yüzden $(2 + ij)^{-1} = \frac{1}{5}(2 - ij)$.
3. Hayır. Norm $x_0^2 + x_1^2 - x_2^2 - x_3^2$ ifadesidir ve $N(1 + j) = 0$. Bu yüzden @prop:csa-quaternion-simple gereğince $(-1, 1)_{\mathbb{Q}} \cong M_2(\mathbb{Q})$.
:::

::: answer chk:csa-central-simple
1. Hayır. Merkezi $k$'dir, ama kesin üst üçgen matrisler bir ideal oluşturur, bu yüzden cebir basit değildir.
2. Boyut $4 \cdot 4 = 16$'dır. @thm:csa-tensor gereğince merkezî basit bir cebirdir.
3. $\mathbb{C} \otimes_{\mathbb{R}} \mathbb{H} \cong \mathbb{H} \otimes_{\mathbb{R}} \mathbb{C}$ ve @thm:csa-tensor, $A = \mathbb{H}$ ve basit cebir $B = \mathbb{C}$ için bunun basit olduğunu verir.
:::

::: answer chk:csa-skolem-noether
1. $u = 1 + ij$. Burada $ui = i + (ij)i = i + j$ ve $ju = j + j(ij) = j + i$, yani $ui = ju$ ve $uiu^{-1} = j$. Bu, $ij$ etrafında $\pi/2$ kadar dönmedir.
2. Hayır. Çarpımların sırasını ters çevirir: $(E_{12}E_{21})^{\mathsf{T}} = E_{11}$, ama $E_{12}^{\mathsf{T}}E_{21}^{\mathsf{T}} = E_{21}E_{12} = E_{22}$. Bu, $M_2(k) \to M_2(k)^{\mathrm{op}}$ izomorfizmasıdır.
3. $j = \cos(\pi/2) + \sin(\pi/2)\, j$, bu yüzden $c_j$, $j$ etrafında $\pi$ kadar dönmedir. Bu dönme $i \mapsto -i$, $j \mapsto j$ ve $ij \mapsto -ij$ biçiminde etki eder.
:::

::: answer chk:csa-centralizer
1. $E_{11}$, $E_{22}$ ve $E_{33}$ ile değişmeli olan bir matris köşegendir, bu yüzden merkezleyen cebirin kendisidir. Bu $\mathbb{Q}^3$'tür ve basit değildir. Burada $3 \cdot 3 = 9$ sağlanır, ama teorem uygulanmaz.
2. @prop:csa-maximal-subfield gereğince derece $3$'tür.
3. @prop:csa-quaternion-simple ispatına göre, $a = b = -1$ için $jx - xj = -2x_1\, ij + 2x_3\, i$. Yani $C_{\mathbb{H}}(j) = \mathbb{R} + \mathbb{R}j$.
:::

::: answer chk:csa-brauer
1. $[\mathbb{H}]^3 = [\mathbb{H}]$. Cebir, boyutu $64$ olan $M_4(\mathbb{R}) \otimes \mathbb{H} \cong M_4(\mathbb{H})$'dır.
2. $\mathbb{C}$'nin merkezi $\mathbb{C}$'dir, bu yüzden $\mathbb{C}$, $\mathbb{R}$ üzerinde merkezî basit değildir.
3. Hayır. İkisinin de boyutu $16$'dır, ama $M_2(\mathbb{H})$'nin bölme cebiri $\mathbb{H}$, $M_4(\mathbb{R})$'nin bölme cebiri $\mathbb{R}$'dir ve bunlar @thm:artw-wedderburn gereğince tek türlü belirlidir.
:::

::: answer chk:csa-little-wedderburn
1. $\Phi_4(t) = t^2 + 1$, çünkü kökleri $\pm\mathrm{i}$'dir. Yani $\Phi_4(3) = 10$.
2. Burada $q = 3$ ve $n = 4$, bu yüzden her $d_i = 2$ ve denklem $80 = 2 + 10m$ olur. Ama $78$, $10$'un katı değildir.
3. $x = 0$, $y = 1$: $\mathbb{F}_5$'te $0 - 2 = -2 = 3$.
:::

::: answer chk:csa-splitting
1. $\mathbb{Q}(\sqrt{-1})$. Bu, derecesi $2$ olan $\mathbb{Q} + \mathbb{Q}i$ alt cismidir, bu yüzden @prop:csa-subfield-splits gereğince $(-1, -1)_{\mathbb{Q}}$'yu parçalar.
2. Evet. $(2, 3)_{\mathbb{Q}} \otimes \mathbb{R} \cong (2, 3)_{\mathbb{R}}$ ve orada $(\sqrt 2 + i)(\sqrt 2 - i) = 2 - 2 = 0$, bu yüzden cebir $M_2(\mathbb{R})$'dir.
3. $1 + I + J + IJ = \begin{bmatrix} 1 + \mathrm{i} & 1 + \mathrm{i} \\ -1 + \mathrm{i} & 1 - \mathrm{i} \end{bmatrix}$.
:::

## Alıştırmalar

::: solution exr:csa-arith
1. $a = 2$ ve $b = -3$ ile: $(1 + i)(j + ij) = j + ij + ij + i(ij) = j + 2ij + 2j = 3j + 2ij$. Ayrıca $(j + ij)(1 + i) = j + ji + ij + (ij)i = j - ij + ij - 2j = -j$.
2. $N(1 + i) = 1 - 2 = -1$ ve $N(j + ij) = 3 - 6 = -3$, çarpımları $3$'tür. Ayrıca $N(3j + 2ij) = 27 - 24 = 3$ ve $N(-j) = 3$.
3. $N(1 + j) = 1 + 3 = 4$, bu yüzden $(1 + j)^{-1} = \frac{1}{4}(1 - j)$. Kontrol: $(1 + j)(1 - j) = 1 - j^2 = 4$.
:::

::: solution exr:csa-square-minus-one
1. $x = x_0 + v$ yazın, $v$ saf olsun. O zaman $x^2 = x_0^2 - N(v) + 2x_0v$. Yani $x^2 = -1$ eşitliği $x_0v = 0$ ve $x_0^2 - N(v) = -1$ koşullarını gerektirir. $v = 0$ ise $x_0^2 = -1$ olur ve bu imkânsızdır. Demek ki $x_0 = 0$ ve $N(v) = 1$: kökler uzunluğu $1$ olan saf kuaterniyonlardır, yani bütün bir küre.
2. Köklerin sayısına ilişkin sınır $t^2 + 1 = (t - x)(t + x)$ eşitliğini kullanır ve bunun için $x$'in $t$ ile değişmeli olması gerekir. $\mathbb{H}$'de iki polinomun çarpımının bir elemandaki değeri, değerlerinin çarpımı olmak zorunda değildir.
:::

::: solution exr:csa-which-division
@prop:csa-quaternion-norm ve @eq:csa-norm ile. $(-1, 2)_{\mathbb{Q}}$ için $N = x_0^2 + x_1^2 - 2x_2^2 - 2x_3^2$ ve $N(1 + i + j) = 0$, bu yüzden bölme halkası değildir. $(-1, -3)_{\mathbb{Q}}$ için $N = x_0^2 + x_1^2 + 3x_2^2 + 3x_3^2 > 0$ ($x \neq 0$ için), bu yüzden bölme halkasıdır. $(3, -3)_{\mathbb{Q}}$ için $N = x_0^2 - 3x_1^2 + 3x_2^2 - 9x_3^2$ ve $N(i + j) = 0$.
:::

::: solution exr:csa-compose-rotations
@prop:csa-rotations gereğince $r_1 = c_{u_1}$ ve $r_2 = c_{u_2}$, burada $u_1 = \frac{1}{\sqrt 2}(1 + i)$ ve $u_2 = \frac{1}{\sqrt 2}(1 + j)$. O zaman $r_2 \circ r_1 = c_{u_2u_1}$ ve
$$ u_2u_1 = \tfrac{1}{2}(1 + i + j + ji) = \tfrac{1}{2}(1 + i + j - ij) . $$
Yani $\cos(\theta/2) = \frac{1}{2}$, $\theta = 2\pi/3$ ve eksen $\frac{1}{\sqrt 3}(i + j - ij)$'dir. Kontrol: $r_1$, $i, j, ij$ elemanlarını $i, ij, -j$ elemanlarına, $r_2$ ise bunları $-ij, j, i$ elemanlarına gönderir. Böylece $r_2 r_1$, $i \mapsto -ij$, $j \mapsto i$ ve $ij \mapsto -j$ biçiminde etki eder. $i + j - ij$ sabit kalır ve izi $0 = 1 + 2\cos\theta$'dır.
:::

::: solution exr:csa-iso-rules
Her durumda $(a, b)_k$'nin $u$, $w$ gibi iki elemanı diğer cebirin kurallarını sağlar, bu yüzden @lem:csa-quaternion-maps, $(a, b)_k$ içine bir homomorfizma verir. Tanım kümesi basit olduğundan (@prop:csa-quaternion-simple) bu homomorfizma birebirdir ve iki tarafın boyutu da $4$'tür.

1. $u = j$, $w = i$: $u^2 = b$, $w^2 = a$, $wu = -uw$.
2. $u = i$, $w = ij$: $w^2 = -ab$ ve $i(ij) = aj = -(ij)i$.
3. $u = ci$, $w = j$: $u^2 = ac^2$.
4. $N(1 + i + j) = 1 - a - (1 - a) = 0$, bu yüzden @prop:csa-quaternion-simple gereğince $(a, 1 - a)_k \cong M_2(k)$.
:::

::: solution exr:csa-det-norm
1. @eq:csa-fp-matrices içindeki $I$, $J$, $IJ$ ile $\varphi(x)$ şudur:
$$ \begin{bmatrix} x_0 + (x_2x - x_3y) & -x_1 + (x_2y + x_3x) \\ x_1 + (x_2y + x_3x) & x_0 - (x_2x - x_3y) \end{bmatrix} . $$
Determinantı $x_0^2 + x_1^2 - (x_2x - x_3y)^2 - (x_2y + x_3x)^2 = x_0^2 + x_1^2 - (x_2^2 + x_3^2)(x^2 + y^2)$'dir. $x^2 + y^2 = -1$ olduğundan bu, $N(x)$'e eşittir.
2. Demek ki normu $0$ olan elemanlar tekil matrislere karşılık gelir. $M_2(\mathbb{F}_3)$'te $81$ matris vardır ve $|\mathrm{GL}_2(\mathbb{F}_3)| = (9 - 1)(9 - 3) = 48$. Yani $0$ dahil, $81 - 48 = 33$ elemanın normu $0$'dır.
:::

::: solution exr:csa-real-quaternions
$a > 0$ ise $a = c^2$ ve @exr:csa-iso-rules ile @ex:csa-one-b gereğince $(a, b)_{\mathbb{R}} \cong (1, b)_{\mathbb{R}} \cong M_2(\mathbb{R})$. $b > 0$ ise önce $a$ ile $b$'nin yerini değiştirin. $a, b < 0$ ise $u = i/\sqrt{-a}$ ve $w = j/\sqrt{-b}$ için $u^2 = w^2 = -1$ ve $wu = -uw$ olur. Yani $(-1, -1)_{\mathbb{R}} \cong (a, b)_{\mathbb{R}}$ ve bu cebir $\mathbb{H}$'dir.
:::

::: solution exr:csa-conjugate-fields
$U$ matrisi $e_1 \mapsto e_1$ ve $Ae_1 = e_2 \mapsto Be_1 = e_1 + e_2$ biçiminde etki etmelidir. Yani $U = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$. Kontrol: $UA = \begin{bmatrix} 1 & 2 \\ 1 & 0 \end{bmatrix} = BU$. Nedeni: $r = 0, 1$ için $UA^re_1 = B^rUe_1$ ve $e_1, Ae_1$ bir tabandır.
:::

::: solution exr:csa-no-embedding
1. $\begin{bmatrix} P & Q \\ R & S \end{bmatrix}$ blok matrisi, her $X$ için $\operatorname{diag}(X, X)$ ile ancak ve ancak $P, Q, R, S$ her $X$ ile değişmeliyse, yani skaler ise değişmelidir. Bu yüzden $C(B) = \{ \begin{bmatrix} pI & qI \\ rI & sI \end{bmatrix} \} \cong M_2(k)$ ve $4 \cdot 4 = 16$. Teoremin 3. maddesi gereğince $M_4(k) \cong M_2(k) \otimes M_2(k)$.
2. $M_2(k)$ boyutu $4$ olan basit bir cebirdir. @thm:csa-double-centralizer gereğince $4$, $9$'u bölmek zorunda kalırdı.
3. $M_2(\mathbb{R})$'de merkezleyenin boyutu $1$ olurdu, yani $\mathbb{R}$ olurdu ve 2. madde $\mathbb{H} = C(\mathbb{R}) = M_2(\mathbb{R})$ verirdi. Bu yanlıştır, çünkü $\mathbb{H}$ bir bölme halkasıdır. $M_4(\mathbb{R}) = \operatorname{End}_{\mathbb{R}}(\mathbb{H})$'de $x \mapsto px$ dönüşümleri $\mathbb{H}$'nin bir kopyasını oluşturur.
:::

::: solution exr:csa-simple-needed
1. İki dönüşüm de toplamları, çarpımları ve $1$'i korur. $g = ufu^{-1}$ ise $1 = g(1, 0) = uE_{11}u^{-1}$ olur, ama sağ tarafın ranki $1$'dir. $k \times k$ cebiri basit değildir.
2. Bir matris, her $\operatorname{diag}(x, x, y)$ ile ancak ve ancak $E_{33}$ ile değişmeliyse, yani boyutları $2$ ve $1$ olan bloklardan oluşan bir blok köşegen matrisse değişmelidir. Yani $C(B) \cong M_2(k) \times k$ ve boyutu $5$'tir, $2 \cdot 5 = 10 \neq 9$.
:::

::: solution exr:csa-quadratic-subfields
1. $C_c = \begin{bmatrix} 0 & c \\ 1 & 0 \end{bmatrix}$ için $C_c^2 = c$, bu yüzden $K = \mathbb{Q} + \mathbb{Q}C_c \cong \mathbb{Q}(\sqrt c)$. Derecesi $2$'dir, bu yüzden @prop:csa-maximal-subfield gereğince $C(K) = K$. $\mathbb{Q}(\sqrt 2)$ ve $\mathbb{Q}(\sqrt 3)$ izomorf değildir, çünkü $3$, $\mathbb{Q}(\sqrt 2)$'de bir kare değildir.
2. $\sqrt c$'nin görüntüsü, $x^2 = c$ ve $x \notin \mathbb{Q}$ olan bir $x$'tir. @exr:csa-square-minus-one alıştırmasındaki gibi $x$ saftır ve $c = x^2 = -N(x) < 0$. $c = -1, -2, -3$ için $x = i$, $i + j$ ve $i + j + ij$ alın.
:::

::: solution exr:csa-count-zeros
$p \equiv 1 \pmod 4$ olsun, yani bir $s$ için $-1 = s^2$. $(x, y) \mapsto (u, v) = (x + sy, x - sy)$ dönüşümü $\mathbb{F}_p^2$'nin birebir örten bir dönüşümüdür, çünkü $2s \neq 0$. Denklem $uv = -1$ olur ve $(u, -u^{-1})$ biçiminde $p - 1$ çözümü vardır.

$p \equiv 3 \pmod 4$ olsun. O zaman $-1$ bir kare değildir. @sec:csa-little-wedderburn kısmında gösterildiği gibi var olan bir $(x_0, y_0)$ çözümü alın; $x_0^2 = -1$ çözümsüz olduğundan $y_0 \neq 0$. $(x_0 + \lambda, y_0 + t\lambda)$ doğrusu eğriyi $\lambda\bigl((1 + t^2)\lambda + 2(x_0 + ty_0)\bigr) = 0$ olduğunda keser. $1 + t^2 \neq 0$ olduğundan $p$ eğimin her biri bir nokta daha verir; bu nokta yalnızca $x_0 + ty_0 = 0$ olan tek teğet eğim için yine $(x_0, y_0)$'dır. $x = x_0$ doğrusu $(x_0, -y_0)$ noktasını ekler. Diğer her nokta bu doğrulardan tam birinin üzerindedir, bu yüzden $1 + (p - 1) + 1 = p + 1$ nokta vardır.
:::

::: solution exr:csa-degree-two
$A$ bir bölme halkası değilse, @eq:csa-dim-mnd ve @ex:csa-one-b gereğince $A \cong M_2(k) \cong (1, 1)_k$. $A$ bir bölme halkası olsun ve $x \notin k$ alın. O zaman $k[x]$ bir cisimdir ve @prop:csa-maximal-subfield gereğince derecesi $2$'dir. Minimal polinomu $t^2 + \beta t + \gamma$ ise $i = x + \beta/2$ için $i^2 = a = \beta^2/4 - \gamma \in k$.

$i \mapsto -i$ dönüşümü $K = k(i)$'nin bir otomorfizmasıdır. @thm:csa-skolem-noether gereğince $jij^{-1} = -i$ olan bir tersinir $j$ vardır. O zaman $j^2$, $i$ ile değişmelidir, bu yüzden $j^2 \in C(K) = K$ olur; $j^2 = \alpha + \beta' i$ yazın. Ayrıca $j^2$, $j$ ile de değişmelidir, oysa $j(\alpha + \beta' i)j^{-1} = \alpha - \beta' i$. Yani $\beta' = 0$ ve $b = j^2 \in k$ sıfırdan farklıdır. Şimdi @lem:csa-quaternion-maps, $(a, b)_k \to A$ dönüşümünü verir. $(a, b)_k$ basit olduğundan dönüşüm birebirdir ve iki tarafın boyutu da $4$'tür.
:::

::: solution exr:csa-tensor-quaternions
1. $(i \otimes 1)^2 = a$, $(j \otimes j')^2 = bb'$ ve $(j \otimes j')(i \otimes 1) = ji \otimes j' = -(i \otimes 1)(j \otimes j')$. Yani @lem:csa-quaternion-maps, $(a, bb')_k \to A \otimes A'$ dönüşümünü verir; tanım kümesi basit olduğundan dönüşüm birebirdir.
2. $(1 \otimes j')^2 = b'$ ve $(i \otimes i')^2 = a^2$ ve bunlar ters değişmelidir. Yani @exr:csa-iso-rules ve @ex:csa-one-b gereğince $B' \cong (b', a^2)_k \cong (b', 1)_k \cong M_2(k)$. İki üreteç de $i \otimes 1$ ile değişmelidir. $j \otimes j'$ ile: $(1 \otimes j')(j \otimes j') = j \otimes b' = (j \otimes j')(1 \otimes j')$ ve $(i \otimes i')(j \otimes j') = ij \otimes i'j' = ji \otimes j'i' = (j \otimes j')(i \otimes i')$.
3. $A \otimes A'$ boyutu $16$ olan merkezî basit bir cebirdir. @thm:csa-double-centralizer gereğince $C(B)$'nin boyutu $4$'tür. $C(B)$, boyutu $4$ olan $B'$'yi içerir, bu yüzden $C(B) = B'$. Teoremin 3. maddesi $A \otimes A' \cong B \otimes B'$ verir.
:::

::: solution exr:csa-brauer1929
1. Bir bölme halkası üzerindeki her modül, bir vektör uzayı gibi serbesttir. Burada $\dim_k V = nm$ ve $\dim_k D = n^2$, bu yüzden $nm = rn^2$ ile $V \cong D^r$. Yani $n \mid m$.
2. Şimdi $r = 1$, yani $V \cong D$. $D$'nin $V$ üzerindeki etkisi $K$-doğrusaldır, bu yüzden $c \in K$, $V$ üzerinde $D$-doğrusal bir dönüşümle etki eder ve $c \mapsto (v \mapsto cv)$, $K \to \operatorname{End}_D(V) \cong \operatorname{End}_D(D) \cong D^{\mathrm{op}}$ birebir homomorfizmasıdır. Görüntüsü değişmeli bir alt halkadır, bu yüzden $D$'nin bir alt cismidir. Derecesi $n$'dir, bu yüzden @prop:csa-maximal-subfield gereğince maksimaldir.
:::

::: solution exr:csa-cartan-brauer-hua
1. $a_1$ ve $a_2$ elemanları $K$'dadır. $(1 + b)a = a_2(1 + b)$ ve $ba = a_1b$ eşitliklerinden $a + a_1b = a_2 + a_2b$ elde ederiz, yani $a - a_2 = (a_2 - a_1)b$. $a_2 \neq a_1$ ise $b = (a_2 - a_1)^{-1}(a - a_2) \in K$ olur ve bu yanlıştır. Yani $a_1 = a_2$ ve o zaman $a = a_2 = a_1 = bab^{-1}$.
2. $K \neq D$ olsun, $c \notin K$ alın ve $a, b \in K$ olsun. O zaman $c \notin K$ ve $c + b \notin K$, bu yüzden 1. madde gereğince $a$ ikisiyle de değişmelidir, dolayısıyla $b$ ile de değişmelidir. $D$'nin her elemanı ya $K$'dadır ya da dışındadır, bu yüzden $a$ merkezîdir.
3. Madde 2 gereğince bunlar $\mathbb{H}$ ve merkez $\mathbb{R}$'nin $\mathbb{Q}$ ve $\mathbb{R}$ gibi alt cisimleridir. Örneğin $\mathbb{R} + \mathbb{R}w$ kararlı değildir, çünkü bir dönme $w$'yi doğrusunun dışına taşır.
:::

::: solution exr:csa-compute-split
`Split` programı, $I = \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$ ve $J = \begin{bmatrix} x & y \\ y & -x \end{bmatrix}$ ile şunu verir:

| $p$ | $3$ | $5$ | $7$ | $11$ | $13$ | $17$ | $19$ | $23$ | $29$ | $31$ | $37$ | $41$ | $43$ | $47$ |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| $x$ | $1$ | $0$ | $2$ | $1$ | $0$ | $0$ | $1$ | $2$ | $0$ | $4$ | $0$ | $0$ | $1$ | $2$ |
| $y$ | $1$ | $2$ | $3$ | $3$ | $5$ | $4$ | $6$ | $8$ | $12$ | $13$ | $6$ | $9$ | $16$ | $18$ |

Kontrol her $p$ için başarılı olur. $x = 0$ değeri ancak ve ancak $p \equiv 1 \pmod 4$ ise ortaya çıkar: o zaman $y^2 = -1$ çözümlüdür, $p \equiv 3 \pmod 4$ için ise $-1$ bir kare değildir.
:::

::: solution exr:csa-lean
`littleWedderburn` örneği `D`'yi bir cisim yapar ve `mul_comm` uygulanır.

```lean
example (D : Type*) [DivisionRing D] [Finite D] (a b : D) : a * b = b * a :=
  mul_comm a b
```
:::
