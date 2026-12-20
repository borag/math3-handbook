---
title: Vektör alanları ve akış çizgileri
source: content/N2-multivariable-calculus/12-line-integrals/01-li-fields.md
source_hash: "73ba0ab1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir hava durumu haritası rüzgârı küçük oklarla gösterir. Her yerde ok, rüzgârın estiği yönü gösterir ve okun uzunluğu hızı gösterir. Harita, bir bölgenin her noktasına bir vektör veren bir fonksiyondur. Kütle çekimi kuvvetleri, bir borudaki su akışı ve bir sıcaklığın gradyanı da aynı türden fonksiyonlardır.

## Vektör alanları

::: definition def:vector-field (Vektör alanı)
$U$, $\mathbb{R}^n$ içinde bir açık küme olsun. $U$ üzerinde bir **vektör alanı** (vector field), bir $\mathbf{F} \colon U \to \mathbb{R}^n$ dönüşümüdür. $\mathbf{F}$ dönüşümü sürekli ya da $C^1$ sınıfından ise vektör alanına da sürekli ya da $C^1$ sınıfından denir.
:::

::: lean def:vector-field
:::

Bir vektör alanını okları ile çizeriz: bir $\mathbf{p}$ noktasında, $\mathbf{F}(\mathbf{p})$ vektörünü kuyruğu $\mathbf{p}$ noktasında olacak biçimde çizeriz. Gerçek bir alanın okları çoğu zaman resim için çok uzundur. Bu yüzden bütün resim için sabit bir $c > 0$ çarpanıyla $c \, \mathbf{F}(\mathbf{p})$ çizeriz. Düzlemde $\mathbf{F} = (P, Q)$ yazarız; burada $P, Q \colon U \to \mathbb{R}$ iki fonksiyondur. Uzayda $\mathbf{F} = (P, Q, R)$ yazarız.

Bir vektör alanı ile $U \to \mathbb{R}^n$ dönüşümü aynı şeydir. Sözcükler, dönüşümü nasıl düşündüğümüzü gösterir: dönüşüm bir noktayı bir noktaya gönderir, vektör alanı ise her noktaya bir ok bağlar.

::: example ex:li-gallery (Düzlemde dört alan)
@fig:li-gallery, $\mathbb{R}^2$ üzerinde dört alan gösteriyor.

1. $\mathbf{F} = (1, \frac12)$ sabit alanının oku, sabit bir rüzgârdaki gibi her noktada aynıdır.
2. $\mathbf{F}(x, y) = (x, y)$ radyal alanı orijinden uzağa doğrudur ve uzunluğu orijine olan uzaklıktır.
3. $\mathbf{F}(x, y) = (-y, x)$ dönme alanı, $(-y, x) \cdot (x, y) = 0$ olduğu için radyal alana ortogonaldir ve uzunluğu onunkiyle aynıdır. Okları, dönen bir tekerleğin noktalarının hızı gibi, orijin etrafında saat yönünün tersine döner.
4. $\mathbf{F}(x, y) = (x, -y)$ alanı $x$ ekseni boyunca dışarı, $y$ ekseni boyunca içeri iter. Bu alan, $f(x, y) = \frac12 (x^2 - y^2)$ fonksiyonunun gradyanıdır.
:::

::: figure fig:li-gallery {fig=n2-vector-field-gallery width=1}
Düzlemin dört vektör alanı. Her biri, $\mathbf{p}$ noktalarından oluşan bir ızgara üzerinde $0.18 \, \mathbf{F}(\mathbf{p})$ okları olarak çizilmiştir. (a) Sabit bir alan. (b) $(x, y)$ radyal alanı. (c) $(-y, x)$ dönme alanı. (d) $(x, -y)$ alanı. Orijinde (b), (c) ve (d) alanları 0'dır ve bir noktayla gösterilmiştir.
:::

Türevlenebilir bir $f \colon U \to \mathbb{R}$ fonksiyonunun gradyanı, $U$ üzerinde bir $\nabla f$ vektör alanıdır. @thm:gradient-steepest gereğince okları $f$'nin en hızlı arttığı yönü gösterir ve @prop:chain-gradient-level-set gereğince $f$'nin düzey kümelerine ortogonaldir. Gradyan alanları @sec:li-gradient ve @sec:li-conservative kısımlarının ana konusudur.

