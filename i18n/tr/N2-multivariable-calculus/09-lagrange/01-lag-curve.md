---
title: Bir eğri üzerinde ekstremumlar
source: content/N2-multivariable-calculus/09-lagrange/01-lag-curve.md
source_hash: "aea8a36b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 7, bir fonksiyonun açık bir küme üzerindeki en büyük ve en küçük değerlerini buldu. Orada her noktanın etrafında kümenin içinde kalan bir yuvar vardır ve bir uç noktada her yön açıktır, bu yüzden gradyan sıfırdır. Birçok problem ise noktaları bir eğriyle ya da bir yüzeyle sınırlar: hacmi verilmiş en ucuz konserve kutusu, bir yörüngenin güneşe en yakın noktası, verilen bir bütçeyle elde edilen en büyük gelir. O zaman izin verilen noktalar kümesinin içi yoktur ve en iyi noktada gradyan sıfır olmak zorunda değildir.

::: definition def:constrained-extremum (Kısıtlı ekstremum)
$S$, $\mathbb{R}^n$'nin bir alt kümesi olsun, $f$, $S$'yi içeren bir kümede tanımlı gerçek değerli bir fonksiyon olsun ve $\mathbf{a}$, $S$'nin bir noktası olsun. $S \cap B(\mathbf{a}, r)$ içindeki bütün $\mathbf{x}$ için $f(\mathbf{x}) \le f(\mathbf{a})$ olacak biçimde bir $r > 0$ varsa, $f$'nin $\mathbf{a}$ noktasında $S$ üzerinde yerel maksimumu vardır. $S$ üzerinde yerel minimumda bunun yerine $f(\mathbf{x}) \ge f(\mathbf{a})$ olur. İkisine de **kısıtlı ekstremum** (constrained extremum) denir. $S$ kümesi $\{\mathbf{x} : g(\mathbf{x}) = c\}$ ise $g(\mathbf{x}) = c$ eşitliğine kısıt diyoruz.
:::

::: lean def:constrained-extremum
:::

Yerel ve global sözcükleri Bölüm 7'deki anlamlarını korur. $S$ üzerinde global maksimumda $S$'nin bütün $\mathbf{x}$ noktaları için $f(\mathbf{x}) \le f(\mathbf{a})$ olur ve bu nokta $S$ üzerinde aynı zamanda bir yerel maksimumdur.

## Eğrinin bir parametrizasyonu olduğunda

@fig:lag-tangency içindeki $x^2 + y^2 = 2$ çemberi üzerinde $f(x, y) = xy$ fonksiyonunun uç değerlerini bulalım. Çember, $\boldsymbol{\gamma}(t) = (\sqrt2 \cos t, \sqrt2 \sin t)$ dönüşümünün görüntüsüdür ve
$$ f(\boldsymbol{\gamma}(t)) = 2 \cos t \sin t = \sin 2t . $$
Bu, tek değişkenli bir fonksiyondur. En büyük değeri 1, $t = \pi/4$ ve $t = 5\pi/4$ için alınır; bunlar $(1, 1)$ ve $(-1, -1)$ noktalarıdır. En küçük değeri $-1$, $t = 3\pi/4$ ve $t = 7\pi/4$ için alınır; bunlar $(-1, 1)$ ve $(1, -1)$ noktalarıdır.

Bu yöntemin iki zayıf noktası vardır. Çoğu kısıtın basit bir parametrizasyonu yoktur: bunu $x^4 + y^4 = 1$ ya da $x^3 + y^3 - 3xy = 1$ için deneyin. Elimizde bir parametrizasyon olsa bile $f(\boldsymbol{\gamma}(t))$ fonksiyonunun türevine yine ihtiyacımız vardır; zincir kuralı bu türevi $\nabla f$ cinsinden verir. Sıradaki önerme bu son adımı genel olarak, bir kerede atar.

::: proposition prop:lag-curve-velocity (Bir eğri boyunca ekstremumlar)
$U$, $\mathbb{R}^n$'nin açık bir kümesi olsun, $f \colon U \to \mathbb{R}$ türevlenebilir olsun ve $S \subseteq U$ olsun. $f$'nin $\mathbf{a}$ noktasında $S$ üzerinde bir yerel ekstremumu olduğunu varsayalım. $\boldsymbol{\gamma} \colon (-\delta, \delta) \to \mathbb{R}^n$, değerleri $S$ içinde olan, 0'da türevlenebilir ve $\boldsymbol{\gamma}(0) = \mathbf{a}$ koşulunu sağlayan bir eğri olsun. O zaman
$$ \nabla f(\mathbf{a}) \cdot \boldsymbol{\gamma}'(0) = 0 . $$ {#eq:lag-velocity}
:::

