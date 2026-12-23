---
title: Tümleyenler ve izdüşümler
source: content/A2-advanced-linear-algebra/04-invariant-subspaces/02-inv-projections.md
source_hash: "38e92097"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir $V = U \oplus W$ direkt toplamı her vektörü, $U$ içinde bir parçaya ve $W$ içinde bir parçaya ayırır. Bu kısım tek bir $U$ alt uzayından başlar ve onu tamamlayan bir $W$ arar. Sonra $U$ içindeki parçayı koruyan, $W$ içindeki parçayı atan dönüşümleri inceler.

::: definition def:inv-complement (Tümleyen)
$U$, $V$'nin bir alt uzayı olsun. $V = U \oplus W$ olduğunda, $V$'nin bir $W$ alt uzayına $U$'nun bir **tümleyen**i (complement) denir.
:::

::: lean def:inv-complement
:::

::: theorem thm:inv-complement-exists (Tümleyenler vardır)
$V$ sonlu boyutlu olsun. $V$'nin her $U$ alt uzayının bir tümleyeni vardır ve $U$'nun her tümleyeninin boyutu $\dim V - \dim U$'dur.
:::

::: proof
$U$'nun bir $u_1, \dots, u_m$ tabanını alın. Bu taban $V$ içinde doğrusal bağımsızdır, bu yüzden $V$'nin bir $u_1, \dots, u_m, w_1, \dots, w_{n-m}$ tabanına genişler (A1, @thm:basis-exists). $W = \operatorname{span}(w_1, \dots, w_{n-m})$ olsun. $U$ ile $W$'nin tabanları uç uca eklenince $V$'nin bir tabanı elde edilir, bu yüzden @thm:inv-direct-sum-many içindeki test 5 gereğince $V = U \oplus W$ olur. Herhangi bir $W$ tümleyeni için test 4 $\dim U + \dim W = \dim V$ verir.
:::

::: lean thm:inv-complement-exists
:::

Teorem, $V$ sonsuz boyutlu olduğunda da geçerlidir. İspat aynıdır; yalnızca $U$'nun tabanı, Bölüm 1'deki yöntemle $V$'nin bir tabanına genişletilir.

Bir alt uzayın birçok tümleyeni vardır. $\mathbb{R}^2$ içinde, $0$'dan geçen ve $U$'dan farklı her doğru, $U$ doğrusunun bir tümleyenidir. @fig:inv-many-complements içindeki resim bunlardan üçünü gösteriyor. Bir vektörün $U$ içindeki parçası, tümleyen değişince değişir. Bu yüzden hangi tümleyeni kullandığımızı söylemeden “$v$'nin $U$ içindeki parçası” ifadesinin bir anlamı yoktur.

::: figure fig:inv-many-complements {fig=a2-inv-many-complements width=0.6}
$\mathbb{R}^2$ içinde $U$ doğrusunun üç tümleyeni $W_1$, $W_2$ ve $W_3$. $v = (2, 2)$ vektörünün $U$ içinde üç farklı parçası vardır: her tümleyen için bir tane olmak üzere $(2, 0)$, $(1, 0)$ ve $(4, 0)$.
:::

$V = U \oplus W$ olsun. Her vektör tek bir biçimde $v = u + w$ olarak ayrılır; burada $u$, $U$ içindedir ve $w$, $W$ içindedir. $v \mapsto u$ dönüşümü, $W$ boyunca $U$ üzerine izdüşümdür. Bu dönüşüm doğrusaldır: $v = u + w$ ve $v' = u' + w'$ ise $cv + v' = (cu + u') + (cw + w')$ olur ve teklikten dolayı bu, $cv + v'$ vektörünün ayrışımıdır. İzdüşüm, $U$'nun her $u$ elemanını kendisine götürür. Bu yüzden onu iki kez uygulamak, bir kez uygulamakla aynı sonucu verir. Tanım olarak bu özelliği alırız.

::: definition def:inv-projection (İzdüşüm)
$P^2 = P$ olduğunda, $P \colon V \to V$ doğrusal dönüşümüne **izdüşüm** (projection) denir.
:::

::: lean def:inv-projection
:::

::: theorem thm:inv-projection-correspondence (İzdüşümler ve tümleyenler)
1. $V = U \oplus W$ olsun ve $P$, $W$ boyunca $U$ üzerine izdüşüm olsun. O zaman $P$ bir izdüşümdür; görüntüsü $U$, çekirdeği $W$'dir.
2. $P$, $V$ üzerinde bir izdüşüm olsun. O zaman $V = \operatorname{im} P \oplus \ker P$ olur ve $P$, $\ker P$ boyunca $\operatorname{im} P$ üzerine izdüşümdür.
3. $I - P$ dönüşümü de bir izdüşümdür; görüntüsü $\ker P$, çekirdeği $\operatorname{im} P$'dir.

Böylece $V$ üzerindeki izdüşümler, $V = U \oplus W$ olan $(U, W)$ ikilileriyle eşleşir.
:::

