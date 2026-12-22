---
title: Slutsky lemması ve dağılımlar arasındaki uzaklıklar
source: content/P3-probability-theory/05-weak-convergence/07-wconv-slutsky.md
source_hash: "ec10db6c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İstatistikte normalleştirilmiş bir toplamı çoğu zaman ölçeğinin bir kestirimine böleriz. Toplam dağılımda normal bir değişkene, kestirim ise olasılıkta bir sabite yakınsar. **Slutsky lemması** (Slutsky's lemma), bu durumda oranın, kestirim o sabitmiş gibi dağılımda yakınsadığını söyler. Kısmın ikinci yarısı, iki dağılımın birbirinden ne kadar uzak olduğunu, ancak ve ancak zayıf yakınsaklık varken $0$'a yakınsayan bir uzaklıkla ölçer.

## t istatistiği

::: example ex:wconv-t-statistic (Örneklem standart sapmasına bölmek)
$X_1, \ldots, X_n$, örneklem ortalaması $\bar X_n$ ve örneklem varyansı $s_n^2 = \frac{1}{n-1} \sum_{i=1}^n (X_i - \bar X_n)^2$ olan bağımsız ve aynı dağılımlı standart normal değişkenler olsun. t istatistiği şudur:
$$ T_n = \frac{\sqrt{n} \, \bar X_n}{s_n} . $$ {#eq:wconv-t}
Pay tam olarak standart normaldir ve $s_n \to 1$. Go programı $7$ tohumuyla $T_n$'nin $10^5$ değerini çeker ve $|T_n| > 1.96$ olanların oranını sayar:

| $n$ | $5$ | $30$ | $200$ | limit |
| --- | --- | --- | --- | --- |
| $\mathbb{P}(\lvert T_n \rvert > 1.96)$ | $0.1220$ | $0.0598$ | $0.0522$ | $0.0500$ |

Küçük $n$ için $s_n$ kestirimi bazen $1$'den çok daha küçüktür ve $T_n$'nin kuyrukları $Z$'ninkilerden daha ağırdır. $n$ büyüdükçe oran $\mathbb{P}(|Z| > 1.96) = 0.05$'e iner. Histogramlar @fig:wconv-slutsky içindeki resimdedir.
:::

::: figure fig:wconv-slutsky {fig=p3-wconv-slutsky width=1.0 panels=3}
$n$ standart normal değerin @eq:wconv-t t istatistiğinin $20\,000$ değerinin histogramları (tohum $3$), standart normal yoğunluğa (kesikli) karşı. (a) $n = 5$. (b) $n = 30$. (c) $n = 200$. Panel başlıkları $\lvert T_n \rvert > 1.96$ olanların oranını verir.
:::

## Slutsky lemması

::: theorem thm:wconv-slutsky (Slutsky lemması)
Her $n$ için $X_n$ ve $Y_n$ tek bir olasılık uzayı üzerinde rastgele değişkenler olsun. $X_n \Rightarrow X$ olsun ve bir $c$ sabiti için $Y_n$ olasılıkta $c$'ye yakınsasın. O zaman $\mathbb{R}^2$'de $(X_n, Y_n) \Rightarrow (X, c)$ olur. Özel olarak şunlar sağlanır:
$$ X_n + Y_n \Rightarrow X + c, \qquad X_n Y_n \Rightarrow c X, \qquad X_n / Y_n \Rightarrow X / c \ \text{ eğer } c \ne 0 . $$ {#eq:wconv-slutsky}
:::

::: proof
@thm:wconv-portmanteau teoreminin (2) biçimini Öklid metriğiyle $\mathbb{R}^2$ üzerinde kullanırız. $f$, $M$ ile sınırlı ve $C$ sabitiyle Lipschitz olsun. O zaman her $\varepsilon > 0$ için şu sağlanır:
$$ \big| \mathbb{E}[f(X_n, Y_n)] - \mathbb{E}[f(X_n, c)] \big| \le \mathbb{E}\big[\min(2M, C |Y_n - c|)\big] \le C \varepsilon + 2M \, \mathbb{P}(|Y_n - c| > \varepsilon) $$
Son terim $0$'a yakınsar. $x \mapsto f(x, c)$ fonksiyonu $\mathbb{R}$ üzerinde sınırlı ve süreklidir, dolayısıyla $\mathbb{E}[f(X_n, c)] \to \mathbb{E}[f(X, c)]$. Bunlar birlikte her $\varepsilon > 0$ için $\limsup_n |\mathbb{E}[f(X_n, Y_n)] - \mathbb{E}[f(X, c)]| \le C \varepsilon$ verir, dolayısıyla limit $0$'dır.

@eq:wconv-slutsky içindeki üç limit, @ex:wconv-quotient örneğindeki gibi @thm:wconv-mapping teoreminden çıkar. Oran için: $c \ne 0$ iken $\{y = 0\}$ doğrusunun $(X, c)$'nin dağılımına göre kütlesi $0$'dır.
:::

Lemma sabit bir limit ister. Rastgele bir $Y$ için $Y_n \Rightarrow Y$ ise, @pit:wconv-marginals içinde görüldüğü gibi ikili yakınsamayabilir.

::: example ex:wconv-t-general (Varyansı olan her dağılım için t istatistiği)
$X_1, X_2, \ldots$, ortalaması $\mu$ ve varyansı $\sigma^2 \in (0, \infty)$ olan bağımsız ve aynı dağılımlı değişkenler olsun; dağılım üzerinde başka hiçbir koşul yoktur. O zaman @thm:clt gereğince $\sqrt{n}(\bar X_n - \mu)/\sigma \Rightarrow Z$ olur. Örneklem varyansı şudur:
$$ s_n^2 = \frac{n}{n-1} \Big( \frac{1}{n} \sum_{i=1}^n X_i^2 - \bar X_n^2 \Big) , $$
ve güçlü yasa (@prop:slaw-iid-truncation) gereğince iki ortalama hemen hemen kesin olarak $\sigma^2 + \mu^2$'ye ve $\mu$'ye yakınsar. Böylece $s_n \to \sigma$ hemen hemen kesin olarak, dolayısıyla olasılıkta sağlanır. $Y_n = s_n / \sigma$ ile @thm:wconv-slutsky gereğince şu elde edilir:
$$ \frac{\sqrt{n} \, (\bar X_n - \mu)}{s_n} \Rightarrow Z . $$
Varyansı sonlu her dağılım için $\bar X_n \pm 1.96 \, s_n / \sqrt{n}$ aralığının $\mu$'yü $0.95$'e yakınsayan bir olasılıkla kapsamasının nedeni budur.
:::

## Lévy uzaklığı

İki dağılım fonksiyonunun $\sup_x |F_n(x) - F(x)|$ Kolmogorov uzaklığı doğal ilk seçimdir ve @prop:berry-esseen onu merkezî limit teoreminde sınırlar. Ama bu uzaklık zayıf yakınsaklığa uymaz. $F_n$, $\delta_{1/n}$'nin, $F$ de $\delta_0$'ın dağılım fonksiyonu olsun. O zaman $\delta_{1/n} \Rightarrow \delta_0$, ama $F_n(0) = 0$ ve $F(0) = 1$'dir; dolayısıyla Kolmogorov uzaklığı her $n$ için $1$'dir. Bir atomun küçük bir kayması dağılımda küçük bir değişikliktir ve uzaklık bunu küçük görmelidir.

::: definition def:wconv-levy-distance (Lévy uzaklığı)
$\mathbb{R}$ üzerindeki iki $F$ ve $G$ dağılım fonksiyonunun *Lévy uzaklığı* şudur:
$$ L(F, G) = \inf \big\{ \varepsilon > 0 : F(x - \varepsilon) - \varepsilon \le G(x) \le F(x + \varepsilon) + \varepsilon \text{ şu değerlerin her biri için: } x \in \mathbb{R} \big\} . $$ {#eq:wconv-levy}
:::

Koşul, düşey sıçramaları doldurulmuş $G$ grafiğinin $F$'nin grafiği çevresindeki bir şeridin içinde kaldığını söyler. Şeridin $x$ yönündeki genişliği $\varepsilon$, $y$ yönündeki yüksekliği $\varepsilon$'dur. Böylece $L(F, G)$, @fig:wconv-levy-distance içindeki resimde olduğu gibi, iki grafiğin arasına eğimi $-1$ olan bir köşegen boyunca sığan en büyük karenin kenarıdır. $\varepsilon$ büyüdükçe koşul yalnızca zayıflar ve $\varepsilon = 1$ için sağlanır, dolayısıyla $0 \le L(F, G) \le 1$. Uzaklık $F$ ve $G$'ye göre simetriktir: her $x$ için sağdaki eşitsizlik, $F$ ile $G$ yer değiştirildiğinde $x + \varepsilon$ noktasındaki soldaki eşitsizliktir.

$0 < a \le 1$ için $\delta_0$ ile $\delta_a$'nın Lévy uzaklığı $a$'dır, dolayısıyla yukarıda $L(F_n, F) = 1/n$'dir.

::: figure fig:wconv-levy-distance {fig=p3-wconv-levy-distance width=1.0 panels=2}
İki grafik arasında bir kare olarak Lévy uzaklığı. (a) Normal dağılım fonksiyonu ve onun $1$ kaydırılmışı; aralarında kenarı $L = 0.2808$ olan bir kare. (b) $n = 10$ ve $p = 0.3$ için standartlaştırılmış binom sayısının dağılım fonksiyonu, $\Phi(x - L) - L$, $\Phi(x + L) + L$ şeridinin (kesikli) içinde; $L = 0.1070$.
:::

$G$ bir kafes dağılımı ve $F$ sürekli olduğunda iki uzaklığı hesaplamak kolaydır. İki atom arasında $G$ sabittir, dolayısıyla her atomu ve onun hemen solundaki noktaları kontrol etmek yeter.

::: algorithm alg:wconv-kolmogorov-distance (Bir kafes dağılımının Kolmogorov uzaklığı)
Atomları sırayla dolaşın. Her atomda $F$'yi, $G$ ile sıçramanın hemen solunda ve sıçramada karşılaştırın.

```go file=examples/P3/weakconv/weakconv.go region=kolmogorov
d, cum := 0.0, 0.0
for i, x := range l.X {
    f := F(x)
    d = max(d, math.Abs(f-cum)) // just before the jump: G(x-) = cum
    cum += l.P[i]
    d = max(d, math.Abs(f-cum)) // at the jump: G(x) = cum
}
return d
```
:::

::: algorithm alg:wconv-levy-distance (İkiye bölme yöntemiyle Lévy uzaklığı)
@eq:wconv-levy koşulu farklı dağılımlar için $\varepsilon = 0$'da bozulur, $\varepsilon = 1$'de sağlanır ve $\varepsilon$ büyüdükçe yalnızca zayıflar. Dolayısıyla $\varepsilon$ üzerinde ikiye bölme $L$'yi bulur ve $60$ tur onu kayan noktalı sayıların duyarlığında verir. Kontrol, $G$'nin atomları ve onların hemen solundaki noktalar üzerinden yapılır.

```go file=examples/P3/weakconv/weakconv.go region=levy
lo, hi := 0.0, 1.0 // the condition fails at lo and holds at hi
for range 60 {
    mid := (lo + hi) / 2
    if LevyHolds(F, G, xs, mid) {
        hi = mid
    } else {
        lo = mid
    }
}
return hi
```
:::

::: example ex:wconv-distances (Binom sayısı için iki uzaklık)
Parametresi $p$ olan standartlaştırılmış binom sayısının normal dağılıma göre Kolmogorov uzaklığı $K_n$ ve Lévy uzaklığı $L_n$ için Go programı şunları verir:

| $n$ | $10$ | $100$ | $1000$ | $10^4$ |
| --- | --- | --- | --- | --- |
| $K_n$, $p = 0.5$ | $0.12305$ | $0.03979$ | $0.01261$ | $0.00399$ |
| $L_n$, $p = 0.5$ | $0.08799$ | $0.02845$ | $0.00902$ | $0.00285$ |
| $K_n$, $p = 0.3$ | $0.14961$ | $0.04912$ | $0.01559$ | $0.00493$ |
| $L_n$, $p = 0.3$ | $0.10700$ | $0.03512$ | $0.01115$ | $0.00353$ |

İkisi de $1/\sqrt{n}$ gibi azalır. $p = 0.5$ için $\sqrt{n} \, K_n \to 0.3989 = 1/\sqrt{2\pi}$: en büyük hata, yüksekliği yaklaşık $0.7979/\sqrt{n}$ olan merkezdeki sıçramanın yarısıdır. @prop:berry-esseen önermesindeki Berry-Esseen sınırı $p = 0.5$ için $0.4748/\sqrt{n}$'dir, çünkü bu durumda $\rho = \sigma^3$'tür; $p = 0.3$ için ise $0.601/\sqrt{n}$'dir. Gerçek değerler olan $0.3989/\sqrt{n}$ ve $0.4933/\sqrt{n}$ bunların çok altında değildir. Lévy uzaklığı daha küçüktür, Kolmogorov uzaklığının yaklaşık $0.71$ katıdır, çünkü şeridi $x$ yönünde de kaymaya izin verir ve $G$'nin dik bir sıçraması dar bir şeride sığar.

İki normal dağılım $N(0, 1)$ ve $N(a, 1)$ için Lévy uzaklığı $a = 0.5$ için $0.1420$, $a = 1$ için $0.2808$'dir. Kolmogorov uzaklıkları $0.1974$ ve $0.3829$'dur.
:::

## Zayıf yakınsaklık için bir metrik

::: definition def:wconv-levy-prokhorov (Lévy-Prokhorov uzaklığı)
$(S, d)$ bir metrik uzay olsun. Bir $A \subseteq S$ kümesi ve $\varepsilon > 0$ için $A^\varepsilon = \{x : d(x, A) < \varepsilon\}$ olsun. $S$ üzerindeki iki $\mu$ ve $\nu$ dağılımının **Lévy-Prokhorov metriği** (Lévy-Prokhorov metric) ya da Lévy-Prokhorov uzaklığı şudur:
$$ \pi(\mu, \nu) = \inf \big\{ \varepsilon > 0 : \mu(A) \le \nu(A^\varepsilon) + \varepsilon \text{ ve } \nu(A) \le \mu(A^\varepsilon) + \varepsilon \text{ şu Borel kümelerinin her biri için: } A \big\} . $$ {#eq:wconv-prokhorov-metric}
:::

$\mathbb{R}$ üzerinde $A$ olarak $(-\infty, x]$ yarı doğrularını alın. O zaman koşul, ucun kapalı ya da açık olması farkıyla, @eq:wconv-levy içindeki koşul olur. Dolayısıyla $F$ ve $G$'nin $\mu$ ve $\nu$ dağılımları için $L(F, G) \le \pi(\mu, \nu)$'dür.

::: proposition prop:wconv-metric (Zayıf yakınsaklık için metrikler)
1. Lévy uzaklığı $\mathbb{R}$ üzerindeki dağılım fonksiyonları üzerinde bir metriktir ve $\mu_n \Rightarrow \mu$ olur ancak ve ancak $L(F_n, F) \to 0$ ise.
2. Ayrılabilir bir $S$ metrik uzayında Lévy-Prokhorov uzaklığı dağılımlar üzerinde bir metriktir ve $\mu_n \Rightarrow \mu$ olur ancak ve ancak $\pi(\mu_n, \mu) \to 0$ ise.
3. $S$ bir Polonya uzayı ise, $S$ üzerindeki dağılımların $\pi$ metriğiyle oluşturduğu uzay da öyledir.
:::

::: proof
$L(F_n, F) \to 0$ olmasının $\mu_n \Rightarrow \mu$ olmasını gerektirdiğini ispatlıyoruz. $x$, $F$'nin bir süreklilik noktası ve $\varepsilon > 0$ olsun. Yeterince büyük her $n$ için $L(F_n, F) < \varepsilon$'dur, dolayısıyla $F(x - \varepsilon) - \varepsilon \le F_n(x) \le F(x + \varepsilon) + \varepsilon$. Buradan şu çıkar:
$$ F(x - \varepsilon) - \varepsilon \le \liminf_n F_n(x) \le \limsup_n F_n(x) \le F(x + \varepsilon) + \varepsilon . $$
$\varepsilon \to 0$ alın. $F$, $x$ noktasında sürekli olduğundan $F_n(x) \to F(x)$ olur ve @prop:wconv-cdf gereğince $\mu_n \Rightarrow \mu$. Ters yön ve $L$ için metrik aksiyomları @exr:wconv-levy-metric alıştırmasındadır. 2. ve 3. maddeler için Billingsley'in kitabının ikinci baskısının Kısım 6'sına bakın [@billingsley1999].
:::

$\pi$ metriği zayıf yakınsaklığı bir metrik uzaydaki yakınsaklığa çevirir. O zaman @thm:wconv-prokhorov gereğince dağılımların kompakt kümeleri kapalı ve sıkı kümelerdir ve metrik uzayların araçları uygulanabilir. Mathlib bu metriği dağılımlar uzayının bir kopyası üzerinde tanımlar ve ayrılabilir bir uzayda bu metriğin topolojisinin zayıf yakınsaklık topolojisi olduğunu ispatlar.

## İstatistikte t istatistiği ve delta yöntemi {#sec:wconv-link-p2 link=P2}

P2'de @thm:wconv-slutsky teoreminin sonucu [[slutsky-theorem|Slutsky teoremi]]dir ve büyük örneklem testlerinin ve aralıklarının çoğunu gerekçelendirmek için kullanılır. Normal örneklemler için @eq:wconv-t istatistiğinin dağılımı $n - 1$ serbestlik dereceli [[t-distribution|t dağılımı]]dır. Kesin kuyruk olasılığı $\mathbb{P}(|T_n| > 1.96)$, $n = 5$, $30$ ve $200$ için $0.1216$, $0.0597$ ve $0.0514$'tür; bunlar @ex:wconv-t-statistic örneğindeki simülasyon değerlerine yakındır. $X_i$'ler standart normal olduğundan, paydanın ölçeklenmiş karesi $(n-1) s_n^2$'nin dağılımı $n - 1$ serbestlik dereceli [[chi-squared-distribution|ki-kare dağılımı]]dır.

[[delta-method|Delta yöntemi]], Slutsky lemmasını bir Taylor açılımıyla birleştirir. $\sqrt{n}(\hat\theta_n - \theta) \Rightarrow N(0, \sigma^2)$ ise ve $g$, $\theta$ noktasında türevlenebilirse, $\sqrt{n}(g(\hat\theta_n) - g(\theta)) \Rightarrow N(0, g'(\theta)^2 \sigma^2)$ olur. Burada $\hat\theta_n$ kestiricisi $\theta$'nın bir [[consistent-estimator|tutarlı kestirici]]sidir ve açılımın kalanı olasılıkta $0$'a yakınsar. İspatı @exr:wconv-delta-method alıştırması istiyor.

::: check chk:wconv-slutsky
1. $X_n \Rightarrow Z$ standart normal ve $Y_n = 1 + 1/n$ olsun. $X_n Y_n + Y_n$'nin dağılımdaki limiti nedir?
2. $\delta_0$ ile $\delta_{0.3}$'ün Kolmogorov uzaklığını ve Lévy uzaklığını hesaplayın.
3. $Y_n$'nin dağılımda $c$'ye yakınsaması neden zaten $Y_n$'nin olasılıkta $c$'ye yakınsamasını gerektirir? Bu yüzden Slutsky lemması $Y_n \Rightarrow c$ ile de ifade edilebilir.
:::
