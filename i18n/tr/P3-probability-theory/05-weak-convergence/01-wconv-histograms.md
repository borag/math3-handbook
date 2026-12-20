---
title: Histogramların yakınsaması
source: content/P3-probability-theory/05-weak-convergence/01-wconv-histograms.md
source_hash: "6e74da7d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$0 < p < 1$ olmak üzere, tura gelme olasılığı $p$ olan bir madenî paranın $n$ atışındaki turaların sayısı $S_n$ olsun. Standartlaştırılmış sayı
$$ X_n = \frac{S_n - np}{\sqrt{np(1 - p)}} $$
$(k - np)/\sqrt{np(1-p)}$ biçimindeki $n + 1$ değeri alır; bu değerler arasındaki uzaklık $h_n = 1/\sqrt{np(1-p)}$'dir. de Moivre ve Laplace teoremi (@thm:de-moivre-laplace) gereğince $X_n$, dağılımda standart normal bir $Z$ değişkenine yakınsar. Bu kısım, $X_n$'lerin dağılımlarının hangi anlamda yakınsadığını sorar ve cevabı bir tanım olarak sabitler.

## Sınırlı fonksiyonların ortalamaları

::: example ex:wconv-binomial-means (Binom dağılımları altında ortalamalar)
$p = 0.3$ alın. Go programı, kesin ortalamaları bulmak için $X_n$'nin $n + 1$ atomu üzerinden toplar. $f(x) = \cos x$ için şunları verir:

| $n$ | $5$ | $20$ | $100$ | $1000$ | limit |
| --- | --- | --- | --- | --- | --- |
| $\mathbb{E}[\cos X_n]$ | $0.5989$ | $0.6046$ | $0.6062$ | $0.6065$ | $0.6065$ |
| $\mathbb{P}(X_n \le 1)$ | $0.8369$ | $0.8867$ | $0.8371$ | $0.8415$ | $0.8413$ |

Birinci satırın limiti $\mathbb{E}[\cos Z] = e^{-1/2}$, ikinci satırın limiti $\Phi(1)$'dir. İkinci satır limitine düzenli biçimde yaklaşmaz. $(-\infty, 1]$ aralığının gösterge fonksiyonu sürekli değildir ve $\mathbb{P}(X_n \le 1)$ değeri, kafes noktalarının $1$'in yakınında nereye düştüğüne bağlıdır. $n = 20$ için kütlesi $0.1144$ olan bir atom, $1$'in biraz solunda, $0.976$ noktasındadır ve tamamen sayılır.
:::

Birinci satır düzgün bir biçimde yakınsar, çünkü $\cos$ süreklidir ve birbirine yakın atomlar arasında az değişir. Kümelerin olasılıkları çok daha kötü davranabilir.

::: proposition prop:wconv-lattice (Küme küme yakınsama bozulur)
$A$, $n \ge 1$ ve $0 \le k \le n$ için bütün $(k - np)/\sqrt{np(1-p)}$ değerlerinin kümesi olsun. O zaman her $n$ için $\mathbb{P}(X_n \in A) = 1$, ama $\mathbb{P}(Z \in A) = 0$'dır.
:::

::: proof
Her $X_n$ değerlerini $A$ içinden alır. $A$ kümesi sayılabilirdir ve normal dağılımın bir yoğunluğu vardır; bu yüzden normal dağılım her noktaya, dolayısıyla her sayılabilir kümeye $0$ olasılığını verir.
:::

Demek ki $X_n$'lerin $\mu_n$ dağılımları, her $B$ Borel kümesi için $\mu_n(B) \to \mu(B)$ anlamında $\mu$ normal dağılımına yakınsamaz. Doğru test, sınırlı sürekli fonksiyonların ortalamalarıdır.

## Tanım

$(S, d)$, Borel σ-cebiri $\mathcal{B}(S)$ ile birlikte bir metrik uzay olsun. $S$ üzerinde bir dağılım, $\mathcal{B}(S)$ üzerinde bir olasılık ölçüsüdür. Sınırlı ve sürekli $f : S \to \mathbb{R}$ fonksiyonlarının kümesini $C_b(S)$ ile gösterin.

