---
title: Logaritmasız VC sınıfları
source: content/P8-high-dimensional-probability/10-chaining/07-chn-vc.md
source_hash: "58d5d967"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@thm:vcu-uniform, bir küme sınıfı üzerindeki en büyük hatayı $\sqrt{(d \log N)/N}$ mertebesiyle sınırlar. Logaritma, örneklem üzerinde farklı olan bütün kümeler üzerinden alınan tek bir birleşim sınırından gelir. Ama bu kümelerin çoğu birbirine yakındır, bu yüzden zincirleme daha iyidir.

::: theorem thm:chn-vc (Bir VC sınıfı için düzgün yasa) {lean="none: it rests on thm:chn-dudley and thm:vcu-covering"}
$\mathcal{A}$, [[vc-dimension|VC boyutu]] $d \ge 1$, $d < \infty$ olan ve Bölüm 9'daki supremum kuralına uyan bir küme sınıfı olsun. O zaman her $P$ dağılımı ve her $N \ge 1$ için şu geçerlidir:
$$ \mathbb{E} \sup_{A \in \mathcal{A}} \lvert P_N(A) - P(A) \rvert \le 48 \sqrt{\frac dN} . $$ {#eq:chn-vc}
:::

Zincir hangi uzaklığı kullanmalıdır? Supremum normunda iki farklı kümenin uzaklığı $1$'dir, bu yüzden ağ yoktur. Önce rastgele işaretlere geçeriz. Sabit bir örneklem için işaretli toplamların artışları, $L^2(P_N)$ içindeki uzaklığa göre alt Gauss artışlarıdır. @thm:vcu-covering ise örtme sayılarını her dağılım için, dolayısıyla $P_N$ için de sınırlar.

::: proof
@thm:vcu-symmetrization gereğince @eq:chn-vc eşitsizliğinin sol tarafı en çok şudur:
$$ \frac{2}{\sqrt N} \, \mathbb{E} \sup_{A \in \mathcal{A}} \lvert Y_A \rvert , \qquad Y_A = \frac{1}{\sqrt N} \sum_{i=1}^N \varepsilon_i \mathbf{1}_A(\xi_i) , $$
burada $\varepsilon_i$ rastgele işaretleri $\xi_1, \ldots, \xi_N$ örnekleminden bağımsızdır. Örneklemi sabit tutalım ve ortalamayı yalnızca işaretler üzerinden alalım. O zaman şu elde edilir:
$$ \mathbb{E} e^{\lambda(Y_A - Y_{A'})} = \prod_{i=1}^N \cosh\Big( \frac{\lambda}{\sqrt N} ( \mathbf{1}_A - \mathbf{1}_{A'} )(\xi_i) \Big) \le \exp\Big( \frac{\lambda^2}{2N} \sum_{i=1}^N \mathbf{1}_{A \mathbin{\triangle} A'}(\xi_i) \Big) = e^{\lambda^2 d_{P_N}(A, A')^2/2} $$
Buradaki uzaklık, $P_N$ dağılımı için @eq:vcu-distance uzaklığıdır. Demek ki $(Y_A)$, çapı en çok $1$ olan bir küme üzerinde, @eq:chn-exponential koşulunu sağlayan merkezlenmiş bir süreçtir. Bu sürecin en çok $2^N$ farklı üyesi vardır. @thm:chn-dudley ve @thm:vcu-covering gereğince şu geçerlidir:
$$ \mathbb{E} \sup_{A \in \mathcal{A}} Y_A \le 4 \sqrt 2 \int_0^{1/2} \sqrt{7 d \log(2/\varepsilon)} \, d\varepsilon = 4 \sqrt{14 d} \int_0^{1/2} \sqrt{\log(2/\varepsilon)} \, d\varepsilon \le 11.4 \sqrt d , $$
çünkü son integral $0.7587$'dir. Bir $B \in \mathcal{A}$ kümesini sabit tutalım. O zaman şu geçerlidir:
$$ \sup_A \lvert Y_A \rvert \le \lvert Y_B \rvert + \sup_A ( Y_A - Y_B ) + \sup_A ( Y_B - Y_A ) . $$
$(Y_A)$ ve $(-Y_A)$ süreçlerinin dağılımı aynıdır, $\mathbb{E} Y_B = 0$ ve $\mathbb{E} \lvert Y_B \rvert \le ( \mathbb{E} Y_B^2 )^{1/2} \le 1$ olur. Bu yüzden sol tarafın ortalaması, her örneklem için, en çok $1 + 22.8 \sqrt d \le 23.8 \sqrt d$ olur. Örneklem üzerinden alınan ortalama ve $2/\sqrt N$ çarpanı @eq:chn-vc eşitsizliğini ispatlar.
:::

$d \ge 1$ varsayımı gereklidir. Yalnız bir $A$ kümesinden oluşan bir sınıfın boyutu $0$'dır, ama $0 < P(A) < 1$ için ortalama hatası $0$ değildir. @exr:vcu-lower gereğince $d \ge 2$ ve $N \ge d$ için $\sqrt{d/N}$ mertebesinden daha iyi bir mertebe mümkün değildir.

::: example ex:chn-vc-half-lines (Yarı doğrular ve yarı düzlemler)
$(-\infty, t]$ yarı doğruları için $d = 1$ olur ve teorem $1/\sqrt N$ mertebesini verir. Bu, Dvoretzky, Kiefer ve Wolfowitz teoreminin hızıdır. O teoremin keskin biçimi $\sqrt{\pi/(2N)} = 1.25/\sqrt N$ sınırını verir (@eq:vcu-dkw-mean). Yarı düzlemler için $d = 3$ ve sınır $83.1/\sqrt N$ olur. @ex:vcu-ten-thousand içindeki logaritmalı sınır $12.4/\sqrt N$ değerindedir ($N = 10\,000$ için), bu yüzden orada daha iyidir. Ama onun $12.4$ çarpanı $N$ ile büyür.
:::

::: check chk:chn-vc
1. @eq:chn-vc ile verilen sınırın yarıya inmesi için $N$ kaç katına çıkmalıdır?
2. Hoeffding lemmasını, @ex:chn-processes içindeki gibi, işaretler olmadan neden kullanamayız?
3. @eq:chn-vc ile @eq:vcu-tail eşitsizliklerini birleştirin. En büyük hatanın en az $1 - \rho$ olasılıkla en çok $\eta$ olması için hangi $N$ yeterince büyüktür?
:::