::: example ex:li-gravity (Kütle çekimi alanı)
Uzayın orijininde bulunan bir $M$ kütlesi, $\mathbf{x} \ne \mathbf{0}$ noktasındaki bir $m$ kütlesini
$$ \mathbf{F}(\mathbf{x}) = -\frac{G M m}{\lVert \mathbf{x} \rVert^3} \, \mathbf{x} , $$ {#eq:li-gravity}
kuvvetiyle çeker. Burada $G$ kütle çekimi sabitidir. Bu, $\mathbb{R}^3 \setminus \{ \mathbf{0} \}$ açık kümesi üzerinde $C^1$ sınıfından bir vektör alanıdır. Okları orijine doğrudur ve uzunlukları $GMm / \lVert \mathbf{x} \rVert^2$, uzaklığın karesiyle azalır. $\mathbf{F}(\mathbf{x}) = g(\lVert \mathbf{x} \rVert) \, \mathbf{x} / \lVert \mathbf{x} \rVert$ biçimindeki bir alana merkezî alan denir. Burada $g(r) = -GMm/r^2$'dir.
:::

Vektör veren her kural, @def:vector-field anlamında bir vektör alanı değildir. Birim çemberin birim teğeti çemberin her noktasında bir vektör verir, ama çember açık bir küme değildir ve kural düzlemin öbür noktaları için bir şey söylemez. Dönme alanı bunu genişletir: çember üzerinde $(-y, x)$ birim teğettir.

## Akış çizgileri

Nehre küçük bir mantar bırakın. Mantar akıntıyla birlikte hareket eder, yani her anda hızı, alanın mantarın bulunduğu konumdaki vektörüdür.

::: definition def:flow-line (Akış çizgisi)
$\mathbf{F}$, $U$ üzerinde bir vektör alanı olsun. $\mathbf{F}$'nin bir **akış çizgisi** (flow line), açık bir $I$ aralığı üzerinde $C^1$ sınıfından bir $\boldsymbol{\gamma} \colon I \to U$ eğrisidir ve şu eşitliği sağlar:
$$ \boldsymbol{\gamma}'(t) = \mathbf{F}(\boldsymbol{\gamma}(t)) \quad \text{şu değerlerin her biri için: } t \in I . $$ {#eq:li-flow-line}
Akış çizgilerine integral eğrileri de denir.
:::

Demek ki bir akış çizgisi, bir diferansiyel denklem sisteminin çözümüdür. Düzlemde $\boldsymbol{\gamma} = (x, y)$ ile sistem $x' = P(x, y)$, $y' = Q(x, y)$ olur.

::: example ex:li-flow-rotation (Dönme alanının akış çizgileri)
$\mathbf{F} = (-y, x)$ için sistem $x' = -y$, $y' = x$ olur. $\boldsymbol{\gamma}(t) = (r\cos(t + t_0), \, r\sin(t + t_0))$ eğrisi bu sistemi sağlar, çünkü $x' = -r\sin(t + t_0) = -y$ ve $y' = r\cos(t + t_0) = x$. Demek ki akış çizgileri orijin etrafındaki çemberlerdir ve @fig:li-flow-lines (a) içindeki gibi 1 açısal hızla saat yönünün tersine dolaşılır. $r = 0$ için akış çizgisi, alanın 0 olduğu orijinde kalır.
:::

::: example ex:li-flow-saddle (Bir eyer alanının akış çizgileri)
$\mathbf{F} = (x, -y)$ için sistem $x' = x$, $y' = -y$ olur ve çözümler $x(t) = x_0 e^t$ ve $y(t) = y_0 e^{-t}$'dir. $x(t) \, y(t) = x_0 y_0$ çarpımı sabittir. Bu yüzden her akış çizgisi bir $xy = c$ hiperbolünün bir kolu boyunca, $c = 0$ ise bir yarı eksen boyunca ilerler. Noktalar $y$ ekseni boyunca içeri girer ve $x$ ekseni boyunca dışarı çıkar (@fig:li-flow-lines (b)).
:::

::: figure fig:li-flow-lines {fig=n2-flow-lines width=1}
İki alanın akış çizgileri; alanın okları gri çizilmiştir. (a) Dönme alanında akış çizgileri, saat yönünün tersine dolaşılan çemberlerdir. (b) $(x, -y)$ alanında akış çizgileri, $xy = c$ hiperbollerinin parçaları ve dört yarı eksendir. Ok uçları hareketin yönünü gösterir. Orijinde iki alan da 0'dır ve oradan geçen akış çizgisi orada kalır.
:::

Bir $\nabla f$ gradyan alanının akış çizgileri, $f$'nin en dik çıkış eğrileridir. Böyle bir eğri boyunca zincir kuralına göre $(f \circ \boldsymbol{\gamma})'(t) = \nabla f(\boldsymbol{\gamma}(t)) \cdot \boldsymbol{\gamma}'(t) = \lVert \nabla f(\boldsymbol{\gamma}(t)) \rVert^2 \ge 0$ olur, yani $f$ akış çizgisi boyunca artar. Yağmur, bir tepeden $-\nabla h$ alanının akış çizgileri boyunca aşağı akar; burada $h$ yüksekliktir.

::: remark rem:li-flow-existence (Akış çizgileri var mıdır?)
$C^1$ sınıfından bir alan için her noktadan bir akış çizgisi geçer ve aynı anda aynı noktadan geçen iki akış çizgisi çakışır. Bu, diferansiyel denklemlere ilişkin Picard ve Lindelöf teoremidir ve bu bölümün kapsamı dışındadır. Biz onu kullanmıyoruz: bu bölümde akış çizgileri bir alanı görmemize yardım eder ve her örnekte onları bir formülle buluruz.
:::

::: pitfall pit:li-flow-speed
Bir akış çizgisinin izi de hızı da alandan gelir. $2\mathbf{F}$ alanının akış çizgileri, kümeler olarak $\mathbf{F}$'ninkilerle aynıdır ama iki kat hızlı dolaşılır. Bu yüzden izlerin resmi alanın yönünü gösterir, uzunluğunu göstermez. @fig:li-flow-lines içinde alanın okları uzunluğu gösterir.
:::

::: check chk:li-fields
1. $\mathbf{F}(x, y) = (y, 0)$ alanını çizin ve akış çizgilerini bulun.
2. $\boldsymbol{\gamma}(t) = (e^t, e^{2t})$ eğrisinin $\mathbf{F}(x, y) = (x, 2y)$ alanının bir akış çizgisi olduğunu gösterin. İzi hangi eğri üzerindedir?
3. @ex:li-gallery içindeki dört alandan üçü gradyandır. Her biri için bir fonksiyon bulun.
:::
