---
title: Taban değiştirme
source: content/A1-linear-algebra/06-linear-maps/05-change-of-basis.md
source_hash: "c1c25baa"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir dönüşümün birçok matrisi vardır: her taban seçimi için bir tane. Bazıları ötekilerden çok daha sadedir. $A = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$ dönüşümü, standart tabanın iki koordinatını karıştırır. $(1, 1)$, $(1, -1)$ tabanında ise her taban vektörünü yalnızca uzatır ve matrisi köşegendir. @fig:two-bases-one-map bunu gösteriyor. Bu kısım, taban değiştiğinde matrisin nasıl değiştiğini bulur. Bölüm 8 de matrisi en sade yapan tabanı arar.

::: figure fig:two-bases-one-map {fig=a1-two-bases-one-map width=0.95}
İki tabanda aynı dönüşüm. (a) Standart tabanda $A = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$ birim kareyi eğik bir paralelkenara gönderir. (b) $\mathbf{v}_1 = (1, 1)$, $\mathbf{v}_2 = (1, -1)$ tabanında aynı dönüşüm $\mathbf{v}_1$'i 3 kat uzatır ve $\mathbf{v}_2$'yi korur. Böylece $\mathbf{v}_1$, $\mathbf{v}_2$ üzerindeki paralelkenar, $3\mathbf{v}_1$, $\mathbf{v}_2$ üzerindeki paralelkenara gider. Bu tabandaki matrisi $\begin{bmatrix} 3 & 0 \\ 0 & 1 \end{bmatrix}$'dir.
:::

## Taban değiştirme matrisi

$\mathcal{B} = (\mathbf{v}_1, \dots, \mathbf{v}_n)$ ve $\mathcal{B}' = (\mathbf{v}'_1, \dots, \mathbf{v}'_n)$, $V$'nin iki tabanı olsun. $\mathcal{B}$'ye eski taban, $\mathcal{B}'$'ye yeni taban diyoruz.

::: definition def:change-of-basis-matrix (Taban değiştirme matrisi)
$\mathcal{B}$'den $\mathcal{B}'$'ye **taban değiştirme matrisi** (change of basis matrix), $j$. sütunu $[\mathbf{v}'_j]_{\mathcal{B}}$ olan $n \times n$ boyutlu $P$ matrisidir. Bu sütun, yeni taban vektörü $\mathbf{v}'_j$'nin eski tabandaki koordinatlarıdır.
:::

::: lean def:change-of-basis-matrix
:::

