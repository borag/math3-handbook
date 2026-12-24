---
title: Az parçalı zayıf bir biçim
source: content/D7-extremal-combinatorics/04-regularity-lemma/06-szrl-weak.md
source_hash: "e5ee13e3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kule güçlü bir istekten gelir: parça ikililerinin hemen hemen hepsi düzenli olmalıdır. Ama yoğun bir çizgenin en büyük kesimini küçük bir hatayla bulmak için yalnızca $X, Y \subseteq V$ için $e(X, Y)$ sayılarını bilmemiz gerekir. Sıradaki lemma bu sayıları çok daha az parçayla verir.

## Bütün küme ikilileri üzerinden toplamlar

Bir $\mathcal{P} = \{V_1, \dots, V_k\}$ bölüntüsü $e(X, Y)$ sayısını öngörür. Düz gri bloklar için öngörü şudur:
$$ e_{\mathcal{P}}(X, Y) = \sum_{i=1}^k \sum_{j=1}^k d(V_i, V_j) \, \lvert V_i \cap X \rvert \, \lvert V_j \cap Y \rvert . $$ {#eq:szrl-prediction}

::: theorem thm:szrl-weak (Frieze ve Kannan'ın zayıf düzenlilik lemması)
$0 < \varepsilon \le 1$ olsun ve $\mathcal{P}_0$, $n \ge 1$ köşeli bir çizgenin $V$ köşe kümesinin $m_0$ parçaya bir bölüntüsü olsun. O zaman $\mathcal{P}_0$'ın en çok $m_0 \, 4^{1/\varepsilon^2}$ parçalı öyle bir $\mathcal{P}$ inceltmesi vardır ki
$$ \lvert e(X, Y) - e_{\mathcal{P}}(X, Y) \rvert \le \varepsilon n^2 $$
eşitsizliği bütün $X, Y \subseteq V$ kümeleri için aynı anda sağlanır. Özel olarak, $\mathcal{P}_0 = \{V\}$ için en çok $4^{1/\varepsilon^2}$ parça vardır.
:::

::: proof
Plan: şimdi bir tane kötü $(X, Y)$ ikilisi bütün bölüntü için bir tanıktır. Bütün parçaları $X$ ile ve $Y$ ile keseriz. O zaman parça sayısı yalnızca 4 katına çıkar ve enerji $\varepsilon^2$ kadar artar.

$\mathcal{P}$ bir bölüntü olsun ve $X, Y \subseteq V$, $\lvert e(X, Y) - e_{\mathcal{P}}(X, Y) \rvert > \varepsilon n^2$ eşitsizliğini sağlayan kümeler olsun. $\mathcal{Q}$; $\mathcal{P}$, $\{X, V \setminus X\}$ ve $\{Y, V \setminus Y\}$ bölüntülerinin boş kümeler atılmış ortak inceltmesi olsun. $\mathcal{P}$'nin her parçasında en çok dört parçası vardır. $u, v$ köşeleri için, $u \in V_i$ ve $v \in V_j$ ise $p(u, v) = d(V_i, V_j)$ olsun ve $p'(u, v)$, $\mathcal{Q}$'nun parçaları için aynı sayı olsun. O zaman $e_{\mathcal{P}}(X, Y)$, $p(u, v)$ sayılarının bütün $(u, v) \in X \times Y$ üzerinden toplamıdır. $X$ ve $Y$, $\mathcal{Q}$'nun parçalarının birleşimleri olduğundan, $p'(u, v)$ sayılarının $X \times Y$ üzerinden toplamı $e(X, Y)$'dir. @lem:szrl-energy-pair, $\mathcal{P}$'nin bütün parça ikililerine uygulanınca şunu verir:
$$ q(\mathcal{Q}) - q(\mathcal{P}) = \frac{1}{n^2} \sum_{u, v \in V} \big( p'(u, v) - p(u, v) \big)^2 . $$ {#eq:szrl-energy-distance}
Yalnızca $(u, v) \in X \times Y$ olan terimleri tutarız ve Cauchy ile Schwarz'ın eşitsizliğini (@thm:cauchy-schwarz) kullanırız:
$$ q(\mathcal{Q}) - q(\mathcal{P}) \ge \frac{1}{n^2} \cdot \frac{\big( e(X, Y) - e_{\mathcal{P}}(X, Y) \big)^2}{\lvert X \rvert \, \lvert Y \rvert} > \frac{1}{n^2} \cdot \frac{\varepsilon^2 n^4}{n^2} = \varepsilon^2 . $$

$\mathcal{P}_0$ ile başlayın ve kötü bir $(X, Y)$ ikilisi olduğu sürece bu adımı yineleyin. $s$ adımdan sonra enerji en az $s \varepsilon^2$'dir. Enerji en çok 1'dir, bu yüzden $s \le \frac{1}{\varepsilon^2}$ olur. Süreç, kötü ikilisi olmayan ve en çok $m_0 \, 4^s \le m_0 \, 4^{1/\varepsilon^2}$ parçalı bir bölüntüyle durur.
:::

Buna **zayıf düzenlilik lemması** (weak regularity lemma) denir. $\varepsilon = \frac{1}{4}$ ve $m_0 = 1$ için en çok 16 adım ve en çok $4^{16} = 4\,294\,967\,296$ parça vardır. Aynı $\varepsilon$ için @prop:szrl-tower ile verilen sınır, 1000'den fazla katı olan bir kuledir.

## Az sayıda dikdörtgenin toplamı

$m_0 = 1$ için ispattaki $\mathcal{P}$'nin parçaları en çok $\frac{2}{\varepsilon^2}$ tane $X$ ve $Y$ kümesinden yapılır. Bu kümeleri doğrudan da kullanabiliriz. *Dikdörtgen*, $V \times V$ üzerinde, $X \times Y$ üzerinde sabit bir $c$ değeri alan ve dışında 0 değerini alan bir fonksiyondur.

::: proposition prop:szrl-rectangles (Az sayıda dikdörtgenin toplamı)
$0 < \varepsilon \le 1$ olsun ve $G$, $n \ge 1$ köşeli bir çizge olsun. Öyle $s \le \frac{1}{\varepsilon^2}$ tane $c_1, \dots, c_s$ gerçek sayısı ve öyle $X_1, Y_1, \dots, X_s, Y_s \subseteq V$ kümeleri vardır ki
$$ \Big\lvert e(X, Y) - \sum_{t=1}^s c_t \, \lvert X \cap X_t \rvert \, \lvert Y \cap Y_t \rvert \Big\rvert \le \varepsilon n^2 \quad \text{bütün kümeler için: } X, Y \subseteq V . $$
:::

::: proof
$V \times V$ üzerindeki gerçek bir $f$ fonksiyonu için $f(X, Y)$, fonksiyonun $X \times Y$ üzerindeki değerlerinin toplamı olsun ve $\lVert f \rVert^2$, bütün $f(u, v)^2$ sayılarının toplamı olsun. $uv$ bir ayrıt ise $f_0(u, v) = 1$, değilse $0$ olsun. O zaman $\lVert f_0 \rVert^2 \le n^2$ olur. Bazı $X$ ve $Y$ kümeleri için $\lvert f_t(X, Y) \rvert > \varepsilon n^2$ olduğunu varsayalım. $c = \frac{f_t(X, Y)}{\lvert X \rvert \, \lvert Y \rvert}$, $f_t$'nin $X \times Y$ üzerindeki ortalaması olsun ve $f_{t+1}$, $f_t$'den $X \times Y$ üzerinde $c$ değerini alan dikdörtgen çıkarılınca elde edilen fonksiyon olsun. O zaman şu elde edilir:
$$ \lVert f_{t+1} \rVert^2 = \lVert f_t \rVert^2 - 2c \, f_t(X, Y) + c^2 \lvert X \rvert \, \lvert Y \rvert = \lVert f_t \rVert^2 - \frac{f_t(X, Y)^2}{\lvert X \rvert \, \lvert Y \rvert} < \lVert f_t \rVert^2 - \varepsilon^2 n^2 . $$
Demek ki en çok $\frac{1}{\varepsilon^2}$ adım vardır. Sonunda bütün $X$ ve $Y$ için $\lvert f_s(X, Y) \rvert \le \varepsilon n^2$ olur ve $f_0 - f_s$, $s$ dikdörtgenin toplamıdır.
:::

@fig:szrl-weak, açılıştaki çizge için ilk beş adımı gösteriyor. Dikdörtgenler örtüşür.

::: figure fig:szrl-weak {fig=d7-szrl-weak width=1}
@fig:szrl-opening içindeki çizge ve beş dikdörtgenle yaklaşımı. (a) Köşeleri gruplarının sırasında olan matris. (b) Beş dikdörtgenin toplamı; büyük değerler daha koyudur. Her adımda program, $X$ ve $Y$'yi sırayla iyileştiren bir aramayla büyük bir $\lvert f_t(X, Y) \rvert$ arar. (c) $t$ adımdan sonra $\lVert f_t \rVert^2 / n^2$ toplamı. Çizgenin yoğunluğu olan $0.472$'den başlar.
:::

::: pitfall pit:szrl-weak-is-weak (Zayıf lemmanın söylemediği)
$\varepsilon n^2$ hatası bütün matrisle karşılaştırıldığında küçüktür, ama tek başına bir blokla karşılaştırıldığında küçük değildir. $\mathcal{P}$'nin $k > \frac{1}{\sqrt{\varepsilon}}$ parçası varsa, bir blokta yaklaşık $\frac{n^2}{k^2} < \varepsilon n^2$ hücre vardır ve lemma bu blok hakkında hiçbir şey söylemez. Bu yüzden parça ikililerinin düzenli olması gerekmez ve @sec:szrl-regularity kısmının sonundaki çıkarma lemması planı işlemez.
:::

::: check chk:szrl-weak
1. @thm:szrl-weak ve @prop:szrl-rectangles, $\varepsilon = \frac{1}{2}$ için kaç parça ve kaç dikdörtgen verir?
2. $\mathcal{P}$ bir $\varepsilon$-düzenli bölüntü olsun. Bütün $X, Y \subseteq V$ için $\lvert e(X, Y) - e_{\mathcal{P}}(X, Y) \rvert \le 2 \varepsilon n^2$ olduğunu gösterin.
3. Her $\mathcal{P}$ bölüntüsü için neden $e_{\mathcal{P}}(V, V) = e(V, V)$ olur?
:::
