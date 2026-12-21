---
title: Sayılabilirlik aksiyomları
source: content/G1-topology/06-countability-separation/01-sax-countability.md
source_hash: "95feb8e9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir metrik uzayda, bir $x$ noktası çevresindeki $B(x, 1/n)$ yuvarları sayılabilir bir komşuluk ailesi oluşturur ve $x$'in her komşuluğu bunlardan birini içerir. Metrik uzaylar üzerindeki birçok ispat bu aileyi kullanır. N3, diziler ve süreklilik için bunu yapmıştı. Bir topolojik uzayda böyle bir aile olmayabilir ve Bölüm 2, bu durumda dizilerin sürekliliği test etmeye yetmediğini göstermişti (@ex:tmap-cocountable).

::: definition def:sax-first-countable (Birinci sayılabilir uzay)
Bir $x$ noktasının komşuluklarından oluşan bir $\mathcal{B}_x$ ailesi için $x$'in her komşuluğu $\mathcal{B}_x$'in bir kümesini içeriyorsa $\mathcal{B}_x$ ailesine $x$ noktasında bir komşuluk tabanı denir. $X$ uzayında her noktanın sayılabilir bir komşuluk tabanı varsa $X$ uzayına **birinci sayılabilir uzay** (first countable space) denir.
:::

::: lean def:sax-first-countable
:::

::: definition def:sax-second-countable (İkinci sayılabilir uzay)
Topolojisinin sayılabilir bir tabanı olan uzaya **ikinci sayılabilir uzay** (second countable space) denir (@def:tsp-basis).
:::

::: lean def:sax-second-countable
:::

Bir metrik uzay, $B(x, 1/n)$ yuvarlarıyla birinci sayılabilirdir. $\mathbb{R}^n$ uzayı ikinci sayılabilirdir: merkezleri ve yarıçapları rasyonel olan yuvarlar sayılabilir bir taban oluşturur. İkinci sayılabilir bir uzayın alt uzayı da ikinci sayılabilirdir, çünkü sayılabilir bir tabanın $B \cap A$ izleri $A$ alt uzayının bir tabanını oluşturur (@def:spq-subspace).

N3, sayılabilir yoğun bir alt kümesi olan metrik uzaya ayrılabilir demişti (@def:mtop-separable). Aynı sözler her topolojik uzayda anlamlıdır: $\overline{D} = X$ ise $D \subseteq X$ kümesi yoğundur ve sayılabilir yoğun bir alt kümesi olan $X$ uzayı bir [[separable-space]] olur. Son sayılabilirlik özelliği kompaktlığı zayıflatır.

::: definition def:sax-lindelof (Lindelöf uzayı)
$X$ uzayının her açık örtüsünün sayılabilir bir alt örtüsü varsa $X$ uzayına **Lindelöf uzayı** (Lindelöf space) denir.
:::

::: lean def:sax-lindelof
:::

Kompakt bir uzay Lindelöf uzayıdır, sayılabilir bir uzay da öyledir. Ayrık topolojili sayılamaz bir küme Lindelöf uzayı değildir: $\{ x \}$ kümelerinden oluşan örtünün sayılabilir bir alt örtüsü yoktur.

Birinci aksiyom, dizilerin kullanımını geri verir. $A$'nın kapanışını $\overline{A}$ ile yazıyoruz (@def:tsp-closure).

::: theorem thm:sax-sequence-lemma (Birinci sayılabilir uzayda diziler)
$X$ birinci sayılabilir bir uzay olsun.

1. $A \subseteq X$ olsun. Bir $x$ noktası ancak ve ancak $A$'nın noktalarından oluşan bir dizi $x$'e yakınsıyorsa $\overline{A}$ içindedir.
2. Bir $f \colon X \to Y$ dönüşümü ancak ve ancak $X$'in her yakınsak dizisi için $x_n \to x$ iken $f(x_n) \to f(x)$ oluyorsa süreklidir.
:::

::: proof
1. $a_n \in A$ ve $a_n \to x$ ise $x$'in her komşuluğu bir $a_n$ içerir, dolayısıyla $x \in \overline{A}$ olur. Bu yarı her uzayda geçerlidir. Tersine, $x \in \overline{A}$ olsun ve $B_1, B_2, \dots$ dizisi $x$ noktasında bir komşuluk tabanı olsun. $V_n = B_1 \cap \dots \cap B_n$ olsun. $V_n$ kümeleri $x$'in komşuluklarıdır, $n$ büyüdükçe küçülür ve $x$'in her komşuluğu bir $V_N$ içerir. Her $V_n$ kümesi $A$ ile kesiştiği için $a_n \in V_n \cap A$ seçebiliriz. $x$'in bir komşuluğu bir $V_N$ içerdiğinden, tüm $n \ge N$ için $a_n$ terimlerini içerir. Demek ki $a_n \to x$.
2. Sürekli bir dönüşüm limitleri korur (@prop:tmap-sequential). Tersine, $f$ limitleri korusun ve $F \subseteq Y$ kapalı olsun. $x \in \overline{f^{-1}(F)}$ alalım. Madde 1 gereğince $x_n \to x$ olacak biçimde $x_n \in f^{-1}(F)$ vardır. O zaman $f(x_n) \to f(x)$ olur ve madde 1'in ilk yarısı gereğince $f(x) \in \overline{F} = F$ bulunur. Demek ki $x \in f^{-1}(F)$ ve $f^{-1}(F)$ kapalıdır. @thm:tmap-equivalent-forms gereğince $f$ süreklidir.
:::

