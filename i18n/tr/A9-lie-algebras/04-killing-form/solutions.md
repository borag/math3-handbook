---
title: "Çözümler"
source: content/A9-lie-algebras/04-killing-form/solutions.md
source_hash: "7f6fb511"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:kill-opening
1. $\operatorname{ad} e$ için $f \mapsto h$, $h \mapsto -2e$ ve $e \mapsto 0$'dır. Demek ki $(\operatorname{ad} e)^2$, $f$'yi $-2e$'ye, $e$ ve $h$'yi $0$'a gönderir. Sıfırdan farklı olan yalnız bir elemanı vardır: $e$ satırındaki ve $f$ sütunundaki $-2$. Köşegen $0$'dır.
2. $\kappa(e + f, e + f) = 2\kappa(e, f) = 8$ ve $\kappa(e - f, e - f) = -2\kappa(e, f) = -8$'dir.
3. $x$, $y$ tabanında $\operatorname{ad} x = \operatorname{diag}(0, 1)$'dir ve $\operatorname{ad} y$ için $x \mapsto -y$ ve $y \mapsto 0$'dır. Demek ki $\kappa(x, x) = 1$ ve $\kappa(x, y) = \kappa(y, y) = 0$'dır. Matris $\operatorname{diag}(1, 0)$'dır.
:::

::: answer chk:kill-trace-forms
1. $x_V$ ve $y_V$ dönüşümleri sayılardır, dolayısıyla birbirleriyle değişmelidirler ve $[x, y]_V = x_Vy_V - y_Vx_V = 0$'dır. Demek ki her $z \in [L, L]$ için $z_V = 0$'dır.
2. $z \in Z(L)$ için $\operatorname{ad} z = 0$'dır. Demek ki bütün $y$'ler için $\kappa(z, y) = 0$'dır.
3. Evet. $U \supseteq [L, L]$ ise $[L, U] \subseteq [L, L] \subseteq U$'dur. $\mathfrak{b}_2$'de $[L, L] = kE_{12}$'dir. Demek ki $E_{11}$ ve $E_{12}$'nin gerdiği uzay bir idealdir ve $\kappa(E_{11}, E_{11}) = 1$ olduğundan $\operatorname{rad} \kappa$ değildir.
:::

::: answer chk:kill-computing
1. $h^2 = E_{11} + E_{22}$'dir, dolayısıyla $\kappa(h, h) = 2n \cdot 2 = 4n$'dir.
2. $5$ modülünde $n \equiv 4$ için. Orada $\mathbb{F}_5$'te $2n + 2 = 0$'dır. Öteki $n$'ler için form $0$ değildir: $x = E_{11} - E_{n+1,n+1}$ için $\operatorname{tr}(x^2) = 2$'dir.
3. $x_1 = x$ ve $x_2 = y$ olsun. $c_{1a}^b$'lerden sıfırdan farklı olan yalnız biri vardır: $c_{12}^2 = 1$. Demek ki toplamın sıfırdan farklı yalnız bir terimi vardır, $c_{12}^2c_{12}^2 = 1$.
:::

::: answer chk:kill-solvability
1. $E = 2\mathbb{Q} = \mathbb{Q}$'dur ve $f$, herhangi bir sayı olabilen $f(2)$ rasyonel sayısıyla belirlenir. $f(2) = 1$ için $y = \operatorname{diag}(1, -1)$'dir.
2. Hayır, çünkü $\operatorname{tr}(E_{11}^2) = 1$'dir. Çelişki yoktur: $[L, L] = 0$'dır ve önerme yalnızca $x \in [L, L]$'den söz eder.
3. $h = E_{11} - E_{22} = [E_{12}, E_{21}]$ olsun. O zaman $h \in [L, L]$ ve $\kappa(h, h) = 4n \neq 0$'dır. @prop:kill-solvable-converse gereğince $\mathfrak{sl}_n$ çözülebilir değildir.
:::

::: answer chk:kill-semisimplicity
1. $\kappa(t, t) = 1 + 1 = 2$'dir. $u$ ve $v$'nin gerdiği uzay değişmeli bir idealdir, dolayısıyla @lem:kill-abelian-ideal gereğince $\operatorname{rad} \kappa$'nın içindedir. Rank $1$'dir ve $L$ yarı basit değildir.
2. $z \in Z(L)$ için $\operatorname{ad} z = 0$'dır, dolayısıyla $z \in \operatorname{rad} \kappa = 0$'dır.
3. Evet. Çekirdeği $Z(L) = 0$'dır.
:::

::: answer chk:kill-simple-ideals
1. $I$, $3$ boyutlu ideal olsun. @lem:kill-split gereğince $I$ yarı basittir. Basit ideallerinin her birinin boyutu en az $3$'tür, dolayısıyla $I$ basittir. Aynısı, boyutu yine $3$ olan $I^{\perp}$ için de geçerlidir. Demek ki $L$'nin iki basit ideali ve $2^2 = 4$ ideali vardır.
2. İdealler yalnızca $0$ ve $L$'dir. Ayrıca $L$ değişmeli değildir, çünkü öyle olsaydı $\operatorname{Rad} L = L \neq 0$ olurdu. Demek ki $L$ basittir.
3. $\varphi$'nin çekirdeği $0$ ya da $L$'dir. $0$ ise $L$, $K$'nin bir alt cebirine izomorftur, dolayısıyla çözülebilirdir. Ama $\operatorname{Rad} L = 0 \neq L$'dir. Demek ki çekirdek $L$'dir.
:::

