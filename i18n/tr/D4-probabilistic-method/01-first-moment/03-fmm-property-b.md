---
title: "Hiperçizgeler ve B özelliği"
source: content/D4-probabilistic-method/01-first-moment/03-fmm-property-b.md
source_hash: "cfa4b486"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir çizge 2-kümelerden oluşan bir ailedir. Birçok problem daha büyük kümeler ister; sonlu bir geometrinin doğruları ya da bir liste boyamasının listeleri böyledir. Bu kısım böyle bir ailenin noktalarını, ailenin hiçbir kümesi [[monochromatic|tek renkli]] olmayacak biçimde boyar ve her boyamayı engellemek için kaç küme gerektiğini bulur.

## Hiperçizgeler

::: definition def:fmm-hypergraph (Hiperçizge)
Köşe de denen noktalardan oluşan sonlu bir $V$ kümesi ile $V$'nin boş olmayan, ayrıt denen alt kümelerinden oluşan bir $E$ kümesinin verdiği $H = (V, E)$ ikilisine **hiperçizge** (hypergraph) denir. $k \ge 1$ olsun. Her ayrıtın tam olarak $k$ noktası varsa $H$ hiperçizgesine **k-düzgün hiperçizge** (k-uniform hypergraph) denir. Bir $k$ için $k$-düzgün olan bir hiperçizgeye **düzgün hiperçizge** (uniform hypergraph) denir.
:::

::: lean def:fmm-hypergraph
:::

2-düzgün bir hiperçizge, basit bir çizgedir. @fig:fmm-fano içindeki 7 noktalı düzlemin doğruları, 7 ayrıtlı bir 3-düzgün hiperçizge oluşturur. $n$ noktalı bir kümenin bütün $k$ elemanlı alt kümeleri, $\binom{n}{k}$ ayrıtlı tam $k$-düzgün hiperçizgeyi oluşturur.

::: definition def:fmm-property-b (B özelliği)
$V$'nin kırmızı ve mavi iki renkle, hiçbir ayrıt tek renkli olmayacak biçimde bir boyaması varsa $H = (V, E)$ hiperçizgesinin **B özelliği** (property B) vardır. Böyle bir boyama $H$ için iyidir.
:::

::: lean def:fmm-property-b
:::

Ad, F. Bernstein'ı (1908) onurlandırır. Bir çizgenin B özelliği ancak ve ancak [[bipartite-graph|iki parçalı bir çizge]] ise vardır. Ayrıt çıkarmak B özelliğini korur; bu yüzden B özelliği olmayan bir $k$-düzgün hiperçizgenin en az kaç ayrıtı olabileceğini soruyoruz.

::: definition def:fmm-m-k ($m(k)$ sayısı)
$k \ge 2$ için $m(k)$, B özelliği olmayan bir $k$-düzgün hiperçizgenin ayrıt sayısının alabileceği en küçük değer olsun.
:::

::: lean def:fmm-m-k
:::

Üçgenin köşelerinin, her ayrıtta iki rengin de bulunduğu bir 2-boyaması yoktur ve en çok 2 ayrıtlı her çizge bir ormandır, dolayısıyla iki parçalıdır. Demek ki $m(2) = 3$. $2k - 1$ nokta üzerindeki tam $k$-düzgün hiperçizgenin B özelliği yoktur: her boyamada bir renkte en az $k$ nokta vardır ve bunlar bir ayrıt içerir. Demek ki $m(k) \le \binom{2k-1}{k} < 4^k$.

## Rastgele bir boyama

::: theorem thm:fmm-property-b-lower (Erdős)
$k \ge 2$ olsun. Ayrıt sayısı $2^{k-1}$'den küçük olan her $k$-düzgün hiperçizgenin B özelliği vardır. Dolayısıyla $m(k) \ge 2^{k-1}$.
:::

::: proof
$H = (V, E)$, $|E| < 2^{k-1}$ olan $k$-düzgün bir hiperçizge olsun. Her noktayı hilesiz bir parayla, birbirinden bağımsız olarak kırmızıya ya da maviye boyayın. Bir $e$ ayrıtı, $k$ noktasının hepsi kırmızı ya da hepsi mavi olduğunda tek renklidir ve bunun olasılığı $2 \cdot 2^{-k} = 2^{1-k}$'dir. $X$, tek renkli ayrıtların sayısı olsun. @eq:fmm-mean-count gereğince
$$
\mathbb{E} X = |E| \, 2^{1-k} < 1.
$$
@eq:fmm-first-moment gereğince $\mathbb{P}(X = 0) > 0$. Demek ki tek renkli ayrıtı olmayan bir boyama vardır ve $H$'nin B özelliği vardır.
:::

