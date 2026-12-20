---
title: Metrik durum
source: content/G1-topology/07-urysohn-tietze/01-ury-metric.md
source_hash: "b5f1fd79"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$A$ ve $B$, bir $X$ metrik uzayının ayrık, boş olmayan kapalı kümeleri olsun. @prop:mcont-urysohn gereğince
$$ g(x) = \frac{d(x, A)}{d(x, A) + d(x, B)} $$
fonksiyonu süreklidir ve $A$ üzerinde $g = 0$, $B$ üzerinde $g = 1$ olur. Normal bir uzayda uzaklık yoktur, bu yüzden böyle bir fonksiyona ulaşmak için başka bir yola ihtiyacımız var. Bu yol, $g$'nin küçük olduğu kümelerden geçer.

## Seviye kümeleri

$0 < r \le 1$ için $U_r = \{ x : g(x) < r \}$ olsun. $g$ sürekli olduğundan her $U_r$ açıktır. Her biri $A$'yı içerir ve $U_1 = X \setminus B$ olur. $r < s$ için $\{ x : g(x) \le r \}$ kapalı kümesi $U_r$'yi içerir, dolayısıyla $\overline{U_r}$'yi de içerir ve $U_s$'nin içinde kalır. Böylece
$$ A \subseteq U_r, \qquad \overline{U_r} \subseteq U_s \quad \text{eğer } r < s, \qquad U_1 = X \setminus B . $$ {#eq:ury-nested}
$g$ fonksiyonu bu kümelerden okunabilir: $g(x)$, $x \in U_r$ olacak şekildeki $r$ değerlerinin infimumudur. Genel ispatın planı, yalnızca normallikten yararlanarak @eq:ury-nested özelliklerine sahip açık kümeler kurmak, sonra fonksiyonu bu infimumla tanımlamaktır. İkinci adım yalnızca sayılabilir çoklukta küme ister ve her topolojik uzayda çalışır.

## İç içe açık kümelerden bir fonksiyon

$\mathbb{R}$'nin $[0, 1]$ ile birden fazla noktada kesişen her açık aralığı $D$'den bir nokta içeriyorsa, $D \subseteq [0, 1]$ kümesine $[0, 1]$ içinde yoğun denir. $0 \le k \le 2^n$ olmak üzere $k/2^n$ biçimindeki dyadik rasyonel sayılar böyle bir küme oluşturur.

::: lemma lem:ury-family (İç içe açık kümelerden bir fonksiyon)
$X$ bir topolojik uzay, $D$ de $[0, 1]$'in $1 \in D$ olan yoğun bir alt kümesi olsun. $(U_r)_{r \in D}$, $r < s$ olduğunda $\overline{U_r} \subseteq U_s$ koşulunu sağlayan, $X$'in açık kümeleri olsun. Şu fonksiyonu tanımlayın:
$$ f(x) = \inf \big( \{ r \in D : x \in U_r \} \cup \{ 1 \} \big) . $$
O zaman $f \colon X \to [0, 1]$ süreklidir. Ayrıca $\overline{U_r}$ üzerinde $f \le r$ ve $U_r$ dışında $f \ge r$ olur.
:::

::: proof
Önce iki eşitsizliği gösterelim. $x \in \overline{U_r}$ olsun. $D$'de $s > r$ olan her $s$ için $x \in \overline{U_r} \subseteq U_s$ olur, dolayısıyla $f(x) \le s$ bulunur. $r < 1$ iken bu $s$ değerleri $r$'ye istediğimiz kadar yaklaşır, bu yüzden $f(x) \le r$ olur. $r = 1$ iken sınır açıktır. Şimdi $x \notin U_r$ olsun. $D$'de $s < r$ için $U_s \subseteq \overline{U_s} \subseteq U_r$ olur, dolayısıyla $x \notin U_s$ bulunur. Yani $x \in U_s$ olan her $s$, $r$'den büyüktür ve $f(x) \ge r$ olur.

@prop:tmap-subbasis-test gereğince $f^{-1}([0, a))$ ve $f^{-1}((b, 1])$ kümelerinin açık olduğunu göstermek yeter, çünkü $[0, a)$ ve $(b, 1]$ kümeleri $[0, 1]$'in bir alt tabanını oluşturur. $0 < a \le 1$ alın; $a > 1$ için birinci küme $X$'tir. $f(x) < a$ ise, infimumun tanımı gereğince $r < a$ olan ve $x \in U_r$ sağlayan bir $r \in D$ vardır. Tersine, $r < a$ için $x \in U_r$ ise $f(x) \le r < a$ olur. Böylece
$$ f^{-1}([0, a)) = \bigcup_{r \in D, \, r < a} U_r , $$
açık kümelerin bir birleşimidir. Şimdi $0 \le b < 1$ alın. $f(x) > b$ ise, $D$'de $b < r < s < f(x)$ olan $r < s$ seçin. O zaman $x \notin U_s$ olur, çünkü aksi hâlde $f(x) \le s$ olurdu. Dolayısıyla $x \notin \overline{U_r}$ bulunur. Tersine, $r > b$ için $x \notin \overline{U_r}$ ise $x \notin U_r$ olur ve $f(x) \ge r > b$ çıkar. Böylece
$$ f^{-1}((b, 1]) = \bigcup_{r \in D, \, r > b} \big( X \setminus \overline{U_r} \big) , $$
yine açık kümelerin bir birleşimidir.
:::

$D = (0, 1]$ ile metrik $g$ fonksiyonunun seviye kümeleri için lemma $f = g$ sonucunu geri verir. Genel durumda $D$ olarak dyadik rasyonel sayıları alacağız, çünkü her biri için bir küme tek tek seçilebilir. Lemma, $A \subseteq U_r$ olmasını ya da $U_1 = X \setminus B$ olmasını istemez. Bu koşullar yalnızca $f$'nin değerlerini belirler: $A \subseteq U_0$ ise $A$ üzerinde $f = 0$ olur, $U_1 = X \setminus B$ ise $B$ üzerinde $f = 1$ olur.

::: check chk:ury-metric
1. $X = \mathbb{R}$, $A = \{ 0 \}$ ve $B = \{ 1 \}$ olsun. $0 < r \le 1$ için $U_r = \{ g < r \}$ kümelerini bulun.
2. @lem:ury-family lemmasında $X = \mathbb{R}$ alın ve $[0, 1]$'in dyadik rasyonel sayıları olan $r$ için $U_r = (-\infty, r)$ olsun. $f$ nedir?
3. @lem:ury-family lemmasının ispatı neden $b$ ile $f(x)$ arasında bir nokta değil, $r < s$ olan iki nokta seçer?
:::