::: proof
Yerel maksimum durumunu ele alalım; minimum için $-f$ alınır. $S \cap B(\mathbf{a}, r)$ içindeki $\mathbf{x}$ için $f(\mathbf{x}) \le f(\mathbf{a})$ olacak biçimde bir $r > 0$ seçin. Eğri 0'da süreklidir, bu yüzden $|t| < \eta$ için $\boldsymbol{\gamma}(t)$, $B(\mathbf{a}, r)$ içinde olacak biçimde $(0, \delta)$ aralığında bir $\eta$ vardır. O zaman $\varphi(t) = f(\boldsymbol{\gamma}(t))$ fonksiyonu $|t| < \eta$ için $\varphi(t) \le \varphi(0)$ koşulunu sağlar, yani $\varphi$'nin 0'da bir yerel maksimumu vardır. Zincir kuralına (@thm:chain-rule-rn) göre $\varphi'(0) = \nabla f(\mathbf{a}) \cdot \boldsymbol{\gamma}'(0)$ olur. Tek değişkenli Fermat kuralına (@thm:fermat-extremum) göre $\varphi'(0) = 0$ olur.
:::

::: lean prop:lag-curve-velocity
:::

## Gradyanlar aynı doğru üzerindedir

Şimdi kısıt düzlemde $g(x, y) = c$ olsun ve $g$, $C^1$ sınıfından olsun. $\boldsymbol{\gamma}$, $g = c$ kümesinde $\mathbf{a}$'dan geçen, $\boldsymbol{\gamma}(0) = \mathbf{a}$ ve $\boldsymbol{\gamma}'(0) \ne \mathbf{0}$ olan bir eğri olsun. O zaman bütün $t$ için $g(\boldsymbol{\gamma}(t)) = c$ olur ve zincir kuralından şu elde edilir:
$$ \nabla g(\mathbf{a}) \cdot \boldsymbol{\gamma}'(0) = 0 . $$
Demek ki $\nabla g(\mathbf{a})$, $\boldsymbol{\gamma}'(0)$ teğet vektörüne ortogonaldir; $f$'nin eğri üzerinde $\mathbf{a}$ noktasında bir yerel ekstremumu varsa, @eq:lag-velocity gereğince $\nabla f(\mathbf{a})$ da ona ortogonaldir. Düzlemde sıfırdan farklı bir vektöre ortogonal olan vektörler bir doğru oluşturur. $\nabla g(\mathbf{a}) \ne \mathbf{0}$ ise bu doğruyu $\nabla g(\mathbf{a})$ gerer ve şu sağlanır:
$$ \nabla f(\mathbf{a}) = \lambda \, \nabla g(\mathbf{a}) \quad \text{şu sayılardan biri için: } \lambda . $$

@fig:lag-gradients içindeki resim $f = xy$ ve $g = x^2 + y^2$ için iki durumu gösteriyor. $\mathbf{a} = (1, 1)$ noktasında $\nabla f = (y, x) = (1, 1)$ ve $\nabla g = (2x, 2y) = (2, 2)$ gradyanları aynı doğru üzerindedir ve $\lambda = \tfrac12$ olur. $\mathbf{b} = (\sqrt2, 0)$ noktasında gradyanlar $(0, \sqrt2)$ ve $(2\sqrt2, 0)$ olur ve dik açı yaparlar. Orada $\nabla f$ çember boyunca yönelir; bu yüzden $\mathbf{b}$'den çember üzerinde yukarı doğru gidersek $f$ artar, aşağı doğru gidersek $f$ azalır. Yani $\mathbf{b}$ bir uç nokta değildir. Genel olarak $\nabla f$'nin teğet doğru boyunca olan bileşeni, $f$'nin eğri boyunca hangi yönde arttığını söyler. Bir uç noktada bu bileşen sıfır olmak zorundadır.

::: figure fig:lag-gradients {fig=n2-lagrange-gradients width=0.55}
$f = xy$ ve $g = x^2 + y^2$ fonksiyonlarının $g = 2$ çemberinin iki noktasındaki gradyanları, yarı uzunluklarıyla çizilmiştir. $\mathbf{a} = (1, 1)$ noktasında gradyanlar aynı doğru üzerindedir ve $xy = 1$ düzey eğrisi (kesikli) çembere değer. $\mathbf{b} = (\sqrt2, 0)$ noktasında gradyanlar dik açı yapar ve $\nabla f$ çember boyunca, $f$'nin daha büyük değerlerine doğru yönelir.
:::

Bu akıl yürütme, $g = c$ kümesinde $\mathbf{a}$'dan geçen ve hızı sıfırdan farklı olan bir $\boldsymbol{\gamma}$ eğrisine ihtiyaç duyar. $\nabla g(\mathbf{a}) \ne \mathbf{0}$ olduğunda Bölüm 8'deki kapalı fonksiyon teoremi böyle bir eğri verir: $\mathbf{a}$ yakınında $g = c$ kümesi, $x$'in ya da $y$'nin bir $C^1$ fonksiyonunun grafiğidir (@thm:implicit-function-two-variables). Sonraki kısım bunu $\mathbb{R}^n$ içinde bir ispata dönüştürür.

::: check chk:lag-curve
1. $f(x, y) = x + y$ fonksiyonunun $x^2 + y^2 = 1$ çemberi üzerindeki en büyük ve en küçük değerlerini $(\cos t, \sin t)$ parametrizasyonuyla bulun.
2. Bu çemberin $(1, 0)$ noktasında, $g = x^2 + y^2$ için $\nabla f$ ve $\nabla g$ vektörlerini hesaplayın. Aynı doğru üzerinde midirler? $f$ çember boyunca hangi yönde artar?
:::
