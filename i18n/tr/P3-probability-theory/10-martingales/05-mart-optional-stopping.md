---
title: İsteğe bağlı durdurma teoremi
source: content/P3-probability-theory/10-martingales/05-mart-optional-stopping.md
source_hash: "c9427a82"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir martingal, her sabit zamanda ortalamasını korur. Hiçbir şey sınırsız değilse martingalin bir durma zamanında da ortalamasını koruduğunu söyleyen sonuca **isteğe bağlı durdurma teoremi** (optional stopping theorem) denir. Bir koşul gerekir: $1$'e ilk uğradığı anda durdurulan yürüyüşün orada değeri $1$'dir, oysa $0$'dan başlar.

## Teorem

::: theorem thm:mart-optional-stopping (İsteğe bağlı durdurma teoremi)
$(X_n)$ bir alt martingal ve $\tau$ bir durma zamanı olsun.

1. Sınırlı zamanlar: $\sigma$, bir $N$ sabiti için $\tau \le \sigma \le N$ koşulunu sağlayan bir durma zamanıysa $\mathbb{E}[X_\sigma \mid \mathcal{F}_\tau] \ge X_\tau$ olur, dolayısıyla $\mathbb{E}[X_\sigma] \ge \mathbb{E}[X_\tau] \ge \mathbb{E}[X_0]$ olur.
2. Sınırsız zamanlar: şu durumların her birinde $X_\tau$ integrallenebilirdir ve $\mathbb{E}[X_\tau] \ge \mathbb{E}[X_0]$ olur.
   - (a) $\mathbb{E}[\tau] < \infty$ ve her $n \ge 1$ için, bir $c$ sabitiyle, $\lvert X_n - X_{n-1} \rvert \le c$.
   - (b) $\tau < \infty$ hemen hemen kesin olarak ve her $n$ için, bir $K$ sabitiyle, $\lvert X_{\tau \wedge n} \rvert \le K$.

Üst martingal için eşitsizlikler ters döner. Martingal için eşitlik olurlar: 1. maddede $\mathbb{E}[X_\sigma \mid \mathcal{F}_\tau] = X_\tau$, 2. maddede $\mathbb{E}[X_\tau] = \mathbb{E}[X_0]$.
:::

::: proof
1. Önce ortalamalar. $\pi \le \sigma \le N$ durma zamanları olsun ve $H_k = \mathbf{1}\{\pi < k \le \sigma\} = \mathbf{1}\{\pi \le k - 1\} - \mathbf{1}\{\sigma \le k - 1\}$ olsun. Bu, öngörülebilirdir ve $[0, 1]$ içindedir. $\sum_{k=1}^N H_k (X_k - X_{k-1})$ toplamı teleskopik olarak $X_\sigma - X_\pi$ olur. @thm:mart-transform gereğince $\mathbb{E}[X_\sigma - X_\pi] = \mathbb{E}[(H \cdot X)_N] \ge \mathbb{E}[(H \cdot X)_0] = 0$ olur. $X_\pi$ ve $X_\sigma$ değişkenleri integrallenebilirdir, çünkü $\lvert X_\pi \rvert \le \sum_{k \le N} \lvert X_k \rvert$.

Şimdi koşullu biçim. @prop:mart-stopping-rules gereğince $X_\tau$, $\mathcal{F}_\tau$-ölçülebilirdir. $A \in \mathcal{F}_\tau$ olsun ve $A$ üzerinde $\pi = \tau$, $A^c$ üzerinde $\pi = \sigma$ olsun. O zaman
$$ \{\pi \le n\} = \big(A \cap \{\tau \le n\}\big) \cup \big(A^c \cap \{\sigma \le n\}\big) \in \mathcal{F}_n , $$
çünkü $A \in \mathcal{F}_\tau$ ve $A^c \in \mathcal{F}_\tau \subseteq \mathcal{F}_\sigma$. Yani $\pi$, $\pi \le \sigma \le N$ olan bir durma zamanıdır ve $\mathbb{E}[X_\sigma - X_\pi] \ge 0$ olur. Ama $X_\sigma - X_\pi = (X_\sigma - X_\tau) \mathbf{1}_A$. Böylece her $A \in \mathcal{F}_\tau$ için $\mathbb{E}[X_\sigma \mathbf{1}_A] \ge \mathbb{E}[X_\tau \mathbf{1}_A]$ olur. $Y = \mathbb{E}[X_\sigma \mid \mathcal{F}_\tau]$ olsun ve $A = \{Y < X_\tau\}$ alın. O zaman $\mathbb{E}[(Y - X_\tau) \mathbf{1}_A] \ge 0$ olur ve ortalamanın içindeki değişken $A$ üzerinde $< 0$'dır. Yani $\mathbb{P}(A) = 0$. $0 \le \tau$ çifti için 1. madde $\mathbb{E}[X_\tau] \ge \mathbb{E}[X_0]$ verir.

