---
title: Alıştırmalar
source: content/A6-modules/13-central-simple-algebras/exercises.md
source_hash: "3f287994"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:csa-arith {level=1}
$(2, -3)_{\mathbb{Q}}$ içinde çalışın.

1. $(1 + i)(j + ij)$ ve $(j + ij)(1 + i)$ çarpımlarını hesaplayın.
2. $N(1 + i)$, $N(j + ij)$ ve iki çarpımın normlarını hesaplayın, $N(xy) = N(x)N(y)$ eşitliğini kontrol edin.
3. $1 + j$ elemanının tersini bulun.
:::

::: exercise exr:csa-square-minus-one {level=1}
1. $x^2 = -1$ olan bütün $x \in \mathbb{H}$ elemanlarını bulun.
2. $t^2 + 1$ polinomunun bir cisimde en çok iki kökü vardır. 1. madde bununla neden çelişmez?
:::

::: exercise exr:csa-which-division {level=1}
$(-1, 2)_{\mathbb{Q}}$, $(-1, -3)_{\mathbb{Q}}$ ve $(3, -3)_{\mathbb{Q}}$ cebirlerinden hangilerinin bölme halkası olduğuna karar verin. Bölme halkası olmayan her biri için normu $0$ olan sıfırdan farklı bir eleman verin.
:::

::: exercise exr:csa-compose-rotations {level=2}
@prop:csa-rotations içindeki gibi, $r_1$, $i$ etrafında $\pi/2$ kadar dönme, $r_2$ de $j$ etrafında $\pi/2$ kadar dönme olsun. İki kuaterniyonun çarpımıyla $r_2 \circ r_1$ dönmesinin eksenini ve açısını bulun. Cevabı $r_1$ ve $r_2$ dönmelerinin $3 \times 3$ matrisleriyle kontrol edin.
:::

::: exercise exr:csa-iso-rules {level=2}
$a, b, c \in k$ sıfırdan farklı olsun ve $k$ içinde $1 + 1 \neq 0$ olsun. Aşağıdaki izomorfizmaları @lem:csa-quaternion-maps ile gösterin.

1. $(a, b)_k \cong (b, a)_k$.
2. $(a, b)_k \cong (a, -ab)_k$.
3. $(a, b)_k \cong (ac^2, b)_k$.
4. $a \neq 1$ için $(a, 1 - a)_k \cong M_2(k)$.
:::

::: exercise exr:csa-det-norm {level=2}
$\varphi : (-1, -1)_{\mathbb{F}_p} \to M_2(\mathbb{F}_p)$, @eq:csa-fp-matrices ile verilen izomorfizma olsun.

1. Her $x$ için $\det \varphi(x) = N(x)$ olduğunu gösterin.
2. $(-1, -1)_{\mathbb{F}_3}$ cebirinde normu $0$ olan tam olarak $33$ eleman bulunduğunu sonuç olarak çıkarın.
:::

::: exercise exr:csa-real-quaternions {level=2}
$a, b \in \mathbb{R}$ sıfırdan farklı olsun. $a < 0$ ve $b < 0$ iken $(a, b)_{\mathbb{R}} \cong \mathbb{H}$ olduğunu, diğer durumlarda $(a, b)_{\mathbb{R}} \cong M_2(\mathbb{R})$ olduğunu gösterin.
:::

::: exercise exr:csa-conjugate-fields {level=2}
$M_2(\mathbb{Q})$ içinde
$$ A = \begin{bmatrix} 0 & 2 \\ 1 & 0 \end{bmatrix}, \qquad B = \begin{bmatrix} 1 & 1 \\ 1 & -1 \end{bmatrix} $$
olsun. İkisinin de karesi $2$'dir, bu yüzden $\sqrt 2 \mapsto A$ ve $\sqrt 2 \mapsto B$ iki $\mathbb{Q}(\sqrt 2) \to M_2(\mathbb{Q})$ dönüşümü verir. @thm:csa-skolem-noether teoreminin vaat ettiği gibi, $UAU^{-1} = B$ olan tersinir bir $U$ bulun. (İpucu: $\mathbb{Q}^2$ uzayının $e_1, Ae_1$ ve $e_1, Be_1$ tabanlarını karşılaştırın.)
:::

