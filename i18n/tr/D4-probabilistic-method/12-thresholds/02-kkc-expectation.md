---
title: "Beklenen değer eşiği"
source: content/D4-probabilistic-method/12-thresholds/02-kkc-expectation.md
source_hash: "b0e137d3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir eşik için en kolay alt sınır, Bölüm 4'ün birinci moment yöntemidir. $X_p$'nin içindeki minimal elemanların beklenen sayısı en çok $1/2$ ise Markov eşitsizliği gereğince $\mu_p(\mathcal{F}) \le 1/2$, dolayısıyla $p \le p_c(\mathcal{F})$ olur. Bölümün başı, bu sınırın zayıf olabileceğini gösterdi. Seçilen hiçbir üçlüde bulunmayan bir köşe, eşlemelerin beklenen sayısı $1$'e ulaşmadan çok önce bir mükemmel eşlemeyi engeller. Çare, minimal elemanları değil, başka kümeleri saymaktır.

## Örtüler

::: definition def:kkc-cover (Örtü, $p$-küçük, beklenen değer eşiği)
$\mathcal{F}$, sonlu bir $X$ kümesinin alt kümelerinden oluşan, minimal elemanlarının ailesi $\mathcal{H}$ olan, aşikâr olmayan bir yukarı küme olsun. $\mathcal{F}$'nin bir *örtüsü*, $X$'in alt kümelerinden oluşan ve şu özelliği olan bir $\mathcal{G}$ ailesidir: her $S \in \mathcal{H}$ kümesi, $\mathcal{G}$'nin bir üyesini içerir. Onun $p$'deki *bedeli* $\sum_{T \in \mathcal{G}} p^{|T|}$'dir. $p$'de bedeli en çok $1/2$ olan bir örtüsü varsa yukarı küme *$p$-küçüktür*. $\mathcal{F}$'nin $p$-küçük olduğu en büyük $p \in [0, 1]$ sayısına **beklenen değer eşiği** (expectation threshold) denir ve bu sayı $q(\mathcal{F})$ ile gösterilir.
:::

::: lean def:kkc-cover
:::

Bedel bir beklenen değerdir: $\mathbb{P}(T \subseteq X_p) = p^{|T|}$ olduğundan, $\mathcal{G}$'nin $p$'deki bedeli, $\mathcal{G}$'nin $X_p$'nin içinde kalan üyelerinin beklenen sayısıdır. Demek ki $\mathcal{F}$'nin $p$-küçük olması, şöyle bir aile bulunması demektir: $\mathcal{F}$'nin her üyesi bu ailenin bir üyesini içerir ve beklenen sayı en çok $1/2$'dir. $\mathcal{H}$ ailesi bir örtüdür ve onun bedeli, bölümün başındaki birinci moment sınırıdır. $X$'in $N$ noktası da, $1$ büyüklüğündeki kümeler olarak, bir örtü oluşturur, çünkü hiçbir minimal eleman boş değildir.

En büyük $p$'nin var olduğunu kontrol edelim. Bir örtünün, hiçbir minimal elemanın içinde kalmayan bir üyesi hiçbir şeyi örtmez ve atılabilir. Dolayısıyla üyeleri minimal elemanların içinde kalan örtüleri alabiliriz. Bunlar sonlu sayıdadır ve her birinin bedeli, $p$'nin $[0, 1]$ üzerinde azalmayan bir polinomudur. Demek ki $p$'deki en küçük bedel $c(p)$ süreklidir ve azalmaz. $p = 0$'da $\mathcal{H}$ örtüsünün bedeli $0$'dır, çünkü hiçbir $S \in \mathcal{H}$ boş değildir. $p = 1$'de her örtünün bedeli en az $1$'dir. Demek ki $\mathcal{F}$, ancak ve ancak $p$, $0 < q < 1$ olan kapalı bir $[0, q]$ aralığındaysa $p$-küçüktür ve bu $q$, $q(\mathcal{F})$'dir.

::: theorem thm:kkc-q-le-pc (Beklenen değer eşiği bir alt sınırdır)
$\mathcal{F}$ aşikâr olmayan bir yukarı küme olsun. $\mathcal{F}$, $p$-küçükse $\mu_p(\mathcal{F}) \le 1/2$'dir. Özel olarak $q(\mathcal{F}) \le p_c(\mathcal{F})$ olur.
:::