::: answer chk:kill-derivations
1. $\operatorname{ad} h$'nin matrisi $\operatorname{diag}(2, 0, -2)$'dir. $D$ köşegen bir türetme olsun. @thm:kill-derivations-inner gereğince $D = \operatorname{ad} x$'tir ve $[x, h] = Dh$, $h$'nin bir katıdır. $x = \alpha e + \beta h + \gamma f$ için $[x, h] = -2\alpha e + 2\gamma f$'dir, dolayısıyla $\alpha = \gamma = 0$'dır. Demek ki $D = \beta \operatorname{ad} h = \beta \operatorname{diag}(2, 0, -2)$'dir.
2. $x \in L = [L, L]$ olmak üzere $D = \operatorname{ad} x$'tir. Demek ki $D$, izleri $0$ olan $[\operatorname{ad} u, \operatorname{ad} v]$ komütatörlerinin bir toplamıdır.
3. Bütün parantezler $0$ olduğundan $k^2$'nin her doğrusal dönüşümü bir türetmedir. İç türetme olan yalnız bir dönüşüm vardır, o da $0$'dır. Demek ki birim dönüşüm bir örnektir.
:::

::: answer chk:kill-real-forms
1. İki çarpan idealdir ve birbirine ortogonaldir, dolayısıyla imzalar toplanır: $(0, 3) + (2, 1) = (2, 4)$.
2. İkisine de hayır. $\mathbb{R}$ üzerinde $\mathfrak{sl}_2(\mathbb{C})$'nin imzası $(3, 3)$'tür. $\mathfrak{so}_4$'ünki $(0, 6)$, $\mathfrak{sl}_2(\mathbb{R}) \times \mathfrak{sl}_2(\mathbb{R})$'ninki $(4, 2)$'dir.
3. $\kappa(x, x) = (x_{11} - x_{22})^2$ olduğundan bir pozitif eleman vardır, negatif eleman yoktur, iki sıfır vardır.
:::

## Alıştırmalar

::: solution exr:kill-b2
@ex:kill-b2 örneğindeki parantezlerden
$$ \operatorname{ad} E_{11} = \begin{bmatrix} 0 & 0 & 0 \\ 0 & 0 & 0 \\ 0 & 0 & 1 \end{bmatrix}, \qquad \operatorname{ad} E_{22} = \begin{bmatrix} 0 & 0 & 0 \\ 0 & 0 & 0 \\ 0 & 0 & -1 \end{bmatrix}, \qquad \operatorname{ad} E_{12} = \begin{bmatrix} 0 & 0 & 0 \\ 0 & 0 & 0 \\ -1 & 1 & 0 \end{bmatrix} . $$
Çarpımların izleri $\kappa(E_{11}, E_{11}) = \kappa(E_{22}, E_{22}) = 1$ ve $\kappa(E_{11}, E_{22}) = -1$'dir. $\operatorname{ad} E_{12}$ ile çarpımların köşegeni sıfırdır. Bu, $\kappa(x, y) = (x_{11} - x_{22})(y_{11} - y_{22})$ ile uyuşur. $\kappa$'nın radikali $x_{11} = x_{22}$ düzlemidir. Ama $\mathfrak{b}_2$ çözülebilirdir, dolayısıyla $\operatorname{Rad} \mathfrak{b}_2 = \mathfrak{b}_2$'dir ve ikisi eşit değildir.
:::

::: solution exr:kill-heisenberg
1. $L^i$, $L^c = 0$ olan alt merkezî seri olsun. O zaman her $x$ için $\operatorname{ad} x$, $L^i$'yi $L^{i+1}$'in içine gönderir. Demek ki $\operatorname{ad} x \operatorname{ad} y$, $L^i$'yi $L^{i+2}$'nin içine gönderir ve nilpotenttir. İzi $0$'dır.
2. $u$ ve $v$'nin gerdiği uzay değişmeli bir idealdir, dolayısıyla @lem:kill-abelian-ideal gereğince $\operatorname{rad} \kappa$'nın içindedir. $\operatorname{ad} t$ dönüşümü $\operatorname{diag}(0, 1, i)$'dir, dolayısıyla $\kappa(t, t) = 1 + i^2 = 0$'dır. Demek ki $\kappa = 0$'dır. Ama $\operatorname{ad} t$'nin $1$ özdeğeri vardır, dolayısıyla nilpotent değildir ve @thm:nsol-engel gereğince $L$ nilpotent değildir.
:::

::: solution exr:kill-so3
$\operatorname{ad} u \operatorname{ad} v$ dönüşümü $w$'yi $u \times (v \times w) = v(u \cdot w) - w(u \cdot v)$'ye gönderir. $w \mapsto v(u \cdot w)$ dönüşümünün matrisi $(v_iu_j)$'dir ve izi $u \cdot v$'dir. $w \mapsto w(u \cdot v)$ dönüşümü $3$ boyutlu bir uzay üzerinde bir skalerdir ve izi $3\, u \cdot v$'dir. Demek ki $\kappa(u, v) = -2\, u \cdot v$'dir. Matris $-2I$'dır ve determinantı $-8$'dir.
:::

