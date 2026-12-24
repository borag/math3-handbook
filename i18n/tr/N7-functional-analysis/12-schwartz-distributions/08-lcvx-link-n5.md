---
title: "Bağlantı: bir Fréchet uzayı olarak holomorf fonksiyonlar"
source: content/N7-functional-analysis/12-schwartz-distributions/08-lcvx-link-n5.md
source_hash: "0f268aaf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım N5'i kullanır. N5, Bölüm 10, açık bir küme üzerindeki holomorf fonksiyonlara bir metrik verdi ve Montel teoremini ispatladı. Burada o uzay, normu olmayan bir Fréchet uzayı olur. Bu kitapta başka hiçbir şey bu kısma bağlı değildir.

## Kompakt yakınsamanın yarı normları {#sec:lcvx-holomorphic link=N5}

$U \subseteq \mathbb{C}$ boş olmayan açık bir küme olsun ve $H(U)$, N5'teki gibi, $U$ üzerindeki holomorf fonksiyonların uzayı olsun. $(K_n)$, $U$'nun bir tükenişi (@def:rmt-exhaustion) olsun: her $K_n$ kompakttır ve $K_{n+1}$'in iç kısmındadır, birleşim de $U$'dur. O zaman $U$'nun her kompakt alt kümesi bir $K_n$'nin içindedir. Şöyle tanımlayalım:
$$ p_n(f) = \sup_{z \in K_n} |f(z)| \qquad (f \in H(U)) . $$
Her $p_n$ bir yarı normdur ve aile ayırıcıdır. @def:cif-locally-uniform gereğince, her $n$ için $p_n(f_k - f) \to 0$ olması, ancak ve ancak $U$ üzerinde yerel düzgün olarak $f_k \to f$ ise geçerlidir.

::: proposition prop:lcvx-holomorphic-frechet (Holomorf fonksiyonlar bir Fréchet uzayı oluşturur) {lean="none: Mathlib has no theorem of Montel for holomorphic functions and no metric on their space"}
$U \subseteq \mathbb{C}$ boş olmayan açık bir küme, $H(U)$ ve $p_n$ yukarıdaki gibi olsun.

1. $p_n$ yarı normlarıyla $H(U)$ bir Fréchet uzayıdır. @eq:lcvx-metric metriği, N5'in @eq:rmt-metric metriğidir.
2. $B \subseteq H(U)$ kapalı olsun ve her $p_n$'nin $B$ üzerinde sınırlı olması anlamında sınırlı olsun. O zaman $B$ kompakttır.
3. $H(U)$ üzerinde hiçbir norm onun topolojisini vermez.
:::

::: proof
Madde 1. İki metriğin formülü aynıdır. Her $n$ için $p_n(f_k - f_j) \to 0$ olsun. O zaman $(f_k)$, her $K_n$ üzerinde düzgün olarak, dolayısıyla $U$ üzerinde yerel düzgün olarak bir $f$ fonksiyonuna yakınsar. Weierstrass teoremi (@thm:cif-weierstrass) gereğince $f$ holomorftur, dolayısıyla $f \in H(U)$ ve $H(U)$'da $f_k \to f$ olur.

Madde 2. $B$ kümesi yerel sınırlıdır. Montel teoremi (@thm:rmt-montel) gereğince $B$'deki her dizinin yerel düzgün yakınsayan bir alt dizisi vardır ve $B$ kapalı olduğundan limiti $B$ içindedir. $H(U)$ metrik uzayında bu, $B$'nin kompakt olduğu anlamına gelir.

Madde 3. Bir $\lVert \cdot \rVert$ normunun topolojiyi verdiğini varsayın. Her $p_n$ ona göre süreklidir, dolayısıyla @prop:lcvx-continuity gereğince $p_n \le C_n \lVert \cdot \rVert$ olur. Demek ki normun kapalı birim yuvarı sınırlı ve kapalıdır ve 2. madde gereğince kompakttır. O zaman @cor:nsp-compact-ball gereğince $H(U)$ sonlu boyutludur. Ama $1, z, z^2, \ldots$ fonksiyonları $H(U)$'da doğrusal bağımsızdır.
:::

Demek ki $H(U)$, N5, Bölüm 10'un haber verdiği gibi, @eq:rmt-metric metriğiyle bir Fréchet uzayıdır.

## Montel uzayları {#sec:lcvx-montel link=N5}

Kapalı ve sınırlı her kümesi kompakt olan bir Fréchet uzayına Montel uzayı denir. 2\. madde $H(U)$'nun böyle bir uzay olduğunu söyler. @cor:nsp-compact-ball gereğince sonsuz boyutlu bir normlu uzay hiçbir zaman böyle değildir ve 3. maddenin nedeni budur.

::: check chk:lcvx-link-n5
1. $U = \mathbb{C}$ ve $K_n = \{ |z| \le n \}$ için $p_n(e^z)$ ve $p_n(z^k)$'yi bulun.
2. $\{ z^k : k \ge 1 \}$ kümesi $H(\mathbb{C})$'de sınırlı mıdır? $D$ birim diski için $H(D)$'de sınırlı mıdır?
3. $f_k(z) = z^k$, $H(D)$'de yakınsar mı? Limiti bulun.
:::
