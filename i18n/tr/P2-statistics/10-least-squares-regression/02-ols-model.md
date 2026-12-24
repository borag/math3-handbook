---
title: Doğrusal model
source: content/P2-statistics/10-least-squares-regression/02-ols-model.md
source_hash: "2d0fe0d0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Tek girdili tek bir doğru, çoğu veri için çok küçüktür. Bir balığın ağırlığı boyuna ve yaşına bağlıdır. Bir dairenin fiyatı alanına, katına ve semtine bağlıdır. Matrisler bütün bu durumları aynı anda ele alır. Bu kısımdaki model doğruyu, polinomları, grupları ve bunların bileşimlerini içerir. Bölümün geri kalanı hepsini tek bir formül takımıyla işler.

## Matris biçiminde model

::: definition def:ols-linear-model (Doğrusal regresyon modeli)
$X$, rankı $p$ olan ve $p < n$ koşulunu sağlayan, bilinen bir $n \times p$ matrisi olsun. $\mathbb{R}^n$ içindeki $\mathbf{Y}$ rastgele vektörünün şunu sağladığını söyleyen modele **doğrusal regresyon modeli** (linear regression model) denir:
$$ \mathbf{Y} = X\boldsymbol{\beta} + \boldsymbol{\varepsilon} , \qquad E\boldsymbol{\varepsilon} = \mathbf{0} , \qquad \operatorname{Cov}\boldsymbol{\varepsilon} = \sigma^2 I_n , $$
Burada $\boldsymbol{\beta} \in \mathbb{R}^p$ ve $\sigma^2 > 0$ bilinmeyen parametrelerdir. Buna ek olarak $\boldsymbol{\varepsilon} \sim \mathcal{N}_n(\mathbf{0}, \sigma^2 I_n)$ ise modelin hataları normaldir.
:::

::: lean def:ols-linear-model
:::

$\operatorname{Cov}\boldsymbol{\varepsilon} = \sigma^2 I_n$ koşulu, “eşit varyanslar ve korelasyonsuzluk” ifadesinin matris biçimidir (bkz. [[covariance-matrix|kovaryans matrisi]]). Modelin $i$. satırı $Y_i = \mathbf{x}_i^{\mathsf T}\boldsymbol{\beta} + \varepsilon_i$ biçiminde okunur. Burada $\mathbf{x}_i^{\mathsf T}$, $X$'in $i$. satırıdır. Yani $Y_i$'nin beklenen değeri, $i$. satırdaki sayıların bir doğrusal bileşimidir ve ağırlıklar $\beta_1, \dots, \beta_p$ her satır için aynıdır.

::: definition def:ols-design-matrix (Tasarım matrisi)
@def:ols-linear-model içindeki $X$ matrisine **tasarım matrisi** (design matrix) denir. Sütunları regresörlerdir. Satırları $\mathbf{x}_1^{\mathsf T}, \dots, \mathbf{x}_n^{\mathsf T}$, $n$ gözlemi tanımlar. Birlerden oluşan bir sütun sabit terim sütunudur ve katsayısı sabit terimdir.
:::

::: lean def:ols-design-matrix
:::

@sec:ols-line içindeki basit model için $p = 2$ olur ve tasarım matrisinin satırları $(1, x_i)$ biçimindedir. O zaman $\operatorname{rank} X = p$ koşulu, $x_i$ değerlerinin hepsinin eşit olmadığını söyler. Genel olarak hiçbir sütunun diğerlerinin bir bileşimi olmadığını söyler. Bu koşul olmazsa iki farklı $\boldsymbol{\beta}$ vektörü aynı $X\boldsymbol{\beta}$ ortalamasını verir ve veri onları birbirinden ayıramaz.

Doğrusal sözcüğü regresörlere değil, parametrelere işaret eder. $X$'in sütunları girdilerin bilinen herhangi bir fonksiyonu olabilir: $x^2$, $\ln x$, $\sin x$ ya da iki girdinin çarpımı. Model doğrusaldır, çünkü ortalama $\boldsymbol{\beta}$'ya göre doğrusaldır.

## Polinom terimleri

Bir kez bükülen bir eğriye çoğu zaman bir parabol uydurulabilir. Tasarım matrisi üçüncü bir sütun kazanır: satırlar $(1, x_i, x_i^2)$ olur ve model $Y_i = \beta_0 + \beta_1 x_i + \beta_2 x_i^2 + \varepsilon_i$ biçimindedir.

::: example ex:ols-anscombe-two (Doğrunun kaçırdığı bir eğri)
Anscombe'un [@anscombe1973] dört veri kümesinden ikincisinde $x = 4, 5, \dots, 14$ değerleri belli bir sırayla verilir ve $y$ değerleri pürüzsüz bir kemer üzerindedir. En küçük kareler doğrusu $y = 3.00 + 0.500x$ olur. Bu doğrunun hataları ortada pozitif, iki uçta negatiftir. En küçük kareler parabolü şudur:
$$ y = -5.9957 + 2.7808x - 0.12671x^2 , $$
Bu parabolün hatalarının hepsi büyüklük olarak $0.003$'ten küçüktür. Veri, iki ondalığa yuvarlanmış olarak bir parabolün üzerindedir.
:::

