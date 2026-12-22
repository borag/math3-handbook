---
title: "Klasik kök sistemleri"
source: content/A9-lie-algebras/07-root-systems/09-rsys-classical.md
source_hash: "dca432d9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Rank $2$ için dört kök sistemi vardır. Her $n \geq 1$ rankında tam sayı vektörlerinden gelen sistemler vardır ve bunlar klasik cebirlere aittir.

## Dört seri

::: proposition prop:rsys-classical ($A_n$, $B_n$, $C_n$, $D_n$ kök sistemleri) {lean="none: Mathlib does not construct the root systems of types A, B, C and D"}
$B_n$, $C_n$ ve $D_n$ tipleri için $E = \mathbb{R}^n$ olsun. $A_n$ için $E$, $\mathbb{R}^{n+1}$'in koordinatlarının toplamı $0$ olan vektörlerinin uzayı olsun. Aşağıdaki kümeler, verilen tabanlarla, rankı $n$ olan kök sistemleridir. Listelerde $i \neq j$'dir ve işaretlerin bütün seçimleri bulunur.

| Tip | Kökler | Sayı | Taban |
| --- | --- | --- | --- |
| $A_n$, $n \geq 1$ | $\varepsilon_i - \varepsilon_j$ | $n(n + 1)$ | $\varepsilon_1 - \varepsilon_2, \dots, \varepsilon_n - \varepsilon_{n+1}$ |
| $B_n$, $n \geq 1$ | $\pm\varepsilon_i \pm \varepsilon_j$ ve $\pm\varepsilon_i$ | $2n^2$ | $\varepsilon_1 - \varepsilon_2, \dots, \varepsilon_{n-1} - \varepsilon_n, \varepsilon_n$ |
| $C_n$, $n \geq 1$ | $\pm\varepsilon_i \pm \varepsilon_j$ ve $\pm2\varepsilon_i$ | $2n^2$ | $\varepsilon_1 - \varepsilon_2, \dots, \varepsilon_{n-1} - \varepsilon_n, 2\varepsilon_n$ |
| $D_n$, $n \geq 2$ | $\pm\varepsilon_i \pm \varepsilon_j$ | $2n(n - 1)$ | $\varepsilon_1 - \varepsilon_2, \dots, \varepsilon_{n-1} - \varepsilon_n, \varepsilon_{n-1} + \varepsilon_n$ |

$B_n$'nin duali $C_n$, $C_n$'nin duali $B_n$'dir. $A_1 \times A_1$ olan $D_2$ dışında bu kök sistemlerinin hepsi indirgenemezdir.
:::

