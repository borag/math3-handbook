---
title: Doğrusallık ve bir fonksiyonun beklenen değeri
source: content/P1-probability/04-expectation/04-exp-linearity.md
source_hash: "823b0262"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir davette $n$ misafir şapkalarını kapıda bırakıyor. Davetin sonunda şapkalar rastgele bir sırayla geri geliyor: $n!$ sıranın her biri eşit olasılıklı. Ortalama kaç misafir kendi şapkasını geri alır? Bu sayının dağılımı basit değildir: kimsenin kendi şapkasını almama olasılığı D1'deki düzensiz sıralamaları içerir. Ama ortalama her $n$ için 1'dir ve ispat iki satır sürer. İspat, bu bölümün en yararlı kuralını kullanır: bir toplamın beklenen değeri, beklenen değerlerin toplamıdır.

## Doğrusallık ve monotonluk

::: theorem thm:linearity-expectation (Doğrusallık ve monotonluk)
$X$ ve $Y$, aynı olasılık uzayında integrallenebilir rastgele değişkenler olsun ve $a, b \in \mathbb{R}$ olsun. O zaman $aX + bY$ integrallenebilirdir ve
$$ \mathbb{E}[aX + bY] = a \, \mathbb{E}[X] + b \, \mathbb{E}[Y] . $$
Her sonuçta $X \le Y$ ise $\mathbb{E}[X] \le \mathbb{E}[Y]$ olur.
:::

::: proof
İspat üç adımdan oluşur. Birinci adım burada tamdır. İkinci adım, N6'da ispatlanan @thm:exp-general-agrees teoreminin 1. maddesini kullanır.

Adım 1: sonlu sayıda değer. $X$ değerlerini $s \in S$ kümesinden, $Y$ değerlerini $t \in T$ kümesinden alsın ve $S$ ile $T$ sonlu olsun. $A_{st} = \{X = s, Y = t\}$ olayları ayrıktır ve birleşimleri $\Omega$'dır. Dolayısıyla $\mathbb{P}(X = s) = \sum_{t} \mathbb{P}(A_{st})$ ve $\mathbb{E}[X] = \sum_{s, t} s \, \mathbb{P}(A_{st})$ olur; aynı biçimde $\mathbb{E}[Y] = \sum_{s, t} t \, \mathbb{P}(A_{st})$ bulunur. $Z = aX + bY$ değişkeni, $as + bt = z$ olan $A_{st}$ olaylarının birleşiminde $z$ değerini alır. Buradan şu bulunur:
$$ \mathbb{E}[Z] = \sum_{z} z \sum_{as + bt = z} \mathbb{P}(A_{st}) = \sum_{s, t} (as + bt) \, \mathbb{P}(A_{st}) = a \, \mathbb{E}[X] + b \, \mathbb{E}[Y] . $$

Adım 2: $X, Y \ge 0$ ve $a, b \ge 0$. $X_n = \psi_n(X)$ ve $Y_n = \psi_n(Y)$ alın. $a X_n + b Y_n$ değişkenleri sonlu sayıda değer alır, en az 0'dır ve $aX + bY$'ye doğru artar. @thm:exp-general-agrees teoreminin 1. maddesi ve Adım 1 ile şu bulunur:
$$ \mathbb{E}[aX + bY] = \lim_n \mathbb{E}[a X_n + b Y_n] = \lim_n \big(a \, \mathbb{E}[X_n] + b \, \mathbb{E}[Y_n]\big) = a \, \mathbb{E}[X] + b \, \mathbb{E}[Y] , $$
ve bu, değerlerden bazıları $\infty$ olduğunda da doğrudur. Özel olarak, $0 \le X \le Y$ için $\mathbb{E}[Y] = \mathbb{E}[X] + \mathbb{E}[Y - X] \ge \mathbb{E}[X]$ bulunur.

Adım 3: genel durum. $|aX + bY| \le |a| \, |X| + |b| \, |Y|$ eşitsizliğinden ve Adım 2'den $\mathbb{E}[|aX + bY|] \le |a| \, \mathbb{E}[|X|] + |b| \, \mathbb{E}[|Y|] < \infty$ olur, yani $aX + bY$ integrallenebilirdir. $a = -1$ için: $(-X)^+ = X^-$ ve $(-X)^- = X^+$, bu yüzden $\mathbb{E}[-X] = -\mathbb{E}[X]$. $a > 0$ için: $(aX)^\pm = a X^\pm$, bu yüzden Adım 2'ye göre $\mathbb{E}[aX] = a \, \mathbb{E}[X]$. Toplam için $Z = X + Y$ yazın. O zaman $Z^+ - Z^- = X^+ - X^- + Y^+ - Y^-$ olur, dolayısıyla şu eşitlik geçerlidir:
$$ Z^+ + X^- + Y^- = Z^- + X^+ + Y^+ . $$
Her iki taraf da negatif olmayan integrallenebilir değişkenlerin toplamıdır. Adım 2'den $\mathbb{E}[Z^+] + \mathbb{E}[X^-] + \mathbb{E}[Y^-] = \mathbb{E}[Z^-] + \mathbb{E}[X^+] + \mathbb{E}[Y^+]$ bulunur ve bu sayıların hepsi sonludur. Terimleri düzenleyin: $\mathbb{E}[Z] = \mathbb{E}[X] + \mathbb{E}[Y]$. Son olarak, $X \le Y$ ise $Y - X \ge 0$ olur, bu yüzden $\mathbb{E}[Y] - \mathbb{E}[X] = \mathbb{E}[Y - X] \ge 0$.
:::

