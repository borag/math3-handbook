---
title: Tek kullanım için bir sınır ve hız
source: content/P5-information-theory/09-channel-coding/04-ccth-one-shot.md
source_hash: "86093cca"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Tipik çözücü üç test yapar ve her test bir şeyler boşa harcar. Bir test yeterlidir. Bu test, çıktının kelimeden sonra ne kadar olası olduğunu, kelime hakkında hiçbir bilgi olmadan ne kadar olası olduğuyla karşılaştırır.

::: definition def:ccth-density (Bilgi yoğunluğu) {lean="none: not in Mathlib"}
$W$, $\mathcal{X}$'ten $\mathcal{Y}$'ye bir kanal, $p$, $\mathcal{X}$ üzerinde bir dağılım ve $q = pW$ onun çıktı dağılımı olsun. $q(y) > 0$ için $x$ ile $y$'nin **bilgi yoğunluğu** (information density) şudur:
$$ i(x; y) = \log \frac{W(y \mid x)}{q(y)} . $$ {#eq:ccth-density}
$W(y \mid x) = 0$ ise bu $-\infty$'dur. $q(y) = 0$ için de $i(x; y) = -\infty$ alırız.
:::

$(X, Y)$'nin ortak dağılımı $p(x) W(y \mid x)$ olsun. O zaman 1 olasılıkla $W(Y \mid X) > 0$ ve $q(Y) > 0$ olur, bu yüzden $i(X; Y)$ sonludur ve @prop:mutu-forms gereğince $\mathbb{E} \, i(X; Y) = I(p, W)$'dir. Bölüm 8'de bu yoğunluğu en iyi bir girdi dağılımı için kullandık. Burada $p$ herhangi bir dağılımdır ve $W$, tek kullanımlık ya da bir blok için bir kanal olabilir.

::: theorem thm:ccth-one-shot (Bağımlılık testi sınırı) {lean="none: not in Mathlib"}
$W$ bir kanal, $p$, $\mathcal{X}$ üzerinde bir dağılım ve $M \ge 2$ olsun. $t = \log \frac{M - 1}2$ alın. $W$'nin bir kullanımı için, $M$ mesajlı ve ortalama hatası en çok aşağıdaki sayı olan bir kod vardır:
$$ \mathbb{E} \, 2^{- \max(0, \, i(X; Y) - t)} , $$ {#eq:ccth-one-shot}
burada $(X, Y)$'nin dağılımı $p(x) W(y \mid x)$'tir.
:::

$M = 2$ için $t$ sayısı $-1$'dir, demek ki negatif olabilir. Sınır @polyanskiy2010 kaynağından gelir ve adı çözücünün ne yaptığını söyler: $x$ ile $y$'nin birbirine bağlı olup olmadığını test eder.

::: proof
*Kodlar.* $X(1), \ldots, X(M)$ kod kelimelerini, her birinin dağılımı $p$ olacak ve herhangi ikisi bağımsız olacak biçimde çekin.

*Çözücü.* $i(x(m); y) > t$ olan en küçük $m$'yi alır. Böyle bir $m$ yoksa 0 cevabını verir. $t$ değerinin kendisi testi geçmez.

*$m$ mesajının hatası.* Bir hata için iki olaydan biri gerekir. Ya doğru kelime testi geçemez, yani $i(X(m); Y) \le t$ olur. Ya da daha önceki bir kelime testi geçer: bir $m' < m$ için $i(X(m'); Y) > t$ olur. Birinci olay için $(X(m), Y)$'nin dağılımı $p(x) W(y \mid x)$'tir. İkincisi için $X(m')$, $X(m)$'den bağımsızdır ve $Y$ yalnızca $X(m)$'ye ve gürültüye bağlıdır. Demek ki $X(m')$ ile $Y$ bağımsızdır ve dağılımları $p$ ile $q$'dur. Birleşim sınırı gereğince $\lambda_m$'nin bütün kodlar üzerindeki ortalaması en çok şudur:
$$ \mathbb{P}\big( i(X; Y) \le t \big) + (m - 1) \, \mathbb{P}\big( i(\tilde X; Y) > t \big) , $$
burada $\tilde X$'in dağılımı $p$'dir ve $\tilde X$, $Y$'den bağımsızdır. $m - 1$'in $1, \ldots, M$ mesajları üzerindeki ortalaması $\frac{M - 1}2 = 2^t$'dir.

