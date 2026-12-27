---
title: "Dallanma süreçleri olarak salgınlar"
source: content/P4-stochastic-processes/08-branching-processes/07-brp-epidemics.md
source_hash: "5f5962e0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Tek bir enfekte kişi bir kasabaya gelir. Ya hastalık kısa sürede kaybolur ya da kasabayı dolaşır. Şimdi dallanma sürecini şöyle okuruz: bir bireyin çocukları, onun bulaştırdığı kişilerdir. Ama bir kasaba sonludur ve kimse iki kez enfekte olmaz.

::: definition def:brp-reed-frost (Reed-Frost modeli)
$n \ge 1$ ve $0 \le p \le 1$ olsun. **Reed-Frost modeli**nde (Reed-Frost model) 0 kuşağı tek bir bulaştırıcı kişiden oluşur ve öteki $n$ kişi duyarlıdır. Her bulaştırıcı kişi her duyarlı kişiye, öteki bütün çiftlerden bağımsız olarak, $p$ olasılıkla bulaştırır. Yeni enfekte olan kişiler sonraki kuşağın bulaştırıcı kişileridir, eski kuşağınkiler ise bağışıktır. Bir kuşakta bulaştırıcı kişi yoksa salgın biter. Salgının $T$ son büyüklüğü, birincisiyle birlikte, toplam enfekte olan kişilerin sayısıdır.
:::

::: lean def:brp-reed-frost
:::

$i$ bulaştırıcı kişi varsa duyarlı bir kişi $(1 - p)^i$ olasılıkla kurtulur. Program bunu kullanır.

::: algorithm alg:brp-reed-frost (Bir salgının son büyüklüğü)

```go file=examples/P4/branching/branching.go region=reedfrost
// ReedFrost simulates an epidemic from one infective and n susceptibles.
// It returns the final size, which counts the first infective.
func ReedFrost(n int, p float64, rng *rand.Rand) int {
    susceptible, infective := n, 1
    for infective > 0 {
        hit := 1 - math.Pow(1-p, float64(infective))
        infective = 0
        for range susceptible {
            if rng.Float64() < hit {
                infective++
            }
        }
        susceptible -= infective
    }
    return n + 1 - susceptible
}
```
:::

::: lean alg:brp-reed-frost
:::

::: definition def:brp-reproduction (Temel üreme sayısı) {lean="none: this library has only the formula, not the mean number of infected people"}
$R_0$ **temel üreme sayısı** (basic reproduction number), öteki herkes duyarlıyken tek bir bulaştırıcı kişinin bulaştırdığı ortalama kişi sayısıdır. Reed-Frost modelinde $R_0 = np$'dir.
:::

@fig:brp-epidemic, $n = 1000$ ile simüle edilmiş 10 000 salgının son büyüklüklerini gösterir. $R_0 = 0.8$ için yaklaşık yüzde 97'sinde en çok 25 vaka vardır ve en büyüğünde 167 vaka vardır. $R_0 = 2$ için bir salgın ya 25 vakanın altında kalır ya da yaklaşık 800 kişiye bulaşır. Arada hiçbir şey yoktur.

::: figure fig:brp-epidemic {fig=p4-brp-epidemic width=1.0 panels=2}
$n = 1000$ duyarlı kişi arasında simüle edilmiş 10 000 salgının son büyüklükleri. Her çubuk 25 büyüklüğü toplar ve yüksekliği salgınların oranıdır. (a) $R_0 = 0.8$ için çubuklar hızla azalır. (b) $R_0 = 2$ için iki grup vardır: salgınların yaklaşık 0.2'si 25 vakanın altında kalır, ötekilerde ise 691 ile 862 arasında kişi enfekte olur.
:::

## Başlangıç neden bir dallanma sürecidir

