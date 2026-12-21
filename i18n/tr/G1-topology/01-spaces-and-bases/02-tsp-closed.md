---
title: Kapalı kümeler, kapanış ve iç
source: content/G1-topology/01-spaces-and-bases/02-tsp-closed.md
source_hash: "2733d8ab"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısımda $X$ bir topolojik uzaydır.

::: definition def:tsp-closed (Kapalı küme)
$X \setminus F$ açık olduğunda bir $F \subseteq X$ kümesine $X$'in bir **kapalı küme**si (closed set) denir. Bu durumda $F$'ye **kapalı** da deriz.
:::

::: lean def:tsp-closed
:::

De Morgan yasalarından, boş küme ve $X$ kapalıdır, kapalı kümelerin her kesişimi kapalıdır ve kapalı kümelerin her sonlu birleşimi kapalıdır. Bir küme, ayrık bir uzaydaki her küme gibi hem açık hem kapalı olabilir ya da $\mathbb{R}$ içindeki $[0, 1)$ gibi ikisi de olmayabilir. Sonlu tümleyenler topolojisinde kapalı kümeler $X$ ve sonlu kümelerdir.

::: definition def:tsp-closure (Kapanış)
Bir $A \subseteq X$ kümesinin **kapanış**ı (closure) $\overline{A}$, $A$'yı içeren bütün kapalı kümelerin kesişimidir.
:::

::: lean def:tsp-closure
:::

::: definition def:tsp-interior (İç)
$A$'nın **iç**i (interior) $\operatorname{int} A$, $A$'nın içinde kalan bütün açık kümelerin birleşimidir.
:::

::: lean def:tsp-interior
:::

::: definition def:tsp-boundary (Sınır)
$A$'nın **sınır**ı (boundary) $\partial A = \overline{A} \setminus \operatorname{int} A$ kümesidir.
:::

::: lean def:tsp-boundary
:::

Demek ki $\overline{A}$, $A$'yı içeren en küçük kapalı kümedir ve $\operatorname{int} A$, $A$'nın içinde kalan en büyük açık kümedir. Bir $F$ kümesi ancak ve ancak $\overline{F} = F$ ise kapalıdır, bir $U$ kümesi de ancak ve ancak $\operatorname{int} U = U$ ise açıktır. Tümleyen birini ötekine çevirir: $X \setminus \overline{A} = \operatorname{int}(X \setminus A)$, çünkü $A$'yı içeren bir $F$ kapalı kümesinin tümleyeni, $X \setminus A$ içinde kalan bir açık kümedir. @fig:tsp-closure-interior içindeki resim, düzlemin bir kümesi için bu üç kümeyi gösterir.

::: figure fig:tsp-closure-interior {fig=g1-tsp-closure-interior width=1.0}
$A$ kümesi, merkezinden kenarına bir yarık çıkarılmış açık daire, üstünde bir kıl ve bir $q$ noktasıdır. İçi, yarıklı dairedir. Kapanışı yarığı ve çemberi doldurur. Sınırı çember, yarık, kıl ve $q$'dur.
:::

::: definition def:tsp-limit-point (Yığılma noktası)
$x$'i içeren her açık küme $A$'nın $x$'ten başka bir noktasını içerdiğinde, bir $x \in X$ noktasına $A$'nın bir **yığılma noktası** (limit point) denir.
:::

::: lean def:tsp-limit-point
:::

::: proposition prop:tsp-closure-limit-points (Kapanış ve yığılma noktaları)
Bir $x$ noktası, ancak ve ancak $x$'i içeren her açık küme $A$ ile kesişiyorsa $\overline{A}$ içindedir. Dolayısıyla $\overline{A}$, $A$ ile yığılma noktalarının kümesinin birleşimidir.
:::

::: proof
$x$ noktası, ancak ve ancak $A$'yı içeren bir $F$ kapalı kümesi $x$'i içermiyorsa, yani $U = X \setminus F$ açık kümesi $x$'i içerip $A$ ile kesişmiyorsa $\overline{A}$ içinde değildir. Bu, ilk iddiayı ispatlar. $x \in A$ ise ya da $x$ bir yığılma noktası ise $x$'i içeren her açık küme $A$ ile kesişir. Tersine, $x \in \overline{A}$ ve $x \notin A$ ise $x$'i içeren her açık küme $A$ ile $x$'ten başka bir noktada kesişir.
:::

::: lean prop:tsp-closure-limit-points
:::

Bir metrik uzayda bu, @thm:mtop-closure-limits ile verilen sonuçtur. Aşikâr topolojide boş olmayan her kümenin kapanışı $X$'tir. Sierpiński uzayında $\overline{\{1\}} = \{0, 1\}$'dir, çünkü $0$'ı içeren tek açık küme bütün uzaydır; ayrıca $\overline{\{0\}} = \{0\}$'dır.