::: proof
$\mathcal{G}$, $p$'de bedeli en çok $1/2$ olan bir örtü olsun. $X_p \in \mathcal{F}$ ise $X_p$ bir $S$ minimal elemanı, $S$ de $\mathcal{G}$'nin bir $T$ üyesini içerir. Demek ki $X_p \in \mathcal{F}$ olayı, $T \in \mathcal{G}$ üzerinden $T \subseteq X_p$ olaylarının birleşiminin içindedir. Birleşim sınırı gereğince (@thm:union-bound)
$$ \mu_p(\mathcal{F}) \le \sum_{T \in \mathcal{G}} \mathbb{P}(T \subseteq X_p) = \sum_{T \in \mathcal{G}} p^{|T|} \le \frac{1}{2} . $$
Yukarı küme $q = q(\mathcal{F})$'de $q$-küçüktür, dolayısıyla $\mu_q(\mathcal{F}) \le 1/2 = \mu_{p_c}(\mathcal{F})$ olur. $\mu_p(\mathcal{F})$, $p$'ye göre kesin artan olduğundan bu, $q(\mathcal{F}) \le p_c(\mathcal{F})$ verir.
:::

::: lean thm:kkc-q-le-pc
:::

::: example ex:kkc-q-small (Üç yukarı kümenin beklenen değer eşikleri)
@ex:kkc-three-families örneğindeki yukarı kümeleri alın. $\mathcal{F}_1$ için minimal eleman $\{1, 2\}$'dir ve denenecek örtüler $\{\{1, 2\}\}$, $\{\{1\}\}$, $\{\{2\}\}$ ve $\{\emptyset\}$'dir. En küçük bedel $p^2$'dir, dolayısıyla $q(\mathcal{F}_1) = 1/\sqrt{2} = p_c(\mathcal{F}_1)$ olur. $\mathcal{F}_2$ için minimal elemanlar $\{1\}$, $\{2\}$ ve $\{3\}$'tür ve bedeli $1$'in altında olan bir örtü üçünü de içermek zorundadır. Bedeli $3p$'dir, dolayısıyla $q(\mathcal{F}_2) = 1/6$'dır; bu, $p_c(\mathcal{F}_2) \approx 0.2063$'ün altındadır. $\mathcal{F}_3$ için $K_4$'ün üç mükemmel eşlemesi ayrıktır. Ucuz bir örtü, her eşlemenin ya $p^2$ bedelle kendisini ya da $p$ bedelle ayrıtlarından birini alır. $p < 1$ için eşlemeler daha ucuzdur, dolayısıyla $3 p^2 \le 1$ olduğu sürece en küçük bedel $3 p^2$'dir ve $q(\mathcal{F}_3) = 1/\sqrt{6} \approx 0.4082$'dir.
:::

Örnekte $p_c/q$ en çok $1.24$'tür. Aradaki fark, minimal elemanların büyüklüğüyle birlikte büyür. Tablonun son iki satırı, bir ızgaranın her satırla kesişen alt kümelerinin yukarı kümesini kullanır; onu bu kısmın sonunda inceleriz. Bir sonraki alt başlıktaki program, $27$ minimal elemanın bulunduğu son satır dışında $q$'nun değerlerini bulur. Orada, @prop:kkc-log-gap önermesinin ispatı her örtü için $\sum_T 3^{-|T|} \ge 1$ olduğunu gösterir. $|T| \le 3$ alabiliriz, dolayısıyla $p \le 1/3$ için bedel en az $(3p)^3$'tür ve $q = 54^{-1/3}$'tür. @fig:kkc-cover bu yukarı kümenin iki örtüsünü gösteriyor.

| Yukarı küme | $\ell$ | $q$ | $p_c$ |
|---|---|---|---|
| $\{1, 2\}$'yi içerir | $2$ | $0.7071$ | $0.7071$ |
| $\{1, 2, 3\}$ ile kesişir | $1$ | $0.1667$ | $0.2063$ |
| $K_4$'ün mükemmel eşlemesi | $2$ | $0.4082$ | $0.4542$ |
| $K_6$'nın mükemmel eşlemesi | $3$ | $0.3218$ | $0.3857$ |
| $2 \times 2$ ızgaranın iki satırıyla da kesişir | $2$ | $0.3536$ | $0.4588$ |
| $3 \times 3$ ızgaranın bütün satırlarıyla kesişir | $3$ | $0.2646$ | $0.4092$ |

