---
title: "Üç Laplasyen"
source: content/C5-data-analysis/09-spectral-clustering/03-spc-laplacians.md
source_hash: "e3aaf32c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

A1, ağırlıksız bir çizgenin $D - A$ Laplasyenini tanımladı (@def:graph-laplacian). Ağırlıklar varsa $A$ yerine $W$ koyarız. Bunun normalleştirilmiş iki biçimi, @sec:spc-algorithm kısmının yöntemini ve @sec:spc-cheeger kısmının sınırını verir.

::: definition def:spc-normalized-laplacian (Normalleştirilmiş Laplasyenler)
$W$, bütün dereceleri pozitif olan bir benzerlik çizgesi olsun. Laplasyeni $L = D - W$'dir. Bu çizge için **normalleştirilmiş Laplasyen** (normalized Laplacian) ve **rastgele yürüyüş Laplasyeni** (random walk Laplacian) şunlardır:
$$ L_{\mathrm{sym}} = D^{-1/2} L D^{-1/2} = I - D^{-1/2} W D^{-1/2}, \qquad L_{\mathrm{rw}} = D^{-1} L = I - D^{-1} W . $$
:::

::: lean def:spc-normalized-laplacian
:::

$L$ ve $L_{\mathrm{sym}}$ simetriktir. $L_{\mathrm{rw}}$ genel olarak simetrik değildir. $P = D^{-1} W$ matrisinin elemanları negatif değildir ve satırlarının toplamı 1'dir, dolayısıyla $P^{\mathsf T}$ devriği @def:stochastic-matrix anlamında stokastiktir. $P$, rastgele yürüyen birini $i$'den $j$'ye $w_{ij} / d_i$ olasılığıyla götürür ve $L_{\mathrm{rw}} = I - P$'dir. $d$-düzenli bir çizgede olduğu gibi bütün dereceler $d$'ye eşitse $L_{\mathrm{sym}} = L_{\mathrm{rw}} = L / d$ olur.

::: proposition prop:spc-quadratic-forms (Kuadratik formlar)
Her $f \in \mathbb{R}^n$ için
$$ f^{\mathsf T} L f = \frac12 \sum_{i, j = 1}^n w_{ij} (f_i - f_j)^2, \qquad f^{\mathsf T} L_{\mathrm{sym}} f = \frac12 \sum_{i, j = 1}^n w_{ij} \Big( \frac{f_i}{\sqrt{d_i}} - \frac{f_j}{\sqrt{d_j}} \Big)^2 . $$
:::

::: proof
$f^{\mathsf T} L f = \sum_i d_i f_i^2 - \sum_{i, j} w_{ij} f_i f_j$ yazın. $d_i = \sum_j w_{ij}$ ve $W$ simetrik olduğundan $\sum_i d_i f_i^2 = \sum_{i, j} w_{ij} f_i^2 = \sum_{i, j} w_{ij} f_j^2$'dir. Demek ki
$$ f^{\mathsf T} L f = \frac12 \sum_{i, j} w_{ij} \big( f_i^2 - 2 f_i f_j + f_j^2 \big) = \frac12 \sum_{i, j} w_{ij} (f_i - f_j)^2 . $$
İkinci form için $g = D^{-1/2} f$ ile $f^{\mathsf T} L_{\mathrm{sym}} f = g^{\mathsf T} L g$'dir ve birinci form $g$'ye uygulanır.
:::

::: lean prop:spc-quadratic-forms
:::

Çift toplamda her çift iki kez görünür, dolayısıyla birinci form $\sum_{i < j} w_{ij} (f_i - f_j)^2$'ye de eşittir. Ağırlıksız bir çizge için bu, @prop:laplacian-form önermesindeki formdur. $f$, her ağır ayrıtın iki ucunda yakın değerler aldığında form küçüktür.

## Spektrumlar

::: theorem thm:spc-laplacians (Üç Laplasyenin özellikleri)
$W$, bütün dereceleri pozitif olan bir benzerlik çizgesi olsun.

1. $L$ ve $L_{\mathrm{sym}}$ pozitif yarı tanımlıdır.
2. $\lambda \in \mathbb{R}$ ve $u \ne 0$ için şunlar denktir: $L_{\mathrm{rw}} u = \lambda u$; $L_{\mathrm{sym}} (D^{1/2} u) = \lambda D^{1/2} u$; $L u = \lambda D u$. Demek ki $L_{\mathrm{rw}}$'nin özdeğerleri $L_{\mathrm{sym}}$'ninkilerdir ve hepsi gerçektir, hiçbiri negatif değildir.
3. $L \mathbf{1} = 0$, $L_{\mathrm{rw}} \mathbf{1} = 0$ ve $L_{\mathrm{sym}} D^{1/2} \mathbf{1} = 0$'dır.
4. Çizgenin bağlantılı bileşenleri $A_1, \dots, A_k$ olsun. O zaman 0, üç matrisin her birinin katlılığı $k$ olan bir özdeğeridir. $L$'nin ve $L_{\mathrm{rw}}$'nin sıfır uzayını $\mathbf{1}_{A_1}, \dots, \mathbf{1}_{A_k}$ gösterge vektörleri, $L_{\mathrm{sym}}$'ninkini ise $D^{1/2} \mathbf{1}_{A_1}, \dots, D^{1/2} \mathbf{1}_{A_k}$ gerer.
:::

