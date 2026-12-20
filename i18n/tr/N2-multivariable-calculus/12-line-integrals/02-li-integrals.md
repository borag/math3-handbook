---
title: Eğrisel integraller
source: content/N2-multivariable-calculus/12-line-integrals/02-li-integrals.md
source_hash: "18eb5d2b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İnce bir tel bir eğri boyunca bükülmüştür ve yoğunluğu noktadan noktaya değişir. Telin kütlesi, eğri boyunca uzunluğa göre alınan bir integraldir. Bir parçacığı eğri boyunca iten bir kuvvet iş yapar. Bu iş, kuvvetin hareket yönündeki bileşeninin eğri boyunca integralidir. Bu kısmın iki eğrisel integrali bunlardır: birincisi bir fonksiyonun, ikincisi bir vektör alanının integralidir.

## Parçalı pürüzsüz eğriler

Bir karenin sınırı dört köşesi olan kapalı bir eğridir ve köşede hız yoktur. Böyle eğriler boyunca integral almak istiyoruz, bu yüzden sonlu sayıda köşeye izin veriyoruz.

::: definition def:piecewise-smooth-curve (Parçalı pürüzsüz eğri)
Sürekli olan bir $\boldsymbol{\gamma} \colon [a, b] \to \mathbb{R}^n$ eğrisi için $a = t_0 < t_1 < \dots < t_k = b$ bölüntüsü varsa ve $\boldsymbol{\gamma}$ her $[t_{i-1}, t_i]$ aralığında uçlarda tek taraflı türevlerle $C^1$ sınıfındaysa, bu eğriye **parçalı pürüzsüz eğri** (piecewise smooth curve) denir. Buna parçalı $C^1$ de deriz. $\boldsymbol{\gamma}(a) = \boldsymbol{\gamma}(b)$ ise eğri bir **kapalı eğri**dir (closed curve).
:::

$C^1$ sınıfından bir eğri, $k = 1$ ile parçalı pürüzsüzdür. Doğru parçalarının art arda eklenmesiyle oluşan bir çokgen yol parçalı pürüzsüzdür. $[0, 1]^2$ karesinin sınırı, $(0, 0)$ noktasından saat yönünün tersine dolaşıldığında dört doğru parçası boyunca giden kapalı eğridir. Örneğin $[0, 4]$ üzerinde $0 \le t \le 1$ için $\boldsymbol{\gamma}(t) = (t, 0)$, $1 \le t \le 2$ için $\boldsymbol{\gamma}(t) = (1, t - 1)$ ve böyle devam eder.

İki işlem eski eğrilerden yeni eğriler üretir.

- $\boldsymbol{\gamma} \colon [a, b] \to \mathbb{R}^n$ eğrisinin ters eğrisi $-\boldsymbol{\gamma} \colon [a, b] \to \mathbb{R}^n$, $(-\boldsymbol{\gamma})(t) = \boldsymbol{\gamma}(a + b - t)$ eğrisidir. İzi aynıdır ve $\boldsymbol{\gamma}$'nın sonundan başına doğru gider.
- $\boldsymbol{\gamma}_1 \colon [a, b] \to \mathbb{R}^n$ eğrisi, $\boldsymbol{\gamma}_2 \colon [c, d] \to \mathbb{R}^n$ eğrisinin başladığı yerde bitiyorsa, birleştirilmiş eğri $\boldsymbol{\gamma}_1 + \boldsymbol{\gamma}_2$ önce $\boldsymbol{\gamma}_1$ boyunca, sonra $\boldsymbol{\gamma}_2$ boyunca gider. $[a, b + d - c]$ üzerinde, $t \le b$ için $\boldsymbol{\gamma}_1(t)$, $t \ge b$ için $\boldsymbol{\gamma}_2(t - b + c)$ eğrisidir.

Parçalı pürüzsüz eğrilerin ters eğrisi ve birleştirilmiş eğrisi parçalı pürüzsüzdür.

## Bir fonksiyonun eğrisel integrali