::: proof
1. $P$'nin doğrusal olduğunu gördük. $U$'daki bir $u$ için ayrışım $u = u + 0$'dır, bu yüzden $Pu = u$ olur. Her $Pv$, $U$ içindedir, bu yüzden $P^2 v = Pv$ olur ve $P$'nin görüntüsü $U$'dur. $Pv$ vektörü, ancak ve ancak $v$'nin $U$ içindeki parçası $0$ ise, yani $v$, $W$ içindeyse $0$'dır.

2. $v = Pv + (v - Pv)$ yazın. İlk terim $\operatorname{im} P$ içindedir. İkinci terim $\ker P$ içindedir, çünkü $P(v - Pv) = Pv - P^2 v = 0$. Böylece $V = \operatorname{im} P + \ker P$ olur. $v$ ikisinde de ise, bir $x$ için $v = Px$ ve $Pv = 0$ olur. Bu yüzden $v = Px = P^2 x = Pv = 0$ olur ve toplam direkttir. $v$'nin ayrışımı $Pv + (v - Pv)$'dir, bu yüzden $v$'nin $\operatorname{im} P$ içindeki parçası $Pv$'dir.

3. $(I - P)^2 = I - 2P + P^2 = I - P$. Sonra, $\ker P$ içindeki $v$ için $(I - P)v = v$ olur ve madde 2 gereğince $(I - P)v = v - Pv$ vektörü $\ker P$ içindedir. Bu yüzden $I - P$'nin görüntüsü $\ker P$'dir. Son olarak, $(I - P)v = 0$ ancak ve ancak $Pv = v$ ise geçerlidir ve bu da ancak ve ancak $v$, $\operatorname{im} P$ içindeyse geçerlidir.

Madde 1 ve madde 2, bir ikiliden bir izdüşüm, bir izdüşümden bir ikili kurar. Her kuruluş diğerini geri alır, bu yüzden eşleşme birebirdir.
:::

::: lean thm:inv-projection-correspondence
:::

@fig:inv-projection-pair içindeki resim iki izdüşümü gösteriyor: $v = Pv + (I - P)v$, $v$'nin $U \oplus W$ boyunca ayrışımıdır.

::: figure fig:inv-projection-pair {fig=a2-inv-projection-pair width=0.6}
$W$ boyunca $U$ üzerine $P$ izdüşümü ve $U$ boyunca $W$ üzerine $I - P$ izdüşümü. $Pv$ ve $(I - P)v$ parçaları toplanınca $v$ eder.
:::

$F^n$ içinde bir formül vardır. $n \times m$ boyutlu $B$ matrisinin sütunları $U$'nun bir tabanı olsun ve $n \times (n - m)$ boyutlu $C$ matrisinin sütunları $W$'nin bir tabanı olsun. O zaman $M = [\,B \; C\,]$, test 5 gereğince tersinirdir. Her $v$, tek bir $x$ için $Mx$'tir; bu $x = M^{-1}v$'dir ve $v$'nin $U$ içindeki parçası, $B$ ile $x$'in ilk $m$ elemanının çarpımıdır. Böylece
$$ P = M \begin{bmatrix} I_m & 0 \\ 0 & 0 \end{bmatrix} M^{-1} . $$ {#eq:inv-oblique}
Bu aynı zamanda bir köşegenleştirmedir: $B$'nin sütunları $P$'nin $1$ özdeğerine ait özvektörleridir ve $C$'nin sütunları $0$ özdeğerine ait özvektörleridir.

::: example ex:inv-oblique-plane (Düzlemde bir izdüşüm)
$\mathbb{R}^2$ içinde $U$, $(1, 0)$'dan geçen doğru ve $W$, $(2, 1)$'den geçen doğru olsun. O zaman
$$ M = \begin{bmatrix} 1 & 2 \\ 0 & 1 \end{bmatrix}, \quad M^{-1} = \begin{bmatrix} 1 & -2 \\ 0 & 1 \end{bmatrix}, \quad P = \begin{bmatrix} 1 & -2 \\ 0 & 0 \end{bmatrix} . $$
Kontrol: $P(1, 0) = (1, 0)$, $P(2, 1) = (0, 0)$ ve $P^2 = P$. $U$ üzerine ortogonal izdüşüm $\begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix}$'dir; bu, $U^\perp$ boyunca izdüşümdür (@fig:inv-oblique-projection).
:::

Yöntem @alg:inv-oblique-projection ile verilir. $n \times n$ boyutlu bir matrisin bir tersini gerektirir; bu yaklaşık $n^3$ işlemdir. Çarpım için de $mn^2$ işlem gerekir.

::: algorithm alg:inv-oblique-projection (W boyunca U üzerine izdüşüm)
1. $U$'nun tabanını ve ardından $W$'nin tabanını $M$'nin sütunları olarak yazın
2. $M^{-1}$'i hesaplayın
3. $M$ tekilse durun: $U$ ve $W$ tümleyen değildir
4. her $i, j = 1, \dots, n$ için:
5. | $p_{ij}$, $l = 1, \dots, m$ üzerinden $m_{il} (M^{-1})_{lj}$ terimlerinin toplamı olsun
6. $P$'yi döndürün
:::

