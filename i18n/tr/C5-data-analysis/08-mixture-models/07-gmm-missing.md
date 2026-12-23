---
title: "EM ile eksik değerler"
source: content/C5-data-analysis/08-mixture-models/07-gmm-missing.md
source_hash: "cd441595"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Boşlukları olan bir tabloda örtük değişkenler eksik elemanlardır. @sec:dmx-missing kısmı, Auto MPG'nin eksik 6 beygir gücünü ortalamayla ve bir regresyon doğrusuyla doldurdu. Bu kısım onları EM ile doldurur.

## Model

$(x_i, y_i)$, $i = 1, \dots, n$, beklenen değerleri $\mu_x, \mu_y$ ve kovaryans matrisinin elemanları $\sigma_{xx}, \sigma_{xy}, \sigma_{yy}$ olan iki değişkenli normal bir dağılımdan bağımsız ikililer olsun. Her $x_i$ gözlenir. $y_i$ değeri, bir $O$ kümesindeki $i$'ler için gözlenir; $1 \le m < n$ olmak üzere, öteki $m$ indisin $\mathcal{M}$ kümesindeki $i$'ler için eksiktir. Değerler, @def:dmx-missing-mechanisms tanımındaki gibi, $x$ verildiğinde rastgele eksiktir ve mekanizmanın parametreleri normal dağılımınkilerden ayrıdır. O zaman gözlenen değerlerin olabilirliğini, boşlukların deseni sabitmiş gibi maksimize edebiliriz [@rubin1976].

[[bivariate-normal-distribution|İki değişkenli normal dağılım]], $x$ verildiğinde $y$ için bir doğru verir.
$$ \beta = \frac{\sigma_{xy}}{\sigma_{xx}} , \qquad \tau^2 = \sigma_{yy} - \beta^2 \sigma_{xx} , $$ {#eq:gmm-cond}
ile, $x_i$ verildiğinde $y_i$'nin koşullu dağılımı, beklenen değeri $\mu_y + \beta (x_i - \mu_x)$ ve varyansı $\tau^2$ olan normal dağılımdır.

## İki adım

Tam veri log-olabilirliği $x_i$, $y_i$, $x_i^2$, $x_i y_i$ ve $y_i^2$'nin beş toplamına göre doğrusaldır, bu yüzden E adımı her toplamın yerine onun koşullu beklenen değerini koyar. $i \in \mathcal{M}$ için
$$ E(y_i \mid x_i) = \hat y_i = \mu_y + \beta (x_i - \mu_x) , \qquad E(y_i^2 \mid x_i) = \hat y_i^2 + \tau^2 , $$
o andaki parametrelerle hesaplanır. $i \in O$ için $\hat y_i = y_i$ koyun. M adımı, tamamlanmış toplamlara, $n$ böleniyle, normal bir örneklemin en çok olabilirlik uyumudur:
$$ \mu_y' = \frac1n \sum_i \hat y_i , \qquad \sigma_{xy}' = \frac1n \sum_i (x_i - \mu_x')(\hat y_i - \mu_y') , \qquad \sigma_{yy}' = \frac1n \sum_i (\hat y_i - \mu_y')^2 + \frac{m}{n} \tau^2 , $$
ve $\mu_x'$ ile $\sigma_{xx}'$, $x_i$'lerin ortalaması ve varyansıdır. $\frac{m}{n}\tau^2$ terimi, @sec:dmx-missing kısmındaki regresyonla doldurmanın dışarıda bıraktığı parçadır: bir doldurma, yayılımı $\tau^2$ olan bir tahmindir.

