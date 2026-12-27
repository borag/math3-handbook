---
title: Yardımcı polinom
source: content/T8-diophantine-approximation/09-subspace-theorem/04-dsub-index.md
source_hash: "2ee3398f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım boyunca $L_1, \dots, L_n$ gerçek cebirsel katsayılı bağımsız formlar, $K$ katsayıların cismi, $d = [K : \mathbb{Q}]$, $c \in \mathbb{R}^n$ vektörü $\sum c_i = 0$ ve $\lvert c_i\rvert \leq 1$ koşullarını sağlayan bir vektör ve $0 < \delta \leq 1$ olsun.

## Hiperdüzlemler boyunca indeks

$X_h = (X_{h1}, \dots, X_{hn})$, $h = 1, \dots, m$ olsun ve $P$, bütün $mn$ değişkenin bir polinomu olsun. $P$, her $X_h$ bloğunda $r_h$ dereceli homojen ise ona *$r = (r_1, \dots, r_m)$ dereceli çoklu homojen* denir. $S_h \subset \mathbb{R}^n$ kümeleri $0$'dan geçen hiperdüzlemler ve $w_h \notin S_h$ olsun. Şu açılımı yazın:
$$ P(s_1 + t_1w_1, \dots, s_m + t_mw_m) = \sum_jF_j(s)\,t_1^{j_1}\cdots t_m^{j_m} \qquad (s_h \in S_h) . $$ {#eq:dsub-expansion}

::: definition def:dsub-index-planes (Hiperdüzlemler boyunca indeks) {lean="none: Mathlib has no index of a polynomial"}
$P \neq 0$ polinomunun $S = S_1 \times \dots \times S_m$ boyunca *indeksi*, $S$ üzerinde $F_j \neq 0$ olan $j$'lerin $j_1/r_1 + \dots + j_m/r_m$ ağırlıklarının en küçüğüdür.
:::

İndeks $w_h$'lere bağlı değildir: $w_h$ yerine $a \neq 0$ ve $s'_h \in S_h$ olmak üzere $aw_h + s'_h$ koymak, açılımı $F_j(s + ts')\,(at)^j$ terimlerine dönüştürür. $n = 2$ için hiperdüzlemler doğrulardır ve indeks, Bölüm 8'de tanımlanan, bir rasyonel noktadaki indekstir (@def:drot-index).

## Sayma