Teli kısa parçalara kesin. $\boldsymbol{\gamma}(t_{i-1})$ noktasından $\boldsymbol{\gamma}(t_i)$ noktasına giden bir parçanın uzunluğu $\lVert \boldsymbol{\gamma}'(t_i) \rVert (t_i - t_{i-1})$ değerine yakındır. $f$ yoğunluk olmak üzere kütlesi de $f(\boldsymbol{\gamma}(t_i)) \lVert \boldsymbol{\gamma}'(t_i) \rVert (t_i - t_{i-1})$ değerine yakındır. Bu kütlelerin toplamı, sonraki tanımdaki integralin bir Riemann toplamıdır.

::: definition def:line-integral-scalar (Yay uzunluğuna göre eğrisel integral)
$\boldsymbol{\gamma} \colon [a, b] \to \mathbb{R}^n$, $t_0 < \dots < t_k$ bölüntüsüyle parçalı pürüzsüz olsun ve $f$, $\boldsymbol{\gamma}$'nın izini içeren bir küme üzerinde sürekli bir fonksiyon olsun. $f$'nin $\boldsymbol{\gamma}$ boyunca yay uzunluğuna göre **eğrisel integral**i (line integral) şudur:
$$ \int_{\boldsymbol{\gamma}} f \, ds = \sum_{i=1}^{k} \int_{t_{i-1}}^{t_i} f(\boldsymbol{\gamma}(t)) \, \lVert \boldsymbol{\gamma}'(t) \rVert \, dt . $$ {#eq:li-scalar}
:::

Her integrand kendi kapalı aralığında süreklidir, bu yüzden her integral vardır. Daha ince bir bölüntü, yani $\boldsymbol{\gamma}$'nın zaten pürüzsüz olduğu yerlerde daha fazla nokta, aynı toplamı verir. Çünkü bir aralık üzerindeki integral, parçaları üzerindeki integrallerin toplamıdır. $f = 1$ için eğrisel integral, her parçada @thm:arc-length-integral gereğince $\boldsymbol{\gamma}$'nın uzunluğudur. $ds = \lVert \boldsymbol{\gamma}'(t) \rVert \, dt$ simgesi yay uzunluğu elemanıdır.

$f \ge 0$ ise eğrisel integral bir çitin alanıdır. Çit, $(x, y)$ düzleminde $\boldsymbol{\gamma}$'nın izi üzerinde durur ve $f$'nin grafiğine kadar yükselir (@fig:li-fence). Genişliği $\Delta s$, yüksekliği $f$ olan bir çit şeridinin alanı $f \, \Delta s$'dir.

::: figure fig:li-fence {fig=n2-line-integral-fence width=0.6}
Bir fonksiyonun yay uzunluğuna göre eğrisel integrali, bir çitin alanı olarak. Çit, yarıçapı 2 olan $\boldsymbol{\gamma}$ çeyrek çemberi üzerinde durur ve $f(x, y) = 1 + \frac{xy}{4}$ yüksekliğine kadar çıkar. Genişliği $\Delta s$ olan ince bir şeridin alanı yaklaşık $f \, \Delta s$'dir. Çitin tamamının alanı $\pi + 1$'dir (@ex:li-fence).
:::

::: example ex:li-fence (Bir çitin alanı)
$0 \le t \le \frac{\pi}{2}$ için $\boldsymbol{\gamma}(t) = (2\cos t, 2\sin t)$ ve $f(x, y) = 1 + \frac{xy}{4}$ olsun. O zaman $\lVert \boldsymbol{\gamma}'(t) \rVert = \lVert (-2\sin t, 2\cos t) \rVert = 2$ ve $f(\boldsymbol{\gamma}(t)) = 1 + \cos t \sin t$ olur. Böylece
$$ \int_{\boldsymbol{\gamma}} f \, ds = \int_0^{\pi/2} (1 + \cos t \sin t) \cdot 2 \, dt = \pi + 2 \Big[ \tfrac12 \sin^2 t \Big]_0^{\pi/2} = \pi + 1 . $$
:::

