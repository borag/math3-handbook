---
title: Polonya uzayları
source: content/G1-topology/11-complete-baire/03-cplt-polish.md
source_hash: "d4e900f5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Analiz ve olasılık, $\mathbb{R}^n$, Cantor kümesi ve sürekli fonksiyonların uzayları gibi uzaylarda çalışır. Bu uzaylar tamdır ve sayılabilir bir yoğun kümeleri vardır. Böyle bir uzayın topolojisi, betimleyici küme teorisinin konusudur.

::: definition def:cplt-polish (Polonya uzayı)
[[separable-space|Ayrılabilir]] ve tam metriklenebilir bir uzaya **Polonya uzayı** (Polish space) denir.
:::

::: lean def:cplt-polish
:::

$\mathbb{R}^n$, $[0, 1]$, Cantor kümesi ve Hilbert küpü Polonya uzaylarıdır. $\mathbb{P}$ de öyledir, çünkü ayrılabilir bir metrik uzayın alt uzayı ayrılabilirdir. Bir Polonya uzayının kapalı ya da açık her alt uzayı Polonya uzayıdır. @thm:cplt-alexandrov gereğince her $G_\delta$ alt uzayı da öyledir. Polonya uzaylarının sayılabilir bir çarpımı Polonya uzayıdır (@exr:cplt-product-polish). @prop:metz-necessary gereğince bir Polonya uzayı ikinci sayılabilirdir. $\mathbb{Q}$ uzayı ayrılabilirdir ama Polonya uzayı değildir.

## Doğal sayı dizilerinin uzayı

::: definition def:cplt-baire-sequence-space (Dizilerin Baire uzayı)
$\mathbb{N} = \{ 0, 1, 2, \dots \}$ ayrık uzayının sayılabilir sonsuz sayıda kopyasının çarpımı olan $\mathcal{N} = \mathbb{N}^{\mathbb{N}}$ uzayına **dizilerin Baire uzayı** (Baire space of sequences) denir. Noktaları, doğal sayıların $x = (x_0, x_1, x_2, \dots)$ dizileridir.
:::

::: lean def:cplt-baire-sequence-space
:::

Betimleyici küme teorisi $\mathcal{N}$ uzayına Baire uzayı der. Onu @def:baire-space içindeki Baire uzaylarından ayırmak için “dizilerin” sözünü ekleriz. $s = (s_0, \dots, s_{k - 1})$ sonlu dizisi için *silindir* $N_s$, $s$ ile başlayan $x \in \mathcal{N}$ noktalarının kümesidir. Silindirler çarpım topolojisinin temel açık kümeleridir ve aynı zamanda kapalıdır: $N_s$ kümesinin tümleyeni, uzunluğu $k$ olan ve $t \ne s$ koşulunu sağlayan $t$ dizileri için $N_t$ silindirlerinin birleşimidir. Sonlu diziler bir ağaç oluşturur ve $\mathcal{N}$ uzayının bir noktası bu ağacın sonsuz bir dalıdır (@fig:cplt-opening).

$x \ne y$ için $x_n \ne y_n$ olan en küçük indis $n$ olsun ve $d(x, y) = 2^{-n}$ alın; $d(x, x) = 0$ alın. $x$ merkezli $2^{-k}$ yarıçaplı yuvar, $N_{(x_0, \dots, x_k)}$ silindiridir. Yani $d$ uyumlu bir metriktir. Bu metrik tamdır. $(x^{(m)})$ bir Cauchy dizisiyse, her $n$ için $x^{(m)}_n$ koordinatları büyük $m$ değerlerinde sabittir ve dizi, bu sabit değerlerin oluşturduğu noktaya yakınsar. Belli bir indisten sonra $0$ olan diziler sayılabilir bir yoğun küme oluşturur. Yani $\mathcal{N}$ bir Polonya uzayıdır.

İrrasyonel sayılar farklı görünür ama $\mathcal{N}$ uzayının bir kopyasını oluşturur. $(0, 1)$ içindeki irrasyonelleri ele alırız ve @exr:cplt-irrationals-nn sonucu $\mathbb{P}$ için genişletir. $(0, 1)$ içindeki her irrasyonel $x$ sayısının, $a_i \ge 1$ tam sayılarıyla
$$ x = \cfrac{1}{a_1 + \cfrac{1}{a_2 + \cfrac{1}{a_3 + \dotsb}}} $$
biçiminde bir sürekli kesir açılımı vardır ve bu açılım tektir. Böyle her $(a_i)$ dizisi bir irrasyonel $x$ verir. $a_i$ sayıları $x$ sayısının kısmi bölümleridir. Algoritma $a_1 = \lfloor 1/x \rfloor$ alır ve $1/x - a_1$ ile devam eder.

::: theorem thm:cplt-nn-irrationals (İrrasyoneller ve $\mathcal{N}$)
$x$ noktasını, kısmi bölümleri $x_0 + 1, x_1 + 1, x_2 + 1, \dots$ olan irrasyonel sayıya götüren $\Phi \colon \mathcal{N} \to \mathbb{P} \cap (0, 1)$ dönüşümü bir homeomorfizmadır.
:::

