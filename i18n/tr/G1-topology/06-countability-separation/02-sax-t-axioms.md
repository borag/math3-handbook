---
title: Ayrılma aksiyomları
source: content/G1-topology/06-countability-separation/02-sax-t-axioms.md
source_hash: "0b65047b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 5, bir Hausdorff uzayını iki noktanın ayrılmasıyla tanımladı (@def:tcpt-hausdorff). Bu kısım daha zayıf ve daha güçlü biçimler ekler. $T_0$ ile $T_4$ arasındaki eski adlar, ayırma anlamına gelen Almanca Trennung sözcüğünden gelir.

::: definition def:sax-t0 ($T_0$ uzayı)
Bir $X$ uzayında birbirinden farklı herhangi iki nokta için, bu noktalardan birini içeren ve diğerini içermeyen bir açık küme varsa $X$ uzayına **$T_0$ uzayı** ($T_0$ space) denir.
:::

::: lean def:sax-t0
:::

::: definition def:sax-t1 ($T_1$ uzayı)
Bir $X$ uzayında birbirinden farklı her $x$ ve $y$ noktası için $x$'i içeren ve $y$'yi içermeyen bir açık küme varsa $X$ uzayına **$T_1$ uzayı** ($T_1$ space) denir.
:::

::: lean def:sax-t1
:::

Bir $T_0$ uzayında bir açık küme iki noktayı birbirinden ayırır ama açık kümenin hangi noktayı içereceğini seçemeyiz. Bir $T_1$ uzayında seçebiliriz. Hausdorff uzayları $T_1$ uzaylarıdır. Aksiyomun sonraki biçimi en çok kullandığımız biçimdir.

::: proposition prop:sax-t1-closed (Kapalı noktalar)
Bir $X$ uzayı için şu önermeler denktir.

1. $X$ bir $T_1$ uzayıdır.
2. Her $\{ x \}$ kümesi kapalıdır.
3. $X$'in her sonlu alt kümesi kapalıdır.
:::

::: lean prop:sax-t1-closed
:::

İspat, @exr:sax-t1-closed-proof alıştırmasıdır. Daha güçlü aksiyomlar bir noktayı bir kapalı kümeden ya da iki kapalı kümeyi birbirinden ayırır.

::: definition def:sax-regular (Regüler uzay)
Her $F$ kapalı kümesi ve her $x \notin F$ noktası için ayrık $U \supseteq F$ ve $V \ni x$ açık kümeleri varsa bir $X$ $T_1$ uzayına **regüler uzay** (regular space) denir.
:::

::: lean def:sax-regular
:::

::: definition def:sax-normal (Normal uzay)
Ayrık herhangi iki $F$ ve $G$ kapalı kümesi için ayrık $U \supseteq F$ ve $V \supseteq G$ açık kümeleri varsa bir $X$ $T_1$ uzayına **normal uzay** (normal space) denir.
:::

::: lean def:sax-normal
:::

@prop:sax-t1-closed gereğince bir $T_1$ uzayının noktaları kapalı kümelerdir. Bu yüzden her normal uzay regülerdir ve her regüler uzay bir Hausdorff uzayıdır. Bazı kitaplar regüler uzaylara $T_3$ uzayı, normal uzaylara $T_4$ uzayı der. Diğerleri ve Mathlib, regüler ve normal tanımlarından $T_1$ koşulunu çıkarır. O zaman $T_3$ ve $T_4$, $T_1$ eklenmiş regüler ve normal anlamına gelir. $T_1$ olmadan aşikâr uzay normal olurdu, bu yüzden iki tanımda da $T_1$'i tutuyoruz. @fig:sax-ladder bu bölümün aksiyomları arasındaki gerektirmeleri gösterir.

::: figure fig:sax-ladder {fig=g1-sax-ladder width=0.95}
Aksiyomlar arasındaki gerektirmeler. Solda: normalden $T_0$'a inen ayırma aksiyomları. Sağda: diğer üç sayılabilirlik özelliğinin üstünde ikinci sayılabilir, Lindelöf'ün üstünde kompakt. Kesikli oklar üzerlerindeki koşullar altında geçerlidir: kompakt bir Hausdorff uzayı ve regüler bir Lindelöf uzayı normaldir.
:::

