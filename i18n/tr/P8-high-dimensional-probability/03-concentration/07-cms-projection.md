---
title: Rastgele bir izdüşüm
source: content/P8-high-dimensional-probability/03-concentration/07-cms-projection.md
source_hash: "c50cf894"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir veri kümesinin, boyutu büyük bir $n$ sayısı olan bir uzayda $N$ noktası var. Onu, boyutu çok daha küçük bir $m$ sayısı olan bir uzaya gönderip bütün uzaklıkları neredeyse koruyabilir miyiz? Sabit bir izdüşüm çok kötü sonuç verebilir, çünkü farkları çekirdeğinin bir vektörü olan iki noktayı aynı noktaya gönderir. $m$ boyuta rastgele bir izdüşüm, $\sqrt{n/m}$ ile çarpıldığında, her bir uzaklığı $[1 - \varepsilon, 1 + \varepsilon]$ içindeki bir çarpan farkıyla en az $1 - 2e^{-c\varepsilon^2m}$ olasılıkla korur (@thm:cms-projection).

Önce rastgele bir alt uzayın ne olduğunu söyleyelim. $1 \le m \le n$ olsun ve $P$, $m$ boyutlu rastgele bir alt uzaya ortogonal izdüşüm olsun. Her ortogonal $n \times n$ $Q$ matrisi için $QPQ^{\mathsf T}$ ile $P$ aynı dağılıma sahipse, $P$'nin dağılımı dönmeler altında değişmezdir deriz. Bir örnek, $\mathbb{R}^n$ uzayının $m$ bağımsız standart Gauss vektörünün, yani $g_1, \ldots, g_m$ vektörlerinin germesidir. Bu vektörler $1$ olasılıkla doğrusal bağımsızdır, çünkü $n$'den az sayıda vektörün germesinin Lebesgue ölçüsü $0$'dır. $Qg_1, \ldots, Qg_m$ vektörleri aynı ortak dağılıma sahiptir ve onların germesine izdüşüm $QPQ^{\mathsf T}$'dir.

