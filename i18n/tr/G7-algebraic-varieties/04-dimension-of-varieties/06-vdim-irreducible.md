---
title: "Bir indirgenemezlik testi"
source: content/G7-algebraic-varieties/04-dimension-of-varieties/06-vdim-irreducible.md
source_hash: "bb6d0391"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Hiperdüzlemler üzerindeki noktalar

Bir varyetenin indirgenemez olduğunu denklemlerinden görmek zor olabilir. Çoğu zaman daha kolay bir yol vardır: varyeteden indirgenemez bir varyeteye giden bir dönüşüm alın ve liflere bakın.

::: example ex:vdim-incidence (Bir hiperdüzlem üzerinde bir nokta)
$\mathbb{P}^n$ içindeki bir $a_0x_0 + \dots + a_nx_n = 0$ hiperdüzlemi, başka bir $\mathbb{P}^n$'nin bir $a = [a_0 : \dots : a_n]$ noktasıyla verilir. Bir nokta ile ondan geçen bir hiperdüzlemden oluşan ikililer şu kapalı kümeyi oluşturur:
$$ I = \{ (x, a) \in \mathbb{P}^n \times \mathbb{P}^n : a_0x_0 + \dots + a_nx_n = 0 \} . $$
İkinci izdüşümün $a$ üzerindeki lifi hiperdüzlemin kendisidir, yani bir $\mathbb{P}^{n - 1}$'dir. Demek ki $I$'nın indirgenemez olmasını ve boyutunun $n + (n - 1) = 2n - 1$ olmasını bekleriz. $n = 1$ için bu doğrudur: $I$, $[a_0 : a_1] \mapsto [-a_1 : a_0]$'ın grafiğidir, yani $\mathbb{P}^1$'e izomorf bir eğridir.
:::

::: theorem thm:vdim-irreducible (Lifleriyle indirgenemez) {lean="none: Mathlib has no theorem on the dimension of fibres of morphisms of varieties, so this criterion for irreducibility has no statement there"}
$\varphi : X \to Y$, kuazi projektif varyetelerin, kapalı kümeleri kapalı kümelere götüren örten bir morfizması olsun; örneğin $X$ projektif olsun (@cor:mrat-image). $Y$'nin indirgenemez olduğunu ve $\varphi$'nin bütün liflerinin indirgenemez olup aynı $e$ boyutunda olduğunu varsayın. O zaman $X$ indirgenemezdir ve $\dim X = \dim Y + e$ olur.
:::

::: proof
$X_1, \dots, X_l$, $X$'in bileşenleri olsun. $\varphi(X_i)$ kümeleri kapalıdır ve birleşimleri indirgenemez $Y$ kümesidir. Demek ki bazıları $Y$'ye eşittir, diyelim ki $i \le t$ olanlar. $i \le t$ için $e_i = \dim X_i - \dim Y$ ve $\varphi_i : X_i \to Y$, $\varphi$'nin kısıtlaması olsun.

@thm:vdim-fibres gereğince $Y$'nin, üzerinde $i \le t$ olan her $\varphi_i^{-1}(q)$ lifinin boyutunun $e_i$ olduğu, boş olmayan bir açık alt kümesi vardır. Onu, $i > t$ olan kapalı $\varphi(X_i)$ kümeleriyle kesişmeyecek biçimde küçültürüz. İçinde bir $q$ noktası seçin. $\varphi^{-1}(q)$ lifi indirgenemezdir ve kapalı $\varphi_1^{-1}(q), \dots, \varphi_t^{-1}(q)$ kümelerinin birleşimidir. Demek ki bunlardan birine, diyelim ki birincisine eşittir. Bu nedenle $e_1 = e$'dir.

Şimdi $q$, $Y$'nin herhangi bir noktası olsun. $\varphi(X_1) = Y$ olduğundan $\varphi_1^{-1}(q)$ kümesi boş değildir. @thm:vdim-fibres teoreminin 1. maddesi gereğince boyutu en az $e_1 = e$'dir. Boyutu $e$ olan indirgenemez $\varphi^{-1}(q)$ kümesinin kapalı bir alt kümesidir, dolayısıyla iki küme eşittir. Bu her $q$ için geçerlidir, dolayısıyla $X_1 = X$ olur.
:::

@ex:vdim-incidence içinde $I$ varyetesi projektiftir ve $\mathbb{P}^n$ üzerindeki bütün lifler indirgenemezdir ve boyutları $n - 1$'dir. Demek ki her $n \ge 1$ için $I$ indirgenemezdir ve boyutu $2n - 1$'dir.

::: pitfall pit:vdim-closed-map (Dönüşüm kapalı olmalıdır)
$X = V(xy - 1) \cup \{ (0, 0) \}$ ve $\varphi : X \to \mathbb{A}^1$, $x$'e izdüşüm olsun. Bütün lifler tek noktalardır, dolayısıyla indirgenemezdir ve boyutları $0$'dır, $\mathbb{A}^1$ de indirgenemezdir. Ama $X$'in iki bileşeni vardır. Kapalı $V(xy - 1)$ kümesinin görüntüsü kapalı değildir.
:::

## Rankı küçük matrisler

$k$ üzerindeki $m \times n$ matrisleri $\mathbb{A}^{mn}$'nin noktalarıyla özdeşleştirin. Rankı en çok $r$ olan matrisler kapalı bir $M_r$ alt kümesi oluşturur, çünkü bunlar boyu $r + 1$ olan bütün [[minor|minörlerin]] ortak sıfırlarıdır.