::: example ex:li-semicircle-wire (Bir telin kütle merkezi)
Sabit yoğunluklu bir tel, birim çemberin üst yarısı boyunca uzanıyor: $0 \le t \le \pi$ için $\boldsymbol{\gamma}(t) = (\cos t, \sin t)$. Kütle merkezinin koordinatları $\bar x = \frac{1}{L} \int_{\boldsymbol{\gamma}} x \, ds$ ve $\bar y = \frac{1}{L} \int_{\boldsymbol{\gamma}} y \, ds$ ile verilir. Burada $L = \pi$ uzunluktur. Bu eğride $\lVert \boldsymbol{\gamma}'(t) \rVert = 1$ olduğundan $\int_{\boldsymbol{\gamma}} y \, ds = \int_0^\pi \sin t \, dt = 2$ ve $\bar y = \frac{2}{\pi} \approx 0.64$ olur. Simetriden $\bar x = 0$'dır. Yarım dairenin kütle merkezi daha aşağıdadır, $\frac{4}{3\pi} \approx 0.42$ yüksekliğindedir. Çünkü yarım dairenin kütlesinin daha çoğu eksene yakındır.
:::

## Bir vektör alanının eğrisel integrali

Bir parçacığı $\mathbf{p}$ noktasından $\mathbf{q}$ noktasına giden doğru parçası boyunca hareket ettiren sabit bir $\mathbf{F}$ kuvveti $\mathbf{F} \cdot (\mathbf{q} - \mathbf{p})$ işini yapar. Yalnızca kuvvetin hareket yönündeki bileşeni sayılır. Kuvvet değişiyorsa ve yol eğriyse, eğriyi $t_0 < t_1 < \dots < t_m$ anlarında kesin. Kısa bir parçada kuvvet neredeyse sabittir ve yer değiştirme $\boldsymbol{\gamma}(t_i) - \boldsymbol{\gamma}(t_{i-1}) \approx \boldsymbol{\gamma}'(t_i)(t_i - t_{i-1})$ olur. Böylece iş şu değere yakındır:
$$ \sum_{i=1}^m \mathbf{F}(\boldsymbol{\gamma}(t_i)) \cdot \big( \boldsymbol{\gamma}(t_i) - \boldsymbol{\gamma}(t_{i-1}) \big) \approx \sum_{i=1}^m \mathbf{F}(\boldsymbol{\gamma}(t_i)) \cdot \boldsymbol{\gamma}'(t_i) \, (t_i - t_{i-1}) , $$
bu da $\mathbf{F}(\boldsymbol{\gamma}(t)) \cdot \boldsymbol{\gamma}'(t)$ fonksiyonunun integralinin bir Riemann toplamıdır.

::: definition def:line-integral-vector (Bir vektör alanının eğrisel integrali)
$\boldsymbol{\gamma} \colon [a, b] \to \mathbb{R}^n$, $t_0 < \dots < t_k$ bölüntüsüyle parçalı pürüzsüz olsun ve $\mathbf{F}$, $\boldsymbol{\gamma}$'nın izini içeren bir $U$ açık kümesi üzerinde sürekli bir vektör alanı olsun. $\mathbf{F}$'nin $\boldsymbol{\gamma}$ boyunca eğrisel integrali şudur:
$$ \int_{\boldsymbol{\gamma}} \mathbf{F} \cdot d\mathbf{r} = \sum_{i=1}^{k} \int_{t_{i-1}}^{t_i} \mathbf{F}(\boldsymbol{\gamma}(t)) \cdot \boldsymbol{\gamma}'(t) \, dt . $$ {#eq:li-vector}
$\mathbf{F}$ bir kuvvetse, eğrisel integral $\mathbf{F}$'nin $\boldsymbol{\gamma}$ boyunca yaptığı iştir.
:::

