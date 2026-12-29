---
title: "Tanımlanabilir kümeler ve fonksiyonlar"
source: content/F8-model-theory/06-real-closed-fields/07-rcfm-definable.md
source_hash: "b29144ad"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Tarski teoremi, gerçek kapalı bir cismin tanımlanabilir kümelerinin neye benzediğini söyler. Doğru üzerinde bunlar basittir ve bunun güçlü sonuçları vardır: tanımlanabilir fonksiyonlar en çok kuvvetler gibi büyür, dolayısıyla üstel fonksiyon tanımlanabilir değildir. $\mathbb{R}$'yi adıyla andığımız yerler dışında, bu kısmın her ifadesi her $R$ gerçek kapalı cisminde geçerlidir.

## Doğru

::: corollary cor:rcfm-line (Doğrunun tanımlanabilir alt kümeleri)
$R$ gerçek kapalı bir cisim olsun. $R$'nin parametrelerle tanımlanabilir her alt kümesi, noktaların ve açık aralıkların sonlu bir birleşimidir. Aralıkların uçları $R$ içindedir ya da $\pm \infty$'dur.
:::

::: proof
@cor:rcfm-tarski-seidenberg gereğince küme, $f \in R[x]$ olan $\{x : f(x) = 0\}$ ve $\{x : f(x) > 0\}$ kümelerinden sonlu birleşimler, kesişimler ve tümleyenlerle kurulur. $c_1 < \dots < c_s$, geçen bütün $f \neq 0$ polinomlarının kökleri olsun. Bunlar $R$'yi $c_l$ noktalarına ve $(-\infty, c_1)$, $(c_l, c_{l+1})$, $(c_s, \infty)$ açık aralıklarına böler. @cor:rcfm-intermediate sonucunun 3. maddesi gereğince her $f$'nin işareti bu parçaların her birinde sabittir. Demek ki kümelerin her biri parçaların bir birleşimidir ve parça birleşimlerinin birleşimleri, kesişimleri ve tümleyenleri yine parça birleşimleridir.
:::

Bölüm 13, doğrunun tanımlanabilir alt kümeleri bu türden olan sıralı yapıları inceler.

## Kapanış ve iç

$R^n$ üzerinde $(a_1, b_1) \times \dots \times (a_n, b_n)$ açık kutularını bir topolojinin tabanı olarak kullanırız. O zaman bir $S$ kümesinin kapanışı ve $\operatorname{int} S$ içi, $S$ kümesinin parametre olduğu $\mathcal{L}_{\mathrm{or}}$ formülleriyle tanımlanır. Örneğin $x$, ancak ve ancak şu geçerliyse $S$'nin kapanışındadır:
$$ \forall \varepsilon \, \bigl( \varepsilon > 0 \rightarrow \exists y \, ( y \in S \wedge \lvert x_1 - y_1 \rvert < \varepsilon \wedge \dots \wedge \lvert x_n - y_n \rvert < \varepsilon ) \bigr) . $$
Burada $\lvert u \rvert < \varepsilon$, $-\varepsilon < u \wedge u < \varepsilon$ yerine geçer. $S$ yarı cebirsel ise $y \in S$ parametreli bir formüldür ve @cor:rcfm-tarski-seidenberg gereğince kapanış yarı cebirseldir. İç, tümleyenin kapanışının tümleyenidir, dolayısıyla o da yarı cebirseldir.

Örneğin her gerçek kapalı cisimde formül, $x^2 + y^2 < 1$'in kapanışı olarak $x^2 + y^2 \leq 1$'i verir. @ex:rcfm-shadows örneğinin 2. maddesindeki gölgenin kapanışı kapalı disktir.

## Büyüme

$\mathbb{R}$ üzerinde bir polinom en çok $x$'in bir kuvveti gibi büyür. Aynısı her tanımlanabilir fonksiyon için geçerlidir.

::: proposition prop:rcfm-growth (Tanımlanabilir fonksiyonlar en çok kuvvetler gibi büyür)
$R$ gerçek kapalı bir cisim ve $f : (0, \infty) \to R$, grafiği parametrelerle tanımlanabilir olan bir fonksiyon olsun. O zaman bütün $x > c$ için $\lvert f(x) \rvert \leq x^N$ olacak biçimde bir $N \geq 1$ tam sayısı ve bir $c \in R$ vardır.
:::