::: proof
İki form da negatif olmayan terimlerin toplamı olduğundan madde 1, @prop:spc-quadratic-forms önermesinden çıkar.

Madde 2 için $L_{\mathrm{rw}} u = \lambda u$'yu tersinir $D$ matrisiyle çarparak $L u = \lambda D u$'yu elde edin. $u = D^{-1/2} v$ koyun ve $D^{-1/2}$ ile çarparak $D^{-1/2} L D^{-1/2} v = \lambda v$'yi elde edin. Her adım geri çevrilebilir. Demek ki $L_{\mathrm{rw}} = D^{-1/2} L_{\mathrm{sym}} D^{1/2}$, $L_{\mathrm{sym}}$'ye benzerdir ve özdeğerleri aynıdır; bunlar madde 1 gereğince gerçektir ve negatif değildir.

Madde 3 için $L \mathbf{1}$'in $i$. satırı $d_i - \sum_j w_{ij} = 0$'dır. O zaman $L_{\mathrm{rw}} \mathbf{1} = D^{-1} L \mathbf{1} = 0$ olur ve $u = \mathbf{1}$ ile madde 2 üçüncü iddiayı verir.

Madde 4 için $L f = 0$ olsun. O zaman $0 = f^{\mathsf T} L f = \frac12 \sum_{i, j} w_{ij} (f_i - f_j)^2$'dir, dolayısıyla $w_{ij} > 0$ olan her yerde $f_i = f_j$ olur. Bir yol boyunca değer aynı kalır, dolayısıyla $f$ her bileşende sabittir ve $\mathbf{1}_{A_m}$'lerin bir doğrusal bileşimidir. Tersine, her $\mathbf{1}_{A_m}$ için her ayrıtta $(f_i - f_j)^2 = 0$'dır ve $f^{\mathsf T} L f = 0$ olan pozitif yarı tanımlı bir matris için $L f = 0$'dır. $k$ gösterge vektörünün destekleri ayrıktır, dolayısıyla bu vektörler bağımsızdır. $L$ simetrik olduğundan 0'ın katlılığı, sıfır uzayının $k$ olan boyutudur. Madde 2 bu sıfır uzayını $L_{\mathrm{rw}}$'ye aynı vektörlerle, $L_{\mathrm{sym}}$'ye ise $D^{1/2}$ üzerinden taşır. $L_{\mathrm{rw}}$ matrisi simetrik $L_{\mathrm{sym}}$'ye benzerdir, dolayısıyla köşegenleştirilebilirdir ve 0'ın onun için katlılığı da $k$'dir.
:::

::: lean thm:spc-laplacians
:::

Madde 4, @thm:laplacian-components teoreminin ağırlıklı biçimidir. Bütün bölümün arkasındaki olgudur: hiçbir ayrıt grupları birleştirmediğinde sıfır uzayı grupları bilir.

