---
title: Dizilerin yetersiz kaldığı yerler
source: content/G1-topology/08-filters-nets/01-fil-sequences.md
source_hash: "0420d18c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir metrik uzayda bir nokta, bir $A$ kümesinin kapanışında ancak ve ancak $A$'nın noktalarından oluşan bir dizi o noktaya yakınsıyorsa bulunur. Birinci sayılabilir bir uzayda bu hâlâ doğrudur (@thm:sax-sequence-lemma). Önceki bölümlerdeki iki uzay, bunun genelde geçerli olmadığını gösterir.

Birincisi, sayılabilir tümleyenler doğrusu $\mathbb{R}_c$'dir. @prop:tsp-cocountable-sequences gereğince $\mathbb{R}_c$ içinde bir dizi ancak bir terimden itibaren sabitse yakınsar. Yani $[0, 1]$'in noktalarından oluşan bir dizi yalnızca $[0, 1]$'in bir noktasına yakınsayabilir. Oysa $[0, 1]$'in kapanışı $\mathbb{R}$'dir, çünkü boş olmayan her açık kümenin tümleyeni sayılabilirdir ve bu yüzden $[0, 1]$ ile kesişir. @ex:tmap-cocountable örneğinde aynı olgu, bütün dizilerin limitlerini koruyan ama sürekli olmayan bir dönüşüm vermişti.

İkinci uzay $[0, \omega_1]$'dir: ilk sayılamaz ordinale kadar olan ve onu da içeren ordinaller, sıralama topolojisiyle (@def:tsp-order-topology). $\omega_1$'in altındaki noktaları, @ex:tsp-omega-one örneğindeki $[0, \omega_1)$ uzayını oluşturur.

::: proposition prop:fil-omega-one ($\omega_1$ noktası)
$[0, \omega_1]$ içinde $\omega_1$ noktası $[0, \omega_1)$'in kapanışındadır ve $[0, \omega_1)$'in noktalarından oluşan hiçbir dizi $\omega_1$'e yakınsamaz.
:::

::: proof
$\omega_1$'i içeren bir açık küme, $\alpha < \omega_1$ olmak üzere bir $(\alpha, \omega_1]$ aralığı içerir. Bu aralıkta sayılabilir $\alpha + 1$ ordinali bulunur. Yani $\omega_1$'in her açık komşuluğu $[0, \omega_1)$ ile kesişir ve @prop:tsp-closure-limit-points gereğince $\omega_1$ kapanıştadır.

$(\alpha_n)$ sayılabilir ordinallerden oluşan bir dizi olsun. $\omega_1 = \aleph_0^+$ kardinali @thm:cof-successor-regular gereğince düzenlidir ve $\{ \alpha_n : n \in \mathbb{N} \}$ kümesi sayılabilirdir. Bu yüzden @lem:cof-bounded, $\alpha_n < \gamma$ eşitsizliğini her $n$ için sağlayan bir $\gamma < \omega_1$ verir. $(\gamma, \omega_1]$ açık kümesi $\omega_1$'i içerir ve dizinin hiçbir terimini içermez. Yani dizi $\omega_1$'e yakınsamaz.
:::

@fig:fil-omega-one ispatı gösteriyor. Sayılabilir ordinallerden oluşan bir dizi, sayılabilir bir sınırın altında kalır. Sınırın üstündeki aralık, dizinin hiç girmediği, $\omega_1$'in bir komşuluğudur. Aynı sınır, $[0, \omega_1]$'in $\omega_1$ noktasında birinci sayılabilir olmadığını gösterir (@exr:sax-well-ordered-1c).

::: figure fig:fil-omega-one {fig=g1-fil-omega-one width=0.9}
$\omega_1$'e kadar olan ordinaller, ölçeksiz bir doğru üzerinde çizilmiştir. Sayılabilir ordinallerden oluşan bir $(\alpha_n)$ dizisinin bir $\gamma < \omega_1$ sınırı vardır. $\omega_1$'in renkli çizilen $(\gamma, \omega_1]$ komşuluğu, sayılamaz çoklukta sayılabilir ordinal içermesine karşın dizinin hiçbir terimini içermez.
:::

