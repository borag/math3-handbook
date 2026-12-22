---
title: Karmaşık spektral teorem
source: content/A2-advanced-linear-algebra/09-spectral/03-spec-complex.md
source_hash: "7db0b48e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şimdi @sec:spec-normal içindeki $T^*T = TT^*$ koşulunun aynı zamanda yeterli olduğunu gösteriyoruz. İspat, Schur teoremini üçgen matrisler hakkındaki bir olguyla birleştirir.

## Üçgen ve normal

::: lemma lem:spec-triangular-normal (Üçgen normal matrisler)
Normal olan bir üst üçgen matris köşegendir.
:::

::: proof
$T = (t_{jk})$, mertebesi $n$ olan üst üçgen ve normal bir matris olsun ve $e_1, \dots, e_n$ standart taban olsun. $T$'nin 1. sütunu $t_{11}e_1$'dir ve $T^*$'nin 1. sütunu $T$'nin 1. satırının eşleniklerini içerir. Norm testi (@prop:spec-normal-norm) gereğince
$$ |t_{11}|^2 = \lVert Te_1 \rVert^2 = \lVert T^*e_1 \rVert^2 = |t_{11}|^2 + |t_{12}|^2 + \dots + |t_{1n}|^2 . $$
Demek ki $t_{12} = \dots = t_{1n} = 0$. Şimdi $T$'nin 2. sütunu $t_{22}e_2$'dir ve aynı karşılaştırma $e_2$ için $t_{23} = \dots = t_{2n} = 0$ verir. Satır satır devam edin.
:::

::: lean lem:spec-triangular-normal
:::

## Teorem

::: theorem thm:spec-complex (Karmaşık spektral teorem)
$T$, sonlu boyutlu bir karmaşık iç çarpım uzayı $V$ üzerinde bir operatör olsun. Aşağıdakiler denktir:

1. $T$ normaldir;
2. $V$'nin, $T$'nin özvektörlerinden oluşan bir ortonormal tabanı vardır;
3. $T$'nin matrisi bir ortonormal tabanda köşegendir.

Matrisler için: $A$ ancak ve ancak $U$ üniter ve $D$ köşegen olmak üzere $A = UDU^*$ ise normaldir.
:::

::: proof
Madde 2 ile madde 3 aynı şeyi söyler. Madde 3, @sec:spec-normal başındaki gibi madde 1'i verir: bir ortonormal tabanda $T^*$'nin matrisi eşlenik devrik $\overline{D}$'dir ve $\overline{D}D = D\overline{D}$. Şimdi $T$ normal olsun. Schur teoremi (@thm:spec-schur) gereğince $T$'nin bir ortonormal tabandaki matrisi $A$ üst üçgendir. Bir ortonormal tabanda $T^*$'nin matrisi $A^*$'dır, dolayısıyla $A^*A = AA^*$. @lem:spec-triangular-normal gereğince $A$ köşegendir.
:::

::: lean thm:spec-complex
:::

A1 bu teoremin gerçek biçimini ispatladı (@thm:spectral-real): bir gerçek matrisin ancak ve ancak simetrik ise özvektörlerden oluşan gerçek ortonormal bir tabanı vardır. Gerçek simetrik bir matris öz-eşlenik olduğundan özdeğerleri gerçektir. O zaman gerçek özuzaylar tam boyuttadır ve karmaşık teorem gerçek olanı verir.

::: example ex:spec-complex-2 (Ne Hermitsel ne de üniter olan normal bir matris)
$T = \begin{pmatrix} 2 & i \\ i & 2 \end{pmatrix}$ olsun. O zaman $T^* = \begin{pmatrix} 2 & -i \\ -i & 2 \end{pmatrix}$ ve $T^*T = TT^* = 5I$. Yani $T$ normaldir. $T(1, 1) = (2 + i)(1, 1)$ ve $T(1, -1) = (2 - i)(1, -1)$ olduğundan,
$$ T = UDU^*, \qquad U = \frac{1}{\sqrt2}\begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix}, \qquad D = \begin{pmatrix} 2 + i & 0 \\ 0 & 2 - i \end{pmatrix} . $$
İki özdeğer gerçek değildir, dolayısıyla $T$ öz-eşlenik değildir. Modülleri 1 değildir, dolayısıyla $T$ üniter değildir.
:::