::: theorem thm:cms-projection (Rastgele bir izdüşümün uzunluğu) {lean="none: Mathlib has no law of a random subspace"}
Şu özelliği taşıyan evrensel bir $c > 0$ sabiti vardır. $1 \le m \le n$ olsun ve $P$, $\mathbb{R}^n$ uzayının $m$ boyutlu rastgele bir alt uzayına, dağılımı dönmeler altında değişmez olan izdüşüm olsun. O zaman her sabit $x \in \mathbb{R}^n$ ve her $\varepsilon > 0$ için
$$ (1 - \varepsilon) \sqrt{\frac mn} \, \lvert x \rvert \le \lvert Px \rvert \le (1 + \varepsilon) \sqrt{\frac mn} \, \lvert x \rvert $$ {#eq:cms-projection}
eşitsizlikleri en az $1 - 2e^{-c\varepsilon^2m}$ olasılıkla sağlanır. $c = \frac1{36\pi^2}$ sabiti yeterlidir.
:::

Fikir, rolleri değiş tokuş etmektir: sabit bir vektör ile rastgele bir alt uzayın birbirine göre konumu, rastgele bir vektör ile sabit bir alt uzayın birbirine göre konumuyla aynıdır. Rastgele bir $\theta$ noktasının sabit bir alt uzaya izdüşümünün uzunluğu, $\theta$'nın $1$-Lipschitz bir fonksiyonudur, dolayısıyla @thm:cms-sphere uygulanır.

::: proof
$x = 0$ için iddia aşikârdır, dolayısıyla homojenlik gereğince $\lvert x \rvert = 1$ olduğunu varsayabiliriz. $P_0$, ilk $m$ koordinata izdüşüm olsun.

*Rastgele bir nokta ve sabit bir alt uzay.* $a \ge 0$ olsun. Her $\xi \in S^{n-1}$ için $Qx = \xi$ olan ortogonal bir $Q$ matrisi vardır. $\lvert P\xi \rvert = \lvert PQx \rvert = \lvert Q^{\mathsf T}PQx \rvert$ olduğundan ve $Q^{\mathsf T}PQ$ matrisi $P$'nin dağılımına sahip olduğundan $\mathbb{P}(\lvert Px \rvert \le a) = \mathbb{P}(\lvert P\xi \rvert \le a)$ elde ederiz. $\xi$ üzerinden $\sigma_{n-1}$ ölçüsüyle ortalama alalım ve integrallerin sırasını değiştirelim (@thm:fub-tonelli):
$$ \mathbb{P}(\lvert Px \rvert \le a) = \mathbb{E} \, \sigma_{n-1}\big( \{ \xi : \lvert P\xi \rvert \le a \} \big) = \sigma_{n-1}\big( \{ \xi : \lvert P_0\xi \rvert \le a \} \big) . $$
Son adım için ortogonal bir $Q$ ile $P = QP_0Q^{\mathsf T}$ yazalım; böylece $\lvert P\xi \rvert = \lvert P_0Q^{\mathsf T}\xi \rvert$ olur. $\sigma_{n-1}$ ölçüsü $Q$ altında değişmezdir (@thm:cvar-polar), dolayısıyla kümenin ölçüsü $P$'nin her değeri için aynıdır. Bu nedenle $\lvert Px \rvert$, $f(\theta) = \lvert P_0\theta \rvert$ ile aynı dağılıma sahiptir.

*Ortalama.* $b = \sqrt{m/n}$ olsun. $\lvert g \rvert$ ve $\theta = g/\lvert g \rvert$ bağımsız olduğundan $\mathbb{E} \lvert P_0g \rvert = \mathbb{E} \lvert g \rvert \cdot \mathbb{E} f(\theta)$ olur. Burada $P_0g$, $\mathbb{R}^m$ uzayında standart bir Gauss vektörüdür. Dolayısıyla $\mathbb{E} \lvert P_0g \rvert \ge \sqrt{m - 1}$ (@exr:rvd-variance-half; $m = 1$ için bu aşikârdır) ve $\mathbb{E} \lvert g \rvert \le \sqrt n$ olur. Bu, $\mathbb{E} f(\theta)$ için bir alt sınır verir. Üst sınır $(\mathbb{E} f(\theta)^2)^{1/2} = b$'dir. Dolayısıyla şu elde edilir:
$$ 0 \le b - \mathbb{E} f(\theta) \le \frac{\sqrt m - \sqrt{m-1}}{\sqrt n} \le \frac1{\sqrt{mn}} = \frac bm . $$ {#eq:cms-projection-mean}

*Kuyruk.* $\varepsilon \ge \frac2m$ olsun. $\lvert f(\theta) - b \rvert > \varepsilon b$ ise $\lvert f(\theta) - \mathbb{E} f(\theta) \rvert > \varepsilon b - \frac bm \ge \frac{\varepsilon b}2$ olur. $f$ fonksiyonu $1$-Lipschitz'dir, dolayısıyla @thm:cms-sphere gereğince, $t = \frac{\varepsilon b}2$ alınırsa, bu olayın olasılığı en çok $2 e^{-\varepsilon^2m/(36\pi^2)}$ olur. Şimdi $\varepsilon < \frac2m$ olsun. O zaman $\varepsilon^2m < \frac4m \le 4$ ve $2e^{-4/(36\pi^2)} > 1$ olur. Dolayısıyla sınır aşikârdır.
:::

@fig:cms-projection, $n = 1000$ ve $m$'nin üç değeri için uzunlukları gösteriyor. $m$, $n$'ye göre küçük olduğunda standart sapmaları $1/\sqrt{2m}$ değerine yakındır.

::: figure fig:cms-projection {fig=p8-cms-projection width=0.85}
Bir $x$ birim vektörü için $\sqrt{n/m} \, \lvert Px \rvert$ uzunlukları; boyut $n = 1000$ ve $m = 10$, $50$ ve $250$: her biri $20\,000$ değerin histogramı. Standart sapmaları $0.220$, $0.097$ ve $0.039$'dur.
:::

## Bütün uzaklıklar aynı anda

Başarısızlık olasılığı $m$'ye göre üstel olarak küçüktür, dolayısıyla bütün nokta çiftleri için birleşim sınırını kullanabiliriz.

::: corollary cor:cms-few-dimensions (Az sayıda boyut yeterlidir) {lean="none: it follows from the theorem on random projections"}
Şu özelliği taşıyan evrensel bir $C$ sabiti vardır. $x_1, \ldots, x_N \in \mathbb{R}^n$ ve $N \ge 2$ olsun, $0 < \varepsilon < 1$ olsun ve $m$ şu koşulu sağlayan bir tam sayı olsun:
$$ C \varepsilon^{-2} \log N \le m \le n . $$ {#eq:cms-dimension}
$P$, @thm:cms-projection içindeki gibi olsun ve $A = \sqrt{n/m} \, P$ olsun. En az $1 - \frac1N$ olasılıkla şu sağlanır:
$$ (1 - \varepsilon) \lvert x_i - x_j \rvert \le \lvert Ax_i - Ax_j \rvert \le (1 + \varepsilon) \lvert x_i - x_j \rvert \qquad \text{bütün çiftler için: } i, j . $$ {#eq:cms-distances}
:::

::: proof
@thm:cms-projection ile verilen teoremi $x_i - x_j$ vektörlerinin her birine, $i < j$ için, uygulayalım. Sınırlardan birinin sağlanmama olasılığı en çok $\frac{N(N-1)}2 \cdot 2e^{-c\varepsilon^2m} \le N^2e^{-c\varepsilon^2m}$ olur. $c\varepsilon^2m \ge 3 \log N$ ise bu en çok $\frac1N$'dir, dolayısıyla $C = 3/c$ yeterlidir.
:::

$A$'nın görüntüsü $m$ boyutlu bir alt uzaydır, dolayısıyla görüntüleri $m$ koordinatla yazabiliriz. Her $n$ için $\varepsilon^{-2} \log N$ mertebesinde bir $m$ yeterlidir.

::: example ex:cms-million (Bir milyon nokta)
$N = 10^6$ ve $\varepsilon = \frac1{10}$ olsun. O zaman herhangi bir $n$ boyutundaki noktalar için $\varepsilon^{-2} \log N = 1382$ olur. İspatımızın $C = 108\pi^2 = 1066$ sabiti yalnızca $m = 1.5 \cdot 10^6$ verir.

Doğrudan bir hesap daha iyi sonuç verir. $P$'nin yerine, elemanları bağımsız standart normal olan bir $m \times n$ $G$ matrisi koyalım. Bir $x$ birim vektörü için $Gx$ vektörü $\mathbb{R}^m$ uzayında standart bir Gauss vektörüdür ve $\lvert Gx \rvert^2$, $m$ karenin toplamıdır. $\big\lvert \frac1m \lvert Gx \rvert^2 - 1 \big\rvert \le \varepsilon$ ise $\big\lvert \frac1{\sqrt m} \lvert Gx \rvert - 1 \big\rvert \le \varepsilon$ olur. Dolayısıyla @eq:sgv-chi-squared gereğince bir vektör için başarısızlık olasılığı en çok $2e^{-\varepsilon^2m/8}$ olur. O zaman @eq:cms-dimension içinde $\frac1{\sqrt m} G$ matrisi için $C = 24$ yeterlidir ve $m = 33\,158$ olur.
:::

@exr:cms-signs, aynı sonucu bağımsız rastgele işaretlerden oluşan ve saklanması daha kolay olan bir matris için ispatlar.

::: check chk:cms-projection
1. @thm:cms-projection, $m = n$ için ne söyler?
2. Sabit bir kümenin $N = 1000$ noktası var. Nokta sayısı $10^6$'ya çıkıyor. $m$ için sınır kaç katına çıkar?
3. Sonuç, sabit noktalar için rastgele bir $A$ ile geçerlidir. $m < n$ olan aynı $A$ matrisi, $N$ noktalı her küme için @eq:cms-distances eşitsizliklerini sağlayabilir mi?
:::
