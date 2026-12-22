---
title: "Dev bileşen"
source: content/D4-probabilistic-method/04-random-graphs/06-gnp-giant.md
source_hash: "59165e8f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$c > 1$ ile $p = c/n$'de bir bileşen köşelerin sabit bir oranını içerir, ötekilerin hepsi küçük kalır. Bir $v$ köşesinin bileşenini keşfedin: komşularının sayısı yaklaşık olarak beklenen değeri $c$ olan Poisson dağılımlıdır ve her birinin yaklaşık Poisson($c$) dağılımlı sayıda yeni komşusu vardır. Az sayıda köşe bulunmuşken bu bir [[branching-process|dallanma sürecidir]]. Süreç, $q$ [[extinction-probability|tükenme olasılığıyla]] tükenir ve o zaman bileşen küçüktür. Tükenmezse, çizgenin geri kalanıyla karşılaşana kadar büyür.

## beta(c) oranı

::: lemma lem:gnp-beta (Dev bileşenin denklemi) {lean="none: branching processes are not in Mathlib"}
$c > 1$ olsun. $1 - \beta = e^{-c\beta}$ denkleminin $(0, 1)$ içinde tek bir $\beta = \beta(c)$ kökü vardır. $q = 1 - \beta$ sayısı, yavru dağılımı, beklenen değeri $c$ olan Poisson dağılımı olarak alınan dallanma sürecinin tükenme olasılığıdır ve $c q < 1$'dir.
:::

::: proof
$f(x) = 1 - x - e^{-cx}$ olsun. O zaman $f(0) = 0$, $f'(0) = c - 1 > 0$, $f(1) = -e^{-c} < 0$ ve $f'' < 0$'dır, dolayısıyla $f$ içbükeydir. $f(0) = 0$ olan, 0'da artan ve 1'de negatif olan içbükey bir fonksiyonun $(0, 1)$ içinde tek bir sıfırı vardır. Döl dağılımının üreten fonksiyonu $G(s) = e^{c(s - 1)}$'dir. @thm:extinction-probability gereğince tükenme olasılığı, $s = G(s)$'nin $[0, 1]$ içindeki en küçük köküdür ve $c$ beklenen değeri 1'i aştığından 1'den küçüktür. $s = 1 - x$ ile $s = G(s)$ denklemi $f(x) = 0$ olur; bunun $[0, 1)$ içindeki kökleri $0$ ve $\beta$'dır. Dolayısıyla $q = 1 - \beta$'dır. Son olarak içbükeylik gereği $f'(\beta) < 0$'dır ve $f'(\beta) = -1 + c e^{-c\beta} = -1 + cq$'dur, dolayısıyla $cq < 1$'dir.
:::


::: algorithm alg:gnp-giant-fraction (Sabit nokta yinelemesiyle dev bileşenin oranı)
1. $c \le 1$ ise 0 döndürün
2. $\beta_0 = 1$'den başlayın ve $\beta_{j + 1} = 1 - e^{-c \beta_j}$ koyun
3. iki adım arasındaki fark $10^{-13}$'ten küçük olduğunda durun ve son değeri döndürün
:::

```go file=examples/D4/gnp/gnp.go region=giant
b := 1.0
for {
    next := 1 - math.Exp(-c*b)
    if b-next < 1e-13 {
        return next
    }
    b = next
}
```

$h(x) = 1 - e^{-cx}$ fonksiyonu artandır ve $x > \beta$ için $h(x) < x$'tir, çünkü orada $f < 0$'dır. Dolayısıyla dizi azalarak $\beta$'ya yakınsar ve $h'(\beta) = cq < 1$ olduğundan hata her adımda yaklaşık $cq$ ile çarpılarak küçülür. Program $\beta(1.5) = 0.5828$, $\beta(2) = 0.7968$ ve $\beta(3) = 0.9405$ verir.

## Keşif süreci

Bir $v$ köşesinin bileşeni, her seferinde bir köşe işlenerek bulunabilir. Her köşe keşfedilmiş, etkin ya da nötrdür. Başlangıçta $v$ etkindir, ötekilerin hepsi nötrdür.

1. Etkin bir $u$ köşesi alın; örneğin ilk etkinleşmiş olanı.
2. $u$'dan nötr köşelere giden ikilileri açığa çıkarın. Bunlardan ayrıt olanların nötr uçları etkinleşir.
3. $u$'yu keşfedilmiş yapın. Etkin köşe kalmayınca durun.

