---
title: "Bir fonksiyonu kesmek"
source: content/N13-harmonic-analysis/04-singular-integrals/02-hcz-decomposition.md
source_hash: "3d90b164"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 2'de $f$'yi bir $\alpha$ yüksekliğinde kestik: bir parça, $|f| \le \alpha$ olan yerde $f$ idi, öteki de geri kalandı. Birbirini götürmeye dayanan bir operatör için bu yetmez, çünkü büyük parçanın kendi içinde birbirini götürmesi yoktur. Onun yerine, desteğinin her parçası üzerindeki integrali $0$ olan bir fonksiyon koymak istiyoruz. Parçalar küp olmalı ve örtüşmemelidir. @sec:hmx-dyadic kısmının durma küplerinin bu özellikleri vardır.

::: theorem thm:hcz-decomposition (Calderón-Zygmund ayrışımı) {lean="none: new; Mathlib has no dyadic cubes and no decomposition of this kind"}
$f \in L^1(\mathbb{R}^n)$ ve $\alpha > 0$ olsun. $Q_1, Q_2, \dots$, üzerlerinde $|f|$'nin ortalaması $\alpha$'nın üstünde olan en büyük dyadik küpler olsun. Bunlar ayrıktır ve sayıları sonlu ya da $0$ olabilir. O zaman
$$ f = g + b , \qquad b = \sum_k b_k , $$ {#eq:hcz-decomposition}
burada $g$ ve $b_k$'lerin şu özellikleri vardır.

1. Hemen her yerde $|g| \le 2^n \alpha$, $\lVert g \rVert_1 \le \lVert f \rVert_1$ ve $\lVert g \rVert_2^2 \le 2^n \alpha \, \lVert f \rVert_1$'dir.
2. $Q_k$ dışında $b_k = 0$, $\int b_k \, dx = 0$ ve $\lVert b_k \rVert_1 \le 2 \int_{Q_k} |f| \, dx \le 2^{n+1} \alpha \, |Q_k|$'dir.
3. $\sum_k |Q_k| \le \frac1\alpha \lVert f \rVert_1$'dir.
4. $1 \le p < \infty$ olmak üzere $f \in L^p(\mathbb{R}^n)$ de ise $\lVert g \rVert_p \le \lVert f \rVert_p$ ve $\lVert b_k \rVert_p \le 2 \lVert f 1_{Q_k} \rVert_p$'dir ve $\sum_k b_k$, $L^p$'de yakınsar.
:::

::: proof
$|f|$'nin bir $Q$ küpü üzerindeki ortalaması en çok $\lVert f \rVert_1 / |Q|$'dir. Demek ki ortalaması $\alpha$'nın üstünde olan dyadik küplerin kenarları sınırlıdır ve @prop:hmx-dyadic-cubes gereğince bunların her biri bir en büyük küpün içindedir ve en büyük küpler ayrıktır. @eq:hmx-stopping ve @eq:hmx-stopping-outside gereğince
$$ \alpha < \frac{1}{|Q_k|} \int_{Q_k} |f| \, dx \le 2^n \alpha , \qquad |f| \le \alpha \ \text{ hemen her yerde, şunun dışında: } \bigcup_k Q_k . $$ {#eq:hcz-stopping}
Soldaki eşitsizlik $|Q_k| < \frac1\alpha \int_{Q_k} |f| \, dx$ der. $k$ üzerinden toplam 3. maddeyi verir.

$m_k$, $f$'nin $Q_k$ üzerindeki ortalaması olsun. Her $k$ için $Q_k$ üzerinde $g = m_k$, küplerin dışında $g = f$ koyun ve $b_k = (f - m_k) 1_{Q_k}$ olsun. O zaman her noktada $f = g + \sum_k b_k$'dir, çünkü toplamın en çok bir terimi $0$'dan farklıdır, ve $\int b_k \, dx = 0$'dır. $Q_k$ üzerinde @eq:hcz-stopping gereğince $|g| = |m_k| \le 2^n \alpha$'dır.

$1 \le p < \infty$ için Hölder eşitsizliği $|m_k|^p |Q_k| \le \int_{Q_k} |f|^p \, dx$ verir. Küplerin dışında $g = f$'dir, dolayısıyla $\lVert g \rVert_p \le \lVert f \rVert_p$'dir. Ayrıca $\lVert b_k \rVert_p \le \lVert f 1_{Q_k} \rVert_p + |m_k| |Q_k|^{1/p} \le 2 \lVert f 1_{Q_k} \rVert_p$'dir. $p = 1$ için bunlar, $\int |g|^2 \, dx \le 2^n \alpha \int |g| \, dx$ ile birlikte, 1. ve 2. maddelerin geri kalan iddialarıdır. $b_k$'ler ayrık kümeler üzerinde yaşar, dolayısıyla
$$ \Big\lVert \sum_{k > N} b_k \Big\rVert_p^p = \sum_{k > N} \lVert b_k \rVert_p^p \le 2^p \sum_{k > N} \int_{Q_k} |f|^p \, dx . $$
$f \in L^p$ ise bu, $N \to \infty$ iken $0$'a yakınsar. Demek ki seri $L^p$'de yakınsar.
:::

Buna $f$'nin $\alpha$ yüksekliğindeki **Calderón-Zygmund ayrışımı** (Calderón-Zygmund decomposition) denir. $g$'ye iyi parça, $b_k$'lere kötü parçalar deriz. Küplerin birleşimi, @thm:hmx-dyadic teoreminin $\{M_d f > \alpha\}$ kümesidir.

::: example ex:hcz-one-cube (Tek bir küp)
Doğru üzerinde $f = 8 \cdot 1_{[0, 1/8)}$ olsun, dolayısıyla $\lVert f \rVert_1 = 1$'dir, ve $\alpha = 1$ olsun. $[0, \frac18)$, $[0, \frac14)$, $[0, \frac12)$ ve $[0, 1)$ üzerindeki ortalamalar $8$, $4$, $2$ ve $1$'dir. Sonuncusu $\alpha$'nın üstünde değildir, dolayısıyla biricik durma küpü $Q_1 = [0, \frac12)$'dir. İyi parça $g = 2 \cdot 1_{[0, 1/2)}$'dir ve izin verilen en büyük değeri, $2^n \alpha = 2$'yi alır. $b_1$ kötü parçası $[0, \frac18)$ üzerinde $6$, $[\frac18, \frac12)$ üzerinde $-2$'dir ve integrali $\frac68 - \frac68 = 0$'dır. 3. maddede iki taraf $\frac12$ ve $1$'dir.
:::

@fig:hcz-good-bad üç fonksiyonu, farklı büyüklükte iki küpü olan başka bir $f$ için gösteriyor. @fig:hcz-cubes içinde büyük bir kare $f$'nin sivri doruğunu örter ve bir başkası tepenin büyük bölümünü örter. Küçük kareler, $f$'nin yüksekliğin üstünde olduğu kümenin kenarı boyunca yer alır.

::: figure fig:hcz-good-bad {fig=n13-hcz-good-bad width=0.95}
$\alpha = 1$ yüksekliği (kesikli) için, $[0, 8)$ üzerinde bir $f$ basamak fonksiyonu, $g$ iyi parçası ve $b$ kötü parçası. $[0, 2)$ ve $[4, 8)$ durma aralıkları gölgelidir. Bunların her birinde $g$, $f$'nin ortalamasıdır, yani $\frac32$ ve $\frac98$'dir, ve $b$'nin integrali $0$'dır. Dışlarında $g = f$ ve $b = 0$'dır.
:::

::: figure fig:hcz-cubes {fig=n13-hcz-cubes width=0.95}
Solda: birim kare üzerinde, $1024$ küçük karenin her birinde sabit olan ve büyük olduğu yerde daha koyu gösterilen bir $f$ fonksiyonu ve $\alpha = 1$ yüksekliğindeki $21$ durma karesi. $f$'nin bunların her biri üzerindeki ortalaması $1$'in üstündedir ve en çok $4$'tür. Sağda: aynı gri ölçeğiyle $g$ iyi parçası. Her durma karesinde sabit ortalama değerdir, dışarıda $f$'dir.
:::

$|g| \le 2^n \alpha$ sınırı, öncülünün ortalaması en çok $\alpha$ olan en büyük küpte durduğumuzu kullanır. Keyfî bir küçük küp üzerindeki ortalama istediğimiz kadar büyük olabilir.

::: check chk:hcz-decomposition
1. $f = 8 \cdot 1_{[0, 1/8)}$'in $\alpha = 3$ ve $\alpha = 9$ yüksekliklerindeki ayrışımını bulun.
2. Hemen her yerde $|f| \le \alpha$ ise ayrışım nedir?
3. $f \ge 0$ olsun. $g \ge 0$ mıdır? $|b| \le f$ midir?
:::