$p = R_0/n$ ile birinci kişinin bulaştırdığı kişi sayısının dağılımı $\operatorname{Bin}(n, R_0/n)$'dir ve bu, ortalaması $R_0$ olan Poisson dağılımına yakındır (@thm:poisson-limit). Az sayıda kişi enfekte olduğu sürece aynısı sonraki her bulaştırıcı kişi için de geçerlidir. $N$, ortalaması $R_0$ olan Poisson yavrulu dallanma sürecinin toplam soyu ve $q$ onun tükenme olasılığı olsun.

::: theorem thm:brp-epidemic (Bir salgının başlangıcı) {lean="none: the coupling of the epidemic with a branching process is long and is not in Lean yet"}
$R_0 > 0$'ı sabitleyin ve $n \ge R_0$ ile $p = R_0/n$ olsun. $1 \le k \le n$ için
$$ \lvert \mathbb{P}(T > k) - \mathbb{P}(N > k) \rvert \le (R_0 + R_0^2) \, \frac{k^2}{n} . $$
Dolayısıyla $k_n \to \infty$ ve $k_n^2 / n \to 0$ ise $\mathbb{P}(T > k_n) \to 1 - q$'dur.
:::

::: proof
*Sıra önemli değildir.* Her kişi çifti için, “temas” olasılığı $p$ olan tek bir madenî para atın. Bir temas, ikisinden biri bulaştırıcı ve öteki duyarlı olur olmaz hastalığı geçirir. Sonunda enfekte olan kişiler, bir temas zincirinin birinci kişiye bağladığı kişilerdir. Dolayısıyla enfekte kişileri, @sec:brp-progeny içindeki gibi, bir listeden birer birer ele alabiliriz. Her adımda listeden tek bir kişi alırız, henüz enfekte olmamış bütün kişiler için paraları atarız ve yeni enfekte olanları listeye ekleriz. Listeye konmuş olan bütün kişilerin sayısı $T$'dir.

*Tek adım.* Şimdiye kadar en çok $k$ kişinin enfekte olduğunu, dolayısıyla $a \le k - 1$ olmak üzere $n - a$ kişinin hâlâ duyarlı olduğunu varsayın. Listeden alınan kişi, geçmiş verildiğinde $X \sim \operatorname{Bin}(n - a, p)$ olmak üzere, $X$ kişiye bulaştırır. Üç dağılım toplam varyasyonda birbirine yakındır. Bir $\operatorname{Bin}(n, p)$ değişkeni, $\operatorname{Bin}(n - a, p)$ ile $a$ paranın daha toplamıdır, dolayısıyla en çok $ap$ olasılıkla farklıdır. Tek bir para için, ortalaması $p$ olan Poisson dağılımına uzaklık $p - p e^{-p} \le p^2$'dir: yalnızca 1 değeri para için daha olasıdır. Ortalaması $np$ olan Poisson dağılımı, böyle $n$ değişkenin toplamının dağılımıdır, dolayısıyla $\operatorname{Bin}(n, p)$'ye uzaklığı en çok $n p^2$'dir. Hepsi birlikte
$$ d_{TV}\big( \operatorname{Bin}(n - a, p), \operatorname{Poisson}(R_0) \big) \le (k - 1) p + n p^2 = \frac{(k - 1) R_0 + R_0^2}{n} . $$
$\{0, 1, 2, \ldots\}$ üzerinde, uzaklıkları $d = d_{TV}(\mu, \nu) > 0$ olan iki $\mu$ ve $\nu$ dağılımının, en çok $d$ olasılıkla farklı olan bir bağlaşımı vardır (@def:coupling). $\min(\mu(j), \nu(j))$ olasılıkla iki değişken de $j$'dir. Bu sayıların toplamı $1 - d$'dir. Kalan $d$ olasılığıyla iki değeri $(\mu - \nu)^+/d$ ve $(\nu - \mu)^+/d$ dağılımlarından seçin. Geçmiş verildiğinde bunu $X$'in dağılımı ve $\operatorname{Poisson}(R_0)$ için kullanın. İkinci değişken $\xi$'nin dağılımı geçmişe bağlı değildir, dolayısıyla $\xi$ ondan bağımsızdır ve $X \ne \xi$'nin olasılığı en çok yukarıdaki olasılıktır.

