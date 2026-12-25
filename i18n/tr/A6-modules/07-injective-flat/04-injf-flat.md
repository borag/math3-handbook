---
title: Düz modüller
source: content/A6-modules/07-injective-flat/04-injf-flat.md
source_hash: "9350e71b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tensör çarpımı birebir dönüşümleri korur

Bölüm 5, $\mathbb{Z} \xrightarrow{2} \mathbb{Z}$ birebir dönüşümünün $\mathbb{Z}/2$ ile tensör çarpımını aldı (@fig:tnsm-not-left-exact). Sonuç, $\mathbb{Z}/2$ üzerinde 2 ile çarpmadır. Bu, sıfır dönüşümdür ve birebir değildir. Aynı dönüşüm $\mathbb{Q}$ ile tensörlenince $\mathbb{Q}$ üzerinde 2 ile çarpma olur ve bu birebirdir. $\mathbb{Z}^n$ ile tensörlenince $\mathbb{Z}^n$ üzerinde 2 ile çarpma olur ve bu da birebirdir. @fig:injf-flat ilk iki durumu gösteriyor.

::: definition def:injf-flat (Düz modül)
$R$ bir halka olsun. Sağ $R$-modüllerinin her birebir doğrusal dönüşümü $f: A \to B$ için $f \otimes 1: A \otimes_R N \to B \otimes_R N$ dönüşümü birebir ise, sol $R$-modül $N$'ye **düz modül** (flat module) denir.
:::

::: lean def:injf-flat
:::

@thm:tnsm-right-exact gereğince, $N$ ancak ve ancak $- \otimes_R N$ her kısa tam diziyi bir kısa tam diziye götürüyorsa düzdür.

::: figure fig:injf-flat {fig=a6-injf-flat width=0.9}
$\mathbb{Z} \xrightarrow{2} \mathbb{Z}$ birebir dönüşümünün tensörlendikten sonraki hâli. Üstte: $\mathbb{Q}$ ile $\mathbb{Q} \xrightarrow{2} \mathbb{Q}$ olur ve farklı noktalar farklı kalır. Altta: $\mathbb{Z}/2$ ile sıfır dönüşüm $\mathbb{Z}/2 \to \mathbb{Z}/2$ olur. Bu dönüşüm $1 \otimes 1$'i $2 \otimes 1 = 1 \otimes 2 = 0$'a götürür.
:::

::: proposition prop:injf-projective-flat (Projektif modüller düzdür)
$R$ bir halka olsun.

1. $R$ sol $R$-modülü düzdür.
2. Sol $R$-modüllerin bir $\bigoplus_j N_j$ direkt toplamı ancak ve ancak her $N_j$ düz ise düzdür.
3. Her serbest modül ve her projektif modül düzdür.
:::

::: proof
1. @prop:tnsm-unit gereğince $A \otimes_R R \cong A$ izomorfizması $a \otimes r \mapsto ar$ ile verilir. $f(a) r = f(ar)$ olduğundan bu izomorfizma $f \otimes 1$'i $f$'ye çevirir.

2. @prop:tnsm-direct-sums gereğince $A \otimes \bigoplus_j N_j \cong \bigoplus_j (A \otimes N_j)$ olur ve bu izomorfizma $f \otimes 1$'i her koordinatta etki eden $(f \otimes 1_{N_j})_j$ dönüşümüne çevirir. Böyle bir dönüşüm ancak ve ancak her koordinattaki dönüşüm birebir ise birebirdir.

3. Serbest modül, $R$'nin kopyalarının direkt toplamıdır. Projektif modül ise serbest bir modülün toplam terimidir (@thm:proj-equivalent). 1 ile 2'yi uygulayın.
:::

::: lean prop:injf-projective-flat
:::

## Esas ideal bölgesi üzerinde düz modüller