::: solution exr:kill-invariant
$x$ ve $z$, $[h, x] = \lambda x$ ve $[h, z] = \mu z$ olan taban vektörleri olsun. $y = h$ ile @eq:kill-skew gereğince $(\lambda + \mu)(x, z) = 0$'dır. $\lambda$ ve $\mu$ sayıları $2$, $0$ ve $-2$ arasındadır. Demek ki taban üzerindeki bütün değerler, belki $(e, f)$, $(f, e)$ ve $(h, h)$ dışında, $0$'dır. Şimdi
$$ (h, h) = ([e, f], h) = (e, [f, h]) = 2(e, f), \qquad (h, h) = -([f, e], h) = -(f, [e, h]) = 2(f, e) . $$
Demek ki $(f, e) = (e, f)$ ve $(h, h) = 2(e, f)$'dir. $\kappa$ formu için $\kappa(e, f) = \kappa(f, e) = 4$ ve $\kappa(h, h) = 8$'dir. Demek ki $c = \tfrac14(e, f)$ olmak üzere $(\ ,\ ) = c\kappa$'dır. $k^2$'nin iz formu için $\operatorname{tr}(ef) = 1$ ve $c = \tfrac14$'tür.
:::

::: solution exr:kill-perp
1. $x \in [L, L]^{\perp}$, ancak ve ancak bütün $y$ ve $z$'ler için $([x, y], z) = (x, [y, z]) = 0$ ise doğrudur. Form dejenere olmadığından bu, ancak ve ancak bütün $y$'ler için $[x, y] = 0$ ise geçerlidir. Bu, $x \in Z(L)$ demektir. $\operatorname{tr}(xE_{ji}) = x_{ij}$ olduğundan $\mathfrak{gl}_n$ üzerindeki $\operatorname{tr}(xy)$ formu dejenere değildir. Karakteristik $0$'da $[\mathfrak{gl}_n, \mathfrak{gl}_n] = \mathfrak{sl}_n$'dir. $x \in \mathfrak{sl}_n^{\perp}$ ise $i \neq j$ için $x_{ij} = \operatorname{tr}(xE_{ji}) = 0$ ve $x_{ii} - x_{jj} = \operatorname{tr}(x(E_{ii} - E_{jj})) = 0$'dır. Demek ki $x \in kI$'dır. Tersine, $\mathfrak{sl}_n$ üzerinde $\operatorname{tr}(cIy) = c\operatorname{tr} y = 0$'dır. Demek ki $\mathfrak{sl}_n^{\perp} = kI$'dır ve bu merkezdir.
2. $x = \alpha e + \beta h + \gamma f$ için $\kappa(x, h) = 8\beta$ ve $\kappa(x, e) = 4\gamma$'dır. Demek ki $U^{\perp} = \mathbb{C}e$'dir. $[f, e] = -h$ olduğundan bu bir ideal değildir. $U$ bir ideal olmadığından bu, @prop:kill-perp-ideal ile çelişmez.
:::