@fig:ols-residual-plot böyle bir eğrinin nasıl bulunacağını gösteriyor. Uyumun hatalarını $x$'e karşı çizin; bu bir artık grafiğidir. Model doğruysa hatalar 0 çevresinde bir örüntü olmadan dağılır. Grafikteki bir kemer, ortalamanın bir doğru olmadığını söyler ve kare terimi bu kemeri ortadan kaldırır.

::: figure fig:ols-residual-plot {fig=p2-ols-residual-plot width=0.8}
Anscombe'un ikinci veri kümesi. (a) Veri, en küçük kareler doğrusu ve en küçük kareler parabolü. (b) Doğrunun hataları bir kemer oluşturur. (c) Parabolün hatalarının hepsi 0'a yakındır.
:::

## Gösterge sütunları ve etkileşimler

Bir regresör bir grubu işaretleyebilir. Bir gruptaki gözlemler için elemanı 1, diğerleri için 0 olan sütuna **gösterge regresörü** (indicator regressor) denir. Katsayısı, diğer regresörler sabit tutulduğunda grubun ortalaması ile diğerlerinin ortalaması arasındaki farktır.

::: example ex:ols-indicator (İki grup bir regresyon olarak)
Ayşe altı fide yetiştiriyor: üçü gübresiz, boyları 4, 5 ve 6 cm. Üçü gübreli, boyları 7, 8 ve 9 cm. Gübreli fide için $d_i = 1$, diğerleri için $d_i = 0$ olsun ve $Y_i = \beta_0 + \beta_1 d_i + \varepsilon_i$ modelini uydurun. $n = 6$ bitkiden $n_1 = 3$ tanesi gübreli olduğu için şu bulunur:
$$ X^{\mathsf T}X = \begin{bmatrix} 6 & 3 \\ 3 & 3 \end{bmatrix} , \qquad X^{\mathsf T}\mathbf{y} = \begin{bmatrix} 39 \\ 24 \end{bmatrix} , $$
Normal denklemler $\hat\beta_0 = 5$ ve $\hat\beta_1 = 3$ verir. Sabit terim gübresiz bitkilerin ortalamasıdır, eğim ise iki ortalamanın farkıdır. Tek göstergeli bir regresyon iki grubu karşılaştırır.
:::

Daha fazla grup varsa, biri hariç her grup için bir gösterge kullanın; hariç tutulan grup referans gruptur. O zaman her katsayı, bir grup ile referans grup arasındaki farktır. Bölüm 11 varyans analizine bu bakışı geliştirir.

Bir etkileşim, bir regresörün etkisinin bir başkasına bağlı olmasını sağlar. $x$ ve $d$ girdileri için şu modelde $x_i d_i$ sütunu vardır:
$$ Y_i = \beta_0 + \beta_1 x_i + \beta_2 d_i + \beta_3 x_i d_i + \varepsilon_i $$
$d = 0$ grubunda doğru $\beta_0 + \beta_1 x$, $d = 1$ grubunda ise $(\beta_0 + \beta_2) + (\beta_1 + \beta_3)x$ olur. Yani $\beta_3$ iki eğimin farkıdır. Bu modeli uydurmak, her grubu ayrı ayrı uydurmakla aynı doğruları verir, ama iki gruptan tek bir $\sigma^2$ kestirimi elde edilir.

::: example ex:ols-interaction (Farklı eğimli iki doğru)
Kenji bir bitkinin büyümesini iki tür toprakta $x = 15, 20, 25$ °C sıcaklıklarında ölçüyor; her toprakta her sıcaklık için bir bitki var. Tasarım matrisinin altı satırı vardır. $d = 0$ toprağının üç satırı $(1, x, 0, 0)$, $d = 1$ olan üç satırı $(1, x, 1, x)$ biçimindedir. Rankı 4'tür, çünkü ilk iki sütun ve son iki sütun, üç farklı noktadan geçen birer doğru verir.
:::

::: pitfall pit:ols-dummy-trap (Bir gösterge fazla)
Bir sabit terim ve $k$ grup varsa $k$ gösterge kullanmayın. Her satırda tek bir gösterge 1'e eşittir, bu yüzden $k$ gösterge sütunu toplanınca sabit terim sütununu verir. O zaman $X$'in rankı $p$'den küçük olur ve katsayılar belirlenemez. $k - 1$ gösterge kullanın ya da sabit terimi atın.
:::

::: check chk:ols-model
1. $x = -1, 0, 1, 2$ için $Y_i = \beta_0 + \beta_1 x_i + \beta_2 x_i^2 + \varepsilon_i$ modelinin tasarım matrisini yazın. Rankı kaçtır?
2. @ex:ols-indicator içinde altı bitkinin uyum değerleri nedir?
3. $Y_i = \beta_0 e^{\beta_1 x_i} + \varepsilon_i$ modeli bir doğrusal regresyon modeli midir? $Y_i = \beta_0 + \beta_1 e^{x_i} + \varepsilon_i$ modeli midir?
:::
