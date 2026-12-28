---
title: Çapraz oran
source: content/N5-complex-analysis/09-conformal/03-conf-cross-ratio.md
source_hash: "f98e2298"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir Möbius dönüşümünün dört karmaşık katsayısı vardır ve bunlar ortak bir çarpan farkıyla belirlidir. Yani üç serbest karmaşık parametresi vardır ve onun üç noktanın görüntüleriyle belirlenmesini bekleriz. Bu kısım bunu ispatlar ve ispat, Möbius dönüşümlerinin değiştirmediği bir sayı verir.

## Üç nokta

$z_1, z_2, z_3 \in \hat{\mathbb{C}}$ farklı noktalar olsun. O zaman
$$ S(z) = \frac{(z - z_1)(z_2 - z_3)}{(z - z_3)(z_2 - z_1)} $$ {#eq:conf-to-zero-one-inf}
dönüşümü, $S(z_1) = 0$, $S(z_2) = 1$ ve $S(z_3) = \infty$ olan bir Möbius dönüşümüdür. Determinantı $(z_2 - z_3)(z_2 - z_1)(z_1 - z_3) \ne 0$ olur. Noktalardan biri $\infty$ ise, onu içeren iki çarpanı atarız: $z_3 = \infty$ için dönüşüm $S(z) = \frac{z - z_1}{z_2 - z_1}$, $z_1 = \infty$ için $S(z) = \frac{z_2 - z_3}{z - z_3}$ olur.

::: proposition prop:conf-three-points (Üç nokta bir Möbius dönüşümünü belirler) {lean="none: needs a matrix for each triple of points of the extended plane with several cases for infinity; the proof is long"}
$z_1, z_2, z_3$ noktaları $\hat{\mathbb{C}}$ içinde farklı, $w_1, w_2, w_3$ noktaları da $\hat{\mathbb{C}}$ içinde farklı olsun. $j = 1, 2, 3$ için $T(z_j) = w_j$ olan tek bir $T$ Möbius dönüşümü vardır.
:::

::: proof
$S$, $z_1, z_2, z_3$ için @eq:conf-to-zero-one-inf dönüşümü, $R$ de $w_1, w_2, w_3$ için aynı dönüşüm olsun. O zaman $T = R^{-1} \circ S$ dönüşümü $z_j$'yi $w_j$'ye gönderir. Teklik için $T$, $0$, $1$ ve $\infty$'u sabit bırakan bir Möbius dönüşümü olsun. $T(\infty) = \infty$ olduğundan $c = 0$ olur. $T(0) = 0$ olduğundan $b = 0$ olur. O zaman $T(z) = \frac{a}{d} z$ olur ve $T(1) = 1$ koşulu $a = d$ verir, yani $T$ birim dönüşümdür. $T_1$ ve $T_2$ ikisi de $z_j$'yi $w_j$'ye gönderirse, $R \circ T_2^{-1} \circ T_1 \circ S^{-1}$ dönüşümü $0$, $1$ ve $\infty$'u sabit bırakır, dolayısıyla $T_1 = T_2$ olur.
:::

İspat bir algoritmadır. @thm:conf-mobius-group içindeki matrislerle, bir ters alma ve $2 \times 2$ matrislerin bir çarpımı yeter.

::: algorithm alg:conf-three-points (Üç nokta çiftinden geçen Möbius dönüşümü)
1. girdi: $\hat{\mathbb{C}}$ içinde farklı $z_1, z_2, z_3$ ve farklı $w_1, w_2, w_3$
2. $S$, $z_1, z_2, z_3$ için @eq:conf-to-zero-one-inf matrisi olsun; $\infty$ içeren çarpanlar atılır
3. $R$, $w_1, w_2, w_3$ için aynı matris olsun
4. $R^{-1} S$ matrisini döndürün
:::

Go dilinde üç adım üç satırdır. Program sonucu ayrıca çapraz oranla ve bir çemberin görüntüsüyle kontrol eder.

```go file=examples/N5/mobius/mobius.go region=three
s := ToZeroOneInf(z1, z2, z3)
t := ToZeroOneInf(w1, w2, w3)
return t.Inverse().Compose(s)
```

## Çapraz oran

::: definition def:conf-cross-ratio (Çapraz oran)
$z_1, z_2, z_3 \in \hat{\mathbb{C}}$ farklı olsun ve $z \in \hat{\mathbb{C}}$ olsun. $S$, $z_1, z_2, z_3$'ü $0, 1, \infty$'a gönderen @eq:conf-to-zero-one-inf Möbius dönüşümü olmak üzere $S(z)$ değerine $(z, z_1, z_2, z_3)$ **çapraz oran**ı (cross-ratio) denir. $z, z_1, z_2, z_3 \in \mathbb{C}$ için
$$ (z, z_1, z_2, z_3) = \frac{z - z_1}{z - z_3} : \frac{z_2 - z_1}{z_2 - z_3} . $$ {#eq:conf-cross-ratio}
:::

::: lean def:conf-cross-ratio
:::

Kitaplar dört noktayı farklı sırayla dizer. @def:conf-cross-ratio değeri, $z_1, z_2, z_3$'ü $0, 1, \infty$'a gönderen dönüşüm altında $z$'nin görüntüsüdür ve her başka sıra, birbiriyle ilişkili altı değerden birini verir.

::: theorem thm:conf-cross-ratio (Çapraz oranın değişmezliği) {lean="none: this library has only part 1 for points and images that are not infinity"}
$z_1, z_2, z_3 \in \hat{\mathbb{C}}$ farklı olsun ve $z \in \hat{\mathbb{C}}$ olsun.

1. Her $T$ Möbius dönüşümü için $(T z, T z_1, T z_2, T z_3) = (z, z_1, z_2, z_3)$ olur.
2. $z$ noktası, ancak ve ancak $(z, z_1, z_2, z_3)$ gerçek ya da $\infty$ ise $z_1, z_2, z_3$'ten geçen $\hat{\mathbb{C}}$ içindeki çember üzerindedir.
:::

::: proof
1. $S$, $z_1, z_2, z_3$'ü $0, 1, \infty$'a göndersin. O zaman $S \circ T^{-1}$, $T z_1, T z_2, T z_3$'ü $0, 1, \infty$'a gönderir. @prop:conf-three-points içindeki tekliğe göre bu, $T z_j$ noktalarının çapraz oranını tanımlayan dönüşümdür. Onun $T z$ noktasındaki değeri $S(z)$'dir.
2. Üç farklı nokta $\hat{\mathbb{C}}$ içinde tek bir çember üzerinde bulunur ve $S$ bu $C$ çemberini $0$, $1$ ve $\infty$'dan geçen bir çembere dönüştürür (@thm:conf-circles). Bu çember $\mathbb{R} \cup \{\infty\}$ kümesidir. $S$ birebir örten olduğundan, ancak ve ancak $S(z) \in \mathbb{R} \cup \{\infty\}$ ise $z \in C$ olur.
:::

## Simetrik noktalar

Gerçek eksene göre yansıma $z$'yi $\bar z$'ye gönderir ve gerçek ekseni sabit bırakır. Çapraz oran bu yansımayı $\hat{\mathbb{C}}$ içindeki her çembere taşır.

::: definition def:conf-symmetric-points (Simetrik noktalar)
$C$, $\hat{\mathbb{C}}$ içinde $z_1, z_2, z_3$ farklı noktalarından geçen bir çember olsun. İki $z, z^*$ noktası şu eşitliği sağlıyorsa bu noktalara $C$'ye **göre simetrik** (symmetric with respect to) denir:
$$ (z^*, z_1, z_2, z_3) = \overline{(z, z_1, z_2, z_3)} . $$ {#eq:conf-symmetric}
:::

::: lean def:conf-symmetric-points
:::

$C = \mathbb{R} \cup \{\infty\}$ için $z_1, z_2, z_3 = 0, 1, \infty$ alın. O zaman çapraz oran birim dönüşümdür ve $z^* = \bar z$ olur. Genel olarak $S$, $C$'yi $\mathbb{R} \cup \{\infty\}$'ye dönüştürür ve $z, z^*$ ancak ve ancak $S(z^*) = \overline{S(z)}$ ise simetriktir. Tanım üç noktanın seçimine bağlı değildir, çünkü başka bir seçim $S$'yi, $\mathbb{R} \cup \{\infty\}$'yi sabit bırakan bir Möbius dönüşümüyle değiştirir ve böyle bir dönüşümün matrisi @prop:conf-three-points gereğince gerçektir. Merkezi $c$ ve yarıçapı $R$ olan bir çember için simetrik nokta şudur:
$$ z^* = c + \frac{R^2}{\overline{z - c}} , \qquad c^* = \infty . $$ {#eq:conf-symmetric-circle}
Yani $z^*$ noktası, $c$'den çıkıp $z$'den geçen ışın üzerindedir ve $|z^* - c| = R^2/|z - c|$ uzaklığındadır. Bu, temel geometrideki çembere göre evirmedir. @eq:conf-symmetric-circle ifadesini ispatlamak için, $C$ üzerindeki noktalar için $\bar z_j = \bar c + \frac{R^2}{z_j - c} = V(z_j)$ olduğuna dikkat edin; burada $V$, $V(w) = \bar c + \frac{R^2}{w - c}$ Möbius dönüşümüdür. @thm:conf-cross-ratio gereğince
$$ \overline{(z, z_1, z_2, z_3)} = (\bar z, V z_1, V z_2, V z_3) = (V^{-1} \bar z, z_1, z_2, z_3) , $$
olur, dolayısıyla $z^* = V^{-1}(\bar z)$, yani $\bar c + \frac{R^2}{z^* - c} = \bar z$ olur. Bu, @eq:conf-symmetric-circle ifadesidir.

::: theorem thm:conf-symmetry (Simetri ilkesi)
$T$ bir Möbius dönüşümü olsun ve $z$ ile $z^*$, $\hat{\mathbb{C}}$ içindeki bir $C$ çemberine göre simetrik olsun. O zaman $T z$ ve $T z^*$, $T(C)$ çemberine göre simetriktir.
:::

::: proof
$T(C)$ çemberi $T z_1, T z_2, T z_3$ noktalarından geçer. @thm:conf-cross-ratio gereğince $(T z^*, T z_1, T z_2, T z_3) = (z^*, z_1, z_2, z_3)$ olur ve bu, $(z, z_1, z_2, z_3) = (T z, T z_1, T z_2, T z_3)$ değerinin eşleniğidir.
:::

::: lean thm:conf-symmetry
:::

Simetrik noktaların çapraz oranı kullanmayan bir resmi vardır. $C$ üzerinde olmayan iki $z \ne z^*$ noktası, ancak ve ancak $z$ ve $z^*$'dan geçen her çember $C$'yi dik keserse $C$'ye göre simetriktir (@exr:conf-symmetry-orthogonal). @fig:conf-symmetric birim çember için böyle çemberleri gösteriyor.

::: figure fig:conf-symmetric {fig=n5-conf-symmetric width=0.48}
Birim çember, $z = 0.5 + 0.25i$ noktası ve onun simetrik noktası $z^* = z/|z|^2 = 1.6 + 0.8i$. $z$ ve $z^*$'dan geçen üç çember ve ikisinden geçen doğru, birim çemberi dik keser. Merkezi $m$ ve yarıçapı $\rho$ olan bir çember, ancak ve ancak $|m|^2 = 1 + \rho^2$ ise birim çemberi dik keser.
:::

Simetri ilkesi Möbius dönüşümlerini çabuk bulur. Üst yarı düzlemi birim diske dönüştüren bir dönüşüm $a$'yı $0$'a göndersin. O zaman $a$'nın gerçek eksene göre simetrik noktası $\bar a$'yı, $0$'ın birim çembere göre simetrik noktası $\infty$'a gönderir. Yani dönüşüm $T(z) = k \frac{z - a}{z - \bar a}$ olur ve $|T(0)| = 1$ koşulu $|k| = 1$ verir.

::: check chk:conf-cross-ratio
1. $1, 0, -1$ noktalarını $0, i, \infty$'a gönderen Möbius dönüşümünü bulun.
2. $(i, 1, -1, -i)$ değerini hesaplayın ve buna bakarak dört noktanın bir çember üzerinde olup olmadığına karar verin.
3. $3$ noktasının $|z - 1| = 1$ çemberine göre simetrik noktasını bulun.
:::
