---
title: Varyeteler ve idealler
source: content/A4-rings/11-noetherian-rings/05-noeth-varieties.md
source_hash: "2eda18b8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Sıfır kümeleri

Polinom denklemleri nokta kümeleri tanımlar. Taban teoremi, bu tür denklemlerden oluşan her sistemin, sonsuz bir sistem bile olsa, sonlu bir sistemden fazlasını söylemediğini ifade eder. $F$ bir cisim olsun ve $a_i \in F$ olmak üzere $a = (a_1, \dots, a_n)$ noktalarının kümesini $F^n$ ile gösterelim.

::: definition def:noeth-variety (Afin varyete)
$F[x_1, \dots, x_n]$ içindeki bir $S$ polinom kümesi için $S$'nin *sıfır kümesi* şu kümedir:
$$ V(S) = \{ a \in F^n : f(a) = 0 \text{, şu polinomların her biri için: } f \in S \} . $$
$F^n$ içindeki bir **afin varyete** (affine variety), $V(S)$ biçimindeki bir kümedir. Bir $X \subseteq F^n$ kümesi için şunu yazarız:
$$ I(X) = \{ f \in F[x_1, \dots, x_n] : f(a) = 0 \text{, şu noktaların her biri için: } a \in X \} . $$
:::

::: lean def:noeth-variety
:::

$V(\{f_1, \dots, f_m\})$ yerine $V(f_1, \dots, f_m)$ yazarız. $\mathbb{R}^2$ içinde $V(x^2 + y^2 - 1)$ çemberi, $V(y - x^2)$ parabolü, $V(xy)$ ile verilen iki eksen ve $V(x - 1, y - 2)$ noktası afin varyetelerdir. $F^n = V(0)$ ve $\emptyset = V(1)$ de öyledir. $\mathbb{R}^1$ içinde $V(x^2 + 1)$ kümesi boştur, $\mathbb{C}^1$ içinde ise $\{ i, -i \}$ kümesidir: varyete cisme bağlıdır.

$I(X)$ kümesi bir idealdir. $f$ ve $g$ polinomları $X$ üzerinde sıfırsa, $f - g$ ve her $h$ polinomu için $hf$ de sıfırdır. Aynı biçimde, $S$'nin bütün polinomlarının sıfır olduğu bir nokta, $f_j \in S$ olmak üzere $h_1 f_1 + \dots + h_k f_k$ biçimindeki her bileşimin de sıfır olduğu bir noktadır. Yani $V(S) = V((S))$: bir varyete, bir idealin sıfır kümesidir.

::: proposition prop:noeth-variety-operations (Birleşimler ve kesişimler)
$I$ ve $J$, $F[x_1, \dots, x_n]$ halkasının idealleri olsun. O zaman
$$ V(I) \cup V(J) = V(IJ) , \qquad V(I) \cap V(J) = V(I + J) . $$
İki afin varyetenin birleşimi ve kesişimi afin varyetedir.
:::

::: proof
$IJ$ ideali, $f \in I$ ve $g \in J$ olmak üzere $fg$ çarpımlarıyla üretilir. $a \in V(I)$ ise bu çarpımların hepsi için $f(a) g(a) = 0$ olur, dolayısıyla $a \in V(IJ)$ olur. $a \in V(J)$ için de aynısı geçerlidir. $a$ ikisinde de yer almıyorsa, $f(a) \neq 0$ ve $g(a) \neq 0$ olacak biçimde $f \in I$ ve $g \in J$ seçin. $F$ bir cisim olduğundan $(fg)(a) \neq 0$ olur ve $a \notin V(IJ)$ çıkar. Bir nokta ancak ve ancak $f \in I$ ve $g \in J$ olmak üzere her $f + g$ orada sıfır oluyorsa $V(I + J)$ içindedir. Bu da noktanın hem $V(I)$ hem $V(J)$ içinde olması demektir.
:::

::: lean prop:noeth-variety-operations
:::

