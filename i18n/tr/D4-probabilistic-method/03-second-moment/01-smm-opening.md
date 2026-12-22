---
title: "Büyük bir beklenen değer yetmez"
source: content/D4-probabilistic-method/03-second-moment/01-smm-opening.md
source_hash: "090affb1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Birinci moment yöntemi bir $X$ sayımı için $\mathbb{P}(X > 0) \le \mathbb{E} X$ verir (@eq:fmm-first-moment), ama büyük bir beklenen değer bir alt sınır vermez (@sec:fmm-limits). Varyans bir alt sınır verir.

## İkinci moment sınırı

$\operatorname{Var} X = \mathbb{E}[(X - \mathbb{E} X)^2] = \mathbb{E}[X^2] - (\mathbb{E} X)^2$ [[variance|varyansı]], $X$'in beklenen değeri etrafındaki yayılımını ölçer. Chebyshev eşitsizliği (@thm:chebyshev-inequality), her $t > 0$ için $\mathbb{P}(\lvert X - \mathbb{E} X \rvert \ge t) \le \operatorname{Var} X / t^2$ olduğunu söyler.

::: theorem thm:smm-second-moment (İkinci moment sınırı)
$X$, $\mathbb{E}[X^2] < \infty$ ve $\mathbb{E} X > 0$ olan bir rastgele değişken olsun. O zaman
$$ \mathbb{P}(X = 0) \le \mathbb{P}\bigl(\lvert X - \mathbb{E} X \rvert \ge \mathbb{E} X\bigr) \le \frac{\operatorname{Var} X}{(\mathbb{E} X)^2} . $$ {#eq:smm-second-moment}
Daha genel olarak, her $\varepsilon > 0$ için
$$ \mathbb{P}\bigl(\lvert X - \mathbb{E} X \rvert \ge \varepsilon \, \mathbb{E} X\bigr) \le \frac{\operatorname{Var} X}{\varepsilon^2 (\mathbb{E} X)^2} . $$ {#eq:smm-concentration}
:::

::: proof
$X = 0$ ise $\lvert X - \mathbb{E} X \rvert = \mathbb{E} X$ olur, bu yüzden $\{X = 0\}$ olayı $\{\lvert X - \mathbb{E} X \rvert \ge \mathbb{E} X\}$ olayının bir parçasıdır. Bu, birinci eşitsizliği verir. $t = \varepsilon \, \mathbb{E} X > 0$ ile Chebyshev eşitsizliği @eq:smm-concentration eşitsizliğini, $\varepsilon = 1$ de @eq:smm-second-moment içindeki ikinci eşitsizliği verir.
:::

::: lean thm:smm-second-moment
:::

Şimdi $X = X_n$, $G(n, p)$ içindeki $K_4$ kopyalarının sayısı gibi, bir $n$ parametresine bağlı olsun. $n \to \infty$ iken $\mathbb{P}(E_n) \to 1$ ise $E_n$ olayı **yüksek olasılıkla** (with high probability, kısaca whp) gerçekleşir denir. $\operatorname{Var} X_n = o((\mathbb{E} X_n)^2)$ ise @eq:smm-second-moment, yüksek olasılıkla $X_n > 0$ olduğunu verir. @eq:smm-concentration de $X_n / \mathbb{E} X_n$'nin 1'e [[convergence-in-probability|olasılıkta yakınsadığını]] verir (@def:convergence-in-probability).

Bir sayımın yüksek olasılıkla pozitif olduğunu üç adımda ispatlayan yönteme **ikinci moment yöntemi** (second moment method) denir. Birinci adımda $X$'i göstergelerin toplamı olarak yazın ve $\mathbb{E} X$'i hesaplayın. İkinci adımda $\operatorname{Var} X$'i sınırlayın. Üçüncü adımda $\operatorname{Var} X = o((\mathbb{E} X)^2)$ olduğunu gösterin ve @thm:smm-second-moment teoremini uygulayın. Bu yöntem, birinci moment yöntemiyle birlikte, çoğu zaman bir eşik bulur; eşikte bir yapının bulunması olasılığı 0'dan 1'e sıçrar.

## Bir sayımın varyansı

Asıl iş ikinci adımdadır. Sonlu bir $I$ indis kümesi için $X = \sum_{i \in I} \mathbf{1}_{A_i}$, $A_i$ olaylarından gerçekleşenleri saysın. Bir toplamın varyansı formülü (@thm:variance-of-sum) gereğince
$$ \operatorname{Var} X = \sum_{i \in I} \operatorname{Var} \mathbf{1}_{A_i} + \sum_{i \ne j} \operatorname{Cov}(\mathbf{1}_{A_i}, \mathbf{1}_{A_j}) , $$
burada ikinci toplam, farklı indislerin sıralı ikilileri üzerindendir. [[pairwise-independent|İkişerli bağımsız]] olaylar için bütün kovaryanslar sıfırdır (@prop:indep-variance-pairwise).

::: definition def:smm-delta (Bağımlı ikililer üzerinden toplam)
$(A_i)_{i \in I}$, sonlu bir $I$ kümesi için olaylar olsun. $\sim$, $I$ üzerinde $i \not\sim i$ olan simetrik bir bağıntı olsun ve $i \ne j$ ve $i \not\sim j$ olduğunda $A_i$ ile $A_j$ bağımsız olsun. O zaman
$$ \mu = \sum_{i \in I} \mathbb{P}(A_i) , \qquad \Delta = \sum_{(i, j) : \, i \sim j} \mathbb{P}(A_i \cap A_j) , $$
burada $\Delta$, sıralı ikililer üzerinden bir toplamdır. $i \sim j$ burada “$i$ ile $j$ bağımlı olabilir” diye okunur.
:::

::: lean def:smm-delta
:::

Daha büyük bir bağıntı da alınabilir ve daha büyük bir $\Delta$ verir. $G(n, p)$ rastgele çizgesinde, bir $S$ köşe kümesinin bir $K_4$ kopyası oluşturması olayı $A_S$, yalnızca $S$'nin içindeki ayrıtlara bağlıdır. Doğal bağıntı, $S \ne T$ olduğunda ve iki kümenin ortak bir ayrıtı bulunduğunda, yani $\lvert S \cap T \rvert \ge 2$ olduğunda $S \sim T$ demektir.

::: proposition prop:smm-variance-indicators (Bir sayımın varyansı)
$X = \sum_{i \in I} \mathbf{1}_{A_i}$ olsun, $\mu$ ve $\Delta$ da @def:smm-delta tanımındaki gibi olsun. O zaman $\mathbb{E} X = \mu$ ve
$$ \operatorname{Var} X \le \mu + \Delta . $$ {#eq:smm-var-delta}
Dolayısıyla $\mu > 0$ ise $\mathbb{P}(X = 0) \le 1/\mu + \Delta / \mu^2$ olur.
:::

::: proof
Beklenen değerin doğrusallığı $\mathbb{E} X = \mu$ verir. Yukarıdaki $\operatorname{Var} X$ formülünde her varyans $\mathbb{P}(A_i)(1 - \mathbb{P}(A_i)) \le \mathbb{P}(A_i)$'dir ve bunların toplamı en çok $\mu$'dür. $i \not\sim j$ olan bir $i \ne j$ ikilisi için olaylar bağımsızdır, bu yüzden kovaryans 0'dır. $i \sim j$ olan bir ikili için kovaryans $\mathbb{P}(A_i \cap A_j) - \mathbb{P}(A_i) \mathbb{P}(A_j) \le \mathbb{P}(A_i \cap A_j)$'dir. Bu terimlerin toplamı en çok $\Delta$'dır. Bu, @eq:smm-var-delta eşitsizliğini ispatlar. Son iddia, $\mathbb{E} X = \mu$ ile @eq:smm-second-moment eşitsizliğidir.
:::

::: lean prop:smm-variance-indicators
:::

Demek ki sayım, şu koşullarda yüksek olasılıkla pozitiftir:
$$ \mu \to \infty \quad \text{ve} \quad \Delta = o(\mu^2) . $$ {#eq:smm-mu-delta}
İkinci koşul, bağımlı ikililerin seyrek olduğunu söyler. @fig:smm-delta, $K_4$ kopyaları için bağımlı ikilileri gösteriyor.

::: figure fig:smm-delta {fig=d4-smm-delta width=1}
$G(n, p)$'nin köşelerinden oluşan iki 4-küme: $S$ (düz ayrıtlar) ve $T$ (kesikli ayrıtlar). (a) Ortak bir üçgenleri vardır ve iki $K_4$ kopyasının ikisi de $p^9$ olasılıkla bulunur. (b) Ortak bir ayrıtları vardır; olasılık $p^{11}$'dir. (c) Ortak bir köşeleri vardır, ortak ayrıtları yoktur; olasılık $p^{12} = \mathbb{P}(A_S) \mathbb{P}(A_T)$'dir. $\Delta$'ya yalnızca (a) ve (b) girer.
:::

## $K_4$ kopyaları için sınırlar

$G(100, p)$ içindeki $K_4$ kopyalarının sayısı $X$ için beklenen değerin ve ikinci momentin kesin formülleri vardır. $s$ ortak köşesi olan iki 4-küme $12 - \binom{s}{2}$ ayrıt kaplar ve böyle $\binom{100}{4} \binom{4}{s} \binom{96}{4 - s}$ sıralı ikili vardır. Dolayısıyla
$$ \mathbb{E}[X^2] = \sum_{s = 0}^{4} \binom{100}{4} \binom{4}{s} \binom{96}{4 - s} \, p^{12 - \binom{s}{2}} . $$
@fig:smm-chebyshev, $p = c \cdot 100^{-2/3}$ için $\mathbb{P}(X = 0)$'ın üç sınırını karşılaştırıyor. $c = 2$ için beklenen değer $2.51$'dir ve @eq:smm-second-moment, $\mathbb{P}(X = 0) \le 0.589$ verir. $c = 3$ için beklenen değer $28.59$, sınır ise $0.114$'tür.

::: figure fig:smm-chebyshev {fig=d4-smm-chebyshev width=1}
$p = c \cdot 100^{-2/3}$ için $G(100, p)$ içinde $K_4$ bulunmaması olasılığının sınırları. Birinci moment $1 - \mathbb{E} X$ alt sınırını verir. @thm:smm-second-moment, $c = 4$'te $0.052$'ye inen $\operatorname{Var} X / (\mathbb{E} X)^2$ üst sınırını verir. İki üst sınırdan aşağıda olanı, $\operatorname{Var} X / \mathbb{E}[X^2]$, @sec:smm-paley kısmının sınırıdır. Noktalar, örneklenen 400 çizgeden $K_4$ içermeyenlerin oranlarıdır (tohum 4).
:::

$c = 1.5$ yakınında iki momentten hiçbiri karar vermez.

::: check chk:smm-opening
1. Bir $X \ge 0$ rastgele değişkeni için $\mathbb{E} X = 10$ ve $\operatorname{Var} X = 20$'dir. @thm:smm-second-moment, $\mathbb{P}(X = 0)$ ve $\mathbb{P}(5 < X < 15)$ hakkında ne söyler?
2. $A_1, \dots, A_m$, her birinin olasılığı $q$ olan bağımsız olaylar olsun. Boş bağıntı için $\mu$ ve $\Delta$ nedir ve @prop:smm-variance-indicators önermesinin sınırı nedir?
3. Köşelerden oluşan iki 4-kümenin üç ortak köşesi vardır. Bunların $K_4$ kopyaları oluşturması olayları neden bağımsız değildir?
:::