::: exercise exr:csa-no-embedding {level=2}
1. $B \subseteq M_4(k)$, $X \in M_2(k)$ olmak üzere $\begin{bmatrix} X & 0 \\ 0 & X \end{bmatrix}$ matrislerinin kümesi olsun. $C_{M_4(k)}(B)$ cebirini bulun ve @thm:csa-double-centralizer teoremini kontrol edin.
2. $M_2(k)$ cebirinin $M_3(k)$ cebirinin bir alt cebirine izomorf olmadığını gösterin.
3. $\mathbb{H}$ cebirinin $M_2(\mathbb{R})$ cebirinin bir alt cebirine izomorf olmadığını, $M_4(\mathbb{R})$ cebirinin bir alt cebirine ise izomorf olduğunu gösterin.
:::

::: exercise exr:csa-simple-needed {level=2}
1. $f, g : k \times k \to M_2(k)$, $f(x, y) = \operatorname{diag}(x, y)$ ve $g(x, y) = x \cdot 1$ olsun. İkisinin de cebir homomorfizması olduğunu ve hiçbir $u$ tersinir elemanının $g = ufu^{-1}$ vermediğini gösterin. @thm:csa-skolem-noether teoreminin hangi varsayımı sağlanmaz?
2. $M_3(k)$ içinde $B = \{ \operatorname{diag}(x, x, y) \}$ olsun. $C_{M_3(k)}(B)$ cebirini bulun ve @thm:csa-double-centralizer teoremindeki boyut formülünün sağlanmadığını gösterin.
:::

::: exercise exr:csa-quadratic-subfields {level=2}
1. $c \in \mathbb{Q}$ kare olmayan bir sayı olsun. $\mathbb{Q}(\sqrt c)$ cisminin, $C(K) = K$ olan bir $K \subseteq M_2(\mathbb{Q})$ alt cismine izomorf olduğunu gösterin. $M_2(\mathbb{Q})$ cebirinin birbirine izomorf olmayan, derecesi $2$ olan alt cisimleri olduğunu sonuç olarak çıkarın.
2. $\mathbb{Q}(\sqrt c)$ cisminin $(-1, -1)_{\mathbb{Q}}$ cebirinin bir alt cismine izomorf olmasının ancak $c < 0$ ise mümkün olduğunu gösterin ve $c = -1, -2, -3$ için bu tür alt cisimler bulun.
:::

::: exercise exr:csa-count-zeros {level=3}
$p$, tek sayı olan bir asal olsun. $x^2 + y^2 + 1 = 0$ denkleminin $\mathbb{F}_p^2$ içinde $p \equiv 1 \pmod 4$ ise $p - 1$, $p \equiv 3 \pmod 4$ ise $p + 1$ çözümü olduğunu gösterin. (İpucu: birinci durumda $-1 = s^2$ olur ve $x^2 + y^2 = (x + sy)(x - sy)$ yazılır. İkinci durumda bir çözüm alın ve ondan geçen doğruları çizin.)
:::

::: exercise exr:csa-degree-two {level=3}
$k$ içinde $1 + 1 \neq 0$ olsun ve $A$, $k$ üzerinde boyutu $4$ olan bir merkezî basit cebir olsun. Bazı $a, b$ için $A \cong (a, b)_k$ olduğunu gösterin. (İpucu: $A$ bir bölme halkasıysa $x \notin k$ alın, minimal polinomunda tam kareye tamamlayarak $i^2 = a$ olan bir $i$ elde edin ve $i \mapsto -i$ dönüşümüne @thm:csa-skolem-noether teoremini uygulayın.)
:::