Her adım bir köşe keşfeder. $\xi_t$, $t$ adımında etkinleşen köşelerin sayısı, $A_t$ de $t$ adımdan sonra etkin olan köşelerin sayısı olsun. O zaman
$$ A_0 = 1 , \qquad A_t = A_{t - 1} - 1 + \xi_t . $$ {#eq:gnp-walk}
Süreç, $A_t = 0$ olan ilk $t$'de durur ve bu $t$, $v$'nin bileşeninin köşe sayısı $\lvert C(v) \rvert$'dir. $t$ adımında açığa çıkarılan ikililer daha önce hiç açığa çıkarılmamıştır; bu yüzden geçmiş verildiğinde $\xi_t$, deneme sayısı o andaki nötr köşelerin sayısı, olasılığı $p$ olan binom dağılımına sahiptir. Süreç $t$ adımı sonuna kadar $1 + \xi_1 + \dots + \xi_t$ köşe bulmuştur, dolayısıyla $t$ adımında $n - 1 - (\xi_1 + \dots + \xi_{t-1})$ nötr köşe vardır.

Demek ki $A_t$, adımları $\xi_t - 1$ olan ve deneme sayısı yavaşça azalan bir rastgele yürüyüştür. Az sayıda köşe bulunmuşken bu, yavru dağılımı $\operatorname{Bin}(n, c/n)$ olan bir dallanma sürecinin yürüyüşüne yakındır. $c > 1$ için yürüyüşün başlangıçtaki sürüklenmesi $c - 1$'dir ve yürüyüş ya kısa sürede biter ya da tırmanır. 0'a ancak nötr köşeler azaldığında, @fig:gnp-exploration içindeki gibi, yaklaşık $\beta n$ adımdan sonra geri döner.

::: figure fig:gnp-exploration {fig=d4-gnp-exploration width=1}
(a) Küçük bir çizgenin dört adımdan sonraki keşfi: keşfedilmiş köşeler dolu, etkin köşeler içi boş, nötr köşeler küçük. Açığa çıkarılan ayrıtlar düzdür. (b) 2026 tohumlu $G(400, 2/400)$ için, 0'a her ulaştığında yeni bir köşede yeniden başlatılan $A_t$ yürüyüşü. Kısa gezintiler küçük bileşenlerdir. 0 köşesi yalıtılmıştır; bir sonraki gezinti 296 adımdır, yani dev bileşenin büyüklüğündedir; $\beta(2) \cdot 400 \approx 319$'dur.
:::

## Teorem

Bir binom sayımının iki kuyruğuna ihtiyacımız var. İkisi de Chernoff sınırından çıkar.

::: lemma lem:gnp-lower-tail (Bir binom dağılımının kuyrukları) {lean="none: Chernoff bounds for the binomial law are not in Mathlib in this form"}
$X$, $N$ denemeli ve $r$ olasılıklı binom dağılımına sahip olsun; $\mu = N r$ ve $0 < \delta < 1$ olsun. O zaman
$$ \mathbb{P}\big( X \le (1 - \delta) \mu \big) \le e^{-\delta^2 \mu / 2} , \qquad \mathbb{P}(X \ge 2\mu) \le (e/4)^{\mu} . $$
:::

::: proof
@thm:chernoff-bound teoremini $-X$'e ve $-(1 - \delta)\mu$ sayısına uygulayın. $s \ge 0$ için
$$ \mathbb{P}\big( X \le (1 - \delta)\mu \big) \le e^{s(1 - \delta)\mu} \, \mathbb{E}[e^{-sX}] = e^{s(1 - \delta)\mu} (1 - r + r e^{-s})^N \le e^{s(1 - \delta)\mu} e^{\mu(e^{-s} - 1)} , $$
çünkü $1 + x \le e^x$'tir. $e^{-s} = 1 - \delta$ seçin. Üs $-\mu \big( \delta + (1 - \delta) \ln(1 - \delta) \big)$ olur. $g(\delta) = \delta + (1 - \delta)\ln(1 - \delta)$ fonksiyonu için $g(0) = 0$ ve $g'(\delta) = -\ln(1 - \delta) \ge \delta$'dır, dolayısıyla $g(\delta) \ge \delta^2 / 2$'dir. Üst kuyruk için, $s = \ln 2$ ile @thm:chernoff-bound ve $\mathbb{E}[e^{sX}]$ üzerindeki aynı sınır $\mathbb{P}(X \ge 2\mu) \le e^{-2\mu \ln 2} e^{\mu(2 - 1)} = (e/4)^\mu$ verir.
:::

::: theorem thm:gnp-giant (Dev bileşen) {lean="none: the giant component theorem is a long proof"}
$c > 1$, $p = c/n$ olsun ve $\beta = \beta(c)$, $1 - \beta = e^{-c\beta}$'nın $(0, 1)$ içindeki kökü olsun. Öyle bir $K = K(c)$ sabiti vardır ki her $\varepsilon > 0$ için, yüksek olasılıkla $G(n, p)$'nin köşe sayısı $(\beta - \varepsilon) n$ ile $(\beta + \varepsilon) n$ arasında olan bir bileşeni vardır ve öteki her bileşenin en çok $K \ln n$ köşesi vardır.
:::

Bu tek bileşene **dev bileşen** (giant component) denir. İspatın üç adımı vardır. $\delta = (c - 1)/(4c)$, $K = 16/(\delta^2 c)$, $k_- = K \ln n$ ve $k_+ = n^{2/3}$ koyun.

Adım 1, $k_-$ adım boyunca süren bir keşfin $k_+$'ya kadar büyümeyi sürdürdüğünü söyler. Bunu, ayrıca en çok $3c k_+$ köşeli bir $D$ kümesinden de kaçınması gereken bir keşif için ifade ederiz. Böyle bir çalıştırma $D$'nin köşelerini ne nötr ne de etkin sayar ve $D$'ye giden bir ayrıt ortaya çıktığında durur.

::: lemma lem:gnp-exploration (Süren keşifler büyümeyi sürdürür) {lean="none: the exploration process is not modeled"}
$D$, en çok $3c k_+$ köşeli rastgele bir küme olsun; öyle ki $D$ verildiğinde, hiçbir ucu $D$'de olmayan ikililer hâlâ $p$ olasılıklı bağımsız ayrıtlar olsun. $v \notin D$ olsun. $G(n, p)$'de $v$'den başlayan keşfi $D$'den kaçınarak çalıştırın. Büyük $n$ ve $k_- \le t \le k_+$ olan her $t$ için, çalıştırmanın $t$ adım sürmesi ve bunlardan sonra $(c - 1)t/2$'den az etkin köşesi olması olasılığı en çok $n^{-4}$'tür.
:::

::: proof
Bu olay üzerinde $\xi_1 + \dots + \xi_t = A_t - 1 + t < (c + 1)t/2$'dir, dolayısıyla $c k_+$'dan az köşe bulunur. Bu yüzden her adımda nötr köşelerin sayısı en az $n' = n - \lceil 5c k_+ \rceil$'dir. $i$ adımında $\eta_i$, keşfedilen köşeden, sabit bir sıradaki ilk $n'$ nötr köşeye giden ayrıtları saysın; eksik köşelerin yerine yeni bağımsız paralar kullanılsın. $\eta_i$'ler ayrık ikili kümeleri kullanır, dolayısıyla $\operatorname{Bin}(n', p)$ dağılımlı ve bağımsızdırlar; bu olay üzerinde $i \le t$ için $\xi_i \ge \eta_i$'dir. Dolayısıyla olasılık en çok $\mathbb{P}(X < (c + 1)t/2)$'dir; burada $X = \eta_1 + \dots + \eta_t$, beklenen değeri $\mu = t n' c / n = ct(1 - o(1))$ olan bir binom değişkenidir. $(1 - \delta) c = (3c + 1)/4 > (c + 1)/2$ olduğundan, büyük $n$ için $(c + 1)t/2 \le (1 - \delta)\mu$ olur ve @lem:gnp-lower-tail, $e^{-\delta^2 \mu / 2} \le e^{-\delta^2 c t / 4} \le n^{-\delta^2 c K / 4} = n^{-4}$ sınırını verir.
:::

::: proof
@thm:gnp-giant teoreminin ispatı.

Adım 1, orta büyüklük yoktur. @lem:gnp-exploration lemmasını boş $D$ ile bütün $n$ köşeye ve $k_- \le t \le k_+$ olan bütün $t$'lere uygulayın. En az $1 - n^{-2}$ olasılıkla, bu aralıktaki $t$ adım boyunca süren her keşfin bunlardan sonra en az $(c - 1)t/2 > 0$ etkin köşesi vardır. $k_- \le s \le k_+$ olmak üzere $s$ köşeli bir bileşen, $A_s = 0$ olan bir keşif verirdi. Demek ki yüksek olasılıkla her bileşenin köşe sayısı ya $k_-$'den küçük ya da $k_+$'dan büyüktür ve $k_+$ adım süren her keşfin o anda en az $(c - 1)k_+/2$ etkin köşesi vardır.

Adım 2, küçük kısım. $S$, $\lvert C(v) \rvert < k_-$ olan $v$ köşelerinin sayısı olsun. $\mathbb{P}(\lvert C(v) \rvert < k_-) \to q = 1 - \beta$ olduğunu gösteririz. $k_-$'den az köşe bulunmuşken her $\xi_t$, @lem:gnp-exploration lemmasının ispatındaki gibi bağlaşımla, $\operatorname{Bin}(n - k_-, p)$ ve $\operatorname{Bin}(n, p)$ dağılımları arasında kalır. Dolayısıyla $\lvert C(v) \rvert$, $k_-$'nin altında kaldıkları sürece, yavru dağılımları bunlar olan dallanma süreçlerinin $T'$ ve $T''$ toplam büyüklükleri arasındadır:
$$ \mathbb{P}(T'' < k_-) \le \mathbb{P}(\lvert C(v) \rvert < k_-) \le \mathbb{P}(T' < k_-) \le \mathbb{P}(T' < \infty) . $$
Sağ taraf, $\operatorname{Bin}(n - k_-, c/n)$'nin tükenme olasılığıdır ve $q$'ya yakınsar. Gerçekten de $(1 - c(1 - s)/n)^{n - k_-}$ üreten fonksiyonları $[0, 1]$ üzerinde $e^{-c(1 - s)}$'ye düzgün yakınsar ve limitin $q$ kökü basittir, çünkü oradaki $cq$ eğimi 1'den küçüktür. Aynı biçimde $\mathbb{P}(T'' < \infty) \to q$ olur. Son olarak $T'' = t$ olması, toplamı $t - 1$ olan $t$ bağımsız $\operatorname{Bin}(n, p)$ değişkeni gerektirir. $1 - \delta' = 1/c$ ile @lem:gnp-lower-tail gereğince bunun olasılığı en çok $e^{-\delta'^2 c t/2}$'dir, dolayısıyla $\mathbb{P}(k_- \le T'' < \infty) \to 0$ olur. Buradan $\mathbb{E} S = (q + o(1)) n$ çıkar.

Varyans için $\mathbb{E}[S^2]$'yi $\mathbb{P}(\lvert C(v) \rvert < k_-, \lvert C(w) \rvert < k_-)$'nin $(v, w)$ ikilileri üzerinden toplamı olarak yazın. $w \in C(v)$ olan ikililer en çok $n k_-$ verir. $C(v)$, $w \notin J$ olan, $j < k_-$ köşeli bir $J$ kümesiyse yalnızca $J$'den en az bir köşe içeren ikililer açığa çıkarılmıştır ve $[n] \setminus J$ üzerindeki çizge $G(n - j, p)$'dir. Yukarıdaki sınırlar onun için, $\operatorname{Bin}(n - k_-, p)$ yerine $\operatorname{Bin}(n - 2k_-, p)$ ile geçerlidir; bunun tükenme olasılığı da $q$'ya yakınsar. Dolayısıyla $J$'ye göre düzgün olarak $\mathbb{P}(\lvert C(w) \rvert < k_- \mid C(v) = J) = q + o(1)$ olur. Demek ki $\mathbb{E}[S^2] \le n k_- + (q + o(1))^2 n^2$ ve $\operatorname{Var} S = o(n^2)$ olur. Chebyshev eşitsizliği gereğince yüksek olasılıkla $S = (q + o(1)) n$'dir.

Adım 3, tek bir dev bileşen. $v, w$ iki köşe olsun. $v$'den başlayan keşfi $k_+$ adım çalıştırın; $D_v$ bulunan köşeler, $A_v$ etkin olanlar olsun. Çalıştırma yalnızca, keşfedilmiş bir ucu olan ikilileri açığa çıkarır ve bu uç $D_v$'dedir. $v$ dışında bulunan köşelerin sayısı, $n k_+$ denemeli ve beklenen değeri $c k_+$ olan bir binom sayımını aşmaz. @lem:gnp-lower-tail gereğince, olasılığı en çok $(e/4)^{c k_+}$ olan bir olay dışında $\lvert D_v \rvert \le 3c k_+$'dır. Sonra $w$'den başlayan keşfi $D_v$'den kaçınarak $k_+$ adım çalıştırın. $C(v)$ ve $C(w)$'nin her ikisinin de $k_+$'dan çok köşesi olduğunu ve farklı olduklarını varsayın. O zaman ikinci çalıştırma $D_v$ ile hiç karşılaşmaz ve her iki çalıştırma da $k_+$ adım sürer. Adım 1 ve @lem:gnp-exploration gereğince, olasılığı en çok $2n^{-4} + (e/4)^{c k_+}$ olan bir olay dışında, her biri en az $(c - 1)k_+/2$ etkin köşeyle biter. $A_v$ ile $A_w$ arasındaki ikililer açığa çıkarılmamıştır, çünkü iki uçtan hiçbiri keşfedilmiş değildir. Bunların hiçbiri ayrıt değildir; bunun olasılığı en çok şudur:
$$ (1 - p)^{(c - 1)^2 k_+^2 / 4} \le \exp\Big( -\frac{c (c - 1)^2}{4} \, n^{1/3} \Big) . $$
$n^2$ tane $(v, w)$ ikilisi üzerinden bir birleşim, yüksek olasılıkla, $k_+$'dan çok köşeli bileşenlerdeki bütün köşelerin aynı bileşende olduğunu gösterir.

Hepsi birlikte, yüksek olasılıkla, $k_-$'den az köşeli bileşenlerin dışındaki köşeler $n - S = (\beta + o(1)) n$ köşeli bir bileşen oluşturur ve öteki her bileşenin $k_- = K \ln n$'den az köşesi vardır.
:::

@fig:gnp-giant, @thm:gnp-giant teoremini örneklerle karşılaştırıyor.

::: figure fig:gnp-giant {fig=d4-gnp-giant width=1}
$n = 1000$ ve $n = 10\,000$ için, $G(n, c/n)$'nin en büyük bileşenindeki köşelerin oranı, $c$'ye göre; her $c$'de 2026 tohumlu tek bir örnekten. $\beta(c)$ eğrisi mürekkep rengindedir. Oran, $c = 1$'in altında 0'a yakındır; üstünde ise örnekler $\beta(c)$'yi izler, büyük $n$ için daha yakından.
:::

Adım 3'ün başka bir ispatı serpme yöntemini kullanır: $G(n, p)$'yi, $G(n, p_1)$ ile ondan bağımsız ve $p_2$'si küçük bir $G(n, p_2)$'nin birleşimi olarak alın. $G(n, p_2)$'nin az sayıdaki ek ayrıtı, $G(n, p_1)$'in herhangi iki büyük bileşenini birleştirir. @exr:gnp-sprinkling bunu ayrıntısıyla yapar.

::: remark rem:gnp-critical (c = 1 yakını)
$c = 1$'de iki teoremden hiçbiri uygulanmaz. Orada en büyük bileşenin köşe sayısı $n^{2/3}$ mertebesindedir. Erdős ve Rényi $c = 1$'deki değişime çift sıçrama dedi, çünkü en büyük bileşen $\ln n$ mertebesinden, $n^{2/3}$ üzerinden, $n$ mertebesine büyür [@erdosrenyi1960]. D18 Rastgele Çizgeler $p = (1 + \lambda n^{-1/3})/n$ penceresini ele alır.
:::

::: check chk:gnp-giant
1. $c = 2$ için @alg:gnp-giant-fraction algoritmasının üç adımını $\beta_0 = 1$'den başlayarak yapın.
2. @lem:gnp-beta için neden $c > 1$ gerekir? $c = 1/2$ için $1 - \beta = e^{-c\beta}$'nın $[0, 1]$ içindeki kökleri nelerdir?
3. $G(10^6, 3/10^6)$'da yaklaşık kaç köşe dev bileşenin dışındadır ve bunların kaçı yalıtılmıştır?
:::