$R$ bir tamlık bölgesi, $N$ bir $R$-modül olsun ve $r \neq 0$, $n \neq 0$ için $rn = 0$ olsun. $r$ ile çarpma $R$ üzerinde birebirdir. $N$ ile tensörlenince $N$ üzerinde $r$ ile çarpma olur ve bu dönüşüm $n$'yi sıfırlar. Yani bir bölge üzerinde düz bir modülün burulma elemanı yoktur. Bu, $\mathbb{Z}/2$'yi açıklar. $\mathbb{Q}$'nun düz olduğunu göstermek için sonlu üreteçli alt modüllere indirgeriz.

::: lemma lem:injf-finite (Sonlu üreteçli parçalardan düzlük) {lean="none: the proof needs that each element of a tensor product comes from a finitely generated submodule, a flatness lemma that Mathlib does not have in this form"}
$N$ bir sol $R$-modül olsun ve $N$'nin her sonlu üreteçli alt modülü, $N$'nin düz bir alt modülü içinde yer alsın. O zaman $N$ düzdür.
:::

::: proof
$f: A \to B$ birebir olsun ve $A \otimes N$ içinde $u = \sum_i a_i \otimes n_i$ için $(f \otimes 1)(u) = 0$ olsun. @def:tnsm-tensor-product içindeki gibi $B \otimes N = F/K$ yazın. O zaman $\sum_i [f(a_i), n_i] \in K$ olur, yani bu, @eq:tnsm-relations üreteçlerinin sonlu bir tam sayı kombinasyonudur. Bu üreteçlerde $N$'nin yalnızca sonlu sayıda elemanı bulunur. $N'$, bunları ve $n_i$'leri içeren düz bir alt modül olsun. Aynı üreteçler $B \otimes N'$ için $K'$ alt grubunda yer alır. Böylece $B \otimes N'$ içinde $\sum_i f(a_i) \otimes n_i = 0$ olur. $N'$ düz olduğundan $u' = \sum_i a_i \otimes n_i$, $A \otimes N'$ içinde $0$'dır. İçerme ile verilen $A \otimes N' \to A \otimes N$ dönüşümü $u'$'yü $u$'ya götürür, dolayısıyla $u = 0$ olur.
:::

::: theorem thm:injf-flat-torsion-free (Düz olmak burulmasız olmaktır)
$R$ bir tamlık bölgesi ve $N$ bir $R$-modül olsun.

1. $N$ düz ise $N$'nin $0$ dışında burulma elemanı yoktur.
2. $R$ bir esas ideal bölgesi ise ve $N$'nin $0$ dışında burulma elemanı yoksa $N$ düzdür.
:::

::: proof
Birinci madde yukarıdaki argümandır. İkinci madde için $N_0$, $N$'nin sonlu üreteçli bir alt modülü olsun. $N_0$ sonlu üreteçlidir ve burulması yoktur, bu yüzden @cor:snf-torsion-free gereğince serbesttir ve @prop:injf-projective-flat gereğince düzdür. @lem:injf-finite uygulanırsa ($N' = N_0$ alınarak) $N$ düzdür.
:::

::: lean thm:injf-flat-torsion-free
:::

::: proposition prop:injf-q-not-projective (Rasyonel sayılar düzdür, projektif değildir)
$\mathbb{Z}$ üzerinde $\mathbb{Q}$ grubu düzdür ve injektiftir, ama projektif değildir.
:::

::: proof
$\mathbb{Q}$'nun burulması yoktur, bu yüzden @thm:injf-flat-torsion-free gereğince düzdür. Ayrıca bölünebilirdir, bu yüzden injektiftir (@ex:injf-divisible-groups). $\mathbb{Q}$'nun projektif olduğunu varsayalım. @thm:proj-equivalent gereğince, $(e_k)$ tabanlı serbest bir $F$ grubunun toplam terimidir. Bir $F \to \mathbb{Z}$ koordinat fonksiyonu, $\mathbb{Q}$ üzerinde sıfırdan farklıdır ve bu, sıfırdan farklı bir $\mathbb{Q} \to \mathbb{Z}$ homomorfizması verir. Ama $\operatorname{Hom}(\mathbb{Q}, \mathbb{Z}) = 0$'dır (@ex:injf-first).
:::

::: lean prop:injf-q-not-projective
:::

