---
title: Runge olayı ve Chebyshev noktaları
source: content/C1-numerical-analysis/03-interpolation/05-itp-runge.md
source_hash: "63f611fe"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Go örneği, Runge fonksiyonu $f(x) = 1/(1 + 25 x^2)$ için $[-1, 1]$ aralığında $n = 10, 20, 40$ dereceli interpolasyon yapar. Çıktıda şunlar yazılır: $n$, eşit aralıklı düğümlerdeki en büyük hata, Chebyshev noktalarındaki en büyük hata ve bu kısmın tanımladığı iki $\Lambda_n$ sayısı (her düğüm kümesi için bir tane):

```text
10  1.916e+00  1.322e-01  2.990e+01  2.4210
20  5.982e+01  1.774e-02  1.099e+04  2.8678
40  1.046e+05  3.399e-04  4.692e+09  3.3105
```

$f$ bütün gerçek sayı doğrusu üzerinde analitik olduğu hâlde, eşit aralıklı düğümlerde hata sınırsız büyür. Aralığın uçlarına yakın bu ıraksama **Runge olayı** (Runge phenomenon) diye bilinir [@runge1901]. @eq:itp-error hata formülü nedenin bir kısmını gösterir: $f$'nin türevleri $(n + 1)! \, 5^{n + 1}$ gibi büyür ve uç aralıklarda $\lvert \ell \rvert$ büyüktür. Diğer kısım şudur: eşit aralıklı interpolasyon, verisindeki her hatayı büyütür. Bu hatalara en iyi yaklaşımın hatası ve yuvarlama hataları da dahildir.

## Lebesgue sabiti

::: definition def:itp-lebesgue-constant (Lebesgue fonksiyonu ve Lebesgue sabiti)
$x_0, \dots, x_n$, $[a, b]$ aralığının farklı noktaları olsun ve Lagrange tabanı $\ell_0, \dots, \ell_n$ olsun. Noktaların **Lebesgue fonksiyonu** (Lebesgue function) $\lambda_n(x) = \sum_{j = 0}^{n} \lvert \ell_j(x) \rvert$ ile, **Lebesgue sabiti** (Lebesgue constant) ise $\Lambda_n = \max_{x \in [a, b]} \lambda_n(x)$ ile tanımlanır.
:::

::: lean def:itp-lebesgue-constant
:::

$I_n f$, $f$'nin bu noktalardaki interpolasyon polinomu olsun. Her $f_j$ değeri en fazla $\varepsilon$ kadar değişirse $I_n f$, $\sum_j \delta_j \ell_j$ kadar değişir. Bunun büyüklüğü en fazla $\Lambda_n \varepsilon$'dur ve işaretlerin uygun bir seçimi bu sınıra ulaşır. Demek ki $\Lambda_n$, düzgün normlu $C[a, b]$ uzayında $I_n$ doğrusal dönüşümünün normudur: interpolasyonun koşul sayısıdır. $\sum_j \ell_j = 1$ olduğu için her zaman $\Lambda_n \ge 1$'dir. $a, b$ iki noktası için $\ell_0, \ell_1$ fonksiyonları $[a, b]$ üzerinde pozitiftir, bu yüzden $\Lambda_1 = 1$'dir.

