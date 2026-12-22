---
title: Adımı seçmek
source: content/N4-ordinary-differential-equations/04-dependence/07-dep-step-control.md
source_hash: "7519ab81"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@thm:dep-global-error hatanın adımla nasıl azaldığını söyler, ama $C$ ve $\Lambda$ sabitleri pratikte bilinmez ve sınır çoğu zaman çok büyüktür. Bir program adımı seçmek için başka bir yola ihtiyaç duyar. Her adımın yerel hatasını hesaplanan değerlerden tahmin eder ve çözüm hızlı değiştiğinde adımı küçük, yavaş değiştiğinde uzun tutar. Bu kısım, bir Runge-Kutta yöntemi çiftinden böyle bir çözücü kurar.

## İki adım, bir adıma karşı

İlk fikir, aynı adımın iki hesabını karşılaştırır. Mertebesi $p$ olan bir yöntemin yerel hatası $\boldsymbol{\tau} \approx \mathbf{C} h^{p+1}$ olsun. Burada $\mathbf{C}$ noktaya bağlıdır ama bir adım boyunca çok az değişir. $\mathbf{y}_k$ noktasından atılan $2h$ uzunluğundaki tek bir adım, hatası yaklaşık $\mathbf{C} (2h)^{p+1}$ olan bir $\mathbf{u}$ değeri verir. $h$ uzunluğundaki iki adım, hatası yaklaşık $2\mathbf{C} h^{p+1}$ olan bir $\mathbf{w}$ değeri verir. Bu, iki yerel hatanın toplamıdır. Fark şöyledir:
$$ \mathbf{u} - \mathbf{w} \approx \mathbf{C} h^{p+1} \big( 2^{p+1} - 2 \big) , \qquad \text{yani} \qquad \text{şunun hatası: } \mathbf{w} \approx \frac{\mathbf{u} - \mathbf{w}}{2^p - 1} . $$
İki hesap, bir ek adımın maliyetiyle hata için bir tahmin verir. Tahmin bir sınır değildir. $\mathbf{C} h^{p+1}$ teriminin baskın olduğu varsayımına dayanır ve bu varsayım küçük $h$ ve pürüzsüz bir çözüm için geçerlidir.

## Gömülü çiftler

Daha ucuz bir tahmin, eğimlerini paylaşan iki yöntem kullanır. $\mathbf{s}_1, \dots, \mathbf{s}_s$ eğimleri @sec:dep-one-step kısmındaki gibi olsun ve iki ağırlık satırı $b_i$ ile $\hat b_i$ iki yöntem versin:
$$ \mathbf{z} = \mathbf{y}_k + h \sum_i b_i \mathbf{s}_i \quad (\text{mertebe } p + 1) , \qquad \hat{\mathbf{z}} = \mathbf{y}_k + h \sum_i \hat b_i \mathbf{s}_i \quad (\text{mertebe } p) . $$
$\hat{\mathbf{z}}$ için yerel hata $h^{p+1}$ büyüklüğünde, $\mathbf{z}$ için $h^{p+2}$ büyüklüğündedir. Bu yüzden $\mathbf{z} - \hat{\mathbf{z}}$ farkı $\hat{\mathbf{z}}$ için yerel hatayı tahmin eder ve bu tahmin $\mathbf{f}$ için fazladan hesap gerektirmez. Böyle bir yöntem çiftine gömülü çift denir.

Dormand ve Prince, yedi eğimli, mertebeleri $5$ ve $4$ olan bir çift buldu [@dormand1980]. Son eğimi yeni noktadaki $\mathbf{f}$ değeridir, yani sonraki adımın ilk eğimidir ve bir adım altı hesaba mal olur. Aşağıdaki çözücü, tahmin mertebesi $4$ olan yönteme ait olsa da mertebesi $5$ olan $\mathbf{z}$ değeriyle devam eder. Pratikte bu iyi çalışır ve tahmin bu durumda temkinlidir.

## Çözücü