::: exercise exr:csa-tensor-quaternions {level=3}
$A = (a, b)_k$ cebirinin tabanı $1, i, j, ij$ olsun; $A' = (a, b')_k$ cebirinin tabanı da $1, i', j', i'j'$ olsun.

1. $i \otimes 1$ ve $j \otimes j'$ elemanlarının $A \otimes A'$ içinde $B \cong (a, bb')_k$ alt cebirini ürettiğini gösterin.
2. $1 \otimes j'$ ve $i \otimes i'$ elemanlarının, $B$ ile değişmeli olan bir $B' \cong M_2(k)$ alt cebirini ürettiğini gösterin.
3. $A \otimes A' \cong (a, bb')_k \otimes M_2(k)$ olduğunu, dolayısıyla $\operatorname{Br}(k)$ içinde $[(a, b)_k][(a, b')_k] = [(a, bb')_k]$ olduğunu sonuç olarak çıkarın.
:::

::: exercise exr:csa-brauer1929 {level=4 source=brauer1929}
Bu, Brauer'in 1929 tarihli makalesindeki bir sonuçtur. $D$, $k$ üzerinde derecesi $n$ olan bir merkezî bölme cebiri olsun ve $K \supseteq k$, $[K : k] = m$ sonlu olan ve $D$'yi parçalayan bir cisim olsun.

1. $D \otimes K \cong M_n(K)$ izomorfizması $V = K^n$ uzayını bir sol $D$-modül yapar. $V$'nin serbest bir $D$-modül olduğunu gösterin ve $n$'nin $m$'yi böldüğünü sonuç olarak çıkarın.
2. $m = n$ olsun. Sol $D$-modüller olarak $V \cong D$ olduğunu gösterin. $K$'nın $V$ üzerindeki etkisini ve $\operatorname{End}_D(D) \cong D^{\mathrm{op}}$ izomorfizmasını kullanarak $K$'nın $D$'nin bir maksimal alt cismine izomorf olduğunu gösterin.
:::

::: exercise exr:csa-cartan-brauer-hua {level=4}
$D$ bir bölme halkası olsun ve $K \subseteq D$, $D$'nin her $u$ tersinir elemanı için $uKu^{-1} \subseteq K$ olan bir bölme alt halkası olsun.

1. $a \in K$ ve $b \notin K$ olsun. $a_1 = bab^{-1}$ ve $a_2 = (1 + b)a(1 + b)^{-1}$ alın. $a - a_2 = (a_2 - a_1)b$ olduğunu gösterin ve $ab = ba$ sonucunu çıkarın.
2. $K = D$ olduğunu ya da $K$'nın $D$'nin merkezinde kaldığını sonuç olarak çıkarın.
3. $\mathbb{H}$ içinde bu özelliğe sahip bölme alt halkalarını bulun.
:::

::: exercise exr:csa-compute-split {level=2 compute=true}
$p < 50$ koşulunu sağlayan, tek sayı olan her asal için, $x^2 + y^2 + 1$ polinomunun $\mathbb{F}_p^2$ içindeki sıfırlarından en küçük $x$ değerine sahip olanı, bu $x$ için de en küçük $y$ değerine sahip olanı bulun. @eq:csa-fp-matrices içindeki $J$ matrisini yazın ve `examples/A6/quaternion` içindeki `Split` gibi bir programla $i \mapsto I$, $j \mapsto J$ dönüşümünün çarpımsal olduğunu kontrol edin. Hangi $p$ için $x = 0$ olur ve neden?
:::

::: exercise exr:csa-lean {level=2 lean=true}
Mathlib içinde `littleWedderburn` örneği, sonlu bir bölme halkasını bir cisim yapar. Sonlu bir bölme halkasının herhangi iki elemanının birbiriyle değişmeli olduğunu gösterin.

```lean
example (D : Type*) [DivisionRing D] [Finite D] (a b : D) : a * b = b * a := by
  sorry
```
:::