Bölüm 1'deki şu uzaylar merdivenin basamaklarında yer alır:

- iki noktalı aşikâr bir uzay bir $T_0$ uzayı değildir;
- açık kümeleri $\varnothing$, $\{ 1 \}$ ve $\{ 0, 1 \}$ olan Sierpiński uzayı $\{ 0, 1 \}$ bir $T_0$ uzayıdır ama bir $T_1$ uzayı değildir, çünkü $0$'ı içeren her açık küme $1$'i de içerir;
- sonlu tümleyenler topolojili sonsuz bir küme bir $T_1$ uzayıdır, çünkü sonlu kümeleri kapalıdır, ama bir Hausdorff uzayı değildir;
- @prop:spq-two-origins önermesindeki iki orijinli doğru bir $T_1$ uzayıdır ama bir Hausdorff uzayı değildir.

::: example ex:sax-k-line (Regüler olmayan bir Hausdorff uzayı)
$K = \{ 1/n : n \ge 1 \}$ olsun. $\mathbb{R}$'ye, açık aralıkları ve $(a, b) \setminus K$ kümelerini taban kabul eden topolojiyi verin. Bu topoloji olağan topolojiden daha incedir, bu yüzden uzay bir Hausdorff uzayıdır. $K$ kümesi kapalıdır, çünkü $\mathbb{R} \setminus K$, $(-1, 2) \setminus K$ ile iki açık ışının birleşimidir. $U \supseteq K$ ve $V \ni 0$ açık olsun. O zaman $V$, bir $(-\varepsilon, \varepsilon) \setminus K$ taban kümesini içerir ve $1/n < \varepsilon$ için $U$, $(0, \varepsilon)$ içinde bir $(1/n - \delta, 1/n + \delta)$ aralığını içerir. Bu aralık $K$'nin dışında noktalar içerir ve bu noktalar $U \cap V$ içindedir. Demek ki uzay regüler değildir.
:::

Regülerliğin kapanışlarla ifade edilen bir biçimi vardır ve bunu sık kullanırız. Bu biçim, bir noktanın her komşuluğunun kapalı bir komşuluk içerdiğini söyler. @fig:sax-regular bunu gösterir.

::: proposition prop:sax-regular-nbhd (Kapalı komşuluklar)
$X$ bir $T_1$ uzayı olsun.

1. $X$ ancak ve ancak her $x$ noktası ve $x$'i içeren her açık $U$ için $x \in V \subseteq \overline{V} \subseteq U$ olacak şekilde açık bir $V$ varsa regülerdir.
2. $X$ ancak ve ancak her kapalı $F$ ve $F$'yi içeren her açık $U$ için $F \subseteq V \subseteq \overline{V} \subseteq U$ olacak şekilde açık bir $V$ varsa normaldir.
:::

::: proof
Madde 1'i ispatlıyoruz; madde 2'nin ispatı, $x$ yerine $F$ konarak aynıdır. $X$ regüler olsun ve $U$ açık olmak üzere $x \in U$ olsun. $X \setminus U$ kümesi kapalıdır ve $x$'i içermez, bu yüzden ayrık $W \supseteq X \setminus U$ ve $V \ni x$ açık kümeleri vardır. O zaman $V \subseteq X \setminus W$ olur ve $X \setminus W$ kapalıdır, bu yüzden $\overline{V} \subseteq X \setminus W \subseteq U$ olur. Tersine, $F$ kapalı ve $x \notin F$ olsun. Koşulu $U = X \setminus F$ için uygulayın. O zaman $V$ ve $X \setminus \overline{V}$ ayrık açık kümelerdir ve $x \in V$, $F \subseteq X \setminus \overline{V}$ olur.
:::

::: lean prop:sax-regular-nbhd
:::

::: figure fig:sax-regular {fig=g1-sax-regular width=0.8}
Solda: ayrık $V$ ve $W$ açık kümelerinde bir $x$ noktası ve bir $F$ kapalı kümesi. Sağda: $U = X \setminus F$ ile aynı uzay. $V$'nin kapanışı $W$ ile kesişmez, bu yüzden $U$ içinde kalır.
:::

## Sonlu uzaylar

