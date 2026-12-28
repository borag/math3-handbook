---
title: "Sanı"
source: content/T4-elliptic-curves/12-bsd-modularity/03-bsdm-conjecture.md
source_hash: "e1b76da8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@thm:bsdm-continuation gereğince $L(E, s)$ bir tam fonksiyondur. Kısım 12.1, rankı $r$ olan bir eğrinin $s = 1$ noktasında mertebesi $r$ olan bir sıfırı olduğunu düşündürdü. Bu kısım sanıyı ifade eder ve dört eğri üzerinde test eder.

## Analitik rank

::: definition def:bsdm-analytic-rank (Analitik rank)
$E$, $\mathbb{Q}$ üzerinde bir eliptik eğri olsun. $E$ eğrisinin **analitik rank**ı (analytic rank) $r_{\mathrm{an}}$, $L(E, s)$ fonksiyonunun $s = 1$ noktasındaki sıfır olma mertebesidir: $L^{(k)}(E, 1) \ne 0$ olan en küçük $k \ge 0$ sayısı.
:::

$L(E, s)$ sıfır fonksiyonu olmadığından mertebe sonludur: @prop:bsdm-convergence gereğince fonksiyon, gerçek sayılar boyunca $s \to +\infty$ iken $a_1 = 1$'e yakınsar.