::: lean thm:linearity-expectation
:::

Tümevarımla, integrallenebilir $X_1, \ldots, X_n$ için $\mathbb{E}[X_1 + \cdots + X_n] = \mathbb{E}[X_1] + \cdots + \mathbb{E}[X_n]$ elde edilir. Ayrıca bir $c$ sabiti için $\mathbb{E}[X + c] = \mathbb{E}[X] + c$ olur ve $-|X| \le X \le |X|$ eşitsizliğinden $|\mathbb{E}[X]| \le \mathbb{E}[|X|]$ çıkar. Bağımsızlık gerekmez: değişkenler birbirine herhangi bir biçimde bağlı olabilir.

::: example ex:exp-hats (Çözümlü bir örnek: şapkalar)
$I_k$, “$k$ numaralı misafir kendi şapkasını alır” olayının gösterge değişkeni olsun. Her şapka her misafire eşit olasılıkla gider, bu yüzden $\mathbb{E}[I_k] = \mathbb{P}(I_k = 1) = \frac1n$ olur. Kendi şapkasını alan misafirlerin sayısı $N = I_1 + \cdots + I_n$ değişkenidir. Doğrusallıktan şu bulunur:
$$ \mathbb{E}[N] = \sum_{k=1}^{n} \mathbb{E}[I_k] = n \cdot \frac1n = 1 . $$
Olaylar bağımsız değildir: $n - 1$ misafir kendi şapkasını almışsa son misafir de kendi şapkasını almıştır. Doğrusallık buna aldırmaz.
:::

Aynı biçimde, tura gelme olasılığı $p$ olan bir madenî paranın $n$ atışındaki tura sayısı, her birinin ortalaması $p$ olan $n$ göstergenin toplamıdır. Dolayısıyla ortalaması $np$'dir. Bölüm 5 bu sonucu, binom olasılıklarından daha çok işlemle elde eder.

## X'in bir fonksiyonunun beklenen değeri

$X$ hilesiz bir zar olsun. $\mathbb{E}[X^2]$ kaçtır? $Y = X^2$ değişkeni 1, 4, 9, 16, 25, 36 değerlerini alır ve her birinin olasılığı $\frac16$'dır, bu yüzden $\mathbb{E}[Y] = \frac{91}{6}$ olur. $Y$'nin dağılımına ihtiyaç duymadık: $x^2$ değerlerini $X$'in $p_X(x)$ olasılıklarıyla ağırlıklandırabilirdik. $g$ birebir olmadığında, $X$'in birkaç değeri $g(X)$'in tek bir değerini verir ve olasılıkları toplanır, @fig:exp-lotus içindeki gibi. İstatistikçiler bu kuralı, kimse ispatlamadan çok önce kullandı ve bu yüzden kuralın adı “bilinçsiz istatistikçi kuralı”dır.

::: figure fig:exp-lotus {fig=p1-lotus width=1}
$X$'in $\{-2, -1, 0, 1, 2\}$ üzerinde düzgün olduğu ve $g(x) = x^2$ olduğu durum için bilinçsiz istatistikçi kuralı. (a) $X$'in olasılık kütle fonksiyonu ve $g$'nin değerlerine giden oklar. (b) $Y = X^2$ değişkeninin olasılık kütle fonksiyonu: 1 ve 4'teki çubuklar ikişer çubuğu toplar. Her iki yol da $\mathbb{E}[X^2] = 2$ verir.
:::

::: theorem thm:lotus (Bilinçsiz istatistikçi kuralı)
$X$ bir rastgele değişken ve $g : \mathbb{R} \to \mathbb{R}$, $g(X)$ bir rastgele değişken olacak biçimde bir fonksiyon olsun.

1. $X$ kesikli ise ve değerlerini $x \in S$ kümesinden alıyorsa, $g(X)$ ancak ve ancak $\sum_{x \in S} |g(x)| \, p_X(x) < \infty$ olduğunda integrallenebilirdir ve o zaman şu eşitlik geçerlidir:
$$ \mathbb{E}[g(X)] = \sum_{x \in S} g(x) \, p_X(x) . $$
2. $X$'in yoğunluğu $f_X$ ise ve $g$ parçalı sürekli ise, $g(X)$ ancak ve ancak $\int_{-\infty}^{\infty} |g(x)| f_X(x) \, dx < \infty$ olduğunda integrallenebilirdir ve o zaman şu eşitlik geçerlidir:
$$ \mathbb{E}[g(X)] = \int_{-\infty}^{\infty} g(x) \, f_X(x) \, dx . $$
:::

