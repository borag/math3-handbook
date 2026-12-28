---
title: Krichevsky ve Trofimov tahmin edicisi
source: content/P5-information-theory/06-universal-coding/03-lziv-kt.md
source_hash: "5569371a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@sec:lziv-opening kısmındaki ikinci yöntem her sayıma bir yarım ekler. Neden bir yarım ve bunun maliyeti en çok nedir? Önce bir metnin bütün olasılıklarının çarpımını hesaplarız. Sonra her bir metin için pişmanlığını sınırlarız.

::: definition def:lziv-kt (Krichevsky ve Trofimov tahmin edicisi) {lean="none: not in Mathlib"}
Bitlerden oluşan bir kelimede $a$ sıfır ve $b$ bir olsun. **Krichevsky-Trofimov tahmin edicisi** (Krichevsky-Trofimov estimator) sonraki bite şu olasılıkları verir:
$$ \text{0 için: } \frac{a + \frac12}{a + b + 1} , \qquad \text{1 için: } \frac{b + \frac12}{a + b + 1} . $$ {#eq:lziv-kt}
:::

::: proposition prop:lziv-kt-product (Olasılıkların çarpımı) {lean="none: not in Mathlib"}
Bir metinde, herhangi bir sırayla, $a$ sıfır ve $b$ bir olsun. Bitlerinin olasılıklarının çarpımı
$$ \kappa(a, b) = \frac{\frac12 \cdot \frac32 \cdots (a - \frac12) \cdot \frac12 \cdot \frac32 \cdots (b - \frac12)}{(a + b)!} , $$ {#eq:lziv-kt-product}
olur; burada boş bir çarpım 1'dir. Bu, bütün madenî paralar üzerinden bir ortalamadır da:
$$ \kappa(a, b) = \int_0^1 \theta^b (1 - \theta)^a \, \frac{d\theta}{\pi \sqrt{\theta (1 - \theta)}} . $$ {#eq:lziv-kt-mixture}
:::

::: proof
Olasılıkların paydaları $1, 2, \ldots, a + b$'dir ve çarpımları $(a + b)!$'dir. Sıfırların payları, sıfırlar nerede durursa dursun, bu sırayla $\frac12, \frac32, \ldots, a - \frac12$'dir. Aynısı birler için de geçerlidir. Bu, birinci formülü ispatlar.

$I(a, b)$ integral olsun. Beta fonksiyonuyla $I(a, b) = \frac1\pi \mathrm{B}(b + \frac12, a + \frac12)$ olur. @prop:cl-beta-function önermesinin 2. maddesi gereğince
$$ I(a, b + 1) = \frac{b + \frac12}{a + b + 1} \, I(a, b) , $$
olur ve 1. maddedeki simetri gereğince aynısı $a$ için de geçerlidir. Bunlar @eq:lziv-kt içindeki çarpanlardır. Geriye $I(0, 0) = 1$ olduğunu görmek kalır. $0 < u < \frac\pi2$ olmak üzere $\theta = \sin^2 u$ koyun. O zaman $d\theta = 2 \sin u \cos u \, du$ ve $\sqrt{\theta (1 - \theta)} = \sin u \cos u$'dur, bu yüzden $I(0, 0) = \frac1\pi \int_0^{\pi/2} 2 \, du = 1$ olur.
:::

Demek ki öğrenen kod, metinler üzerinde bir dağılımdır ve bu dağılımın iki aşaması vardır: $\frac1{\pi \sqrt{\theta(1 - \theta)}}$ yoğunluğuyla bir $\theta$ parası çekin, sonra onu $n$ kez atın. @fig:lziv-beta içinde görüldüğü gibi, yoğunluğun 0 ve 1 yakınında ağırlığı daha çoktur. Dağılımların böyle bir ortalamasına karışım denir.

::: figure fig:lziv-beta {fig=p5-lziv-beta panels=2 width=1.0}
Sol: karışımdaki paraların $\frac{1}{\pi \sqrt{\theta (1 - \theta)}}$ yoğunluğu. Kesikli çizgi düzgün yoğunluktur. Sağ: yedi sıfır ve bir tane bir içeren 00000001 kelimesinden sonra her karışımın para hakkındaki inancı. İkisi de sola kaymıştır ve sürekli eğrinin tepesi 0'a daha yakındır.
:::

Düzgün yoğunluğu kullanırsak ne olur? O zaman aynı adımlar $\mathrm{B}(b + 1, a + 1)$ integralini verir ve sonraki bit $\frac{b + 1}{a + b + 2}$ olasılıkla 1'dir. @prop:cl-beta-function önermesinin 3. maddesi gereğince çarpım şudur:
$$ \int_0^1 \theta^b (1 - \theta)^a \, d\theta = \frac{a! \, b!}{(a + b + 1)!} = \frac1{(n + 1) \binom nb} \qquad (n = a + b) . $$ {#eq:lziv-uniform-mixture}
Bu, @prop:lziv-two-part içindeki $q^*$ dağılımıdır. Demek ki önce saymak ile her sayıma 1 eklemek, yuvarlama farkıyla, aynı koddur. Birinci biçimin başta bütün metne ihtiyacı vardır, ikinci biçimin yoktur.

## Pişmanlık

Sonraki teorem tahmin edicinin vaadidir. Her metin için geçerlidir ve hiçbir olasılık gerektirmez.

::: theorem thm:lziv-kt (Tahmin edicinin pişmanlığı) {lean="none: not in Mathlib"}
$n \ge 1$ bitlik bir metinde $b$ tane bir olsun. O zaman
$$ \log \frac1{\kappa(n - b, b)} \le n \, h\Big( \frac bn \Big) + \frac12 \log n + 1 . $$ {#eq:lziv-kt-regret}
olur. Eşitlik ancak ve ancak $n = 1$ ise geçerlidir.
:::

::: proof
$a = n - b$ olsun. @eq:lziv-best-coin gereğince iddia,
$$ \Delta(a, b) = \sqrt n \, \kappa(a, b) \, \frac{n^n}{a^a b^b} $$
sayısının en az $\frac12$ olduğunu söyler. $n = 1$ için $\kappa = \frac12$ ve $\Delta = \frac12$'dir. Bir harf daha eklemenin $\Delta$'yı her zaman büyüttüğünü gösteriyoruz. Yeni harf 0 olsun; 1 için $a$ ile $b$'nin rollerini değiştirin. @eq:lziv-kt gereğince
$$ \frac{\Delta(a + 1, b)}{\Delta(a, b)} = \underbrace{\Big( 1 + \frac1n \Big)^{n + \frac12}}_{g(n)} \cdot \underbrace{\frac{(a + \frac12) \, a^a}{(a + 1)^{a + 1}}}_{f(a)} . $$
olur. $\ln g(n) > 1$ ve $\ln f(a) > -1$ olduğunu öne sürüyoruz. O zaman oran 1'den büyüktür.

$0 < s < 1$ için $\frac12 \ln \frac{1 + s}{1 - s} = s + \frac{s^3}3 + \frac{s^5}5 + \cdots$ serisini kullanıyoruz. $s = \frac1{2n + 1}$ için $\frac{1 + s}{1 - s}$ bölümü $1 + \frac1n$'dir ve $n + \frac12 = \frac1{2s}$'dir. Buradan şu çıkar:
$$ \ln g(n) = \frac1{2s} \cdot 2 \Big( s + \frac{s^3}3 + \cdots \Big) = 1 + \frac{s^2}3 + \frac{s^4}5 + \cdots > 1 . $$

$a = 0$ için $f(0) = \frac12 > \frac1e$'dir. $a \ge 1$ için $s = \frac1{2a + 1}$ koyun. O zaman
$$ \ln f(a) = \Big( a + \frac12 \Big) \ln \frac a{a + 1} + \ln \frac{a + \frac12}{\sqrt{a (a + 1)}} . $$
olur. İlk hesap gereğince birinci terim $-1 - \frac{s^2}3 - \frac{s^4}5 - \cdots$'dir. İkinci terimde $\frac{a (a + 1)}{(a + \frac12)^2} = 1 - s^2$'dir, bu yüzden bu terim $-\frac12 \ln(1 - s^2) = \frac{s^2}2 + \frac{s^4}4 + \cdots$ olur. $\frac12 > \frac13$, $\frac14 > \frac15$ ve böyle devam ettiği için toplam $-1$'den büyüktür.
:::

@eq:lziv-red-reg gereğince tahmin edicinin fazlalığı her madenî para için en çok $\frac12 \log n + 1$'dir. $n = 1000$ için bu 5.98 bittir.

::: example ex:lziv-kt (On bit)
Bir metinde sekiz sıfır ve iki bir vardır. En iyi paranın 1 gösterme olasılığı $\frac15$'tir ve bu para $10 \, h(0.2) = 7.22$ bit gerektirir. Tahmin edici şunu verir:
$$ \kappa(8, 2) = \frac{\frac12 \cdot \frac32 \cdots \frac{15}2 \cdot \frac12 \cdot \frac32}{10!} = \frac{429}{262144} , $$
Demek ki maliyeti 9.26 bittir. Pişmanlık 2.04 bit, sınır $\frac12 \log 10 + 1 = 2.66$'dır. On bitin bütün sıralarının maliyeti aynıdır.
:::

Program $\kappa$'yı kesin kesirlerle hesaplar. Metnin üzerinden bir kez geçer ve iki sayım tutar.

```go file=examples/P5/universal/universal.go region=estimator
// Estimate returns the product of the chances that the estimator gives to the
// bits of the word x, as an exact fraction.
func Estimate(x []int) *big.Rat {
    p := big.NewRat(1, 1)
    var seen [2]int64 // the numbers of zeros and ones so far
    for _, bit := range x {
        n := seen[0] + seen[1]
        p.Mul(p, big.NewRat(2*seen[bit]+1, 2*(n+1)))
        seen[bit]++
    }
    return p
}
```

Uzun metinler için bir kodlayıcı kesirleri çarpmaz. Sayımları @sec:srcd-arithmetic kısmındaki aritmetik kodlayıcıya harf harf verir ve sayım tablosu her harften sonra değişir.

Sınır ne kadar iyidir? @fig:lziv-regret iki kuralın da $n = 50$ için pişmanlığını gösteriyor. Tahmin edicinin pişmanlığı uçlarda en büyüktür. $n$ sıfırdan oluşan bir metin için
$$ \kappa(n, 0) = \frac{1 \cdot 3 \cdots (2n - 1)}{2 \cdot 4 \cdots (2n)} = \binom{2n}n 4^{-n} , $$ {#eq:lziv-kt-zeros}
olur ve @thm:stirling gereğince bu, $\frac1{\sqrt{\pi n}}$'ye yakındır. Demek ki pişmanlık $\frac12 \log (\pi n) = \frac12 \log n + 0.83$'e yakındır. Aynı teorem ortada yaklaşık $\frac12 \log \frac{\pi n}2 = \frac12 \log n + 0.33$ verir.

::: figure fig:lziv-regret {fig=p5-lziv-regret width=1.0}
$k$ tane bir içeren 50 bitlik metinler için pişmanlık. Noktalar: başlangıç değeri $\frac12$ olan tahmin edici. 3.16 ile 3.65 arasında, 3.82 sınırının (kesikli çizgi) altındadır. Daireler: 1 ekleyen kural. Ortada 2.52 ile biraz daha iyi, uçlarda 5.67 ile daha kötüdür.
:::

1 ekleyen kural, olasılığı $\frac12$'ye yakın olan paralar için daha az, neredeyse sabit metinler için $\log(n + 1)$'e varan bir bedel öder. Yarım, bütün metinler için aynı anda iyi bir uzlaşmadır. @exr:lziv-rule-one iki kuralı karşılaştırır.

## Bağlamlar

Belleği olan bir metnin birden çok sayım çiftine ihtiyacı vardır. Bir $k$ mertebesini sabitleyin. Bir harfin bağlamı, ondan önceki $k$ harfin bloğudur. Her bağlam için bir sayım çifti tutarız ve her çiftin kendi tahmin edicisi vardır. İlk $k$ harfin tam bir bağlamı yoktur, bu yüzden her birine $\frac12$ olasılığını veririz.

::: proposition prop:lziv-contexts (Bağlamlı tahmin edici) {lean="none: not in Mathlib"}
$x^n$, $n > k$ bitlik bir metin olsun ve $k$ bitlik her $s$ bloğu için $Q(\cdot \mid s)$, $\{0, 1\}$ üzerinde herhangi bir dağılım olsun. $k$ mertebeli tahmin edici için $x^n$'nin maliyeti en çok şudur:
$$ \sum_{i = k + 1}^n \log \frac1{Q(x_i \mid x_{i-k} \ldots x_{i-1})} + k + 2^k \Big( \frac12 \log n + 1 \Big) . $$ {#eq:lziv-contexts}
:::

::: proof
$s$ bağlamından sonra gelen harfleri alın; bunlardan $n_s$ tane olsun. Bunlar kendi başlarına bir metindir ve onu $s$'nin tahmin edicisi kodlar. $n_s \ge 1$ ise @thm:lziv-kt gereğince maliyeti, en iyi paranın maliyetinden en çok $\frac12 \log n_s + 1$ fazladır; dolayısıyla $Q(\cdot \mid s)$ parasınınkinden de. Burada $n_s \le n$'dir ve $2^k$ bağlam vardır. İlk $k$ harf $k$ bit tutar.
:::

Kaynak, her harfin dağılımının son $k$ harfe bağlı olduğu durağan bir zincir olsun. $Q$'nun yerine kaynağın gerçek geçiş olasılıkları konunca toplamın beklenen değeri $(n - k) \overline H$'dir. Geri kalanı en çok $k + 2^k (\frac12 \log n + 1)$'dir. $n$'ye bölününce 0'a yakınsar. Demek ki her $k$ için, bu tahmin edicinin aritmetik kodu, bitlerin $k$ mertebeli bütün zincirleri için evrenseldir.

$2^k$ çarpanı uzun bir belleğin bedelidir. $k = 10$ ve $n = 1000$ ile harflerden çok bağlam vardır ve sınır hiçbir şey söylemez. @exr:lziv-orders birçok mertebenin tahmin edicilerini tek bir tahmin edicide karıştırır.

::: check chk:lziv-kt
1. Bir metinde şimdiye kadar beş sıfır vardır. Tahmin edici 1'e hangi olasılığı verir ve 1 ekleyen kural hangi olasılığı verir?
2. $\kappa(2, 2)$'yi hesaplayın. Kaç metinde iki sıfır ve iki bir vardır ve bunlar toplam olasılığın hangi kısmını alır?
3. Bir metin 500 tane 01 bloğundan oluşuyor. Bağlamsız tahmin edicinin maliyeti, yaklaşık 20 bit farkıyla, nedir ve $k = 1$ ile nedir?
:::