## Spektral ayrışım

$\lambda_1, \dots, \lambda_m$, normal bir $T$ operatörünün farklı özdeğerleri ve $E_1, \dots, E_m$ de özuzayları olsun. @prop:spec-normal-eigen gereğince bu özuzaylar ortogonaldir ve @thm:spec-complex gereğince toplamları $V$'yi verir. $P_k$, $E_k$ üzerine ortogonal izdüşüm olsun. O zaman
$$ T = \lambda_1P_1 + \dots + \lambda_mP_m, \qquad P_1 + \dots + P_m = I, \qquad P_jP_k = 0 \text{ eğer } j \neq k . $$ {#eq:spec-decomposition}
Bu, $T$'nin [[spectral-decomposition|spektral ayrışımıdır]]. Bir vektöre üç adımda etki eder: $v$'yi özuzaylardaki $P_kv$ parçalarına ayırın, her parçayı kendi özdeğeriyle çarpın ve toplayın. @fig:spec-projections içindeki resim üç adımı gösterir.

::: figure fig:spec-projections {fig=a2-spec-projections width=0.7}
$T = \begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$ için $T = 3P_1 + P_2$ spektral ayrışımı. $v = (1.6, 0.4)$ vektörü, 3 için özdoğru üzerinde $P_1v = (1, 1)$, 1 için özdoğru üzerinde $P_2v = (0.6, -0.6)$ olarak ayrılır. Renkli $Tv = 3P_1v + P_2v = (3.6, 2.4)$ vektörü, uzatılmış parçaları toplar.
:::

$P_jP_k = 0$ çarpımları kuvvetleri kolaylaştırır: $T^2 = \sum \lambda_k^2P_k$ ve her $p$ polinomu için $p(T) = \sum p(\lambda_k)P_k$. Özdeğerler üzerinde tanımlı her $f$ fonksiyonu için $f(T) = \sum f(\lambda_k)P_k$ tanımlayabiliriz. @sec:spec-positive içinde $f(x) = \sqrt x$ kullanılır.

Artık özdeğerler, normal bir operatörün türünü söyler. @eq:spec-decomposition gereğince $T^* = \sum \overline{\lambda_k}P_k$ ve $T^*T = \sum |\lambda_k|^2P_k$. Yani normal bir operatör ancak ve ancak özdeğerleri gerçek ise öz-eşleniktir, ancak ve ancak özdeğerleri sanal ise çarpık eşleniktir ve ancak ve ancak özdeğerleri birim çember üzerinde ise üniterdir.

## Normal bir operatörün sayısal değer kümesi

$T$ normal olsun ve özvektörlerinden oluşan bir $e_1, \dots, e_n$ ortonormal tabanı olsun, $Te_k = \lambda_ke_k$. Bir $v = \sum c_ke_k$ birim vektörü için
$$ \langle v, Tv \rangle = \sum_k |c_k|^2\lambda_k, \qquad \sum_k |c_k|^2 = 1 . $$
Bu, özdeğerlerin $|c_k|^2$ ağırlıklarıyla alınmış bir ortalamasıdır. Yani @sec:cip-self-adjoint kısmındaki $W(T)$ sayısal değer kümesi, köşeleri özdeğerler olan dışbükey çokgendir. Normal olmayan bir operatör için daha büyüktür; @fig:spec-numerical-range içindeki resim bunu gösterir.

::: figure fig:spec-numerical-range {fig=a2-spec-numerical-range width=0.95}
Dört özdeğeri (noktalar) aynı olan, mertebesi 4 olan iki matris. Solda: $T_1$ normaldir ve sayısal değer kümesi, köşeleri özdeğerler olan çokgendir. Sağda: $T_2$, köşegenin üstündeki elemanları 0.8 olan bir üst üçgen matristir ve sayısal değer kümesi, aynı çokgenin (kesikli) çevresindeki daha büyük bir dışbükey bölgedir.
:::

::: check chk:spec-complex
$\begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$ matrisi normaldir. $A = UDU^*$ olan bir üniter $U$ ve bir köşegen $D$ bulun.
:::
