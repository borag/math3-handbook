---
title: At nalı
source: content/N10-dynamical-systems/09-horseshoe/01-hors-horseshoe.md
source_hash: "8c28521c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım, @fig:hors-opening içindeki at nalını bir formül olarak yazar ve her zaman karenin içinde kalan noktaların kümesini bulur. Cevap iki Cantor kümesinin çarpımıdır, çünkü dönüşüm iki koordinata ayrı ayrı etki eder: birincisini uzatır, ikincisini büzer.

## Uzat, katla ve geri yatır

@fig:hors-construction dönüşümü üç adımda kurar. Kare yatayda $3$ katına uzatılır ve düşeyde üçte birine daraltılır. Sonra uzun dikdörtgen ortasından bükülür ve iki ucu karenin üzerine geri yatırılır, sağ uç baş aşağı olacak biçimde.

::: figure fig:hors-construction {fig=n10-hors-construction panels=3 width=1.0}
Üç adımda at nalı. (a) $V_0$, $M$ ve $V_1$ şeritleriyle $S$ karesi. (b) Yatayda $3$ katına uzatılmış ve düşeyde üçte birine daraltılmış hâli, yani $[0, 3] \times [0, \frac13]$ dikdörtgeni. (c) Bükülmüş ve $S$ üzerine geri yatırılmış hâli: $V_0$, $H_0$ üzerine; $M$, büküm üzerine; $V_1$ ise baş aşağı olarak $H_1$ üzerine gider. $S$ karesinin $a = (0, 0)$ ve $b = (1, 0)$ köşeleri adımlar boyunca izlenir; $f(a) = a$ ve $f(b) = (0, 1)$.
:::

