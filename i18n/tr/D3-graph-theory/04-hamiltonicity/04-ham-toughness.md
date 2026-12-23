---
title: Dayanıklılık
source: content/D3-graph-theory/04-hamiltonicity/04-ham-toughness.md
source_hash: "2b06aad1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

D1'de bir Hamilton çizgesinin geçmesi gereken bir test verildi (@prop:conn-hamilton-components): $k \ge 1$ köşe çıkarılınca en çok $k$ bileşen kalır. Chvátal bu testi bir sayıya dönüştürdü [@chvatal1973]. Bir $H$ çizgesi için $c(H)$, onun bileşenlerinin sayısı olsun.

::: definition def:ham-toughness (Dayanıklılık)
$G$ tam olmayan bir çizge olsun. $G$ için
$$ t(G) = \min \frac{\lvert S \rvert}{c(G - S)} , $$
sayısına **dayanıklılık** (toughness) denir; burada minimum, $c(G - S) \ge 2$ olan $S$ köşe kümeleri üzerinden alınır. Tam bir çizge için $t(K_n) = \infty$ alınır. $t(G) \ge t$ ise çizgeye *$t$-dayanıklı* denir.
:::

::: lean def:ham-toughness
:::

Yani herhangi bir $S$ kümesi çıkarıldığında en çok $\lvert S \rvert / t$ bileşen ya da tek bir bileşen kalıyorsa $G$ çizgesi $t$-dayanıklıdır. Bağlantılı olmayan bir çizgede $S$ boş küme alınarak $t(G) = 0$ bulunur. $G$ çizgesini ayıran ve $\lvert S \rvert = \kappa(G)$ olan bir $S$ kümesi $t(G) \le \kappa(G)/2$ verir.

::: theorem thm:ham-tough-necessary (Hamilton çizgeleri 1-dayanıklıdır)
Her Hamilton çizgesi 1-dayanıklıdır. Her izlenebilir çizge, her $S$ köşe kümesi için $c(G - S) \le \lvert S \rvert + 1$ eşitsizliğini sağlar.
:::

::: proof
$S$, $c(G - S) \ge 2$ olan bir köşe kümesi olsun. Bir Hamilton çizgesi bağlantılı olduğundan $S$ boş değildir ve @prop:conn-hamilton-components gereğince $c(G - S) \le \lvert S \rvert$ olur. Dolayısıyla $\lvert S \rvert / c(G - S) \ge 1$ bulunur. İzlenebilir bir çizge için bir Hamilton yolundan $S$'nin köşelerini çıkarın. Yol en çok $\lvert S \rvert + 1$ parçaya ayrılır ve $G - S$ çizgesinin her bileşeni bu parçalardan birini içerir.
:::

::: lean thm:ham-tough-necessary
:::

@fig:ham-toughness içindeki resim bu testi geçemeyen bir çizgeyi gösteriyor. Renkli iki köşesi $s$ ve $t$ çıkarılınca üç bileşen kalır, bu yüzden $t(G) \le 2/3$ olur ve $G$ çizgesinin Hamilton döngüsü yoktur. Ama bir Hamilton yolu vardır; bu, teoremin ikinci cümlesiyle uyumludur.

::: figure fig:ham-toughness {fig=d3-ham-toughness width=0.6}
$t(G) \le 2/3$ olan bir çizge. $S = \{s, t\}$ kümesi üç bileşen bırakır: $abc$ üçgeni, $de$ ayrıtı ve $f$ köşesi. Dolayısıyla $G$ bir Hamilton çizgesi değildir ama bir Hamilton yolu vardır.
:::

## Petersen çizgesi

@thm:ham-tough-necessary teoreminin karşıtı doğru değildir ve Petersen çizgesi bunu gösterir. 4 köşeli bir bağımsız $S$ kümesi alın; bu, olabilecek en büyük büyüklüktür. $S$'nin her köşesinin üç komşusu vardır ve $S$'nin köşelerine değen $12$ ayrıt birbirinden farklıdır. Öbür $6$ köşe arasında $15 - 12 = 3$ ayrıt kalır. Bu 6 köşenin her biri bu ayrıtlardan en az birinin ucudur, çünkü üç komşusunun hepsi $S$ içinde olan bir köşe, $S$ kümesini 5 köşeli bir bağımsız kümeye genişletirdi. Demek ki bu 3 ayrıt bir mükemmel eşleme oluşturur ve $c(G - S) = 3$ olur. Bu da $t \le 4/3$ verir.

`examples/D3/hamilton` içindeki `Toughness` fonksiyonu $2^{10}$ kümenin hepsini dener ve daha küçük bir oran bulmaz, yani Petersen çizgesinin dayanıklılığı tam olarak $4/3$'tür. Petersen çizgesi 1-dayanıklı olmanın da ötesindedir ve @sec:ham-obstructions kısmında Hamilton döngüsü olmadığı ispatlanır. Fonksiyon $2^n (n + m)$ ile orantılı sürede çalışır, bu yüzden yalnızca küçük çizgelerde işe yarar.

## Chvátal'ın sanısı

Chvátal, biraz daha fazla dayanıklılığın yeterli olup olmadığını sordu.

::: remark rem:ham-chvatal-tough (Chvátal'ın sanısı)
Chvátal, en az üç köşeli her $t_0$-dayanıklı çizgenin Hamilton çizgesi olmasını sağlayan bir $t_0$ sayısının var olduğu sanısını ortaya attı.
:::

Soru hâlâ çözülmemiştir. Uzun yıllar boyunca $t_0 = 2$ doğal bir tahmindi. Bu değer yetmez.

::: theorem thm:ham-bauer (Bauer, Broersma ve Veldman) {lean="none: needs toughness and an explicit family of graphs; the proof is long"}
Her $\varepsilon > 0$ için, dayanıklılığı en az $9/4 - \varepsilon$ olan ve Hamilton döngüsü olmayan bir çizge vardır.
:::

Bunu ispatlamıyoruz. [@bauer2000] makalesindeki çizgeler, küçük bir çizgenin çok sayıda kopyasından kurulur. Kopyalar öyle yapıştırılır ki bütün çizgenin bir Hamilton döngüsü, kopyalardan birinden olanaksız bir biçimde geçmek zorunda kalır. Demek ki $t_0$ varsa en az $9/4$'tür.

Dayanıklılık, daha zayıf yapılar için de yeterli koşullar verir. Örneğin köşe sayısı çift olan her 1-dayanıklı $G$ çizgesinin bir mükemmel eşlemesi vardır. Tutte teoreminin (@thm:gmat-tutte) koşulunu kontrol edelim. Çizge bağlantılı olduğundan $\operatorname{odd}(G) = 0$ olur. Boş olmayan bir $S$ kümesi için ya $G - S$ çizgesinin en çok bir bileşeni vardır ya da $\operatorname{odd}(G - S) \le c(G - S) \le \lvert S \rvert$ olur.

::: check chk:ham-toughness
1. $n \ge 4$ için $t(C_n)$ değerini ve $n \ge 3$ için $t(P_n)$ değerini hesaplayın.
2. Tam olmayan bir çizge için $t(G) \le \delta(G)/2$ olduğunu gösterin.
3. @fig:ham-toughness içindeki çizgede bir Hamilton yolu bulun.
:::