::: lean thm:fmm-property-b-lower
:::

İspat bir boyamadan fazlasını verir. Rastgele bir boyama en az $1 - |E| \, 2^{1-k}$ olasılıkla iyidir. İyi bir boyama gelene kadar boyama çekersek, çekiliş sayısının dağılımı geometriktir ve beklenen değeri en çok $1/(1 - |E| \, 2^{1-k})$'dir.

::: algorithm alg:fmm-random-coloring (İyi biri gelene kadar rastgele boyamalar)
```go file=examples/D4/propertyb/propertyb.go region=randomcoloring
// RandomColoring colors each point red or blue by a fair coin, and tries
// again while some edge is monochromatic, at most tries times. It returns the
// set of red points and the number of colorings drawn; ok is false when all
// tries failed.
func RandomColoring(rng *rand.Rand, h Hypergraph, tries int) (red uint64, used int, ok bool) {
    for used = 1; used <= tries; used++ {
        red = rng.Uint64() >> uint(64-h.N)
        if h.Monochromatic(red) == 0 {
            return red, used, true
        }
    }
    return 0, tries, false
}
```
:::

Paketin testi, 20 nokta üzerinde 15 rastgele ayrıttan oluşan 5-düzgün bir aile alır; bu yüzden sınır, her çekilişin en az $1/16$ olasılıkla iyi olduğunu söyler. PCG(2, 0) üreteciyle yapılan $10\,000$ çalıştırmada çekiliş sayısının ortalaması yaklaşık $2.27$ oldu. $|E| \, 2^{1-k}$ sınırı, iki kötü ayrıtı olan bir boyamayı iki kez sayar; bu yüzden iyi bir çekilişin gerçek olasılığı çok daha büyüktür.

## Rastgele bir hiperçizge

::: theorem thm:fmm-property-b-upper (Erdős) {lean="none: a random choice of edges and an optimization in `n`, with an asymptotic constant; the proof is long"}
Her $k \ge 2$ için $m(k) < k^2 2^k$. Üstelik $k \to \infty$ iken $m(k) \le (1 + o(1)) \frac{\sqrt e \ln 2}{2} k^2 2^k$.
:::

::: proof
$k$ çift sayıysa $v = k^2$, $k$ tek sayıysa $v = k^2 + 1$ olsun. O zaman $v = 2u$ çift sayıdır ve $u \ge k$ olur. $V$, $v$ noktalı bir küme olsun ve $p$ şu sayı olsun:
$$
p = \frac{2 \binom{u}{k}}{\binom{v}{k}}.
$$
$V$'nin $k$ elemanlı $F_1, \dots, F_m$ alt kümelerini, her biri $\binom{v}{k}$ alt kümenin hepsi arasında düzgün dağılımlı olacak biçimde, birbirinden bağımsız olarak seçin. Tekrarlara izin vardır.

$V$'nin $a$ kırmızı ve $v - a$ mavi noktalı bir $\chi$ boyamasını sabitleyin. Düzgün dağılımla seçilen $k$ elemanlı bir alt küme $\chi$ altında $f(a)/\binom{v}{k}$ olasılıkla tek renklidir; burada $f(a) = \binom{a}{k} + \binom{v-a}{k}$. Pascal kuralı gereğince $f(a + 1) - f(a) = \binom{a}{k-1} - \binom{v-a-1}{k-1}$. $a < u$ için $a \le u - 1 < u \le v - a - 1$'dir, bu yüzden $f(a + 1) \le f(a)$. $f(a) = f(v - a)$ olduğundan $f$'nin en küçük değeri $f(u) = 2\binom{u}{k}$'dir. Demek ki her $F_i$, $\chi$ altında en az $p$ olasılıkla tek renklidir ve
$$
\mathbb{P}(\text{hiçbir } F_i \text{ şu boyamada tek renkli değil: } \chi) \le (1 - p)^m \le e^{-pm}.
$$
$2^v$ boyama vardır. Birleşim sınırı (@thm:union-bound) gereğince, bütün $F_i$'ler için iyi olan bir boyama bulunması olasılığı en çok $2^v e^{-pm}$'dir. Bu, $m > v \ln 2/p$ olduğunda 1'den küçüktür. $m = \lfloor v \ln 2/p \rfloor + 1$ alın. O zaman $F_1, \dots, F_m$'nin, hiçbir iyi boyaması olmayan bir seçimi vardır. Bunların arasındaki birbirinden farklı kümeler, en çok $m$ ayrıtlı ve B özelliği olmayan $k$-düzgün bir hiperçizge oluşturur, dolayısıyla $m(k) \le m$.