::: algorithm alg:gmm-em-missing ($y$'si eksik olabilen normal bir ikili için EM)
1. girdi: $i \in \mathcal{M}$ için $y_i$'si eksik olan ikililer ve bir başlangıç, örneğin ortalama atamadan sonraki ortalama ve kovaryans
2. $\ell$ bir toleranstan az değişene kadar yineleyin:
3. | E adımı: $i \in \mathcal{M}$ için $\hat y_i \leftarrow \mu_y + \beta (x_i - \mu_x)$; $i \in O$ için $\hat y_i \leftarrow y_i$
4. | M adımı: beş toplamı $\hat y_i$ ile hesaplayın, $\hat y_i^2$'lerin toplamına $m \tau^2$ ekleyin ve ortalamaları ve $n$ böleniyle kovaryansı alın
5. parametreleri ve $\hat y_i$ doldurmalarını döndürün
:::

```go file=examples/C5/mixture/missing.go region=gmm-em-missing
n := float64(len(x))
fill := make([]float64, len(x))
var sx, sy, sxx, sxy, syy float64
for i := range x {
    yi, extra := y[i], 0.0
    if math.IsNaN(yi) { // the E step: E(y | x) and E(y^2 | x) = E(y | x)^2 + tau^2
        yi, extra = d.Cond(x[i]), d.Tau2()
    }
    fill[i] = yi
    sx += x[i]
    sy += yi
    sxx += x[i] * x[i]
    sxy += x[i] * yi
    syy += yi*yi + extra
}
mx, my := sx/n, sy/n // the M step: the mean and covariance of the completed sums
next := Normal2{Mx: mx, My: my, Sxx: sxx/n - mx*mx, Sxy: sxy/n - mx*my, Syy: syy/n - my*my}
```

## EM'nin limiti

$\bar x$, $n$ tane $x_i$ değerinin hepsinin ortalaması olmak üzere $d_i = x_i - \bar x$ yazın. $\hat a + \hat b \, d$, $y$'nin $d$ üzerine, yalnızca $O$ içindeki indislere uydurulan en küçük kareler doğrusu, $\mathrm{RSS}_O$ da onun [[residual|artık]]larının kareleri toplamı olsun.

::: theorem thm:gmm-missing-normal (Eksik değerli normal bir ikili için EM) {lean="none: the theorem is about the iterates of EM for a normal pair, and Mathlib has no EM algorithm and no conditional moments of a bivariate normal law, which define its steps"}
$i \in O$ olan $x_i$'lerin hepsinin eşit olmadığını varsayalım ve EM'yi $\tau^2 \ge 0$ ile başlatalım.

1. İlk adımdan sonra $\mu_x = \bar x$ ve $\sigma_{xx} = \frac1n \sum_i d_i^2$ olur ve bunlar sabit kalır.
2. $\theta_t = (\mu_y, \beta)$, $t \ge 1$ adımından sonraki değer ve $\theta^* = (\hat a, \hat b)$ olsun. O zaman özdeğerleri $[0, 1)$ içinde olan sabit bir $2 \times 2$ boyutlu $J$ matrisi için $\theta_{t+1} - \theta^* = J (\theta_t - \theta^*)$ olur. Demek ki $\hat y_i$ doldurmaları $\hat a + \hat b \, d_i$'ye, yani tam gözlemler üzerindeki en küçük karelerin doldurmalarına yakınsar.
3. $\tau^2$, $\tau_*^2 = \mathrm{RSS}_O / (n - m)$'ye yakınsar. $\theta_t = \theta^*$ olduktan sonra $\tau^2_{t+1} - \tau_*^2 = \frac{m}{n} (\tau^2_t - \tau_*^2)$'dir.
:::

::: proof
Madde 1 geçerlidir, çünkü $x_i$'lerin hepsi gözlenmiştir; dolayısıyla M adımı onların ortalamasını ve varyansını her adımda veriden hesaplar.

Madde 2 için $t \ge 1$ alın; böylece $\mu_x = \bar x$ ve $i \in \mathcal{M}$ için $\hat y_i = \mu_y + \beta d_i$ olur. $\sum_i d_i = 0$ olduğundan M adımı ve @eq:gmm-cond şunu verir:
$$ \mu_y' = \frac1n \sum_i \hat y_i , \qquad \beta' = \frac{\sigma'_{xy}}{\sigma'_{xx}} = \frac{\sum_i d_i \hat y_i}{\sum_i d_i^2} . $$
$u_i = (1, d_i)^{\mathsf T}$, $A = \sum_{i} u_i u_i^{\mathsf T} = \operatorname{diag}(n, \sum_i d_i^2)$ ve $C = \sum_{i \in \mathcal{M}} u_i u_i^{\mathsf T}$ olsun. O zaman iki denklem şöyle okunur:
$$ A \, \theta_{t+1} = \sum_i u_i \hat y_i = \sum_{i \in O} u_i y_i + C \, \theta_t . $$
$B = A - C = \sum_{i \in O} u_i u_i^{\mathsf T}$ matrisi pozitif tanımlıdır, çünkü $i \in O$ olan $d_i$'lerin hepsi eşit değildir. $O$ üzerindeki en küçük karelerin normal denklemleri $B \theta^* = \sum_{i \in O} u_i y_i$ der, dolayısıyla $A \theta^* = \sum_{i \in O} u_i y_i + C \theta^*$ olur. Çıkarmak $A(\theta_{t+1} - \theta^*) = C(\theta_t - \theta^*)$ verir, dolayısıyla $J = A^{-1} C$'dir. Bu matrisin özdeğerleri, simetrik olan $A^{-1/2} C A^{-1/2}$'ninkilerle aynıdır. Bir $v$ birim vektörü ve $w = A^{-1/2} v$ için
$$ v^{\mathsf T} A^{-1/2} C A^{-1/2} v = \frac{w^{\mathsf T} C w}{w^{\mathsf T} A w} = \frac{w^{\mathsf T} C w}{w^{\mathsf T} C w + w^{\mathsf T} B w} \in [0, 1) , $$
olur; dolayısıyla özdeğerler $[0, 1)$ içindedir ve $J^t \to 0$'dır.

Madde 3 için bütün $i$'lerde $r_i = \hat y_i - \mu_y' - \beta' d_i$ yazın. M adımı ve @eq:gmm-cond şunu verir: $\tau^{2\prime} = \sigma_{yy}' - \beta'^2 \sigma_{xx}' = \frac1n \sum_i r_i^2 + \frac{m}{n} \tau^2$; bu, tamamlanmış verinin artıklarının karelerinin ortalaması ile E adımından gelen terimin toplamıdır. $\theta_t = \theta^*$ olduktan sonra $\theta_{t+1} = \theta^*$ da olur, $i \in \mathcal{M}$ için artıklar 0'dır ve $\sum_i r_i^2 = \mathrm{RSS}_O$'dur. Demek ki $\tau^{2\prime} = \mathrm{RSS}_O / n + \frac{m}{n} \tau^2$'dir; bunun sabit noktası $\tau_*^2$'dir ve fark her adımda $\frac{m}{n}$ ile çarpılarak küçülür. Genel durumda $\theta_t \to \theta^*$ iken $\sum_i r_i^2 \to \mathrm{RSS}_O$ olur ve ilk terimi yakınsayan aynı özyineleme limiti verir.
:::

@exr:gmm-missing-factor, bu limitin en çok olabilirlik kestirimi olduğunu gösterir.

## Auto MPG

398 otomobilin ağırlığını $x$, beygir gücünü $y$ olarak alın; $m = 6$ boşluk vardır. $\ell = -4964.4461$ olan, @prop:dmx-mean-imputation önermesindeki ortalama atamadan başlayın. EM 5 adımdan sonra $\ell = -4964.3451$'e ulaşır; eğim $\beta = 0.039177$ ve $\tau^2 = 373.25$'tir, bunlar 392 eksiksiz otomobil için $\hat b$'ye ve $\mathrm{RSS}_O / 392$'ye eşittir. Altı doldurma, @sec:dmx-missing kısmındaki regresyon doğrusununkilerdir.

| beygir gücünün kestirimi | ortalama | varyans | ağırlıkla korelasyon |
| --- | --- | --- | --- |
| 392 eksiksiz otomobil | 104.47 | 1481.57 | 0.8645 |
| ortalama atama | 104.47 | 1459.18 | 0.8606 |
| EM | 104.19 | 1474.89 | 0.8639 |

Varyanslar, @sec:dmx-missing kısmındaki gibi, $n - 1$ bölenini kullanır. EM ortalaması daha düşüktür, çünkü boşluğu olan otomobiller hafiftir (@fig:gmm-missing).

::: figure fig:gmm-missing {fig=c5-gmm-missing width=0.85}
Auto MPG'nin 392 eksiksiz otomobili için ağırlığa karşı beygir gücü ve $-12.18 + 0.03918 \cdot \mathrm{weight}$ en küçük kareler doğrusu. Beygir gücü olmayan altı otomobil iki kez gösterilmiştir: 104.47 olan ortalama doldurmada içi boş, doğru üzerindeki EM doldurmasında dolu. Çubuklar, her EM doldurmasının bir koşullu standart sapma, $\tau = 19.32$, üstüne ve altına uzanır.
:::

Hızı teoremin $J$ matrisi verir. Sol üst elemanı $\frac{m}{n} = 0.0151$, yani $y$'nin eksik değerlerinin payıdır. En büyük özdeğeri 0.0209'dur. $\beta$'daki art arda gelen hataların oranı ona yakınsar. $y$ değerlerinin yarısı eksik olsaydı $\tau^2$'deki hata her adımda yalnızca $\frac12$ katına inerdi.

::: check chk:gmm-missing
1. Bu model için EM, ilk adımdan sonra $\mu_x$ ve $\sigma_{xx}$'i neden hiç değiştirmez?
2. Auto MPG için EM, doldurmaların karelerinin toplamına ne ekler ve neden?
3. Bir veri kümesinde $y$ değerlerinin $\%40$'ı eksiktir. Limitin yakınında $\tau^2$'deki hata her adımda yaklaşık kaç katına iner?
:::

## Bağlantı: EM ve göreli entropi {#sec:gmm-link-p3 link=P3}

@sec:gmm-em kısmının ispatları, örtük değerlerin sonlu bir kümesi üzerinden toplamlar kullandı. P3'ün göreli entropisiyle $\ell(\theta) - F(q, \theta) = D(q \,\|\, f(\cdot \mid x; \theta))$ özdeşliği, ayrık, sürekli ya da karma, her örtük değişken için geçerlidir ve çıkışın ispatı aynıdır.
