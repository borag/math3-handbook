---
title: Düzenli koşullu dağılımlar
source: content/P3-probability-theory/09-conditional-expectations/06-cexp-regular.md
source_hash: "469f59c0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Birçok model iki adımda kurulur: önce $Y$ çekilir, sonra $X$, $Y$'nin değerine bağlı olan bir dağılımdan çekilir. $Y$'nin $(0, \infty)$ üzerindeki yoğunluğu $y e^{-y}$ olsun ve $Y = y$ verildiğinde $X$, hızı $y$ olan üstel dağılıma sahip olsun. Go fonksiyonu `KernelPair`, $4$ tohumuyla $400\,000$ böyle çift çeker. $X > 1$ çiftlerin $0.24984$ kesrinde, $X > 3$ ise $0.06264$ kesrinde çıkar. Bu kısım $\mathbb{P}(X > x) = (1 + x)^{-2}$ olduğunu gösterir. Bu da $0.25$ ve $0.0625$ verir. $Y = y$ verildiğinde $X$'in dağılımı, her $y$ için bir tane olmak üzere bir dağılım ailesidir ve bunun için doğru nesne bir çekirdektir.

::: definition def:cexp-kernel (Olasılık çekirdeği)
$(E, \mathcal{E})$ ve $(D, \mathcal{D})$ ölçülebilir uzaylar olsun. $E$'den $D$'ye bir **olasılık çekirdeği** (probability kernel), şu koşulları sağlayan bir $\kappa \colon E \times \mathcal{D} \to [0, 1]$ fonksiyonudur:

1. her $y \in E$ için $B \mapsto \kappa(y, B)$, $(D, \mathcal{D})$ üzerinde bir olasılıktır;
2. her $B \in \mathcal{D}$ için $y \mapsto \kappa(y, B)$, $\mathcal{E}$-ölçülebilirdir.

$\kappa(y, \cdot)$ dağılımını $\kappa(y, dx)$ diye yazarız.
:::

$S$ üzerindeki bir Markov zincirinin geçiş matrisi $P$, $\kappa(i, B) = \sum_{j \in B} P(i, j)$ ile $S$'den $S$'ye bir çekirdektir. Yukarıdaki örnekte $\kappa(y, dx) = y e^{-yx} \, dx$ ifadesi $(0, \infty)$ üzerindedir ve $y \mapsto \kappa(y, (x, \infty)) = e^{-yx}$ süreklidir. @fig:cexp-kernel bu çekirdeği bir yoğunluk ailesi olarak çizer.

::: figure fig:cexp-kernel {fig=p3-cexp-kernel width=1.0 panels=2}
İki adımlı bir model: $Y$'nin yoğunluğu $y e^{-y}$'dir ve $Y = y$ verildiğinde $X$, hızı $y$ olan üstel dağılıma sahiptir. (a) $y = \frac12, 1, 2, 4$ için çekirdeğin $y e^{-yx}$ yoğunlukları. (b) $X$'in $20\,000$ değerinin histogramı ve ayrıştırma formülünün verdiği $2(1 + x)^{-3}$ yoğunluğu.
:::

::: definition def:cexp-regular (Düzenli koşullu dağılım)
$X$, $(D, \mathcal{D})$ içinde, $Y$ ise $(E, \mathcal{E})$ içinde birer rastgele eleman olsun. $X$'in $Y$ verildiğinde **düzenli koşullu dağılım**ı (regular conditional law), şu koşulu sağlayan, $E$'den $D$'ye bir $\kappa$ olasılık çekirdeğidir:
$$ \kappa(Y, B) = \mathbb{P}(X \in B \mid Y) \qquad \text{hemen hemen kesin olarak, şu kümelerin her biri için: } B \in \mathcal{D} . $$
İngilizcede buna “regular conditional distribution” da denir.
:::

