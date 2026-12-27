---
title: "Ortalama alma operatörü"
source: content/A8-representations-of-finite-groups/02-maschke/03-msk-averaging.md
source_hash: "8d22de62"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Maschke teoreminin ispatı, bir doğrusal dönüşümün $G$ üzerinden ortalamasını aldı. En basit ortalama, grup elemanlarının kendilerinin ortalamasıdır; bu, $k[G]$'nin bir elemanıdır.

::: definition def:msk-averaging (Ortalama alma elemanı ve ortalama alma operatörü)
$\operatorname{char} k$, $|G|$'yi bölmesin. $k[G]$'nin aşağıdaki elemanına **ortalama alma elemanı** (averaging element) denir:
$$ e = \frac{1}{|G|} \sum_{g \in G} g . $$
Bu elemanın bir $V$ temsili üzerindeki etkisi olan $\rho(e) = \frac{1}{|G|}\sum_g \rho(g)$'ye **ortalama alma operatörü** (averaging operator) denir; buna Reynolds operatörü de denir.
:::

::: lean def:msk-averaging
:::

$e$ elemanı, @prop:msk-converse önermesindeki $N$ için $N/|G|$'dir. Üç özelliği vardır.

1. Her $h \in G$ için $he = e = eh$ olur, çünkü $g$, $G$'yi tararken $hg$ de $gh$ de tarar. Demek ki $e$, $k[G]$'nin her elemanıyla değişmelidir, yani $e$ merkezîdir.
2. $e^2 = e$ olur, dolayısıyla $e$ bir idempotent elemandır (A4, @def:rng-idempotent): $e^2 = \frac{1}{|G|}\sum_h he = \frac{1}{|G|} \cdot |G|e = e$.
3. $\rho(e)$, $V$'nin $V^G$ değişmez vektörleri üzerine bir izdüşümüdür (@def:rgal-invariants) ve bir örgüleyen dönüşümdür. Gerçekten, $\rho(h)\rho(e)v = \rho(he)v = \rho(e)v$ olur, dolayısıyla $\rho(e)$, $V$'yi $V^G$'nin içine götürür. $v \in V^G$ için her $\rho(g)v$ terimi $v$'dir, dolayısıyla $\rho(e)v = v$ olur. $e$ merkezî olduğundan $\rho(e)$ her $\rho(h)$ ile değişmelidir.

Demek ki $V = V^G \oplus \ker\rho(e)$ olur ve iki parça da alt temsildir. Bu, $\bar{\pi} = \rho(e)$ alınarak, $V^G$ alt temsili için Maschke teoremidir.

::: example ex:msk-permutation-average (Yörünge toplamları)
$G$ sonlu bir $X$ kümesi üzerinde etki etsin ve $V = k^X$ permütasyon temsili olsun. Yörüngesi $Gx$ ve sabitleyeni $G_x$ olan $x \in X$ için her $y \in Gx$, tam olarak $|G_x|$ tane $g$ elemanı için $gx$'tir. Demek ki
$$ \rho(e)e_x = \frac{1}{|G|}\sum_{g} e_{gx} = \frac{|G_x|}{|G|}\sum_{y \in Gx} e_y = \frac{1}{|Gx|}\sum_{y \in Gx} e_y . $$
Her $O$ yörüngesi için bir tane olan $\sum_{y \in O} e_y$ yörünge toplamlarının destekleri ayrıktır, dolayısıyla bunlar bağımsızdır ve $\rho(e)$'nin görüntüsünü gererler. Böylece $\dim V^G$, yörüngelerin sayısıdır.
:::

## Değişmezleri izlerle sayma

Bir izdüşümün izi rankıdır. $\rho(e)$'nin izini almak, $\dim V^G$ için $\operatorname{tr}\rho(g)$ sayıları cinsinden bir formül verir.