::: lean thm:sax-sequence-lemma
:::

@ex:tmap-cocountable örneğindeki sayılabilir tümleyenler doğrusu birinci sayılabilir değildir, çünkü madde 2 bu doğruda bozulur. Madde 1 de bozulur: $0$, $\mathbb{R} \setminus \{ 0 \}$ kümesinin kapanışındadır ve @prop:tsp-cocountable-sequences gereğince sıfırdan farklı noktalardan oluşan hiçbir dizi $0$'a yakınsamaz.

::: theorem thm:sax-second-countable (İkinci sayılabilir uzaylar)
1. İkinci sayılabilir bir uzay birinci sayılabilirdir, ayrılabilirdir ve Lindelöf uzayıdır.
2. Bir $X$ metrik uzayı için şu üç özellik denktir: $X$ ikinci sayılabilirdir, $X$ ayrılabilirdir, $X$ bir Lindelöf uzayıdır.
:::

::: proof
Madde 1, @exr:sax-second-countable-proof alıştırmasıdır. Madde 2 için ayrılabilir bir metrik uzay @exr:mtop-countable-base gereğince ikinci sayılabilirdir ve madde 1 diğer gerektirmeleri verir. Geriye, Lindelöf olan bir metrik uzayın ayrılabilir olduğunu göstermek kalır. Her $n \ge 1$ için $x \in X$ olmak üzere $B(x, 1/n)$ yuvarları $X$'i örter, dolayısıyla bunların sayılabilir tanesi $X$'i örter. $D_n$ bu yuvarların merkezlerinin kümesi, $D$ de tüm $D_n$ kümelerinin birleşimi olsun. O zaman $D$ sayılabilirdir. $y \in X$ ve $\varepsilon > 0$ olsun ve $1/n < \varepsilon$ olacak biçimde bir $n$ alalım. $c \in D_n$ olmak üzere bir $B(c, 1/n)$ yuvarı $y$'yi içerir, yani $d(c, y) < \varepsilon$ olur. Demek ki $D$ yoğundur.
:::

::: lean thm:sax-second-countable
:::

@ex:tsp-sorgenfrey örneğindeki $\mathbb{R}_{\ell}$ Sorgenfrey doğrusunun bir tabanı $[a, b)$ aralıklarıdır. Bu doğru, metrik olmadan madde 2'nin bozulduğunu gösterir.

::: proposition prop:sax-sorgenfrey (Sorgenfrey doğrusu)
Sorgenfrey doğrusu birinci sayılabilirdir, ayrılabilirdir ve Lindelöf uzayıdır. İkinci sayılabilir değildir.
:::

::: proof
$[x, x + 1/n)$ aralıkları $x$ noktasında sayılabilir bir komşuluk tabanı oluşturur. $a < b$ olan her $[a, b)$ aralığı bir rasyonel sayı içerir, dolayısıyla $\mathbb{Q}$ yoğundur.

$\mathcal{B}$ bir taban olsun. Her $x$ için $[x, x + 1)$ kümesi açıktır ve $x$'i içerir, bu yüzden $x \in B_x \subseteq [x, x + 1)$ olacak biçimde bir $B_x \in \mathcal{B}$ vardır. O zaman $x$, $B_x$'in en küçük elemanıdır, dolayısıyla farklı $x$ noktaları farklı $B_x$ kümeleri verir. Demek ki $\mathcal{B}$ sayılabilir değildir.

$\mathcal{U}$ bir açık örtü olsun. Her $x$ için $[x, b_x) \subseteq U_x$ olacak biçimde $U_x \in \mathcal{U}$ ve $b_x > x$ seçelim. $W$, $(x, b_x)$ açık aralıklarının birleşimi olsun. $W$, olağan topolojili $\mathbb{R}$'nin bir alt uzayıdır, bu yüzden ikinci sayılabilirdir ve @thm:sax-second-countable teoreminin 1. maddesi gereğince sayılabilir çoklukta $(x_k, b_{x_k})$ aralığı $W$'yi örter. $C = \mathbb{R} \setminus W$ olsun. $C$ içinde $x < x'$ için $b_x \le x'$ olur, çünkü $x' \notin (x, b_x)$. Dolayısıyla $x \in C$ için $(x, b_x)$ aralıkları ayrıktır. Her biri bir rasyonel sayı içerir, bu yüzden $C$ sayılabilirdir. $U_{x_k}$ kümeleri $W$'yi, $x \in C$ için $U_x$ kümeleri $C$'yi örter. Birlikte sayılabilir bir alt örtü oluştururlar.
:::

Demek ki Sorgenfrey doğrusu metriklenebilir değildir: @thm:sax-second-countable teoreminin 2. maddesi gereğince ayrılabilir bir metrik uzay ikinci sayılabilirdir.

::: check chk:sax-countability
1. Birinci sayılabilir bir uzayın alt uzayının birinci sayılabilir olduğunu gösterin.
2. Şu uzaylardan hangileri Lindelöf uzayıdır: $\mathbb{R}$, Sorgenfrey doğrusu, ayrık topolojili sayılamaz bir küme?
3. Sorgenfrey doğrusunda $1/n$ dizisi $0$'a yakınsar mı? $-1/n$ dizisi yakınsar mı?
:::