Karışıklık olmayacaksa toplamı $\int_a^b \mathbf{F}(\boldsymbol{\gamma}(t)) \cdot \boldsymbol{\gamma}'(t) \, dt$ diye yazarız. Düzlemde, $\mathbf{F} = (P, Q)$ ve $\boldsymbol{\gamma} = (x, y)$ ile integrand $P x' + Q y'$ olur ve şöyle yazarız:
$$ \int_{\boldsymbol{\gamma}} \mathbf{F} \cdot d\mathbf{r} = \int_{\boldsymbol{\gamma}} P \, dx + Q \, dy = \int_a^b \big( P(\boldsymbol{\gamma}(t)) \, x'(t) + Q(\boldsymbol{\gamma}(t)) \, y'(t) \big) \, dt . $$ {#eq:li-plane}
$dx$ ve $dy$ simgeleri $x'(t) \, dt$ ve $y'(t) \, dt$ yerine geçer. Uzayda $\int_{\boldsymbol{\gamma}} P \, dx + Q \, dy + R \, dz$ ifadesini aynı biçimde yazarız.

İki eğrisel integral birbiriyle ilişkilidir. $\boldsymbol{\gamma}$ regülerse birim teğeti $\mathbf{T} = \boldsymbol{\gamma}' / \lVert \boldsymbol{\gamma}' \rVert$ olur ve $\mathbf{F}(\boldsymbol{\gamma}) \cdot \boldsymbol{\gamma}' = (\mathbf{F} \cdot \mathbf{T}) \lVert \boldsymbol{\gamma}' \rVert$ olur. Böylece
$$ \int_{\boldsymbol{\gamma}} \mathbf{F} \cdot d\mathbf{r} = \int_{\boldsymbol{\gamma}} \mathbf{F} \cdot \mathbf{T} \, ds , $$ {#eq:li-tangential}
yani $\mathbf{F}$'nin teğetsel bileşeninin yay uzunluğuna göre eğrisel integrali.

Bir vektör alanının eğrisel integrali için yöntem dört adımdır.

1. Eğriyi $\boldsymbol{\gamma}(t)$, $a \le t \le b$ olarak yazın. Köşeleri varsa parça parça yazın.
2. Hız vektörü $\boldsymbol{\gamma}'(t)$'yi hesaplayın.
3. $\boldsymbol{\gamma}(t)$'yi $\mathbf{F}$'de yerine koyun ve $\mathbf{F}(\boldsymbol{\gamma}(t)) \cdot \boldsymbol{\gamma}'(t)$ iç çarpımını oluşturun.
4. $t$'nin bu fonksiyonunun $a$'dan $b$'ye integralini alın ve parçaları toplayın.

Dördüncü adımın kapalı biçimde bir ters türevi yoksa, bir bilgisayar bunu Simpson kuralıyla (@def:simpson-rule) yapabilir. Aşağıdaki Go fonksiyonu alanı, eğriyi ve hızını alır ve kuralı 3. adımın integrandına uygular.

```go file=examples/N2/lineint/lineint.go region=simpson
g := func(t float64) float64 {
    F, v := f(gamma(t)), dgamma(t)
    return F.X*v.X + F.Y*v.Y
}
h := (b - a) / float64(n)
s := g(a) + g(b)
for k := 1; k < n; k++ {
    w := 2.0
    if k%2 == 1 {
        w = 4
    }
    s += w * g(a+float64(k)*h)
}
return s * h / 3
```

::: example ex:li-opening (Açılış resmindeki iş)
@fig:li-work-along-curve içinde $\mathbf{F}(x, y) = (y + 0.4, \, 0.6)$ ve $0 \le t \le 2\pi$ için $\boldsymbol{\gamma}(t) = (t, \sin t)$ verilmiştir. O zaman $\boldsymbol{\gamma}'(t) = (1, \cos t)$ ve $\mathbf{F}(\boldsymbol{\gamma}(t)) \cdot \boldsymbol{\gamma}'(t) = \sin t + 0.4 + 0.6 \cos t$ olur. $\sin t$ ve $\cos t$'nin tam bir periyot üzerindeki integralleri 0'dır, bu yüzden
$$ \int_{\boldsymbol{\gamma}} \mathbf{F} \cdot d\mathbf{r} = \int_0^{2\pi} (\sin t + 0.4 + 0.6\cos t) \, dt = 0.8\pi \approx 2.51 . $$
İntegrand, $t = 2.95$ ve $t = 5.39$ yakınındaki iki sıfırı arasında negatiftir. Bu, eğrinin kesikli çizilen parçasıdır.
:::

::: example ex:li-circle (Birim çember boyunca)
$0 \le t \le 2\pi$ için $\boldsymbol{\gamma}(t) = (\cos t, \sin t)$ olsun, böylece $\boldsymbol{\gamma}'(t) = (-\sin t, \cos t)$ olur. $(-y, x)$ dönme alanı için integrand $\sin^2 t + \cos^2 t = 1$ olur ve
$$ \int_{\boldsymbol{\gamma}} -y \, dx + x \, dy = 2\pi . $$
$(x, y)$ radyal alanı için integrand $-\cos t \sin t + \sin t \cos t = 0$ olur ve eğrisel integral 0'dır. Dönme alanı sürekli olarak çember boyunca iter, radyal alan ise ona ortogonaldir.
:::

::: example ex:li-two-paths (Uçları aynı olan iki yol)
$\mathbf{F}(x, y) = (y^2, x)$ olsun. $(0, 0)$ noktasından $(1, 1)$ noktasına giden $\boldsymbol{\gamma}_1(t) = (t, t)$ doğru parçası boyunca
$$ \int_{\boldsymbol{\gamma}_1} y^2 \, dx + x \, dy = \int_0^1 (t^2 + t) \, dt = \frac13 + \frac12 = \frac56 . $$
Aynı noktalar arasındaki $\boldsymbol{\gamma}_2(t) = (t, t^2)$ parabolü boyunca $dx = dt$ ve $dy = 2t \, dt$ olur, bu yüzden
$$ \int_{\boldsymbol{\gamma}_2} y^2 \, dx + x \, dy = \int_0^1 (t^4 + 2t^2) \, dt = \frac15 + \frac23 = \frac{13}{15} . $$
İki değer farklıdır. Genel olarak bir eğrisel integral yalnızca yolun uçlarına değil, yola bağlıdır. @sec:li-conservative kısmında, eğrisel integralin yalnızca uçlara bağlı olduğu alanları buluyoruz.
:::

Sonraki kurallar, tek değişkenli integralin kurallarından çıkar.

::: proposition prop:li-rules (Eğrisel integralin kuralları)
$\mathbf{F}$ ve $\mathbf{G}$, $U$ açık kümesi üzerinde sürekli vektör alanları olsun, $c \in \mathbb{R}$ olsun ve $\boldsymbol{\gamma}$, $\boldsymbol{\gamma}_1$ ve $\boldsymbol{\gamma}_2$, $U$ içinde parçalı pürüzsüz eğriler olsun.

1. $\int_{\boldsymbol{\gamma}} (\mathbf{F} + c\mathbf{G}) \cdot d\mathbf{r} = \int_{\boldsymbol{\gamma}} \mathbf{F} \cdot d\mathbf{r} + c \int_{\boldsymbol{\gamma}} \mathbf{G} \cdot d\mathbf{r}$.
2. $\boldsymbol{\gamma}_1$, $\boldsymbol{\gamma}_2$'nin başladığı yerde bitiyorsa $\int_{\boldsymbol{\gamma}_1 + \boldsymbol{\gamma}_2} \mathbf{F} \cdot d\mathbf{r} = \int_{\boldsymbol{\gamma}_1} \mathbf{F} \cdot d\mathbf{r} + \int_{\boldsymbol{\gamma}_2} \mathbf{F} \cdot d\mathbf{r}$.
3. $\boldsymbol{\gamma}$'nın izi üzerinde $\lVert \mathbf{F} \rVert \le M$ ise ve $L$, $\boldsymbol{\gamma}$'nın uzunluğuysa $\big| \int_{\boldsymbol{\gamma}} \mathbf{F} \cdot d\mathbf{r} \big| \le M L$.
:::

::: proof
Birinci madde, integralin her parçadaki doğrusallığıdır. 2. madde için $[a, b + d - c]$ üzerindeki birleştirilmiş eğri, $[a, b]$ üzerinde $\boldsymbol{\gamma}_1$, $[b, b + d - c]$ üzerinde $t \mapsto \boldsymbol{\gamma}_2(t - b + c)$ eğrisidir. İkinci aralık üzerindeki integral, $u = t - b + c$ kaydırmasından sonra $\boldsymbol{\gamma}_2$'nin $[c, d]$ üzerindeki integralidir ve bu kaydırmada $du = dt$ olur. 3. madde için Cauchy-Schwarz eşitsizliği $|\mathbf{F}(\boldsymbol{\gamma}(t)) \cdot \boldsymbol{\gamma}'(t)| \le M \lVert \boldsymbol{\gamma}'(t) \rVert$ verir. Her parça üzerinde integrali alın ve toplayın. $\lVert \boldsymbol{\gamma}' \rVert$ integrallerinin toplamı @thm:arc-length-integral gereğince $L$'dir.
:::

::: lean prop:li-rules
:::

## Noktalarla verilen eğriler

Bir GPS izi ya da bir çizim programının çıktısı, bir eğriyi formülsüz olarak $\mathbf{p}_0, \mathbf{p}_1, \dots, \mathbf{p}_m$ noktalarının listesi olarak verir. O zaman eğriyi noktalardan geçen çokgen yolla değiştiririz ve alanı her kirişin ortasında kullanırız:
$$ \int_{\boldsymbol{\gamma}} \mathbf{F} \cdot d\mathbf{r} \approx \sum_{k=0}^{m-1} \mathbf{F}\Big( \frac{\mathbf{p}_k + \mathbf{p}_{k+1}}{2} \Big) \cdot (\mathbf{p}_{k+1} - \mathbf{p}_k) . $$ {#eq:li-polyline}
Bu, her kiriş üzerinde orta nokta kuralıdır. Go ile:

```go file=examples/N2/lineint/lineint.go region=polyline
s := 0.0
for k := 0; k+1 < len(p); k++ {
    d := Vec{p[k+1].X - p[k].X, p[k+1].Y - p[k].Y}
    m := Vec{(p[k].X + p[k+1].X) / 2, (p[k].Y + p[k+1].Y) / 2}
    F := f(m)
    s += F.X*d.X + F.Y*d.Y
}
return s
```

Dönme alanı ve birim çember üzerinde eşit aralıklı $m$ nokta için kural tam olarak $m \sin(2\pi/m)$ verir, çünkü her kiriş kendi orta noktasından geçen yarıçapa diktir. $m = 10, 100, 1000$ için hatalar yaklaşık $-0.41$, $-0.0041$ ve $-0.000041$'dir. On kat fazla nokta, yüz kat küçük hata verir. Bu, tek değişkenli orta nokta kuralındaki gibidir. @exr:li-compute aynı fonksiyonu dolanım sayıları için kullanır.

::: pitfall pit:li-ds-or-dr
İki eğrisel integralin elemanları farklıdır. $\int_{\boldsymbol{\gamma}} f \, ds$ içinde eleman, norm içeren ve yönü olmayan $ds = \lVert \boldsymbol{\gamma}'(t) \rVert \, dt$'dir. $\int_{\boldsymbol{\gamma}} \mathbf{F} \cdot d\mathbf{r}$ içinde eleman, norm içermeyen $d\mathbf{r} = \boldsymbol{\gamma}'(t) \, dt$ vektörüdür. Sık yapılan hata, $\lVert \boldsymbol{\gamma}' \rVert$'yi ikinci integrale koymak ya da birincisinden çıkarmaktır.
:::

::: check chk:li-integrals
1. $(0, 0)$ noktasından $(3, 4)$ noktasına giden doğru parçası boyunca $\int_{\boldsymbol{\gamma}} x \, ds$ değerini hesaplayın.
2. Birim çember boyunca, saat yönünün tersine bir kez dolaşarak $\int_{\boldsymbol{\gamma}} y \, dx - x \, dy$ değerini hesaplayın.
3. $\mathbf{F}(x, y, z) = (x, y, z)$ alanının, $0 \le t \le 2\pi$ için $(\cos t, \sin t, t)$ helisi boyunca yaptığı işi hesaplayın.
:::