Çözücü, $10^{-6}$ gibi bir $\mathrm{tol}$ toleransı tutar ve tahmin en çok $\mathrm{tol}$ olduğunda adımı kabul eder. Tahmini karma bir biçimde ölçeriz:
$$ \mathrm{est} = \max_i \frac{|z_i - \hat z_i|}{1 + |y_i|} , $$ {#eq:dep-est}
bu, küçük koordinatlar için mutlak hata, büyük koordinatlar için bağıl hatadır. Bir adım kabul edilirse çözücü ilerler. Edilmezse aynı noktadan daha küçük bir adımla yeniden dener. Her iki durumda da sonraki adımı tahminden seçer. $\mathrm{est} \approx c h^5$ olduğundan, $h (\mathrm{tol}/\mathrm{est})^{1/5}$ adımı $\mathrm{est} = \mathrm{tol}$ verirdi. $0.9$ güvenlik çarpanı ve değişim sınırları adımların aşırı dalgalanmasını önler.

::: definition def:dep-adaptive (Uyarlanır adım uzunluğu)
Bir çözücü, her adımın uzunluğunu o adımın hatasının bir tahmininden, tahmin verilen bir toleransın altında kalacak biçimde seçiyorsa **uyarlanır adım uzunluğu** (adaptive step size) kullanır.
:::

::: algorithm alg:dep-adaptive (Uyarlanır adımlı bir çözücü)
1. girdi: $\mathbf{f}$ alanı, $[t_0, T]$ aralığı, $\mathbf{y}_0$ değeri, $\mathrm{tol}$ toleransı ve bir ilk $h$ adımı
2. $t = t_0$ ve $\mathbf{y} = \mathbf{y}_0$ olsun
3. $t < T$ olduğu sürece:
4. $\quad$ $t + h \ge T$ ise $h = T - t$ olsun
5. $\quad$ $\mathbf{z}$ ve $\hat{\mathbf{z}}$ değerlerini çiftle, $\mathrm{est}$ değerini @eq:dep-est ile hesaplayın
6. $\quad$ $\mathrm{est} \le \mathrm{tol}$ ise $t = t + h$ ve $\mathbf{y} = \mathbf{z}$ olsun ve $(t, \mathbf{y})$ noktasını kaydedin
7. $\quad$ $h = h \cdot \min\big(5, \max\big(0.2, \, 0.9 (\mathrm{tol}/\mathrm{est})^{1/5}\big)\big)$ olsun
8. kaydedilen noktaları döndürün
:::

Çiftin adımı, `rk` paketinde `examples/N4/rk/adaptive.go` dosyasındaki `DP54` fonksiyonudur. Yedi eğimi Dormand ile Prince'in katsayılarından hesaplar, ardından iki ağırlıklı toplamı ve tahmini hesaplar. Anlaşılır olsun diye son eğimi yeniden kullanmaz. `Adaptive` çözücüsü, @alg:dep-adaptive algoritmasının döngüsüdür. Reddedilen adımları da sayar ve tam olarak $T$ noktasında biter.

```go file=examples/N4/rk/adaptive.go region=adaptive
t, y, h := t0, append([]float64(nil), y0...), h0
ts, ys := []float64{t}, [][]float64{y}
rejected := 0
for t < t1 {
    last := t+h >= t1
    if last {
        h = t1 - t
    }
    z, est := DP54(f, t, y, h)
    if est <= tol {
        t, y = t+h, z
        if last {
            t = t1
        }
        ts, ys = append(ts, t), append(ys, y)
    } else {
        rejected++
    }
    fac := 0.9 * math.Pow(est/tol, -0.2)
    h *= math.Min(5, math.Max(0.2, fac))
}
return ts, ys, rejected
```

Çözücü yerel hataları denetler, global hatayı değil. Kullanıcısı bir tolerans ister ve global hatanın benzer büyüklükte olmasını umar. $x' = v$, $v' = -x$ yayı için, $(1, 0)$ noktasından $10\pi$ zamanına kadar beş tur boyunca, ilk adım $0.1$ iken program şu sayıları verir.

| tolerans | adım | reddedilen | $10\pi$ anındaki hata |
| --- | --- | --- | --- |
| $10^{-3}$ | 33 | 0 | $1.2 \cdot 10^{-2}$ |
| $10^{-4}$ | 52 | 9 | $9.7 \cdot 10^{-4}$ |
| $10^{-6}$ | 124 | 0 | $1.0 \cdot 10^{-5}$ |
| $10^{-8}$ | 309 | 0 | $1.0 \cdot 10^{-7}$ |
| $10^{-10}$ | 775 | 1 | $1.0 \cdot 10^{-9}$ |

Global hata her satırda toleransın yaklaşık $10$ katıdır, yani tolerans burada hatayı iyi denetler. Adım sayısı $\mathrm{tol}^{-1/5}$ gibi artar: $10^{-6}$ değerinden $10^{-8}$ değerine geçerken $309/124 \approx 2.5$ çarpanıyla artar ve $100^{1/5} \approx 2.5$ eder. @sec:dep-sensitive kısmındaki gibi hataları büyüten bir çözüm, tolerans ile global hata arasındaki bağı koparır.

## Adımlar nereye gider

Yayda çözüm her yerde aynı ölçüde pürüzsüzdür ve adımlar hemen hemen eşittir. Çözücü, hızlı ve yavaş kısımları olan çözümlerde maliyetini çıkarır. @fig:dep-adaptive içindeki resim, orijindeki bir güneşin alanında hareket eden bir cismi gösterir. Cismin düzlemdeki denklemleri şunlardır:
$$ \mathbf{x}'' = -\frac{\mathbf{x}}{\lVert \mathbf{x} \rVert^3} $$
$(-1.8, 0)$ başlangıcı ve $(0, -\tfrac13)$ hızıyla yörünge, dış merkezliği $0.8$ ve periyodu $2\pi$ olan bir elipstir. Güneşten uzakta cisim yavaş hareket eder, güneşe $0.2$ uzaklıkta ise hızlı döner. $10^{-6}$ toleransıyla çözücü bir periyotta $46$ adım atar. Adımlar, güneşten uzakta $0.49$ ile güneşe yakın $\pi$ anında $0.015$ arasında değişir. Reddedilen $16$ adımın hepsi, her adımın bir öncekinden kısa olması gereken $1.5$ ile $3.1$ zamanları arasında, güneşe yaklaşırken ortaya çıkar. Bir periyottan sonra hata $10^{-4}$ değerinin altındadır. Güneşe yakın dönüş için yeterince kısa eşit adımlar $2\pi/0.015 \approx 420$ adım gerektirirdi.

::: figure fig:dep-adaptive {fig=n4-dep-adaptive width=0.85}
Keskin bir dönüşü olan bir yörüngede uyarlanır bir çözücü. $\mathbf{x}'' = -\mathbf{x}/\lVert \mathbf{x} \rVert^3$ denkleminin $(-1.8, 0)$ noktasından $(0, -\tfrac13)$ hızıyla başlayan yörüngesi, dış merkezliği $0.8$ olan bir elips; $10^{-6}$ toleransıyla çözülmüştür. Noktalar kabul edilen noktalardır ve orijindeki güneşin yakınında sıkışır. Zamana karşı adım uzunlukları logaritmik ölçekte, yaklaşık $0.5$ değerinden $\pi$ anında $0.015$ değerine düşer ve yeniden yükselir.
:::

## Adımlar küçük kaldığında

Küçük adımlar, çözümün hızlı değiştiği anlamına her zaman gelmez. Şu denklemi $[0, 1]$ aralığında düşünün:
$$ y' = -50 \big( y - \cos t \big) , \qquad y(0) = 0 , $$ {#eq:dep-stiff}
Her çözüm yaklaşık $0.1$ zaman içinde $y \approx \cos t$ yavaş eğrisine yaklaşır, sonra yavaş değişen bu eğriyi izler. $10^{-6}$ toleransıyla çözücü hızlı yaklaşma için yaklaşık $0.004$ uzunluğunda adımlarla başlar, sonra $0.025$ değerine kadar adımlar atar. $53$ adıma ihtiyaç duyar.

$10^{-3}$ toleransıyla $[0.5, 1]$ üzerindeki adımların uzun olması gerekirdi, çünkü çözüm orada $\cos t$ değerine yakındır. Ama çözücü orada ortalama yaklaşık $0.057$ uzunluğunda adımlar atar ve hiçbir zaman $0.071$ değerini geçmez. Nedeni $-50y$ doğrusal kısmıdır. $y' = \lambda y$ için mertebesi $5$ olan yöntemin bir adımı $y$ değerini bir $R(h\lambda)$ polinomuyla çarpar. Gerçek $h\lambda < 0$ için $|R(h\lambda)| \le 1$ eşitsizliği yalnızca $h\lambda \ge -3.3$ olduğu sürece geçerlidir. Daha uzun bir adım hataların adımdan adıma büyümesine yol açar, tahmin büyür ve çözücü adımı kısaltır. Böylece adım, tolerans ne olursa olsun $3.3/50 \approx 0.066$ civarında kalır. Adımı doğruluğun değil kararlılığın sınırladığı bu türden bir denkleme katı denklem denir. C1 cildi bu tür denklemleri ve onları çözen kapalı yöntemleri ele alır.

::: check chk:dep-step-control
1. Heun yönteminin $2h$ boyundaki bir adımı ile $h$ uzunluğundaki iki adımı $3 \cdot 10^{-6}$ kadar farklıdır. İki adımın hatasını tahmin edin.
2. Çözücünün bir adımında tahmin $\mathrm{est} = 32\, \mathrm{tol}$ çıktı. Adım kabul edilir mi ve çözücü sonra hangi adımı dener?
3. Bu kısmın çözücüsü, @eq:dep-stiff için $[0.5, 1]$ üzerinde neden kısa adımlar atar?
:::
