---
title: Üç kullanım
source: content/P8-high-dimensional-probability/07-matrix-concentration/08-mci-uses.md
source_hash: "8b403008"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Her kullanımda gördüğümüz matris bağımsız matrislerin bir toplamıdır ve ortalaması istediğimiz matristir.

*Bir rastgele çizge.* $n$ köşeli bir çizgenin $\{i, j\}$ ayrıtları $p_{ij}$ olasılıklarıyla bağımsız olsun ve $A$ bu çizgenin [[adjacency-matrix|komşuluk matrisi]] olsun. $G(n, p)$ için bütün $p_{ij}$ sayıları $p$'dir ve beklenen derece $d = (n - 1)p$ olur.

::: proposition prop:mci-graph (Komşuluk matrisi ortalamasına yakındır) {lean="none: rests on the matrix Bernstein inequality"}
$d > 0$ en büyük beklenen derece, yani $d = \max_i \sum_j p_{ij}$ olsun ve $0 < \delta \le 1$ olsun. O zaman şu geçerlidir:
$$ \mathbb{P}\big( \lVert A - \mathbb{E} A \rVert \ge \delta d \big) \le 2n \, e^{-3 \delta^2 d/8} . $$ {#eq:mci-graph}
Buna göre $d \ge \frac{16}{3} \delta^{-2} \log n$ ise en az $1 - \frac2n$ olasılıkla $\lVert A - \mathbb{E} A \rVert < \delta d$ olur.
:::

::: proof
$i < j$ için $B_{ij} = e_i e_j^{\mathsf T} + e_j e_i^{\mathsf T}$ olsun ve $a_{ij}$ sayıları $A$'nın elemanları olsun. $X_{ij} = (a_{ij} - p_{ij}) B_{ij}$ matrisleri bağımsızdır ve ortalamaları $0$'dır, toplamları $A - \mathbb{E} A$'dır ve $\lVert X_{ij} \rVert \le 1$ olur. $B_{ij}^2 = e_i e_i^{\mathsf T} + e_j e_j^{\mathsf T}$ olduğundan $\sum_{i<j} \mathbb{E} X_{ij}^2$ matrisi köşegendir ve elemanları $\sum_j p_{ij} (1 - p_{ij}) \le d$ sayılarıdır. Demek ki $\sigma^2 \le d$ olur. $\sigma = 0$ için hemen hemen kesin olarak $A = \mathbb{E} A$ olur. Aksi hâlde $t = \delta d$ ile @thm:mci-bernstein içindeki üs $-\frac{\delta^2 d}{2(1 + \delta/3)} \le -\frac38 \delta^2 d$ olur.
:::

$d$ için bir alt sınır gereklidir. @prop:sgv-degrees gereğince, sabit bir $d$ ve her $k \ge 0$ tam sayısı için, $1$'e yakınsayan bir olasılıkla $G(n, p)$ çizgesinin derecesi $k$ olan bir $i$ köşesi vardır. O zaman $\lVert \mathbb{E} A \rVert = d$ olduğu hâlde $\lVert A \rVert \ge \lvert A e_i \rvert = \sqrt k$ olur. Demek ki $\lVert A - \mathbb{E} A \rVert \ge \sqrt k - d$ olur ve bu, büyük bir $k$ için $\delta d$'den büyüktür. @fig:mci-graph ile gösterilen simülasyonda sınır, ortalamanın $2$ ile $2.4$ katı arasındadır.

::: figure fig:mci-graph {fig=p8-mci-graph width=0.85}
Her nokta için $20$ rastgele $G(400, p)$ çizgesi üzerinden $\lVert A - \mathbb{E} A \rVert / d$ ortalaması, logaritmik bir eksendeki beklenen derece $d$'ye karşı: noktalar. Düz çizgi $2/\sqrt d$'dir. Kesikli çizgi, $\sigma^2 = d$ ve $M = 1$ ile @eq:mci-expectation sınırının $d$'ye bölünmüş hâlidir. Bu çizgi üstte kesilmiştir.
:::

*Örneklenen bir çarpım.* $B$, sütunları $b_k$ olan bir $m \times K$ matris, $C$ ise satırları $c_k^{\mathsf T}$ olan bir $K \times n$ matris olsun ve her ikisi de $0$'dan farklı olsun. O zaman $BC = \sum_k b_k c_k^{\mathsf T}$ olur. Büyük bir $K$ için $K$ terimden rastgele bir örneklem alırız. Bu örneklemde uzun vektörler daha büyük bir olasılık alır:
$$ p_k = \frac12 \Big( \frac{\lvert b_k \rvert^2}{\lVert B \rVert_F^2} + \frac{\lvert c_k \rvert^2}{\lVert C \rVert_F^2} \Big) . $$ {#eq:mci-sampling}

::: proposition prop:mci-product (Bir örneklemden çarpım) {lean="none: rests on the matrix Bernstein inequality"}
$J_1, \ldots, J_N$ bağımsız ve $\mathbb{P}(J_i = k) = p_k$ olsun, $P = \frac1N \sum_{i \le N} b_{J_i} c_{J_i}^{\mathsf T} / p_{J_i}$ olsun. $r$, $r(BB^{\mathsf T})$ ile $r(CC^{\mathsf T})$ sayılarının büyüğü olsun ve $L = \log(m + n)$ olsun. O zaman $\mathbb{E} P = BC$ olur ve şu geçerlidir:
$$ \mathbb{E} \lVert P - BC \rVert \le \Big( \sqrt{\frac{4rL}{N}} + \frac{2rL}{3N} \Big) \lVert B \rVert \lVert C \rVert . $$ {#eq:mci-product}
:::

::: proof
$Z = b_J c_J^{\mathsf T}/p_J$ olsun. $Z$'nin ortalaması $\sum_{p_k > 0} b_k c_k^{\mathsf T} = BC$'dir. İki ortalama eşitsizliği gereğince $p_k \ge \lvert b_k \rvert \lvert c_k \rvert / (\lVert B \rVert_F \lVert C \rVert_F)$ olur, dolayısıyla $\lVert Z \rVert \le \lVert B \rVert_F \lVert C \rVert_F \le r \lVert B \rVert \lVert C \rVert$ olur. Ardından $p_k \ge \lvert c_k \rvert^2/(2 \lVert C \rVert_F^2)$ eşitsizliği şunu verir:
$$ \mathbb{E} ZZ^{\mathsf T} = \sum_{p_k > 0} \frac{\lvert c_k \rvert^2}{p_k} b_k b_k^{\mathsf T} \preceq 2 \lVert C \rVert_F^2 \, BB^{\mathsf T} , $$
bunun normu en çok $2r \lVert B \rVert^2 \lVert C \rVert^2$'dir ve $\mathbb{E} Z^{\mathsf T} Z$ için de aynı sınır geçerlidir. $X_i = \frac1N (Z_i - BC)$ matrisleri için $\lVert X_i \rVert \le \frac{2r}{N} \lVert B \rVert \lVert C \rVert$ ve $\mathbb{E} X_i X_i^{\mathsf T} \preceq \frac{1}{N^2} \mathbb{E} ZZ^{\mathsf T}$ olur. Demek ki @cor:mci-rectangular içinde $\sigma^2 \le \frac{2r}{N} \lVert B \rVert^2 \lVert C \rVert^2$ olur.
:::

Buna göre $N$ en az bir sabit çarpı $r \log(m + n)/\eta^2$ ise, $0 < \eta \le 1$ için ortalama hata en çok $\eta \lVert B \rVert \lVert C \rVert$ olur. $K$ sayısı burada geçmez.

::: example ex:mci-columns ($1000$ sütunluk bir örneklem)
$B$'nin $100$ satırı olsun, $C = B^{\mathsf T}$ olsun ve $BB^{\mathsf T}$ matrisinin etkin rankı $5$ olsun. $N = 1000$ ve $L = \log 200$ için sınır, $0.3255 + 0.0177 = 0.3432$ çarpı $\lVert B \rVert^2$'dir.
:::

@fig:mci-product, büyüyen $N$ için böyle örneklemlerin hatasını gösteriyor.

::: figure fig:mci-product {fig=p8-mci-product width=0.85}
Etkin rankı $5$ olan bir $100 \times 2000$ matris $B$ için, her iki eksen logaritmik olmak üzere, $N$'ye karşı $\lVert P - BB^{\mathsf T} \rVert / \lVert B \rVert^2$ hatası. Noktalar: $20$ örneklemin ortalaması. Kesikli çizgi: @eq:mci-product sınırı.
:::

Sınır, bu ortalamaların $3.8$ ile $4.4$ katı arasındadır.

*Eksik elemanlı bir tablo.* $A$, rankı $r \ge 1$ ve elemanları $\lvert a_{ij} \rvert \le a$ olan bir $m \times n$ matris olsun. Burada $r$ ranktır, etkin rank değildir. Her elemanı, diğerlerinden bağımsız olarak, $q$ olasılığıyla görürüz. $Y$'nin elemanı, görülen yerlerde $a_{ij}/q$, diğer yerlerde $0$ olsun. O zaman $\mathbb{E} Y = A$ olur. $\hat A$, $Y$'nin [[svd|tekil değer ayrışımı]]ndaki ilk $r$ terimin toplamı olsun.

::: proposition prop:mci-completion (Bazı elemanlardan düşük ranklı bir matris) {lean="none: rests on the matrix Bernstein inequality"}
$0 < q \le 1$, $L = \log(m + n)$ ve $n \ge m$ olsun. O zaman şu geçerlidir:
$$ \mathbb{E} \lVert \hat A - A \rVert_F \le 2 \sqrt{2r} \, a \Big( \sqrt{\frac{2nL}{q}} + \frac{L}{3q} \Big) . $$ {#eq:mci-completion}
:::

::: proof
$X_{ij} = (y_{ij} - a_{ij}) e_i e_j^{\mathsf T}$ matrisleri bağımsızdır, ortalamaları $0$ ve toplamları $Y - A$'dır. Normları en çok $a/q$'dur. $(y_{ij} - a_{ij})^2$ ifadesinin ortalaması $a_{ij}^2 (\frac1q - 1) \le a^2/q$'dur, dolayısıyla $\sum X_{ij} X_{ij}^{\mathsf T}$ ve $\sum X_{ij}^{\mathsf T} X_{ij}$ toplamlarının ortalamaları köşegendir ve elemanları en çok $na^2/q$'dur. @cor:mci-rectangular gereğince $\mathbb{E} \lVert Y - A \rVert$ en çok @eq:mci-completion içindeki $a(\cdots)$ sayısıdır. @thm:eckart-young gereğince $\hat A$, rankı en çok $r$ olan matrisler arasında $Y$'ye en yakın olanlardan biridir, dolayısıyla $\lVert \hat A - A \rVert \le \lVert \hat A - Y \rVert + \lVert Y - A \rVert \le 2 \lVert Y - A \rVert$ olur. $Y$ matrisi sonlu sayıda değer alır, dolayısıyla ayrışımın her seçimi için $\hat A$ bir rastgele matristir. $\hat A - A$ matrisinin rankı en çok $2r$'dir, dolayısıyla Frobenius normu, normunun en çok $\sqrt{2r}$ katıdır.
:::

$m = n$ için $n$'ye bölün. $nq \ge L$ için, elemanların hatalarının kareler ortalamasının karekökü, ortalaması en çok $Ca \sqrt{rL/(nq)}$ olan bir sayıdır. Görülen elemanların ortalama sayısı $qn^2$, $rn \log n$'ye göre büyük olduğunda bu, $a$'ya göre küçüktür. Rankı $r$ olan bir matrisin yaklaşık $2rn$ serbest parametresi vardır. Önerme $A$'yı tam olarak bulmaz. Az sayıda elemandan hiçbir yöntem $A = e_1 e_1^{\mathsf T}$ matrisini bulamaz ve tam geri kazanım sonuçlarının böyle bir matrisi dışlayan varsayımları vardır [@candes2009].

::: check chk:mci-uses
1. @thm:mci-bernstein içindeki $M$ ve $\sigma^2$, $G(n, \frac12)$ için nedir ve $\lVert \mathbb{E} A \rVert$ nedir?
2. @eq:mci-product sınırının $K$'yi içermemesi neden bir kusur değildir?
3. $Y$ ve $\hat A$, $q = 1$ için nedir? Sınırla karşılaştırın.
:::
