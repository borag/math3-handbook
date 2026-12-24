---
title: "Altı standart sapma"
source: content/D4-probabilistic-method/10-discrepancy/04-dsc-spencer.md
source_hash: "38c50133"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@thm:dsc-partial-coloring, noktaların onda birini boyar ve $m = n$ olduğunda her toplamı $\sqrt{n}$ mertebesinde tutar. Onu kalan noktalara yeniden, sonra bir daha uygularız. Turlar hızla küçülür, dolayısıyla turların sınırlarının toplamı sonludur ve $\sqrt{n}$ mertebesindedir.

::: theorem thm:dsc-spencer (Spencer) {lean="none: rests on thm:dsc-partial-coloring"}
$m \ge n \ge 1$ olsun ve $\mathcal{S}$, $[n]$ üzerinde $m$ kümeden oluşan bir sistem olsun. O zaman
$$ \operatorname{disc}(\mathcal{S}) < 120 \sqrt{n} + 78 \sqrt{n \ln(m/n)} . $$ {#eq:dsc-spencer-bound}
Özel olarak, $n$ nokta üzerindeki $n$ kümenin diskrepansı $120 \sqrt{n}$'den küçüktür.
:::

::: proof
Noktaları $j = 0, 1, 2, \dots$ turlarında boyarız. $P_0 = [n]$ olsun ve $P_j$, $j$ turundan önce rengi olmayan noktaların kümesi, $n_j = \lvert P_j \rvert$ olsun. $n_j = 0$ ise dururuz. Öteki durumda $S_i \cap P_j$ kümeleri, $n_j$ nokta üzerinde $m$ kümeden oluşan bir sistemdir ve $m \ge n \ge n_j$'dir. @thm:dsc-partial-coloring gereğince $P_j$'nin, en az $n_j/10$ noktası boyalı olan ve şunu sağlayan bir $y_j$ kısmi boyaması vardır:
$$ \lvert y_j(S_i \cap P_j) \rvert < 4 \sqrt{n_j \ln(2m/n_j)} \quad \text{şu değerlerin her biri için: } i . $$
$y_j$'nin boyalı noktalarına renklerini kalıcı olarak veririz; $P_{j+1}$, $y_j = 0$ olan noktaların kümesidir. O zaman $n_{j+1} \le 0.9 \, n_j$'dir ve $y_j$ en az bir nokta boyadığından $n_{j+1} < n_j$'dir. Dolayısıyla turlar sona erer ve her tur için $n_j \le 0.9^j n$'dir. Sonuçtaki $\chi$ boyaması, $y_j$'nin boyalı noktalarında $y_j$ ile aynıdır, dolayısıyla
$$ \lvert \chi(S_i) \rvert = \Bigl\lvert \sum_j y_j(S_i \cap P_j) \Bigr\rvert < \sum_j 4 \sqrt{n_j \ln(2m/n_j)} . $$ {#eq:dsc-rounds}

Her terimi sınırlarız. $t_j = n_j/n$ ve $\varphi(t) = t \ln(2/t)$ ile $n_j \ln(2m/n_j) = n \, \varphi(t_j) + n_j \ln(m/n)$ yazın. $\varphi'(t) = \ln(2/t) - 1$ türevi $t < 2/e$ için pozitiftir. Dolayısıyla $\varphi$, $(0, 2/e]$ üzerinde artar ve $(0, 1]$ üzerindeki en büyük değeri $\varphi(2/e) = 2/e$'dir. $j \le 2$ için $g_j = 2/e$, $j \ge 3$ için $g_j = 0.9^j \ln(2/0.9^j)$ olsun. $j \ge 3$ için $t_j \le 0.9^j \le 0.729 < 2/e$'dir, dolayısıyla her $j$ için $\varphi(t_j) \le g_j$'dir. $\sqrt{a + b} \le \sqrt{a} + \sqrt{b}$ ve $n_j \le 0.9^j n$ ile
$$ 4 \sqrt{n_j \ln(2m/n_j)} \le 4 \sqrt{g_j} \, \sqrt{n} + 4 \cdot 0.9^{j/2} \sqrt{n \ln(m/n)} . $$
$j \ge 3$ için $g_j \le (1 + j) \, 0.9^j$ olduğundan $\sum_j \sqrt{g_j}$ serisi yakınsar ve bilgisayarla alınan toplam, dört basamağa kadar $29.8856$'dır. Dolayısıyla @eq:dsc-rounds içindeki birinci parçaların toplamı $4 \cdot 29.886 \sqrt{n} < 120 \sqrt{n}$'den küçüktür. İkinci parçaların toplamı en çok $4 \sqrt{n \ln(m/n)} / (1 - \sqrt{0.9}) < 78 \sqrt{n \ln(m/n)}$'dir. $m = n$ için ikinci parça 0'dır.
:::

@fig:dsc-iterate, $m = n$ için $4 \sqrt{g_j}$ terimlerini ve bunların birikimli toplamını gösteriyor. Toplam yavaş büyür, çünkü her tur bir öncekinin yalnızca $0.9$ katına iner.

::: figure fig:dsc-iterate {fig=d4-dsc-iterate width=1}
$m = n$ için @thm:dsc-spencer teoreminin ispatındaki turların sınırları, $\sqrt{n}$ biriminde. $j$ turu en çok $0.9^j n$ noktayı renksiz bırakır ve her toplama $4 \sqrt{g_j}$'den azını ekler. (a) $j = 0, \dots, 60$ için $4 \sqrt{g_j}$ terimleri; $3.43$'ten başlarlar. (b) Birikimli toplamları; $j = 60$'ta $110.15$'e ulaşır. Kesikli çizgi tam toplam $119.54$'tür.
:::

Her turda $\lambda$'sı yeniden seçilen ve noktaların beşte birini boyayan bir kısmi boyama, 40'ın altında bir sabit verir (@exr:dsc-six).

::: remark rem:dsc-six (Spencer'ın sabiti)
Spencer 1985'te, $n$ nokta üzerindeki $n$ kümenin diskrepansının en çok $6 \sqrt{n}$ olduğunu ispatladı [@spencer1985]. İspatı, bir kutudaki boyamaların sayısının daha ince kestirimleriyle, aynı tur planını izler. $m \ge n$ küme için $\sqrt{n \ln(2m/n)}$ mertebesinde bir sınır ispatladı. Rastgele bir boyama altında, $n$ noktalı bir küme üzerindeki toplamın standart sapması $\sqrt{n}$'dir. Demek ki $6 \sqrt{n}$ altı standart sapmadır ve teorem adını buradan alır.
:::

$\sqrt{n}$ mertebesi olabilecek en iyisidir. @thm:dsc-hadamard-lower gereğince $n$ mertebeli Hadamard kümelerinin diskrepansı en az $\sqrt{n}/2$'dir; @prop:dsc-random-lower gereğince rastgele sistemlerin çoğu için de, $\sqrt{n}/8$ ile, böyledir. Demek ki her $n$ için, $n$ nokta üzerinde $n$ kümeden oluşan her sistemin $\operatorname{disc} \le K \sqrt{n}$ eşitsizliğini sağladığı en iyi $K$ sabiti 1 ile 6 arasındadır, çünkü bir noktalı bir küme bile $K \ge 1$ gerektirir.

::: pitfall pit:dsc-constants (Büyük sabitler)
@thm:dsc-random teoreminin sınırı $\sqrt{2 n \ln(2n)}$, @thm:dsc-spencer teoreminin sınırı $120 \sqrt{n}$'dir. $n = 10^6$ için bunlar yaklaşık $5387$ ve $120\,000$'dir. $120 \sqrt{n}$ sınırı yalnızca $2 \ln(2n) > 14\,400$ olduğunda daha küçüktür; $6 \sqrt{n}$ bile yalnızca $n > e^{18}/2 > 3 \cdot 10^7$ için daha küçüktür. Teorem, büyüme mertebesi üzerine bir ifadedir.
:::

::: check chk:dsc-spencer
1. İspatın her turunda neden en az nokta sayısı kadar küme vardır ve böylece @thm:dsc-partial-coloring uygulanabilir?
2. $n = 1000$ nokta için, 10 turdan sonra en çok kaç nokta renksiz kalır? İspatın kaç turdan sonra durduğu kesindir?
3. $m = 100 n$ için @eq:dsc-spencer-bound sınırını $\sqrt{n}$ biriminde hesaplayın ve $n = 10^6$ için, @thm:dsc-random teoreminin aynı birimdeki $\sqrt{2 \ln(2m)}$ sınırıyla karşılaştırın.
:::