*Bütün adımlar.* Salgını ve dallanma sürecini, $X = \xi$ olduğu ve en çok $k$ kişi enfekte olduğu sürece, bu bağlaşımlarla birlikte çalıştırın. Bu geçerliyken iki liste eşittir. Bu sürede listeden en çok $k$ kişi alınır. Hiçbir adım başarısız olmazsa, ya iki toplam da $k$'nin üstündedir ya da iki süreç, en çok $k$ olan aynı toplamla biter. Dolayısıyla $\{T > k\}$ ve $\{N > k\}$ yalnızca bir adım başarısız olursa farklıdır ve bunun olasılığı en çok şudur:
$$ k \cdot \frac{(k - 1) R_0 + R_0^2}{n} \le (R_0 + R_0^2) \frac{k^2}{n} . $$
Son olarak $k_n \to \infty$ iken $\mathbb{P}(N > k_n) \to \mathbb{P}(N = \infty) = 1 - q$'dur.
:::

Teorem resmi açıklar. $R_0 \le 1$ ise $q = 1$'dir ve büyük bir kasabada salgın yüksek olasılıkla küçük kalır. $R_0 > 1$ ise yaklaşık $1 - q$ olasılıkla $k_n$'den çok kişilik bir salgın olur. $R_0 = 2$ için bu $1 - 0.2032 = 0.7968$'dir. $n = 1000$ ile simüle edilmiş 20 000 salgının $0.794$'lük bir oranında 100'den çok vaka vardı.

::: example ex:brp-city (Bir şehirde bir salgın)
$n = 10^6$ ve $R_0 = 2$ olsun. $k = 20$ için sınır $6 \cdot 400 / 10^6 = 0.0024$'tür. Borel dağılımı $\mathbb{P}(N > 20) = 0.7968$ verir; bu, dört basamağa kadar $1 - q$'dur. Dolayısıyla $0.794$ ile $0.800$ arasında bir olasılıkla 20'den çok kişi enfekte olur. Dallanma sürecinin bir soyu toplam 21'e ulaşmışsa, hiç bitmeyeceği neredeyse kesindir. Demek ki dallanma süreci kararını ilk 20 birey arasında verir. Bu noktaya kadar salgın en çok $0.0024$ olasılıkla farklı davranır.
:::

Teorem büyük bir salgının büyüklüğü hakkında hiçbir şey söylemez, çünkü $k$, $\sqrt n$ mertebesindeyken bağlaşım başarısız olur. Simüle edilmiş büyük salgınların ortalama büyüklüğü 798'dir, yani kasabanın yaklaşık $0.797$'si. $R_0 > 1$ için büyük bir salgında enfekte kişilerin oranı, şu denklemin pozitif $z$ köküne yakınsar:
$$ 1 - z = e^{-R_0 z} . $$ {#eq:brp-final-size}
Bunu ispatlamayız. Andersson ve Britton böyle limitleri ele alır [@anderssonbritton2000, Bölüm 4]. Denklem, $s = 1 - z$ için $f(s) = s$'dir, dolayısıyla $z = 1 - q$'dur: bu modelde büyük bir salgında enfekte olan oran, büyük bir salgının olasılığına eşittir.

::: check chk:brp-epidemics
1. $R_0 = 0.8$ ve $n = 1000$ için teoremin $k = 5$'teki sınırı $0.036$'dır. 100 000 salgının bir simülasyonu $\mathbb{P}(T > 5) = 0.2081$, Borel dağılımı $\mathbb{P}(N > 5) = 0.2073$ verir. Bu tutarlı mıdır?
2. Büyük bir kasabaya üç enfekte kişi gelir ve $R_0 = 2$'dir. Büyük bir salgın ne kadar olasıdır?
3. $k_n = \sqrt n$ teorem için neden fazla büyüktür?
:::