## Kapanış operatörü

::: definition def:tsp-kuratowski (Kuratowski kapanış operatörü)
Bir $X$ kümesi üzerinde bir **Kuratowski kapanış operatörü** (Kuratowski closure operator), her $A \subseteq X$ kümesini bir $c(A) \subseteq X$ kümesine gönderen ve her $A, B \subseteq X$ için şu dört özelliği sağlayan bir $c$ dönüşümüdür.

1. $c(\varnothing) = \varnothing$.
2. $A \subseteq c(A)$.
3. $c(c(A)) = c(A)$.
4. $c(A \cup B) = c(A) \cup c(B)$.
:::

::: lean def:tsp-kuratowski
:::

::: theorem thm:tsp-closure-axioms (Kapanış operatörleri ve topolojiler)
1. Her topolojik uzayda $A \mapsto \overline{A}$ dönüşümü bir Kuratowski kapanış operatörüdür.
2. $c$, $X$ üzerinde bir Kuratowski kapanış operatörü olsun. O zaman $c(F) = F$ koşulunu sağlayan $F$ kümeleri, $X$ üzerindeki tek bir topolojinin kapalı kümeleridir ve bu topolojideki kapanış $c$'dir.
:::

::: proof
Madde 1 için: boş küme kapalıdır, dolayısıyla kendi kapanışıdır. Özellik 2 tanım gereği sağlanır, özellik 3 de $\overline{A}$ kapalı olduğu için sağlanır. $A \subseteq B$ ise $B$'yi içeren her kapalı küme $A$'yı da içerir, bu yüzden $\overline{A} \subseteq \overline{B}$ olur. Buradan $\overline{A} \cup \overline{B} \subseteq \overline{A \cup B}$ çıkar. $\overline{A} \cup \overline{B}$ kümesi kapalıdır ve $A \cup B$'yi içerir; bu da öteki içermeyi verir.

Madde 2 için önce $c$ içermeleri korur: $A \subseteq B$ ise $c(B) = c(A \cup B) = c(A) \cup c(B) \supseteq c(A)$ olur. $\mathcal{F}$, $c(F) = F$ koşulunu sağlayan $F$ kümelerinin ailesi olsun. Bu aile özellik 1 gereğince $\varnothing$'yi, $X \subseteq c(X) \subseteq X$ olduğundan $X$'i içerir. Özellik 4 gereğince sonlu birleşimler altında kapalıdır. $F$, $\mathcal{F}$'nin $F_i$ üyelerinden oluşan bir ailenin kesişimi olsun. Her $i$ için $c(F) \subseteq c(F_i) = F_i$, dolayısıyla $c(F) \subseteq F$ olur; özellik 2 gereğince de $F \subseteq c(F)$ olur. De Morgan yasalarından, $\mathcal{F}$'nin üyelerinin tümleyenleri bir topoloji oluşturur ve $\mathcal{F}$ bu topolojinin kapalı kümeler ailesidir.

Bu topolojide $c(A)$ özellik 3 gereğince kapalıdır ve $A$'yı içerir, bu yüzden $\overline{A} \subseteq c(A)$ olur. $A$'yı içeren her kapalı $F$ için $c(A) \subseteq c(F) = F$ olur, dolayısıyla $c(A) \subseteq \overline{A}$. Kapanışı $c$ olan bir topolojinin kapalı kümeleri $c(F) = F$ koşulunu sağlayan kümelerdir, bu yüzden o topoloji bu topolojidir.
:::

::: lean thm:tsp-closure-axioms
:::

Demek ki bir topoloji açık kümeleriyle, kapalı kümeleriyle ya da kapanış operatörüyle verilebilir.

## On dört küme

$c(A) = \overline{A}$ ve $k(A) = X \setminus A$ yazalım ve dönüşümleri kelimeler olarak yazalım; örneğin $ck A = \overline{X \setminus A}$ olur. O zaman $\operatorname{int} A = kck A$ olur, çünkü $X \setminus \overline{X \setminus A} = \operatorname{int} A$.