::: proposition prop:msk-invariants-dim (Değişmezlerin boyutu)
$k$'nin karakteristiği $0$ olsun ve $V$, $G$'nin $k$ üzerinde bir temsili olsun. O zaman
$$ \dim V^G = \frac{1}{|G|}\sum_{g \in G} \operatorname{tr}\rho(g) . $$ {#eq:msk-invariants-dim}
:::

::: proof
Üçüncü özellik gereğince $\rho(e)$, görüntüsü $V^G$ olan bir izdüşümdür. $V^G$'nin bir tabanı ile onun ardından gelen, $\ker\rho(e)$'nin bir tabanından oluşan bir tabanda matrisi köşegendir ve köşegeninde önce $\dim V^G$ tane bir, sonra sıfırlar vardır. Demek ki, $k$'nin bir elemanı olarak, $\operatorname{tr}\rho(e) = \dim V^G$ olur. İz doğrusaldır, dolayısıyla $\operatorname{tr}\rho(e) = \frac{1}{|G|}\sum_g \operatorname{tr}\rho(g)$ olur. Karakteristik $0$ iken $\dim V^G$ tam sayısı $k$'deki görüntüsüyle belirlenir.
:::

::: lean prop:msk-invariants-dim
:::

Karakteristik $p \nmid |G|$ iken aynı ispat formülü $k$'de bir eşitlik olarak verir, dolayısıyla $\dim V^G$'yi yalnızca $p$ modülünde verir. $g \mapsto \operatorname{tr}\rho(g)$ fonksiyonu $\rho$'nun karakteridir ve burada kitapta ilk kez ortaya çıkar. Bölüm 3, bu fonksiyonun $\mathbb{C}$ üzerinde $V$'yi denklik farkıyla belirlediğini gösterir.

Bir permütasyon temsili için $\operatorname{tr}\rho(g)$, $g$'nin sabit bıraktığı noktaların $|X^g|$ sayısıdır ve @ex:msk-permutation-average örneğine göre $\dim V^G$, yörüngelerin sayısıdır. Demek ki @eq:msk-invariants-dim şu eşitliğe dönüşür:
$$ |X/G| = \frac{1}{|G|}\sum_{g \in G} |X^g| , $$
Bu, Burnside lemmasıdır (A3, @thm:act-burnside).

::: example ex:msk-count-invariants (Üçgenin değişmezleri)
Üçgenin $V$ düzleminin $1, r, r^2, s_1, s_2, s_3$'teki izleri $2, -1, -1, 0, 0, 0$'dır. Bir Kronecker çarpımının izi, izlerin çarpımıdır; dolayısıyla $V \otimes V$'nin izleri $4, 1, 1, 0, 0, 0$, $V \otimes V \otimes V$'ninkiler $8, -1, -1, 0, 0, 0$'dır. @eq:msk-invariants-dim eşitliğinden şunlar çıkar:
$$ \dim V^G = \frac{2 - 1 - 1}{6} = 0, \qquad \dim(V \otimes V)^G = \frac{4 + 1 + 1}{6} = 1, \qquad \dim(V^{\otimes 3})^G = \frac{8 - 1 - 1}{6} = 1 . $$
$V \otimes V$'deki değişmez, düzlemin her simetrinin koruduğu iç çarpımından gelir.
:::

Aynı sayım örgüleyen dönüşümler için de işler. @thm:rgal-hom-invariants gereğince $\operatorname{Hom}_G(V, W) = \operatorname{Hom}(V, W)^G$ olur ve @exr:rgal-dual-tensor-hom alıştırmasına göre $g$'nin $\operatorname{Hom}(V, W)$ üzerindeki izi $\operatorname{tr}\sigma(g) \operatorname{tr}\rho(g^{-1})$'dir. Demek ki karakteristik $0$ iken
$$ \dim\operatorname{Hom}_G(V, W) = \frac{1}{|G|}\sum_{g \in G} \operatorname{tr}\sigma(g)\operatorname{tr}\rho(g^{-1}) . $$ {#eq:msk-hom-dim}
Üçgenin düzlemi için, Schur lemmasının $\mathbb{C}$ üzerinde indirgenemez bir temsil için öngördüğü gibi, $\dim\operatorname{End}_G(V) = (4 + 1 + 1)/6 = 1$ olur.

## Değişmezleri hesaplama

::: algorithm alg:msk-average (Ortalama alma operatörü)
Girdi: $\mathbb{Q}$ üzerinde ya da $p \nmid |G|$ olan $\mathbb{F}_p$ üzerinde, bütün $g \in G$ için $\rho(g)$ matrisleri. Çıktı: $\rho(e)$'nin matrisi.

1. $\rho(g)$ matrislerini toplayın.
2. Toplamı $1/|G|$ ile çarpın.
3. Sonucu döndürün. Sütunları $V^G$'yi gerer ve `Rank` bundan satır indirgemeyle $\dim V^G$'yi verir.
:::

Çıktı, $e$'nin üç özelliği gereğince doğrudur. Maliyet $|G|n^2$ toplama ve bir satır indirgemedir.

```go file=examples/A8/maschke/maschke.go region=average
e := zeros(n, n)
for _, M := range mats {
    for i := 0; i < n; i++ {
        for j := 0; j < n; j++ {
            e[i][j].Add(e[i][j], big.NewRat(int64(M[i][j]), 1))
        }
    }
}
for i := range e {
    for j := range e[i] {
        e[i][j] = norm(e[i][j].Mul(e[i][j], c), p)
    }
}
```

Testler, üçgenin düzlemi için $V$, $V \otimes V$ ve $V^{\otimes 3}$'ün matrislerini Kronecker çarpımlarıyla kurar ve $0, 1, 1$ ranklarını bulur. $\mathbb{F}_5$ ve $\mathbb{F}_7$ üzerinde de düzlemin ortalama alma matrisinin rankı $0$'dır. Dörtyüzlünün $6$ ayrıtı için rank $1$'dir. Testler ayrıca ayrıtlar için $\operatorname{Hom}(V, V)$ üzerindeki $g \mapsto \rho(g) \otimes \rho(g^{-1})^{\mathsf{T}}$ matrislerinin ortalamasını alır ve $\dim\operatorname{End}_G(V) = 3$ bulur; bunu @sec:msk-isotypic açıklar.

::: check chk:msk-averaging
1. $\operatorname{char} k = 0$ iken $S_3$'ün işaret temsili için $\rho(e)$'yi bulun.
2. $S_4$, $12$ tane $(i, P)$ ikilisi üzerinde etki etsin; burada $i \in \{1, 2, 3, 4\}$'tür ve $P$, $\{1, 2, 3, 4\}$'ü iki ikiliye ayırmanın $3$ yolundan biridir. $1$, $(1\ 2)$, $(1\ 2)(3\ 4)$, $(1\ 2\ 3)$ ve $(1\ 2\ 3\ 4)$'te sabit kalan ikililerin sayıları $12$, $2$, $0$, $0$ ve $0$'dır. Kaç yörünge vardır?
3. $\mathbb{C}$ üzerinde aşikâr olmayan her indirgenemez temsil için neden $\rho(e) = 0$ olur?
:::
