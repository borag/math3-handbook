---
title: Simetri
source: content/P7-mathematical-statistics/02-decision-theory/08-dcsn-equivariance.md
source_hash: "95c25eb7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir ölçeğin sıfırını $3$ cm kaydırırsak ölçülen bütün uzunluklar $3$ artar ve kestirim de $3$ artmalıdır. Bu koşulu sağlayan kurallar arasında en iyi bir kural vardır.

## Eşdeğişken kestiriciler

$\mathbf{1} = (1, \ldots, 1) \in \mathbb{R}^n$ yazın. $f$, $\mathbb{R}^n$ üzerinde bir olasılık yoğunluğu olsun. Bir *konum ailesinde* veri, $\theta \in \mathbb{R}$ olmak üzere $X = \theta \mathbf{1} + \varepsilon$'dur; burada $\varepsilon$'un yoğunluğu bilinen $f$'dir. $\varepsilon$'un koordinatları bağımlı olabilir. $P_\theta$'nın yoğunluğu $f(x - \theta \mathbf{1})$'dir. Kayıp $(a - \theta)^2$'dir.

Bütün $x \in \mathbb{R}^n$ ve $c \in \mathbb{R}$ için $\delta(x + c \mathbf{1}) = \delta(x) + c$ eşitliğini sağlayan ölçülebilir bir $\delta \colon \mathbb{R}^n \to \mathbb{R}$ fonksiyonuna **eşdeğişken kestirici** (equivariant estimator) denir. Ortalama, ortanca ve tek başına her koordinat eşdeğişkendir. Böyle bir kural için $\delta(X) - \theta = \delta(\varepsilon)$'dur, dolayısıyla risk her $\theta$ için $E_0 \, \delta(X)^2$ sayısıdır.

