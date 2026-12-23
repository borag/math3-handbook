---
title: "Riemann-Hurwitz formülü"
source: content/G6-riemann-surfaces/02-branched-coverings/04-brc-riemann-hurwitz.md
source_hash: "0a299b72"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$n$ yapraklı bir örtü dönüşümü Euler karakteristiğini $n$ ile çarpar (@prop:cell-covering-euler). Dallanmış bir örtü de aynısını yapar; şu farkla ki her $p$ dallanma noktası bir liften $e_p - 1$ nokta eksiltir. Bu kısım bu sayımı cins için bir formüle çevirir.

## Formül

::: theorem thm:brc-riemann-hurwitz (Riemann-Hurwitz) {lean="none: Mathlib has no genus or Euler characteristic of a surface and no degree of a holomorphic map"}
$f \colon X \to Y$, derecesi $n$ olan dallanmış bir örtü olsun; $X$'in cinsi $g$, $Y$'nin cinsi $h$ olsun. O zaman **Riemann-Hurwitz formülü**
$$ 2g - 2 = n (2h - 2) + \sum_{p \in X} (e_p - 1) $$ {#eq:brc-riemann-hurwitz}
geçerlidir. Toplam sonludur, çünkü yalnızca dallanma noktalarının katkısı vardır.
:::

::: proof
İspatın üç adımı vardır.

1. $Y$'yi, dal noktaları köşe ve her üçgen küçük olacak biçimde üçgenleyin.
2. Her üçgeni $X$'in $n$ üçgenine yükseltin.
3. $X$'in hücrelerini sayın.

$B$ dal kümesi olsun. Her $b \in B$ için @eq:brc-over-disc içindeki gibi bir $D_b$ diskini, diskler ikişer ikişer ayrık olacak biçimde seçin.

*$Y$'nin bir üçgenlemesi.* @prop:rsurf-orientable gereğince $Y$ kompakt ve pürüzsüz bir yüzeydir, bu yüzden @thm:pou-triangulation gereğince sonlu bir üçgenlemesi vardır. $b \in B$ bir üçgenin içindeyse onu üç köşeye birleştirin; bu, üçgeni üçe böler. $b$ bir ayrıtın içindeyse onu, o ayrıttaki iki üçgenin karşı köşelerine birleştirin. Bu adımlardan sonra $B$'nin her noktası bir köşedir. Barisentrik altbölüntü köşeleri korur ve simpleksleri küçültür (@lem:exc-diameter). $Y$'nin, $Y \setminus B$ ve $D_b$ disklerinden oluşan açık örtüsünün Lebesgue sayısı gereğince (@thm:cpt-lebesgue-number), yeterince altbölüntüden sonra her kapalı üçgen bu kümelerden birinin içindedir. Kapalı bir üçgen $B$ ile yalnızca köşelerinde kesişir. Demek ki bir $b \in B$ köşesi olan kapalı bir üçgen $D_b$ içindedir, ötekiler $Y \setminus B$ içindedir.

*Simplekslerin yükseltilmesi.* $T$, $B$'de köşesi olmayan kapalı bir üçgen ya da ayrıt olsun. Basit bağlantılıdır ve $Y \setminus B$ içindedir, bu yüzden @prop:brc-covering-off-branch ve @cor:covr-simply-connected-lift gereğince $T$'nin içermesinin $X$'e $n$ yükseltmesi vardır; $T$'nin bir noktasının üzerindeki her noktadan bunlardan biri geçer. Bir yükseltme kompakt $T$ kümesi üzerinde sürekli ve birebirdir, bu yüzden görüntüsü üzerine bir homeomorfizmadır. Şimdi $T$'nin $b \in B$ köşesi olsun. $T \setminus \{ b \}$ kümesi basit bağlantılıdır ve $D_b \setminus \{ b \}$ içindedir. @eq:brc-over-disc gereğince $f^{-1}(D_b \setminus \{ b \})$, üzerlerinde $f$'nin $z_i \mapsto z_i^{k_i}$ örtüsü olduğu $U_i \setminus \{ p_i \}$ delinmiş disklerinin birleşimidir. Demek ki $T \setminus \{ b \}$'nin $U_i$'ye $k_i$ yükseltmesi, toplamda ise $n$ yükseltmesi vardır. Her yükseltme $b \mapsto p_i$ ile $T$'ye sürekli olarak genişler, çünkü $|z_i| = |w|^{1/k_i}$, $w$ ile birlikte $0$'a gider. Yine her yükseltme birebirdir (@fig:brc-lifted-triangulation).

*Sayma.* Yükseltilmiş köşeler, açık ayrıtlar ve açık üçgenler, $X$ üzerinde, kapalı $2$-hücreleri yükseltilmiş kapalı üçgenler olan sonlu bir CW yapısının hücreleridir. $Y$'nin $V$ köşesi, $E$ ayrıtı ve $F$ üçgeni olsun. Her açık ayrıtın ve her açık üçgenin $n$ yükseltmesi vardır. $B$'nin dışındaki bir köşenin üzerinde $n$ nokta vardır, $b \in B$'nin üzerindeki noktaların sayısı ise şudur:
$$ |f^{-1}(b)| = n - \sum_{p \in f^{-1}(b)} (e_p - 1) . $$
Demek ki @thm:cell-euler-invariance gereğince $\chi(X) = n V - n E + n F - \sum_{p} (e_p - 1) = n \chi(Y) - \sum_p (e_p - 1)$ olur. @eq:rsurf-euler-genus içindeki $\chi = 2 - 2g$ ile bu, @eq:brc-riemann-hurwitz eşitliğidir.
:::

::: figure fig:brc-lifted-triangulation {fig=g6-brc-lifted-triangulation width=0.8}
Sağda, $Y$'nin bir $b$ dal noktasının çevresindeki üçgenleri, altı üçgenden oluşan bir altıgen olarak çizilmiştir. Solda, bunların, $b$'nin üzerinde $e_p = 2$ olan bir dönüşüm altındaki yükseltmesi: $p$'nin çevresinde on iki üçgen, çünkü her üçgenin iki yükseltmesi, $b$ köşesinin ise yalnız bir yükseltmesi vardır.
:::

@prop:brc-monodromy-product önermesinin 1. maddesi gereğince bir $b$ dal noktasının katkısı, $n$ eksi yerel monodromisinin devirlerinin sayısıdır. Go paketi `monodromy` bunu yapar.

::: algorithm alg:brc-genus (Monodromiden cins)
Girdi: $X$ bağlantılı olacak biçimde, dallanmış bir örtünün $n$ derecesi, $Y$'nin $h$ cinsi ve $b \in B$ için $\sigma_b \in S_n$ yerel monodromileri.

1. Her $b$ için $\sigma_b$'nin devirlerini, sabit noktalar dahil, sayın: $c(\sigma_b)$.
2. $R = \sum_b (n - c(\sigma_b))$ alın.
3. $R$ tek sayıysa durun: veriler dallanmış bir örtünün verileri değildir. Değilse $g = 1 + n (h - 1) + R/2$ çıktısını verin.
:::

::: lean alg:brc-genus
:::

Algoritma bağlantılılığı test etmez. $h = 0$ için $\sigma_b$'ler geçişli bir grup üretmelidir: $S_3$ içindeki $(1 \, 2)$, $(1 \, 2)$ listesi $g = -1$ verir.

```go file=examples/G6/monodromy/genus.go region=genus
// Genus returns the genus g of a branched covering of degree n of a surface
// of genus h with the local monodromies sigmas, by the Riemann-Hurwitz
// formula 2g - 2 = n(2h - 2) + R with R = sum of n - cycles(sigma).
func Genus(n, h int, sigmas [][]int) (int, error) {
    if n < 1 || h < 0 {
        return 0, fmt.Errorf("monodromy: degree %d and genus %d", n, h)
    }
    R := 0
    for _, s := range sigmas {
        if len(s) != n {
            return 0, fmt.Errorf("monodromy: %v is not in S_%d", s, n)
        }
        c, err := Cycles(s)
        if err != nil {
            return 0, err
        }
        R += n - c
    }
    if R%2 != 0 {
        return 0, fmt.Errorf("monodromy: R = %d is odd", R)
    }
    return 1 + n*(h-1) + R/2, nil
}
```

Simit ve $\wp$ için @prop:brc-wp-degree, $n = 2$, $h = 0$ ve $e = 2$ olan dört nokta verir. Formül $2g - 2 = 2(-2) + 4 = 0$ der, dolayısıyla, olması gerektiği gibi, $g = 1$'dir. $z \mapsto z^n$ için $-2 = n(-2) + 2(n - 1)$ der. @eq:brc-riemann-hurwitz içindeki toplam negatif olmadığından, formül her dallanmış örtü için $g \ge h$ verir.

## Hipereliptik yüzeyler

::: definition def:brc-hyperelliptic (Hipereliptik yüzey) {lean="none: the definition uses the genus of a compact surface, which Mathlib does not have"}
Cinsi $g \ge 2$ olan kompakt bir Riemann yüzeyine, $\mathbb{P}^1$'e giden, derecesi $2$ olan dallanmış bir örtüsü varsa **hipereliptik Riemann yüzeyi** (hyperelliptic Riemann surface) denir.
:::

$h \in \mathbb{C}[x]$'in derecesi $N \ge 1$ ve birbirinden farklı $N$ kökü olsun ve $m = \lceil N/2 \rceil$ olsun. $X$, $y^2 = h(x)$ afin eğrisinin, $k(u) = u^{2m} h(1/u)$ olmak üzere $v^2 = k(u)$ afin eğrisine, $x \ne 0$, $u \ne 0$ boyunca $u = 1/x$ ve $v = y/x^m$ ile yapıştırılmasıyla elde edilsin. Bu, $x^5 - 1$ için @eq:rsurf-second-chart içindeki inşadır.

::: proposition prop:brc-hyperelliptic-genus ($y^2 = h(x)$'in cinsi) {lean="none: the proof needs the Riemann-Hurwitz formula and the charts of the curve y² = h(x), and Mathlib has neither"}
$X$ yüzeyi kompakttır, $x$ fonksiyonu $2m$ dal noktası olan, derecesi $2$ olan dallanmış bir $X \to \mathbb{P}^1$ örtüsüdür ve $X$'in cinsi $m - 1$'dir. Demek ki $g \ge 2$ olmak üzere $N = 2g + 1$ ya da $N = 2g + 2$ için $X$, cinsi $g$ olan hipereliptik bir yüzeydir.
:::

::: proof
$k$ polinomunun kökleri, $h$'nin $a \ne 0$ kökleri için $1/a$'lardır; $N$ tek sayı olduğunda bir de $0$ basit köküdür. Demek ki $k$'nin kökleri birbirinden farklıdır, ikinci afin eğri pürüzsüzdür ve $X$, Kısım 1.7'deki gibi kompakttır. Bağlantılıdır, çünkü iki afin eğri de @prop:rsurf-hyperelliptic-chart gereğince bağlantılıdır ve kesişirler. $h(x_0) \ne 0$ ise $x_0 \in \mathbb{C}$'nin üzerinde iki nokta vardır. $h$'nin her kökünün üzerinde, Kısım 2.1'deki hesap gereğince, $e = 2$ olan yalnız bir nokta vardır. $N$ çift sayıysa $k(0)$, $h$'nin başkatsayısıdır, bu yüzden $u = 0$ iki nokta, $v = \pm \sqrt{k(0)}$ verir ve dallanma yoktur. $N$ tek sayıysa $u = 0$, $k$'nin basit bir köküdür, bu yüzden $\infty$'un üzerinde $e = 2$ olan yalnız bir nokta vardır. İki durumda da $e = 2$ olan $2m$ dallanma noktası vardır. O zaman @eq:brc-riemann-hurwitz, $2g - 2 = 2(-2) + 2m$, dolayısıyla $g = m - 1$ verir.
:::

$y^2 = x^5 - 1$'in yüzeyinin cinsi $2$'dir. $N = 3$ ve $N = 4$ durumları $1$ cinsini verir; @thm:ell-differential-equation teoremindeki $y^2 = 4x^3 - g_2 x - g_3$ kübiği bunlardan biridir. @fig:brc-hyperelliptic-cuts aynı yüzeyi kesilmiş iki küreden kurar. Her hipereliptik yüzey böyle bir denklemin yüzeyidir, ama ispat, Kısım 2.6'nın varlık teoreminin, Bölüm 8'in ispatladığı cebirsel biçimini gerektirir.

::: figure fig:brc-hyperelliptic-cuts {fig=g6-brc-hyperelliptic-cuts width=0.85}
$\mathbb{P}^1$'in iki kopyası; her biri, $y^2 = x^5 - 1$'in altı dal noktasını ikişer ikişer birleştiren ve biri $\infty$'da biten üç yay boyunca kesilmiştir. Aynı harfle işaretlenen kenarlar çapraz yapıştırılır. Sonuç, üç tüple birleştirilmiş iki küredir, yani cinsi $2$ olan bir yüzeydir.
:::

::: check chk:brc-riemann-hurwitz
1. @eq:brc-riemann-hurwitz eşitliğini, @chk:brc-degree içindeki dallanma noktalarıyla, $z \mapsto z^2 + 1/z^2$ için kontrol edin.
2. $y^2 = x^7 - x$'in yüzeyinin cinsini ve $\infty$'un üzerindeki noktalarının sayısını bulun.
3. Cinsi $1$ olan bir yüzeyin, cinsi $2$ olan bir yüzey üzerine giden, derecesi $3$ olan dallanmış bir örtüsü olabilir mi?
:::
