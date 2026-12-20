---
title: İki değişkenli fonksiyonlar ve Bertrand paradoksu
source: content/P1-probability/07-joint-distributions/06-jd-change-of-variables.md
source_hash: "272063b9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir ok $(X, Y)$ noktasına saplanıyor. Burada $X$ ve $Y$ bağımsız ve standart normaldir, tıpkı @fig:jd-joint-density-surface içindeki gibi. Ok merkezden ne kadar uzağa saplanır? $R = \sqrt{X^2 + Y^2}$ uzaklığı ve noktanın $\Theta$ açısı, $(X, Y)$ ikilisinin fonksiyonları olan iki yeni rastgele değişkendir. Bu kısımda bunların ortak dağılımını bulacağız. Tek değişken için @thm:density-transform, monoton bir $g$ için $g(X)$'in yoğunluğunu, $h$ tersinin $|h'|$ çarpanıyla verdi. Düzlemde bu çarpan bir determinanttır. Sonra Bertrand'ın kirişlerine döneceğiz.

## Düzlemde değişken değiştirme {#sec:jd-plane-link link=N2}

Bu kısım, N2'nin Bölüm 11'indeki çift katlı integrallerde değişken değiştirmeyi kullanır. Formülü yazarız, doğrusal dönüşümler ve kutupsal koordinatlar için gerekçelendiririz ve ispat için N2'ye başvururuz. P1'de bundan sonraki hiçbir şey bu kısma bağlı değildir.

$D$ ve $E$ düzlemin açık kümeleri olsun. $T : D \to E$, tersi $S : E \to D$ olan bir bire bir örten dönüşüm olsun. $S(u, v) = (x(u, v), y(u, v))$ yazın ve $T$ ile $S$'nin sürekli kısmi türevleri olduğunu varsayın. $S$'nin Jacobi determinantı şudur:
$$ J_S(u, v) = \frac{\partial x}{\partial u} \frac{\partial y}{\partial v} - \frac{\partial x}{\partial v} \frac{\partial y}{\partial u} . $$
Bir noktanın yakınında $S$ doğrusal bir dönüşüme yakındır ve kenarları $du$ ile $dv$ olan küçük bir dikdörtgeni, alanı $|J_S(u, v)| \, du \, dv$ olan, neredeyse bir paralelkenara götürür.

::: theorem thm:jd-change-of-variables (Düzlemde değişken değiştirme)
$(X, Y)$ ikilisinin ortak yoğunluğu $f$ olsun ve $f$, $D$'nin dışında 0 olsun. $T$ ve $S$ yukarıdaki gibi olsun. O zaman $(U, V) = T(X, Y)$ ikilisinin ortak yoğunluğu şudur:
$$ g(u, v) = f\big(S(u, v)\big) \, |J_S(u, v)| \quad \text{şu durumda: } (u, v) \in E , \qquad g = 0 \text{ şu kümenin dışında: } E . $$
:::

::: proof
N2'nin Bölüm 11'i, $B \subseteq E$ bölgeleri için $\iint_{S(B)} f(x, y) \, dx \, dy = \iint_B f(S(u, v)) \, |J_S(u, v)| \, du \, dv$ değişken değiştirme formülünü ispatlar. $B$ bir dikdörtgen olsun. $\{(U, V) \in B\} = \{(X, Y) \in S(B)\}$ olduğundan şu bulunur:
$$ \mathbb{P}\big((U, V) \in B\big) = \iint_{S(B)} f = \iint_B g , $$
Bu, $g$ için @def:joint-density tanımıdır.
:::

::: lean thm:jd-change-of-variables
:::

Doğrusal dönüşümler için tek değişkenli analiz yeterlidir. $U = X + cY$, $V = Y$ kayma dönüşümünü alın. Tersi $S(u, v) = (u - cv, v)$ ve $J_S = 1$'dir. Sabit bir $y$ için iç integralde $x = s - cy$ yazın:
$$ \mathbb{P}(U \le u, V \le v) = \int_{-\infty}^{v} \int_{-\infty}^{u - cy} f(x, y) \, dx \, dy = \int_{-\infty}^{v} \int_{-\infty}^{u} f(s - cy, y) \, ds \, dy . $$
Yani $(U, V)$ ikilisinin ortak yoğunluğu $f(u - cv, v)$'dir, teoremin söylediği gibi. Ölçek değişimleri ve $X$ ile $Y$'nin yer değiştirmesi de aynı biçimde işler. Tersinir her $2 \times 2$ matris bu tür temel dönüşümlerin çarpımıdır (A1) ve $|J|$ çarpanları determinantlar gibi çarpılır.