2. Her iki durumda da hemen hemen kesin olarak $\tau < \infty$ olduğundan $X_{\tau \wedge n} \to X_\tau$ hemen hemen kesin olarak sağlanır. $0 \le \tau \wedge n$ sınırlı zamanlarıyla 1. madde gereğince $\mathbb{E}[X_{\tau \wedge n}] \ge \mathbb{E}[X_0]$ olur. (a) durumunda
$$ \lvert X_{\tau \wedge n} \rvert \le \lvert X_0 \rvert + \sum_{k=1}^{\tau \wedge n} \lvert X_k - X_{k-1} \rvert \le \lvert X_0 \rvert + c \tau , $$
ve sağ taraf integrallenebilirdir. (b) durumunda sınır $K$'dir. Her iki durumda baskın yakınsaklık (N6, @thm:mct-dominated) $\mathbb{E}[X_\tau] = \lim_n \mathbb{E}[X_{\tau \wedge n}] \ge \mathbb{E}[X_0]$ verir ve baskın değişken $X_\tau$'yu integrallenebilir yapar. Üst martingal için teoremi $-X$'e, martingal için $X$ ve $-X$'e uygulayın.
:::

$1$'e ilk uğradığı anda durdurulan yürüyüşte (a) sağlanmaz, çünkü $\mathbb{E}[\tau] = \infty$. (b) de sağlanmaz, çünkü durdurulmuş yürüyüşün alt sınırı yoktur. Her iki koşul da $(X_{\tau \wedge n})$ dizisini düzgün integrallenebilir yapar (@prop:pexp-bounded-lp-ui) ve Bölüm 11 bu koşulun yettiğini gösterir. Yöntem şudur: bilinmeyeni içeren bir martingal bulun, bir koşulu kontrol edin ve $\mathbb{E}[X_\tau] = \mathbb{E}[X_0]$ denklemini çözün.

## Kumarbazın iflası

Bir yürüyüş $i \in \{0, \ldots, N\}$ noktasından başlar. Adımları $\xi_k$ bağımsızdır, olasılığı $p$ ile $+1$, olasılığı $q = 1 - p$ ile $-1$'dir. $\tau$, $S_n = i + \xi_1 + \cdots + \xi_n$ yürüyüşünün $0$ ya da $N$ olduğu ilk zaman olsun. $r_i = \mathbb{P}(S_\tau = 0)$ ve $k_i = \mathbb{E}[\tau]$ olsun. P1, @prop:gamblers-ruin ikisini de birinci adım analiziyle bulmuştu. Dört martingal bunları indirgeme bağıntısı kullanmadan verir.

::: proposition prop:mart-gambler-ruin (Martingallerle iflas)
$0 < p < 1$ olan kumarbazın iflasında $\mathbb{E}[\tau] < \infty$ olur ve $\rho = q/p$ için:

1. $p = \frac12$ ise $r_i = 1 - \frac{i}{N}$ ve $k_i = i(N - i)$;
2. $p \ne \frac12$ ise $r_i = \dfrac{\rho^i - \rho^N}{1 - \rho^N}$ ve $k_i = \dfrac{N(1 - r_i) - i}{p - q}$.
:::

::: proof
$(0, N)$ içindeki her noktadan arka arkaya $N$ yukarı adım oyunu bitirir. Yani $\mathbb{P}(\tau > mN) \le (1 - p^N)^m$ ve $\mathbb{E}[\tau] = \sum_{n \ge 0} \mathbb{P}(\tau > n) \le N \sum_{m \ge 0} (1 - p^N)^m < \infty$ olur. Durdurulmuş yürüyüş $[0, N]$ içinde kalır ve $S_\tau$, $0$ ya da $N$'dir.

1. $S_n$ bir martingaldir (@prop:mart-examples, 1. madde) ve durdurulmuş yürüyüş sınırlıdır. (b) koşulu $i = \mathbb{E}[S_\tau] = N(1 - r_i)$ verir. Sonra $S_n^2 - n$ bir martingaldir (2. madde, sabit başlangıç $i$ kadar kaydırılmış). @thm:mart-optional-stopping teoreminin 1. maddesi gereğince $\mathbb{E}[S_{\tau \wedge n}^2] = i^2 + \mathbb{E}[\tau \wedge n]$ olur. $n \to \infty$ iken sağda monoton yakınsaklık, solda sınırlı yakınsaklık $\mathbb{E}[S_\tau^2] = i^2 + \mathbb{E}[\tau]$ verir. Yani $k_i = N^2(1 - r_i) - i^2 = Ni - i^2$.