Özdeğerleri en küçüğünden başlayarak numaralandırırız: $0 = \lambda_1 \le \lambda_2 \le \dots \le \lambda_n$. $\lambda_j$ sayısı her zaman adı verilen bir matrise aittir. Madde 2 gereğince $D^{1/2} \mathbf{1}$, $L_{\mathrm{sym}}$'nin $\lambda_1 = 0$ için bir özvektörüdür. Minimaks ilkesi (@thm:man-courant-fischer), $\lambda_2(L_{\mathrm{sym}})$'yi, $D^{1/2} \mathbf{1}$'e ortogonal olan $v \ne 0$ vektörleri üzerinde $v^{\mathsf T} L_{\mathrm{sym}} v / v^{\mathsf T} v$'nin en küçük değeri olarak verir. $v = D^{1/2} g$ koyun. O zaman
$$ \lambda_2(L_{\mathrm{sym}}) = \min \Big\{ R(g) : g \ne 0, \ g^{\mathsf T} D \mathbf{1} = 0 \Big\}, \qquad R(g) = \frac{g^{\mathsf T} L g}{g^{\mathsf T} D g} = \frac{\sum_{i < j} w_{ij} (g_i - g_j)^2}{\sum_i d_i g_i^2} . $$ {#eq:spc-lambda2}

$g^{\mathsf T} D \mathbf{1} = \sum_i d_i g_i = 0$ kısıtı, her köşe derecesiyle sayıldığında $g$'nin ortalamasının 0 olduğunu söyler. Minimuma, $L_{\mathrm{rw}}$'nin $\lambda_2$ için özvektörlerinde ulaşılır. $R(g)$'ye $g$'nin çizge için Rayleigh bölümü deriz.

::: proposition prop:spc-spectrum-range (Spektrumların aralığı)
$L_{\mathrm{sym}}$'nin ve $L_{\mathrm{rw}}$'nin özdeğerleri $[0, 2]$ içindedir. $d_{\max}$ en büyük derece olmak üzere $L$'nin özdeğerleri $[0, 2 d_{\max}]$ içindedir.
:::

::: proof
Gerçek sayılar için $(a - b)^2 \le (a - b)^2 + (a + b)^2 = 2a^2 + 2b^2$'dir. Bunu @prop:spc-quadratic-forms önermesindeki birinci formun her terimine uygulayın:
$$ g^{\mathsf T} L g \le \frac12 \sum_{i, j} w_{ij} (2 g_i^2 + 2 g_j^2) = 2 \sum_i d_i g_i^2 = 2 g^{\mathsf T} D g . $$
Demek ki her $g \ne 0$ için $R(g) \le 2$'dir. Simetrik $L_{\mathrm{sym}}$'nin en büyük özdeğeri, $v^{\mathsf T} L_{\mathrm{sym}} v / v^{\mathsf T} v = R(D^{-1/2} v)$'nin en büyük değeridir (@thm:rayleigh), dolayısıyla en çok 2'dir. Alt sınır @thm:spc-laplacians teoreminin 1. maddesidir ve $L_{\mathrm{rw}}$'nin özdeğerleri aynıdır. $L$ için $g^{\mathsf T} L g \le 2 g^{\mathsf T} D g \le 2 d_{\max} g^{\mathsf T} g$'dir.
:::

::: lean prop:spc-spectrum-range
:::

2 sınırına ancak ve ancak çizgenin bir bileşeni iki parçalı ise ulaşılır (@exr:spc-bipartite). Karate kulübü için $L_{\mathrm{sym}}$'nin özdeğerleri $0$, $0.1323$ ve $0.2870$ ile başlar ve en büyüğü $1.7146$'dır. $L$'nin en büyük özdeğeri $18.1367$, $2 \cdot 17 = 34$ sınırının çok altındadır. Kulüpte dereceler 1'den 17'ye kadar değiştiğinden $L$ ile $L_{\mathrm{sym}}$'nin özdeğerleri farklıdır.

## Spektrum grupları sayar

Hiçbir ayrıt grupları birleştirmediğinde sıfır olan özdeğerlerin sayısı grupların sayısıdır. @sec:spc-perturbation kısmı, az sayıda hafif ayrıt grupları birleştirdiğinde özdeğerlerin biraz hareket ettiğini gösterir. Demek ki $k$ küçük özdeğeri ve sonra bir sıçraması olan bir spektrum $k$ grup düşündürür. @fig:spc-spectrum bunu üç gruptaki 150 simüle nokta üzerinde gösterir.

::: figure fig:spc-spectrum {fig=c5-spc-spectrum width=0.95}
$(0, 0)$, $(4, 0)$ ve $(2, 3.4)$ noktalarının her birinin çevresinde 50 tane olmak üzere, standart sapması 0.7 olan 150 simüle nokta (tohum 20261902) üzerindeki Gauss çizgesi için $L_{\mathrm{sym}}$'nin en küçük altı özdeğeri, $\sigma$'nın dört değeri için. $\sigma = 0.7$ için özdeğerler $0$, $0.0025$, $0.0099$ ve sonra $0.4600$'dır. $\sigma = 2$ için üçüncüsü $0.3972$, dördüncüsü $0.9049$'dur, dolayısıyla sıçrama daha küçüktür.
:::

Küçük bir $\sigma$ gruplar arasında zayıf ayrıtlar verir ve $\lambda_3$'ten sonraki boşluk açıktır. Büyük bir $\sigma$ grupları daha güçlü birleştirir, $\lambda_2$ ve $\lambda_3$ yükselir. $k$'yi en büyük $\lambda_{k + 1} - \lambda_k$ sıçramasının yeri olarak seçmek özdeğer boşluğu kuralıdır. Bu kural, buradaki gibi birbirinden iyi ayrılmış gruplarda işe yarar; özdeğerleri 10'da açık bir sıçrama olmadan yükselen rakamlarda ise başarısız olur (@sec:spc-algorithm).

::: check chk:spc-laplacians
1. $L_{\mathrm{rw}} = D^{-1/2} L_{\mathrm{sym}} D^{1/2}$ olduğunu gösterin.
2. Bir çizgenin üç bileşeni vardır. $L_{\mathrm{sym}}$'nin sıfır uzayının boyutu nedir ve @thm:spc-laplacians bu uzayın hangi tabanını verir?
3. Bağlantılı bir çizge için neden $\lambda_2(L_{\mathrm{sym}}) > 0$'dır?
:::