Geriye $p$'yi alttan sınırlamak kalır. Şu eşitlik vardır:
$$
\frac{\binom{u}{k}}{\binom{v}{k}} = \prod_{i=0}^{k-1} \frac{u - i}{2u - i} = 2^{-k} \prod_{i=0}^{k-1} (1 - x_i), \qquad x_i = \frac{i}{v - i}.
$$
$v - i \ge k^2 - k + 1$ olduğundan her $x_i \le (k - 1)/(k^2 - k + 1) < 1/k \le 1/2$'dir. Ayrıca $\sum_i x_i \le \frac{k(k-1)/2}{k^2 - k + 1} < \frac12$ ve $\sum_i x_i^2 \le \frac1k \sum_i x_i < \frac{1}{2k}$ olur. $0 \le x \le 1/2$ için $\ln(1 - x) = -x - x^2/2 - x^3/3 - \cdots$ serisi en az $-x - \frac{x^2}{2}(1 + x + x^2 + \cdots) = -x - \frac{x^2}{2(1-x)} \ge -x - x^2$'dir. Demek ki $1 - x \ge e^{-x - x^2}$ ve
$$
p \ge 2^{1-k} \exp\Big(-\sum_i x_i - \sum_i x_i^2\Big) \ge 2^{1-k} e^{-1/2 - 1/(2k)}.
$$
Dolayısıyla
$$
m \le \frac{v \ln 2}{p} + 1 \le (k^2 + 1) \ln 2 \cdot 2^{k-1} e^{1/2 + 1/(2k)} + 1.
$$ {#eq:fmm-property-b-upper}
$k^2 2^k$ ile bölün. $k = 2$ için oran $\frac54 \cdot \frac{\ln 2}{2} e^{3/4} + \frac{1}{16} < 0.92 + 0.07 < 1$'dir. $k \ge 3$ için en çok $\frac{10}{9} \cdot \frac{\ln 2}{2} e^{2/3} + \frac{1}{72} < 0.77$'dir. Demek ki $m(k) < k^2 2^k$. $k \to \infty$ iken $(k^2 + 1)/k^2 \to 1$ ve $e^{1/(2k)} \to 1$ olur; bu, ikinci iddiayı verir.
:::

Sabit $\sqrt e \ln 2/2 \approx 0.571$'dir. Demek ki $m(k)$'nin iki sınırı arasında $k^2$ mertebesinde bir çarpan farkı vardır. @fig:fmm-property-b bu sınırları küçük $k$ için gösteriyor.

::: figure fig:fmm-property-b {fig=d4-fmm-property-b width=0.85}
$k = 2, \dots, 14$ için $m(k)/2^k$ sınırları, 2 tabanında logaritmik ölçekte. Kesikli $1/2$ doğrusu @thm:fmm-property-b-lower teoreminin alt sınırıdır. Noktalar, @thm:fmm-property-b-upper teoreminin ispatındaki $m$ sayısıdır; $k^2$ ile $0.571 k^2$ eğrileri arasındadırlar. İçi boş noktalar gerçek değerler $m(2) = 3$ ve $m(3) = 7$'dir.
:::

İspat her $k$ için geçerlidir, ama küçük $k$ için kabadır: $m(2) \le 9$, $m(3) \le 42$ ve $m(4) \le 145$ verir. Paketin testi, $v = 10$ nokta üzerinde PCG(3, 0) üreteciyle rastgele 3-küme aileleri çeker. 42 ayrıtlı 1000 aileden 944'ünün B özelliği yoktu. 20 ayrıtlı 1000 aileden 59'unun B özelliği yoktu.

## Fano düzlemi

$k = 3$ için küçük ve ünlü bir örnek vardır. 7 modülündeki kalan sınıfları üzerinde yedi $\{i, i + 1, i + 3\}$ doğrusunu alın. $0, 1, 3$'ün farkları $\pm 1$, $\pm 2$, $\pm 3$'tür ve bunlar sıfırdan farklı bütün kalan sınıflarıdır. Demek ki herhangi iki nokta tek bir doğru üzerindedir ve iki doğru en çok bir noktada kesişir. Her nokta 3 doğru üzerindedir, çünkü ondan geçen doğrular öteki 6 noktayı ikişer ikişer örter.

::: figure fig:fmm-fano {fig=d4-fmm-fano width=0.9}
B özelliği olmayan 3-düzgün bir hiperçizge olarak 7 noktalı ve 7 doğrulu düzlem. (a) 7 modülündeki $\{i, i + 1, i + 3\}$ doğruları: üç kenar, üç kenarortay ve çember. (b) Tek renkli bir doğrusu, mavi $\{0, 1, 3\}$ doğrusu olan bir boyama. 128 boyamanın hiçbirinde tek renkli doğru sayısı birden az değildir.
:::

::: proposition prop:fmm-m3 ($m(3)$'ün değeri) {lean="none: `m(3) ≤ 7` is a finite check, but `m(3) ≥ 7` ranges over all vertex sets"}
@fig:fmm-fano içindeki yedi doğru, B özelliği olmayan 3-düzgün bir hiperçizge oluşturur ve $m(3) = 7$'dir.
:::

::: proof
7 noktayı kırmızı ve maviye boyayın ve $C$, en az 4 noktalı bir renk sınıfı olsun. $|C| \ge 5$ ise öteki sınıfın en çok 2 noktası vardır. Verilen iki noktanın en az birinden geçen en çok $3 + 3 - 1 = 5$ doğru vardır, bu yüzden $C$'nin içinde kalan bir doğru vardır. $|C| = 4$ olsun ve $C$'nin hiçbir doğru içermediğini varsayalım. O zaman her doğrunun $C$ ile en çok 2 ortak noktası vardır, bu yüzden $C$'nin 6 nokta ikilisi, her birinde $C$'nin 2 noktası bulunan 6 farklı doğru üzerindedir. Bunlar, $C$'nin bir noktası ile ondan geçen bir doğrudan oluşan 12 ikili verir. Her nokta 3 doğru üzerinde olduğundan böyle ikililerin sayısı tam olarak $4 \cdot 3 = 12$'dir. Demek ki yedinci doğru $C$'ye hiç değmez ve öteki renk sınıfının kendisidir. Her durumda tek renkli bir doğru vardır ve $m(3) \le 7$ olur.

$m(3) \ge 7$ için $H$, en çok 6 ayrıtlı ve B özelliği olmayan 3-düzgün bir hiperçizge olsun. Herhangi bir ayrıtı çıkarmanın B özelliğini verdiğini varsayabiliriz ve hiçbir ayrıtta olmayan noktaları atarız. O zaman her nokta en az 2 ayrıttadır. Gerçekten de $v$ yalnızca bir $e$ ayrıtında olsun. $e$ çıkarılmış $H$'nin iyi bir boyaması ya $H$ için de iyidir ya da $e$'yi tek renkli yapar; ikinci durumda $v$'nin rengini değiştirmek $e$'yi iyi yapar ve başka hiçbir ayrıtı değiştirmez. Demek ki $3|E| \ge 2|V|$ ve $H$'nin en çok 9 noktası vardır. Ayrıt eklemek, B özelliğinin yokluğunu korur. Böylece $0, \dots, 8$ noktaları üzerinde, biri $\{0, 1, 2\}$ olan ve B özelliği olmayan 6 farklı ayrıt elde ederiz. Program, öteki 83 üçlüden 5 ayrıtın daha bütün seçimlerini, yani $\binom{83}{5} = 29\,034\,396$ aileyi dener ve her biri için @alg:fmm-property-b-search ile iyi bir boyama bulur. Bu çelişki $m(3) \ge 7$ olduğunu gösterir.
:::

::: algorithm alg:fmm-property-b-search (İyi bir boyama arama)
```go file=examples/D4/propertyb/propertyb.go region=search
// PropertyB goes through all 2^N colorings, N <= 30, and returns the set of
// red points of a coloring with no monochromatic edge; ok is false when there
// is none. The point N-1 stays blue, since swapping the colors keeps a good
// coloring good.
func PropertyB(h Hypergraph) (red uint64, ok bool) {
    for red = 0; red < 1<<uint(h.N-1); red++ {
        if h.Monochromatic(red) == 0 {
            return red, true
        }
    }
    return 0, false
}
```
:::

Fano düzlemi güçlü bir anlamda minimal bir örnektir. Herhangi bir $L$ doğrusunu çıkarın, $L$'nin noktalarını kırmızıya, öteki dört noktayı maviye boyayın. Öteki her doğru $L$ ile tek bir noktada kesişir, bu yüzden bir kırmızı ve iki mavi noktası vardır. Bir bilgisayar araması $m(4) = 23$ verir; $k \ge 5$ için $m(k)$ bilinmemektedir. Radhakrishnan ve Srinivasan alt sınırı $c \sqrt{k/\ln k} \, 2^k$'ye yükseltti; $C k^2 2^k$ üst sınırı ise hâlâ bilinen en iyi sınırdır.

::: check chk:fmm-property-b
1. Bir noktalı bir ayrıtı olan bir hiperçizgenin B özelliği var mıdır?
2. 7 ayrıtlı her 4-düzgün hiperçizgenin B özelliği olduğunu @thm:fmm-property-b-lower ile gösterin.
3. @thm:fmm-property-b-upper teoreminin $k = 2$ için ispatında $v$, $u$ ve $p$'yi hesaplayın.
:::