Kutupsal koordinatlar için $D$, $\{(x, 0) : x \ge 0\}$ yarı doğrusu çıkarılmış düzlem olsun. $E = (0, \infty) \times (0, 2\pi)$ ve $S(r, \theta) = (r \cos\theta, r \sin\theta)$ olsun. O zaman şu bulunur:
$$ J_S(r, \theta) = \cos\theta \cdot r \cos\theta - (-r \sin\theta) \cdot \sin\theta = r . $$
Burada çarpan temel geometriyle kontrol edilebilir. $\{r_1 < r \le r_2, \ \theta_1 < \theta \le \theta_2\}$ kümesi, alanı $\frac12 (\theta_2 - \theta_1)(r_2^2 - r_1^2) = \int_{\theta_1}^{\theta_2} \int_{r_1}^{r_2} r \, dr \, d\theta$ olan bir halka parçasıdır. Çıkardığımız yarı doğru bir doğrudur, bu yüzden olasılığı 0'dır.

::: example ex:jd-polar-normal (Çözümlü bir örnek: kutupsal koordinatlarda ok)
$X$ ve $Y$ bağımsız ve standart normal olsun, ortak yoğunlukları $f(x, y) = \frac{1}{2\pi} e^{-(x^2 + y^2)/2}$ olsun. $(R, \Theta)$, $(X, Y)$ noktasının kutupsal koordinatları olsun. @thm:jd-change-of-variables gereğince ortak yoğunlukları şudur:
$$ g(r, \theta) = \frac{1}{2\pi} e^{-r^2/2} \cdot r = \frac{1}{2\pi} \cdot r e^{-r^2/2} , \qquad r > 0 , \ 0 < \theta < 2\pi . $$
Yoğunluk çarpanlarına ayrılır, bu yüzden @thm:independence-product-density gereğince $R$ ve $\Theta$ bağımsızdır, $\Theta$, $(0, 2\pi)$ üzerinde düzgündür ve $R$'nin yoğunluğu $r e^{-r^2/2}$'dir. Ok, $r$ uzaklığı içine şu olasılıkla saplanır:
$$ \mathbb{P}(R \le r) = \int_0^r s e^{-s^2/2} \, ds = 1 - e^{-r^2/2} . $$
$r = 1$ için bu $0.39$, $r = 2$ için $0.86$'dır. Ayrıca $\mathbb{P}(R^2 > t) = e^{-t/2}$ olduğundan $R^2 = X^2 + Y^2$, hızı $\frac12$ olan üstel dağılıma sahiptir.
:::

Örnek tersine de işler. 1958'de George Box ve Mervin Muller bunu, düzgün rastgele sayılardan normal rastgele sayılar üretmek için kullandı [@boxmuller1958]. $U_1$ ve $U_2$ bağımsız ve $(0, 1)$ üzerinde düzgün olsun. $R = \sqrt{-2 \log U_1}$ ve $\Theta = 2\pi U_2$ alın. O zaman $\mathbb{P}(R > r) = \mathbb{P}(U_1 < e^{-r^2/2}) = e^{-r^2/2}$ olur, yani $R$'nin yoğunluğu $r e^{-r^2/2}$'dir ve $\Theta$, $(0, 2\pi)$ üzerinde düzgündür. Örnek gereğince $X = R \cos\Theta$ ve $Y = R \sin\Theta$ iki bağımsız standart normal değişkendir. @fig:jd-polar-normal içindeki resim böyle ikilileri gösteriyor. Bölüm 13 bu yöntemi simülasyon için kullanır.

::: figure fig:jd-polar-normal {fig=p1-polar-normal width=1}
Kutupsal biçimde iki bağımsız normal değişken. (a) Box ve Muller yöntemiyle üretilen 400 ikili, $r = 1$ ve $r = 2$ çemberleri ve bir noktanın kutupsal koordinatlarıyla. Açı düzgündür, bu yüzden bulut her yönde aynı görünür. (b) 400 $R$ uzaklığının histogramı ve $r e^{-r^2/2}$ yoğunluğu.
:::

## Bertrand paradoksu

Şimdi @fig:jd-bertrand-chords içindeki kirişlere dönelim. Çember birim çember olsun. Merkezden $d \in [0, 1)$ uzaklıktaki bir kirişin uzunluğu $2\sqrt{1 - d^2}$'dir, çünkü kirişin yarısı, $d$ uzaklığı ve bir yarıçap bir dik üçgen oluşturur. İçine çizilen eşkenar üçgenin kenarı $\sqrt3$'tür ve $2\sqrt{1 - d^2} > \sqrt3$ eşitsizliği ancak ve ancak $d < \frac12$ ise geçerlidir. Yani her modelde kirişin merkeze uzaklığının $\frac12$'den küçük olma olasılığını bulmamız gerekir.