Kök numarası $r_{\mathrm{an}}$ sayısının paritesini belirler. @eq:bsdm-functional-equation içinde $s = 1 + u$ alın. Eşitlik $\Lambda(E, 1 + u) = w(E)\,\Lambda(E, 1 - u)$ olur, bu yüzden $\Lambda(E, 1 + u)$, $w(E) = 1$ iken $u$'nun bir çift fonksiyonu, $w(E) = -1$ iken bir tek fonksiyonudur. O zaman $u = 0$'daki Taylor serisinde yalnızca çift ya da yalnızca tek kuvvetler vardır. $(\sqrt{N}/2\pi)^s\Gamma(s)$ çarpanı $s = 1$ noktasında holomorftur ve sıfırdan farklıdır, bu yüzden $\Lambda$ ve $L$'nin oradaki sıfır olma mertebesi aynıdır. Buradan şu çıkar:
$$ w(E) = (-1)^{r_{\mathrm{an}}} . $$ {#eq:bsdm-parity}
Özellikle $w(E) = -1$ olduğunda $L(E, 1) = 0$ olur. 37a ve 5077a için kök numarası $-1$'dir, bu yüzden hiçbir hesap yapmadan $L(E, 1) = 0$ olur.

## Sanının ifadesi

Birch ve Swinnerton-Dyer sanıyı, $L(E, s)$ fonksiyonunun devamının bilindiği karmaşık çarpımlı eğriler için ifade etti [@birch1965]. Bugün $\mathbb{Q}$ üzerindeki her eğri için ifade edilir. İki parçası **Birch ve Swinnerton-Dyer sanısı**nı (Birch and Swinnerton-Dyer conjecture) oluşturur.

::: remark rem:bsdm-weak (Zayıf biçim)
$\mathbb{Q}$ üzerindeki her $E$ eliptik eğrisi için $E(\mathbb{Q})$ grubunun rankı $r_{\mathrm{an}}$ analitik rankına eşittir.
:::

Güçlü biçim dört niceliğe daha ihtiyaç duyar. $\Omega_E$ gerçek periyodu, minimal bir denklem için $|\omega|$'nın $E(\mathbb{R})$ üzerindeki integralidir (@def:ctor-real-period). $R_E$ regülatörü, burulma alt grubu modülünde $E(\mathbb{Q})$ grubunun $P_1, \dots, P_r$ üreteçleri için $(\tfrac12\langle P_i, P_j \rangle)$ matrisinin determinantıdır (Bölüm 4) ve $r = 0$ iken $R_E = 1$'dir. $c_p$ Tamagawa sayısı $[E(\mathbb{Q}_p) : E_0(\mathbb{Q}_p)]$ indeksidir; burada $E_0(\mathbb{Q}_p)$, tekil olmayan noktalara indirgenen noktaların alt grubudur [@silverman2009, Bölüm VII]. İyi asallarda 1'dir. Sonuncusu, 2-burulmasını Bölüm 5'in 2-örtülerden kurduğu Ш$(E)$ Tate-Shafarevich grubudur. T16 grubun tamamını Galois kohomolojisiyle tanımlar. Sonlu olduğu genel olarak bilinmemektedir, bu yüzden güçlü biçim bunu varsayar.

::: remark rem:bsdm-strong (Güçlü biçim)
$E$, $\mathbb{Q}$ üzerinde rankı $r$ olan bir eliptik eğri olsun. O zaman Ш$(E)$ sonludur ve mertebesi $m$ olmak üzere
$$ \frac{L^{(r)}(E, 1)}{r!} = \frac{m \cdot \Omega_E \cdot R_E \cdot \prod_{p \mid N} c_p}{(\#E(\mathbb{Q})_{\mathrm{tors}})^2} . $$ {#eq:bsdm-strong}
:::

İki biçim de teorem olmadığı için açıklama olarak verilmiştir. Kısım 12.6 ispatlanmış olanları listeler. Kısım 12.1'deki dört eğri için her Tamagawa sayısı 1'dir [@cremona1997]. O zaman @eq:bsdm-strong, $L^{(r)}(E, 1)/r! = m\,\Omega_E R_E/(\#E(\mathbb{Q})_{\mathrm{tors}})^2$ olacağını öngörür ve hesaplanan değerler $m$'yi verir.

## Baş katsayının hesabı

Euler çarpımı $s = 1$ noktasında işe yaramaz, ama @eq:bsdm-lambda-integral integrali hızlı seriler verir. $s = 1$ noktasında $(\sqrt{N}/2\pi)^s\Gamma(s)$ çarpanı $A = \sqrt{N}/2\pi$ olur ve
$$ A\,L(E, 1) = \Lambda(E, 1) = (1 + w)\int_1^\infty g(t)\,dt = (1 + w)\sum_{n \ge 1} a_n \frac{e^{-2\pi n/\sqrt{N}}}{2\pi n/\sqrt{N}} . $$
$A$'ya bölünürse
$$ L(E, 1) = (1 + w)\sum_{n \ge 1} \frac{a_n}{n}e^{-2\pi n/\sqrt{N}} . $$ {#eq:bsdm-l-one}
$N = 11$ için $e^{-2\pi n/\sqrt{N}}$ çarpanı her adımda $e^{-1.89}$ katına iner ve 25 terim yirmi basamak verir.

$w = -1$ olduğunda bunun yerine @eq:bsdm-lambda-integral eşitliğinin türevini alırız. $s = 1$ noktasındaki türevi $2\int_1^\infty g(t)\log t\,dt$'dir. $L(E, 1) = 0$ olduğundan çarpım kuralı $\Lambda'(E, 1) = A\,L'(E, 1)$ verir. $\log 1 = 0$ sınır terimini yok ettiğinden, $E_1$ aşağıdaki gibi olmak üzere, kısmi integrasyon $\int_1^\infty e^{-xt}\log t\,dt = E_1(x)/x$ verir. Demek ki
$$ L'(E, 1) = 2\sum_{n \ge 1} \frac{a_n}{n}E_1\Bigl(\frac{2\pi n}{\sqrt{N}}\Bigr) , \qquad E_1(x) = \int_1^\infty \frac{e^{-xt}}{t}\,dt . $$ {#eq:bsdm-l-prime}
Aynı adımlar her $r$ için işler. $w = (-1)^r$ ve $k < r$ için $L^{(k)}(E, 1) = 0$ olsun. O zaman $\Lambda^{(r)}(E, 1) = A\,L^{(r)}(E, 1)$ olur, çünkü Leibniz kuralının öteki her terimi $L$'nin daha düşük mertebeden bir türevini içerir. @eq:bsdm-lambda-integral eşitliğinin $r$ kez türevini almak $2\int_1^\infty g(t)(\log t)^r\,dt$ verir. Bir kısmi integrasyon $(\log t)^r$'yi $r(\log t)^{r - 1}/(xt)$'ye çevirir, bu yüzden
$$ \frac{L^{(r)}(E, 1)}{r!} = 2\sum_{n \ge 1}\frac{a_n}{n}G_r\Bigl(\frac{2\pi n}{\sqrt{N}}\Bigr) , \qquad G_r(x) = \frac{1}{(r - 1)!}\int_1^\infty e^{-xt}(\log t)^{r - 1}\frac{dt}{t} . $$ {#eq:bsdm-leading}
$r = 1$ için bu, @eq:bsdm-l-prime eşitliğidir ve $G_0(x) = e^{-x}$ ile @eq:bsdm-l-one eşitliğini de kapsar.

::: algorithm alg:bsdm-l-value (s = 1 noktasındaki baş katsayı)
Girdi: minimal bir Weierstrass denklemi; kondüktörü $N$; $w = (-1)^r$ olan bir $r \ge 0$ mertebesi.
1. $M \gets \lfloor 45\sqrt{N}/2\pi \rfloor + 1$, böylece $e^{-2\pi M/\sqrt{N}} < e^{-45}$ olur
2. $a_1, \dots, a_M$ sayılarını, @alg:bsdm-ap ile bulunan $a_p$'lerden ve @prop:bsdm-local-factor ile hesaplayın
3. $S \gets 0$
4. $a_n \ne 0$ olan $n = 1, \dots, M$ için:
5. | $x \gets 2\pi n/\sqrt{N}$
6. | $S \gets S + (a_n/n)\,G_r(x)$, burada $G_r(x)$, $t = e^u$ değişken değişikliğinden sonra Simpson kuralıyla bulunur
7. $2S$ döndürün; $L$'nin sıfır olma mertebesi en az $r$ ise bu, $L^{(r)}(E, 1)/r!$'dir
:::

$t = e^u$ değişken değişikliği, hızla sönen pürüzsüz bir integrandla $G_r(x) = \frac{1}{(r - 1)!}\int_0^\infty e^{-xe^u}u^{r - 1}\,du$ verir. `Leading` fonksiyonu algoritmayı uygular.

```go file=examples/T4/lseries/lvalue.go region=lvalue
// Leading returns 2 * sum of (a_n/n) G_r(2 pi n/sqrt N) over n >= 1, where
// G_0(x) = exp(-x) and G_r(x) is the integral of exp(-xt) (log t)^(r-1)/t
// over [1, infinity), divided by (r - 1)!. When the root number is
// (-1)^r and L(E, s) vanishes to order at least r at s = 1, this is
// L^(r)(E, 1)/r!. For r = 0 it is L(E, 1), and for r = 1 it is L'(E, 1).
func Leading(c ecfp.Curve, N int64, r int) float64 {
    M := terms(N)
    a := Coefficients(c, M)
    fact := 1.0
    for i := 2; i < r; i++ {
        fact *= float64(i)
    }
    s := 0.0
    for n := 1; n <= M; n++ {
        if a[n] == 0 {
            continue
        }
        x := 2 * math.Pi * float64(n) / math.Sqrt(float64(N))
        g := math.Exp(-x)
        if r > 0 {
            g = tail(x, -1, r-1) / fact
        }
        s += float64(a[n]) / float64(n) * g
    }
    return 2 * s
}
```

Algoritma, daha düşük mertebeden türevlerin sıfır olduğunu ispatlayamaz. @eq:bsdm-parity gereğince $r$ sıfır olma mertebesi $(-1)^r = w$ eşitliğini sağlar. $w = 1$ olan 389a için $L(E, 1) = 0$, modüler sembollerle yapılan kesin bir hesaptan çıkar [@cremona1997, Bölüm 2] ve sonra parite gereğince $L'(E, 1) = 0$ olur. $w = -1$ olan 5077a için parite $L(E, 1) = 0$ verir. $L'(E, 1) = 0$ olduğunu Buhler, Gross ve Zagier, Kısım 12.6'daki teoremle ispatladı ve sonra parite gereğince $L''(E, 1) = 0$ olur; sayısal olarak ise yalnızca $10^{-15}$'ten küçük bir değer görürüz.

## Kondüktörü 37 olan eğri üzerinde kontrol

::: proposition prop:bsdm-37-check (37a için güçlü biçim, sayısal olarak)
$E$, $y^2 + y = x^3 - x$ eğrisi ve $P = (0, 0)$ olsun. O zaman $L(E, 1) = 0$ olur ve on ondalık basamağa kadar
$$ L'(E, 1) = 0.3059997738 = \Omega_E \cdot \hat{h}(P) , $$
burada $\Omega_E = 5.9869172925$ ve $\hat{h}(P) = 0.0511114082$'dir. $E(\mathbb{Q})$ grubunu $P$ üretiyorsa, güçlü biçim $E$ için, bu duyarlıkta, $m = 1$ ile doğrudur.
:::

::: proof
Kök numarası $w = -1$'dir, bu yüzden @eq:bsdm-parity gereğince $L(E, 1) = 0$ olur. @eq:bsdm-l-prime eşitliğini $N = 37$ ve 1. adımdaki 44 terimle uygulayın. $n$'nin bölenleri $d$ ve $n/d$ olarak eşleşir, bu yüzden $d(n) \le 2\sqrt{n}$ ve $|a_n| \le d(n)\sqrt{n} \le 2n$ olur. O zaman atılan her terim, $x = 2\pi n/\sqrt{37} > 45$ olmak üzere, en çok $4E_1(x) \le 4e^{-x}/x$ olur. Atılan terimler, büyüklüğü $10^{-20}$'den küçük olan geometrik bir kuyruk oluşturur. Program, onuncu basamağın çok altındaki yuvarlama hatalarıyla, $L'(E, 1) = 0.3059997738$ verir.

Gerçek periyot Bölüm 8'deki değerdir. Bölüm 4, $\hat{h}(P) = 0.0511114082$ buldu ve $r = 1$ için regülatör $1 \times 1$ boyutlu bir determinanttır: $\tfrac12\langle P, P \rangle = \hat{h}(P)$. Çarpım $5.9869172925 \times 0.0511114082 = 0.3059997738$ olur. $E(\mathbb{Q})$ grubunun burulması aşikârdır ve $c_{37} = 1$'dir [@cremona1997]. Demek ki @eq:bsdm-strong, $m = 1$ ile sağlanır.
:::

Önerme bir hesaptır, bir ispat değildir. Kısım 12.6'daki teoremler 37a'nın rankının 1 ve Ш$(E)$ grubunun sonlu olduğunu ispatlar, ama mertebesini vermez.

## Dört eğri

Program aşağıdaki sayıları verir; burada $r$ Kısım 12.1'deki rank, $L^* = L^{(r)}(E, 1)/r!$ ve $T = \#E(\mathbb{Q})_{\mathrm{tors}}$'tur.

| Eğri | $r$ | $w$ | $L^*$ | $\Omega_E$ | $R_E$ | $T$ | $\Omega_E R_E/T^2$ |
|-----|---|---|----------|----------|----------|---|----------|
| 11a3 | 0 | $+1$ | 0.2538418609 | 6.3460465214 | 1 | 5 | 0.2538418609 |
| 37a | 1 | $-1$ | 0.3059997738 | 5.9869172925 | 0.0511114082 | 1 | 0.3059997738 |
| 389a | 2 | $+1$ | 0.7593165003 | 4.9804251217 | 0.1524601779 | 1 | 0.7593165003 |
| 5077a | 3 | $-1$ | 1.7318499001 | 4.1516879831 | 0.4171435588 | 1 | 1.7318499001 |

Regülatörler, $\langle P, Q \rangle = \hat{h}(P + Q) - \hat{h}(P) - \hat{h}(Q)$ ile Kısım 12.1'deki üreteçlerden gelir. 0 değildirler. Her satırda $L^*$ sütunu ile son sütun on basamağa kadar uyuşur, bu yüzden @eq:bsdm-strong $m = 1$ öngörür.

@fig:bsdm-l-graph, @eq:bsdm-lambda-integral integralini hesaplayan `Value` fonksiyonuyla $L(E, s)$'yi $s = 1$ yakınında çizer.

::: figure fig:bsdm-l-graph {fig=t4-bsdm-l-graph width=0.85}
Rankları 0, 1, 2 ve 3 olan 11a3, 37a, 389a ve 5077a eğrileri için, $0.7$ ile $1.5$ arasındaki gerçek $s$ değerlerinde $L(E, s)$ değerleri. Her grafiğin $s = 1$ noktasında, mertebesi ranka eşit olan bir sıfırı vardır. Grafik 1 ve 3 rankları için ekseni keser, 2 rankı için eksene değer, 0 rankı için eksenin üstünde kalır.
:::

::: check chk:bsdm-conjecture
1. Bir eğri için $w(E) = 1$ ve $L(E, 1) \ne 0$ olsun. Zayıf biçim rankı için ne öngörür?
2. 11a3 için $\Omega_E/25$ sayısını hesaplayın ve $L(E, 1)$ ile karşılaştırın.
3. $N$ küçükken @eq:bsdm-l-one içinde $n = 1$ terimi neden baskındır?
:::