::: solution exr:kill-sl-n
1. $\sum_i a_i = 0$ olmak üzere $x = \operatorname{diag}(a_1, \dots, a_n)$ olsun. $\mathfrak{gl}_n$ üzerinde $[x, E_{ij}] = (a_i - a_j)E_{ij}$'dir. $\mathfrak{sl}_n$ üzerinde $i \neq j$ olan $E_{ij}$'lerin özdeğerleri $a_i - a_j$, köşegen matrislerin özdeğeri $0$'dır. Demek ki
$$ \kappa(x, x) = \sum_{i,j}(a_i - a_j)^2 = 2n\sum_i a_i^2 - 2\Bigl(\sum_i a_i\Bigr)^2 = 2n\operatorname{tr}(x^2) . $$
2. Özdeğerleri birbirinden farklı olan bir $x$ matrisi, $x'$ köşegen olmak üzere $gx'g^{-1}$'dir. $g$ ile eşlenik alma $\mathfrak{sl}_n$'nin bir otomorfizmasıdır, dolayısıyla $\operatorname{ad} x$, $\operatorname{ad} x'$ ile eşleniktir ve $\kappa(x, x) = \kappa(x', x')$'dür. Ayrıca $\operatorname{tr}(x^2) = \operatorname{tr}(x'^2)$'dir. Demek ki $q(x) = \kappa(x, x) - 2n\operatorname{tr}(x^2)$ polinomu, karakteristik polinomun $\Delta(x)$ diskriminantının $0$ olmadığı her yerde $0$'dır. Böylece $\mathfrak{sl}_n$'nin her noktasında $q\Delta = 0$'dır, dolayısıyla $q\Delta$ sıfır polinomudur. $\Delta \neq 0$ olduğundan (izi $0$ olan, köşegen elemanları birbirinden farklı bir köşegen $x$ vardır) $q = 0$'dır. İki form da simetriktir ve $\kappa(x, y) = \tfrac12(\kappa(x + y, x + y) - \kappa(x, x) - \kappa(y, y))$'dir. Demek ki bütün $x$ ve $y$'ler için $\kappa(x, y) = 2n\operatorname{tr}(xy)$'dir.
:::

::: solution exr:kill-gl-n
@prop:kill-sl-n gereğince $\kappa(x, y) = 2\operatorname{tr}((nx - (\operatorname{tr} x)I)y)$'dir. $\operatorname{tr}(xy)$ formu $\mathfrak{gl}_n$ üzerinde dejenere değildir. Karakteristik $2$'de $\kappa = 0$'dır ve radikal $\mathfrak{gl}_n$'dir. Öteki durumlarda, ancak ve ancak $nx = (\operatorname{tr} x)I$ ise $x \in \operatorname{rad} \kappa$'dır. $k$'de $n \neq 0$ ise $x$ bir skaler matristir ve her $x = cI$, $ncI = (nc)I$'yı sağlar. Demek ki radikal $kI$'dır. Bu, karakteristik $0$'ı ve tek sayı olan, $n$'yi bölmeyen $p$'leri kapsar. Tek sayı olan $p$ asalı $n$'yi bölerse koşul $\operatorname{tr} x = 0$'dır ve radikal $\mathfrak{sl}_n$'dir.

$\mathfrak{sl}_n$ ve $kI$'nın boyutlarının toplamı $n^2$'dir. Demek ki toplam, ancak ve ancak $I \notin \mathfrak{sl}_n$ ise, yani $k$'de $n \neq 0$ ise direkttir ve $\mathfrak{gl}_n$'ye eşittir. Bu, $n$'yi bölmeyen her karakteristikte geçerlidir, $p = 2$ için de.
:::

::: solution exr:kill-real-forms
1. Burada $\kappa(x, x) = 2n\operatorname{tr}(x^2)$'dir. Simetrik bir $x \neq 0$ için $\operatorname{tr}(x^2) = \sum_{i,j} x_{ij}^2 > 0$'dır. Çarpık simetrik bir $x \neq 0$ için $\operatorname{tr}(x^2) = -\sum_{i,j} x_{ij}^2 < 0$'dır. $x$ simetrik ve $y$ çarpık simetrik ise $\operatorname{tr}(xy) = \operatorname{tr}((xy)^{\mathsf T}) = \operatorname{tr}(y^{\mathsf T}x^{\mathsf T}) = -\operatorname{tr}(yx)$'tir, dolayısıyla $\operatorname{tr}(xy) = 0$'dır. Her matris, simetrik bir matris ile çarpık simetrik bir matrisin toplamıdır ve ikincisinin izi $0$'dır. Demek ki $\mathfrak{sl}_n(\mathbb{R})$, izi $0$ olan simetrik matrisler ile çarpık simetrik matrislerin ortogonal toplamıdır. Boyutlar $\tfrac12n(n + 1) - 1$ ve $\tfrac12n(n - 1)$'dir.
2. $\mathfrak{sl}_2(\mathbb{R})$'de $[h, e] = 2e$ olduğundan $h$ ve $e$'nin gerdiği uzay bir alt cebirdir. Vektörel çarpımla $\mathfrak{so}_3 = \mathbb{R}^3$'te $u$ ve $v$, bir $U$ düzleminin tabanı olsun. O zaman $u \times v \neq 0$, $U$'ya ortogonaldir, dolayısıyla $U$'nun içinde değildir. Demek ki $U$ bir alt cebir değildir.
:::

::: solution exr:kill-affine
$x = (a, v)$ ve $y = (b, w)$ yazın. O zaman $[x, y] = (ab - ba, aw - bv)$'dir. Demek ki $V = \{(0, v)\}$ bir idealdir ve $\operatorname{ad} x$, $V$ üzerinde $a$ olarak, $L/V \cong \mathfrak{sl}_2$ üzerinde $\operatorname{ad} a$ olarak etki eder. $L$'nin, $V$'nin bir tabanını genişleten bir tabanında $\operatorname{ad} x \operatorname{ad} y$'nin matrisinin, izleri $\operatorname{tr}(ab)$ ve $4\operatorname{tr}(ab)$ olan iki köşegen bloğu vardır. Demek ki $\kappa(x, y) = 5\operatorname{tr}(ab)$'dir.

$\operatorname{tr}(ab)$ formu $\mathfrak{sl}_2$ üzerinde dejenere değildir, dolayısıyla $\operatorname{rad} \kappa = V$'dir ve boyutu $2$'dir. $V$ ideali değişmelidir, dolayısıyla $V \subseteq \operatorname{Rad} L$'dir. $\operatorname{Rad} L$'nin $L/V \cong \mathfrak{sl}_2$ içindeki görüntüsü çözülebilir bir idealdir, dolayısıyla $0$'dır. Demek ki $\operatorname{Rad} L = V$'dir.

$[\mathfrak{sl}_2, \mathfrak{sl}_2] = \mathfrak{sl}_2$ olduğundan $[L, L]$ bütün $(a, 0)$'ları içerir. Ayrıca $[h, E_{13}] = E_{13}$ ve $[h, E_{23}] = -E_{23}$'tür. Demek ki $[L, L] = L$'dir.
:::

::: solution exr:kill-compute-sl3
Program @fig:kill-gram-sl3 içindeki matrisi döndürür. Paketin `TestSL3Gram` testi her elemanı $6\operatorname{tr}(xy)$ ile karşılaştırır ve determinantı kontrol eder. Bütün elemanlar $0$ ya da $\pm 6$ ya da $12$'dir, dolayısıyla $2$ modülünde ve $3$ modülünde $0$'dırlar ve orada rank $0$'dır. $5$ modülünde determinant $-3 \cdot 6^8 \equiv -3 \neq 0$'dır, dolayısıyla rank $8$'dir.
:::

::: solution exr:kill-lean
```lean
import Mathlib

example (K L : Type*) [Field K] [CharZero K] [LieRing L] [LieAlgebra K L]
    [FiniteDimensional K L]
    (h : ∀ x : L, ∀ y ∈ LieAlgebra.derivedSeries K L 1, killingForm K L x y = 0) :
    LieAlgebra.IsSolvable L := by
  exact LieAlgebra.isSolvable_of_killingForm_apply_lie_eq_zero h
```

Lean, $K$ cismini `h`'nin tipinden bulur. Formun birinci girdisi $L$'yi, ikincisi $[L, L]$'yi dolaşır. Form simetriktir, dolayısıyla bu, @cor:kill-solvable-killing sonucunun varsayımıdır.
:::

::: solution exr:kill-char-two
@prop:kill-sl-n gereğince $\kappa(x, y) = 6\operatorname{tr}(xy) = 0$'dır. $I$, $\mathfrak{sl}_3$'ün değişmeli bir ideali olsun ve $x \in I$ ve $x \neq 0$ olduğunu varsayın. $y \in \mathfrak{sl}_3$ için $[x, y] \in I$'dır, dolayısıyla $[x, [x, y]] = 0$'dır. Karakteristik $2$'de
$$ [x, [x, y]] = x^2y - 2xyx + yx^2 = x^2y - yx^2 = [x^2, y] . $$
Demek ki $x^2$, $i \neq j$ olan her $E_{ij}$ ile değişmelidir. $E_{ii} = E_{ij}E_{ji}$ olduğundan bunlar bütün matrisleri üretir. Demek ki bir $c \in K$ için $x^2 = cI_3$'tür.

Bir cebirsel kapanış üzerinde $c = b^2$ olsun. O zaman $(x - b)^2 = x^2 - b^2 = 0$'dır, dolayısıyla $x$'in yalnız bir özdeğeri vardır, o da $b$'dir, ve $\operatorname{tr} x = 3b = b$'dir. Ama $\operatorname{tr} x = 0$'dır. Demek ki $b = 0$ ve $x^2 = 0$'dır.

$x^2 = 0$ olan, $3 \times 3$ türünden bir $x \neq 0$ matrisinin rankı $1$'dir ve $K$ üzerinde tersinir bir $g$ için $x = gE_{12}g^{-1}$'dir. $g^{-1}$ ile eşlenik alma $\mathfrak{sl}_3$'ün bir otomorfizmasıdır. $I$'yı, $E_{12}$'yi içeren değişmeli bir $I'$ idealine gönderir. O zaman $I'$, $z = [E_{21}, E_{12}] = E_{22} - E_{11}$'i de içerir. Yukarıdaki akıl yürütme $I'$ ve $z$'ye uygulanınca $z^2 = 0$ olur. Ama $z^2 = E_{11} + E_{22} \neq 0$'dır. Bu bir çelişkidir. Demek ki $\mathfrak{sl}_3$'ün sıfırdan farklı hiçbir değişmeli ideali yoktur ve @prop:nsol-no-abelian gereğince yarı basittir.
:::

::: solution exr:kill-trace-lemma
1. Önceki gibi, $s = \operatorname{diag}(a_1, \dots, a_m)$ olmak üzere $x = s + n$'dir. $y = \operatorname{diag}(\overline{a_1}, \dots, \overline{a_m})$ için $[y, E_{ij}] = (\overline{a_i} - \overline{a_j})E_{ij}$'dir ve $\overline{a_i} - \overline{a_j} = \overline{a_i - a_j}$ yalnızca $a_i - a_j$'ye bağlıdır. Demek ki $r(a_i - a_j) = \overline{a_i - a_j}$ ve $r(0) = 0$ olan bir $r$ polinomu vardır ve $\operatorname{ad} y = r(\operatorname{ad} s)$'dir. Metindeki ispattaki gibi, $x \neq 0$ olduğunda $\operatorname{ad} s$, $\operatorname{ad} x$'in sabit terimi olmayan bir polinomudur. Demek ki $\operatorname{ad} y$, $B$'yi $A$'nın içine gönderir ve $y \in M$'dir. Ayrıca $y$, $s$'nin bir polinomudur, dolayısıyla $ny$ nilpotenttir. Varsayım $0 = \operatorname{tr}(xy) = \sum_i a_i\overline{a_i} = \sum_i |a_i|^2$ verir. Demek ki her $a_i$, $0$'dır ve $x = n$'dir.
2. $V$'nin bir tabanını seçin. O zaman $A$, $B$ ve $M$, $k$ üzerindeki matrislerin uzaylarıdır. $A'$ ve $B'$, $A$ ve $B$'nin $\mathfrak{gl}_m(\mathbb{C})$'deki karmaşık germeleri olsun ve $M'$, $[z, B'] \subseteq A'$ olan karmaşık $z$'lerin uzayı olsun. $[z, B] \subseteq A$ koşulu, katsayıları $k$'de olan bir homojen doğrusal denklem sistemidir: $k$ üzerinde $A$'yı belirleyen doğrusal fonksiyonları, $B$'nin bir tabanıyla olan parantezlere uygulayın. Aynı denklemler $\mathbb{C}$ üzerinde $M'$'yü tanımlar. Eleme, çözümlerin $k$ üzerinde, $\mathbb{C}$ üzerinde de taban olan bir tabanını verir. Demek ki $M'$, $M$'nin karmaşık germesidir. $x \in M$ ise ve bütün $y \in M$ için $\operatorname{tr}(xy) = 0$ ise bu, bütün $y \in M'$ için de geçerlidir. $\mathbb{C}$ üzerindeki lemma gereğince $x$ nilpotenttir.
:::

::: solution exr:kill-simple-ideals
$S$ uzayı bir idealdir, dolayısıyla @lem:kill-split gereğince $L = S \oplus S^{\perp}$ ve $S \cap S^{\perp} = 0$'dır. $S^{\perp} \neq 0$ olduğunu varsayın. $J$, $L$'nin $S^{\perp}$'nin içindeki, sıfırdan farklı, boyutu en küçük olan bir ideali olsun. @lem:kill-split gereğince $J$'nin her ideali $L$'nin bir idealidir, dolayısıyla $J$'nin idealleri yalnızca $0$ ve $J$'dir. @prop:nsol-no-abelian gereğince değişmeli değildir. Demek ki $J$ basit bir idealdir ve $J \subseteq S$'dir. O zaman $J \subseteq S \cap S^{\perp} = 0$ olur, bu bir çelişkidir. Demek ki $S^{\perp} = 0$ ve $S = L$'dir.

$S_1, \dots, S_r$ farklı basit idealler olsun. $i \neq j$ için $S_i \cap S_j$, $S_i$'nin ve $S_j$'nin bir idealidir. $0$ değilse ikisine de eşittir, bu olanaksızdır. Demek ki $[S_i, S_j] \subseteq S_i \cap S_j = 0$'dır. $x \in S_1 \cap (S_2 + \dots + S_r)$ olsun. O zaman $x$, $S_2, \dots, S_r$'nin elemanlarının bir toplamı olduğundan $[x, S_1] = 0$'dır. Demek ki $x$, $S_1$'in merkezindedir; bu merkez $S_1$'in bir idealidir ve $S_1$ değildir, dolayısıyla $0$'dır. Aynısı $S_1$'in yerinde her $S_i$ için geçerlidir. Demek ki toplam direkttir ve yalnızca sonlu sayıda basit ideal vardır. Teklik için: $L_i$'ler burada bütün basit ideallerdir. $\kappa(L_i, L_j) = 0$ iddiası metindeki gibi çıkar.
:::

::: solution exr:kill-classical
1. $M_{12}^2 = -E_{11} - E_{22}$'dir, dolayısıyla $\operatorname{tr}(M_{12}^2) = -2$'dir. Matris birimlerinin çarpımıyla, $j \ge 3$ için $[M_{12}, M_{1j}] = M_{2j}$ ve $[M_{12}, M_{2j}] = -M_{1j}$'dir. Ayrıca $a, b \ge 3$ için $[M_{12}, M_{ab}] = 0$ ve $[M_{12}, M_{12}] = 0$'dır. Demek ki $(\operatorname{ad} M_{12})^2$, $2(n - 2)$ tane $M_{1j}$, $M_{2j}$ vektörü üzerinde $-1$, ötekiler üzerinde $0$'dır. İzi $-2(n - 2)$'dir.

   $\{a, b\} \neq \{c, d\}$ olsun. O zaman bir indis iki kümeden tam olarak birinin içindedir, diyelim ki $a$. $g$, $a$ yerinde $-1$, öteki yerlerde $1$ olan köşegen matris olsun. $g$ ortogonal olduğundan $x \mapsto gxg^{-1}$ dönüşümü $\mathfrak{so}_n$'nin bir otomorfizmasıdır. $M_{ab}$'yi $-M_{ab}$'ye, $M_{cd}$'yi $M_{cd}$'ye gönderir. Bir otomorfizma $\kappa$'yı korur (@prop:kill-iso), dolayısıyla $\kappa(M_{ab}, M_{cd}) = -\kappa(M_{ab}, M_{cd}) = 0$'dır. Aynı biçimde $\operatorname{tr}(M_{ab}M_{cd}) = 0$'dır. Bir permütasyon matrisi de ortogonaldir. Böyle bir matrisle eşlenik alma $M_{12}$'yi herhangi bir $M_{ab}$'ye gönderir, dolayısıyla $\kappa(M_{ab}, M_{ab}) = -2(n - 2)$ ve $\operatorname{tr}(M_{ab}^2) = -2$'dir. Demek ki $\kappa$ ve $(n - 2)\operatorname{tr}(xy)$ bir taban üzerinde aynıdır.
2. $\mathfrak{sp}_{2n}$'nin elemanlarının üst satırlardaki blokları $a$, $b$, alt satırlardaki blokları $c$, $-a^{\mathsf T}$'dir; $b$ ve $c$ simetriktir. Demek ki $\operatorname{ad} x$'in özdeğerleri, $a$'dan gelen, bütün $(i, j)$ çiftleri için $t_i - t_j$ ile $b$ ve $c$'den gelen, $i \le j$ için $t_i + t_j$ ve $-(t_i + t_j)$'dir. $P = \sum_i t_i^2$ ve $Q = (\sum_i t_i)^2$ olsun. O zaman
$$ \sum_{i,j}(t_i - t_j)^2 = 2nP - 2Q, \qquad 2\sum_{i \le j}(t_i + t_j)^2 = \sum_{i,j}(t_i + t_j)^2 + \sum_i(2t_i)^2 = 2nP + 2Q + 4P . $$
Toplam $\kappa(x, x) = (4n + 4)P$'dir. $\operatorname{tr}(x^2) = 2P$ olduğundan bu, önermenin 2. maddesindeki gibi $(2n + 2)\operatorname{tr}(x^2)$'dir.
:::

::: solution exr:kill-derivations-inner
1. $x \mapsto \operatorname{tr}(D \operatorname{ad} x)$ dönüşümü $L$ üzerinde doğrusal bir fonksiyondur. $\kappa$ dejenere olmadığından bu, yalnız bir $d \in L$ için $\kappa(d, \cdot)$'dir. O zaman bütün $x$'ler için $\operatorname{tr}(E \operatorname{ad} x) = \operatorname{tr}(D \operatorname{ad} x) - \kappa(d, x) = 0$'dır. $E$ dönüşümü bir türetmedir, dolayısıyla @eq:kill-der-ad gereğince $\operatorname{ad}(Ex) = [E, \operatorname{ad} x]$'tir. $\mathfrak{gl}(L)$ üzerindeki $\operatorname{tr}(ab)$ formu değişmezdir ve
$$ \kappa(Ex, y) = \operatorname{tr}([E, \operatorname{ad} x]\operatorname{ad} y) = \operatorname{tr}(E[\operatorname{ad} x, \operatorname{ad} y]) = \operatorname{tr}(E \operatorname{ad}[x, y]) = 0 . $$
Demek ki $\kappa$ dejenere olmadığından bütün $x$'ler için $Ex = 0$'dır. Böylece $D = \operatorname{ad} d$'dir.
2. $\operatorname{ad} m$ dönüşümü $L$ idealini $L$'nin içine gönderir ve $L$'nin bir türetmesidir. 1. madde gereğince öyle bir $x \in L$ vardır ki bütün $y \in L$ için $[m, y] = [x, y]$ olur. Demek ki $m - x \in C$ ve $M = L + C$'dir. Ayrıca $L \cap C = Z(L) = 0$'dır. $C$ uzayı, Jacobi özdeşliği gereğince $M$'nin bir idealidir: $c \in C$, $m \in M$ ve $y \in L$ için $[[m, c], y] = [m, [c, y]] - [c, [m, y]] = 0$'dır.
:::

::: solution exr:kill-char-poly
1. $p_j(x) = \operatorname{tr}((\operatorname{ad} x)^j)$ olsun. Newton özdeşlikleri gereğince her $c_i$, $p_1, \dots, p_i$'nin rasyonel katsayılı bir polinomudur. Demek ki $p_j$'nin değişmez olduğunu göstermek yeter. $a = \operatorname{ad} x$ ve $b = \operatorname{ad} y$ koyun. O zaman $\operatorname{ad}(x + s[y, x]) = a + s[b, a]$'dır. Çarpım kuralı ve $\operatorname{tr}(uv) = \operatorname{tr}(vu)$ gereğince $\operatorname{tr}((a + s[b, a])^j)$'nin $s = 0$'daki türevi şudur:
$$ j\operatorname{tr}(a^{j-1}[b, a]) = j\operatorname{tr}(a^{j-1}ba) - j\operatorname{tr}(a^{j-1}ab) = j\operatorname{tr}(a^jb) - j\operatorname{tr}(a^jb) = 0 . $$
$\operatorname{ad} x$'in $\lambda_i$ özdeğerleriyle $c_2 = \sum_{i<j}\lambda_i\lambda_j = \tfrac12(p_1^2 - p_2)$ ve $p_2(x) = \kappa(x, x)$'tir. $L = [L, L]$ ise $\operatorname{ad} x$ komütatörlerin bir toplamıdır, dolayısıyla $p_1 = 0$ ve $c_2(x) = -\tfrac12\kappa(x, x)$'tir.
2. Önce $x = \operatorname{diag}(a_1, a_2, a_3)$ olsun. $\operatorname{ad} x$'in özdeğerleri iki kez $0$ ve $i < j$ için $\pm(a_i - a_j)$'dir. $u_1, u_2, u_3$, üç $(a_i - a_j)^2$ karesi olsun. O zaman $\det(T - \operatorname{ad} x) = T^2(T^2 - u_1)(T^2 - u_2)(T^2 - u_3)$ ve
$$ c_2 = -(u_1 + u_2 + u_3), \qquad c_4 = u_1u_2 + u_1u_3 + u_2u_3, \qquad c_6 = -u_1u_2u_3 . $$
Burada $a_1 + a_2 + a_3 = 0$ ve $p = a_1a_2 + a_1a_3 + a_2a_3$'tür. Demek ki $\sum_i a_i^2 = -2p$ ve $u_1 + u_2 + u_3 = 2\sum_i a_i^2 - 2p = -6p$'dir. Bu, $c_2 = 6p$ verir. $u_1u_2u_3$ çarpımı, $T^3 + pT - q$'nun $-4p^3 - 27q^2$ diskriminantıdır, dolayısıyla $c_6 = 4p^3 + 27q^2$'dir.

   $c_4$ için $l$ üçüncü indis olsun. O zaman $(a_i - a_j)^2 = (a_i + a_j)^2 - 4a_ia_j = a_l^2 - 4a_ia_j$ ve $a_ia_j = p - a_l(a_i + a_j) = p + a_l^2$'dir. Demek ki kare $-3a_l^2 - 4p$'dir. $-3a_l^2 - 4p$ sayılarının ikişer ikişer çarpımlarının toplamı $9\sum_{l<m}a_l^2a_m^2 + 24p\sum_l a_l^2 + 48p^2$'dir. $\sum_{l<m}a_l^2a_m^2 = p^2 - 2a_1a_2a_3(a_1 + a_2 + a_3) = p^2$ ile bu, $9p^2 - 48p^2 + 48p^2 = 9p^2$'dir.

   Üç denklemin iki tarafı da eşlenik almayla değişmez, dolayısıyla denklemler özdeğerleri birbirinden farklı olan bütün $x$'ler için geçerlidir. Bunlar polinomdur, dolayısıyla @exr:kill-sl-n alıştırmasının çözümündeki gibi bütün $x \in \mathfrak{sl}_3$ için geçerlidirler.

   İki değişkenli bir $F$ polinomu için $\mathfrak{sl}_3$ üzerinde $F(c_2, c_6) = 0$ olduğunu varsayın. Her $(p, q) \in \mathbb{C}^2$ çifti bir $x \in \mathfrak{sl}_3$'e, örneğin $T^3 + pT - q$'nun eşlik matrisine aittir. Verilen $r$ ve $s$ karmaşık sayıları için $p = r/6$'yı ve $27q^2 = s - 4p^3$ olan $q$'yu alın. Demek ki bütün $r$ ve $s$'ler için $F(r, s) = 0$ ve $F = 0$'dır.
:::

::: solution exr:kill-cartan-thesis
1. $J = I \cap I^{\perp}$ koyun. @prop:kill-perp-ideal gereğince bir idealdir. $x, y \in J$ ve $z \in L$ olsun. O zaman $x \in I^{\perp}$ ve $[y, z] \in I$ olduğundan $\kappa([x, y], z) = \kappa(x, [y, z]) = 0$'dır. Demek ki $[x, y] \in \operatorname{rad} \kappa = 0$'dır ve $J$ değişmelidir. @lem:kill-abelian-ideal gereğince $J \subseteq \operatorname{rad} \kappa = 0$'dır.
2. $\dim L$ üzerinden tümevarım yapın. $I$, $L$'nin sıfırdan farklı, boyutu en küçük olan bir ideali olsun. 1. madde ve boyut formülü gereğince $L = I \oplus I^{\perp}$'dir ve $[I, I^{\perp}] \subseteq I \cap I^{\perp} = 0$'dır. Demek ki $I$'nın her ideali $L$'nin bir idealidir ve aynısı $I^{\perp}$ için de geçerlidir. @lem:kill-abelian-ideal gereğince $I$ ideali değişmeli değildir. Demek ki $I$ basittir. $I^{\perp} \neq 0$ ise Killing formu $\kappa$'nın kısıtlamasıdır (@prop:kill-ideal-restriction). $L$, $I$ ve $I^{\perp}$'nin ortogonal toplamı olduğundan bu form dejenere değildir. Tümevarımla $I^{\perp}$ basit ideallerin bir direkt toplamıdır ve bunlar $L$'nin idealleridir.
3. Kısım 4.6'da varsayım $\operatorname{Rad} L = 0$'dır. Orada $I \cap I^{\perp}$'nin Killing formu $0$'dır ve karakteristik $0$ gerektiren @cor:kill-solvable-killing onu çözülebilir yapar. $\kappa$'nın dejenere olmaması da Cartan ölçütünden gelir. $\kappa$'nın dejenere olmadığı varsayımıyla, parantezlerle kısa bir hesap yeterlidir ve cismin önemi yoktur. Bedeli daha güçlü bir varsayımdır: @exr:kill-char-two gereğince karakteristik $2$'de yarı basit bir cebir için $\kappa = 0$ olabilir.
:::