Kapalı kümeleri bulmak için dizilerin yettiği uzaylara bir ad verilir.

::: definition def:fil-sequential-space (Dizisel uzay)
Bir $X$ uzayının bir $A$ kümesi, $A$'nın noktalarından oluşan her yakınsak dizinin her limitini içeriyorsa $A$ kümesine *dizisel kapalı* denir. $X$'in dizisel kapalı her kümesi kapalıysa $X$ uzayına **dizisel uzay** (sequential space) denir.
:::

::: lean def:fil-sequential-space
:::

Kapalı bir $A$ kümesi dizisel kapalıdır. Her terimi $A$ içinde olan bir dizi için $x_n \to x$ ve $x \notin A$ ise $X \setminus A$ açık kümesi $x$'in bir komşuluğudur ve hiçbir $x_n$ içermez. Demek ki dizisel bir uzayda kapalı kümeler tam olarak dizisel kapalı kümelerdir.

::: proposition prop:fil-first-countable-sequential (Birinci sayılabilir uzaylar diziseldir)
Her birinci sayılabilir uzay bir dizisel uzaydır.
:::

::: proof
$A$ dizisel kapalı bir küme olsun ve $x \in \overline{A}$ alalım. @thm:sax-sequence-lemma teoreminin 1. maddesi gereğince $A$'nın noktalarından oluşan bir dizi $x$'e yakınsar. Yani $x \in A$ olur ve $A = \overline{A}$ kapalıdır.
:::

::: lean prop:fil-first-countable-sequential
:::

Demek ki her metrik uzay dizisel bir uzaydır, Sorgenfrey doğrusu da öyle. Yukarıdaki iki uzay dizisel değildir. $\mathbb{R}_c$ içinde $[0, 1]$ kümesi dizisel kapalıdır ama kapalı değildir. $[0, \omega_1]$ içinde $[0, \omega_1)$ kümesi dizisel kapalıdır, çünkü @prop:fil-omega-one gereğince noktalarından oluşan hiçbir dizinin limiti $\omega_1$ değildir; ama bu küme kapalı değildir.

Dizisel bir uzayda diziler sürekliliği de test eder. $f \colon X \to Y$, $x_n \to x$ iken $f(x_n) \to f(x)$ olan bir dönüşüm olsun ve $C$, $Y$ içinde kapalı olsun. $f(x_n) \in C$ ve $x_n \to x$ ise $f(x_n) \to f(x)$ olur ve $C$ dizisel kapalı olduğundan $f(x) \in C$ olur. Yani $f^{-1}(C)$ dizisel kapalıdır, dolayısıyla kapalıdır ve $f$ süreklidir.

Dizisel bir uzayın birinci sayılabilir olması gerekmez. @exr:fil-arens alıştırmasındaki Arens uzayı dizisel bir uzaydır ve bir noktasının sayılabilir bir komşuluk tabanı yoktur. Dizisel uzaylar böylece daha geniş bir sınıf oluşturur, ama bu sınıfta olmayan uzaylar da vardır. $\omega_1$'e aşağıdan ulaşmak için $[0, \omega_1)$ kadar uzun bir indis kümesi gerekir. Genel olarak ise bir noktanın komşuluklarının ailesi kadar büyük bir indis kümesi gerekir. Sonraki kısım böyle indis kümeleri alır.

::: check chk:fil-sequences
1. $[0, \omega_1]$ içinde $\alpha_n = n$ dizisi yakınsar mı? Yakınsıyorsa limiti nedir?
2. $[0, \omega_1)$ bir dizisel uzay mıdır?
3. $X$, iki ya da daha çok noktalı, aşikâr topolojili bir uzay olsun. $X$'in hangi kümeleri dizisel kapalıdır? $X$ bir dizisel uzay mıdır?
:::