::: theorem thm:itp-lebesgue (Lebesgue eşitsizliği)
$p^*$, $f \in C[a, b]$ fonksiyonunun düzgün normda $\mathcal{P}_n$ içindeki en iyi yaklaşımı olsun. O zaman
$$ \lVert f - I_n f \rVert_\infty \le (1 + \Lambda_n) \, \lVert f - p^* \rVert_\infty . $$ {#eq:itp-lebesgue}
:::

::: proof
$I_n$ dönüşümü $\mathcal{P}_n$'yi aynen korur, bu yüzden $I_n p^* = p^*$ olur. Böylece $f - I_n f = (f - p^*) - I_n (f - p^*)$ ve her $g$ için $\lVert I_n g \rVert_\infty \le \Lambda_n \lVert g \rVert_\infty$ olur.
:::

::: lean thm:itp-lebesgue
:::

Weierstrass teoremine (@thm:weierstrass-approximation) göre $\lVert f - p^* \rVert_\infty \to 0$ olur. Dolayısıyla $\Lambda_n$ küçükse interpolasyon, en iyi yaklaşıma yakın iyilikte bir sonuç verir. @fig:itp-lebesgue içindeki resim, 10 noktalı iki kümenin Lebesgue fonksiyonlarını karşılaştırır.

::: figure fig:itp-lebesgue {fig=c1-itp-lebesgue width=0.9}
$[-1, 1]$ üzerinde 10 noktanın Lebesgue fonksiyonları. Siyah: eşit aralıklı noktalar, $\Lambda_9 = 17.85$ değerine uç aralıklarda ulaşılır. Vurgulu: Chebyshev noktaları, $\Lambda_9 = 2.36$ ve neredeyse eşit yükseklikte yaylar. İki fonksiyon da kendi düğümlerinde $1$'e eşittir.
:::

$n$ büyüdükçe iki sabit farklı davranır [@trefethen2019, Bölüm 15]. Eşit aralıklı noktalar için şu geçerlidir:
$$ \Lambda_n \sim \frac{2^{n + 1}}{e \, n \log n} , $$
ve bir sonraki alt kısmın Chebyshev noktaları için şu geçerlidir:
$$ \Lambda_n = \frac{2}{\pi} \log n + 0.9625 + O(n^{-1}), \qquad \Lambda_n \le \frac{2}{\pi} \log(n + 1) + 1 . $$
@fig:itp-lebesgue-growth içindeki resim ikisini de gösterir. Hiçbir nokta kümesi Chebyshev noktalarından çok daha iyi değildir: herhangi $n + 1$ nokta için $\Lambda_n \ge \frac{2}{\pi} \log(n + 1) + 0.52$ olur. Yani her düğüm seçiminde $\Lambda_n \to \infty$ olur ve her sabit düğüm ailesi için, interpolasyon polinomları yakınsamayan bir sürekli $f$ vardır. Bu, Weierstrass teoremiyle çelişmez: iyi polinomlar vardır, ama sabit düğümlerde interpolasyon onları bulmak zorunda değildir.

::: figure fig:itp-lebesgue-growth {fig=c1-itp-lebesgue-growth width=0.9}
$\Lambda_n$ Lebesgue sabitinin $n$'ye göre değişimi, 10'un kuvvetleriyle ölçeklenmiş eksende. Siyah noktalar: eşit aralıklı noktalar, $n = 50$ için yaklaşık $4 \cdot 10^{12}$. Vurgulu noktalar: Chebyshev noktaları, $3.5$'in altında. Kesikli eğriler iki asimptotik formüldür.
:::

## Chebyshev noktaları

::: definition def:itp-chebyshev-points (Chebyshev noktaları)
$n$ dereceli **Chebyshev noktaları** (Chebyshev points), $[-1, 1]$ üzerinde $x_j = \cos(j \pi/n)$, $j = 0, \dots, n$ noktalarıdır. $[a, b]$ üzerinde bunlar $\frac{a + b}{2} + \frac{b - a}{2} \cos(j \pi/n)$ noktalarıdır.
:::

::: lean def:itp-chebyshev-points
:::

@fig:itp-chebyshev-points içindeki resimde görüldüğü gibi bunlar, birim çemberin üst yarısındaki $n + 1$ eşit aralıklı noktanın eksen üzerindeki izdüşümleridir. Aynı zamanda $T_n(\cos \theta) = \cos n \theta$ Chebyshev polinomunun $\pm 1$ uç değerlerini aldığı noktalardır. Uçlara yakın yerlerde noktalar arası uzaklıklar yaklaşık $\pi^2/(2 n^2)$, ortada ise yaklaşık $\pi/n$'dir.

::: figure fig:itp-chebyshev-points {fig=c1-itp-chebyshev-points width=0.7}
$n = 10$ için Chebyshev noktaları. On bir nokta üst yarım çemberi $\pi/10$'luk yaylara böler. Bunların izdüşümleri (vurgulu) $\pm 1$'e doğru yığılır.
:::

::: proposition prop:itp-weights-chebyshev (Chebyshev noktalarının düğüm polinomu ve ağırlıkları) {lean="none: the statement uses the barycentric weights of the Chebyshev points, which this library has not stated yet"}
$n \ge 1$ dereceli Chebyshev noktaları ve $x = \cos \theta$ için şu eşitlik geçerlidir:
$$ \ell(x) = -2^{1 - n} \sin \theta \, \sin n \theta , $$
dolayısıyla $[-1, 1]$ üzerinde $\lvert \ell(x) \rvert \le 2^{1 - n}$ olur. Barisentrik ağırlıklar $(-1)^{j} \delta_j$ ile orantılıdır. Burada $\delta_0 = \delta_n = \frac{1}{2}$ ve diğer her yerde $\delta_j = 1$'dir.
:::

::: proof
$U(\cos \theta) = \sin n \theta/\sin \theta$ fonksiyonu, $\sin (k + 1) \theta + \sin (k - 1) \theta = 2 \cos \theta \sin k \theta$ eşitliğinden tümevarımla, $\cos \theta$'nın $n - 1$ dereceli ve baş katsayısı $2^{n - 1}$ olan bir polinomudur. Sıfırları $x_1, \dots, x_{n - 1}$'dir. Böylece $\ell(x) = 2^{1 - n} (x^2 - 1) \, U(x)$ olur ve $x^2 - 1 = -\sin^2 \theta$ formülü verir. Sonra $dx/d\theta = -\sin \theta$ eşitliğinden şu elde edilir:
$$ \ell'(x) = 2^{1 - n} \, \frac{\cos \theta \, \sin n \theta + n \sin \theta \cos n \theta}{\sin \theta} . $$
$0 < j < n$ için $\theta_j = j \pi/n$ noktasında $\sin n \theta_j = 0$ ve $\cos n \theta_j = (-1)^{j}$ olur, bu yüzden $\ell'(x_j) = 2^{1 - n} n (-1)^{j}$ olur. $\theta \to 0$ iken kesir $2n$'ye, $\theta \to \pi$ iken $2n (-1)^{n}$'ye yakınsar. $w_j = 1/\ell'(x_j)$ olduğundan bütün ağırlıklar, $(-1)^{j} \delta_j$ ile $2^{n - 1}/n$ çarpanının çarpımıdır.
:::

Ortak çarpan, ikinci barisentrik formül @eq:itp-bary içinde sadeleşir. Bu yüzden $(-1)^{j} \delta_j$ ağırlıklarını hesaplamak hiçbir maliyet getirmez ve taşma olmaz. $2^{1 - n}$ sınırı, @fig:itp-node-polynomial içindeki en yüksek Chebyshev yayının yüksekliğidir. Program noktaları 1'den $-1$'e doğru üretir; `ChebyshevWeights` $(-1)^{j} \delta_j$ değerlerini döndürür.

```go file=examples/C1/interp/interp.go region=chebyshev-points
x := make([]float64, n+1)
for j := 0; j <= n; j++ {
    x[j] = math.Cos(float64(j) * math.Pi / float64(n))
}
return x
```

Ağırlıklar, $\Lambda_n$'nin yalnızca $\log n$ gibi büyüdüğünün ispatını da verir.

::: proposition prop:itp-chebyshev-log (Logaritmik bir sınır) {lean="none: the proof needs a bound of a sum of cotangents by a logarithm, and it is long"}
$n \ge 1$ dereceli Chebyshev noktaları için $\Lambda_n \le 2 \log n + 2 + 2\pi$ olur.
:::

::: proof
$0 \le \theta \le \pi$ olmak üzere $x = \cos \theta$ olsun. @eq:itp-lj-from-ell ve yukarıdaki önermeye göre $\lvert \ell_j(x) \rvert = \delta_j \lvert \sin \theta \sin n \theta \rvert / (n \lvert \cos \theta - \cos \theta_j \rvert)$ olur. $\cos \theta - \cos \theta_j = -2 \sin \frac{\theta + \theta_j}{2} \sin \frac{\theta - \theta_j}{2}$ yazın. $\sin$ fonksiyonu $[0, \pi]$ üzerinde içbükey olduğundan $\sin \frac{\theta + \theta_j}{2} \ge \frac{1}{2} \sin \theta$ olur. $\lvert t \rvert \le \pi$ için $\lvert \sin (t/2) \rvert \ge \lvert t \rvert/\pi$ olduğundan bu, şunu verir:
$$ \lvert \ell_j(x) \rvert \le \frac{\pi \lvert \sin n \theta \rvert}{n \lvert \theta - \theta_j \rvert} . $$
Ayrıca $\lvert \sin n \theta \rvert = \lvert \sin n (\theta - \theta_j) \rvert \le n \lvert \theta - \theta_j \rvert$ olur. $s = n \theta/\pi$ alın; o zaman $\lvert \ell_j(x) \rvert \le \min(\pi, 1/\lvert s - j \rvert)$ olur. $s$'ye komşu iki $j$ indisi en fazla $2\pi$ verir. Her iki yanda diğer indislerde $\lvert s - j \rvert \ge 1, 2, \dots$ olur, bu yüzden en fazla $2 (1 + \frac{1}{2} + \dots + \frac{1}{n}) \le 2 (1 + \log n)$ verirler.
:::

Program $\Lambda_n$'yi, $\lambda_n$ fonksiyonunu her aralıkta örnekleyerek ve en büyük örneği altın oran aramasıyla iyileştirerek bulur.

```go file=examples/C1/interp/interp.go region=lebesgue
w := Weights(x)
f := func(t float64) float64 { return LebesgueFunction(x, w, t) }
for i := 0; i+1 < len(x); i++ {
    h := (x[i+1] - x[i]) / float64(m)
    best := 1
    for k := 1; k < m; k++ {
        if f(x[i]+float64(k)*h) > f(x[i]+float64(best)*h) {
            best = k
        }
    }
    a, b := x[i]+float64(best-1)*h, x[i]+float64(best+1)*h
    g := (math.Sqrt(5) - 1) / 2
    for b-a > 1e-13*(1+math.Abs(a)) { // golden section on [a, b]
        c, d := b-g*(b-a), a+g*(b-a)
        if f(c) > f(d) {
            b = d
        } else {
            a = c
        }
    }
    if v := f((a + b) / 2); v > lam {
        lam, at = v, (a+b)/2
    }
}
return lam, at
```

## Chebyshev noktalarında yakınsama

Chebyshev noktalarında Runge olayı ortadan kalkar. $f$, $[-1, 1]$ aralığının bir komşuluğunda analitikse hata $\rho^{-n}$ gibi azalır. Burada $\rho > 1$, en yakın tekil noktaya olan uzaklığa bağlıdır; Bölüm 4 bunu ispatlar. Runge fonksiyonu için $\pm i/5$ kutupları $\rho = \frac{1}{5} + \sqrt{1 + 1/25} \approx 1.22$ verir. Daha az pürüzsüz bir fonksiyon için @eq:itp-lebesgue ve en iyi yaklaşımın hızı yine yakınsama verir: $f(x) = \lvert x \rvert$ için hata yaklaşık $0.6/n$'dir. @fig:itp-convergence içindeki resim üç durumu gösterir.

::: figure fig:itp-convergence {fig=c1-itp-convergence width=0.9}
$[-1, 1]$ üzerinde $n$ dereceli interpolasyonun en büyük hatası, 10'un kuvvetleriyle ölçeklenmiş eksende. Siyah noktalar: eşit aralıklı noktalarda Runge fonksiyonu, $n = 60$ için $10^{8}$'in üzerinde. Vurgulu noktalar: Chebyshev noktalarında Runge fonksiyonu, kesikli $\rho^{-n}$ doğrusunun eğimiyle $10^{-15}$ civarındaki yuvarlama düzeyine kadar azalır. İçi boş noktalar: Chebyshev noktalarında $\lvert x \rvert$, yaklaşık $0.6/n$.
:::

Bir karşı örnek: Chebyshev noktalarında bile daha fazla nokta almak işe yaramayabilir. Her düğüm ailesi için $\Lambda_n \to \infty$ olduğundan, Chebyshev noktalarındaki interpolasyon polinomları yakınsamayan bir sürekli $f$ vardır. @eq:itp-lebesgue, @prop:itp-chebyshev-log ve Lipschitz $f$ için $\lVert f - p^* \rVert_\infty = O(1/n)$ sınırı (Jackson teoremi) gereğince böyle bir $f$ Lipschitz sürekli olamaz. Uygulamadaki fonksiyonlar için Chebyshev noktalarında barisentrik formül, binlerce mertebesindeki $n$ değerleri için kararlıdır [@higham2004] ve bir aralıkta interpolasyon yapmanın standart yoludur.

::: pitfall pit:itp-equispaced-data
Eşit aralıklı bir ızgarada veri sık görülür. Bu veriden yüksek dereceli tek bir polinom geçirmeyin: $\Lambda_n$, $2^{n}$ gibi büyür, bu yüzden verinin yuvarlama hataları bile $n = 40$ için $10^{9}$ çarpanıyla büyür. Bunun yerine bir spline (@sec:itp-splines) ya da her parçada düşük dereceli bir polinom kullanın.
:::

::: check chk:itp-runge
1. Her nokta kümesi için $\Lambda_n \ge 1$ olduğunu gösterin.
2. 2\. dereceden Chebyshev noktalarını ve barisentrik ağırlıklarını verin ve $f$'nin bu noktalardaki interpolasyon polinomunu yazın.
3. @eq:itp-lebesgue gereğince, 41 Chebyshev noktasında interpolasyon, 40. dereceden en iyi yaklaşımın hatasının en fazla kaç katı hata verebilir?
:::