::: definition def:hors-horseshoe (At nalı dönüşümü)
$S = [0, 1]^2$ olsun ve onu $V_0 = [0, \frac13] \times [0, 1]$, $M = (\frac13, \frac23) \times [0, 1]$ ve $V_1 = [\frac23, 1] \times [0, 1]$ düşey şeritlerine ayıralım. Şu $f \colon S \to \mathbb{R}^2$ dönüşümüne **at nalı dönüşümü** (horseshoe map) denir:
$$ f(x, y) = \begin{cases} \big( 3x, \ \frac13 y \big) & \text{şu küme üzerinde: } V_0 , \\ \big( 1 + r \cos\theta, \ \frac12 + r \sin\theta \big) , \quad \theta = 3\pi (x - \frac12) , \ r = \frac12 - \frac13 y , & \text{şu küme üzerinde: } M , \\ \big( 3 - 3x, \ 1 - \frac13 y \big) & \text{şu küme üzerinde: } V_1 . \end{cases} $$ {#eq:hors-map}
Bu dönüşümün değişmez kümesi $\Lambda$, şu özelliğe sahip $p \in S$ noktalarının kümesidir: $S$'nin noktalarından oluşan, $p_0 = p$ olan ve her $k$ için $f(p_k) = p_{k+1}$ sağlayan bir $(p_k)_{k \in \mathbb{Z}}$ dizisi vardır.
:::

Üç formül, şeritlerin buluştuğu yerlerde uyuşur. $x = \frac13$ noktasında açı $\theta = -\frac{\pi}{2}$ olur ve ortadaki formül $(1, \frac13 y)$ verir; bu, orada birinci formülün verdiği noktadır. $x = \frac23$ noktasında ikisi de $(1, 1 - \frac13 y)$ verir. Yani $f$ süreklidir ve birebirdir. $f$, $V_0$'ı $H_0 = [0, 1] \times [0, \frac13]$ yatay şeridi üzerine, $V_1$'i $H_1 = [0, 1] \times [\frac23, 1]$ üzerine gönderir. Orta şerit, merkezi $(1, \frac12)$ ve yarıçapları $\frac16$ ile $\frac12$ olan yarım halka üzerine gider. $M$ üzerinde açı kesin olarak $-\frac{\pi}{2}$ ile $\frac{\pi}{2}$ arasındadır, bu yüzden görüntü $x > 1$ yarı düzleminde, $S$'nin dışındadır. Buradan
$$ f(S) \cap S = H_0 \cup H_1 , \qquad f^{-1}(x, y) = \begin{cases} \big( \frac13 x, \ 3y \big) & \text{şu küme üzerinde: } H_0 , \\ \big( 1 - \frac13 x, \ 3 - 3y \big) & \text{şu küme üzerinde: } H_1 . \end{cases} $$ {#eq:hors-inverse}
bulunur. $V_0$ üzerinde türev, köşegen elemanları $3$ ve $\frac13$ olan köşegen matristir; $V_1$ üzerinde köşegen elemanları $-3$ ve $-\frac13$ olan matristir. İkisinin de determinantı $1$'dir.

Dönüşüm, bükümün düz parçalarla buluştuğu $x = \frac13$ ve $x = \frac23$ doğruları üzerinde türevlenebilir değildir. Afin formülleri $x \le \frac13 + \epsilon$ ve $x \ge \frac23 - \epsilon$ gibi daha geniş şeritlerde koruyan ve $f$'nin bu şeritlerin fazladan kalan kısımlarını $x = 1$'in sağına gönderdiği pürüzsüz bir büküm, köşeleri ortadan kaldırır. O zaman $f$, düzlemin bir difeomorfizmasına genişletilebilir. Aşağıdakilerin hiçbiri bükümün biçimine bağlı değildir, çünkü önemli olan noktalar hiçbir zaman $M$'ye girmez.

Sabit noktalar şerit şerit bulunur. $V_0$ üzerinde $3x = x$ ve $\frac13 y = y$ denklemleri $(0, 0)$ noktasını verir. $V_1$ üzerinde $3 - 3x = x$ ve $1 - \frac13 y = y$ denklemleri $(\frac34, \frac34)$ noktasını verir. Büküm üzerinde sabit nokta yoktur, çünkü görüntüsü $S$'nin dışındadır.

## Her seferinde bir koordinat

$T$, $[0, \frac13] \cup [\frac23, 1]$ üzerinde eğimi $3$ olan çadır dönüşümü olsun:
$$ T(t) = 3t \quad (0 \le t \le \tfrac13) , \qquad T(t) = 3 - 3t \quad (\tfrac23 \le t \le 1) . $$ {#eq:hors-tent}
@eq:hors-map eşitliğine göre, $V_0 \cup V_1$ kümesinin her noktası için $y$ ne olursa olsun $f(x, y)$ noktasının birinci koordinatı $T(x)$'tir. @eq:hors-inverse eşitliğine göre, $H_0 \cup H_1$ kümesinin her noktası için $f^{-1}(x, y)$ noktasının ikinci koordinatı $T(y)$'dir. Yani bir noktanın geleceğini birinci koordinatı, geçmişini ikinci koordinatı belirler.

$K_n$, $0 \le k < n$ için $T^k(t) \in [0, \frac13] \cup [\frac23, 1]$ olan $t \in [0, 1]$ değerlerinin kümesi olsun. O zaman $K_n = C_n$ olur; bu, @def:cpt-cantor-set içindeki Cantor kümesinin $n$-inci aşamasıdır. Gerçekten $K_0 = [0, 1] = C_0$'dır. Bir $t$ noktası, $t \le \frac13$ ve $3t \in K_n$ ise ya da $t \ge \frac23$ ve $3 - 3t \in K_n$ ise $K_{n+1}$ içindedir. Dolayısıyla
$$ K_{n+1} = \tfrac13 K_n \cup \big( 1 - \tfrac13 K_n \big) . $$
Her $C_n$, @eq:cpt-cantor-step eşitliğinden tümevarımla, $t \mapsto 1 - t$ dönüşümü altında simetriktir. Bu nedenle $1 - \frac13 C_n = \frac23 + \frac13 (1 - C_n) = \frac23 + \frac13 C_n$ olur ve tümevarımla her $n$ için $K_n = C_n$ bulunur.

::: proposition prop:hors-product-cantor (At nalının değişmez kümesi)
$C$, Cantor kümesi olsun.

1. $S$'nin bir $p = (x, y)$ noktası için ancak ve ancak $x \in C$ ise her $k \ge 0$ için $f^k(p) \in S$ olur. O zaman her $k \ge 0$ için $f^k(p) \in V_0 \cup V_1$ olur.
2. $S$'nin bir $p = (x, y)$ noktasının $S$ içinde bir geri yörüngesi, yani $p_0 = p$ olan ve her $k \ge 0$ için $f(p_{-k-1}) = p_{-k}$ sağlayan $p_{-k} \in S$ noktaları, ancak ve ancak $y \in C$ ise vardır.
3. $\Lambda = C \times C$ olur. Bu küme kompakttır, $f(\Lambda) = \Lambda$ olur ve $\Lambda$, $C$ ile homeomorftur.
:::

::: proof
1. $f(M)$, $S$'yi kesmediği için $f^{k+1}(p)$ noktası yalnızca $f^k(p)$ noktası $V_0 \cup V_1$ içindeyse $S$ içinde olabilir. Yörünge $V_0 \cup V_1$ içinde kaldığı sürece $f^k(p)$ noktasının birinci koordinatı $T^k(x)$'tir. Dolayısıyla ancak ve ancak $x \in K_n = C_n$ ise $k \le n$ için $f^k(p) \in S$ olur ve yörünge ancak ve ancak $x \in \bigcap_n C_n = C$ ise sonsuza dek $S$ içinde kalır.
2. $S$'nin bir noktasının $S$ içinde bir ters görüntüsü ancak ve ancak o nokta $f(S) \cap S = H_0 \cup H_1$ içindeyse vardır. O zaman ters görüntü tektir ve ikinci koordinatı $T(y)$ olacak biçimde @eq:hors-inverse ile verilir. Nokta ancak ve ancak $y \in [0, \frac13] \cup [\frac23, 1]$ ise $H_0 \cup H_1$ içindedir. 1. maddedeki akıl yürütme, $y$ ve $f^{-1}$ ile uygulanınca iddiayı verir.
3. 1\. ve 2. maddeler gereğince $\Lambda = C \times C$ olur. $C$ kompakt olduğu için (@thm:cpt-cantor-set) bu küme de kompakttır. @def:hors-horseshoe içinde $p$ için bir $(p_k)$ dizisi varsa, $(p_{k+1})$ dizisi $f(p)$ için, $(p_{k-1})$ dizisi ise $f(p_{-1}) = p$ olan $p_{-1}$ için bir dizidir. Yani $f(\Lambda) = \Lambda$ olur. Son olarak @prop:symb-cantor gereğince $C$, $\Sigma_2$ ile homeomorftur ve $\Sigma_2 \times \Sigma_2$, iki diziyi iç içe geçiren $(s, t) \mapsto s_0 t_0 s_1 t_1 \ldots$ dönüşümüyle $\Sigma_2$ ile homeomorftur. Böylece $\Lambda$, $C$ ile homeomorftur.
:::

@fig:hors-cantor-product, bazı periyodik yörüngelerle birlikte dördüncü aşama $C_4 \times C_4$ kümesini çizer. $(0, 0)$ ve $(\frac34, \frac34)$ sabit noktaları $\Lambda$ içindedir, çünkü $\frac34 = 0.2020\ldots$ sayısının 3 tabanındaki gösteriminde yalnızca $0$ ve $2$ basamakları vardır (@prop:cpt-cantor-digits). Sonraki kısım bütün periyodik noktaları kodlarından bulur.

::: figure fig:hors-cantor-product {fig=n10-hors-cantor-product panels=1 width=0.9}
At nalının $\Lambda = C \times C$ değişmez kümesi; iki eksende de $C_4$ olacak biçimde $C_4 \times C_4$ kümesinin $256$ karesi olarak çizilmiştir. İşaretli olanlar: $(0, 0)$ ve $(\frac34, \frac34)$ sabit noktaları, $2$ periyotlu $\{ (\frac{3}{10}, \frac{9}{10}), (\frac{9}{10}, \frac{3}{10}) \}$ yörüngesi ve içi boş çizilmiş, $(\frac{3}{28}, \frac{27}{28})$ ile $(\frac{3}{13}, \frac{9}{13})$ noktalarından geçen $3$ periyotlu iki yörünge.
:::

$S$'nin noktalarının çoğu kareyi terk eder. $n$ adım boyunca ileri doğru kalan noktalar, alanı $(\frac23)^n$ olan $C_n \times [0, 1]$ kümesini oluşturur. Yani ileri yörüngeleri $S$ içinde kalan noktaların kümesinin alanı $0$'dır, $\Lambda$'nın alanı da öyle. At nalı hiçbir şeyi çekmez. O, eyer türünde bir kümedir; yörüngeler onu terk etmeden önce uzun süre yakınından geçer.

::: check chk:hors-horseshoe
1. $f(\frac14, \frac12)$ ve $f(\frac56, \frac13)$ değerlerini hesaplayın. $(\frac14, \frac12)$ noktasının $S$ içinde bir ters görüntüsü var mı?
2. $T$'yi yineleyerek $\frac14 \in C$ olduğunu gösterin. $(\frac14, \frac14)$, $(\frac14, \frac12)$ ve $(\frac12, \frac14)$ noktalarından hangileri $\Lambda$ içindedir?
3. $S$'nin noktalarından, iki adım ileri ve bir adım geri $S$ içinde kalanların kümesinin alanı nedir?
:::
