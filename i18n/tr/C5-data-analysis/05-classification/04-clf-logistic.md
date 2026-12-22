---
title: "Lojistik regresyon modeli"
source: content/C5-data-analysis/05-classification/04-clf-logistic.md
source_hash: "067241ad"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Ortak kovaryanslı Gauss sınıflarında, @eq:clf-lda-odds ile verilen log bahis oranı $x$'in afin bir fonksiyonudur. Bayes sınıflandırıcısını kestirmenin ikinci yolu bunu model olarak alır ve onu, $f_k$ yoğunlukları için hiçbir model olmadan uydurur.

## Model

$y_i \in \{0, 1\}$ olan $n$ tane $(x_i, y_i)$ ikilimiz var. Her ölçüm vektörünün önüne birinci koordinat olarak 1 koyarız; böylece $q = p + 1$ olmak üzere $x_i \in \mathbb{R}^q$ olur ve birinci katsayı bir sabit terimdir. $X$, satırları $x_i^T$ olan $n \times q$ boyutlu matris, $\sigma(t) = 1 / (1 + e^{-t})$ de [[logistic-function|lojistik fonksiyon]] olsun.

::: definition def:clf-logistic-model (Lojistik regresyon modeli)
$Y_1, \dots, Y_n$'nin bağımsız olduğunu ve bir $\beta \in \mathbb{R}^q$ katsayı vektörü için
$$ P(Y_i = 1) = p_i = \sigma(x_i^T \beta) , \quad \text{yani} \quad \log \frac{p_i}{1 - p_i} = x_i^T \beta , $$
olduğunu söyleyen modele **lojistik regresyon modeli** (logistic regression model) denir. Uydurulan sınıflandırıcı $x$'e, $\sigma(x^T \hat\beta) > 1/2$ olduğunda, yani $x^T \hat\beta > 0$ olduğunda sınıf 1 der.
:::

::: lean def:clf-logistic-model
:::

Bir $\beta_j$ katsayısı, $x_j$ bir birim büyüdüğünde log bahis oranındaki değişimdir. Dolayısıyla $e^{\beta_j}$, bahis oranının çarpıldığı çarpandır.

