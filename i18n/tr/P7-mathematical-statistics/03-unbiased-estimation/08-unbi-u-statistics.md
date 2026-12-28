---
title: U-istatistikleri
source: content/P7-mathematical-statistics/03-unbiased-estimation/08-unbi-u-statistics.md
source_hash: "8825c1e2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi verinin $P$ dağılımı hakkında yalnızca bir yoğunluğu olduğunu biliyoruz. Bazı $\psi(P)$ sayılarının yine de bir en iyi yansız kestiricisi vardır.

## Alt kümeler üzerinden bir ortalama

::: definition def:unbi-u-statistic (U-istatistiği)
$h \colon \mathbb{R}^r \to \mathbb{R}$ ölçülebilir ve $r$ değişkenine göre simetrik olsun ve $n \ge r$ olsun. $X_1, \ldots, X_n$ verisi için $h$ çekirdekli **U-istatistiği** (U-statistic), $h$'nin $r$ elemanlı bütün alt kümeler üzerinden ortalamasıdır:
$$ U_n = \binom nr^{-1} \sum_{1 \le i_1 < \cdots < i_r \le n} h(X_{i_1}, \ldots, X_{i_r}) . $$ {#eq:unbi-u-statistic}
Bu rolde $h$'ye **U-istatistiğinin çekirdeği** (kernel of a U-statistic) denir.
:::

$X_i$'ler bağımsız ve dağılımları $P$ ise ve $\psi(P) = E_P h(X_1, \ldots, X_r)$ varsa, $E_P U_n = \psi(P)$ olur. Hoeffding bunları 1948'de inceledi [@hoeffding1948].

- $h(x) = x$ çekirdeği örneklem ortalamasını verir.
- $\frac12 (x - y)^2$ çekirdeği örneklem varyansı $S^2$'yi verir, çünkü $\sum_{i < j} (X_i - X_j)^2 = n \sum_i (X_i - \bar X)^2$'dir.
- $\lvert x - y \rvert$ çekirdeği Corrado Gini'nin ortalama farkını verir. $2, 3, 5, 8, 12$ için bu $\frac{50}{10} = 5$'tir.
- $\mathbf{1}\{x + y > 0\}$ çekirdeği $P(X_1 + X_2 > 0)$'ı kestirir. Dağılımın bir yoğunluğu olsun. O zaman Wilcoxon'ın [[wilcoxon-signed-rank-test|işaretli rank istatistiği]] $W^+$, hemen hemen kesin olarak $X_i + X_j > 0$ olan $i \le j$ çiftlerinin sayısıdır: her çifti, mutlak değeri daha büyük olan elemanında sayın; bu eleman pozitif olmalıdır. Demek ki $W^+ = \binom n2 U_n + \lvert \{i : X_i > 0\} \rvert$ olur.

::: theorem thm:unbi-u-best (U-istatistikleri en iyi yansızdır) {lean="none: Mathlib has no complete statistics"}
$\mathcal{P}$, $\mathbb{R}$ üzerinde Lebesgue ölçüsüne göre yoğunluğu olan dağılımların bir kümesi olsun. $\mathcal{P}$, $n$ örneklem büyüklüğü için @eq:smod-power-family içindeki bütün $Q_\eta$ dağılımlarını içersin. $h$, her $P \in \mathcal{P}$ için $E_P h(X_1, \ldots, X_r)^2 < \infty$ olan simetrik bir çekirdek olsun. O zaman $U_n$, bilinmeyen bir $P \in \mathcal{P}$'den alınan $n$ büyüklüğünde bir örneklem için $\psi(P) = E_P h$'nin en iyi yansız kestiricisidir.
:::

::: proof
$U_n$ istatistiği verinin simetrik bir fonksiyonudur, bu yüzden sıralanmış örneklemin ölçülebilir bir fonksiyonudur. Yansızdır ve varyansı her $P \in \mathcal{P}$ altında sonludur. @thm:smod-order-complete gereğince sıralanmış örneklem $\mathcal{P}$ için yeterli ve tamdır. Demek ki kare kayıp için @thm:unbi-convex-loss iddiayı verir.
:::

$\lvert h(x) \rvert \le C (1 + \lvert x_1 \rvert^q + \cdots + \lvert x_r \rvert^q)$ ise bütün $Q_\eta$ dağılımları koşulu sağlar, çünkü yoğunlukları her kuvvetten hızlı azalır. Demek ki $\mathcal{P}$, yoğunluğu ve $2q$. mertebeden sonlu momenti olan bütün dağılımların kümesi olabilir.

## Varyans

$1 \le c \le r$ için $h_c(x_1, \ldots, x_c) = E \, h(x_1, \ldots, x_c, X_{c + 1}, \ldots, X_r)$ olsun; bu, $c$ değişken bilindiğinde çekirdeğin ortalamasıdır. $\zeta_c = \operatorname{Var} h_c(X_1, \ldots, X_c)$ olsun.

::: theorem thm:unbi-u-variance (Hoeffding formülü) {lean="none: Mathlib has no U-statistics"}
$X_1, \ldots, X_n$ bağımsız ve aynı dağılımlı olsun ve $E \, h(X_1, \ldots, X_r)^2 < \infty$ olsun. O zaman
$$ \operatorname{Var} U_n = \binom nr^{-1} \sum_{c=1}^r \binom rc \binom{n - r}{r - c} \zeta_c . $$ {#eq:unbi-u-variance}
$n \to \infty$ iken $n \operatorname{Var} U_n \to r^2 \zeta_1$ olur. $\zeta_1 = 0$ ise $r \ge 2$ için $n^2 \operatorname{Var} U_n \to \frac12 r^2 (r - 1)^2 \zeta_2$ olur.
:::

::: proof
@thm:fub-fubini gereğince $h_c$ hemen her yerde tanımlıdır ve $h_c(X_1, \ldots, X_c)$, $X_1, \ldots, X_c$ verildiğinde $h(X_1, \ldots, X_r)$'nin koşullu ortalamasıdır. Demek ki $\zeta_c \le \zeta_r < \infty$'dur.

$r$ indisten oluşan bir $A$ kümesi için $h(X_A)$ yazın. $A$ ve $B$'nin $c$ ortak indisi olsun. $c$ ortak değişken verildiğinde $h(X_A)$ ve $h(X_B)$ bağımsızdır ve koşullu ortalamaları aynı $h_c$'dir. Demek ki $E \, h(X_A) h(X_B) = E \, h_c^2$ olur ve kovaryans $\zeta_c$'dir. $c = 0$ için kovaryans $0$'dır. $A$ için $\binom nr$ seçim, sonra $\lvert A \cap B \rvert = c$ olan $B$ için $\binom rc \binom{n - r}{r - c}$ seçim vardır. Bütün kovaryansların toplamının $\binom nr^2$'ye bölümü @eq:unbi-u-variance formülüdür.

Sabit $r$ ve $c$ için $n^c \binom{n - r}{r - c} / \binom nr \to \frac{r!}{(r - c)!}$ olur. Demek ki birinci terimin $n$ katı $r^2 \zeta_1$'e, ikincinin $n^2$ katı $\binom r2 \, r (r - 1) \zeta_2$'ye yakınsar. Öteki terimler daha küçüktür.
:::

::: example ex:unbi-u-variance (İki çekirdek)
*Örneklem varyansı.* $X$'in ortalaması $0$, varyansı $\sigma^2$ ve dördüncü momenti $\mu_4$ olsun. O zaman $h_1(x) = \frac12 (x^2 + \sigma^2)$, dolayısıyla $\zeta_1 = \frac14 (\mu_4 - \sigma^4)$'tür. Ayrıca $\zeta_2 = \frac14 (2 \mu_4 + 6 \sigma^4) - \sigma^4 = \frac12 (\mu_4 + \sigma^4)$'tür. Buradan
$$ \operatorname{Var} S^2 = \frac{4(n - 2) \zeta_1 + 2 \zeta_2}{n(n - 1)} = \frac1n \Big( \mu_4 - \frac{n - 3}{n - 1} \sigma^4 \Big) . $$ {#eq:unbi-variance-of-variance}
Normal bir dağılım için $\mu_4 = 3 \sigma^4$'tür ve bu $\frac{2 \sigma^4}{n - 1}$'dir. $X = \pm 1$ değerlerinin her birinin olasılığı $\frac12$ ise $\mu_4 = \sigma^4 = 1$'dir. Demek ki $\zeta_1 = 0$'dır ve varyans yalnızca $\frac{2}{n(n - 1)}$'dir.

*Wilcoxon'ın çekirdeği.* Dağılımın $0$ etrafında simetrik bir yoğunluğu ve $F$ dağılım fonksiyonu olsun. O zaman $h_1(x) = P(X_2 > -x) = F(x)$'tir. $F(X_1)$ değişkeni $(0, 1)$ üzerinde düzgün dağılımlıdır, bu yüzden $\zeta_1 = \frac{1}{12}$'dir. Gösterge için $\zeta_2 = \frac14$'dir. Demek ki bütün bu dağılımlar için $\operatorname{Var} U_n = \frac{2n - 1}{6n(n - 1)}$ ve $n \operatorname{Var} U_n \to \frac13$ olur.
:::

$\zeta_1 > 0$ ise büyük $n$ için $U_n$'nin dağılımı neredeyse normaldir (Kısım 6.4). $\zeta_1 = 0$ durumuna yozlaşmış denir ve limit dağılım başka bir dağılımdır.

::: check chk:unbi-u-statistics
1. $\binom n2^{-1} \sum_{i < j} X_i X_j$'yi $\bar X$ ve $S^2$'nin bir fonksiyonu olarak yazın. Neyi kestirir? $\zeta_1$ ne zaman $0$'dır?
2. Hangi çekirdek, sabit bir $t$ için $F(t)$'nin bir yansız kestiricisini verir? Varyansını @eq:unbi-u-variance ile hesaplayın.
3. Üç değer $-1, 2, 4$'tür. İşaretli rank istatistiği $W^+$'yı ranklarla ve çiftlerle hesaplayın.
:::
