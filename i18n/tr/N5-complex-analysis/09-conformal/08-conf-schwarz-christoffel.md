---
title: Schwarz-Christoffel formülü
source: content/N5-complex-analysis/09-conformal/08-conf-schwarz-christoffel.md
source_hash: "5680b493"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$z \mapsto z^{\alpha}$ dönüşümü, $0$ noktasındaki açıyı açar ya da kapatır ve $(0, \infty)$ ile $(-\infty, 0)$ ışınlarını doğru tutar. Türevi $\alpha z^{\alpha - 1}$ ifadesidir ve $z$ gerçek eksen boyunca $0$ noktasından geçerken $z^{\alpha - 1}$ ifadesinin argümanı $(\alpha - 1)\pi$ kadar sıçrar. Her köşe için bir tane olmak üzere bu tür çarpanların çarpımı, türevi gerçek eksenin her aralığında sabit bir argümana sahip olan bir fonksiyon verir. Böyle bir fonksiyon her aralığı bir doğru parçasına dönüştürür. Schwarz ve Christoffel formülünün fikri budur.

## Formül

$P$, köşeleri saat yönünün tersi sırayla $w_1, \dots, w_n$ olan sınırlı bir çokgen olsun. $w_k$ köşesindeki iç açı $(1 - \alpha_k)\pi$ olsun ve $-1 < \alpha_k < 1$ olsun. Yani $\alpha_k \pi$, sınırın $w_k$ köşesinde döndüğü açıdır. Sınır bir kez tam dönüş yaptığı için $\sum_k \alpha_k = 2$ olur.

