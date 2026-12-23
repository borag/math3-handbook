---
title: Güven elipsoitleri
source: content/P2-statistics/12-normal-linear-model/08-nlm-ellipsoids.md
source_hash: "52276ee6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Her katsayı için bir [[confidence-interval|güven aralığı]], her seferinde tek bir soruyu yanıtlar. Çoğu zaman birkaç katsayı hakkında birlikte bir ifade isteriz: hangi $(\beta_0, \beta_1)$ ikilileri veriyle uyuşuyor ya da hangi doğrular gerçek doğru olabilir. $F$ testini tersine çevirmek, $\boldsymbol{\beta}$ vektörünün tamamı için $\mathbb{R}^p$ içinde bir bölge verir. Bu bölge bir elipsoittir ve doğrular üzerindeki gölgeleri, bütün doğrusal bileşimler için aynı anda geçerli olan aralıkları verir.

## Elipsoit

@sec:nlm-f-test içindeki gibi $G = (X^{\mathsf T}X)^{-1}$ yazalım.

::: definition def:nlm-confidence-ellipsoid (Güven elipsoidi)
Normal doğrusal modelde şu kümeye $\boldsymbol{\beta}$ için $1 - \alpha$ düzeyindeki **güven elipsoidi** (confidence ellipsoid) denir:
$$ E_\alpha = \big\{\mathbf{b} \in \mathbb{R}^p : (\hat{\boldsymbol{\beta}} - \mathbf{b})^{\mathsf T}X^{\mathsf T}X(\hat{\boldsymbol{\beta}} - \mathbf{b}) \le p\,s^2F_{p, n-p, \alpha}\big\} . $$ {#eq:nlm-ellipsoid}
$q$ tane bağımsız $C\boldsymbol{\beta}$ bileşimi için elipsoit, $M = CGC^{\mathsf T}$ olmak üzere $\{\mathbf{d} \in \mathbb{R}^q : (C\hat{\boldsymbol{\beta}} - \mathbf{d})^{\mathsf T}M^{-1}(C\hat{\boldsymbol{\beta}} - \mathbf{d}) \le q\,s^2F_{q, n-p, \alpha}\}$ kümesidir.
:::

::: lean def:nlm-confidence-ellipsoid
:::

::: proposition prop:nlm-ellipsoid (Elipsoidin kapsaması doğrudur)
Normal doğrusal modelde, her $\boldsymbol{\beta}$ ve $\sigma^2$ için $\mathbb{P}(\boldsymbol{\beta} \in E_\alpha) = 1 - \alpha$ olur. Aynısı $C\boldsymbol{\beta}$ elipsoidi için de geçerlidir.
:::

::: proof
@thm:ols-normal-inference gereğince $\hat{\boldsymbol{\beta}} - \boldsymbol{\beta} \sim \mathcal{N}_p(\mathbf{0}, \sigma^2G)$ olur. Dolayısıyla $\frac{1}{\sigma^2}(\hat{\boldsymbol{\beta}} - \boldsymbol{\beta})^{\mathsf T}G^{-1}(\hat{\boldsymbol{\beta}} - \boldsymbol{\beta}) = \lVert\sigma^{-1}G^{-1/2}(\hat{\boldsymbol{\beta}} - \boldsymbol{\beta})\rVert^2 \sim \chi^2(p)$ olur, çünkü içerideki vektör standart normaldir. Bu ifade $\hat{\boldsymbol{\beta}}$'nin bir fonksiyonudur, bu yüzden $\frac{\operatorname{RSS}}{\sigma^2} \sim \chi^2(n - p)$ ifadesinden bağımsızdır. Bu nedenle şu oran
$$ \frac{(\hat{\boldsymbol{\beta}} - \boldsymbol{\beta})^{\mathsf T}X^{\mathsf T}X(\hat{\boldsymbol{\beta}} - \boldsymbol{\beta})/p}{s^2} $$
$F(p, n - p)$ dağılımına sahiptir ve $\boldsymbol{\beta} \in E_\alpha$ olması ancak ve ancak bu oran en çok $F_{p, n-p, \alpha}$ ise olur. $C\boldsymbol{\beta}$ için aynı biçimde $C\hat{\boldsymbol{\beta}} - C\boldsymbol{\beta} \sim \mathcal{N}_q(\mathbf{0}, \sigma^2M)$ kullanılır.
:::

::: lean prop:nlm-ellipsoid
:::

Elipsoit, $H_0 : \boldsymbol{\beta} = \mathbf{b}$ için yapılan $F$ testinin reddetmediği $\mathbf{b}$ değerlerinin kümesidir; bu, testler ile güven kümelerinin ikiliğindeki gibidir (@thm:hyt-duality). @eq:nlm-split gereğince aynı küme, $\lVert\mathbf{y} - X\mathbf{b}\rVert^2 \le \operatorname{RSS}(1 + \frac{p}{n - p}F_{p, n-p, \alpha})$ koşulunu sağlayan $\mathbf{b}$ vektörlerinin kümesidir: uyumu en iyi uyumdan çok daha kötü olmayan katsayı vektörleri.

Elipsoidin biçimi $X^{\mathsf T}X$'ten gelir. $\mathbf{u}_1, \dots, \mathbf{u}_p$, $X^{\mathsf T}X$'in $\lambda_1, \dots, \lambda_p$ özdeğerlerine karşılık gelen ortonormal özvektörleri olsun (@cor:principal-axes). $E_\alpha$'nın eksenleri $\mathbf{u}_j$ doğrultusundadır ve $j$. eksenin yarı uzunluğu $\sqrt{p\,s^2F_{p, n-p, \alpha}/\lambda_j}$ olur. Küçük özdeğerler uzun eksenler verir: veri, $\mathbf{u}_j$ boyunca birbirinden farklı olan $\mathbf{b}$ vektörlerini ayırt edemez.

::: example ex:nlm-spring-ellipse (Yayın elipsi)
Yay için $X^{\mathsf T}X = \begin{pmatrix} 5 & 15 \\ 15 & 55 \end{pmatrix}$ matrisinin özdeğerleri $0.845$ ve $59.155$'tir. $s^2 = 0.633$ ve $F_{2, 3, 0.05} = 9.552$ ile sınır $2 \cdot 0.633 \cdot 9.552 = 12.10$ olur. Yarı eksenler $\sqrt{12.10/0.845} = 3.78$ ve $\sqrt{12.10/59.155} = 0.452$'dir. Uzun eksen $(-0.964, 0.267)$ doğrultusundadır: daha büyük bir sabit terim ve daha küçük bir eğim neredeyse aynı kadar iyi uyar, çünkü bütün yükler pozitiftir.
:::

## Bütün bileşimler için aralıklar

::: proposition prop:nlm-scheffe-shadows (Scheffé aralıkları)
Normal doğrusal modelde, $1 - \alpha$ olasılıkla her $\mathbf{a} \in \mathbb{R}^p$ için şu sağlanır:
$$ \big|\mathbf{a}^{\mathsf T}\hat{\boldsymbol{\beta}} - \mathbf{a}^{\mathsf T}\boldsymbol{\beta}\big| \le \sqrt{p\,F_{p, n-p, \alpha}}\;s\sqrt{\mathbf{a}^{\mathsf T}G\mathbf{a}} . $$ {#eq:nlm-scheffe}
$\{\mathbf{a}^{\mathsf T}\mathbf{b} : \mathbf{b} \in E_\alpha\}$ aralığı, elipsoidin $\mathbf{a}$ yönündeki gölgesidir ve @eq:nlm-scheffe aralığıdır.
:::

::: proof
$k = p\,s^2F_{p, n-p, \alpha}$ ve $\mathbf{u} = \mathbf{b} - \hat{\boldsymbol{\beta}}$ olsun. $G^{-1} = X^{\mathsf T}X$ pozitif tanımlı olduğundan, $\mathbb{R}^p$ üzerinde $\langle\mathbf{v}, \mathbf{w}\rangle = \mathbf{v}^{\mathsf T}G^{-1}\mathbf{w}$ bir iç çarpımdır. Bu iç çarpımda $\mathbf{a}^{\mathsf T}\mathbf{u} = \langle G\mathbf{a}, \mathbf{u}\rangle$ ve $\langle G\mathbf{a}, G\mathbf{a}\rangle = \mathbf{a}^{\mathsf T}G\mathbf{a}$ olur. Cauchy ve Schwarz eşitsizliği (@thm:cauchy-schwarz) gereğince şu eşitsizlik geçerlidir:
$$ |\mathbf{a}^{\mathsf T}\mathbf{u}| \le \sqrt{\mathbf{a}^{\mathsf T}G\mathbf{a}}\,\sqrt{\mathbf{u}^{\mathsf T}G^{-1}\mathbf{u}} , $$
$\mathbf{u}$, $G\mathbf{a}$'nın bir katı olduğunda eşitlik sağlanır. Böylece $\mathbf{u}^{\mathsf T}G^{-1}\mathbf{u} \le k$ koşulu altında $\mathbf{a}^{\mathsf T}\mathbf{u}$'nun en büyük değeri $\sqrt{k\,\mathbf{a}^{\mathsf T}G\mathbf{a}}$ olur ve bu, gölge ile ilgili ifadeyi ispatlar. $\boldsymbol{\beta} \in E_\alpha$ ise $\mathbf{a}^{\mathsf T}\boldsymbol{\beta}$ her gölgenin içindedir, yani @eq:nlm-scheffe bütün $\mathbf{a}$ için geçerlidir. Tersine, @eq:nlm-scheffe bütün $\mathbf{a}$ için geçerliyse $\mathbf{a} = G^{-1}(\hat{\boldsymbol{\beta}} - \boldsymbol{\beta})$ alın: $Q = (\hat{\boldsymbol{\beta}} - \boldsymbol{\beta})^{\mathsf T}G^{-1}(\hat{\boldsymbol{\beta}} - \boldsymbol{\beta})$ olmak üzere $\mathbf{a}^{\mathsf T}G\mathbf{a} = Q$ ve $|\mathbf{a}^{\mathsf T}(\hat{\boldsymbol{\beta}} - \boldsymbol{\beta})| = Q$ olur. Böylece $Q \le \sqrt{kQ}$ ve $Q \le k$ elde edilir. İki olay eşittir ve birincinin olasılığı @prop:nlm-ellipsoid gereğince $1 - \alpha$'dır.
:::

::: lean prop:nlm-scheffe-shadows
:::

Aralıklar, veriye baktıktan sonra seçilenler dahil bütün $\mathbf{a}$ için geçerlidir. Bunun bedeli, $t_{n-p, \alpha/2}$ yerine $\sqrt{p\,F_{p, n-p, \alpha}}$ çarpanının kullanılmasıdır. İlgilenilen bileşimler, $k$ grup ortalamasının [[contrast|kontrastlarının]] oluşturduğu $k - 1$ boyutlu uzay gibi $d$ boyutlu bir alt uzayda yer alıyorsa, aynı ispat $\sqrt{d\,F_{d, n-p, \alpha}}$ çarpanını verir. Henry Scheffé bu yöntemi varyans analizindeki bütün kontrastlar için 1953'te yayımladı [@scheffe1953]. Bölüm 11 onu [[scheffe-method|Scheffé yöntemi]] olarak kullanır (@thm:anova-scheffe).

::: example ex:nlm-three-intervals (Yay için üç tür aralık)
Yay için $n - p = 3$ olur. Tek tek $\%95$ aralıkları $t_{3, 0.025} = 3.182$ kullanır. Bonferroni düzeltmesiyle iki katsayı için aralıklar $t_{3, 0.0125} = 4.177$ kullanır. Scheffé aralıkları $\sqrt{2 \cdot 9.552} = 4.371$ kullanır. Standart hatalar $0.835$ ve $0.252$ ile:

| Yöntem | Çarpan | $\beta_0$ | $\beta_1$ |
| --- | --- | --- | --- |
| tek $t$ | 3.182 | $[-1.36, 3.96]$ | $[0.10, 1.70]$ |
| Bonferroni | 4.177 | $[-2.19, 4.79]$ | $[-0.15, 1.95]$ |
| Scheffé | 4.371 | $[-2.35, 4.95]$ | $[-0.20, 2.00]$ |

Önceden belirlenmiş iki katsayı için Bonferroni aralıkları Scheffé aralıklarından kısadır. Scheffé aralıkları her $\mathbf{a}^{\mathsf T}\boldsymbol{\beta}$ bileşimini kapsar, Bonferroni aralıkları ise yalnızca önceden seçilmiş iki bileşimi.
:::

::: pitfall pit:nlm-separate-intervals (Ayrı aralıklar ortak bir bölge değildir)
İki ayrı $\%95$ aralığı bir dikdörtgen oluşturur ve bu dikdörtgenin kapsaması $\%95$ değildir. $\%90$ kadar düşük olabilir. Biçimi de yanlıştır. $\hat\beta_0$ ve $\hat\beta_1$ @fig:nlm-ellipsoid içindeki gibi korelasyonluysa, dikdörtgenin iki köşesi veriye kötü uyan ikilileri içerir. Dikdörtgen ayrıca uzun eksenin uçlarına yakın, iyi uyan ikilileri dışarıda bırakır. Ortak bir ifade için elipsi kullanın.
:::

::: figure fig:nlm-ellipsoid {fig=p2-nlm-ellipsoid width=1}
Yayın $(\beta_0, \beta_1)$ katsayıları için, merkezi $(1.3, 0.9)$ olan $\%95$ güven elipsi. Kesikli dikdörtgen, elipsin iki eksen üzerindeki gölgeleri olan Scheffé aralıklarından oluşur ve elipse dört kenarında da değer. Noktalı dikdörtgen Bonferroni aralıklarından oluşur. Köşelerinden ikisi elipsin çok dışında kalır: bunlar, verinin yakınından geçen hiçbir doğrunun desteklemediği değer ikilileridir.
:::

## Working-Hotelling bandı

Bir doğru için $p = 2$ olur ve her gerçek $x$ için $\beta_0 + \beta_1x$ bileşimleri gerçek doğrunun değerleridir. Bu bileşimler için Scheffé aralıkları, bütün doğru için aynı anda geçerli olan bir bant oluşturur.

::: proposition prop:nlm-working-hotelling (Working-Hotelling bandı)
$Y_i = \beta_0 + \beta_1x_i + \varepsilon_i$ normal modelinde, $q(x) = \frac1n + \frac{(x - \bar x)^2}{S_{xx}}$ olmak üzere
$$ \beta_0 + \beta_1x \in \hat\beta_0 + \hat\beta_1x \pm \sqrt{2F_{2, n-2, \alpha}}\;s\sqrt{q(x)} \quad\text{şu değerlerin her biri için: } x \in \mathbb{R} $$
olmasının olasılığı en az $1 - \alpha$'dır.
:::

::: proof
@prop:nlm-scheffe-shadows içinde $p = 2$ ve $\mathbf{a} = (1, x)$ alın. O zaman @prop:ols-mean-response gereğince $\mathbf{a}^{\mathsf T}G\mathbf{a} = q(x)$ olur. @prop:nlm-scheffe-shadows içindeki olayın olasılığı $1 - \alpha$'dır ve bu olay bandın olayını gerektirir.
:::

::: lean prop:nlm-working-hotelling
:::

Bandın içinde kalan bütün doğruların kümesi, $(\beta_0, \beta_1)$ elipsin içinde olan bütün doğruların kümesidir; @fig:nlm-working-hotelling bunu yay için gösteriyor. Bu banda **Working-Hotelling bandı** (Working-Hotelling band) denir; Holbrook Working ve Harold Hotelling tarafından 1929'da verilmiştir [@working1929].

::: figure fig:nlm-working-hotelling {fig=p2-nlm-working-hotelling width=1}
Yay verisi, en küçük kareler doğrusu, ortalama yanıt için noktasal $\%95$ aralıkları (iç bant) ve $\%95$ Working-Hotelling bandı (dış bant). İki bant da $\bar x = 3$ noktasında en dardır. İnce doğrular güven elipsinin sınırındaki noktalardan çizilmiştir ve her biri dış bandın içinde kalır.
:::

$x = 3$ noktasında $q = 0.2$ olur ve yarı genişlikler noktasal aralık için $3.182 \cdot 0.796 \cdot \sqrt{0.2} = 1.133$, bant için $4.371 \cdot 0.796 \cdot \sqrt{0.2} = 1.556$ olur. $x = 0$ ve $x = 6$ noktalarında $q = 1.1$ olur ve yarı genişlikler $2.656$ ve $3.648$ olur. Bandın genişliği her $x$ için noktasal aralığın $\frac{4.371}{3.182} = 1.37$ katıdır.

## Hesaplama

`linmodel` paketinin `Ellipse` fonksiyonu, $(\beta_i, \beta_j)$ için elipsin sınırını çizer. $S$, bu iki katsayı için $s^2G$'nin $2 \times 2$ bloğu, $L$ onun Cholesky çarpanı ve $r = \sqrt{2F_{2, n-p, \alpha}}$ olsun. $\mathbf{w} \mapsto L\mathbf{w}$ dönüşümü, yarıçapı $r$ olan çemberi $\mathbf{u}^{\mathsf T}S^{-1}\mathbf{u} = r^2$ elipsine gönderir, çünkü $(L\mathbf{w})^{\mathsf T}(LL^{\mathsf T})^{-1}L\mathbf{w} = \lVert\mathbf{w}\rVert^2$ olur.

`Scheffe` ve `WorkingHotelling` fonksiyonları @eq:nlm-scheffe aralığını ve bandı hesaplar. Bir test, elipsin noktaları üzerinde $\beta_1$'in en büyük değerinin, $\beta_1$ için Scheffé aralığının üst ucu olduğunu kontrol eder.

::: check chk:nlm-ellipsoids
1. Bir modelde $p = 3$, $n = 23$ ve $F_{3, 20, 0.05} = 3.10$ olsun. Scheffé çarpanını bulun ve $t_{20, 0.025} = 2.086$ ile karşılaştırın.
2. @ex:nlm-spring-ellipse içindeki güven elipsi neden uzun ve incedir?
3. Tek bir sabit $x$ noktasında Working-Hotelling bandı, noktasal aralıktan daha geniş mi, daha dar mı?
:::
