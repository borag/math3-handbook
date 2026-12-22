---
title: Plateau problemi
source: content/G3-curves-and-surfaces/11-minimal-surfaces/06-msf-plateau.md
source_hash: "a414f509"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sabunlu suya daldırılan bir tel çerçeve, üzerinde bir zarla çıkar ve bu zar bir minimal yüzeydir. Bu kısımda her kapalı eğrinin böyle bir yüzeyi sınırladığını söyleyen Douglas ve Radó teoremini ifade ediyoruz, iki halka arasındaki zarı inceliyoruz, Bernstein teoremini ifade ediyoruz ve minimal grafikleri gevşetmeyle hesaplıyoruz.

## Sabun zarları

Bir sabun zarının yüzey gerilimi, zarın içinde birim uzunluk başına düşen ve her yönde aynı olan bir kuvvettir. Zarın enerjisi bu gerilimle alanının çarpımıdır. Dengede alan, çerçeveyi sabit tutan her küçük deformasyon için kritiktir, bu yüzden zar @cor:msf-critical gereğince minimaldir. Açık bir zarın iki yanındaki basınç aynıdır. Bir sabun baloncuğunun içindeki basınç daha yüksektir ve baloncuğun ortalama eğriliği sabittir, ama $0$ değildir.

Plateau bu türden birçok deney yaptı ve 1873'te yayımladı [@plateau1873]. Onun adını taşıyan soru daha eskidir; Lagrange bu soruyu grafikler için sormuştu.