```go file=examples/A2/proj/oblique.go region=oblique
p := make(Matrix, n)
for i := 0; i < n; i++ {
    p[i] = make([]float64, n)
    for j := 0; j < n; j++ {
        s := 0.0
        for l := 0; l < k; l++ { // only the coordinates along U survive
            s += m[i][l] * inv[l][j]
        }
        p[i][j] = s
    }
}
return p, nil
```

$\mathbb{R}^n$ içinde $W = U^\perp$ olduğunda izdüşüm, A1'deki ortogonal izdüşümdür (@def:orthogonal-projection). Matrisi $P$, $P^2 = P$ ve $P^{\mathsf T} = P$ eşitliklerini sağlar (A1, @prop:orth-projection-matrix). İkinci eşitlik, ortogonal izdüşümleri diğerlerinden ayırır.

::: proposition prop:inv-orthogonal-case (Ortogonal izdüşümler) {lean="none: this library has no matrix form of an orthogonal projection on R to the n yet, and the proof needs the orthogonal decomposition of R to the n"}
$\mathbb{R}^n$ üzerinde $P^2 = P$ olan bir $P$ izdüşüm matrisi, ancak ve ancak $P^{\mathsf T} = P$ ise kendi görüntüsü üzerine ortogonal izdüşümdür.
:::

::: proof
$U = \operatorname{im} P$ ve $W = \ker P$ olsun. $P^{\mathsf T} = P$ olsun. $U$ içindeki $x = Pa$ ve $W$ içindeki $y$ için $x \cdot y = Pa \cdot y = a \cdot P^{\mathsf T} y = a \cdot Py = 0$ olur. Bu yüzden $W \subseteq U^\perp$ olur. İkisinin de boyutu $n - \dim U$'dur, bu yüzden $W = U^\perp$ olur. Şimdi $W = U^\perp$ olsun. Herhangi $x$ ve $y$ için $y - Py$ vektörü $W$ içindedir, bu yüzden $Px$'e ortogonaldir. Böylece $Px \cdot y = Px \cdot Py$ olur. Sağ taraf $x$ ile $y$ yer değiştirince değişmez, bu yüzden bütün $x, y$ için $Px \cdot y = x \cdot Py$ olur ve $P^{\mathsf T} = P$ çıkar.
:::

::: pitfall pit:inv-longer (Bir izdüşüm bir vektörü uzatabilir)
Bir ortogonal izdüşüm bir vektörü hiçbir zaman uzatmaz: $\|v\|^2 = \|Pv\|^2 + \|v - Pv\|^2$. Eğik bir izdüşüm uzatabilir. @ex:inv-oblique-plane içindeki $P$ ile $v = (0, 1)$ vektörünün uzunluğu $1$'dir ama $Pv = (-2, 0)$ vektörünün uzunluğu $2$'dir. $W$, $U$'ya yaklaştığında $P$'nin elemanları sınırsız büyür.
:::

::: figure fig:inv-oblique-projection {fig=a2-inv-oblique-projection width=0.95}
(a) $W$ boyunca $U$ üzerine izdüşüm, $v$'yi $W$'ye paralel olarak taşır. (b) Ortogonal izdüşüm, $v$'yi $U$'ya dik açıyla taşır. Aynı $v$'nin iki görüntüsü farklıdır.
:::

Birçok alt uzayın direkt toplamı da aynı biçimde birçok izdüşüm verir.

::: proposition prop:inv-projection-family (Bir izdüşüm ailesi) {lean="none: Mathlib has internal direct sums, but not the family of projections of a direct sum with these three properties"}
$V = V_1 \oplus \dots \oplus V_k$ olsun ve $P_j$ her vektörü $V_j$ içindeki parçasına götürsün. O zaman her $P_j$, görüntüsü $V_j$ olan bir izdüşümdür; $i \neq j$ için $P_i P_j = 0$ olur ve $P_1 + \dots + P_k = I$ olur.
:::

::: proof
$P_j$, diğer alt uzayların toplamı $W_j$ boyunca $V_j$ üzerine izdüşümdür ve test 2 gereğince $V = V_j \oplus W_j$ olur. Bu yüzden @thm:inv-projection-correspondence gereğince $P_j$, görüntüsü $V_j$ olan bir izdüşümdür. $i \neq j$ için $P_j v$, $V_j \subseteq W_i$ içindedir, bu yüzden $P_i P_j v = 0$ olur. Son olarak $v = P_1 v + \dots + P_k v$, $v$'nin ayrışımıdır.
:::

Karşıt da geçerlidir: $i \neq j$ için $P_i P_j = 0$ olan ve toplamı $I$ olan izdüşümler, görüntülerinin direkt toplamını verir (@exr:inv-projection-family).

::: check chk:inv-projections
$P = \begin{bmatrix} 1 & 1 \\ 0 & 0 \end{bmatrix}$ bir izdüşüm müdür? Öyleyse, hangi doğru üzerine ve hangi doğru boyunca izdüşümdür? Bu bir ortogonal izdüşüm müdür?
:::