::: theorem thm:dcsn-pitman (Pitman) {lean="none: Mathlib has no equivariant estimators"}
Riski sonlu olan bir $\delta_0$ eşdeğişken kestiricisi bulunduğunu varsayın. $N$, $\int f(x - \theta \mathbf{1}) \, d\theta$ integralinin $0$ ya da $\int (1 + \theta^2) f(x - \theta \mathbf{1}) \, d\theta$ integralinin sonsuz olduğu bütün $x$'lerin kümesi olsun. O zaman bütün $\theta$ değerleri için $P_\theta(N) = 0$'dır.
$$ \begin{aligned} \delta_P(x) &= \frac{\int \theta \, f(x - \theta \mathbf{1}) \, d\theta}{\int f(x - \theta \mathbf{1}) \, d\theta} \ \text{ şunun için: } x \notin N , \\ \delta_P(x) &= x_n \ \text{ şunun için: } x \in N , \end{aligned} $$ {#eq:dcsn-pitman}
kuralı eşdeğişkendir ve riski bütün eşdeğişken kestiriciler arasında en küçüktür. Riski bu olan başka her eşdeğişken kestirici, her $P_\theta$ altında sıfır kümesi olan bir kümenin dışında $\delta_P$ ile aynıdır.
:::

::: proof
*Bütün eşdeğişken kurallar.* $D(x) = (x_1 - x_n, \ldots, x_{n - 1} - x_n)$ farkların vektörü olsun. $\delta$ eşdeğişkense $\delta_0 - \delta$, $c\mathbf{1}$ kadar bir öteleme altında değişmez. $-x_n$ kadar bir öteleme, bu farkın $D(x)$'in bir fonksiyonu olduğunu gösterir. Demek ki eşdeğişken kurallar, $v$ ölçülebilir fonksiyonlarıyla $\delta_0 - v(D)$ kurallarıdır.

*En iyi $v$.* Risk $E_0 (\delta_0(X) - v(D))^2$'dir. @prop:cexp-best-predictor gereğince $v(D) = E_0(\delta_0(X) \mid D)$ için ve bir sıfır kümesi farkıyla yalnızca bu $v$ için en küçüktür.

*Bunun için bir formül.* $x \mapsto (D(x), x_n)$ doğrusal dönüşümünün determinantı $1$'dir. Dolayısıyla $P_0$ altında $(D, X_n)$ ikilisinin $(u, t)$ noktasındaki yoğunluğu, $y = (u, 0)$ olmak üzere $f(y + t \mathbf{1})$'dir. Ayrıca $\delta_0(y + t \mathbf{1}) = \delta_0(y) + t$'dir. Sonlu risk, hemen her $u$ için $\int (\delta_0(y) + t)^2 f(y + t \mathbf{1}) \, dt < \infty$ verir. $D$'nin dağılımına göre hemen her $u$ için de $f(y + t \mathbf{1})$'in integrali pozitif ve sonludur. Bu $u$'lar için $v(u) - \delta_0(y)$ sayısı, $\int t \, f(y + t \mathbf{1}) \, dt$ ile $\int f(y + t \mathbf{1}) \, dt$'nin oranıdır. $x = y + x_n \mathbf{1}$ olsun ve $t = x_n - \theta$ değişken değiştirmesini yapın. O zaman $y + t \mathbf{1} = x - \theta \mathbf{1}$ olur ve şu geçerlidir:
$$ \delta_0(x) - v(D(x)) = x_n - \frac{\int (x_n - \theta) \, f(x - \theta \mathbf{1}) \, d\theta}{\int f(x - \theta \mathbf{1}) \, d\theta} = \delta_P(x) . $$

*$N$ kümesi.* $N$ ötelemeler altında değişmez, dolayısıyla $D$ ile betimlenir ve son adım $P_0(N) = 0$ olduğunu gösterir. Buradan $P_\theta(N) = P_0(N) = 0$ çıkar. $\theta \mapsto \theta + c$ değişken değiştirmesi gereğince @eq:dcsn-pitman içindeki oran $N$'nin dışında eşdeğişkendir ve $x_n$ de eşdeğişkendir. Ötelemelerle yapılan aynı akıl yürütme, teklikteki sıfır kümesi için de geçerlidir, çünkü iki eşdeğişken kuralın farkı yalnızca $D$'ye bağlıdır.
:::

$\delta_P$ kuralına **Pitman kestiricisi** (Pitman estimator) denir [@pitman1939]. Bu, ötelemeler altında değişmeyen Lebesgue ölçüsü için genelleştirilmiş Bayes kuralıdır (@fig:dcsn-shifts).

::: figure fig:dcsn-shifts {fig=p7-dcsn-shifts width=0.8}
Beş değer (alt eksendeki noktalar) ve yoğunluğu $\frac12 e^{-\lvert t \rvert}$ olan bağımsız hatalar için bunların $\theta \mapsto f(x - \theta \mathbf{1})$ olabilirliği. Aynı beş değerin $5$ kadar ötelenmişi ve olabilirliği. Eğri verilerle birlikte hareket eder; kütle merkezi, yani Pitman kestirimi de (düşey doğrular) öyle.
:::

::: example ex:dcsn-pitman-two (Normal ve düzgün dağılımlı hatalar)
Dağılımı $N(0, 1)$ olan bağımsız hatalar için $f(x - \theta \mathbf{1})$, $\theta$'ya göre bir sabit çarpı $e^{-n (\theta - \bar x)^2/2}$'dir. Demek ki $\delta_P = \bar X$'tir.

$(-\frac12, \frac12)$ üzerinde düzgün dağılımlı bağımsız hatalar için $f(x - \theta \mathbf{1})$, $\max_i x_i - \frac12 < \theta < \min_i x_i + \frac12$ ise $1$, aksi hâlde $0$'dır. Demek ki $\delta_P$, *açıklık ortası* olan $\frac12 (\min_i X_i + \max_i X_i)$'dir. Riski $\frac{1}{2(n + 1)(n + 2)}$, ortalamanın riski $\frac{1}{12 n}$'dir. $n = 5$ için bunlar $\frac{1}{84} = 0.0119$ ve $\frac{1}{60} = 0.0167$'dir.
:::

## En iyi eşdeğişken kural minimakstır

::: proposition prop:dcsn-pitman-minimax (Desteği sınırlı olan hatalar) {lean="none: Mathlib has no equivariant estimators"}
Bir $b > 0$ için $[-b, b]^n$ dışında $f = 0$ olsun. O zaman $\delta_P$ bütün kurallar arasında minimakstır.
:::

::: proof
$X_n$ kuralının riski en çok $b^2$'dir, dolayısıyla @thm:dcsn-pitman uygulanır. $R_0$, $\delta_P$'nin sabit riski olsun. $M > 2b$ için $\pi_M$, $[-M, M]$ üzerindeki düzgün önsel, $\delta_M$ de onun sonsal ortalaması olsun. $\lvert x_n \rvert \le M - b$ ise $f(x - \theta \mathbf{1}) > 0$ olması $\lvert x_n - \theta \rvert \le b$ gerektirir, dolayısıyla $\lvert \theta \rvert \le M$ olur. Böyle $x \notin N$ için önsel yoğunluk, olabilirliğin pozitif olduğu yerde sabittir ve $\delta_M(x) = \delta_P(x)$'tir. $\lvert \theta \rvert \le M - 2b$ ise $P_\theta$ altında hemen hemen kesin olarak $\lvert X_n \rvert \le M - b$ olur. Buradan şu çıkar:
$$ \begin{aligned} R_0 &\ge r(\pi_M) = \frac{1}{2M} \int_{-M}^{M} R(\theta, \delta_M) \, d\theta \\ &\ge \frac{1}{2M} \int_{-M + 2b}^{M - 2b} R_0 \, d\theta = \Big( 1 - \frac{2b}{M} \Big) R_0 . \end{aligned} $$ {#eq:dcsn-pitman-bound}
Demek ki $M \to \infty$ iken $r(\pi_M) \to R_0$ olur ve @thm:dcsn-minimax-limit iddiayı ispatlar.
:::

Aynısı, riski sonlu olan bir eşdeğişken kestiricinin bulunduğu her $f$ için doğrudur ([@lehmann1998] kaynağından, yalnızca ifade). Testler için Hunt ve Stein teoremi aynı düşünceye dayanır. Bu teorem Kısım 4.7'de ifade edilir.

En iyi eşdeğişken kural kabul edilebilir olmak zorunda değildir. $\mathbb{R}^3$ içinde bir ötelemeli normal veriler ve toplam kare hata için bu kural ortalamadır ve @thm:dcsn-james-stein onu, eşdeğişken olmayan bir kuralla iyileştirir.

::: check chk:dcsn-equivariance
1. Bu kurallardan hangileri eşdeğişkendir: en büyük değer, $\frac{1}{n + 1} \sum_i X_i$, kırpılmış ortalama, $\bar X + 1$ kuralı?
2. $n = 1$ olsun ve $\varepsilon$'un ikinci momenti sonlu olsun. $\delta_P$ nedir?
3. $\varepsilon$'un, $\int \lvert t \rvert f(t) \, dt = \infty$ koşulunu sağlayan bir yoğunluğu olsun ve $n = 1$ olsun. @thm:dcsn-pitman teoreminin hangi varsayımı sağlanmaz?
:::