2. $\mathbb{E}[\rho^{\xi_k}] = p \frac{q}{p} + q \frac{p}{q} = 1$ olduğundan $\rho^{S_n} = \rho^i \prod_{k \le n} \rho^{\xi_k}$ bir martingaldir (@prop:mart-examples, 3. madde). Durdurulunca $\min(1, \rho^N)$ ile $\max(1, \rho^N)$ arasında kalır. (b) koşulu $\rho^i = r_i + (1 - r_i) \rho^N$ verir, bu da $r_i$ formülüdür. Sonra $S_n - (p - q) n$, artımları $2$ ile sınırlı bir martingaldir ve $\mathbb{E}[\tau] < \infty$. (a) koşulu $i = \mathbb{E}[S_\tau] - (p - q)\mathbb{E}[\tau] = N(1 - r_i) - (p - q) k_i$ verir.
:::

Formüller P1, @prop:gamblers-ruin ile uyuşur. Go fonksiyonları `RuinProb` ve `MeanDuration` bunları hesaplar ve test, sonuçları birinci adım analizinin doğrusal denklemleriyle karşılaştırır. `SimulateRuin`, $N = 20$ için $i = 10$'dan, tohum $2$ ile $200\,000$ oyun oynar.

| $p$ | $r_{10}$ | simülasyon | $k_{10}$ | simülasyon |
| --- | --- | --- | --- | --- |
| $0.50$ | $0.5000$ | $0.5016$ | $100.00$ | $99.84$ |
| $0.49$ | $0.5987$ | $0.6003$ | $98.70$ | $98.49$ |
| $0.45$ | $0.8815$ | $0.8823$ | $76.30$ | $76.24$ |

$0.01$'lik bir yanlılık iflas olasılığını $\frac12$'den $0.60$'a çıkarır. @fig:mart-ruin bütün başlangıç noktalarını gösteriyor.

::: figure fig:mart-ruin {fig=p3-mart-ruin width=1.0 panels=2}
$p = 0.5$, $0.49$ ve $0.45$ için $N = 20$ olan kumarbazın iflası. (a) Başlangıç noktası $i$'ye karşı iflas olasılığı $r_i$. (b) Ortalama süre $k_i$, $100$ birim cinsinden. Eğriler @prop:mart-gambler-ruin önermesinin formülleridir, noktalar her çift başlangıç noktasından $2000$ oyunluk simülasyonlardır, numpy tohumu $2$.
:::

## Bir kelimeyi beklemek

Maymunlar, her biri $m$ harflik bir alfabe üzerinde düzgün dağılmış bağımsız harfler yazıyor. $\tau$, son $L$ harfin verilen bir $w = w_1 \cdots w_L$ kelimesini oluşturduğu ilk zaman olsun. Bir kumarbazlar kumarhanesi $\mathbb{E}[\tau]$ değerini bulur. Bir $j \in \{1, \ldots, L\}$ sayısı için $w$'nin ilk $j$ harfi son $j$ harfiyse, yani $w_1 \cdots w_j = w_{L-j+1} \cdots w_L$ ise $j$'ye $w$'nin bir örtüşmesi denir. $L$ uzunluğu her zaman bir örtüşmedir.

::: proposition prop:mart-abracadabra (Bir kelimenin bekleme süresi)
$\mathbb{E}[\tau] = \sum_j m^j$ olur. Toplam, $w$'nin örtüşmeleri $j$ üzerinden alınır.
:::

::: proof
$n$. harften önce yeni bir kumarbaz $1$ ile gelir ve bunu $n$. harfin $w_1$ olacağına adil oranla yatırır: sonra elinde $m$ ya da $0$ olur. Kazanırsa hepsini $n + 1$. harfin $w_2$ olacağına yatırır ve böyle sürer, ta ki kaybedene ya da $L$ harfin hepsine yatırana kadar. Serveti, ortalaması $1$ olan bağımsız çarpanların çarpımıdır, yani bir martingaldir.