$\eta_i = x_i^T \beta$ ile log-olabilirlik şudur:
$$ \ell(\beta) = \sum_{i=1}^n \big( y_i \log p_i + (1 - y_i) \log (1 - p_i) \big) = \sum_{i=1}^n \big( y_i \eta_i - \log (1 + e^{\eta_i}) \big) . $$ {#eq:clf-loglik}
$s_i = 2 y_i - 1 \in \{-1, 1\}$ koyun. Her terim $-\log (1 + e^{-s_i \eta_i})$'ye eşittir; dolayısıyla $-\ell$, C4'ün [[logistic-loss|lojistik kaybının]] (@def:sgd-logistic-loss) $s_i \eta_i$ marjinlerindeki değerlerinin toplamıdır. C4 onu stokastik gradyanlarla minimize etti; burada $\ell$'yi Newton yöntemiyle maksimize ederiz.

::: proposition prop:clf-concave (Log-olabilirlik içbükeydir)
$p = (p_1, \dots, p_n)$ ve $W = \operatorname{diag}(p_i (1 - p_i))$ olsun. $\ell$'nin gradyanı ve Hesse matrisi şunlardır:
$$ \nabla \ell(\beta) = X^T (y - p) , \qquad \nabla^2 \ell(\beta) = -X^T W X . $$ {#eq:clf-gradient}
Dolayısıyla $\ell$ içbükeydir ve $X$'in sütun rankı tam olduğunda kesin içbükeydir.
:::

::: proof
$\sigma' = \sigma (1 - \sigma)$ olduğundan, $y_i \eta - \log (1 + e^{\eta})$ teriminin $\eta$'ya göre türevi $y_i - \sigma(\eta)$, ikinci türevi $-\sigma(\eta)(1 - \sigma(\eta))$'dır. $\eta_i = x_i^T \beta$ ile zincir kuralı $\sum_i (y_i - p_i) x_i$ gradyanını ve $-\sum_i p_i (1 - p_i) x_i x_i^T$ Hesse matrisini verir. $v \in \mathbb{R}^q$ için
$$ v^T X^T W X v = \sum_{i=1}^n p_i (1 - p_i) (x_i^T v)^2 \ge 0 . $$
Her ağırlık pozitiftir. $X$'in sütun rankı tam ve $v \ne 0$ ise $X v \ne 0$'dır ve toplam pozitiftir. $-\ell$'ye uygulanan [[hessian-matrix|Hesse matrisi]] testi (@prop:cvxf-hessian-test) iddiaları verir.
:::

::: lean prop:clf-concave
:::

Hesse matrisi $y$'ye bağlı değildir. Bu olgu, @sec:clf-irls kısmında Newton yöntemi ile Fisher skorlama yöntemini aynı yöntem yapar.

## Kestirim ne zaman vardır

İçbükey bir fonksiyon supremumuna ulaşmayabilir. Burada bunun veride açık bir nedeni vardır.

::: theorem thm:clf-logistic-existence (Albert ve Anderson)
$X$'in sütun rankı tam olsun. Şu koşulu sağlayan bir $b \ne 0$ varsa sınıflara ayrılmış deyin:
$$ x_i^T b \ge 0 \text{ şu koşulu sağlayan her indis için: } y_i = 1 \quad \text{ve} \quad x_i^T b \le 0 \text{ şu koşulu sağlayan her indis için: } y_i = 0 . $$
Bu eşitsizliklerin hepsi kesinse ayrılma tam, değilse yarı tamdır. $\hat\beta$ en çok olabilirlik kestirimi ancak ve ancak sınıflar ayrılmış değilse vardır ve o zaman tektir.
:::

::: proof
@eq:clf-loglik toplamının her $-\log (1 + e^{-s_i \eta_i})$ terimi $s_i \eta_i$ ile artar. Sınıfların $b$ ile ayrıldığını varsayalım. O zaman her $i$ için $s_i x_i^T b \ge 0$'dır; dolayısıyla $t \mapsto \ell(\beta + t b)$, her $\beta$ için $t \ge 0$ üzerinde azalmaz. $\beta$ bir maksimum noktası olsaydı her $t \in [0, 1]$ için $\ell(\beta + t b) = \ell(\beta)$ olurdu. $b \ne 0$ olduğundan bu, @prop:clf-concave önermesindeki kesin içbükeylikle çelişir.

Sınıfların ayrılmış olmadığını varsayalım. Bir $b$ birim vektörü için $g(b) = \max_i (-s_i x_i^T b)$ olsun. O zaman her birim $b$ için $g(b) > 0$'dır: $g(b) \le 0$ olsaydı $b$ sınıfları ayırırdı. $g$, kompakt birim küre üzerinde sürekli olduğundan orada $g(b) \ge m > 0$'dır. $r = |\beta|$ ve $|b| = 1$ olmak üzere $\beta = r b$ yazın. Bir $i$ için $s_i \eta_i \le -r m$'dir, dolayısıyla onun terimi en çok $-\log (1 + e^{r m}) < -r m$'dir. Öteki terimlerin hepsi negatiftir, bu yüzden $\ell(\beta) < -r m$ olur. Demek ki $\{\beta : \ell(\beta) \ge \ell(0)\}$ kümesi, $-\ell(0) / m = n \log 2 / m$ yarıçaplı yuvarın içindedir. Bu küme kapalı ve sınırlıdır; dolayısıyla sürekli $\ell$ fonksiyonunun onun üzerinde bir maksimum noktası vardır ve bu nokta, $\mathbb{R}^q$ üzerinde de bir maksimum noktasıdır. $\ell$ kesin içbükey olduğundan bu nokta tektir.
:::

::: lean thm:clf-logistic-existence
:::

Ayrılma durumunda $\ell(\beta + t b)$, $t \to \infty$ iken supremumuna yakınsar. Tam ayrılmada bu supremum 0'dır; bu, her noktaya kendi sınıfını 1 olasılıkla veren bir modelin değeridir.

@fig:clf-separation içindeki resimde $b = (-2, 1, 1)$ yönü için $x_1 + x_2 - 2$, sınıf 0'da en çok $-0.46$, sınıf 1'de en az $0.93$'tür. Bu yön boyunca $\ell(t b)$, $t = 0, 1, 2, 4, 8$ için $-27.73$, $-6.40$, $-1.86$, $-0.31$ ve $-0.028$ değerlerini alır. Hiçbir sonlu $\beta$ en iyi değildir.

::: figure fig:clf-separation {fig=c5-clf-separation width=0.95}
Solda: her biri 20 noktalı iki simüle sınıf (tohum 20260503); normaldirler, kovaryansları $0.25 I$, beklenen değerleri $(0, 0)$ (dolu) ve $(2, 2)$'dir (içi boş). $x_1 + x_2 = 2$ doğrusu onları tam olarak ayırır. Sağda: $b = (-2, 1, 1)$ ile $\ell(t b)$ log-olabilirliği, $t = 0$'daki $-27.73$'ten 0'a doğru yükselir ve ona hiçbir zaman ulaşmaz.
:::

Tümörler gerçek bir örnek verir. 30 ölçümün hepsiyle, @sec:clf-irls kısmındaki yinelemeler 400 eğitim tümörünün hepsini doğru sınıflandırır, yani sınıfları tam olarak ayırır. @thm:clf-logistic-existence gereğince 30 ölçüm için en çok olabilirlik kestirimi yoktur. Tümör başına otuz sayı, 153 kötü huylu ve 247 iyi huylu noktanın arasından bir hiperdüzlem geçirmek için yeterince yer sağlar.

## Tümörlere uyum

@sec:clf-opening kısmındaki gibi standartlaştırılmış 10 ortalama ölçümle sınıflar ayrılmış değildir ve kestirim vardır. En büyük katsayılar alan için 12.95, yarıçap için $-11.76$ ve çevre için 5.36'dır. Bu üçü aynı çekirdeğin büyüklüğünü ölçer ve doğrusal bağlantılı olmaya yakındır. Zıt işaretli büyük katsayıları büyük ölçüde birbirini götürür ve hiçbirinin tek başına bir anlamı yoktur. Dokunun 1.61 katsayısını yorumlamak daha kolaydır: öteki ölçümler sabitken dokudaki bir standart sapmalık artış, kötü huylu olmanın bahis oranını $e^{1.61} \approx 5.0$ ile çarpar. Sabit terim 0.96, içbükey noktaların katsayısı 2.03'tür.

Uydurulan sınıflandırıcı 169 test tümöründe 12, 400 eğitim tümöründe 24 hata yapar. @fig:clf-logistic içindeki resimde tümörlerin çoğu $\eta = 0$'dan uzaktadır; orada olasılık 0'a ya da 1'e yakındır. Hatalar, eğrinin yükseldiği şeride düşer.

::: figure fig:clf-logistic {fig=c5-clf-logistic width=0.95}
Kötü huylu olmanın uydurulan $\sigma(\eta)$ olasılığı, 10 ortalama ölçümün $\eta = x^T \hat\beta$ doğrusal öngörücüsüne karşı. Çentikler 169 test tümörüdür; kötü huylular üstte, iyi huylular alttadır; $\eta > 15$ olan 14 kötü huylu tümör sağ kenarın ötesindedir. $\eta > 0$ kuralı 9 iyi huylu tümöre kötü huylu, 3 kötü huylu tümöre iyi huylu der.
:::

::: check chk:clf-logistic
1. $p = 0.8$ ise bahis oranı ve log bahis oranı nedir?
2. $-X^T W X$ Hesse matrisi neden $y_i$ sınıflarına bağlı değildir?
3. Bir doğru üzerindeki üç noktanın, $x = 1, 2, 3$, sınıfları 0, 1, 0'dır. Bir sabit terimle, en çok olabilirlik kestirimi var mıdır?
:::