Sonlu bir kümede bu kısmın aksiyomlarını test etmek kolaydır. Bölüm 1'den hatırlayın: sonlu bir uzayın her $x$ noktasının en küçük bir $U_x$ açık kümesi vardır. @prop:sax-t1-closed gereğince sonlu bir $T_1$ uzayı ayrıktır, çünkü bütün alt kümeleri sonludur. Bu yüzden $n$ nokta üzerinde tek bir topoloji $T_1$ uzayıdır ve regüler ve normal olan da yalnızca odur. @def:sax-regular ve @def:sax-normal tanımlarındaki koşullar $T_1$ olmadan daha ilginçtir. $x$'i içeren her açık küme $U_x$'i içerir ve bir $C$ kümesini içeren her açık küme, $y \in C$ için $U_y$ kümelerinin $H(C)$ birleşimini içerir. Bu yüzden bir $x$ noktası ve bir $C$ kapalı kümesi, ancak ve ancak $U_x$ kümesi $H(C)$ ile kesişmiyorsa ayrık açık kümelerde yer alır.

::: algorithm alg:sax-classify (Noktaların ve kapalı kümelerin ayrılmasını test etmek)
1. girdi: $U_x$ kümeleriyle verilen sonlu bir uzay
2. her kapalı $C$ kümesi, yani tümleyeni açık olan her küme için
3. | $H(C)$'yi, $y \in C$ için $U_y$ kümelerinin birleşimi olarak hesaplayın
4. | her $x \notin C$ için: $U_x$, $H(C)$ ile kesişiyorsa yanlış döndürün
5. doğru döndürün
:::

@sec:tsp-bases kısmındaki Go paketi kümeleri bit olarak saklar, bu yüzden $H(C)$ bit düzeyinde bir veya (or) işlemidir. Döngü şöyledir:

```go file=examples/G1/finitetop/finitetop.go region=classify
for c := uint32(0); c <= s.Full(); c++ {
    if !s.IsOpen(s.Complement(c)) {
        continue
    }
    h := s.Hull(c)
    for x := 0; x < s.N; x++ {
        if c>>x&1 == 0 && s.U[x]&h != 0 {
            return false
        }
    }
}
```

İki kapalı küme için test aynıdır; ayrık $C$ ve $D$ kapalı kümeleri için $H(C) \cap H(D) = \varnothing$ koşuluna bakılır. @fig:sax-finite içindeki resim, programın $n \le 5$ için bulduğu sayıları gösterir. $n$ noktadaki $T_0$ topolojileri, $x \in U_y$ iken $x \le y$ alınarak $n$ noktadaki kısmi sıralamalardır ve sayıları $1, 3, 19, 219, 4231$'dir. Noktaları kapalı kümelerden ayıran topolojilerin sayıları $1, 2, 5, 15, 52$'dir. Bunlar $n$ noktalı bir kümenin bölüntü sayılarıdır ve @exr:sax-classify-compute alıştırması bunun nedenini görmenizi istiyor.

::: figure fig:sax-finite {fig=g1-sax-finite width=0.95}
$n = 1$ ile $5$ arasında $n$ noktadaki topolojiler, logaritmik ölçekte. Her $n$ için çubuklar sırasıyla bütün topolojilerin, ayrık kapalı kümeleri ayıranların, $T_0$ topolojilerinin, noktaları kapalı kümelerden ayıranların ve $T_1$ topolojilerinin sayısını gösterir. Son sayı her zaman $1$'dir.
:::

::: check chk:sax-t-axioms
1. Bu kısmın ayırma aksiyomlarından hangileri sonlu tümleyenler topolojili $\mathbb{R}$'de, hangileri sayılabilir tümleyenler topolojili $\mathbb{R}$'de geçerlidir?
2. $X = \{ a, b, c \}$ olsun ve açık kümeleri $\varnothing$, $\{ a \}$, $\{ b, c \}$ ve $X$ olsun. Noktalar ve kapalı kümeler ayrık açık kümelerde yer alır mı? $X$ regüler midir?
3. Bir Hausdorff uzayında her $\{ x \}$ kümesinin, $x$'in kapalı komşuluklarının kesişimi olduğunu gösterin.
:::