::: proof
Derecesi $e$, baş katsayısı $\lambda$ olan bir $a \neq 0$ polinomu için şu kestirimi kullanırız: bütün büyük $x$'ler için
$$ \tfrac{1}{2} \lvert \lambda \rvert \, x^e \leq \lvert a(x) \rvert \leq x^{e+1} . \tag{*} $$
Gerçekten de $s$, öteki katsayıların mutlak değerlerinin toplamı ve $x \geq 1$ ise $\lvert a(x) - \lambda x^e \rvert \leq s x^{e-1}$'dir. $x \geq 2s / \lvert \lambda \rvert$ için bu en çok $\tfrac{1}{2} \lvert \lambda \rvert x^e$'dir ve $x \geq \lvert \lambda \rvert + s$ için $\lvert a(x) \rvert \leq (\lvert \lambda \rvert + s) x^e \leq x^{e+1}$ olur.

@cor:rcfm-tarski-seidenberg gereğince $f$'nin $\Gamma$ grafiği, $\{(x, y) : F(x, y) = 0, \, G_1(x, y) > 0, \dots, G_m(x, y) > 0\}$ kümelerinin sonlu bir birleşimidir ve boş olanları atarız. Bunların her birinde $F$ sıfır polinomu değildir. Aksi hâlde onun bir $(x_0, y_0)$ noktasını alın. $y$'nin $G_j(x_0, y)$ polinomları $y_0$'da $> 0$'dır, dolayısıyla @cor:rcfm-intermediate sonucunun 3. maddesi gereğince $y_0$ çevresindeki bir aralıkta $> 0$'dır. O zaman $\Gamma$, $x_0$ üzerinde birden çok nokta içerirdi.

Demek ki her $x > 0$ için $y = f(x)$ değeri, $a_{i d_i} \neq 0$ olan sonlu sayıda $F_i(x, y) = \sum_{k=0}^{d_i} a_{ik}(x) \, y^k$ polinomundan birinin köküdür. $d_i = 0$ ise büyük $x$ için kök yoktur. $a_{i d_i}$'lerin bütün köklerinden büyük $x$ için $y$ kökü, @lem:rcfm-root-bound gereğince $\lvert y \rvert < 1 + \sum_{k < d_i} \lvert a_{ik}(x) / a_{i d_i}(x) \rvert$ koşulunu sağlar. $E$, bütün $a_{ik}$'lerin en büyük derecesi olsun. $(*)$ gereğince büyük $x$ için $\lvert a_{ik}(x) \rvert \leq x^{E+1}$ ve $1 / \lvert a_{i d_i}(x) \rvert \leq 2 / \lvert \lambda \rvert \leq x$'tir; burada $\lambda$, $a_{i d_i}$'nin baş katsayısıdır. Demek ki her oranın mutlak değeri en çok $x^{E+2}$'dir. $E'$, $d_i$'lerin en büyüğü olsun. O zaman $x \geq 1 + E'$ için $\lvert y \rvert < 1 + E' x^{E+2} \leq x^{E+3}$ olur. $N = E + 3$ ve $c$'yi kullanılan bütün sınırlardan büyük alın.
:::

İspat hiç türev almaz. Yalnızca grafiğin biçimini kullanır.

::: example ex:rcfm-not-definable (Tanımlanabilir olmayan fonksiyonlar)
Bu ifadeler sıralı $\mathbb{R}$ cismi hakkındadır.

1. $\exp$ fonksiyonu parametrelerle tanımlanabilir değildir. Her $N$ ve $x > 0$ için $\exp(x) \geq x^{N+1} / (N+1)!$, dolayısıyla bütün $x > (N+1)!$ için $\exp(x) > x^N$ olur. Bu, @prop:rcfm-growth ile çelişir.
2. $(0, \infty)$ üzerindeki $\log$ fonksiyonu tanımlanabilir değildir. Aksi hâlde $\exp$ de tanımlanabilir olurdu, çünkü $\exp$'nin grafiği, $\log$'un grafiğinin koordinatları yer değiştirmiş hâlidir.
3. $\sin$ fonksiyonu tanımlanabilir değildir. Aksi hâlde $\{x : \sin x = 0\} = \pi \mathbb{Z}$ kümesi tanımlanabilir olurdu; oysa bu, aralık içermeyen sonsuz bir kümedir ve bu @cor:rcfm-line ile çelişir.
:::

Demek ki her tanımlanabilir fonksiyon, parça parça, bir polinom denkleminin köküdür ve analizin fonksiyonları daha büyük bir dil gerektirir.

::: check chk:rcfm-definable

1. $\{x \in R : \exists y \, (y^2 = x^3 - x)\}$ kümesini noktaların ve aralıkların bir birleşimi olarak yazın.
2. $(0, \infty)$ üzerinde $f(x) = \sqrt{x^3 + 1}$ için @prop:rcfm-growth önermesindeki $N$ ve $c$'yi bulun.
3. $(0, \infty)$ üzerindeki $x \mapsto x^x$ fonksiyonu sıralı $\mathbb{R}$ cisminde tanımlanabilir midir?
:::