::: figure fig:kkc-cover {fig=d4-kkc-cover width=1}
Her satırla kesişen kümelerin yukarı kümesi için, satırları kutu içinde olan $3 \times 3$ ızgaranın iki kopyası. Solda bir minimal eleman: her satırda bir nokta. Bunlardan $27$ tane vardır ve hepsinden oluşan örtünün bedeli $27 p^3$'tür; bu, $p \le 54^{-1/3} \approx 0.2646$ için en çok $1/2$'dir. Sağda, üst satırın üç noktasından oluşan örtü: her minimal eleman bunlardan birini içerir ve bedel $3p$'dir; bu, $p \le 1/6$ için en çok $1/2$'dir.
:::

## $q$'yu hesaplama

Bir program $c(p)$ en küçük bedelini, minimal eleman kümeleri üzerinde dinamik programlamayla bulur. $\mathcal{H} = \{h_0, \dots, h_{m-1}\}$ olsun. @thm:kkc-q-le-pc teoreminden önceki açıklama gereğince bir örtünün her $T$ üyesini bir $h_j$'nin içinde alabiliriz. Böyle bir $T$ için $\mathrm{cov}(T)$, $T \subseteq h_i$ olan $i$ indislerinin kümesi olsun.

::: algorithm alg:kkc-expectation-threshold (Bir örtünün en küçük bedeli)
1. her $j < m$ ve her $T \subseteq h_j$ için $\big( \mathrm{cov}(T), p^{|T|} \big)$ ikilisini $j$'nin listesinde saklayın
2. $[m] = \{0, \dots, m - 1\}$ olsun, $best[\emptyset] = 0$ yapın ve öteki her $c \subseteq [m]$ için $best[c] = \infty$ yapın
3. her $c \ne [m]$ için, ikili sayı olarak artan sırada: $j$, $c$'de olmayan en küçük indis olsun; $j$'nin listesindeki her $(d, w)$ ikilisi için $best[c \cup d] = \min(best[c \cup d], best[c] + w)$ yapın
4. $best[[m]]$'yi döndürün
:::

$j \in d$ ve $j \notin c$ olduğundan $c \cup d$ kümesi, ikili sayı olarak $c$'den büyüktür. Dolayısıyla 3. adım $c$'ye geldiğinde $best[c]$ artık değişmez. Her sonlu $best[c]$ değeri, $i \in c$ olan $h_i$'leri örten bir ailenin bedelidir, dolayısıyla sonuç en az $c(p)$'dir. Tersine, $\mathcal{G}$, üyeleri minimal elemanların içinde olan, en küçük bedelli bir örtü olsun. $c = \emptyset$ ile başlayın ve her adımda $j$, $c$'de olmayan en küçük indis olsun. Bir $T \in \mathcal{G}$, $h_j$'nin içinde kalır ve $j \notin c$ olduğundan $T$ henüz kullanılmamıştır. 3. adım, $p^{|T|}$ bedelle $c$'den $c \cup \mathrm{cov}(T)$'ye geçer. Bu yürüyüş, $\mathcal{G}$'nin birbirinden farklı üyelerini kullandıktan sonra $[m]$'de biter, dolayısıyla $best[[m]] \le c(p)$ olur.

```go file=examples/D4/thresholds/thresholds.go region=cover-dp
type piece struct {
    cov  int     // the minimal elements that contain T
    cost float64 // p^|T|
}
pieces := make([][]piece, m) // pieces[j]: the sets T inside h[j]; one of them covers h[j]
for j, s := range h {
    for t := s; ; t = (t - 1) & s {
        cov := 0
        for i, u := range h {
            if t&^u == 0 {
                cov |= 1 << i
            }
        }
        pieces[j] = append(pieces[j], piece{cov, math.Pow(p, float64(size(t)))})
        if t == 0 {
            break
        }
    }
}
full := 1<<m - 1
best := make([]float64, full+1) // best[c]: the least cost of a family that covers the members in c
for c := 1; c <= full; c++ {
    best[c] = math.Inf(1)
}
for c := 0; c < full; c++ {
    j := bits.TrailingZeros(uint(^c)) // the first member that c does not cover
    for _, pc := range pieces[j] {
        d := c | pc.cov
        best[d] = min(best[d], best[c]+pc.cost)
    }
}
```

Program en çok $2^m \sum_j 2^{|h_j|}$ adım alır, dolayısıyla küçük aileler için uygundur. O zaman $q(\mathcal{F})$, $c(p) = 1/2$'nin köküdür ve $c$ sürekli olduğundan ve azalmadığından @alg:kkc-critical algoritmasının ikiye bölmesi onu bulur. Testler sonucu, $40$ rastgele aile üzerinde bütün örtülerde yapılan bir aramayla karşılaştırır.