::: proof
Açılımın tekliği gereğince dönüşüm birebir örtendir. İlk kısmi bölümleri $a_1, \dots, a_k$ olan sayılar, $I(a_1, \dots, a_k)$ açık aralığının irrasyonellerini oluşturur. $k = 1$ için bu aralık $(1/(a_1 + 1), 1/a_1)$ aralığıdır ve her adımda sonraki kısmi bölümün aralığı, aynı biçimde bir alt aralıktır (@fig:cplt-continued-fraction). Yani $\Phi$ her silindiri bir açık aralığın irrasyonellerinin kümesinin üzerine gönderir ve $\Phi^{-1}$ süreklidir. Uç noktaların paydaları en az Fibonacci sayıları kadar hızlı büyüdüğünden, $k$'inci adımın aralıklarının uzunlukları en çok $2^{-(k - 1)}$ olur. Yani $x$ ve $\varepsilon > 0$ için öyle bir $k$ vardır ki $\Phi(N_{(x_0, \dots, x_k)})$, $\Phi(x)$ merkezli $\varepsilon$-aralığının içinde kalır ve $\Phi$ süreklidir.
:::

::: figure fig:cplt-continued-fraction {fig=g1-cplt-continued-fraction width=1.0}
$(0, 1)$ içindeki irrasyonellerin, ilk kısmi bölümü $a_1 = 1, 2, 3, \dots$ olan aralıkları; bu aralıklar $0$ noktasında yığılır. Altta, ikinci kısmi bölüm $a_2$, $a_1 = 2$ olan aralığı yeniden böler. Bu aralıklar, $\mathcal{N}$ uzayının silindirlerinin görüntüleridir.
:::

Yani irrasyoneller $\mathcal{N}$ uzayına homeomorftur. $\mathcal{N}$ uzayı bir örnekten fazlasıdır: her Polonya uzayının üzerine giden bir dönüşümü vardır.

::: theorem thm:cplt-polish-image (Polonya uzayları $\mathcal{N}$ uzayının görüntüleridir)
Boş olmayan her $X$ Polonya uzayı, sürekli bir $f \colon \mathcal{N} \to X$ dönüşümünün görüntüsüdür.
:::

::: proof
$d$, $X$ üzerinde tam ve uyumlu bir metrik olsun. $X$ uzayının boş olmayan her $F$ kapalı kümesi, her $\varepsilon > 0$ için, çapı en çok $\varepsilon$ olan sayılabilir çoklukta boş olmayan kapalı kümenin birleşimidir. $F$'nin sayılabilir yoğun bir $\{ p_0, p_1, \dots \}$ alt kümesini alın (bu küme vardır, çünkü $X$ ikinci sayılabilirdir) ve $F \cap \overline{B}(p_i, \varepsilon/2)$ kümelerini alın.

Bu gözlemle her $s$ sonlu dizisi için boş olmayan bir $F_s$ kapalı kümesi seçeriz. $F_{()} = X$ olsun. Uzunluğu $k$ olan $s$ için $F_s$ verildiğinde, $F_s = \bigcup_n F_{s n}$ yazın; her $F_{s n}$ boş olmayan, kapalı ve çapı en çok $2^{-k}$ olsun. Birleşimde sonlu sayıda terim varsa kümeleri tekrarlayın. $x \in \mathcal{N}$ için $F_{(x_0, \dots, x_k)}$ kümeleri iç içe, kapalı ve boş olmayandır ve çapları $0$'a gider. @thm:cmpl-cantor-intersection gereğince bu kümelerin tek bir ortak noktası vardır ve bu nokta $f(x)$'tir (@fig:cplt-polish-image).

$x$ ve $y$, $k$ indisine kadar aynıysa $f(x)$ ve $f(y)$ noktaları $F_{(x_0, \dots, x_k)}$ içinde yer alır, yani $d(f(x), f(y)) \le 2^{-k}$ olur. Yani $f$ süreklidir. $p \in X$ olsun. $p \in F_{(n_0)}$ olacak biçimde $n_0$ seçin, sonra $p \in F_{(n_0, n_1)}$ olacak biçimde $n_1$ seçin ve böyle sürdürün. O zaman $p = f(n_0, n_1, \dots)$ olur, yani $f$ dönüşümü $X$ üzerine örtendir.
:::

::: lean thm:cplt-polish-image
:::

::: figure fig:cplt-polish-image {fig=g1-cplt-polish-image width=0.95}
@thm:cplt-polish-image içindeki dönüşüm. Solda $\mathcal{N}$ uzayının $N_{(0)}, N_{(1)}, N_{(2)}$ silindirleri ve $N_{(1)}$ içindeki $N_{(1, 0)}, N_{(1, 1)}, N_{(1, 2)}$ silindirleri. Sağda, örtüşen $F_{(0)}, F_{(1)}, F_{(2)}$ kapalı kümeleriyle ve $F_{(1)}$ içindeki daha küçük kapalı kümelerle örtülmüş bir Polonya uzayı. Her silindir, aynı indisli kapalı kümeye gider.
:::

::: check chk:cplt-polish
1. $\mathcal{N}$ içinde $x = (1, 2, 3, 0, 0, \dots)$ ve $y = (1, 2, 4, 0, 0, \dots)$ için $d(x, y)$ kaçtır?
2. $N_{(2, 5)}$ silindiri kompakt mıdır? ($(2, 5, m, 0, 0, \dots)$ noktalarına bakın.)
3. $x = 3/(7 + \sqrt{2})$ sayısının ilk iki kısmi bölümü nedir? İpucu: $1/x$ değerini hesaplayın.
:::
