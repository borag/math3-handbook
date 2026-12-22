---
title: Düşük duyarlık ve yürüyen hata sınırları
source: content/C3-numerical-linear-algebra/02-backward-stability/07-bks-precision.md
source_hash: "78550dd7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Önceki kısımlardaki sınırlar önseldir: hesaplama başlamadan önce, bütün veriler için geçerlidirler. Ayrıca kötümserdirler; @fig:bks-dot-error ile gösterilen $\sqrt n$ çarpanı ya da daha fazlası kadar. Bu kısım daha iyisini yapmanın üç yolunu ele alır: sonuçla birlikte hesaplanan sınırlar, olasılıksal sınırlar ve düşük duyarlığın dikkatli kullanımı.

## Yürüyen hata sınırları

C1, Horner yöntemi polinomu hesaplarken onun için bir sınır da hesapladı (@alg:flp-horner-running). Bu fikir, toplamlardan ve çarpımlardan kurulan her algoritma için işe yarar.

::: definition def:bks-running-bound (Yürüyen hata sınırı) {lean="none: a definition for the analysis of rounding errors, as in A2"}
Bir algoritmanın **yürüyen hata sınırı** (running error bound), algoritmanın sonucunun hatası için, sonuçla birlikte ve hesaplanan ara değerlerden hesapladığı bir sınırdır.
:::

Bir [[running-error-bound|yürüyen hata sınırı]], @eq:bks-model modelinin ikinci biçimini kullanır: $\operatorname{fl}(x \operatorname{op} y) = (x \operatorname{op} y)/(1 + \eta)$. O zaman her işlemin hatası, $\eta$ çarpı hesaplanan sonuçtur ve program bu sonucu bilir.