## $K_n$'nin mükemmel eşlemeleri

$n$ çift sayı olsun ve $\mathcal{F}$, $K_n$'nin bir mükemmel eşleme içeren ayrıt kümelerinin yukarı kümesi olsun. İki örtü $q(\mathcal{F})$ için alt sınırlar verir. Her mükemmel eşlemenin $1$ köşesinde bir ayrıtı vardır, dolayısıyla $1$ köşesindeki $n - 1$ ayrıt, bedeli $(n - 1) p$ olan bir örtü oluşturur. $(n - 1)!! = (n - 1)(n - 3) \cdots 1$ mükemmel eşleme, bedeli $(n - 1)!! \, p^{n/2}$ olan bir örtü oluşturur. Demek ki
$$ q(\mathcal{F}) \ge \max \Big\{ \frac{1}{2(n - 1)} , \big( 2 (n - 1)!! \big)^{-2/n} \Big\} . $$ {#eq:kkc-pm-q-low}
Stirling formülü gereğince büyük $n$ için $\big( (n - 1)!! \big)^{2/n}$, $n/e$'ye yakındır, dolayısıyla ikinci sınır $e/n$'ye yakındır. @sec:kkc-conjecture kısmında $q(\mathcal{F}) < \big( (n - 1)!! \big)^{-2/n}$ olduğunu gösteririz. Stirling formülündeki sınırlar $(n - 1)!! > (n/e)^{n/2}$ verir, dolayısıyla $n \, q(\mathcal{F})$, $e$'nin altında kalır.

Kritik olasılık, $\ln n$ mertebesinde bir çarpanla daha büyüktür. Yalıtılmış köşesi olan bir çizgenin mükemmel eşlemesi yoktur. $p = \ln n / n$'de $G(n, p)$'nin yalıtılmış köşesi olmaması olasılığı $e^{-1}$'e yakınsar ($c = 0$ ile @thm:gnp-isolated-poisson). $e^{-1} < 1/2$ olduğundan, bütün büyük $n$ için $p = \ln n / n$'de $\mu_p(\mathcal{F}) < 1/2$, dolayısıyla $p_c(\mathcal{F}) > \ln n / n$ elde ederiz. @prop:gnp-hamilton gereğince $n \, p_c(\mathcal{F}) - \ln n$, $-\ln \ln 2 \approx 0.367$'ye yakınsar. @fig:kkc-gap iki eşiği karşılaştırıyor.

::: figure fig:kkc-gap {fig=d4-kkc-gap width=1}
$K_n$'nin mükemmel eşlemelerinin iki eşiğinin $n$ ile çarpımı, $n$'ye göre. Bant $n \, q$'yu içerir: alt kenarı @eq:kkc-pm-q-low eşitsizliğinden $n \big( 2(n - 1)!! \big)^{-2/n}$, üst kenarı @sec:kkc-conjecture kısmından $n \big( (n - 1)!! \big)^{-2/n}$'dir. İkisi de noktalı doğru olan $e$'nin altında kalır. Noktalar $n \, p_c$'yi gösterir: $n = 4$'te ($1.82$) ve $n = 6$'da ($2.31$) kesin değer, $n = 8, \dots, 20$ için $4000$ örneğin ortancası (tohum 2026); bu ortanca $n = 20$'de $3.56$'ya ulaşır. Kesikli eğri $\ln n - \ln \ln 2$ limitidir.
:::

## $\log \ell$ mertebesinde bir fark

Bir sonraki örnek, $p_c / q$ oranının $\ln \ell$ gibi büyüyebileceğini gösterir. Demek ki @sec:kkc-park-pham kısmının teoremindeki logaritmik çarpan kaldırılamaz.

::: proposition prop:kkc-log-gap (Bir ızgaranın satırları) {lean="none: real estimates of `q` and `p_c` for the grid; the proof is long"}
$n \ge 2$, $X = [n] \times [n]$ olsun ve $\mathcal{F}_n$, $X$'in her $\{i\} \times [n]$ satırıyla kesişen alt kümelerinin yukarı kümesi olsun. O zaman $\ell(\mathcal{F}_n) = n$ ve
$$ \frac{1}{2n} \le q(\mathcal{F}_n) < \frac{1}{n} , \qquad \frac{L}{n + L} \le p_c(\mathcal{F}_n) \le \frac{\ln (2n / \ln 2)}{n} , \qquad L = \ln \frac{n}{\ln 2} . $$
olur. Özel olarak $p_c(\mathcal{F}_n) / q(\mathcal{F}_n) > n L / (n + L)$'dir ve bu, $\ln n$ gibi büyür.
:::

::: proof
Minimal elemanlar *transversallerdir*, yani her satırda tek bir noktası olan $n^n$ kümedir. Dolayısıyla $\ell(\mathcal{F}_n) = n$'dir.

Birinci satırın $n$ noktası, bedeli $np$ olan bir örtü oluşturur, dolayısıyla $q(\mathcal{F}_n) \ge 1/(2n)$'dir. Üst sınır için $S$, düzgün dağılımlı rastgele bir transversal olsun: her satırda $n$ noktadan birini düzgün dağılımla ve bağımsız olarak seçin. $T \subseteq X$ olsun. $T$'nin bir satırda iki noktası varsa $\mathbb{P}(T \subseteq S) = 0$'dır. Öteki durumda $T$'nin noktaları $|T|$ farklı satırdadır ve $\mathbb{P}(T \subseteq S) = n^{-|T|}$'dir. Şimdi $\mathcal{G}$ herhangi bir örtü olsun. Her transversal $\mathcal{G}$'nin bir üyesini içerir, dolayısıyla
$$ 1 \le \mathbb{E}\big[ \#\{ T \in \mathcal{G} : T \subseteq S \} \big] = \sum_{T \in \mathcal{G}} \mathbb{P}(T \subseteq S) \le \sum_{T \in \mathcal{G}} n^{-|T|} . $$
Demek ki $p = 1/n$'de her örtünün bedeli en az $1$'dir. En küçük bedel $p$'ye göre azalmaz, dolayısıyla $\mathcal{F}_n$, $p \ge 1/n$ için $p$-küçük değildir ve $q(\mathcal{F}_n) < 1/n$'dir.

Satırlar ayrıktır, dolayısıyla $\mu_p(\mathcal{F}_n) = \big( 1 - (1 - p)^n \big)^n$'dir. Demek ki $p = p_c$, $x = (\ln 2)/n$ ve $a = 1 - 2^{-1/n} = 1 - e^{-x}$ olmak üzere $(1 - p)^n = a$ denklemini çözer. $x/(1 + x) \le 1 - e^{-x} \le x$'ten
$$ \frac{\ln 2}{2n} \le \frac{\ln 2}{n + \ln 2} \le a \le \frac{\ln 2}{n} , $$
elde ederiz; burada ilk adım $\ln 2 < n$'yi kullanır. $(1 - p)^n \le e^{-np}$'den $a \le e^{-n p_c}$, dolayısıyla $p_c \le \ln(1/a)/n \le \ln(2n/\ln 2)/n$ elde ederiz. $\ln(1 - p) \ge -p/(1 - p)$'den $a \ge e^{-n p_c / (1 - p_c)}$ elde ederiz. Dolayısıyla $n p_c / (1 - p_c) \ge \ln(1/a) \ge L$ olur ve bu $p_c \ge L/(n + L)$ verir. Oran için sınır $q < 1/n$'den çıkar.
:::

$q$ için üst sınır, @sec:kkc-conjecture kısmının fikrini kullanır: hiçbir küçük kümeyi kayırmayan rastgele bir minimal eleman her örtüyü pahalı yapar. $p_c$ için alt sınır, kuponları satırlar olan kupon toplayıcıdır (@prop:coupon-collector). $q \ge 1/(2n)$ olduğundan aynı ispat $p_c(\mathcal{F}_n) \le 2 q(\mathcal{F}_n) \ln(2n/\ln 2)$ verir. Demek ki bu yukarı küme için $p_c$ ile $q \ln \ell$ aynı mertebededir.

::: check chk:kkc-expectation
1. $\mathcal{F}$, $\{1, 2, 3\}$'ün en az $2$ noktalı alt kümelerinin ailesi olsun. $q(\mathcal{F})$ ve $p_c(\mathcal{F})$'yi bulun.
2. Boş kümeyi üye olarak içeren bir örtü neden $\mathcal{F}$'nin $p$-küçük olduğunu hiçbir zaman göstermez?
3. $N$ noktalı bir küme üzerindeki aşikâr olmayan her yukarı küme için $q(\mathcal{F}) \ge 1/(2N)$ olduğunu gösterin.
:::
