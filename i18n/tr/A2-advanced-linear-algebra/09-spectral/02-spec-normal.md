---
title: Normal operatörler
source: content/A2-advanced-linear-algebra/09-spectral/02-spec-normal.md
source_hash: "c2d3f1b2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir $T$ operatörünün özvektörlerden oluşan bir ortonormal tabanı olsun. $T$'nin bu tabandaki matrisi $D$ köşegendir ve $T^*$'nin matrisi $D$'nin eşlenik devriği $\overline{D}$'dir, bu da köşegendir. İki köşegen matris değişmelidir, bu yüzden $T^*T = TT^*$ olur. Bu gerekli koşul, bu bölümün operatör sınıfını verir.

## Tanım

::: definition def:spec-normal (Normal operatör)
Sonlu boyutlu bir iç çarpım uzayında $T^*T = TT^*$ koşulunu sağlayan bir $T$ operatörüne **normal operatör** (normal operator) denir. $A^*A = AA^*$ olan kare karmaşık bir $A$ matrisine **normal matris** denir.
:::

::: lean def:spec-normal
:::

Bölüm 8'deki operatörlerin çoğu normaldir:

- öz-eşlenik bir operatör, çünkü $T^*T = T^2 = TT^*$;
- çarpık eşlenik bir operatör, çünkü $T^*T = -T^2 = TT^*$;
- üniter bir operatör, çünkü $U^*U = I = UU^*$;
- normal bir $T$ operatörünün her $p(T)$ polinomu (@exr:spec-normal-poly).

Ama normal operatörlerin bu türlerden olması gerekmez. $\begin{pmatrix} 1 & -1 \\ 1 & 1 \end{pmatrix}$ matrisi normaldir. Ne öz-eşlenik ne de çarpık eşleniktir ve her vektörü $\sqrt2$ katına uzattığı için üniter de değildir. $\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ matrisi normal değildir: $A^*A = \begin{pmatrix} 1 & 1 \\ 1 & 2 \end{pmatrix}$ ama $AA^* = \begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix}$.

@eq:cip-cartesian ile verilen $T = A + iB$ Kartezyen ayrışımı ikinci bir bakış sunar. Kısa bir hesap $T^*T - TT^* = 2i(AB - BA)$ verir. Yani $T$, ancak ve ancak iki öz-eşlenik parçası değişmeliyse normaldir (@exr:spec-normal-parts). Karmaşık sayılar dilinde, $z = x + iy$ sayısının parçaları değişmelidir, çünkü bütün sayılar değişmelidir. Operatörlerde bu yalnızca normal olanlar için geçerlidir.

## Norm testi

::: proposition prop:spec-normal-norm (Norm testi)
Sonlu boyutlu bir karmaşık iç çarpım uzayında bir $T$ operatörü, ancak ve ancak her $v$ vektörü için $\lVert Tv \rVert = \lVert T^*v \rVert$ ise normaldir.
:::

::: proof
Her $v$ için,
$$ \lVert Tv \rVert^2 - \lVert T^*v \rVert^2 = \langle Tv, Tv \rangle - \langle T^*v, T^*v \rangle = \langle v, (T^*T - TT^*)v \rangle . $$
$S = T^*T - TT^*$ operatörü öz-eşleniktir. $T$ normalse $S = 0$ olur ve iki norm eşittir. Tersine, normlar eşitse her $v$ için $\langle v, Sv \rangle = 0$ olur ve @thm:cip-self-adjoint-real sonrasındaki açıklama gereğince $S = 0$ bulunur.
:::

::: lean prop:spec-normal-norm
:::

Bu test, normal bir $T$ için üç hızlı sonuç verir.

::: proposition prop:spec-normal-eigen (Normal bir operatörün özvektörleri)
$T$ normal olsun. O zaman:

1. $\ker T = \ker T^*$;
2. $Tv = \lambda v$ ise $T^*v = \overline{\lambda}v$;
3. $T$'nin farklı özdeğerlere ait özvektörleri ortogonaldir.
:::

::: proof
Madde 1 norm testinden çıkar: ancak ve ancak $T^*v = 0$ ise $Tv = 0$ olur. Madde 2 için, $T - \lambda I$ operatörü normaldir, çünkü eşleniği $T^* - \overline{\lambda}I$'dır ve bu ikisi değişmelidir. Ona madde 1'i uygulayın: $(T - \lambda I)v = 0$ olması $(T^* - \overline{\lambda}I)v = 0$ verir. Madde 3 için $\lambda \neq \mu$ olmak üzere $Tu = \lambda u$ ve $Tv = \mu v$ olsun. Madde 2 gereğince $T^*u = \overline{\lambda}u$ olur, bu yüzden
$$ \lambda\langle u, v \rangle = \langle \overline{\lambda}u, v \rangle = \langle T^*u, v \rangle = \langle u, Tv \rangle = \mu\langle u, v \rangle . $$
Böylece $(\lambda - \mu)\langle u, v \rangle = 0$ ve $\langle u, v \rangle = 0$ bulunur.
:::

::: lean prop:spec-normal-eigen
:::

Madde 3, normal bir operatörün özuzaylarını birbirinden dik açılarla ayırdığını söyler. @fig:spec-opening içindeki $M$ matrisi bunu sağlamaz: özvektörleri $(1, 0)$ ve $(1, 1)$ ortogonal değildir, bu yüzden $M$ normal değildir.

::: pitfall pit:spec-normal-sum (Normal operatörlerin toplamları ve çarpımları)
Normal operatörler bir alt uzay oluşturmaz ve çarpımlar altında kapalı değildir. $\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$ ve $\begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$ matrislerinin ikisi de normaldir, ama toplamları olan $\begin{pmatrix} 0 & 2 \\ 0 & 0 \end{pmatrix}$ normal değildir. Normal operatörlerin toplamları ve çarpımları, operatörler değişmeliyse normaldir (@sec:spec-commuting).
:::

::: check chk:spec-normal
$\begin{pmatrix} 1 & i \\ i & 1 \end{pmatrix}$ normal mi? Öz-eşlenik mi?
:::