::: theorem thm:conf-schwarz-christoffel (Schwarz-Christoffel formülü) {lean="none: the formula of Schwarz and Christoffel is not in Mathlib; the proof is long"}
$f$, $\mathbb{H}$ kümesini $P$ çokgeninin iç bölgesinin üzerine götüren ve gerçek eksene sürekli olarak genişleyen bir konform dönüşüm olsun. $x_1 < x_2 < \dots < x_n$ gerçek noktalarında $f(x_k) = w_k$ olsun ve $f(\infty)$, $P$'nin bir kenarı üzerinde olsun. O zaman şu eşitliği sağlayan $A \ne 0$ ve $B$ sabitleri vardır:
$$ f(z) = A \int_0^z \prod_{k=1}^n (\zeta - x_k)^{-\alpha_k} \, d\zeta + B , $$ {#eq:conf-schwarz-christoffel}
Burada her kuvvet, $\mathbb{H}$ üzerinde $\zeta - x_k$ argümanının $(0, \pi)$ içinde olduğu daldır.
:::

::: proof (Taslak)
Her $(x_k, x_{k+1})$ aralığında $f$, eksene kadar gerçek analitiktir ve değerlerini $[w_k, w_{k+1}]$ kenarında alır. Bölüm 8'deki yansıma ilkesi, $f$ dönüşümünü aralığın ötesine holomorf bir fonksiyon olarak genişletir ve orada $f' \ne 0$ olur. Farklı aralıklardan yapılan genişlemeler birbirinden düzlemin Öklid hareketleriyle ayrılır. Bunların etkisi $g = \frac{f''}{f'}$ fonksiyonunda sadeleşir. Bu yüzden $g$, $x_k$ noktaları dışında $\mathbb{C}$ üzerinde holomorftur. $x_k$ yakınında $f(z) = w_k + (z - x_k)^{1 - \alpha_k} h(z)$ dönüşümü, $\pi$ açısını $(1 - \alpha_k)\pi$ açısına açar; burada $h$ holomorftur ve $h(x_k) \ne 0$ olur. Dolayısıyla $g$, $x_k$ noktasında rezidüsü $-\alpha_k$ olan basit bir kutba sahiptir. $\infty$ yakınında dönüşüm, $\infty$ noktasındaki bir yarım diskten bir kenar üzerindeki bir yarım diske konformdur ve orada $g(z) = -\frac{2}{z} + O(\frac{1}{z^2})$ ifadesi $0$'a yakınsar. Bu yüzden $g(z) + \sum_k \frac{\alpha_k}{z - x_k}$, $\infty$ noktasında $0$'a yakınsayan bir tam fonksiyondur ve Liouville teoremine göre $0$'dır. O zaman
$$ \frac{f''(z)}{f'(z)} = -\sum_{k=1}^n \frac{\alpha_k}{z - x_k} , $$
olur. Bunun integrali $f'(z) = A \prod_k (z - x_k)^{-\alpha_k}$ verir ve bir integral daha almak @eq:conf-schwarz-christoffel sonucunu verir.
:::

Teoremdeki **Schwarz-Christoffel formülü** (Schwarz-Christoffel formula) dönüşümün biçimini verir, ama $x_k$ sayılarını, yani ön köşeleri vermez. Bunlardan üçü serbestçe seçilebilir, çünkü $\mathbb{H}$ kümesinin bir otomorfizması, üç gerçek noktayı aynı sırayla herhangi üç gerçek noktaya gönderir (@prop:conf-half-plane-automorphisms). Diğer $n - 3$ tanesi $P$ çokgeninin şekliyle belirlenir ve kenar uzunlukları için denklemler çözülerek bulunmalıdır. Bu, parametre problemidir. Bir üçgen için parametre problemi yoktur. Bir dikdörtgen için simetri, bu problemi tek bir sayıya indirir. Formül, bir köşe $\infty$ noktasında olduğunda ya da $f(\infty)$ bir köşe olduğunda da geçerlidir; bu durumda o köşenin çarpanı atılır.

$\mathbb{H}$ kümesini $P$ çokgeninin üzerine götüren bir konform dönüşümün varlığı, Bölüm 10'daki Riemann dönüşüm teoremi ile Bölüm 10'un ispatsız verdiği sınıra genişleme sonucundan gelir. Tersine, $\sum \alpha_k = 2$ olan her @eq:conf-schwarz-christoffel integralinin, kenar uzunlukları uyduğunda $\mathbb{H}$ kümesini bir çokgenin iç bölgesinin üzerine götürdüğü doğrudan kontrol edilebilir.

## Dikdörtgen

$0 < k < 1$ olsun ve tüm $\alpha_j = \frac12$ olacak şekilde $-\frac1k, -1, 1, \frac1k$ dört ön köşesini alın. Formül şu biçimi alır:
$$ f(z) = \int_0^z \frac{d\zeta}{\sqrt{1 - \zeta^2} \sqrt{1 - k^2 \zeta^2}} , $$ {#eq:conf-rectangle}
Burada $\mathbb{H}$ üzerinde holomorf olan esas karekökler kullanılır. $[0, 1]$ üzerinde integrand pozitiftir. $(1, \frac1k)$ üzerinde, $\zeta$, $\mathbb{H}$ tarafından geldiğinde $\sqrt{1 - \zeta^2}$ çarpanı $-i \sqrt{\zeta^2 - 1}$ olur. Bu yüzden integrand $\frac{i}{\sqrt{(\zeta^2 - 1)(1 - k^2 \zeta^2)}}$ olur ve $f$ yukarı doğru hareket eder. $(\frac1k, \infty)$ üzerinde integrand negatiftir ve $f$ sola doğru hareket eder. Şu sayıları tanımlayalım:
$$ K = \int_0^1 \frac{dt}{\sqrt{(1 - t^2)(1 - k^2 t^2)}} , \qquad K' = \int_1^{1/k} \frac{dt}{\sqrt{(t^2 - 1)(1 - k^2 t^2)}} , $$ {#eq:conf-k}
O zaman köşeler $f(\pm 1) = \pm K$ ve $f(\pm \frac1k) = \pm K + i K'$ olur ve $f(\infty) = i K'$ olur. Böylece $f$, $\mathbb{H}$ kümesini bu köşelere sahip dikdörtgenin üzerine götürür. $K$ ve $K'$ sayıları, $k$ modülünün ve $k' = \sqrt{1 - k^2}$ modülünün birinci türden tam eliptik integralleridir. @fig:conf-schwarz-christoffel dönüşümü $k = \frac12$ için gösterir.

::: figure fig:conf-schwarz-christoffel {fig=n5-conf-schwarz-christoffel width=0.66 panels=2}
(a) $\pm 1$ ve $\pm 2$ ön köşeleriyle üst yarı düzlem, $|z| = r$ yarım çemberleri ve $0$ noktasından çıkan ışınlar. (b) Bunların @eq:conf-rectangle altındaki görüntüleri, $k = \frac12$ için: köşeleri $\pm K$ ve $\pm K + i K'$ olan dikdörtgenin içindeki eğriler; burada $K = 1.6858$ ve $K' = 2.1565$. $|z| = \sqrt{1/k} = \sqrt2$ yarım çemberi, $K + \frac{i}{2} K'$ noktasından $-K + \frac{i}{2} K'$ noktasına giden doğru parçasına gider.
:::

## Dönüşümü hesaplamak

@eq:conf-k integrallerinin uçlarında karekök tekillikleri vardır. $t = \sin u$ değişken değiştirmesi, $K$ içindeki tekilliği kaldırır:
$$ K = \int_0^{\pi/2} \frac{du}{\sqrt{1 - k^2 \sin^2 u}} . $$
$K'$ için $t = 1 + (\frac1k - 1) \sin^2 u$ değişken değiştirmesi ikisini de kaldırır ve $[0, \frac{\pi}{2}]$ üzerinde $\frac{2}{k \sqrt{(t + 1)(\frac1k + t)}}$ integrandını verir. Her iki integrand da pürüzsüz ve periyodiktir ve Simpson kuralı hızlı yakınsar. Bölüm 13, $K$ değerini aritmetik-geometrik ortalama ile hesaplar: $K = \frac{\pi}{2 M(1, k')}$. Program bu değeri bir kontrol olarak kullanır.

::: algorithm alg:conf-schwarz-christoffel (Dikdörtgene dönüşüm)
1. girdi: $0 < k < 1$, Simpson adımlarının sayısı $n$ ve $\overline{\mathbb{H}}$ içinde $z_1, \dots, z_m$ noktaları
2. $K$ ve $K'$, $[0, \frac{\pi}{2}]$ üzerinde $u$ cinsinden iki integralin Simpson toplamları olsun
3. $K$ değerini $\frac{\pi}{2 M(1, \sqrt{1 - k^2})}$ ile, $K'$ değerini $\frac{\pi}{2 M(1, k)}$ ile kontrol edin
4. $j = 1, \dots, m$ için:
5. | $f(z_j)$, @eq:conf-rectangle integralinin $[0, z_j]$ doğru parçası boyunca Simpson toplamı olsun
6. $K$, $K'$ ve $f(z_j)$ değerlerini döndürün
:::

```go file=examples/N5/mobius/mobius.go region=sides
first := Simpson(func(u float64) float64 {
    s := math.Sin(u)
    return 1 / math.Sqrt(1-k*k*s*s)
}, 0, math.Pi/2, n)
second := Simpson(func(u float64) float64 {
    s := math.Sin(u)
    t := 1 + (1/k-1)*s*s
    return 2 / (k * math.Sqrt((t+1)*(1/k+t)))
}, 0, math.Pi/2, n)
return first, second
```

$k = \frac{1}{\sqrt2}$ için iki integral birbirine eşittir ve dikdörtgen, kenarı $2K = 3.7081$ olan bir kare olur. Testler bunu kontrol eder, $f(1000 i)$ değerinin $i K'$ değerine yakın olduğunu kontrol eder ve dikdörtgenin sanal eksene göre simetrisinden gelen $f(-\bar z) = -\overline{f(z)}$ simetrisini kontrol eder.

::: check chk:conf-schwarz-christoffel
1. $\int_0^z \zeta^{-1/2} (\zeta - 1)^{-1/2} \, d\zeta$ ifadesi altında, $\infty$ noktasındaki çarpan atılarak, $\mathbb{H}$ kümesinin görüntüsü hangi çokgendir?
2. Açıları $\frac{\pi}{2}, \frac{\pi}{4}, \frac{\pi}{4}$ olan bir üçgen için $\alpha_k$ sayılarını yazın ve toplamlarının $2$ ettiğini kontrol edin.
3. @eq:conf-rectangle içindeki $f'(z)$ ifadesinin $(1, \frac1k)$ üzerinde saf sanal olduğunu gösterin.
:::