Çemberin ve parabolün kesişimi $V(x^2 + y^2 - 1, y - x^2)$ kümesidir ve @fig:noeth-varieties içindeki resim onu gösterir. $x^2 = y$ değerini ilk denklemde yerine koyun: $y^2 + y - 1 = 0$, yani $y = (-1 \pm \sqrt5)/2$. Yalnızca $y = (\sqrt5 - 1)/2 \approx 0.618$ kökü bir gerçek sayının karesidir ve $x = \pm \sqrt{y} \approx \pm 0.786$ olur. Kesişimde iki nokta vardır.

::: figure fig:noeth-varieties {fig=a4-noeth-varieties width=0.9}
$\mathbb{R}^2$ içinde üç afin varyete. Solda $V(x^2 + y^2 - 1)$ çemberi. Ortada $V(y - x^2)$ parabolü. Sağda her iki eğri ve kesişimleri $V(x^2 + y^2 - 1, \, y - x^2)$: $y = (\sqrt5 - 1)/2$ ve $x = \pm \sqrt{y}$ olan iki nokta.
:::

## Sonlu sayıda denklem

::: proposition prop:noeth-varieties-stop (Varyeteler ve zincir koşulu)
1. $F^n$ içindeki her afin varyete, sonlu sayıda $f_1, \dots, f_m$ polinomu için $V(f_1, \dots, f_m)$ biçimindedir.
2. $F^n$ içindeki afin varyetelerin her azalan $V_1 \supseteq V_2 \supseteq V_3 \supseteq \cdots$ zinciri durur: bir $k$ için $V_k = V_{k+1} = \cdots$ olur.
:::

::: proof
1. $V = V(S)$ olsun. @cor:noeth-polynomials gereğince $(S)$ ideali sonlu üreteçlidir; örneğin $f_1, \dots, f_m$ tarafından üretilsin. Böylece $V = V((S)) = V(f_1, \dots, f_m)$ olur.
2. Önce, her $V$ afin varyetesi için $V(I(V)) = V$ olduğunu gösterelim. $V$'nin her noktası $I(V)$'nin her polinomunun sıfırıdır, dolayısıyla $V \subseteq V(I(V))$ olur. $V = V(S)$ ise $S \subseteq I(V)$ olur ve daha küçük bir polinom kümesinin sıfır kümesi daha büyüktür, dolayısıyla $V(I(V)) \subseteq V(S) = V$ olur. Şimdi varyeteler zinciri, $I(V_1) \subseteq I(V_2) \subseteq \cdots$ ideal zincirini verir; çünkü $V_k$ üzerinde sıfır olan bir polinom, daha küçük olan $V_{k+1}$ üzerinde de sıfırdır. @cor:noeth-polynomials gereğince bu zincir durur: $I(V_k) = I(V_{k+1}) = \cdots$. $V$ dönüşümünü uygularsak $V_k = V_{k+1} = \cdots$ buluruz.
:::

::: lean prop:noeth-varieties-stop
:::

Önermenin 1. maddesinin somut bir biçimi vardır. Her $k \geq 1$ için $x^k y = 0$ ve her $k \geq 5$ için $y^k = 0$ gibi sonsuz sayıda denklem alın. Bunların ürettiği ideal $(xy, y^5)$ idealidir, dolayısıyla yalnızca iki denklem, $xy = 0$ ve $y^5 = 0$, bütün sistemle aynı çözümleri verir: $x$ ekseni. İspat sonlu kümeyi vermez. Varlığı zincir koşulundan gelir.

$I(V)$ ideali, $V = V(J)$ olan bir $J$ idealinden daha büyük olabilir. $F[x]$ içinde $J = (x^2)$ için varyete $\{0\}$ kümesidir ve $I(\{0\}) = (x)$ olur. $\mathbb{C}$ üzerinde $J$ ile $I(V(J))$ arasındaki kesin ilişki Hilbert'in sıfır yeri teoremidir (Nullstellensatz); bunu A7 ve cebirsel geometri rafı ele alır.