@exr:proj-q-not-projective ikinci bir ispat vermişti. @thm:injf-flat-torsion-free gereğince tam sayı dizilerinin $\mathbb{Z}^{\mathbb{N}}$ grubu da düzdür. Bu grup serbest değildir (@thm:pidm-baer-specker), dolayısıyla projektif de değildir (@sec:injf-table).

## Karakter modülü testi

Düz ve injektif modüller karakterlerle bağlanır. $R$ değişmeli bir halka ve $N$ bir $R$-modül ise karakter modülü $N^+$, $(r\varphi)(n) = \varphi(rn)$ ile bir $R$-modüldür.

::: proposition prop:injf-lambek (Karakter modülü testi)
$R$ değişmeli bir halka ve $N$ bir $R$-modül olsun. O zaman $N$ ancak ve ancak $N^+$ injektif bir $R$-modülü ise düzdür.
:::

::: proof
$f: A \to B$ birebir olsun. $R$ değişmeli olduğundan $a \otimes n \mapsto n \otimes a$, iki yönde de uygulanan @thm:tnsm-universal gereğince bir $A \otimes N \cong N \otimes A$ izomorfizmasıdır ve $f \otimes 1$'i $1 \otimes f$'ye çevirir. @thm:hadj-adjunction teoremini $S = \mathbb{Z}$, $N$ çift modülü ve $P = \mathbb{Q}/\mathbb{Z}$ ile uygulayın:
$$ (N \otimes_R A)^+ = \operatorname{Hom}_{\mathbb{Z}}(N \otimes_R A, \mathbb{Q}/\mathbb{Z}) \cong \operatorname{Hom}_R(A, N^+) . $$
O teoremin 3. maddesi gereğince bu izomorfizmalar $(1 \otimes f)^+$'yı $f^*: \operatorname{Hom}_R(B, N^+) \to \operatorname{Hom}_R(A, N^+)$'a çevirir. @prop:injf-character önermesinin 2. maddesi gereğince $1 \otimes f$ ancak ve ancak $(1 \otimes f)^+$ örten ise, yani $f^*$ örten ise birebirdir. Demek ki $1 \otimes f$ her birebir $f$ için ancak ve ancak her $f^*$ örten ise, yani $N^+$ injektif ise birebirdir.
:::

::: lean prop:injf-lambek
:::

$N = \mathbb{Z}$ için $N^+ = \mathbb{Q}/\mathbb{Z}$ injektiftir ve $\mathbb{Z}$ düzdür. $N = \mathbb{Z}/n$ için $N^+ \cong \mathbb{Z}/n$ injektif değildir ve $\mathbb{Z}/n$ düz değildir. $N = \mathbb{Q}$ için test, $\mathbb{Q}^+ = \operatorname{Hom}(\mathbb{Q}, \mathbb{Q}/\mathbb{Z})$ grubunun bölünebilir olduğunu söyler. Bunu doğrudan kontrol etmek de kolaydır: $\varphi \in \mathbb{Q}^+$ ve $n \geq 1$ için $\psi(x) = \varphi(x/n)$ dönüşümünde $n\psi = \varphi$ olur. Değişmeli olmayan bir halka için aynı ispat, bir sol modül $N$'nin ancak ve ancak sağ modül $N^+$ injektif ise düz olduğunu gösterir [@lambek1964].

::: check chk:injf-flat
1. $- \otimes (\mathbb{Z} \oplus \mathbb{Z}/3)$ üzerinde $f \otimes 1$ birebir olmayacak şekilde, değişmeli gruplar arasında birebir bir $f$ dönüşümü bulun.
2. $\mathbb{Z}[1/2]$, $\mathbb{Q}/\mathbb{Z}$ ve $\mathbb{Z}^3 \oplus \mathbb{Q}$ modüllerinden hangileri $\mathbb{Z}$ üzerinde düzdür?
3. $R = \mathbb{Z}/4$ üzerinde, $\mathbb{Z}/2 \to \mathbb{Z}/4$, $1 \mapsto 2$ birebir dönüşümünün $\mathbb{Z}/2$ ile tensör çarpımını alın. $\mathbb{Z}/2$, düz bir $\mathbb{Z}/4$-modülü müdür?
:::