::: definition def:vdim-determinantal (Determinant varyetesi)
$0 \le r \le \min(m, n)$ için rankı en çok $r$ olan $m \times n$ matrislerin $M_r = M_r(m, n) \subseteq \mathbb{A}^{mn}$ kümesine **determinant varyetesi** (determinantal variety) denir.
:::

::: lean def:vdim-determinantal
:::

Rankı $1$ olan $2 \times 3$ boyunda bir matrisin kaç parametresi vardır? Bu, bir $B \in k^2$ sütunu ile bir $C \in k^3$ satırının $BC$ çarpımıdır. Bunlar $5$ parametredir. Ama $(gB)(g^{-1}C)$ her $g \ne 0$ için aynı matristir. Demek ki bir parametre kaybolur ve boyutun $4$ olmasını bekleriz (@fig:vdim-ranks). Genel ispat aynıdır.

::: figure fig:vdim-ranks {fig=g7-vdim-ranks width=0.72}
Ranklarına göre $2 \times 3$ matrisler, bir taslak olarak. Sıfır matrisi bir noktadır, rankı en çok $1$ olan matrisler boyutu $4$ olan bir varyete oluşturur, bütün matrisler ise $\mathbb{A}^6$'yı oluşturur.
:::

::: proposition prop:vdim-determinantal (Determinant varyetelerinin boyutu) {lean="none: Mathlib has the variety of matrices of rank at most r only as a set, without its irreducibility and the dimension r(m + n - r)"}
$0 \le r \le \min(m, n)$ olsun. $M_r \subseteq \mathbb{A}^{mn}$ varyetesi indirgenemezdir ve şu geçerlidir:
$$ \dim M_r = r(m + n - r) , \qquad mn - \dim M_r = (m - r)(n - r) . $$ {#eq:vdim-determinantal}
:::

::: proof
$r = 0$ için küme tek bir noktadır. $r \ge 1$ olsun. Bir matrisin rankı, ancak ve ancak matris bir $m \times r$ matris ile bir $r \times n$ matrisin çarpımıysa en çok $r$'dir. Demek ki şu morfizma örtendir:
$$ \mu : \mathbb{A}^{m \times r} \times \mathbb{A}^{r \times n} \to M_r , \qquad (B, C) \mapsto BC $$
Kaynağı, boyutu $mr + rn$ olan bir afin uzaydır. İndirgenemez bir kümenin görüntüsü indirgenemezdir, dolayısıyla $M_r$ indirgenemezdir.

$A = B_0C_0$'ın rankı tam olarak $r$ olsun. O zaman $B_0$ ve $C_0$'ın rankı $r$'dir. Şu dönüşümün
$$ \mathrm{GL}_r(k) \to \mu^{-1}(A) , \qquad g \mapsto (B_0g, \, g^{-1}C_0) $$ {#eq:vdim-rank-fibre}
varyetelerin bir izomorfizması olduğunu gösterelim. $BC = A$ olsun. $B$'nin sütunları $A$'nın sütun uzayını gerer, $B_0$'ın sütunları da öyle. Demek ki yalnız bir $g \in \mathrm{GL}_r(k)$ için $B = B_0g$ olur. O zaman $B_0(gC) = B_0C_0$'dır. $B_0$ bir doğrusal dönüşüm olarak birebir olduğundan $C = g^{-1}C_0$ olur. Demek ki dönüşüm birebir örtendir. Tersi için $B_0$'ın, tersinir bir $B_0'$ matrisi oluşturan $r$ satırını seçin ve $B'$, $B$'nin aynı satırları olsun. O zaman $g = (B_0')^{-1}B'$, $B$'nin elemanlarının polinomlarıyla verilir.

Rankı tam olarak $r$ olan matrisler $M_r$'nin boş olmayan bir açık alt kümesini oluşturur. Bunun noktaları üzerinde $\mu$'nün liflerinin boyutu $\dim \mathrm{GL}_r(k) = r^2$'dir. @thm:vdim-fibres teoreminin 2. maddesi gereğince bu, $mr + rn - \dim M_r$'dir. Demek ki $\dim M_r = r(m + n - r)$ ve $mn - r(m + n - r) = (m - r)(n - r)$ olur.
:::

$(r + 1) \times (r + 1)$ minörlerin sayısı genellikle koboyuttan çok daha büyüktür. Rankı en çok $1$ olan $2 \times 3$ matrisler için üç minör vardır ve koboyut $2$'dir. Konisi $M_1(2, 3)$ olan projektif varyete, $\mathbb{P}^1 \times \mathbb{P}^2 \subseteq \mathbb{P}^5$ Segre varyetesidir (@prop:mrat-segre). Boyutu, @lem:vdim-cone ile uyumlu olarak, $3 = 4 - 1$'dir.

::: check chk:vdim-irreducible
1. Determinantı $0$ olan bütün $n \times n$ matrislerin varyetesinin boyutunu önce tek bir denklemle, sonra @eq:vdim-determinantal ile bulun.
2. $p = q$ olan bütün $(p, q) \in \mathbb{P}^n \times \mathbb{P}^n$ ikililerinin varyetesi indirgenemez midir? Birinci izdüşümünün lifleri nelerdir?
3. $\varphi : X \to Y$, @thm:vdim-irreducible teoremindeki gibi olsun, ama yalnızca liflerin indirgenemez olduğunu varsayın, boyutlarının eşit olduğunu varsaymayın. İndirgenebilir bir $X$ bulun. *İpucu:* $X \subseteq \mathbb{P}^1 \times \mathbb{P}^1$ alın.
:::