::: theorem thm:tsp-fourteen (Kuratowski'nin on dört küme teoremi)
Bir topolojik uzayın bir $A$ kümesine herhangi bir sırayla ve herhangi bir sayıda uygulanan kapanış ve tümleyen, en çok 14 farklı küme verir. $\mathbb{R}$ içinde $A = (0, 1) \cup (1, 2) \cup \{3\} \cup ([4, 5] \cap \mathbb{Q})$ kümesi tam 14 küme verir.
:::

::: proof
İç için $i = kck$ yazalım. Önce, her açık $U$ için $cicU = cU$ olur. Gerçekten, $icU \subseteq cU$ olduğundan $cicU \subseteq ccU = cU$ olur. Ayrıca $U \subseteq cU$ olduğundan ve $i$ içermeleri koruduğundan $U = iU \subseteq icU$ olur, dolayısıyla $cU \subseteq cicU$. Her $B$ için $iB$ kümesi açıktır, bu yüzden $ciciB = ciB$ olur. $c$ ve $k$ cinsinden bu, $ckckckck = ckck$ demektir. İki tarafı $kB$'ye uygulayıp $kk B = B$ olduğunu kullanalım: buradan $ckckckc = ckc$ çıkar.

Ortaya çıkan her küme, $c$ ve $k$ harflerinden oluşan bir $w$ kelimesi için $wA$ biçimindedir. $kk$ birim dönüşüm olduğundan ve $cc = c$ olduğundan, $w$'yi harfleri sırayla değişene kadar kısaltabiliriz. Harfleri sırayla değişen, sekiz ya da daha fazla harfli bir kelime $ckckckc$ yedi harfini içerir ve bunun yerine $ckc$ yazarız. Geriye boş kelime, 1'den 6'ya kadar her uzunlukta harfleri sırayla değişen iki kelime ve $kckckck$ kalır. Bunlar 14 kelimedir.
:::

@fig:tsp-fourteen içindeki resim, teoremdeki $A$ kümesi için 14 kümeyi gösterir; @exr:tsp-fourteen-distinct alıştırması bunların farklı olduğunu ispatlar.

::: figure fig:tsp-fourteen {fig=g1-tsp-fourteen width=1.0}
Kuratowski'nin $A$ kümesinden kapanış $c$ ve tümleyen $k$ ile elde edilen on dört küme. Sol sütun $A$'dan, sağ sütun $kA$'dan başlar. Noktalı bir çubuk $(4, 5)$'in rasyonel noktalarını, kesik çizgili bir çubuk irrasyonel noktalarını, içi boş bir nokta da eksik bir noktayı gösterir.
:::

## Sonlu uzaylarda yörüngeler

Sonlu bir uzayda her $x$ noktasının en küçük bir açık kümesi $U_x$ vardır: $x$'i içeren sonlu sayıda açık kümenin kesişimi. @prop:tsp-closure-limit-points gereğince, ancak ve ancak $U_x$ kümesi $A$ ile kesişiyorsa $x \in \overline{A}$ olur. Bu yüzden kapanışı hesaplamak kolaydır, bir kümenin yörüngesini hesaplamak da öyle: yörünge, kapanış ve tümleyenin o kümeden ürettiği bütün kümelerin ailesidir.

::: algorithm alg:tsp-orbit (Bir kümenin kapanış ve tümleyen altındaki yörüngesi)
1. girdi: $U_x$ kümeleriyle verilen sonlu bir uzay ve bir $A$ kümesi
2. $A$'yı bir $L$ listesine koyun
3. $L$'nin her $B$ kümesi için, sırayla:
4. | $\overline{B} = \{ x : U_x \cap B \ne \varnothing \}$ ve $X \setminus B$ kümelerini hesaplayın; her biri $L$ içinde değilse onu $L$'nin sonuna ekleyin
5. $L$'yi döndürün
:::

@thm:tsp-fourteen gereğince listenin en çok 14 üyesi vardır. Go paketi, $0, \dots, n - 1$ noktalarından oluşan bir kümeyi bir sayının bitleri olarak saklar; böylece birleşim, bit düzeyinde “veya” işlemi olur. Döngü şudur:

```go file=examples/G1/finitetop/finitetop.go region=orbit
for i := 0; i < len(queue); i++ {
    for _, b := range [2]uint32{s.Closure(queue[i]), s.Complement(queue[i])} {
        if !contains(queue, b) {
            queue = append(queue, b)
        }
    }
}
```

@sec:tsp-bases kısmındaki sayımla birlikte program, altı nokta üzerindeki 209 527 topolojinin hepsini ve her birinin her kümesini tarar. $n \le 6$ nokta üzerinde en büyük yörüngenin $2n$ üyesi vardır. 14 kümelik bir yörüngesi olan ilk uzayın yedi noktası vardır (@exr:tsp-count-compute).

::: check chk:tsp-closed
1. Sierpiński uzayında $\{1\}$'in ve $\{0\}$'ın kapanışını, içini ve sınırını bulun.
2. $\partial A$'nın kapalı olduğunu ve $\partial A = \overline{A} \cap \overline{X \setminus A}$ olduğunu gösterin.
3. $\mathbb{R}$ içinde $\overline{\operatorname{int} A} \ne \overline{A}$ olan bir $A$ kümesi bulun.
:::