$M_n$, $n$. harften sonraki servetlerin toplamı eksi kumarbazların getirdiği $n$ birim olsun. Bu, $M_0 = 0$ olan bir martingaldir. Her zamanda en çok $L$ kumarbaz etkindir ve her birinin en çok $m^L$ parası vardır, bu yüzden $\lvert M_n - M_{n-1} \rvert \le 1 + L m^L$ olur. Ayrık $\{kL + 1, \ldots, kL + L\}$ bloklarındaki harfler, her biri bağımsız olarak $m^{-L}$ olasılıkla $w$'yi yazar, bu yüzden $\mathbb{P}(\tau > kL) \le (1 - m^{-L})^k$ ve $\mathbb{E}[\tau] < \infty$ olur. @thm:mart-optional-stopping teoreminin (a) koşulu $\mathbb{E}[M_\tau] = 0$ verir.

$\tau$ anında hiçbir kumarbaz daha önce bitirmemiştir, çünkü $\tau$, $w$'nin ilk görünüşüdür. $\tau - j + 1$. harften önce gelen kumarbaz, $w$'nin son $j$ harfini görmüştür. Bunlar $w$'nin ilk $j$ harfiyse elinde $m^j$ vardır, değilse $0$. Daha önce gelen bütün kumarbazların eli boştur. Yani $M_\tau = \sum_j m^j - \tau$ olur, toplam örtüşmeler üzerindendir ve $\mathbb{E}[\tau] = \sum_j m^j$ olur.
:::

$26$ harfli alfabede ABRACADABRA için örtüşmeler @fig:mart-abracadabra içinde görüldüğü gibi $1$, $4$ ve $11$'dir. Yani ortalama bekleme süresi $26^{11} + 26^4 + 26 = 3\,670\,344\,487\,444\,778$ olur, bu da $26^{11}$'den biraz fazladır. Hilesiz bir madenî para için @alg:mart-waiting-word algoritmasındaki Go fonksiyonu `WaitingTime` kesin ortalamaları verir. `SimulateWaiting` ise tohum $3$ ile $200\,000$ çalıştırmadan bunları kestirir.

| kelime | HT | HH | HTH | HHH | HTHT |
| --- | --- | --- | --- | --- | --- |
| $\mathbb{E}[\tau]$ | $4$ | $6$ | $10$ | $14$ | $20$ |
| simülasyon | $3.994$ | $6.012$ | $9.994$ | $13.976$ | $19.977$ |

HH ve HT her yerde eşit olasılıklıdır ama HH daha uzun sürer. Görünüşleri kümelenir, çünkü HH'den sonra gelen harf olasılığı $\frac12$ ile yine HH verir. Uzun vadede iki kelime de aynı sıklıkta görünür, bu yüzden HH kümeleri arada daha uzun boşluklar bırakır.

::: figure fig:mart-abracadabra {fig=p3-mart-abracadabra width=1.0}
ABRACADABRA kelimesi, ilk görünüşünün $\tau$ anında; harflerin altında $\tau - 10, \ldots, \tau$ zamanları var. Parantezler hâlâ parası olan üç kumarbazı işaretler. İlk harften önce gelenin elinde $26^{11}$, ikinci ABRA'dan önce gelenin elinde $26^4$, son A'dan önce gelenin elinde $26$ vardır.
:::

::: algorithm alg:mart-waiting-word (Bir kelimenin bekleme süresi)
```go file=examples/P3/martingale/martingale.go region=waiting-word
// Overlaps returns the lengths j = 1, ..., len(w) for which the first j letters
// of w equal its last j letters. The length len(w) is always one of them.
func Overlaps(w string) []int {
    var out []int
    for j := 1; j <= len(w); j++ {
        if w[:j] == w[len(w)-j:] {
            out = append(out, j)
        }
    }
    return out
}

// WaitingTime returns the mean number of letters until the word w first
// appears in a sequence of independent letters, uniform on an alphabet of m
// letters. By the casino of gamblers it is the sum of m^j over the overlaps j.
func WaitingTime(w string, m uint64) uint64 {
    var t uint64
    for _, j := range Overlaps(w) {
        p := uint64(1)
        for range j {
            p *= m
        }
        t += p
    }
    return t
}
```
:::

::: check chk:mart-optional-stopping
1. $0$'dan başlayan adil yürüyüş için ve $\tau$, $-a$ ya da $b$'ye ilk varış zamanı olmak üzere ($a, b > 0$ tam sayı), $\mathbb{P}(S_\tau = b)$ ve $\mathbb{E}[\tau]$ değerlerini bulun.
2. Hilesiz bir madenî para ile HTTH ve HHTT için ortalama bekleme süresini bulun.
3. Bahisleri sınırsız iki katına çıkarma stratejisi, @thm:mart-optional-stopping teoreminin hangi koşullarını bozar?
:::