$P$'nin sütunları yeni tabanı eski tabanda tarif eder. @def:matrix-of-map ile karşılaştırınca $P$, tanım kümesinde $\mathcal{B}'$, değer kümesinde $\mathcal{B}$ alınan $I \colon V \to V$ birim dönüşümünün matrisidir: $P = [I]_{\mathcal{B}\mathcal{B}'}$. Bu bakış, özelliklerini hemen verir.

::: proposition prop:change-of-coordinates (Koordinat değişimi)
$P$, $\mathcal{B}$'den $\mathcal{B}'$'ye taban değiştirme matrisi olsun. $V$'deki her $\mathbf{v}$ için
$$ [\mathbf{v}]_{\mathcal{B}} = P\,[\mathbf{v}]_{\mathcal{B}'} . $$ {#eq:change-of-coordinates}
$P$ matrisi tersinirdir ve $P^{-1}$, $\mathcal{B}'$'den $\mathcal{B}$'ye taban değiştirme matrisidir. Yani $[\mathbf{v}]_{\mathcal{B}'} = P^{-1}[\mathbf{v}]_{\mathcal{B}}$.
:::

::: proof
Birim dönüşüm için @eq:matrix-coordinates, $[\mathbf{v}]_{\mathcal{B}} = [I]_{\mathcal{B}\mathcal{B}'}[\mathbf{v}]_{\mathcal{B}'}$ verir. Bu, @eq:change-of-coordinates eşitliğidir. $Q = [I]_{\mathcal{B}'\mathcal{B}}$ geri dönen taban değiştirme matrisi olsun. @thm:composition-matrix gereğince $PQ = [I \circ I]_{\mathcal{B}\mathcal{B}} = [I]_{\mathcal{B}}$ olur. Bunun $j$. sütunu $[\mathbf{v}_j]_{\mathcal{B}} = \mathbf{e}_j$'dir, yani $PQ$ birim matristir. @thm:one-sided-inverse gereğince $P$ tersinirdir ve $P^{-1} = Q$'dur.
:::

::: lean prop:change-of-coordinates
:::

Formülün yönü kolayca yanlış anlaşılır. $P$ matrisi, eski tabanda yazılmış yeni vektörlerden kurulur ve yeni koordinatları eski koordinatlara çevirir. Eski koordinatlardan yenilere geçmek için $P^{-1}$ gerekir.

Eski taban olarak standart tabanın alındığı $\mathbb{R}^n$'de bir vektörün koordinatları onun elemanlarıdır. Bu yüzden $P$'nin sütunları yeni taban vektörlerinin kendisidir. O zaman @eq:change-of-coordinates, $\mathbf{x} = P[\mathbf{x}]_{\mathcal{B}'}$ olur. Bu, Bölüm 5'teki @eq:coordinates-inverse formülüdür.

## Bir operatörün yeni matrisi

Şimdi $T \colon V \to V$ bir operatör olsun. Eski tabanda $A = [T]_{\mathcal{B}}$ matrisine, yeni tabanda $A' = [T]_{\mathcal{B}'}$ matrisine sahiptir.

::: theorem thm:change-of-basis (Taban değişimi)
$P$, $\mathcal{B}$'den $\mathcal{B}'$'ye taban değiştirme matrisi ve $T$, $V$ üzerinde bir operatör olsun. O zaman
$$ [T]_{\mathcal{B}'} = P^{-1}\,[T]_{\mathcal{B}}\,P . $$ {#eq:change-of-basis}
:::

::: proof
$T = I \circ T \circ I$ yazın ve yol boyunca $\mathcal{B}'$, $\mathcal{B}$, $\mathcal{B}$, $\mathcal{B}'$ tabanlarını alın. @thm:composition-matrix gereğince şunu elde ederiz:
$$ [T]_{\mathcal{B}'\mathcal{B}'} = [I]_{\mathcal{B}'\mathcal{B}}\,[T]_{\mathcal{B}\mathcal{B}}\,[I]_{\mathcal{B}\mathcal{B}'} = P^{-1}\,[T]_{\mathcal{B}}\,P , $$
çünkü @prop:change-of-coordinates ile $[I]_{\mathcal{B}\mathcal{B}'} = P$ ve $[I]_{\mathcal{B}'\mathcal{B}} = P^{-1}$'dir.
:::

@eq:change-of-basis ifadesini sağdan sola, bir $[\mathbf{v}]_{\mathcal{B}'}$ koordinat vektörüyle yaptığı adımlar olarak okuyun. Önce $P$ yeni koordinatları eski koordinatlara çevirir. Sonra $A$, $T$'yi eski koordinatlarda uygular. En son $P^{-1}$ sonucu yeniden yeni koordinatlara çevirir. @fig:similarity-diagram bu adımları bir karenin etrafında iki yol olarak çiziyor. İki yol da $[T\mathbf{v}]_{\mathcal{B}'}$'yi verir.

::: figure fig:similarity-diagram {fig=a1-similarity-diagram width=0.7}
$[\mathbf{v}]_{\mathcal{B}'}$'den $[T\mathbf{v}]_{\mathcal{B}'}$'ye giden iki yol. Altta, yeni matris $A' = [T]_{\mathcal{B}'}$ doğrudan etki eder. Öbür yol, $P$ ile eski koordinatlara çıkar, $A = [T]_{\mathcal{B}}$ ile karşıya geçer ve $P^{-1}$ ile aşağı iner. İki yol da aynı sonucu verir, yani $A' = P^{-1}AP$.
:::

::: example ex:diagonal-basis (Bir köşegen matris)
$\mathbb{R}^2$ üzerinde $A = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$ ve yeni taban $\mathbf{v}_1 = (1, 1)$, $\mathbf{v}_2 = (1, -1)$ olsun. O zaman
$$ P = \begin{bmatrix} 1 & 1 \\ 1 & -1 \end{bmatrix}, \qquad P^{-1} = \frac12\begin{bmatrix} 1 & 1 \\ 1 & -1 \end{bmatrix}, \qquad P^{-1}AP = \frac12\begin{bmatrix} 1 & 1 \\ 1 & -1 \end{bmatrix}\begin{bmatrix} 3 & 1 \\ 3 & -1 \end{bmatrix} = \begin{bmatrix} 3 & 0 \\ 0 & 1 \end{bmatrix} . $$
Ortadaki $AP$ çarpımının sütunları $A\mathbf{v}_1 = 3\mathbf{v}_1$ ve $A\mathbf{v}_2 = \mathbf{v}_2$'dir. Bu, @fig:two-bases-one-map içindeki resmin sayılarla gösterimidir.
:::

Teorem çoğu kez ters yönde kullanılır: bir dönüşüm, ona uyarlanmış bir tabanda kolayca tarif edilir ve @eq:change-of-basis onun standart matrisini $A = PA'P^{-1}$ olarak verir.

::: example ex:reflection-matrix (Bir yansıma)
Düzlemin $y = 2x$ doğrusuna göre yansıması $T$'nin standart matrisini bulun. Doğru boyunca $\mathbf{u}_1 = (1, 2)$ ve doğruya dik $\mathbf{u}_2 = (-2, 1)$ tabanında $T\mathbf{u}_1 = \mathbf{u}_1$ ve $T\mathbf{u}_2 = -\mathbf{u}_2$'dir. Yani $[T]_{\mathcal{B}'}$, köşegeni $1$ ve $-1$ olan köşegen matristir. $P = \begin{bmatrix} 1 & -2 \\ 2 & 1 \end{bmatrix}$ ve $P^{-1} = \frac15\begin{bmatrix} 1 & 2 \\ -2 & 1 \end{bmatrix}$ ile
$$ A = P\begin{bmatrix} 1 & 0 \\ 0 & -1 \end{bmatrix}P^{-1} = \begin{bmatrix} 1 & 2 \\ 2 & -1 \end{bmatrix}\cdot\frac15\begin{bmatrix} 1 & 2 \\ -2 & 1 \end{bmatrix} = \frac15\begin{bmatrix} -3 & 4 \\ 4 & 3 \end{bmatrix} . $$
Kontrol olarak $A(1, 2) = \frac15(5, 10) = (1, 2)$ ve $A^2 = I$'dir. İki kez yapılan bir yansımanın vereceği sonuç da budur.
:::

İki uzay arasındaki bir $T \colon V \to W$ dönüşümünde her uzayın kendi taban değişimi vardır. $P$, $V$'nin tabanını ve $Q$, $W$'nin tabanını değiştiriyorsa aynı ispat $[T]_{\mathcal{C}'\mathcal{B}'} = Q^{-1}\,[T]_{\mathcal{C}\mathcal{B}}\,P$ verir. İki serbest seçimle, rankı $r$ olan her doğrusal dönüşümün, köşegeninde $r$ tane bir ve başka her yerde sıfır olan bir matrisi vardır. @exr:rank-normal-form bunu gösterir. Operatörler daha zordur, çünkü iki tarafta da aynı taban kullanılmalıdır.

## Benzer matrisler

Bir operatörün farklı tabanlardaki matrisleri @eq:change-of-basis ile birbirine bağlıdır. Bu bağıntının bir adı var.

::: definition def:similar (Benzer matrisler)
$B = P^{-1}AP$ olacak biçimde tersinir bir $n \times n$ boyutlu $P$ matrisi varsa, $n \times n$ boyutlu $A$ ve $B$ matrisleri **benzer**dir (similar).
:::

::: lean def:similar
:::

Demek ki bir operatörün iki tabandaki matrisleri benzerdir. Karşıtı da doğrudur: $B = P^{-1}AP$ ise @thm:invertible-matrix gereğince $P$'nin sütunları $\mathbb{R}^n$'nin bir $\mathcal{B}'$ tabanıdır ve $B$, $A$'nın dönüşümünün bu tabandaki matrisidir. Benzer matrisler, aynı operatörün farklı tabanlardan görülen matrisleridir.

::: proposition prop:similar-equivalence (Benzerlik bir denklik bağıntısıdır)
Her kare matris kendisine benzerdir. $A$, $B$'ye benzerse $B$ de $A$'ya benzerdir. $A$, $B$'ye ve $B$, $C$'ye benzerse $A$, $C$'ye benzerdir.
:::

::: proof
Birincisi, $A = I^{-1}AI$. İkincisi, $B = P^{-1}AP$ ise $A = PBP^{-1} = (P^{-1})^{-1}B\,P^{-1}$ olur ve $P^{-1}$ tersinirdir. Üçüncüsü, $B = P^{-1}AP$ ve $C = Q^{-1}BQ$ ise $C = Q^{-1}P^{-1}APQ = (PQ)^{-1}A(PQ)$ olur ve $PQ$ tersinirdir.
:::

::: lean prop:similar-equivalence
:::

Operatörün bir özelliği tabana bağlı olmadığından, bütün matrisleri tarafından paylaşılmalıdır. Sonraki önerme bu türden iki sayı bulur. Bölüm 7 çarpım kuralıyla determinantı, Bölüm 8 de özdeğerleri ekler.

::: proposition prop:similar-trace (Benzerliğin değişmezleri)
Benzer matrislerin izleri de rankları da aynıdır.
:::

::: proof
$B = P^{-1}AP$ olsun. Bölüm 3'teki @exr:trace-ab gereğince kare matrisler $X$ ve $Y$ için $\operatorname{tr}(XY) = \operatorname{tr}(YX)$'tir. $X = P^{-1}A$ ve $Y = P$ ile bu, $\operatorname{tr} B = \operatorname{tr}(PP^{-1}A) = \operatorname{tr} A$ verir. Rank için, $P$'nin dönüşümü örtendir. Bu yüzden $AP\mathbf{x}$ vektörleri bütün $A\mathbf{y}$ vektörleridir ve $\operatorname{im}(AP) = \operatorname{im} A$ olur. $P^{-1}$'in dönüşümü birebirdir. $\operatorname{im} A$ alt uzayına kısıtlandığında çekirdeği $\{\mathbf{0}\}$'dır. Bu yüzden @thm:rank-nullity-maps gereğince onun görüntüsü $\operatorname{im} B$, $\operatorname{im} A$ ile aynı boyuta sahiptir.
:::

::: lean prop:similar-trace
:::

Böylece sonlu boyutlu bir uzaydaki bir operatörün izi iyi tanımlıdır: matrisinin herhangi bir tabandaki izini alın. Aynısı rank için de geçerlidir. Rank her durumda $\dim \operatorname{im} T$'dir.

::: pitfall pit:similar-invariants
İz ve rankın eşit olması iki matrisi benzer yapmaz. $I$ birim matrisi ile $N = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$ matrisinin ikisinin de izi 2, rankı 2'dir. Ama $I$'ya benzer olan tek matris $P^{-1}IP = I$'nın kendisidir ve $N \neq I$'dır. Yani $N$, $I$'ya benzer değildir.
:::

::: pitfall pit:direction-of-p
Kitaplar $P$'nin yönü konusunda birbirinden ayrılır. Bu kitapta $P$'nin sütunları, eski koordinatlarda yazılmış yeni taban vektörleridir ve $[T]_{\mathcal{B}'} = P^{-1}[T]_{\mathcal{B}}P$'dir. $P$'yi, yeni koordinatlarda yazılmış eski vektörlerle alırsanız $P[T]_{\mathcal{B}}P^{-1}$ elde edersiniz. Başka bir kaynaktaki formülü kullanmadan önce bir sütunu kontrol edin.
:::

Bu kitabın Lean kütüphanesi taban değiştirme matrisini sütunlarıyla tanımlar ve onun Mathlib'in `Basis.toMatrix` yapısı olduğunu ispatlar. Taban değişimi teoremi de Mathlib'in `basis_toMatrix_mul_linearMap_toMatrix_mul_basis_toMatrix` sonucundan çıkar. Kütüphane ayrıca @prop:similar-equivalence ve @prop:similar-trace önermelerini doğrudan benzer matrislerin tanımından ispatlar.

::: lean thm:change-of-basis
:::

::: check chk:change-of-basis
1. $\mathbb{R}^2$'nin standart tabanından $(2, 1)$, $(1, 1)$ tabanına taban değiştirme matrisini bulun ve $(3, 4)$'ün yeni koordinatlarını bulun.
2. $T$ operatörünün standart tabandaki matrisi $\begin{bmatrix} 1 & 2 \\ 0 & 3 \end{bmatrix}$'tür. $(1, 0)$, $(1, 1)$ tabanındaki matrisini bulun.
3. $\begin{bmatrix} 1 & 0 \\ 0 & 2 \end{bmatrix}$ ve $\begin{bmatrix} 1 & 0 \\ 0 & 3 \end{bmatrix}$ benzer olabilir mi?
:::