Yani düzenli koşullu dağılım, bütün $\mathbb{P}(X \in B \mid Y)$ koşullu olasılıklarının, $Y$'nin her değeri için bir olasılık olan sürümlerinin bir seçimidir; @ex:cexp-bad-versions örneğinin aradığı iyi ortak seçim budur. @eq:cexp-defining ve Doob-Dynkin lemması gereğince $\kappa$, ancak ve ancak şu eşitlik sağlanıyorsa bir düzenli koşullu dağılımdır:
$$ \mathbb{P}(X \in B, Y \in A) = \int_A \kappa(y, B) \, \mathbb{P}_Y(dy) \qquad \text{şu kümelerin hepsi için: } A \in \mathcal{E}, \ B \in \mathcal{D} , $$ {#eq:cexp-regular}
burada $\mathbb{P}_Y$, $Y$'nin dağılımıdır. $Y$ kesikli ise $\mathbb{P}(Y = y) > 0$ olduğunda $\kappa(y, B) = \mathbb{P}(X \in B \mid Y = y)$ alın, diğer $y$ değerleri için sabit bir dağılım alın. $(X, Y)$'nin ortak yoğunluğu varsa P1'in koşullu yoğunluğu (@def:conditional-density) $\kappa(y, dx) = f_{X \mid Y}(x \mid y) \, dx$ verir. Tanımlı olmadığı yerde yine sabit bir dağılım alınır. İki adımlı modelde model, @eq:cexp-regular ile tanımlanır.

## Gerçek değişkenler için varlık

::: theorem thm:cexp-regular-exists (Düzenli koşullu dağılımların varlığı)
$X$ bir gerçek rastgele değişken, $Y$ ise $(E, \mathcal{E})$ içinde bir rastgele eleman olsun. O zaman $X$'in $Y$ verildiğinde bir düzenli koşullu dağılımı vardır. Bunlardan herhangi ikisi, $\kappa$ ve $\kappa'$, $\mathbb{P}_Y$ için hemen her $y$ değerinde aynıdır: $\kappa(y, \cdot) = \kappa'(y, \cdot)$ eşitliği $\mathbb{P}_Y$ için sıfır ölçülü bir kümenin dışında geçerlidir.
:::

::: proof
Her rasyonel $q$ için $\mathbb{P}(X \le q \mid Y)$'nin değerleri $[0, 1]$ içinde olan bir sürümünü seçin ve Doob-Dynkin lemmasıyla, $g_q(Y)$'nin ona eşit olduğu ölçülebilir bir $g_q \colon E \to [0, 1]$ seçin. @thm:cexp-properties ve @prop:cexp-convergence gereğince, $q < r$ rasyonelleri için aşağıdakiler hemen hemen kesin olarak geçerlidir:

1. $g_q(Y) \le g_r(Y)$;
2. $n \to \infty$ iken $g_{q + 1/n}(Y) \to g_q(Y)$;
3. $n \to \infty$ iken $g_{-n}(Y) \to 0$ ve $g_n(Y) \to 1$.

2\. madde için $\{X \le q + 1/n\}$ olaylarının göstergeleri $\{X \le q\}$ olayının göstergesine azalarak yaklaşır ve koşullu baskın yakınsaklık uygulanır (@prop:cexp-convergence). 3. madde benzerdir. Bunlar sayılabilir çoklukta koşuldur. $N \in \mathcal{E}$, $g_q(y) \le g_r(y)$ eşitsizliklerinden birinin ya da limitlerden birinin sağlanmadığı $y$ kümesi olsun. Her koşul sayılabilir çoklukta ölçülebilir fonksiyon üzerinde ölçülebilir bir koşul olduğundan $N$ ölçülebilirdir ve $\mathbb{P}_Y(N) = 0$'dır.

$y \notin N$ için $F(y, x) = \inf_{q > x} g_q(y)$ koyun. Üç koşul gereğince $F(y, \cdot)$ azalmayandır, sağdan süreklidir ve $-\infty$'da $0$'a, $\infty$'da $1$'e yakınsar. Bu yüzden N6, @thm:omeas-stieltjes gereğince $F(y, \cdot)$, tek bir $\kappa(y, \cdot)$ dağılımının dağılım fonksiyonudur. $y \in N$ için $\kappa(y, \cdot)$, $0$ noktasındaki nokta kütlesi olsun.

$B = (-\infty, x]$ için $y \mapsto \kappa(y, B)$ fonksiyonu, $N$ dışında, $q_n \downarrow x$ rasyonelleri için $g_{q_n}(y)$'nin limitidir, dolayısıyla ölçülebilirdir. Koşullu baskın yakınsaklık $\kappa(Y, B) = \lim_n \mathbb{P}(X \le q_n \mid Y) = \mathbb{P}(X \le x \mid Y)$ verir. Böylece, $y \mapsto \kappa(y, B)$'nin ölçülebilir olduğu ve $\kappa(Y, B) = \mathbb{P}(X \in B \mid Y)$ eşitliğinin sağlandığı Borel kümeleri $B$ sınıfı, yarı doğruları içerir. Bu sınıf, doğrusallık ve koşullu monoton yakınsaklıkla, öz farklar ve artan birleşimler altında kapalıdır. Yarı doğrular bir π-sistemi oluşturur, bu yüzden π-λ teoremi (N6, @thm:salg-pi-lambda) gereğince sınıf bütün Borel kümelerini içerir.

Teklik için her rasyonel $q$ ile hemen hemen kesin olarak $\kappa(Y, (-\infty, q]) = \kappa'(Y, (-\infty, q])$ olur. Dolayısıyla $\kappa(y, \cdot)$ ve $\kappa'(y, \cdot)$ dağılımlarının dağılım fonksiyonları, $\mathbb{P}_Y$ için sıfır ölçülü bir kümenin dışında bütün rasyonellerde eşittir. Sağdan sürekli oldukları için her yerde eşittirler ve dağılımlar aynıdır.
:::

Aynı ispat, küçük değişikliklerle $\mathbb{R}^d$ değerli $X$ için de çalışır. Ayrıca, $\mathbb{R}$'nin bir Borel alt kümesiyle, ölçülebilir ve tersi ölçülebilir bir birebir örten eşlemesi olan her uzayda, örneğin tam ve ayrılabilir bir metrik uzayda da çalışır. $Y$ yerine $\mathcal{G}$ üzerine koşullamak, $Y(\omega) = \omega$ olmak üzere $(E, \mathcal{E}) = (\Omega, \mathcal{G})$ durumudur.

## Ayrıştırma

Düzenli koşullu dağılım, $(X, Y)$'nin her beklenen değerini iki adımda, önce $x$ üzerinden sonra $y$ üzerinden hesaplamamıza izin verir.

::: theorem thm:cexp-disintegration (Ayrıştırma)
$\kappa$, $X$'in $Y$ verildiğinde bir düzenli koşullu dağılımı olsun ve $f \colon E \times D \to \mathbb{R}$, $\mathcal{E} \otimes \mathcal{D}$ için ölçülebilir olsun. $f \ge 0$ ise ya da $f(Y, X)$ integrallenebilir ise
$$ \mathbb{E}[f(Y, X)] = \int_E \int_D f(y, x) \, \kappa(y, dx) \, \mathbb{P}_Y(dy) . $$ {#eq:cexp-disintegration}
$f(Y, X)$ integrallenebilir ise $\mathbb{E}[f(Y, X) \mid Y] = h(Y)$ olur. Burada $\int_D \lvert f(y, x) \rvert \, \kappa(y, dx) < \infty$ olan yerde $h(y) = \int_D f(y, x) \, \kappa(y, dx)$, $E$'nin geri kalanında, yani $\mathbb{P}_Y$ için sıfır ölçülü bir kümede $h(y) = 0$'dır.
:::

::: proof
$\mathcal{C}$, $y \mapsto \kappa(y, C_y)$ fonksiyonunun ölçülebilir olduğu ve $f = \mathbf{1}_C$ için @eq:cexp-disintegration eşitliğinin geçerli olduğu $C \in \mathcal{E} \otimes \mathcal{D}$ kümelerinin sınıfı olsun. Burada $C_y = \{x : (y, x) \in C\}$'dir. Bir $C = A \times B$ dikdörtgeni için $\kappa(y, C_y) = \mathbf{1}_A(y) \kappa(y, B)$ olur ve @eq:cexp-disintegration, @eq:cexp-regular eşitliğidir. $\mathcal{C}$ sınıfı, doğrusallık ve monoton yakınsaklıkla, öz farklar ve artan birleşimler altında kapalıdır. Dikdörtgenler, $\mathcal{E} \otimes \mathcal{D}$'yi üreten bir π-sistemi oluşturur, bu yüzden π-λ teoremiyle $\mathcal{C} = \mathcal{E} \otimes \mathcal{D}$ olur. Doğrusallıkla @eq:cexp-disintegration basit $f \ge 0$ için, sonra monoton yakınsaklıkla ölçülebilir $f \ge 0$ için, integrallenebilir $f(Y, X)$ için de $f = f^+ - f^-$ ayrımıyla geçerli olur. Burada $h$, ölçülebilir fonksiyonların limiti olarak ölçülebilirdir. Koşullu biçim için @eq:cexp-disintegration eşitliğini $f(y, x) \mathbf{1}_A(y)$ fonksiyonuna uygulayın. Bu, $\mathbb{E}[f(Y, X) \mathbf{1}_{\{Y \in A\}}] = \mathbb{E}[h(Y) \mathbf{1}_{\{Y \in A\}}]$ verir ve bu, $\sigma(Y)$ için @eq:cexp-defining eşitliğidir.
:::

Ölçü dilinde, $f = \mathbf{1}_C$ ile @eq:cexp-disintegration, $(Y, X)$'in ortak dağılımının $\mathbb{P}_Y \otimes \kappa$, yani $C \mapsto \int \kappa(y, C_y) \, \mathbb{P}_Y(dy)$ ölçüsü olduğunu söyler. Bir çarpım üzerindeki dağılımın, ilk koordinatın dağılımına ve bir çekirdeğe bu şekilde ayrılmasına **ayrıştırma** (disintegration) denir. Bağımsız $X$ ve $Y$ için $\kappa(y, \cdot) = \mathbb{P}_X$ sabit çekirdeği işe yarar ve teorem, çarpım dağılımı için Tonelli teoremidir.

İki adımlı modelde $f(y, x) = \mathbf{1}\{x > t\}$ alın. O zaman $h(y) = e^{-yt}$ olur ve
$$ \mathbb{P}(X > t) = \int_0^\infty e^{-yt} \, y e^{-y} \, dy = \frac{1}{(1 + t)^2} . $$
Böylece $X$'in yoğunluğu $2(1 + t)^{-3}$'tür ve @fig:cexp-kernel içinde çizilmiştir. $f(y, x) = x$ ile $\mathbb{E}[X \mid Y] = 1/Y$ ve $\mathbb{E}[X] = \mathbb{E}[1/Y] = \int_0^\infty e^{-y} \, dy = 1$ buluruz.

## Borel ve Kolmogorov paradoksu yeniden

Düzenli koşullu dağılım ancak $\mathbb{P}_Y$ için sıfır ölçülü bir küme farkıyla belirlidir. Bu yüzden $\mathbb{P}(Y = y_0) = 0$ ise onun $y_0$'daki değeri belirli değildir ve “$Y = y_0$ verildiğinde” bir dağılımın kendi başına anlamı yoktur. Süreklilik bir değer seçer.

::: proposition prop:cexp-borel-kolmogorov (Sıfır olasılıklı bir olay verildiğinde dağılım)
$\kappa$, $X$'in bir gerçek $Y$ değişkeni verildiğinde bir düzenli koşullu dağılımı olsun ve her $\varepsilon > 0$ için $\mathbb{P}(\lvert Y - y_0 \rvert < \varepsilon) > 0$ olsun.

1. $\kappa'$, yalnızca $\kappa'(y_0, \cdot)$ başka bir dağılım olmak üzere $\kappa$'ya eşitse ve $\mathbb{P}(Y = y_0) = 0$ ise $\kappa'$ da $X$'in $Y$ verildiğinde bir düzenli koşullu dağılımıdır.
2. $y \mapsto \kappa(y, B)$, $y_0$'da sürekli ise $\varepsilon \to 0$ iken $\mathbb{P}(X \in B \mid \lvert Y - y_0 \rvert < \varepsilon) \to \kappa(y_0, B)$ olur.
:::

::: proof
1. İki çekirdek yalnızca $\{y_0\}$ üzerinde, yani $\mathbb{P}_Y$ için sıfır ölçülü bir kümede farklıdır, bu yüzden @eq:cexp-regular içindeki integraller aynıdır.

2. $A = (y_0 - \varepsilon, y_0 + \varepsilon)$ ile @eq:cexp-regular gereğince koşullu olasılık, $\kappa(y, B)$'nin $\mathbb{P}_Y$ dağılımına göre $A$ üzerindeki ortalamasıdır. Küçük $\varepsilon$ için integrand, $A$ üzerinde $\kappa(y_0, B)$'ye istenen kadar yakındır, dolayısıyla ortalama da yakındır.
:::

@rem:ce-borel-kolmogorov içindeki kürede, boylamın enlem verildiğinde çekirdeği her enlem için düzgündür. Enlemin boylam verildiğinde çekirdeğinin yoğunluğu ise her boylam için $\frac12 \cos \varphi$'dir. İki çekirdek de süreklidir ve 2. madde, ekvatorda düzgün dağılımı, $\Lambda = 0$ meridyeninde ise $\frac12 \cos \varphi \, d\varphi$ dağılımını seçer. P1'in bulduğu limitler bunlardır. İki cevap, @pit:ce-condition-on-variable uyarısındaki gibi, iki farklı değişkene, $\Phi$ ve $\Lambda$'ya aittir.

::: check chk:cexp-regular
1. $Y$, $(0, 1)$ üzerinde düzgün olsun ve $Y = y$ verildiğinde $X$, $(0, y)$ üzerinde düzgün olsun. Çekirdeği yazın ve $\mathbb{E}[X]$'i @eq:cexp-disintegration ile hesaplayın.
2. $X$ ve $Y$ bağımsız ise $\kappa(y, \cdot) = \mathbb{P}_X$ sabit çekirdeğinin bir düzenli koşullu dağılım olduğunu gösterin.
3. İki adımlı modelde $\mathbb{P}(X > 1 \mid Y)$ değerini bulun.
:::