::: proof
*Tabanlar.* Her satırda verilen tabanın $n$ elemanı vardır. Her kökü ya da negatifini, bunların $\geq 0$ tam sayı katsayılı bir bileşimi olarak yazarız. $i < j$ için
$$ \varepsilon_i - \varepsilon_j = (\varepsilon_i - \varepsilon_{i+1}) + \dots + (\varepsilon_{j-1} - \varepsilon_j) . $$ {#eq:rsys-sum-of-simple}
$A_n$ için hepsi budur. $B_n$ için $\varepsilon_i = (\varepsilon_i - \varepsilon_n) + \varepsilon_n$'dir ve $\varepsilon_i + \varepsilon_j$, $\varepsilon_i$ ile $\varepsilon_j$'nin toplamıdır. $C_n$ için $2\varepsilon_i = 2(\varepsilon_i - \varepsilon_n) + 2\varepsilon_n$ ve $\varepsilon_i + \varepsilon_j = (\varepsilon_i - \varepsilon_j) + 2\varepsilon_j$'dir. $D_n$ ve $i < j < n$ için $\varepsilon_i + \varepsilon_j = (\varepsilon_i - \varepsilon_{n-1}) + (\varepsilon_j - \varepsilon_n) + (\varepsilon_{n-1} + \varepsilon_n)$'dir. $i < n - 1$ için $\varepsilon_i + \varepsilon_n = (\varepsilon_i - \varepsilon_{n-1}) + (\varepsilon_{n-1} + \varepsilon_n)$'dir. Bu formüllerdeki $\varepsilon_i - \varepsilon_i$ farkları $0$'dır. Bu, (B2)'yi ispatlar. Köklerin her kümesi $E$'yi gerer: $A_n$'de koordinatlarının toplamı $0$ olan bir $v$ vektörü $\sum_{i=1}^n (v_1 + \dots + v_i)(\varepsilon_i - \varepsilon_{i+1})$'dir; öteki tiplerde $E$, köklerin bileşimleri olan $\varepsilon_i$'lerin germesidir. Demek ki $\dim E = n$ iken $n$ vektör $E$'yi gerer ve (B1) geçerlidir.

*$A_n$, $B_n$ ve $D_n$ için aksiyomlar.* $M$, $E$'nin koordinatları tam sayı olan vektörlerinin kümesi olsun. $M$'nin $(v, v) = 2$ olan bir vektörünün iki koordinatı $\pm1$, ötekileri $0$'dır; $(v, v) = 1$ olan bir vektörün yalnız bir koordinatı $\pm1$'dir. Demek ki
$$ A_n, D_n = \{v \in M : (v, v) = 2\}, \qquad B_n = \{v \in M : (v, v) \in \{1, 2\}\} . $$ {#eq:rsys-short-vectors}
Bu kümeler sonludur, $0$'ı içermez ve $E$'yi gerer. Böyle iki vektör için $(\beta, \alpha)$ bir tam sayıdır ve $(\alpha, \alpha)$, $1$ ya da $2$'dir, dolayısıyla $\langle\beta, \alpha\rangle = 2(\beta, \alpha)/(\alpha, \alpha) \in \mathbb{Z}$'dir. Bu, (R4)'tür. Demek ki $s_\alpha(\beta) = \beta - \langle\beta, \alpha\rangle\alpha$, $M$'dedir ve uzunluğu $\beta$'nınkiyle aynıdır, dolayısıyla (R3) geçerlidir. $\alpha$ ve $c\alpha$'nın ikisi de kümede olsun. Sıfırdan farklı koordinatları $\pm1$'dir, dolayısıyla $c = \pm1$'dir. Bu, (R2)'dir.

*$C_n$ ve dualite.* $B_n$'de $\pm\varepsilon_i$'nin eş kökü $\pm2\varepsilon_i$'dir ve $\pm\varepsilon_i \pm \varepsilon_j$'nin eş kökü aynı vektördür. Demek ki $B_n^\vee = C_n$'dir. @prop:rsys-dual gereğince $C_n$ bir kök sistemidir ve $C_n^\vee = B_n$'dir.

*Sayılar.* $A_n$'de $i \neq j$ olan $(n + 1)n$ sıralı ikili vardır. Dört işaret seçimiyle $\tfrac12n(n - 1)$ tane $\{i, j\}$ kümesi vardır, dolayısıyla $D_n$'nin $2n(n - 1)$ kökü vardır. $B_n$ ve $C_n$ için $2n$ ekler ve $2n^2$ elde ederiz.

*İndirgenemezlik.* @prop:rsys-irreducible-base önermesini kullanırız. $A_n$, $B_n$ ve $C_n$'de tabanın hiçbir elemanı bir sonrakine ortogonal değildir. Demek ki $\Delta$ birbirine ortogonal iki alt kümenin birleşimi ise $\Delta$'nın tamamı bunların birindedir ve öteki boştur. $n \geq 3$ olan $D_n$'de aynısı ilk $n - 1$ eleman için geçerlidir ve $\varepsilon_{n-1} + \varepsilon_n$, $\varepsilon_{n-2} - \varepsilon_{n-1}$'e ortogonal değildir. $D_2$'de tabanın iki elemanı birbirine ortogonaldir.
:::

## Yeniden klasik cebirler

@prop:rtsp-classical-roots ve @eq:rtsp-classical-form gereğince $\mathfrak{so}_{2n+1}$, $\mathfrak{sp}_{2n}$ ve $\mathfrak{so}_{2n}$'nin kökleri bu vektörlerdir ve iç çarpım standart iç çarpımın bir katıdır. Demek ki kök sistemleri $B_n$, $C_n$ ve $D_n$'dir. $\mathfrak{sl}_{n+1}$ için @ex:rtsp-hexagon örneğinin formülü $t_{\varepsilon_i - \varepsilon_j} = \tfrac{1}{2(n + 1)}(E_{ii} - E_{jj})$ verir. Demek ki iki kökün iç çarpımı, standart iç çarpımın $\tfrac{1}{2(n+1)}$ katıdır ve kök sistemi $A_n$'dir. $\mathfrak{so}_2$ dışında bu cebirler yarı basittir (@ex:kill-semisimple). @thm:rsys-simple-irreducible gereğince $n \geq 1$ olan $\mathfrak{sl}_{n+1}$, $\mathfrak{so}_{2n+1}$ ve $\mathfrak{sp}_{2n}$ cebirleri ile $n \geq 3$ olan $\mathfrak{so}_{2n}$ cebirleri basittir.

Küçük ranklarda bazı adlar çakışır. $A_1$, $B_1$ ve $C_1$ izomorftur, @thm:rsys-rank-two gereğince $B_2$ ve $C_2$ de öyledir. $A_3$ ve $D_3$ de izomorftur (@exr:rsys-a3-d3).

::: example ex:rsys-rank-three (Üç boyut)
$A_3$ kök sisteminin, hepsinin uzunluğu aynı olan $12$ kökü vardır. $D_3$'ün koordinatlarında bunlar $\mathbb{R}^3$'teki $\pm\varepsilon_i \pm \varepsilon_j$ vektörleridir. Bunlar, köşeleri $(\pm1, \pm1, \pm1)$ olan bir küpün $12$ ayrıtının orta noktalarıdır. $8$ üçgeni ve $6$ karesi olan bir cismin, yani küpoktahedronun köşeleridir (@fig:rsys-a3).

Ayrıtlar, açısı $60^\circ$, yani iç çarpımı $1$ olan kök çiftleridir. Böyle kökler sıfırdan farklı yalnız bir koordinatta aynıdır ve sıfırdan farklı öteki koordinatları farklı yerlerdedir. $\varepsilon_1 + \varepsilon_2$, $\varepsilon_1 + \varepsilon_3$, $\varepsilon_2 + \varepsilon_3$ kökleri, küpün $(1, 1, 1)$ köşesinde bir üçgen oluşturur. Dört $\varepsilon_1 \pm \varepsilon_2$, $\varepsilon_1 \pm \varepsilon_3$ kökü $x_1 = 1$ yüzünde bir kare oluşturur. Öteki köşeler ve yüzler öteki üçgenleri ve kareleri verir. Her ayrıt yalnız bir üçgende ve yalnız bir karededir, dolayısıyla $8 \cdot 3 = 6 \cdot 4 = 24$ ayrıt vardır.

Küpün yüzlerinin merkezleri olan altı $\pm\varepsilon_i$ vektörünü eklersek $B_3$'ün $18$ kökünü elde ederiz (@fig:rsys-b3).
:::

::: figure fig:rsys-a3 {fig=a9-rsys-a3 width=0.55}
$D_3$'ün koordinatlarında $A_3$'ün $12$ kökü. Bunlar, ayrıtları gri çizilmiş bir küpoktahedronun köşeleridir. @exr:rsys-a3-d3 alıştırmasındaki $\alpha_1 = \varepsilon_2 - \varepsilon_3$, $\alpha_2 = \varepsilon_1 - \varepsilon_2$, $\alpha_3 = \varepsilon_2 + \varepsilon_3$ tabanı renkli çizilmiştir.
:::

::: figure fig:rsys-b3 {fig=a9-rsys-b3 width=0.55}
$B_3$'ün $18$ kökü: $12$ uzun kök küpün ayrıtlarının orta noktalarına, renkli çizilen $6$ kısa kök yüzlerinin merkezlerine gider.
:::

Beş indirgenemez kök sistemi daha vardır. $G_2$ bunlardan biridir. Ötekilerin adları, $48$, $72$, $126$ ve $240$ kökle, $F_4$, $E_6$, $E_7$ ve $E_8$'dir. Bölüm 9 bunları kurar ve listenin tam olduğunu ispatlar.

::: check chk:rsys-classical
1. @prop:rsys-classical önermesindeki taban için $B_3$'ün pozitif köklerini ve $\varepsilon_1 + \varepsilon_2$'nin yüksekliğini bulun.
2. $B_4$, $C_4$ ve $D_4$'ün kaçar kökü vardır? $C_4$'ün köklerinin kaçı uzundur?
3. $n \geq 2$ için $B_n$ neden kendi dualine eşit değildir ve $B_3$ ile $C_3$ neden izomorf değildir?
:::
