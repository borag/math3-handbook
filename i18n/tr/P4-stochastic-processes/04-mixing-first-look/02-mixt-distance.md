---
title: "Durağanlığa uzaklık"
source: content/P4-stochastic-processes/04-mixing-first-look/02-mixt-distance.md
source_hash: "7603d8fc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu bölümde $P$, en az iki durumu olan sonlu bir $S$ kümesi üzerinde indirgenemez bir zincirin geçiş matrisi, $\pi$ de onun [[stationary-distribution|durağan dağılımı]]dır. Bu dağılım vardır, biriciktir ve her $x$ için $\pi(x) > 0$'dır (@thm:stationary-exists-unique). Zaman $t = 0, 1, 2, \ldots$ ile yazılır ve $\log$ doğal logaritmadır. Bir teorem, aperiyodiklik ya da tersinirlik gibi daha fazlasına ihtiyaç duyduğunda bunu söyler.

P1'den hatırlayın: $S$ üzerindeki $\mu$ ve $\nu$ dağılımları için
$$ d_{TV}(\mu, \nu) = \max_{B \subseteq S} |\mu(B) - \nu(B)| = \frac12 \sum_{y \in S} |\mu(y) - \nu(y)| = \sum_{y} (\mu(y) - \nu(y))^+ . $$ {#eq:mixt-tv}
$x$ başlangıcından $X_t$'nin dağılımı için $P^t(x, \cdot)$ yazarız ve şunları koyarız:
$$ d(t) = \max_{x \in S} d_{TV}(P^t(x, \cdot), \pi) , \qquad \bar d(t) = \max_{x, y \in S} d_{TV}(P^t(x, \cdot), P^t(y, \cdot)) . $$ {#eq:mixt-d}
Birincisi istediğimiz niceliktir. İkincisi iki başlangıcı karşılaştırır, $\pi$'den söz etmez ve cebiri daha iyidir.

::: proposition prop:mixt-submultiplicative (İki uzaklık) {lean="none: this library has only that the distance does not increase in time"}
Bütün $s, t \ge 0$ için:

1. $d(t) \le \bar d(t) \le 2 d(t)$;
2. $\bar d(s + t) \le \bar d(s) \, \bar d(t)$;
3. $d(t + 1) \le d(t)$ ve $d(s + t) \le d(s) \, \bar d(t)$.
:::

::: proof
Plan: iki dağılımın farkını hareket eden bir kütle olarak yazın ve kütleyi $t$ adım hareket ettirin.

1. İkinci eşitsizlik, $\pi$ üzerinden üçgen eşitsizliğidir. Birincisi için $B \subseteq S$ olsun. $\pi$ durağan olduğundan $\pi(B) = \sum_y \pi(y) P^t(y, B)$'dir. Demek ki $P^t(x, B) - \pi(B) = \sum_y \pi(y) (P^t(x, B) - P^t(y, B)) \le \bar d(t)$'dir.

2. $\mu$ ve $\nu$, $S$ üzerinde, $\delta = d_{TV}(\mu, \nu) > 0$ olan dağılımlar olsun. $\mu' = (\mu - \nu)^+/\delta$ ve $\nu' = (\nu - \mu)^+/\delta$ fonksiyonları @eq:mixt-tv gereğince dağılımlardır ve $\mu - \nu = \delta(\mu' - \nu')$'dür. Dolayısıyla
$$ \mu P^t - \nu P^t = \delta \, (\mu' P^t - \nu' P^t) = \delta \sum_{x, y} \mu'(x) \nu'(y) \big( P^t(x, \cdot) - P^t(y, \cdot) \big) . $$
Ağırlıkların toplamı 1 olduğundan, toplamın her $B$ kümesindeki değeri en çok $\bar d(t)$'dir. Demek ki
$$ d_{TV}(\mu P^t, \nu P^t) \le d_{TV}(\mu, \nu) \, \bar d(t) . $$ {#eq:mixt-contraction}
Bu, $\delta = 0$ için de geçerlidir. $\mu = P^s(x, \cdot)$ ve $\nu = P^s(y, \cdot)$ ile ikinci iddiadır.

3. @eq:mixt-contraction içinde $\mu = P^s(x, \cdot)$ ve $\nu = \pi$ alın. $\pi P^t = \pi$ olduğundan bu, $d(s + t) \le d(s) \, \bar d(t)$ verir. $\bar d(1) \le 1$ ile tek adımlık hâl birinci iddiadır.
:::

Bir zincirin hızını tek bir sayının betimlemesinin nedeni 2. maddedir. Bir $s$ için $\bar d(s) \le e^{-1}$ ise her $k$ için $\bar d(ks) \le e^{-k}$'dir. Demek ki $s$ anından sonra uzaklık, $s$ adımlık her dönemde en az $e$ çarpanıyla küçülür.

## Karışma zamanı

::: definition def:mixt-mixing-time (Karışma zamanı)
$0 < \varepsilon < 1$ olsun. Zincirin $\varepsilon$ düzeyindeki **karışma zamanı** (mixing time) şudur:
$$ t_{\mathrm{mix}}(\varepsilon) = \min \{ t \ge 0 : d(t) \le \varepsilon \} . $$
:::

::: lean def:mixt-mixing-time
:::

Aperiyodik bir zincir için yakınsama teoremi $d(t) \to 0$ verir, dolayısıyla $t_{\mathrm{mix}}(\varepsilon)$ sonludur. $d$ artmadığı için bütün $t \ge t_{\mathrm{mix}}(\varepsilon)$ değerlerinde $d(t) \le \varepsilon$'dur. Alışılmış düzey $\varepsilon = \frac14$'tür. Seçimin önemi azdır, çünkü $\frac12$'nin altındaki herhangi bir düzey bütün ötekileri denetler:
$$ t_{\mathrm{mix}}(2^{-k}) \le k \, t_{\mathrm{mix}}(\tfrac14) \qquad (k \ge 1) . $$ {#eq:mixt-levels}
Gerçekten, $t = t_{\mathrm{mix}}(\frac14)$ için $\bar d(t) \le 2 d(t) \le \frac12$'dir. Demek ki @prop:mixt-submultiplicative gereğince $d(kt) \le \bar d(kt) \le 2^{-k}$'dir.

::: example ex:mixt-cycle-distance (20 durumlu döngü)
$\mathbb{Z}_{20}$ döngüsü üzerinde bir yürüyüş $\frac12$ olasılıkla yerinde kalır ve iki komşunun her birine $\frac14$ olasılıkla adım atar. Durağan dağılımı düzgündür. $20 \times 20$ matrisin kuvvetleri $d(10) \approx 0.535$, $d(37) \approx 0.255$ ve $d(38) \approx 0.248$ verir. Demek ki $t_{\mathrm{mix}}(\frac14) = 38$'dir (@fig:mixt-distance). İkinci uzaklık için $\bar d(20) \approx 0.765$ ve $\bar d(40) \approx 0.469$'dur ve $\bar d(20)^2 \approx 0.586$, $\bar d(40)$ için geçerli ama keskin olmayan bir sınırdır. @eq:mixt-levels gereğince $t_{\mathrm{mix}}(\frac1{128}) \le 7 \cdot 38 = 266$'dır. Gerçek değer 178'dir.
:::

::: figure fig:mixt-distance {fig=p4-mixt-distance width=1.0 panels=2}
20 durumlu döngü üzerindeki tembel yürüyüş. (a)'da $X_t$'nin dağılımı bir tepeden, değeri $\frac1{20}$ olan düzgün dağılıma yayılır; düşey eksenin ortadaki çentiği $\frac1{10}$'dur. (b)'de uzaklık $\frac{19}{20}$'de başlar ve 38 adımdan sonra $\frac14$'e iner.
:::

::: algorithm alg:mixt-tv (Matrisin kuvvetleriyle uzaklık)
Fonksiyon her adımda $P^t$'yi $P$ ile çarpar ve $\pi$'den en uzak olan satırı alır. $N$ durumlu bir zincir için bir adım $N^3$ çarpma gerektirir, dolayısıyla birkaç yüz durum için kullanılabilir.

```go file=examples/P4/mixing/mixing.go region=tv
// Mul returns the matrix product PQ.
func Mul(P, Q Matrix) Matrix {
    R := zero(len(P))
    for x := range P {
        for z, p := range P[x] {
            for y, q := range Q[z] {
                R[x][y] += p * q
            }
        }
    }
    return R
}

// TV returns the total variation distance of two laws on the same finite set.
func TV(mu, nu []float64) float64 {
    s := 0.0
    for i := range mu {
        s += math.Abs(mu[i] - nu[i])
    }
    return s / 2
}

// Distance returns d(0), ..., d(T): d(t) is the largest total variation distance between a row of P^t and the
// stationary law pi.
func Distance(P Matrix, pi []float64, T int) []float64 {
    d, Pt := make([]float64, T+1), zero(len(P))
    for x := range Pt {
        Pt[x][x] = 1
    }
    for t := range d {
        for x := range Pt {
            d[t] = max(d[t], TV(Pt[x], pi))
        }
        Pt = Mul(Pt, P)
    }
    return d
}

// MixingTime returns the first t with d[t] <= eps, or -1 if there is none.
func MixingTime(d []float64, eps float64) int {
    for t, v := range d {
        if v <= eps {
            return t
        }
    }
    return -1
}
```
:::

::: lean alg:mixt-tv
:::

## Tembel zincirler

Durumların $n$ sayısı çift ise, döngü üzerinde her zaman hareket eden yürüyüş düzgün dağılıma hiç yaklaşmaz. Çift sayı olan anlarda, paritesi başlangıcınınkiyle aynı olan durumlardadır, dolayısıyla her $t$ için $d(t) \ge \frac12$'dir. Bu, Bölüm 2'deki periyodikliktir ve basit bir çaresi vardır.

::: definition def:mixt-lazy (Tembel zincir)
Her $x$ durumu için $P(x, x) \ge \frac12$ ise zincire **tembel zincir** (lazy chain) denir. Bir $P$ geçiş matrisinin tembel biçimi $\frac12 (P + I)$'dır.
:::

::: lean def:mixt-lazy
:::

Tembel biçim her adımdan önce hilesiz bir madenî para atar ve tura gelirse yerinde kalır. P1 ve @exr:cmc-lazy, $P$ indirgenemez ise bunun indirgenemez ve aperiyodik olduğunu ve aynı durağan dağılıma sahip olduğunu gösterdi. Tersine, her tembel zincir, elemanları negatif olmayan $2P - I$ matrisli zincirin tembel biçimidir. Bedeli zamanda 2 çarpanıdır, çünkü tembel biçim $t$ adımda yaklaşık $t/2$ kez hareket eder. Karşılığında periyodikliği yoktur ve Kısım 4.6 ikinci bir kazanç, özdeğerlerinin negatif olmadığını gösterir.

::: pitfall pit:mixt-level (Yarım düzeyi hiçbir şey söylemez)
Bu bölümdeki düzeyler $\frac12$'nin altındadır. $\varepsilon = \frac12$'de $\bar d(t) \le 2 d(t)$ sınırı yalnızca $\bar d(t) \le 1$ verir ve @eq:mixt-levels eşitsizliğinin bir benzeri yoktur. Uzunluğu çift sayı olan bir döngü üzerinde her zaman hareket eden yürüyüş için limitte $d(t) = \frac12$'dir ve yürüyüş daha alçak hiçbir düzeyde karışmaz.
:::

::: check chk:mixt-distance
1. Bir zincir için $d(100) \le 0.1$'dir. $d(300)$'ü sınırlayın.
2. $P$'nin satırlarının hepsi eşittir. $\pi$, $d(1)$ ve $t_{\mathrm{mix}}(\varepsilon)$ nedir?
3. $d(t)$ içindeki, başlangıçlar üzerinden maksimum neden rastgele bir başlangıç için de bir sınırdır?
:::