## İndirgenemez bileşenler

$V(xy)$ ile verilen iki eksen, $V(x)$ ve $V(y)$ varyetelerinin birleşimidir. Boş olmayan bir $V$ afin varyetesi için, $W_1$ ve $W_2$ afin varyeteler olmak üzere her $V = W_1 \cup W_2$ eşitliği $V = W_1$ ya da $V = W_2$ olmasını gerektiriyorsa $V$'ye *indirgenemez* denir. $\mathbb{R}^2$ içinde bir doğru, bir çember ve bir nokta indirgenemezdir, $V(xy)$ ise değildir.

::: proposition prop:noeth-components (Sonlu sayıda bileşen)
$F^n$ içindeki her afin varyete, sonlu sayıda indirgenemez afin varyetenin birleşimidir.
:::

::: proof
Afin varyetelerden oluşan her boş olmayan $\mathcal{S}$ kümesinin bir minimal elemanı vardır; yani $\mathcal{S}$'nin başka hiçbir üyesini içermeyen bir eleman. Olmasaydı, $\mathcal{S}$ içinde $V_1 \supsetneq V_2 \supsetneq \cdots$ seçebilirdik ve bu @prop:noeth-varieties-stop ile çelişirdi. Bu, @thm:noeth-equivalent ispatındaki argümanın kapsamaları ters çevrilmiş hâlidir. $\mathcal{S}$, indirgenemez varyetelerin sonlu birleşimi olmayan varyetelerin kümesi olsun ve boş olmadığını varsayalım. $V$ bir minimal eleman olsun. O zaman $V$ boş değildir, çünkü boş küme sıfır tane varyetenin birleşimidir; ayrıca $V$ indirgenemez değildir. Yani $V = W_1 \cup W_2$ olur; burada $W_1, W_2$ afin varyeteleri $V$'den küçüktür. Bunlar $\mathcal{S}$ içinde değildir, dolayısıyla her biri indirgenemez varyetelerin sonlu birleşimidir ve $V$ de öyledir. Bu bir çelişkidir.
:::

Bu ispat biçimi *Noether tümevarımı*dır: zincir koşulu olan bir ailenin bütün üyeleri için bir önermeyi ispatlamak amacıyla minimal ya da maksimal bir karşı örneğe bakılır. Böyle en kısa birleşimdeki indirgenemez varyeteler, $V$'nin *indirgenemez bileşenleridir*. @sec:noeth-primary kısmında aynı yapı, indirgenemez varyetelerin yerine primer idealler konularak ideallerde bulunur.

@fig:noeth-descending içindeki resim kesin azalan bir varyeteler zincirini gösterir. Her adım bir denklem ekler ve birkaç adımdan sonra, kümeyi boş yapmak dışında, hiçbir yeni denklem onu daha küçük yapamaz.

::: figure fig:noeth-descending {fig=a4-noeth-descending width=0.95}
$\mathbb{R}^2$ içinde azalan bir varyeteler zinciri. Soldan sağa: $x$ ekseni ile çemberin birleşimi $V(y(x^2 + y^2 - 1))$; çember $V(x^2 + y^2 - 1)$; iki nokta $V(x^2 + y^2 - 1, y)$; tek nokta $V(x^2 + y^2 - 1, y, x - 1)$. Sonraki adım yalnızca boş kümeye ulaşabilir ve sonra zincir durur.
:::

::: check chk:noeth-varieties
1. $\mathbb{R}^2$ içinde $V(xy, x + y - 2)$ ve $V(x^2 - y^2)$ kümelerini çizin.
2. $V(x^2 - y^2)$ kümesini indirgenemez varyetelerin birleşimi olarak yazın.
3. $\mathbb{R}^2$ içinde $V(f) = V(x, y)$ olan tek bir $f$ polinomu bulun. $\mathbb{C}^2$ içinde böyle bir polinom var mı?
:::
