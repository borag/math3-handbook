---
title: İzdüşümler
source: content/P7-mathematical-statistics/06-delta-method/04-dlth-projections.md
source_hash: "984e642d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Birçok istatistik bir toplama yakındır. En iyi yaklaşım hangi toplamdır ve ne zaman limit dağılımını verecek kadar iyidir?

## En iyi toplam

$X_1, \ldots, X_n$ bağımsız olsun, dağılımlarının aynı olması gerekmez. $\mathcal{S}$, $g_i$'ler ölçülebilir ve $E g_i(X_i)^2 < \infty$ olmak üzere bütün $\sum_i g_i(X_i)$ toplamlarının kümesi olsun. $E T^2 < \infty$ olan bir $T = T(X_1, \ldots, X_n)$ istatistiği için şunu alalım:
$$ \hat T = \sum_{i=1}^n E(T \mid X_i) - (n - 1) E T . $$ {#eq:dlth-projection}
Bu, $T$'nin **Hájek izdüşümü**dür (Hájek projection).

::: theorem thm:dlth-hajek-projection (Hájek izdüşümü) {lean="none: not in Mathlib"}
1. Her $S \in \mathcal{S}$ için $E (T - \hat T) S = 0$'dır. Demek ki $\hat T$, hemen hemen kesin olarak, $\mathcal{S}$'nin en küçük $E(T - S)^2$ uzaklığına sahip tek elemanıdır. Ayrıca $E \hat T = E T$'dir ve şu sağlanır:
$$ \operatorname{Var} T = \operatorname{Var} \hat T + \operatorname{Var}(T - \hat T) . $$ {#eq:dlth-pythagoras}
2. Her $n$ için $T_n$, $n$ bağımsız değişkenin $0 < \operatorname{Var} T_n < \infty$ olan bir istatistiği olsun. $\operatorname{Var} \hat T_n / \operatorname{Var} T_n \to 1$ ise $(T_n - E T_n)/\operatorname{sd} T_n$ ile $(\hat T_n - E T_n)/\operatorname{sd} \hat T_n$'nin farkı $L^2$'de $0$'a gider. Demek ki birinin bir limit dağılımı varsa ötekinin de limit dağılımı odur.
:::

::: proof
1. $i \ne j$ için $X_i$ ve $X_j$ değişkenleri bağımsızdır, dolayısıyla $E(E(T \mid X_i) \mid X_j) = E T$'dir. Bu yüzden $E(\hat T \mid X_j) = E(T \mid X_j) + (n - 1) E T - (n - 1) E T = E(T \mid X_j)$ olur. Demek ki her $j$ için $E(T - \hat T \mid X_j) = 0$ ve $E (T - \hat T) g_j(X_j) = 0$'dır. $j$ üzerinden toplam birinci iddiadır. $\hat T - S \in \mathcal{S}$ olduğundan $E(T - S)^2 = E(T - \hat T)^2 + E(\hat T - S)^2$ elde ederiz. Sabit bir $S$ durumu ortalamaları ve @eq:dlth-pythagoras eşitliğini verir.
2. Birinci madde gereğince $\operatorname{Cov}(T_n, \hat T_n) = \operatorname{Var} \hat T_n$'dir. Demek ki farkın ikinci momenti $2 - 2 \operatorname{sd} \hat T_n / \operatorname{sd} T_n \to 0$'dır. Kalan, @lem:dlth-rules lemmasının 3. kuralıdır.
:::

Bir limit dağılımı hakkındaki soru artık iki varyans hakkındaki bir sorudur.

## U-istatistikleri

$h$, mertebesi $r$ olan simetrik bir [[kernel-of-u-statistic|çekirdek]] olsun ve $U_n$, $h$'nin, verinin $r$ elemanlı bütün alt kümeleri üzerinden ortalaması olsun (@def:unbi-u-statistic). $\theta = E \, h(X_1, \ldots, X_r)$ olsun. $h_1(x) = E \, h(x, X_2, \ldots, X_r)$ ve $\zeta_1 = \operatorname{Var} h_1(X_1)$ olsun. Veriler vektör de olabilir; tanım ve ispatlar aynı kalır.

::: theorem thm:dlth-u-statistics (Bir U-istatistiğinin limit dağılımı) {lean="none: not in Mathlib"}
$X_1, X_2, \ldots$ bağımsız ve aynı dağılımlı olsun ve $E \, h(X_1, \ldots, X_r)^2 < \infty$ olsun. O zaman $U_n$, $r (h_1 - \theta)$ fonksiyonuyla asimptotik doğrusaldır:
$$ \sqrt n \, (U_n - \theta) = \frac{r}{\sqrt n} \sum_{i=1}^n \big( h_1(X_i) - \theta \big) + o_P(1) \Rightarrow N(0, r^2 \zeta_1) . $$ {#eq:dlth-u-statistic}
$\zeta_1 = 0$ için limit $0$ noktasıdır.
:::

::: proof
Alt kümelerin $\frac rn$'lik bir payı $i$ indisini içerir. $X_i$ verildiğinde $h$'nin değerinin koşullu beklentisi bu alt kümeler için $h_1(X_i)$, ötekiler için $\theta$'dır. Demek ki $E(U_n \mid X_i) = \theta + \frac rn (h_1(X_i) - \theta)$'dır ve izdüşüm, $n \operatorname{Var} \hat U_n = r^2 \zeta_1$ olmak üzere, $\hat U_n = \theta + \frac rn \sum_i ( h_1(X_i) - \theta )$'dır. @thm:unbi-u-variance gereğince $n \operatorname{Var} U_n \to r^2 \zeta_1$ olur. Şimdi @eq:dlth-pythagoras $n E (U_n - \hat U_n)^2 \to 0$ verir. Demek ki $\sqrt n \, (U_n - \hat U_n) = o_P(1)$'dir ve dağılımı, $\hat U_n$ için merkezî limit teoremi verir.
:::

::: example ex:dlth-signed-pairs (Wilcoxon'ın çekirdeği)
Dağılımın $0$ etrafında simetrik bir yoğunluğu olsun ve $h(x, y) = \mathbf{1}\{x + y > 0\}$ olsun. O zaman $\theta = \frac12$'dir ve @ex:unbi-u-variance örneğinde $h_1 = F$ ve $\zeta_1 = \frac1{12}$ bulunmuştu. Demek ki böyle her dağılım için $\sqrt n \, (U_n - \frac12) \Rightarrow N(0, \frac13)$ olur. Bu, $0$ etrafında simetri için bir test verir: $\sqrt{3n} \, \lvert U_n - \frac12 \rvert > 1.96$ ise reddedin. Daha $n = 15$ iken bile $\operatorname{Var} \hat U_n / \operatorname{Var} U_n = \frac{2(n - 1)}{2n - 1} = 0.966$'dır, dolayısıyla $U_n$ ile $\hat U_n$'nin korelasyonu $0.983$'tür (@fig:dlth-projection).
:::

::: figure fig:dlth-projection {fig=p7-dlth-projection width=0.62}
$N(0, 1)$'den gelen, büyüklüğü $15$ olan $500$ örneklem için @ex:dlth-signed-pairs örneğindeki $U_n$ istatistiği (yükseklik) ve $\hat U_n$ izdüşümü. Doğru, $U_n = \hat U_n$ doğrusudur.
:::

## Yozlaşmış çekirdekler

$\zeta_1 = 0$ ise @thm:dlth-second-order teoreminde olduğu gibi $\sqrt n$ hızı fazla yavaştır. Ortalaması $0$ ve varyansı $1$ olan bir dağılım için $h(x, y) = xy$ çekirdeğinde $h_1 = 0$'dır. Burada standart normal bir $Z$ ile $n U_n = \frac{n}{n - 1} ( n \bar X^2 - P_n x^2 ) \Rightarrow Z^2 - 1$ olur. Genel olarak $h_2(x, y) = E \, h(x, y, X_3, \ldots, X_r)$ olsun ve $\lambda_j$'ler, $L^2(P)$ üzerindeki $g \mapsto E \big( h_2(x, X) - \theta \big) g(X)$ dönüşümünün özdeğerleri olsun. $\zeta_1 = 0$ ise bağımsız standart normal $Z_j$'lerle $n (U_n - \theta) \Rightarrow \binom r2 \sum_j \lambda_j (Z_j^2 - 1)$ olur. Bunu ispatsız ifade ediyoruz; bkz. [@vandervaart1998], Bölüm 12. @exr:dlth-degenerate bunu $r = 2$ ve sonlu sayıda özdeğer için ispatlar.

::: check chk:dlth-projections
1. Ortalamaları $\mu_1$ ve $\mu_2$ olan bağımsız değişkenler için $X_1 X_2$'nin izdüşümünü bulun.
2. $(0, 1)$ üzerinde düzgün iki bağımsız değişken için $T = \max(X_1, X_2)$ olsun. $E(T \mid X_1) = \frac12 (1 + X_1^2)$ olduğunu gösterin.
3. $\hat U_n$ hangi bilinmeyenleri içerir?
:::