1. İki uç nokta. Uç noktaların açıları $A$ ve $B$ olsun, bağımsız ve $[0, 2\pi)$ üzerinde düzgün olsunlar. $A$'dan $B$'ye saat yönünün tersine $[0, 2\pi)$ içinde sayılan $\Delta$ açısı düzgündür: $A$'nın her sabit değeri için düzgündür ve $A$, $B$'den bağımsızdır. Kirişin uzunluğu $2 \sin(\Delta / 2)$'dir. Bu uzunluk ancak ve ancak $\Delta / 2 \in (\frac{\pi}{3}, \frac{2\pi}{3})$ ise $\sqrt3$'ten büyüktür. Bu, $\Delta$ için uzunluğu $\frac{2\pi}{3}$ olan bir aralıktır. Olasılık $\frac13$'tür.
2. Bir yarıçap üzerinde uzaklık. Düzgün bir yön seçin ve bu yöndeki yarıçap üzerinde $[0, 1]$ üzerinde düzgün bir $d$ uzaklığı seçin. O noktada yarıçapa dik olan kirişi alın. O zaman $\mathbb{P}(d < \frac12) = \frac12$.
3. Bir orta nokta. Daire içinde düzgün bir $M$ noktası seçin ve orta noktası $M$ olan kirişi alın. Kirişin merkeze uzaklığı $|M|$'dir ve $|M| < \frac12$, $M$'nin yarıçapı $\frac12$ olan dairenin içinde olması demektir. Olasılık alanların oranıdır: $\frac{\pi/4}{\pi} = \frac14$.

Üç cevap da, üç farklı deney için doğrudur. `examples/P1/bertrand` paketi kirişleri üç yöntemle çizer. İkincisi şöyledir:

```go file=examples/P1/bertrand/bertrand.go region=radius
d := r.Float64() // the distance of the chord from the centre
return 2 * math.Sqrt(1-d*d)
```

Her model için $10^6$ kirişle, uzun kirişlerin oranları ve ortalama uzunluklar şöyledir:

| model | uzun kirişler | tam değer | ortalama uzunluk | tam değer |
|---|---|---|---|---|
| iki uç nokta | 0.3336 | $\frac13$ | 1.2730 | $4/\pi \approx 1.2732$ |
| yarıçap üzerinde uzaklık | 0.4991 | $\frac12$ | 1.5699 | $\pi/2 \approx 1.5708$ |
| dairede orta nokta | 0.2500 | $\frac14$ | 1.3333 | $\frac43$ |

Her oran, bağımsız göstergelerin ortalaması için @ex:jd-sample-mean örneğinin öngördüğü gibi, tam değerinin $\sqrt{p(1 - p)/10^6} \le 0.0005$ olan iki standart sapması içindedir. Tam ortalama uzunluklar @thm:lotus teoreminden gelir.

Hangi model doğrudur? Bertrand için hiçbiri. 1973'te Edwin Jaynes, yerdeki bir çembere atılan uzun çubuklara baktı [@jaynes1973]. Çember biraz kaydırılsa ya da ölçeklense cevap değişmemelidir. Yalnızca ikinci model bu özelliğe sahiptir ve onun atışları yaklaşık $\frac12$ verdi.

::: pitfall pit:jd-uniform-depends-on-coordinates (Hangi koordinatlarda düzgün?)
“Düzgün” sözcüğünün anlamı yalnızca verilmiş bir koordinat takımı için vardır. Kutupsal koordinatlarında $R$, $(0, 1)$ üzerinde düzgün ve $\Theta$, $(0, 2\pi)$ üzerinde düzgün olan bir nokta, daire içinde düzgün değildir. Bu tür noktaların yarısı, yarıçapı $\frac12$ olan ve alanın dörtte birini kaplayan dairenin içindedir. Bertrand'ın ikinci ve üçüncü modelleri bu bakımdan ayrılır: ikinci modelde kirişin uzaklığı düzgündür, üçüncü modelde alan düzgündür.
:::

::: check chk:jd-change-of-variables
1. $(X, Y)$ noktası birim dairede düzgündür. $R = \sqrt{X^2 + Y^2}$ için $\mathbb{P}(R \le r)$ değerini ve $R$'nin yoğunluğunu bulun.
2. $X$ ve $Y$ bağımsız ve standart normal olan ok için $\mathbb{P}(X^2 + Y^2 > 4)$ ve $\mathbb{P}(Y > 0, \ X^2 + Y^2 \le 1)$ değerlerini bulun.
3. İki uç nokta modelinde kirişin yarıçaptan uzun olma olasılığını bulun.
:::