::: definition def:wconv-weak (Zayıf yakınsaklık)
$S$ üzerindeki $\mu_n$ dağılımları, şu koşul sağlanıyorsa bir $\mu$ dağılımına *zayıf yakınsar* ve bu $\mu_n \Rightarrow \mu$ diye yazılır:
$$ \int_S f \, d\mu_n \to \int_S f \, d\mu \qquad \text{şu fonksiyonların her biri için: } f \in C_b(S) . $$ {#eq:wconv-weak}
$S$'nin $X_n$ ve $X$ rastgele elemanlarının dağılımları zayıf yakınsıyorsa, yani her $f \in C_b(S)$ için $\mathbb{E}[f(X_n)] \to \mathbb{E}[f(X)]$ ise, bu elemanlar *dağılımda yakınsar*; bu $X_n \Rightarrow X$ diye yazılır.
:::

$X_n$ değişkenleri farklı olasılık uzaylarında tanımlı olabilir, çünkü işe yalnızca dağılımları girer. N6, sonlu ölçülerin zayıf yakınsamasını aynı biçimde tanımlar (@def:rmk-weak-convergence). “Zayıf” adı fonksiyonel analizden gelir: bu, $\mu_n$'nin $f$ fonksiyonlarıyla teker teker test edilen yakınsamasıdır.

Limit tektir. $\mu_n \Rightarrow \mu$ ve $\mu_n \Rightarrow \nu$ ise her $f \in C_b(S)$ için $\int f \, d\mu = \int f \, d\nu$ olur. Bir $F$ kapalı kümesi için $f_k(x) = \max(0, 1 - k \, d(x, F))$ fonksiyonları sınırlı ve süreklidir ve $k \to \infty$ iken azalarak $\mathbf{1}_F$'ye yakınsar. Baskın yakınsaklık teoremi (@thm:mct-dominated) gereğince $\mu(F) = \nu(F)$ olur. Kapalı kümeler $\mathcal{B}(S)$'yi üreten bir π-sistemi oluşturur, dolayısıyla @thm:pspace-law-unique gereğince $\mu = \nu$ olur.

## Doğru üzerinde bu, dağılımda yakınsaklıktır

P1, $X_n \xrightarrow{d} X$ yakınsamasını dağılım fonksiyonlarıyla tanımladı (@def:convergence-in-distribution): $F$'nin sürekli olduğu her $x$ noktasında $F_n(x) \to F(x)$. İki tanım örtüşür.

::: proposition prop:wconv-cdf (Doğru üzerinde zayıf yakınsaklık)
$\mu_n$ ve $\mu$, dağılım fonksiyonları $F_n$ ve $F$ olan $\mathbb{R}$ üzerindeki dağılımlar olsun. O zaman $\mu_n \Rightarrow \mu$ olur ancak ve ancak $F$'nin sürekli olduğu her $x$ noktasında $F_n(x) \to F(x)$ ise.
:::

::: proof
$\mu_n \Rightarrow \mu$ olsun ve $F$, $x$ noktasında sürekli olsun. $\delta > 0$ için $f$, $(-\infty, x]$ üzerinde $1$, $[x + \delta, \infty)$ üzerinde $0$ ve aradaki aralıkta doğrusal olsun. O zaman $\mathbf{1}_{(-\infty, x]} \le f \le \mathbf{1}_{(-\infty, x + \delta]}$ olur, dolayısıyla
$$ \limsup_n F_n(x) \le \lim_n \int f \, d\mu_n = \int f \, d\mu \le F(x + \delta) . $$
$\delta \downarrow 0$ alın: sağdan süreklilik gereğince $\limsup_n F_n(x) \le F(x)$ olur. $g$, $(-\infty, x - \delta]$ üzerinde $1$, $[x, \infty)$ üzerinde $0$ ve aradaki aralıkta doğrusal olsun. Aynı biçimde $\liminf_n F_n(x) \ge F(x - \delta)$ olur ve $F$, $x$ noktasında sürekli olduğu için $\delta \downarrow 0$ iken $F(x - \delta) \to F(x)$ olur.

Tersine, $F$'nin sürekli olduğu noktaların $D$ kümesinin her noktasında $F_n(x) \to F(x)$ olsun. $F$'nin en çok sayılabilir sayıda sıçraması vardır, dolayısıyla $D$ yoğundur. $|f| \le M$ olan bir $f \in C_b(\mathbb{R})$ ve bir $\varepsilon > 0$ alın. $D$ içinde $F(a) < \varepsilon$ ve $1 - F(b) < \varepsilon$ olan $a < b$ seçin. $f$ fonksiyonu $[a, b]$ üzerinde düzgün süreklidir; bu yüzden $D$ içinde, $x_{i-1} < x \le x_i$ için $|f(x) - f(x_i)| \le \varepsilon$ olan $a = x_0 < x_1 < \cdots < x_k = b$ noktaları vardır. Şunları yazın:
$$ g = \sum_{i=1}^k f(x_i) \, \mathbf{1}_{(x_{i-1}, x_i]} , \qquad \int g \, d\mu_n = \sum_{i=1}^k f(x_i) \big( F_n(x_i) - F_n(x_{i-1}) \big) . $$
Her $x_i$ noktası $D$ içinde olduğu için sağ taraf $\int g \, d\mu$'ye yakınsar. $(a, b]$ üzerinde $|f - g| \le \varepsilon$, bu aralığın dışında ise $|f - g| = |f| \le M$ olur. Böylece şu eşitsizlik elde edilir:
$$ \Big| \int f \, d\mu_n - \int g \, d\mu_n \Big| \le \varepsilon + M \big( F_n(a) + 1 - F_n(b) \big) , $$
ve aynısı $\mu$ için de geçerlidir. $n \to \infty$ iken sağ taraf $\varepsilon + M(F(a) + 1 - F(b)) < \varepsilon + 2M\varepsilon$ değerine yakınsar. Dolayısıyla $\limsup_n |\int f \, d\mu_n - \int f \, d\mu| \le 2\varepsilon(1 + 2M)$ olur. $\varepsilon$ keyfî olduğundan $\int f \, d\mu_n \to \int f \, d\mu$ elde edilir.
:::

Böylece P1'in dağılımda yakınsaklık üzerine bütün sonuçları doğru üzerinde zayıf yakınsaklık için de geçerlidir, tersi de doğrudur. Merkezî limit teoremi (@thm:clt) zayıf yakınsaklık üzerine bir önermedir. P1'de @prop:clt-polya, $F$ sürekli olduğunda $F_n$'lerin yakınsamasının düzgün olduğunu gösterdi. Bu düzgün farkın büyüklüğü, yani Kolmogorov uzaklığı, @sec:wconv-slutsky kısmında yeniden karşımıza çıkar.

::: pitfall pit:wconv-densities (Zayıf yakınsaklık sıfır ölçülü kümeler hakkında hiçbir şey söylemez)
@prop:wconv-lattice önermesinin gösterdiği gibi, zayıf yakınsaklık $\mu_n$ dağılımlarının $\mu$'nün hiç kütle vermediği kümelere kütle vermesine izin verir. $\mu$'nün bir yoğunluğu varken her $\mu_n$ ayrık olabilir: $\{1/n, 2/n, \ldots, 1\}$ üzerindeki düzgün dağılımlar, $[0, 1]$ üzerindeki düzgün dağılıma zayıf yakınsar. Tersi de olur: $[0, 1/n]$ üzerindeki düzgün dağılımlar $\delta_0$'a zayıf yakınsar. P1'in @pit:clt-no-density içinde belirttiği gibi, yoğunlukların da yakınsaması gerekmez.
:::

::: check chk:wconv-histograms
1. $p = \frac12$ ve $n$ çift ise $X_n$'nin $0$ noktasında bir atomu vardır. @prop:wconv-cdf önermesinden $\mathbb{P}(X_n \le 0) \to \frac12$ çıkar mı? $\mathbb{P}(X_n < 0)$ için ne söylenebilir?
2. $\mu_n$, $[0, 1/n]$ üzerindeki düzgün dağılım olsun. $\mu_n$ hangi dağılıma zayıf yakınsar? $\mu_n(\{0\})$ değerini ve limitin $\{0\}$ kümesindeki değerini hesaplayın.
3. @prop:wconv-cdf önermesinin ispatı neden $x_i$ noktalarının $D$ içinde olmasını gerektirir?
:::