::: proposition prop:bks-running-dot (İç çarpım için yürüyen bir sınır) {lean="none: the rounding model is an assumption about the hardware, as in A2"}
$\hat{z}_i = \operatorname{fl}(x_i y_i)$, $\hat{s}_1 = \hat{z}_1$ ve $i = 2, \dots, n$ için $\hat{s}_i = \operatorname{fl}(\hat{s}_{i - 1} + \hat{z}_i)$ olsun. O zaman şu eşitsizlik geçerlidir:
$$ \lvert \hat{s}_n - x^{\mathsf T} y \rvert \le u \sum_{i = 1}^{n} \bigl( \lvert \hat{s}_i \rvert + \lvert \hat{z}_i \rvert \bigr) . $$ {#eq:bks-running-dot}
:::

::: proof
Modelin ikinci biçimine göre $\hat{z}_i (1 + \epsilon_i) = x_i y_i$ ve $\hat{s}_i (1 + \eta_i) = \hat{s}_{i - 1} + \hat{z}_i$ olur; burada $\lvert \epsilon_i \rvert , \lvert \eta_i \rvert \le u$ ve $\eta_1 = 0$'dır. Yani $\hat{z}_i = x_i y_i - \epsilon_i \hat{z}_i$ ve $\hat{s}_i = \hat{s}_{i - 1} + \hat{z}_i - \eta_i \hat{s}_i$ olur. Bu denklemleri $\hat{s}_0 = 0$ alarak $i = 1, \dots, n$ için toplayın:
$$ \hat{s}_n = \sum_{i = 1}^{n} x_i y_i - \sum_{i = 1}^{n} (\epsilon_i \hat{z}_i + \eta_i \hat{s}_i) . $$
Üçgen eşitsizliği @eq:bks-running-dot sonucunu verir.
:::

Program her adımda $\lvert \hat{s}_i \rvert + \lvert \hat{z}_i \rvert$ değerini toplar. Bu toplam da kayan noktada hesaplanır ve bağıl hatası en çok yaklaşık $\gamma_{2n}$ olur; bu, bir sınır için önemli değildir.

```go file=examples/C3/fpa/fpa.go region=running-dot
mu := 0.0
for i := range x {
    z := float64(x[i] * y[i]) // rounded, so no fused multiply-add
    s += z
    mu += math.Abs(s) + math.Abs(z)
}
return s, mu * Double.U()
```

`TestRunningDot` testi, çift duyarlıkta rastgele normal veri kullanır. $n = 10^6$ için hata $2.09 \cdot 10^{-11}$, yürüyen sınır $1.03 \cdot 10^{-7}$ ve önsel sınır $\gamma_n \lvert x \rvert^{\mathsf T} \lvert y \rvert$ değeri $7.07 \cdot 10^{-5}$'tir. Yürüyen sınır, önsel sınırın yaklaşık 700'de biridir, çünkü kısmi toplamların küçük kaldığını görür. Bunun bedeli, her adımda iki toplama daha yapmaktır.

## Olasılıksal sınırlar

@fig:bks-dot-error içindeki $\sqrt n$ hızının bir nedeni vardır. Yuvarlama hataları $\delta_i$ ortalaması 0 olan bağımsız rastgele değişkenler olsaydı, toplamları rastgele yürüyüşte olduğu gibi $\sqrt n \, u$ ile büyürdü. N. Higham ve T. Mary bunu kesin hâle getirdi [@highammary2019].

::: proposition prop:bks-probabilistic (Olasılıksal bir sınır) {lean="none: the rounding model is an assumption about the hardware, as in A2"}
$\delta_1, \dots, \delta_n$, ortalaması 0 olan ve $\lvert \delta_i \rvert \le u$ sağlayan bağımsız rastgele değişkenler olsun ve $\rho_i = \pm 1$ olsun. Her $\lambda > 0$ için, en az $1 - 2 \exp(-\lambda^2 (1 - u)^2/2)$ olasılıkla şu eşitsizlik geçerlidir:
$$ \Bigl\lvert \prod_{i = 1}^{n} (1 + \delta_i)^{\rho_i} - 1 \Bigr\rvert \le \exp \Bigl( \lambda \sqrt n \, u + \frac{n u^2}{1 - u} \Bigr) - 1 = \lambda \sqrt n \, u + O(u^2) $$ {#eq:bks-probabilistic}
Uzunluğu $n$ olan bir iç çarpımın yuvarlama hataları bu varsayımları sağlıyorsa, en az $1 - 2n \exp(-\lambda^2 (1 - u)^2/2)$ olasılıkla $\lvert \hat{s} - s \rvert \le (\lambda \sqrt n \, u + O(u^2)) \lvert x \rvert^{\mathsf T} \lvert y \rvert$ olur.
:::

İspat logaritma alır; böylece çarpım, sınırlı bağımsız terimlerin toplamına dönüşür. Sonra bu toplama Hoeffding'in bir yoğunlaşma eşitsizliği uygulanır [@highammary2019]. $\lambda = 10$ için başarısızlık olasılığı yaklaşık $4n \cdot 10^{-22}$'dir; bu yüzden sınır, $n$ yerine $10 \sqrt n$ ile uygulamada geçerlidir. Tek duyarlıkta $n = 10^6$ için bu, $6 \cdot 10^{-2}$ ile $6 \cdot 10^{-4}$ arasındaki farktır.

Varsayımlar her zaman doğru değildir. En yakına yuvarlama rastgele değil, sabit bir fonksiyondur. @fig:bks-dot-error bir örnek gösterir: pozitif veride kısmi toplamlar büyür, onların yakınındaki kayan noktalı sayılar arasındaki aralık da büyür ve geç toplamaların hataları ortak bir işaret kazanır. Orada hata, $n = 10^6$ için $\sqrt n \, u$ değerinin üstüne çıkar. En kötü durum $nu$ da ortaya çıkabilir; sonraki örnek bunu gösterir.

## Yarım duyarlık ve tuzakları

Yarım duyarlığın aralığı küçüktür: en büyük sayısı $65\,504$'tür, bu yüzden $300^2 = 90\,000$ taşar. $6.1 \cdot 10^{-5}$ değerinin altında sayılar alt normaldir ve bağıl doğruluğu yitirir; $2^{-25} \approx 3 \cdot 10^{-8}$ değerinin altında 0'a yuvarlanırlar. Yarım duyarlıktaki bir algoritma, iki ucu da önlemek için verisini ölçeklemelidir. bfloat16 biçiminin aralığı tek duyarlığınki kadardır, bu yüzden nadiren taşar, ama yalnızca yaklaşık iki ondalık basamağı vardır.

En yakına yuvarlama, bir toplamın büyümesini de durdurabilir. Yarım duyarlıkta 2048 ile 4096 arasındaki sayılar arasında aralık 2'dir. Yani $2048 + 1 = 2049$, 2048 ile 2050 arasında bir eşitlik durumudur ve çifte yuvarlama 2048 verir. Yarım duyarlıkta 4096 tane birin toplamı 2048'de durur; bfloat16'da 256'da durur. Buna durgunluk denir. Bağıl hata $1/2$ ve $15/16$'dır; bu, $\sqrt n \, u$ değerinin çok ötesindedir.

## Stokastik yuvarlama

**Stokastik yuvarlama** (stochastic rounding), $x$ sayısını rastgele yukarı ya da aşağı yuvarlar. $x$, biçimin komşuları $a < b$ arasındaysa, $(x - a)/(b - a)$ olasılıkla $b$'yi, aksi hâlde $a$'yı verir. O zaman sonucun beklenen değeri $x$'in kendisidir. Yani her yuvarlama hatasının ortalaması, veri ne olursa olsun, 0'dır.

```go file=examples/C3/fpa/fpa.go region=stochastic
if x == 0 || math.IsInf(x, 0) || math.IsNaN(x) {
    return x
}
q := f.spacing(x)
lo := math.Floor(x / q)
p := x/q - lo // the probability of rounding up, in [0, 1)
r := lo * q
if rng.Float64() < p {
    r = (lo + 1) * q
}
if math.Abs(r) > f.Max() {
    return math.Copysign(math.Inf(1), x)
}
return r
```

[[stochastic-rounding|Stokastik yuvarlama]] ile birler toplamı artık durgunlaşmaz. 2048'de sonraki toplam $\frac12$ olasılıkla 2050'ye yuvarlanır ve toplam ortalama olarak her adımda 1 artar. `TestSumOnes` testi, yarım duyarlıkta 1'den 5'e kadar tohumlar için 4152, 4100, 4042, 4068 ve 4048 toplamlarını bulur; ortalama 4082'dir. bfloat16'da toplamlar 3680 ile 4256 arasında daha çok değişir, çünkü bu biçimde 2048 ile 4096 arasındaki aralık 16'dır. @fig:bks-stochastic toplamları gösteriyor.

::: figure fig:bks-stochastic {fig=c3-bks-stochastic width=0.95}
4096'ya kadar $n$ için $n$ tane birin toplamı. En yakına yuvarlamayla yarım duyarlıktaki toplam 2048'de, bfloat16'daki toplam 256'da durur. Yarım duyarlıkta stokastik yuvarlamayla toplam, kesin değer $n$'e yakın kalır.
:::

Stokastik yuvarlamanın hatalarının ortalaması yapısı gereği 0'dır ve bu hatalar $u$ yerine $2u$ ile modeli sağlar (@exr:bks-stochastic-mean). Hatalar bağımsız değildir, ama her birinin ortalaması, öncekiler verildiğinde 0'dır. M. Connolly, N. Higham ve T. Mary bir martingal argümanıyla, @prop:bks-probabilistic türünden ve $2u$ içeren bir sınırın veriye hiçbir varsayım getirmeden geçerli olduğunu gösterdi [@connollyhighammary2021]. Makine öğrenmesi için bazı donanımlar bunu bu nedenle sunar.

## Karma duyarlık

**Karma duyarlık** (mixed precision), tek bir algoritmada iki ya da daha fazla biçim kullanır: pahalı kısım için düşük bir duyarlık, doğruluğun gerektiği yerde daha yüksek bir duyarlık. İki yarım duyarlıklı sayının çarpımı en çok 22 anlamlı bit taşır, bu yüzden tek duyarlıkta kesindir. Birçok işlemci yarım duyarlıkta çarpar ve çarpımları tek duyarlıkta toplar. O zaman @prop:bks-dot-order, toplamlar için tek duyarlığın $u$ değeriyle geçerlidir ve yarım duyarlığın tek hatası verinin saklanmasındadır. Bölüm 3'ün planı bu türdendir: $A$ matrisini düşük duyarlıkta ayrıştırır ve yinelemeli iyileştirmenin artıklarını yüksek duyarlıkta hesaplar. Çarpanlar kabadır, ama iyileştirme yüksek duyarlığın doğruluğunu geri kazanır.

::: check chk:bks-precision
1. @prop:bks-running-dot algoritmasını $x = (1, 2, 3)$ ve $y = (1, 1, 1)$ için kesin aritmetikte elle çalıştırın. Yürüyen sınır $u$ biriminde kaçtır?
2. Yarım duyarlıkta var olmayan ilk tam sayı hangisidir? $p$ bitlik bir biçimde birler toplamı nerede durur?
3. Yarım duyarlıkta $x = 2049$ sayısının stokastik yuvarlaması 2048 ya da 2050 verir. Hangi olasılıklarla? Ortalamanın 2049 olduğunu kontrol edin.
:::