::: definition def:msf-plateau-problem (Plateau problemi)
$\mathbb{R}^3$ içinde verilen basit bir kapalı $\Gamma$ eğrisi için sınırı $\Gamma$ olan ve disk tipinde bir minimal yüzey arayan probleme **Plateau problemi** (Plateau's problem) denir.
:::

::: lean def:msf-plateau-problem
:::

Bir düzlemdeki eğri için cevap, eğrinin içinde kalan düzlem bölgesidir. Uzay eğrileri için genel bir formül bilinmiyor. Douglas ve Radó problemi 1930 ve 1931'de şu biçimde çözdü [@douglas1931; @rado1930].

::: theorem thm:msf-douglas-rado (Douglas ve Radó)
$\Gamma$, $\mathbb{R}^3$ içinde sonlu uzunlukta basit bir kapalı eğri olsun. Kapalı birim diskten $\mathbb{R}^3$'e giden ve birim çemberi $\Gamma$ üzerine birebir gönderen sürekli bir $\mathbf{x}$ dönüşümü vardır. Koordinatları açık diskte harmoniktir ve orada $E = G$ ve $F = 0$ olur. Diskten giden ve sınırı $\Gamma$ olan bu türden bütün dönüşümler arasında en küçük alan bu dönüşümündür.
:::

Dönüşüm, açık diskin $E = G = 0$ olan yalıtılmış noktalarında regüler olmayabilir. @eq:msf-laplace gereğince bu noktalar dışında bir minimal yüzeydir. Sonraki çalışmalar, en küçük alanlı bir çözümün diskin içinde böyle noktalar taşımadığını gösterdi. Douglas'ın ispatı alan yerine $\frac12 \iint (\lVert \mathbf{x}_u \rVert^2 + \lVert \mathbf{x}_v \rVert^2) \, du \, dv$ enerjisini minimize eder ve @exr:msf-douglas-source alıştırması bunun nedenini açıklar.

## İki halka

Yarıçapı $1$ olan iki çember, ortak eksenleri $z$ ekseni olacak biçimde $z = -c$ ve $z = c$ düzlemlerinde bulunsun. $r = a\cosh(z/a)$ zincir eğrisinin dönel yüzeyi, $a\cosh(c/a) = 1$ olduğunda her iki çemberi de içerir. $t = c/a$ ile bu şu olur:
$$ \frac{t}{\cosh t} = c . $$ {#eq:msf-rings}
$t/\cosh t$ fonksiyonu $0$'dan, $t\tanh t = 1$ denkleminin $t^* \approx 1.1997$ kökündeki en büyük değerine kadar artar, sonra $0$'a doğru azalır. En büyük değeri $c^* = t^*/\cosh t^* \approx 0.6627$'dir. Yani $c < c^*$ için halkalardan geçen iki katenoit, $c = c^*$ için bir tane, $c > c^*$ için hiç yoktur (@exr:msf-critical-distance). O zaman @thm:msf-catenoid gereğince halkaları birleştiren bir dönel minimal yüzey yoktur.

::: algorithm alg:msf-catenoid (İki halkadan geçen katenoitler)
Girdi: yarıçapı $1$ olan iki halkanın yarı uzaklığı $c > 0$.

1. $t\tanh t = 1$ denkleminin $[0.5, 2]$ içindeki $t^*$ kökünü ikiye bölme yöntemiyle bulun ve $c^* = t^*/\cosh t^*$ alın.
2. $c > c^*$ ise halkaları birleştiren bir katenoit olmadığını bildirin.
3. Değilse @eq:msf-rings denkleminin $t_1 \le t^* \le t_2$ köklerini $[0, t^*]$ ve $[t^*, 50]$ aralıklarında ikiye bölme yöntemiyle bulun ve $a_1 = c/t_1$ ile $a_2 = c/t_2$ değerlerini döndürün.
:::

::: lean alg:msf-catenoid
:::

```go file=examples/G3/minimal/minimal.go region=catenoid
// Critical returns the root t* of t tanh t = 1 and the largest half distance c* = t*/cosh t* of two rings of
// radius 1 that a catenoid can join, by bisection.
func Critical() (t, c float64) {
    lo, hi := 0.5, 2.0
    for k := 0; k < 100; k++ {
        m := (lo + hi) / 2
        if m*math.Tanh(m) < 1 {
            lo = m
        } else {
            hi = m
        }
    }
    t = (lo + hi) / 2
    return t, t / math.Cosh(t)
}

// Catenoids returns the parameters a1 > a2 of the two catenoids r = a cosh(z/a) through the rings r = 1 at
// z = -c and z = c. It solves t/cosh t = c for t = c/a on each side of t*, by bisection. The result ok is
// false when c > c*, and then no catenoid joins the rings.
func Catenoids(c float64) (a1, a2 float64, ok bool) {
    ts, cs := Critical()
    if c <= 0 || c > cs {
        return 0, 0, false
    }
    root := func(lo, hi float64, up bool) float64 {
        for k := 0; k < 200; k++ {
            m := (lo + hi) / 2
            if (m/math.Cosh(m) < c) == up {
                lo = m
            } else {
                hi = m
            }
        }
        return (lo + hi) / 2
    }
    t1 := root(0, ts, true)
    t2 := root(ts, 50, false)
    return c / t1, c / t2, true
}

// CatenoidArea returns the area pi a (2c + a sinh(2c/a)) of the catenoid r = a cosh(z/a) for -c <= z <= c.
func CatenoidArea(a, c float64) float64 {
    return math.Pi * a * (2*c + a*math.Sinh(2*c/a))
}
```

Testler $t^* = 1.199679$ ve $c^* = 0.662743$ değerlerini bulur. $c = 0.5$ için $a_1 = 0.848338$ ve $a_2 = 0.235095$ bulurlar ve merkezî farklar her iki katenoitte de $\lvert H \rvert < 10^{-5}$ verir. Halkalar arasındaki parçanın alanı $\pi a(2c + a\sinh(2c/a))$'dır, çünkü @eq:msf-revolution haritasında $\sqrt{EG - F^2} = a\cosh^2(z/a)$ olur. $c = 0.5$ için geniş katenoidin alanı $5.9918$, dar olanın alanı $6.8457$'dir.

İki katenoit de minimaldir, ama yalnızca geniş olan bir sabun zarı olabilir. Zar, her halkada bir tane olmak üzere alanı $2\pi$ olan iki düz disk de olabilir. Üç alan @fig:msf-catenoid-break içindeki resimde görülür. $c$, $c_G \approx 0.5277$'nin altındayken geniş katenoidin alanı disklerinkinden azdır. $c_G$ ile $c^*$ arasında geniş katenoit kritik ve kararlıdır, ama iki diskin alanı daha azdır. Halkalar $c^*$'ı aşacak kadar açıldığında zar belinde incelir ve kopar, geriye iki disk kalır.

::: figure fig:msf-catenoid-break {fig=g3-msf-catenoid-break width=0.7}
Geniş katenoidin, dar katenoidin ve iki diskin alanları, halkaların yarı uzaklığı $c$'ye göre. Geniş katenoit $c < c_G \approx 0.5277$ için en küçük alana sahiptir. İki katenoit $c^* \approx 0.6627$'de birleşir ve bunun ötesinde yalnızca diskler kalır.
:::

## Bernstein teoremi

Bütün düzlemdeki harmonik fonksiyonlar, $x^2 - y^2$ ya da $e^x\cos y$ gibi, birçok biçimde büyüyebilir. Minimal yüzey denkleminin bütün düzlemdeki çözümleri ise böyle büyüyemez.

::: theorem thm:msf-bernstein (Bernstein teoremi)
$h$, grafiği minimal olan ve bütün $\mathbb{R}^2$ üzerinde tanımlı pürüzsüz bir fonksiyon olsun. O zaman $h$ afindir ve grafik bir düzlemdir.
:::

Bernstein bunu 1915'te ispatladı [@bernstein1915]. **Bernstein teoremi** (Bernstein's theorem) bütün düzlemi gerektirir. Scherk yüzeyi, $(-\pi/2, \pi/2)^2$ üzerinde bir düzlem olmayan bir minimal grafiktir. Aynı soru daha yüksek boyutlarda, bütün $\mathbb{R}^n$ üzerindeki bir minimal grafiğin bir hiperdüzlem olup olmadığını sorar. Cevap $n \le 7$ için evettir ve Bombieri, De Giorgi ve Giusti 1969'da $n \ge 8$ için hayır olduğunu gösterdi [@bombieri1969].

Gömülü olan ve toplam eğriliği sonlu olan tam minimal yüzeyler için düzlem ve katenoit iki yüzyıl boyunca bilinen tek örnekti. Costa 1984'te üç uçlu, cinsi bir olan yeni bir örnek buldu [@costa1984] ve Hoffman ile Meeks onun kendisiyle kesişmediğini ispatladı [@hoffman1985]. O zamandan beri böyle birçok yüzey bulundu ve @exr:msf-costa-source alıştırması Costa yüzeyinin toplam eğriliğini hesaplar.

## Gevşetmeyle minimal grafikler

Çerçevesi bir karenin sınırı üzerinde bir grafik olan durumda, zarı, verilen sınır değerleriyle @eq:msf-minimal-equation denklemini çözen bir $z = h(x, y)$ grafiği olarak arayabiliriz. $d$ adımlı bir ızgarada merkezî farklar $h_x$, $h_y$, $h_{xx}$, $h_{yy}$ ve $h_{xy}$ yerine geçer. Elde edilen denklemi $(i, j)$ ızgara noktasında, diğer değerler sabit tutularak $h_{ij}$ için çözün. $p$, $q$ ve $d^2 h_{xy}$ komşulardan alınırsa ve $A = 1 + q^2$, $C = 1 + p^2$ ise şu bulunur:
$$ h_{ij} = \frac{A(h_{i+1,j} + h_{i-1,j}) + C(h_{i,j+1} + h_{i,j-1}) - 2pq \, d^2 h_{xy}}{2(A + C)} . $$ {#eq:msf-relax}
$p = q = 0$ için bu, dört komşunun ortalamasıdır; Laplace operatörü için @prop:hder-five-point önermesindeki beş nokta formülüdür.

::: algorithm alg:msf-relax (Gevşetmeyle bir minimal grafik)
Girdi: $d$ adımlı $(n + 1) \times (n + 1)$ noktalık bir ızgaranın sınırındaki $h$ değerleri, içeride bir ilk tahmin ve tarama sayısı.

1. Her taramada iç noktaları sırayla dolaşın ve $h_{ij}$ değerini komşuların güncel değerleriyle @eq:msf-relax denkleminin sağ tarafı ile değiştirin.
2. Taramada bir değerin en büyük değişimini kaydedin.
3. Izgarayı ve değişimlerin listesini döndürün.
:::

::: lean alg:msf-relax
:::

```go file=examples/G3/minimal/minimal.go region=relax
// Relax solves the minimal surface equation (1 + h_y^2) h_xx - 2 h_x h_y h_xy + (1 + h_x^2) h_yy = 0 on the
// grid of (n+1) x (n+1) points (x0 + i d, y0 + j d) of a square of side n d. The grid h holds the boundary
// values on its edges and a first guess inside. Each sweep visits the inner points in order and sets h[i][j]
// to the value that solves the equation of central differences at that point, with h_x, h_y and h_xy taken
// from the neighbours. Relax runs the given number of sweeps and returns, after each sweep, the largest
// change of a value in that sweep.
func Relax(h [][]float64, d float64, sweeps int) []float64 {
    n := len(h) - 1
    changes := make([]float64, 0, sweeps)
    for s := 0; s < sweeps; s++ {
        worst := 0.0
        for i := 1; i < n; i++ {
            for j := 1; j < n; j++ {
                p := (h[i+1][j] - h[i-1][j]) / (2 * d)
                q := (h[i][j+1] - h[i][j-1]) / (2 * d)
                pq := (h[i+1][j+1] - h[i+1][j-1] - h[i-1][j+1] + h[i-1][j-1]) / 4
                a, c := 1+q*q, 1+p*p
                next := (a*(h[i+1][j]+h[i-1][j]) + c*(h[i][j+1]+h[i][j-1]) - 2*p*q*pq) / (2 * (a + c))
                worst = math.Max(worst, math.Abs(next-h[i][j]))
                h[i][j] = next
            }
        }
        changes = append(changes, worst)
    }
    return changes
}
```

Testler, $[-1.2, 1.2]^2$ karesinde Scherk yüzeyinin sınır değerlerini alır ve içeride $0$'dan başlar. $n = 16$ ile @eq:msf-scherk eşitliğine göre en büyük hata $1.20 \cdot 10^{-3}$, $n = 32$ ile $3.03 \cdot 10^{-4}$'tür. $3.94$ oranı, $d^2$ mertebesinde bir hata gösterir. Tarama sayısı $n$ ile artar: en büyük değişim, $n = 16$ için $647$ taramadan sonra, $n = 32$ için $1968$ taramadan sonra $10^{-10}$'un altına düşer. @fig:msf-relaxation içindeki resim hatanın nasıl azaldığını gösterir.

::: figure fig:msf-relaxation {fig=g3-msf-relaxation width=0.7}
$[-1.2, 1.2]^2$ karesinde $n = 8$, $16$ ve $32$ için, Scherk yüzeyi karşısındaki en büyük hata (sürekli çizgi) ve bir taramadaki en büyük değişim (kesikli çizgi), tarama sayısına göre. Hata, $d^2$ mertebesindeki fark hatasında durur; değişim ise azalmaya devam eder.
:::

::: check chk:msf-plateau
1. Plateau problemi bir düzlemdeki çember için ne verir? Paralel düzlemlerdeki iki çember için cevap disk tipinde midir?
2. $c = 0.6$ için hangisinin alanı daha küçüktür: geniş katenoidin mi, iki diskin mi?
3. $h$ noktanın yakınında sabit olduğunda @eq:msf-relax neden dört komşunun ortalamasına indirgenir?
:::