*Dağılımın değiştirilmesi.* $p(x) > 0$ ve $i(x; y) > t$ ise $W(y \mid x) > 0$ ve $q(y) = W(y \mid x) \, 2^{-i(x; y)}$ olur. Buradan
$$ \mathbb{P}\big( i(\tilde X; Y) > t \big) = \sum_{x, y \, : \, i(x; y) > t} p(x) \, q(y) = \sum_{x, y \, : \, i(x; y) > t} p(x) \, W(y \mid x) \, 2^{-i(x; y)} . $$ {#eq:ccth-change}

*Toplam.* Demek ki ortalama hatanın kodlar üzerindeki ortalaması en çok şudur:
$$ \sum_{x, y \, : \, i(x; y) \le t} p(x) W(y \mid x) + \sum_{x, y \, : \, i(x; y) > t} p(x) W(y \mid x) \, 2^{t - i(x; y)} . $$
Bu, $i(X; Y) \le t$ olan yerde 1'in, $i(X; Y) > t$ olan yerde $2^{-(i(X; Y) - t)}$'nin ortalamasıdır. Demek ki @eq:ccth-one-shot sayısıdır. En az bir kod ortalamadan daha kötü değildir.
:::

İspat yalnızca herhangi *iki* kod kelimesinin bağımsız olmasını kullanır. @sec:ccth-linear buna dayanır.

::: corollary cor:ccth-simple (Basit bir biçim) {lean="none: not in Mathlib"}
Her $\gamma > 0$ için @thm:ccth-one-shot kodunun ortalama hatası en çok şudur:
$$ \mathbb{P}\big( i(X; Y) \le \log M + \gamma \big) + 2^{-\gamma} . $$ {#eq:ccth-simple}
:::

::: proof
$i(X; Y) > \log M + \gamma$ ise $i(X; Y) - t > \log M - \log \frac{M - 1}2 + \gamma > \gamma$ olur ve @eq:ccth-one-shot içindeki değişken $2^{-\gamma}$'dan küçüktür. Değilse en çok 1'dir.
:::

Bölüm 10'da çıktılar gerçek sayılardır. Girdi alfabesi sonlu olsun. Her $x$ girdisi için çıktının $\mathbb{R}$ üzerinde parçalı sürekli bir $W(y \mid x) > 0$ yoğunluğu olsun. O zaman $q(y) = \sum_x p(x) W(y \mid x)$ pozitif bir yoğunluktur ve $i(x; y)$ önceki gibi tanımlanır. $x^n$ kelimesi verildiğinde $Y_1, \ldots, Y_n$ çıktıları bağımsızdır ve yoğunlukları $W(y \mid x_j)$'dir. Sonraki ispat yalnızca bir değişken üzerinden integraller gerektirir.

::: corollary cor:ccth-real-output (Yoğunluğu olan çıktılar) {lean="none: not in Mathlib"}
Böyle bir kanal, girdi alfabesi üzerinde bir $p$ dağılımı, $n, M \ge 1$ ve $\gamma > 0$ alın. Her biri, dağılımı $p$ olan $n$ bağımsız harften oluşan $M$ bağımsız kelime çekin. Her kelime tablosu için öyle bir çözücü vardır ki her $m$ mesajı için $\lambda_m$ hatasının tablolar üzerindeki ortalaması en çok şudur:
$$ \mathbb{P}\Big( \sum_{j=1}^n i(X_j; Y_j) \le \log M + \gamma \Big) + 2^{-\gamma} , $$ {#eq:ccth-real-output}
burada $(X_j, Y_j)$ çiftleri bağımsızdır ve dağılımları $p(x) W(y \mid x)$'tir. Demek ki en az bir tablonun ortalama hatası en çok bu sayıdır.
:::

::: proof
$s = \log M + \gamma$ olsun. Çözücü $\sum_j i(x_j(m); y_j) > s$ olan en küçük $m$'yi alır. @thm:ccth-one-shot ispatındaki gibi, $\lambda_m$'nin ortalaması en çok şudur:
$$ \mathbb{P}\Big( \sum_j i(X_j; Y_j) \le s \Big) + (M - 1) \, \mathbb{P}\Big( \sum_j i(\tilde X_j; Y_j) > s \Big) , $$
burada $\tilde X^n$ kelimesinin dağılımı $X^n$'ninkidir ve $\tilde X^n$, $Y^n$'den bağımsızdır. @thm:markov-inequality gereğince son olasılık, $\prod_j 2^{i(\tilde X_j; Y_j)}$ çarpımının ortalamasının en çok $2^{-s}$ katıdır. Bunun $n$ çarpanı bağımsızdır, bu yüzden ortalaması $n$ ortalamanın çarpımıdır. Bunların her biri şudur:
$$ \sum_x p(x) \int q(y) \, \frac{W(y \mid x)}{q(y)} \, dy = \sum_x p(x) \int W(y \mid x) \, dy = 1 . $$
Demek ki ikinci terim en çok $(M - 1) \, 2^{-s} < 2^{-\gamma}$'dır. Sonlu sayıda tablo vardır ve en az biri ortalamadan daha kötü değildir.
:::

Şimdi @cor:ccth-simple sonucunu $n$ kullanıma, yani harfleri bağımsız olan $W^n$ kanalına uygulayın. İki kelimenin yoğunluğu bir toplamdır: $i(x^n; y^n) = \sum_i i(x_i; y_i)$. Terimleri bağımsızdır ve ortalamaları $I(p, W)$'dir. Demek ki $R < C$ ve en iyi bir dağılım için zayıf yasa, kodlama teoremini tipik kümeler olmadan ikinci kez ispatlar. @fig:ccth-density ile görüldüğü gibi yeni ispat daha fazlasını söyler. Hata, harf başına yoğunluğu oranın altına düşen az sayıda çıktıdan gelir.

::: figure fig:ccth-density {fig=p5-ccth-density width=1.0 panels=2}
0.11 gürültüsü için $\frac1n i(X^n; Y^n)$'nin dağılımı; solda $n = 100$, sağda $n = 1000$. Çubukların yüksekliği olasılıklardır. Kesikli çizgi 0.404 oranıdır ve $C = 0.5$'tir. Oranın altındaki kısım boyalıdır. $n = 100$ için dağılımın 0.133'lük payı oranın altındadır. $n = 1000$ için bu pay 0.0010'dur.
:::

## Simetrik kanal için kesin toplamlar

$0 < p < \frac12$ olmak üzere gürültüsü $p$ olan ikili simetrik kanalı ve hilesiz girdi bitlerini alın. Gürültü $n$ bitin $t$ tanesini ters çeviriyorsa $i(x^n; y^n) = n + \log \big( p^t (1 - p)^{n - t} \big)$ olur. Demek ki @eq:ccth-one-shot, $t$ üzerinden bir toplam hâline gelir:
$$ \sum_{t=0}^n \binom nt \min\Big( p^t (1 - p)^{n - t} , \; (M - 1) \, 2^{-n-1} \Big) . $$ {#eq:ccth-bsc-sum}
Bir bilgisayar bu $n + 1$ terimi hızla toplar. `examples/P5/coding2/` içindeki program bunu logaritmalarla yapar, çünkü çarpanlar onun sayıları için çok büyük ve çok küçüktür.

```go file=examples/P5/coding2/coding2.go region=dtbound
// DTBound returns the sum of the dependence testing bound for a code of the
// length n on the binary symmetric channel with the noise p. The number of
// the messages is M, and logM1 is the logarithm of M - 1.
func DTBound(n int, logM1, p float64) float64 {
    wrong := logM1 - float64(n) - 1
    sum := 0.0
    for t := 0; t <= n; t++ {
        right := logNoise(n, t, p)
        sum += math.Exp2(logBinomial(n, t) + min(right, wrong))
    }
    return sum
}
```

0.1 gürültüsü, $n = 10\,000$ ve $M = 2^{5000}$ için toplam 0.000656'dır. Bu, @sec:ccth-opening kısmındaki sayfa için olan koddur. 0.5 oranı ve 0.01 hatası için $n = 5300$ uzunluğu yeterlidir.

## Sonlu bir uzunluğun bedeli

Verilen bir $n$ ve verilen bir hata için oran $C$'ye ne kadar yakın olabilir? Cevap, kanalın bir sayısını daha gerektirir: yoğunluğun yayılımı.

::: definition def:ccth-dispersion (Saçılım) {lean="none: not in Mathlib"}
$p$, $\mathcal{X}$ üzerinde bir dağılım ve $(X, Y)$'nin dağılımı $p(x) W(y \mid x)$ olmak üzere $V(p, W) = \operatorname{Var} i(X; Y)$ olsun. $V(p, W)$'nin bütün en iyi $p$ girdi dağılımları üzerindeki en küçük değerine $W$'nin **kanal saçılımı** (channel dispersion) denir ve $V$ ile gösterilir.
:::

En küçük değer vardır, çünkü en iyi dağılımların kümesi kapalıdır (@thm:cpty-exists) ve $V(p, W)$, $p$'ye göre süreklidir. Süreklilik için küçük $p(x)$ değerlerine bakmak gerekir. $p(x) W(y \mid x) \le q(y) \le 1$'dir, bu yüzden $|i(x; y)|$ en çok $\log \frac1{p(x)}$ ile $\log \frac1{W(y \mid x)}$'in büyüğüdür. Demek ki $p(x) W(y \mid x) \, i(x; y)^2$ terimi $p(x)$ ile birlikte 0'a yakınsar.

İkili simetrik kanal için $V = p (1 - p) \log^2 \frac{1 - p}p$'dir. Bölüm 4'teki gibi $Q^{-1}(\delta)$, standart normal bir değişkenin $\delta$ olasılıkla aştığı sayıdır.

::: corollary cor:ccth-dispersion (Kapasiteye yakın oranlar) {lean="none: not in Mathlib"}
$0 < \delta < 1$ olsun, $p$ herhangi bir en iyi girdi dağılımı ve $V = V(p, W)$ olsun.

1. $V > 0$ ise her $a > 0$ için öyle bir $n_0$ sayısı vardır ki her $n \ge n_0$ için, ortalama hatası en çok $\delta$ olan ve şunu sağlayan bir $(n, M)$ kodu vardır:
$$ \log M \ge n C - \sqrt{n V} \, Q^{-1}(\delta) - a \sqrt n . $$ {#eq:ccth-dispersion}
2. $V = 0$ ise her $n \ge 1$ için, ortalama hatası en çok $\delta$ olan ve $\log M \ge n C - \log \frac1{2 \delta}$ eşitsizliğini sağlayan bir $(n, M)$ kodu vardır.
:::

::: proof
$S_n = i(X^n; Y^n)$, $n$ yoğunluğun toplamı olsun. Terimleri bağımsızdır, sonlu sayıda değer alır, ortalamaları $C$ ve varyansları $V$'dir.

*Madde 1.* $z = Q^{-1}(\delta)$, $L = nC - z \sqrt{nV} - a \sqrt n$ ve $M = \lceil 2^L \rceil$ olsun. $V > 0$ olması $C > 0$ olmasını gerektirdiğinden büyük $n$ için $L \ge 1$'dir. Demek ki $M \ge 2$ ve $\log M \le L + 1$ olur. @cor:ccth-simple sonucunu $\gamma = \frac a2 \sqrt n$ ile kullanın. Hata en çok şudur:
$$ \mathbb{P}\Big( \frac{S_n - nC}{\sqrt{nV}} \le - z - \frac{a}{2 \sqrt V} + \frac1{\sqrt{nV}} \Big) + 2^{- \frac a2 \sqrt n} . $$
Büyük $n$ için $\frac1{\sqrt{nV}} \le \frac a{4 \sqrt V}$ olur. O zaman birinci terim en çok, değerin en çok $-z - \frac a{4 \sqrt V}$ olması olasılığıdır. @thm:clt-mgf gereğince bu olasılık $\Phi(-z - \frac a{4 \sqrt V})$'ye yakınsar; burada $\Phi$ standart normal dağılımın dağılım fonksiyonudur. Bu sayı $\Phi(-z) = \delta$'dan küçüktür. İkinci terim 0'a yakınsar. Demek ki bütün büyük $n$'ler için toplam en çok $\delta$'dır.

*Madde 2.* Şimdi 1 olasılıkla $S_n = nC$'dir. $M = 1 + \lfloor 2 \delta \, 2^{nC} \rfloor$ olsun. O zaman $M \ge 2 \delta \, 2^{nC}$ olur ve bu, $\log M$ için istenen sınırdır. $M = 1$ ise kod hata yapmaz. $M \ge 2$ ise $t = \log \frac{M - 1}2 \le nC + \log \delta$ olur. Demek ki @eq:ccth-one-shot en çok $2^{-(nC - t)} \le \delta$'dır.
:::

$\delta < \frac12$ için $Q^{-1}(\delta)$ sayısı pozitiftir. Demek ki en iyi sınırı en küçük $V$ verir ve saçılımın en küçük değerle tanımlanmasının nedeni budur.

Sonuç, gerçeğin bir yarısıdır. Öteki yarısı, @polyanskiy2010 kaynağının burada yalnızca ifade ettiğimiz bir teoremidir. $M^*(n, \delta)$, ortalama hatası en çok $\delta$ olan bir $(n, M)$ kodunun en büyük $M$'si olsun. Her ayrık belleksiz kanal ve $0 < \delta \le \frac12$ için
$$ \log M^*(n, \delta) = n C - \sqrt{n V} \, Q^{-1}(\delta) + O(\log n) . $$ {#eq:ccth-second-order}
$\frac12 < \delta < 1$ için $V$'nin yerini, $V(p, W)$'nin en iyi dağılımlar üzerindeki en büyük değeri alır. Makalede “egzotik” kanallar denen bir istisna türü vardır. Bunlar için bu en büyük değer 0'dır, ama hiçbir en iyi dağılımın kullanmadığı bir girdinin ıraksaması $C$'dir ve yoğunluğu sabit değildir. O zaman makale $\delta > \frac12$ için yalnızca, $G$ bir sabit olmak üzere, bir $nC + G n^{1/3}$ üst sınırını ispatlar.

$0 < p < 1$ ve $p \ne \frac12$ olan $p$ gürültüsü için makale sonraki terimi de bulur: sınırlı bir hata farkıyla $\frac12 \log n$'dir. Formül sınır durumunu da çözer. $V > 0$ ise $M \ge 2^{nC}$ mesajlı bir kodun hatası, büyük $n$ için, her $\delta < \frac12$'nin üstündedir. Demek ki $C$ oranı ulaşılabilir değildir.

::: example ex:ccth-speed (0.11 gürültüsü için kısa kelimeler)
$p = 0.11$ olsun. O zaman $C = 0.500$ ve $V = 0.891$'dir. İzin verilen hata $\delta = 0.001$'dir ve $Q^{-1}(0.001) = 3.090$'dır. Program her $n$ için, @eq:ccth-bsc-sum toplamının en çok $\delta$ olduğu en büyük $M$'yi bulur. Tablo $\frac1n \log M$ oranını $C - \sqrt{V/n} \, Q^{-1}(\delta)$ ile ve aynı sayının $\frac{\log n}{2n}$ fazlasıyla karşılaştırıyor.

| $n$ | ispatlanan oran | $C - \sqrt{V/n} \, Q^{-1}(\delta)$ | $\frac{\log n}{2n}$ ile |
| --- | --- | --- | --- |
| 128 | 0.214 | 0.242 | 0.270 |
| 500 | 0.362 | 0.370 | 0.379 |
| 1000 | 0.404 | 0.408 | 0.413 |
| 2000 | 0.433 | 0.435 | 0.438 |

$n = 1000$'de bir kod kapasitenin $\%81$'ine ulaşır. $C$'ye olan uzaklık $\frac1{\sqrt n}$ gibi küçülür, bu yüzden uzaklığın yarısı için kelimelerin uzunluğu yaklaşık dört katına çıkmalıdır.
:::

@fig:ccth-speed aynı sayıları daha çok uzunluk için gösteriyor.

::: figure fig:ccth-speed {fig=p5-ccth-speed width=1.0}
Logaritmik bir eksende $n$ uzunluğuna göre, 0.11 gürültüsü ve 0.001 hatası için oranlar. Noktalar: @thm:ccth-one-shot teoreminin ispatladığı oran. Eğri: $C - \sqrt{V/n} \, Q^{-1}(\delta)$ yaklaşımı. Kesikli çizgi: kapasite.
:::

::: check chk:ccth-one-shot
1. @thm:ccth-one-shot sınırını, $k$ harf üzerindeki gürültüsüz kanalın bir kullanımı için düzgün bir girdiyle ve $M = k$ ile hesaplayın. En iyi ortalama hata nedir?
2. Kayıp olasılığı $\alpha$ olan silinti kanalı için $V$'yi hesaplayın.
3. Bölüm 7'deki daktilo için düzgün dağılımda $V = 0$'dır. @cor:ccth-dispersion, madde 2, $\delta = 0.01$ için neyi vaat eder? Harfleri birer atlayarak kullanan kod ne kadar iyidir?
4. Bir telefon görüşmesi en çok $n = 128$ kullanımlık kelimeler gerektirir. 0.001 hatası için 0.5 kapasitesinin ne kadarlık bir payını elde ederiz?
:::
