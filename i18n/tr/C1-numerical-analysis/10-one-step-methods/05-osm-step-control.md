---
title: Hata kestirimi ve adım uzunluğu kontrolü
source: content/C1-numerical-analysis/10-one-step-methods/05-osm-step-control.md
source_hash: "90c7b8e4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Çözümün hızı değiştiğinde sabit bir adım kötü bir seçimdir. Bir gezegenin yakınındaki uydu hızlı hareket eder ve keskin döner, uzakta ise yavaş sürüklenir. Hızlı kısım için yeterince küçük olan bir adım, yavaş kısımda boşuna iş yapar. İyi bir program adımı ilerledikçe, her adımın hatası kullanıcının verdiği toleransa yakın olacak biçimde seçer. Bunun için yerel hatanın ucuza gelen bir kestirimine gerek vardır.

## İki kestirim

Birinci yol bir adımı yineler. $(t_n, y_n)$ noktasından $h$ uzunluğunda bir adım atın, sonuç $y_h$ olsun. Sonra $h/2$ uzunluğunda iki adım atın, sonuç $w$ olsun. $p$. mertebeden bir yöntemin yerel hatası, $C$ pürüzsüz olmak üzere $C h^{p + 1}$ ise şu yaklaşık eşitlik geçerlidir:
$$ y(t_n + h) - w \approx \frac{w - y_h}{2^{p} - 1} . $$ {#eq:osm-half-steps}
Bu eşitlik @exr:osm-half-steps alıştırmasında türetilir. Kestirim güvenilirdir ama adımı ikinci kez hesaplamayı gerektirir.

İkinci yol, aşamalarını paylaşan iki Runge-Kutta yöntemi kullanır. $c$ ve $A$ değerleri aynı, ağırlık vektörleri $b$ ve $\hat b$, mertebeleri $p$ ve $q = p - 1$ olan iki açık Runge-Kutta yönteminden oluşan çifte **gömülü çift** (embedded pair) denir. İki sonuç
$$ y_{n + 1} = y_n + h \sum_i b_i k_i , \qquad \hat y_{n + 1} = y_n + h \sum_i \hat b_i k_i $$
aynı eğimleri kullanır ve farkları olan $h \sum_i (b_i - \hat b_i) k_i$ için $f$'nin yeniden değerlendirilmesi gerekmez.

::: theorem thm:osm-embedded-estimate (Gömülü bir çiftin hata kestirimi)
$y_{n + 1}$ ve $\hat y_{n + 1}$, her ikisi de $y_n = y(t_n)$ noktasından başlayarak, mertebeleri $p$ ve $q < p$ olan yöntemlerden gelsin. $\hat\tau_{n + 1} = y(t_{n + 1}) - \hat y_{n + 1}$ de $q$. mertebeden yöntemin yerel hatası olsun. O zaman
$$ y_{n + 1} - \hat y_{n + 1} = \hat\tau_{n + 1} + O(h^{p + 1}) . $$
:::

::: proof
Fark $(y(t_{n + 1}) - \hat y_{n + 1}) - (y(t_{n + 1}) - y_{n + 1}) = \hat\tau_{n + 1} - \tau_{n + 1}$ olur ve birinci yöntemin mertebesine göre $\tau_{n + 1} = O(h^{p + 1})$ olur.
:::

Demek ki fark, büyüklüğü $h^{q + 1}$ olan düşük mertebeli sonucun hatasını kestirir. Buna rağmen programlar, hatası daha da küçük olan yüksek mertebeli $y_{n + 1}$ sonucuyla devam eder. Buna [yerel ekstrapolasyon]{.idx} denir. Bu durumda kestirim küçük $h$ için kötümserdir; bu da güvenli yönde bir yanılgıdır.

## Dormand-Prince çifti

J. R. Dormand ve P. J. Prince'in çifti [@dormand1980] 7 aşamalıdır; $b$ için mertebe $p = 5$, $\hat b$ için $q = 4$'tür:
$$ \begin{array}{c|ccccccc} 0 & & & & & & & \\ \frac{1}{5} & \frac{1}{5} & & & & & & \\ \frac{3}{10} & \frac{3}{40} & \frac{9}{40} & & & & & \\ \frac{4}{5} & \frac{44}{45} & -\frac{56}{15} & \frac{32}{9} & & & & \\ \frac{8}{9} & \frac{19372}{6561} & -\frac{25360}{2187} & \frac{64448}{6561} & -\frac{212}{729} & & & \\ 1 & \frac{9017}{3168} & -\frac{355}{33} & \frac{46732}{5247} & \frac{49}{176} & -\frac{5103}{18656} & & \\ 1 & \frac{35}{384} & 0 & \frac{500}{1113} & \frac{125}{192} & -\frac{2187}{6784} & \frac{11}{84} & \\ \hline b & \frac{35}{384} & 0 & \frac{500}{1113} & \frac{125}{192} & -\frac{2187}{6784} & \frac{11}{84} & 0 \\ \hat b & \frac{5179}{57600} & 0 & \frac{7571}{16695} & \frac{393}{640} & -\frac{92097}{339200} & \frac{187}{2100} & \frac{1}{40} \end{array} $$ {#eq:osm-dopri}
$A$'nın son satırı $b$'ye eşittir, bu yüzden son aşama değeri $y_{n + 1}$'in kendisidir ve $k_7 = f(t_{n + 1}, y_{n + 1})$ bir sonraki adımın ilk eğimidir. [ilki sonuncuyla aynı]{.idx} adı verilen bu hile, kabul edilen her adımın maliyetini 6 değerlendirmeye indirir; @prop:osm-butcher-barrier gereğince bu, 5. mertebe için olabilecek en az sayıdır. Dormand ve Prince serbest katsayıları 5. mertebeden yöntemin hata sabitleri küçük olacak biçimde seçtiler, çünkü programın sakladığı sonuç budur.

## Adımı seçmek

$\mathrm{tol}$ tolerans olsun. Program, kestirimin her bileşenini $\mathrm{sc}_i = \mathrm{tol} \, (1 + \max(\lvert y_{n, i} \rvert, \lvert y_{n + 1, i} \rvert))$ ölçeğine böler. Böylece $\mathrm{tol}$, küçük bileşenler için mutlak, büyük bileşenler için bağıl bir tolerans gibi davranır. Sonucu karesel ortalama normuyla ölçer:
$$ \mathrm{err} = \Big( \frac{1}{n} \sum_{i = 1}^{n} \Big( \frac{y_{n + 1, i} - \hat y_{n + 1, i}}{\mathrm{sc}_i} \Big)^{2} \Big)^{1/2} . $$
$\mathrm{err} \le 1$ ise adım kabul edilir, değilse reddedilir ve daha küçük bir adımla yinelenir. Her iki durumda da bir sonraki adım uzunluğu $\mathrm{err} \approx C h^{q + 1}$ modelinden gelir. $C h_{\mathrm{new}}^{q + 1} = 1$ olan $h_{\mathrm{new}}$ adımı $h \, \mathrm{err}^{-1/(q + 1)}$'dir ve program şunu kullanır:
$$ h_{\mathrm{new}} = h \cdot \min\big( 5, \; \max\big( 0.2, \; 0.9 \cdot \mathrm{err}^{-1/(q + 1)} \big) \big) . $$ {#eq:osm-step-formula}
$0.9$ çarpanı toleransın biraz altını hedefler, böylece bir sonraki adım $C$'deki küçük bir değişiklikle reddedilmez. $0.2$ ve $5$ sınırları adımın çok hızlı değişmesini önler, çünkü model yalnızca $h$'nin küçük değişimleri için doğrudur. Reddedilen bir adımdan sonra adım büyümez. Buna **adım uzunluğu kontrolü** (step size control) denir. $q + 1 = 5$ için Go programının özü şöyledir:

```go file=examples/C1/ode/ode.go region=dopri
err := 0.0
for m := 0; m < n; m++ {
    e := 0.0 // the difference of the values of order 5 and order 4
    for j := 0; j < 7; j++ {
        e += h * (dpB5[j] - dpB4[j]) * k[j][m]
    }
    sc := tol * (1 + math.Max(math.Abs(y[m]), math.Abs(z[m])))
    err += (e / sc) * (e / sc)
}
err = math.Sqrt(err / float64(n)) // the estimate divided by the tolerance
hnew := h * math.Min(facmax, math.Max(facmin, fac*math.Pow(1/err, 0.2)))
if err <= 1 { // accept the step
    t, y = t+h, z
    r.T, r.Y = append(r.T, t), append(r.Y, z)
    k[0] = k[6] // the first slope of the next step costs nothing
} else {
    r.Rejected++
    hnew = math.Min(hnew, h) // do not grow after a rejection
}
h = hnew
```

## Arenstorf yörüngesi

Kütlesi ihmal edilebilir bir uzay aracı, Dünya ile Ay'ın düzleminde hareket ediyor. İki cisimle birlikte dönen ve Dünya'nın $(-\mu, 0)$, Ay'ın $(\nu, 0)$ noktasında olduğu koordinatlarda ($\nu = 1 - \mu$) aracın konumu şu denklemleri sağlar:
$$ \begin{aligned} y_1'' &= y_1 + 2 y_2' - \nu \frac{y_1 + \mu}{D_1} - \mu \frac{y_1 - \nu}{D_2} , & D_1 &= ((y_1 + \mu)^{2} + y_2^{2})^{3/2} , \\ y_2'' &= y_2 - 2 y_1' - \nu \frac{y_2}{D_1} - \mu \frac{y_2}{D_2} , & D_2 &= ((y_1 - \nu)^{2} + y_2^{2})^{3/2} , \end{aligned} $$ {#eq:osm-arenstorf}
burada $\mu = 0.012277471$'dir. R. Arenstorf bu problemin periyodik yörüngelerini buldu. $y(0) = (0.994, 0)$ ve $y'(0) = (0, -2.00158510637908)$ ile yörünge $T = 17.0652165601580$ periyodundan sonra kapanır [@hairer1993, Kısım II.0]. Birinci mertebeden bir sistem olarak $\mathbb{R}^{4}$ içinde yaşar.

@fig:osm-arenstorf içindeki resim, yörüngeyi ve Dormand-Prince çiftinin $\mathrm{tol} = 10^{-6}$ ile attığı adımları gösterir. Program 134 kabul edilen ve 40 reddedilen adım atar; toplamda $f$ 1045 kez değerlendirilir. Adımlar, aracın keskin döndüğü Ay'ın yakınında sıklaşır. 134 adımın 35'i Ay'a uzaklığı 0.1'den az olan noktalarda başlar, ama bu adımlar periyodun yalnızca $\%1.7$'sini kapsar.

::: figure fig:osm-arenstorf {fig=c1-osm-arenstorf width=0.9}
Bir periyot boyunca Arenstorf yörüngesi, Dünya (soldaki nokta) ve Ay (sağdaki nokta) ile birlikte dönen koordinatlarda. Eğri, Dormand-Prince çiftiyle $\mathrm{tol} = 10^{-12}$ için hesaplanmıştır. Noktalar, çiftin $\mathrm{tol} = 10^{-6}$ ile kabul ettiği 135 noktadır: Ay'ın yakınında sık, büyük halkalarda seyrek.
:::

@fig:osm-step-sizes içindeki resim, adım uzunluklarını $t$'ye karşı gösterir. $\mathrm{tol} = 10^{-6}$ ile adım, büyük halkalarda $0.09$ ile $0.3$ arasındadır ve Dünya'nın yakınından her geçişte düşer. Periyodun başında ve sonunda, Ay'ın yakınında yaklaşık $10^{-3}$'e iner. En büyük adım, en küçüğünün 200 katından fazladır. Reddedilmeler adımın hızla küçülmesi gereken yerlerde olur: düşüş noktalarında ve sonda Ay'ın yakınında. $\mathrm{tol} = 10^{-10}$ ile eğri aynı biçimdedir, yaklaşık 6 çarpanı kadar aşağı kaymıştır ve hiç reddedilme yoktur. 6 çarpanı, $\mathrm{err} \approx C h^{5}$ modelinin öngördüğü $10^{4/5} = 6.3$ değerine yakındır.

::: figure fig:osm-step-sizes {fig=c1-osm-step-sizes width=0.8}
Dormand-Prince çiftinin Arenstorf yörüngesinde seçtiği adım uzunlukları, $t$'ye karşı, logaritmik ölçekte, $\mathrm{tol} = 10^{-6}$ (siyah) ve $\mathrm{tol} = 10^{-10}$ (vurgu rengi) ile. Boş noktalar ilk çalıştırmanın reddedilen adımlarını gösterir. Adımlar periyodun iki ucunda, Ay'ın yakınında küçüktür ve Dünya'nın yakınından geçişlerde düşer.
:::

Kontrol karşılığını verir. @fig:osm-work içindeki resim, gezegenin Güneş'in yakınından geçtiği, dış merkezliği $0.8$ olan Kepler probleminde bir periyottan sonraki işi ve hatayı karşılaştırır. Euler yönteminin bir milyon değerlendirmeyle hâlâ $0.15$ hatası vardır. Sabit adımlı RK4, $1.5 \cdot 10^{-6}$ hatası için 16 384 değerlendirme gerektirir. Dormand-Prince çifti $3 \cdot 10^{-6}$ hatasına 883 değerlendirmeyle, yani benzer bir hata için yaklaşık 18 kat daha azıyla ulaşır; $1.5 \cdot 10^{-9}$ hatasına ise 3511 değerlendirmeyle ulaşır.

::: figure fig:osm-work {fig=c1-osm-work width=0.8}
Dış merkezliği $0.8$ olan Kepler probleminde bir periyottan sonraki hata, $f$'nin değerlendirme sayısına karşı, logaritmik ölçeklerde. Euler yöntemi ve RK4 sabit adım kullanır, Dormand-Prince çifti ise $\mathrm{tol} = 10^{-3}, \dots, 10^{-12}$ kullanır. Uyarlamalı çift aynı hata için çok daha az değerlendirme gerektirir.
:::

::: pitfall pit:osm-tolerance
Tolerans, global hatayı değil, her adımın yerel hatasını kontrol eder. Yerel hatalar sonraki adımlara taşınır ve @thm:osm-convergence teoremindeki gibi büyüyebilir. $0 \le t \le 20$ aralığında $y_1' = y_2$, $y_2' = -y_1$ osilatöründe Go programının testleri, $\mathrm{tol}$ değerinin 11 katına varan global hatalar bulur. Bir sonucu kontrol etmek için 10 ya da 100 kat daha küçük bir toleransla yeniden çözün ve karşılaştırın.
:::

::: check chk:osm-step-control
1. RK4'ün iki yarım adımı $w$'yi, bir tam adımı $y_h$'yi verir ve $w - y_h = 3 \cdot 10^{-8}$'dir. $w$'nin hatasını kestirin.
2. Dormand-Prince çiftinin bir adımı $\mathrm{err} = 32$ verir. Kabul edilir mi ve bir sonraki adım uzunluğu nedir?
3. Dormand-Prince çifti, kabul edilen her adım için neden 7 değil 6 değerlendirme gerektirir?
:::