$P$'yi formlar cinsinden yazarız. $\sum_ij_{hi} = r_h$ koşulunu sağlayan $\prod_h\prod_iL_i(X_h)^{j_{hi}}$ çarpımları, $r$ dereceli çoklu homojen polinomların bir tabanıdır, dolayısıyla
$$ P = \sum_Ja_J\prod_{h=1}^m\prod_{i=1}^nL_i(X_h)^{j_{hi}} , \qquad J = (j_{hi}) . $$ {#eq:dsub-in-forms}
$Q_1, \dots, Q_m \geq 1$, $E_h = r_h\log Q_h$, $\Lambda = \min_hE_h$ olsun ve bütün $h$ için $\beta_h = E_h/\Lambda \leq \rho$ olduğunu varsayalım. $\beta = \sum\beta_h$ olsun, dolayısıyla $\beta \geq m$ olur; ayrıca şunu tanımlayalım:
$$ T_i(J) = \sum_{h=1}^m\beta_h\Bigl(\frac{j_{hi}}{r_h} - \frac1n\Bigr) . $$
Bütün $h$ ve $i$ için $\lvert L_i(x_h)\rvert \leq Q_h^{c_i}$ ise $J$'nin teriminin $(x_1, \dots, x_m)$ noktasındaki değeri en çok $\prod_hQ_h^{\sum_ic_ij_{hi}} = \exp(\Lambda\sum_ic_iT_i(J))$ olur, çünkü $\sum_ic_i = 0$. Az sayıda $J$ için $\lvert T_i(J)\rvert$ büyüktür ve bunu göstermeye Chebyshev eşitsizliği yeter.

$J$'yi bütün $J$'ler üzerinde düzgün dağılımla rastgele seçin; böylece bloklar bağımsız olur. Sabit bir $i$ için $j_{hi}$'nin beklenen değeri simetri gereği $r_h/n$'dir, dolayısıyla $Y_h = \beta_h(j_{hi}/r_h - \frac1n)$ için beklenen değer $0$'dır. Değerleri $\beta_h$ uzunluğunda bir aralıkta, orta noktadan en çok $\beta_h/2$ uzaklıkta bulunur, dolayısıyla varyansı en çok $\beta_h^2/4$'tür. $T_i = \sum_hY_h$ olduğundan $T_i$'nin varyansı en çok $\frac14\sum\beta_h^2 \leq \frac14\rho\beta$ olur. $\beta \geq m$ ile her $L_i$ formu için şunu elde ederiz:
$$ \operatorname{P}(\lvert T_i(J)\rvert > \varepsilon\beta) \leq \frac{\rho\beta}{4\varepsilon^2\beta^2} \leq \frac\rho{4\varepsilon^2m} . $$ {#eq:dsub-count}
@lem:drot-counting içindeki sınırın genel hâli olan Hoeffding eşitsizliği [@hoeffding1963] üstel olarak küçük bir pay verir, ama buna ihtiyacımız yoktur.

## Polinom

::: proposition prop:dsub-polynomial (Yardımcı polinom) {lean="none: Mathlib has no Siegel lemma over a number field"}
$\varepsilon > 0$ ve $nd\rho \leq 2\varepsilon^2m$ olsun. Yalnızca formlara bağlı bir $C \geq 1$ sayısı ve $r$ dereceli çoklu homojen, tam sayı katsayılı bir $P \neq 0$ polinomu vardır, öyle ki

1. en az bir $i$ için $\lvert T_i(J)\rvert > \varepsilon\beta$ olan her $J$ için $a_J = 0$;
2. $H(P) \leq C^{r_1 + \dots + r_m}$ ve bütün $J$'ler için $\lvert a_J\rvert \leq C^{r_1 + \dots + r_m}$.
:::

::: proof
Bilinmeyenler $P$'nin katsayılarıdır; her tek terimli için bir tane vardır. Sayıları $N = \prod_h\binom{r_h + n - 1}{n - 1}$'dir; bu aynı zamanda $J$'lerin sayısıdır ve $N \leq 2^{n(r_1 + \dots + r_m)}$ olur. Koşullar, kötü $J$'ler için $a_J = 0$ olmasıdır. @eq:dsub-count gereğince $n$ formun her biri için bunlardan en çok $\rho N/(4\varepsilon^2m)$ tane vardır, dolayısıyla toplamda en çok $N/(2d)$ tane vardır.

$\mu_{ki}$ sayıları $M^{-1}$'in elemanları, $b \geq 1$ de bütün $b\mu_{ki}$'leri cebirsel tam sayı yapan bir tam sayı olsun. $a_J$ katsayısı, $X_{hk} = \sum_i\mu_{ki}Y_{hi}$ konulduğunda $P$'deki $\prod Y_{hi}^{j_{hi}}$'nin katsayısıdır. $P$'nin bir tek terimlisi, her biri $n$ terimli $\sum r_h$ toplamın çarpımına dönüşür. Dolayısıyla $b^{\sum r_h}a_J$, $P$'nin katsayılarının bir doğrusal formudur; bu formun katsayıları $K$'nin tam sayılar halkasındadır ve eşlenikleri en çok $A^{\sum r_h}$'dir. Burada $A = nb\max\lvert\sigma(\mu_{ki})\rvert$ olup maksimum bütün $\sigma$ eşlenikleri üzerinden alınır.

Sistemin $N$ bilinmeyeni ve $M' \leq N/(2d)$ denklemi vardır, dolayısıyla $dM' \leq N/2$ ve $dM'/(N - dM') \leq 1$ olur. $K$ üzerinde Siegel lemması (@cor:dgsc-siegel-number-field), hepsi birden $0$ olmayan ve $H(P) \leq c_KNA^{\sum r_h} \leq (c_K2^nA)^{\sum r_h}$ koşulunu sağlayan tam sayı katsayılar verir. Aynı açılım her $\lvert a_J\rvert$'yi $N\,(n\max\lvert\mu_{ki}\rvert)^{\sum r_h}H(P)$ ile sınırlar. $C$ olarak iki sabitin büyüğünü alın.
:::

## Düzlemler üzerinde sıfır olma

::: lemma lem:dsub-vanishing (Polinom düzlemler üzerinde sıfır olur) {lean="none: Mathlib has no index of a polynomial"}
$\varepsilon = \delta/(4n)$ olsun, $P$ @prop:dsub-polynomial içindeki gibi olsun ve $\theta = \delta m/(8\rho)$ olsun. Her $h$ için $\Pi_c(Q_h)$ cismi $\lambda_{n-1}(Q_h) \leq Q_h^{-\delta}$ koşulunu sağlasın ve $S_h$, ilk $n - 1$ minimuma ulaşan $v_{h1}, \dots, v_{h,n-1}$ vektörlerinin germesi olsun. Yalnızca formlara ve $\delta$'ya bağlı öyle bir $C'$ sayısı vardır ki bütün $h$ için $C' < Q_1 \leq Q_h$ ise $P$'nin $S_1 \times \dots \times S_m$ boyunca indeksi en az $\theta$ olur.
:::

::: proof
Her $h$ için bir $w_h \notin S_h$ standart taban vektörü seçin. @eq:dsub-expansion içinde $X_h = \sum_ky_{hk}v_{hk} + t_hw_h$ koyun. Elde edilen $G(y, t)$ tam sayı katsayılıdır ve $t^j$'nin katsayısı, $y$ koordinatlarında $F_j$'dir. $G$'nin, ağırlığı $\theta$'dan küçük olan $t^j$'deki her katsayısının $1$'den küçük, dolayısıyla $0$ olduğunu gösteririz.

$L_i(X_h) = Q_h^{c_i}(\sum_ky_{hk}u_{hik} + t_hz_{hi})$ yazın. O zaman $v_{hk}$'lerin seçimi gereği $\lvert u_{hik}\rvert \leq Q_h^{-\delta}$ olur ve $\lvert c_i\rvert \leq 1$ olduğundan bir $A'$ sabitiyle $\lvert z_{hi}\rvert \leq A'Q_h$ olur. @eq:dsub-in-forms içindeki $J$ terimini açın. Bu terimin $y^\mu t^j$'deki katsayısı en çok şudur:
$$ (nA')^{\sum r_h}\exp\Bigl(\Lambda\sum_ic_iT_i(J)\Bigr)\prod_hQ_h^{-\delta r_h}\prod_hQ_h^{2j_h} . $$
İlkinden sonraki üç çarpan sırasıyla en çok $e^{\Lambda n\varepsilon\beta}$, $e^{-\Lambda\delta\beta}$ ve $e^{2\Lambda\rho\theta}$'dır, çünkü yalnızca iyi $J$'ler için $a_J \neq 0$ olabilir, $\sum_hE_h = \Lambda\beta$ ve $\sum_hj_hE_h/r_h \leq \rho\Lambda\sum j_h/r_h < \rho\Lambda\theta$ olur. Burada $n\varepsilon\beta = \frac{\delta\beta}4$ ve $2\rho\theta = \frac{\delta m}4 \leq \frac{\delta\beta}4$'tür. Dolayısıyla çarpım en çok $e^{-\Lambda\delta\beta/2} = \prod_hQ_h^{-\delta r_h/2}$ olur.

$N \leq 2^{n\sum r_h}$ terim vardır ve $\lvert a_J\rvert \leq C^{\sum r_h}$ olur. Dolayısıyla $G$'nin katsayısı en çok $(2^nCnA')^{\sum r_h}\,Q_1^{-\delta\sum r_h/2}$'dir. Bu, $Q_1 > C' = (2^nCnA')^{2/\delta}$ için $1$'den küçüktür.
:::

::: check chk:dsub-index
1. $n = 2$, $m = 1$ ve $L_1 = x_1$, $L_2 = x_2$ için, $\varepsilon = \frac14$ ve $r_1 = 8$ alındığında hangi $J$'ler kötüdür?
2. $G$'nin katsayısı neden öbür $Q_h$'ler olmadan $Q_1$'in bir kuvvetiyle sınırlanabilir?
3. @lem:dsub-vanishing ispatı, yalnızca $\lambda_1(Q_h) \leq Q_h^{-\delta}$ koşulunu değil, $\lambda_{n-1}(Q_h) \leq Q_h^{-\delta}$ koşulunu nerede kullanır?
:::