::: proof
Madde 1. $Y = g(X)$ değişkeni kesiklidir ve değerlerini $y \in g(S)$ kümesinden alır. $\{Y = y\}$ olayı, $g(x) = y$ olan $\{X = x\}$ olaylarının ayrık birleşimidir, bu yüzden $p_Y(y) = \sum_{x : g(x) = y} p_X(x)$ olur. Negatif olmayan terimlerin toplamı herhangi bir biçimde gruplanabilir, dolayısıyla şu eşitlik geçerlidir:
$$ \sum_{y} |y| \, p_Y(y) = \sum_{y} \sum_{x : g(x) = y} |g(x)| \, p_X(x) = \sum_{x \in S} |g(x)| \, p_X(x) . $$
Bu, koşulu ispatlar. Toplamlar sonlu olduğunda, $g(x) > 0$ olan terimleri ve $g(x) < 0$ olan terimleri aynı biçimde gruplayın ve çıkarın.

Madde 2. Genel ispat N6'dadır. Burada şu durumu ispatlıyoruz: $g$, $X$'in değerlerini içeren bir $J$ açık aralığında türevlenebilir olsun; $g' > 0$ olsun ve $g'$ sürekli olsun. O zaman $g$ kesin artandır ve @thm:density-transform teoremine göre $Y = g(X)$ değişkeninin $g(J)$ üzerindeki yoğunluğu $f_Y(y) = f_X(h(y)) \, h'(y)$ olur; burada $h$, $g$'nin tersidir. $y = g(x)$, $x = h(y)$ değişken değiştirmesi şunu verir:
$$ \int_{g(J)} |y| \, f_Y(y) \, dy = \int_{g(J)} |y| \, f_X(h(y)) \, h'(y) \, dy = \int_J |g(x)| \, f_X(x) \, dx , $$
ve mutlak değerler olmadan da aynısı geçerlidir.
:::

::: lean thm:lotus
:::

::: example ex:exp-lotus-examples (Fonksiyonların beklenen değerleri)
1. $[0, 1]$ üzerinde düzgün $X$ için: $\mathbb{E}[X^2] = \int_0^1 x^2 \, dx = \frac13$ olur ve $\mathbb{E}[X^2]$, $\mathbb{E}[X]^2 = \frac14$'e eşit değildir.
2. Hızı $\lambda$ olan üstel $X$ ve $t < \lambda$ için: $\mathbb{E}[e^{tX}] = \int_0^\infty e^{tx} \lambda e^{-\lambda x} \, dx = \frac{\lambda}{\lambda - t}$. $t \ge \lambda$ için integral ıraksar ve $e^{tX}$ integrallenebilir değildir.
3. Hilesiz bir madenî parayla ilk turanın geldiği atış $N$ için: $\mathbb{E}[2^{-N}] = \sum_n 2^{-n} 2^{-n} = \frac13$.
:::

Örnek olmayan bir durum: beklenen değer çarpımsal değildir. $X$, her biri $\frac12$ olasılıkla $1$ ya da $-1$ olsun ve $Y = X$ olsun. O zaman $\mathbb{E}[X] \, \mathbb{E}[Y] = 0$ olur, ama $XY = X^2 = 1$ olduğu için $\mathbb{E}[XY] = 1$ bulunur. Bölüm 7, bağımsız değişkenler için $\mathbb{E}[XY] = \mathbb{E}[X] \, \mathbb{E}[Y]$ eşitliğinin geçerli olduğunu gösterir.

::: pitfall pit:exp-g-of-mean (g(X)'in ortalaması, ortalamanın g'si değildir)
Genel olarak $\mathbb{E}[g(X)] \ne g(\mathbb{E}[X])$ olur. Düzgün dağılım $\mathbb{E}[X^2] = \frac13$ ve $\mathbb{E}[X]^2 = \frac14$ verir. Yolun yarısını 30 km/sa, yarısını 90 km/sa hızla giden bir arabanın ortalama hızı 60 km/sa değildir. Süre, $1/v$'nin ortalamasıdır; $v$'nin ortalamasının tersi değildir. $g(x) = ax + b$ için eşitlik, doğrusallıktan dolayı geçerlidir. Dışbükey bir $g$ için @sec:exp-jensen hangi tarafın daha büyük olduğunu söyler.
:::

::: check chk:exp-linearity
1. İki hilesiz zarın toplamının ortalamasını iki yolla bulun: 36 sonuçtan ve doğrusallıkla.
2. On hilesiz zar atılıyor. Gelen altıların beklenen sayısını bulun.
3. $X$, $\{1, 2, 3\}$ üzerinde düzgün olsun. $\mathbb{E}[1/X]$ değerini bulun ve $1/\mathbb{E}[X]$ ile karşılaştırın.
:::
