---
title: Çözümler
source: content/F14-monoidal-categories/06-rigid-categories/solutions.md
source_hash: "f1799649"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:rgpv-opening
1. Dual taban $e'^1 = \frac{1}{2} e^1$, $e'^2 = e^2$'dir. Demek ki $2 e_1 \otimes \frac{1}{2} e^1 + e_2 \otimes e^2 = u$ olur.
2. $u$ elemanı birim matris olur. $e_1 \otimes e^2$ tensörü $v \mapsto e^2(v) \, e_1$'dir. Matrisinin 1 numaralı satırında ve 2 numaralı sütununda bir $1$ vardır ve $e_2$'yi $e_1$'e gönderir.
3. $n = \dim V$ için $n \cdot 1$'dir. Bu, birim dönüşümün izidir.
:::

::: answer chk:rgpv-duals
1. $(f^{-1})^*$'dır, çünkü $f^* (f^{-1})^* = (f^{-1} f)^* = 1$ olur ve öbür sıra için de aynısı geçerlidir.
2. @thm:rgpv-dual-adjunction gereğince $X \otimes -$ ve $- \otimes X^*$ funktörlerinin. Sol eşlenikleri $X^* \otimes -$ ve $- \otimes X$'tir.
3. Her biri iç içe iki yaydır ve dual $X^* \otimes X^*$'dır.
:::

::: answer chk:rgpv-dualizable
1. Serbest olanların, yani $\mathbb{Z}^r$'nin, çünkü $\mathbb{Z}$ üzerinde sonlu üreteçli projektif bir modül serbesttir.
2. $S^*$ bağıntısı $y$'yi, $S(x) = y$ olan bütün $x$'lere gönderir. Bu, ancak ve ancak $S$ birebir örten ise bir dönüşümdür.
3. @eq:rgpv-functor-dual içinde: $\operatorname{ev}^F$ için $\varphi_0^{-1}$, $\operatorname{coev}^F$ için $\varphi_{X, X^*}^{-1}$ gerekir. Aynısı $G$ için de geçerlidir.
:::

::: answer chk:rgpv-closed
1. Sağdan tamlık. @prop:rgpv-exact içindeki madde 1 gereğince sol dual $V \otimes -$'nin soldan tam olduğunu, madde 2 gereğince sağ dual öbür yarıyı verir.
2. $\mathbb{Z}/2$ nesnesinin duali yoktur ve $\operatorname{End}(\mathbb{Z}) = \mathbb{Z}$ bir cisim değildir. $\mathbb{Z}$ birimi basit değildir, çünkü $2 \mathbb{Z}$'yi içerir.
3. Bütün $n \geq 1$ için. $\operatorname{Hom}(K^n, W) \cong W^n$ funktörü iki yandan tam ve sadıktır.
:::

::: answer chk:rgpv-compact
1. $\Omega$'nın tanımı. Sonsuz bir taban üzerinden toplam $H \otimes H$'nin bir elemanı değildir.
2. Hayır, yalnızca sonlu boyutlu olanlar. Paritesi tek olan bir doğrunun duali, paritesi tek olan bir doğrudur.
3. Sonlu sayıda çember. Skalerlerin monoidi $(\mathbb{N}, +)$'dır.
:::

::: answer chk:rgpv-trace
1. $\dim_r V = 1 + \zeta + \zeta^2 = 0$ ve $\dim_l V = 1 + \zeta^2 + \zeta^4 = 0$'dır.
2. $d(0) = 1$ ve $d(1) = -1$.
3. $u \colon X \to Y$ bir izomorfizma olsun. O zaman $\dim_r X = \operatorname{tr}_r(u^{-1} u) = \operatorname{tr}_r(u u^{-1}) = \dim_r Y$ olur.
:::

::: answer chk:rgpv-temperley-lieb
1. $\delta \, e_2 e_1 e_3 e_2$'dir. $e_2 e_1 e_3 e_2$ sözcüğü, $e_2 e_1$ ve $e_3 e_2$ bloklarıyla normaldir.
2. Kenar üzerinde $6$ nokta vardır, dolayısıyla $C_3 = 5$ eşleme vardır.
3. $\delta$'dır. Kapatan iki ip, üst yayı ve alt yayı bir çember olarak birleştirir.
:::

## Alıştırmalar

::: solution exr:rgpv-matrices
$V^* \otimes V \otimes V^*$'ın tabanını, en hızlı değişen son indis olmak üzere, $e^i \otimes e_j \otimes e^k$ olarak sıralayın. O zaman
$$ \begin{pmatrix} 1 & 0 & 0 & 0 & 0 & 0 & 1 & 0 \\ 0 & 1 & 0 & 0 & 0 & 0 & 0 & 1 \end{pmatrix} \begin{pmatrix} 1 & 0 & 0 & 1 & 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 & 1 & 0 & 0 & 1 \end{pmatrix}^{\mathsf T} = \begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix} . $$
olur. Birinci çarpan $\operatorname{ev} \otimes 1_{V^*}$, ikincisi $1_{V^*} \otimes \operatorname{coev}$'dir.
:::

::: solution exr:rgpv-super-dimension
@eq:rgpv-super gereğince $\dim V = 2 - 3 = -1$, dolayısıyla @prop:rgpv-trace-rules gereğince $\dim(V \otimes V) = 1$ olur. Paritesi çift olan $4 + 9 = 13$, paritesi tek olan $6 + 6 = 12$ taban tensörü vardır ve $13 - 12 = 1$'dir. Dönüşümün izi $2 - (-3) = 5$'tir.
:::

::: solution exr:rgpv-circle
Bağıntılarla $e_1 e_3 e_2 e_1 e_3 = e_3 (e_1 e_2 e_1) e_3 = e_3 e_1 e_3 = \delta \, e_1 e_3$ olur. Resimde, üst çarpanın her iki alt yayından geçen bir çember ortaya çıkar. Kare için, iki çemberle, $e_1^2 e_3^2 = \delta^2 e_1 e_3$ olur.
:::

::: solution exr:rgpv-one-zigzag
*Madde 1.* $d \in K^2$ ve $K^2$ üzerinde $\lambda(d) = 1$ olan bir $\lambda$ fonksiyoneliyle $\operatorname{coev}(1) = 1 \otimes d$ ve $\operatorname{ev}(x \otimes 1) = \lambda(x)$ olsun. Birinci bileşke $\lambda(d) = 1$ ile çarpmadır. İkincisi $x \mapsto \lambda(x) \, d$'dir. Rankı 1'dir, dolayısıyla $K^2$'nin birim dönüşümü değildir.

*Madde 2.* $e e$'nin resmi, dört dönüşü olan bir tek iptir. Soldan sağa sırayla $D \otimes X \otimes D \otimes X \otimes D$'yi kullanır. Yer değiştirme yasası gereğince önce her iki kodeğerlendirmeyi, sonra 3 ve 4 numaralı çarpanların değerlendirmesini yapabiliriz. O zaman 2, 3 ve 4 numaralı çarpanlar, 4 numaralı ip için birinci zikzağı içerir. Onun yerine $1_X$'i koyarız ve geriye bir kodeğerlendirme ile bir değerlendirme kalır. Bunlar $e$'yi verir.
:::

::: solution exr:rgpv-invertible
$\varphi \colon X \to X$ morfizması izomorfizmaların bir bileşkesidir. Yer değiştirme yasası gereğince
$$ (1_X \otimes \operatorname{ev}) \circ (c \otimes 1_X) = (1_X \otimes p) \circ (c \otimes 1_X) \circ \varphi^{-1} = 1_X . $$
Demek ki @eq:rgpv-zigzag içindeki birinci denklem geçerlidir. @exr:rgpv-one-zigzag gereğince ikinci bileşke $e = (\operatorname{ev} \otimes 1_Y) \circ (1_Y \otimes c)$ bir idempotenttir. $\operatorname{ev}$ ve $c$ izomorfizma olduğundan $e$ aynı zamanda bir izomorfizmadır. $e e = e$'den $e = 1_Y$ elde ederiz. Varsayım, iki izomorfizma olarak $p^{-1}$ ve $c^{-1}$ ile, $X$ ve $Y$'ye göre simetriktir. Demek ki $X$, $Y$'nin bir sol dualidir; bu, $Y$'nin $X$'in bir sağ duali olduğunu söyler.
:::

::: solution exr:rgpv-relation
*Madde 1.* $y$ ile başlayın, $x$'i tahmin edin ve $x < y$ durumunu alıkoyun. Demek ki $2$, $1$ ile, $3$ ise $1$ ve $2$ ile bağıntılıdır. Bu, “$>$” bağıntısıdır.

*Madde 2.* İz $\ast$ ile başlar, bir $(x, x)$ ikilisine, sonra $(x, x') \in R$ olan bir $(x', x)$'e gider ve değerlendirme $x' = x$ olmasını gerektirir. Demek ki $\operatorname{tr} R$ ancak ve ancak bir $x$ için $(x, x) \in R$ ise boş değildir. $R = 1_X$ için bu, $X \neq \emptyset$ olduğunda $\dim X$'in $\{\ast\}$'ın özdeşlik bağıntısı olduğunu söyler; $\dim \emptyset$ ise boş bağıntıdır.
:::

::: solution exr:rgpv-retract
$p = i r \colon X \to X$ olsun. O zaman $p p = p$, dolayısıyla $p^* p^* = p^*$ olur. $r' \colon X^* \to D$, $i' \colon D \to X^*$ ve $r' i' = 1_D$ olmak üzere $p^* = i' r'$ olsun. Şöyle alırız:
$$ \operatorname{ev}_Y = \operatorname{ev}_X \circ (i' \otimes i) \colon D \otimes Y \to I , \qquad \operatorname{coev}_Y = (r \otimes r') \circ \operatorname{coev}_X \colon I \to Y \otimes D . $$
Birinci zikzakta iki dönüşün arasında $i' r' = p^*$ ortaya çıkar. @eq:rgpv-slide gereğince $\operatorname{ev}_X \circ (p^* \otimes 1) = \operatorname{ev}_X \circ (1 \otimes p)$ olur. Demek ki zikzak $r \circ p \circ i = r i r i = 1_Y$'dir. İkincisinde dönüşlerin arasında $i r = p$ ortaya çıkar ve @eq:rgpv-mate gereğince zikzak $r' \circ p^* \circ i' = r' i' r' i' = 1_D$'dir.
:::

::: solution exr:rgpv-representation
Zikzak denklemleri uzaylar için geçerlidir. $\operatorname{ev}$ ve $\operatorname{coev}$'in temsillerin dönüşümleri olduğunu göstermeliyiz. Önce $\operatorname{ev}(\rho^*(g) \alpha \otimes \rho(g) v) = \alpha(\rho(g^{-1}) \rho(g) v) = \alpha(v)$ olur. Bir $e_i$ tabanı için $\rho(g) e_i$ vektörleri bir tabandır ve $(\rho^*(g) e^i)(\rho(g) e_j) = e^i(e_j)$ olduğundan dual tabanı $\rho^*(g) e^i$'dir. $u$ elemanı tabana bağlı değildir, dolayısıyla $\sum_i \rho(g) e_i \otimes \rho^*(g) e^i = \operatorname{coev}(1)$ olur. Tanım gereğince $\rho^*(g) \alpha = \alpha \circ \rho(g^{-1})$'dir, dolayısıyla $\rho^*(g)$, $\mathsf{Vect}_K$ içinde $\rho(g^{-1})$'in eşidir.
:::

::: solution exr:rgpv-rank
$(1, 0)$ ve $(0, 1)$ idempotentleriyle her $R$-modülü, $V_i$, $K_i$ üzerinde bir vektör uzayı olmak üzere, $M = V_1 \times V_2$'dir. Ancak ve ancak $r_1$ ve $r_2$ boyutlarının ikisi de sonlu ise sonlu üreteçlidir. O zaman $n = \max(r_1, r_2)$ için $R^n$'nin bir doğrudan toplananıdır, dolayısıyla projektiftir. $V_1$'in bir tabanı ve $V_2$'nin bir tabanı $M$'nin bir dual tabanını verir ve $\dim M = \sum_i \varphi_i(x_i) = (r_1 \cdot 1, r_2 \cdot 1)$ olur. Her iki cismin karakteristiği $0$ ise bu ikili $r_1$ ve $r_2$'yi, dolayısıyla $M$'yi belirler. Birinin karakteristiği $\ell > 0$ ise $r$ ve $r + \ell$ aynı elemanı verir ve $\dim M$, $M$'yi belirlemez.
:::

::: solution exr:rgpv-swap-trace
$X \otimes X$'in dönüşleri iç içedir. $\operatorname{tr}_r(h)$ içinde içteki ilmek ikinci çarpanınkidir ve dıştaki ilmeğin içinde $P(h)$'yi verir. Demek ki $\operatorname{tr}(h) = \operatorname{tr}(P(h))$ olur. @eq:rgpv-symmetric-turns, bir altıgen ve $\sigma$'nın doğallığı gereğince
$$ \begin{aligned} P(\sigma_{X, X}) &= (1_X \otimes \operatorname{ev}_X) \circ (1_X \otimes \sigma_{X, X^*}) \circ (\sigma_{X, X} \otimes 1_{X^*}) \circ (1_X \otimes \operatorname{coev}_X) \\ &= (1_X \otimes \operatorname{ev}_X) \circ \sigma_{X, X \otimes X^*} \circ (1_X \otimes \operatorname{coev}_X) = (1_X \otimes \operatorname{ev}_X) \circ (\operatorname{coev}_X \otimes 1_X) = 1_X . \end{aligned} $$
Demek ki $\operatorname{tr}(\sigma_{X, X}) = \operatorname{tr}(1_X) = \dim X$ olur. Bir süper vektör uzayı için yalnızca $e_i \otimes e_i$ tensörleri katkıda bulunur. Bunların paritesi çifttir ve $\sigma$ onları $(-1)^{\lvert e_i \rvert}$ ile çarpar. Toplam $p - q$'dur.
:::

::: solution exr:rgpv-cyclic-trace
*Madde 1.* $P$, öbür ipler solunda olmak üzere, son ipi @exr:rgpv-swap-trace içindeki gibi kapatsın. $c_{n-1} \otimes 1_X$ çarpanı son ipe dokunmaz. Demek ki $P(c_n) = c_{n-1} \circ (1 \otimes P(\sigma_{X, X})) = c_{n-1}$ ve $\operatorname{tr}(c_n) = \operatorname{tr}(c_{n-1}) = \dots = \operatorname{tr}(c_1) = \dim X$ olur.

*Madde 2.* Permütasyon $e_{i_1} \otimes \dots \otimes e_{i_n}$ taban tensörlerinin yerlerini değiştirir ve iz, $K$'nin bir elemanı olarak, sabit kalanların sayısıdır. Bir tensör ancak ve ancak $i$ her devir üzerinde sabitse sabit kalır. Demek ki iz $(\dim X)^k$'dir.
:::

::: solution exr:rgpv-ev-epi
$\operatorname{ev}_X$ ya da $\operatorname{coev}_X$, $0$ olsaydı birinci zikzak $1_X = 0$, dolayısıyla $X = 0$ verirdi. $\operatorname{ev}_X$'in görüntüsü $I$'nın bir alt nesnesidir ve $0$ değildir, dolayısıyla $I$'dır ve $\operatorname{ev}_X$ bir epimorfizmadır. $\operatorname{coev}_X$'in çekirdeği $I$'nın bir alt nesnesidir ve $I$ değildir, dolayısıyla $0$'dır ve $\operatorname{coev}_X$ bir monomorfizmadır. Şimdi $X \otimes Y = 0$ ve $X \neq 0$ olsun. @prop:rgpv-exact gereğince $\operatorname{ev}_X \otimes 1_Y \colon X^* \otimes X \otimes Y \to Y$ bir epimorfizmadır. Kaynağı $0$'dır, dolayısıyla $Y = 0$ olur.
:::

::: solution exr:rgpv-normal-form
*Madde 1.* Son harf en yukarıda olandır, dolayısıyla üst $q$ ve $q + 1$ noktaları birleşir. Blokların sayısı üzerinde tümevarım kullanırız. $w = v \, (e_i \cdots e_q)$ olsun; burada $v$ boştur ya da son harfi, $q' < q$ olmak üzere, $e_{q'}$'dür. Blok, $q + 2 \leq k \leq i + 1$ olan her üst $k$ noktasını $k - 2$ yerine, her $k > i + 1$'i dümdüz aşağı gönderir. $v$ sözcüğünün yalnızca $l < i$ olan $e_l$ harfleri vardır, dolayısıyla $i + 1$'den büyük yerlerdeki bütün ipler düz kalır. $w$, $k > q$ olan $k$ ve $k + 1$'i birleştiriyorsa $q + 2 \leq k \leq i$ olur ve $v$, üst $k - 2$ ve $k - 1$ noktalarını birleştirir. Demek ki $v$ boş değildir ve tümevarım gereğince $k - 2 \leq q' < q$ olur. Bu bir çelişkidir.

*Madde 2.* $t + 1, \dots, n$ ipleri dümdüz aşağı gider, dolayısıyla ilk $t$ yere bakarız. @thm:rgpv-temperley-lieb ispatındaki gibi $j$ ve $j + 1$'in yayını kaldırır ve alt $t$ noktasındaki ipi sağda yukarı bükeriz. Bu, $t - 1$'den $t - 1$'e, $d = (d_0 \otimes 1) \, e_{t-1} \cdots e_j$ olan bir $d_0$ eşlemesi verir. İddiamız, $d_0$'ın normal sözcüğünün boş olduğu ya da son harfinin $q < j$ olan bir $e_q$ olduğudur. O zaman çarpım bir normal sözcüktür ve normal sözcükler bir taban olduğundan $d$'ninkidir. $q \geq j$ olduğunu varsayın. Madde 1 gereğince $d_0$, üst $q$ ve $q + 1$ noktalarını birleştirir. $q + 1 \leq t - 2$ ise $d$, üst $q + 2$ ve $q + 3$ noktalarını birleştirir; bu, $j$'nin seçimine aykırıdır. $q + 1 = t - 1$ ise $d$, üst $t$ noktasını alt $t$ noktasıyla birleştirir; bu, $t$'nin seçimine aykırıdır. Bu, iddiayı ispatlar. Öbür bloklar için, bütün ipler düz olana kadar, $d_0$ ile aynısını yaparız.

*Madde 3.* Burada $t = 5$ ve $j = 2$'dir, dolayısıyla son blok $e_4 e_3 e_2$'dir. $d_0$'da üst $1, 2$ noktaları ve alt $2, 3$ noktaları birleşir, üst $3$ noktası alt $1$ noktasına, üst $4$ noktası dümdüz aşağı gider. Demek ki, $e_2 e_1$ bloğuyla, $t = 3$ ve $j = 1$'dir. Ondan sonra bütün ipler düzdür. Sözcük $(e_2 e_1)(e_4 e_3 e_2)$'dir.
:::

::: solution exr:rgpv-form
*Funktör.* $d$, $m$'den $n$'ye bir eşleme olsun. $F(d)$'nin, kaynağın $i_1, \dots, i_m$ ve hedefin $j_1, \dots, j_n$ indislerindeki elemanı, ipler üzerinden bir çarpımdır. Yukarıdan aşağıya bir ip, iki indisi eşitse $1$, değilse $0$ verir. $k < l$ yerlerinin bir üst yayı $B_{i_k i_l}$, $k < l$ yerlerinin bir alt yayı $C_{j_k j_l}$ verir. Bu iyi tanımlıdır ve $F(d \otimes d') = F(d) \otimes F(d')$ olur.

*Katmanlar.* Birleşmiş komşuların yaylarını birbiri ardına kaldırın. Demek ki her eşleme, önce $1 \otimes \operatorname{ev} \otimes 1$, sonra $1 \otimes \operatorname{coev} \otimes 1$ katmanlarının çembersiz bir bileşkesidir. Demek ki bir tek $l$ katmanı için $F(l \circ d) = F(l) \circ F(d)$ olduğunu göstermek yeter. $l$, $\operatorname{coev}$'i içeriyorsa $l \circ d$'nin bir alt yayı daha vardır ve formül iddiayı verir.

$l$, $d$'nin alt $k$ ve $k + 1$ yerlerinde $\operatorname{ev}$'i içersin. Bu ikisi birleşmişse bir çember ortaya çıkar ve çarpan $\sum_{x, y} C_{xy} B_{xy} = \delta$'dır. Değilse iki ip bir ip olur. Bunların $k$'deki $x$ ve $k + 1$'deki $y$ indisleri üzerinden toplarız. İpler kesişmediğinden, $B C = C B = 1$ ile, şu durumlar kalır:

- $k$'den $r < k$'ye ve $k + 1$'den $s > k + 1$'e iki alt yay: $\sum C_{r x} B_{xy} C_{y s} = C_{rs}$.
- $r' < r < k$'ye iki alt yay; burada $k$, $r$ ile birleşmiştir: $\sum C_{r x} B_{xy} C_{r' y} = C_{r' r}$.
- $s > s' > k + 1$'e iki alt yay; burada $k$, $s$ ile birleşmiştir: $\sum C_{x s} B_{xy} C_{y s'} = C_{s' s}$.
- Yukarıdan, $u$ indisinde bir ip ve bir alt yay: $\sum B_{uy} C_{ys}$ ya da $\sum C_{rx} B_{xu}$; bu, eşit indisler için $1$, değilse $0$'dır.
- Yukarıdan iki ip: $B_{u u'}$, bir üst yay.

Her durumda sonuç yeni ipin çarpanıdır. Burada $r$, $s$ ve öbür harfler hem yerleri hem oradaki indisleri gösterir. Demek ki $F$ katı bir monoidal funktördür.

*Çemberin değeri.* $B = \begin{pmatrix} 0 & 1 \\ -q^{-1} & 0 \end{pmatrix}$ için $C = \begin{pmatrix} 0 & -q \\ 1 & 0 \end{pmatrix}$ ve $\delta = -q - q^{-1}$ olur.
:::

::: solution exr:rgpv-idempotent
$a$, $p$ içinde $1$'in katsayısı olsun. Her $w \neq 1$ eşlemesi, son harfi bir $e_i$ olan, $e_i$'lerin bir çarpımıdır, dolayısıyla $w p = 0$ olur. Böylece $p p = a p$ olur. $p p = p \neq 0$'dan $a = 1$ elde ederiz.

$n = 2$ için $p = 1 + x e_1$ olsun. O zaman $e_1 p = (1 + x \delta) \, e_1$ olur. Demek ki $p = 1 - \delta^{-1} e_1$'dir ve $p$ ancak ve ancak $\delta \neq 0$ ise vardır.

$n = 3$ için $p = 1 + x_1 e_1 + x_2 e_2 + y_1 e_1 e_2 + y_2 e_2 e_1$ olsun. O zaman
$$ e_1 p = (1 + \delta x_1 + y_2) \, e_1 + (x_2 + \delta y_1) \, e_1 e_2 , \qquad e_2 p = (1 + \delta x_2 + y_1) \, e_2 + (x_1 + \delta y_2) \, e_2 e_1 . $$
olur. Dört katsayının hepsi ancak ve ancak $(\delta^2 - 1) \, y = 1$ olmak üzere $y_1 = y_2 = y$ ve $x_1 = x_2 = - \delta y$ ise $0$'dır. Demek ki $p$ ancak ve ancak $\delta^2 \neq 1$ ise vardır ve
$$ p = 1 - \frac{\delta}{\delta^2 - 1} (e_1 + e_2) + \frac{1}{\delta^2 - 1} (e_1 e_2 + e_2 e_1) . $$
olur. Tersine $e_i p = 0$, $p p = p$ verir. $1$, $e_i$ ve $e_1 e_2$'nin izleri $\delta^3$, $\delta^2$ ve $\delta$'dır. Demek ki $\operatorname{tr} p = \delta^3 - \frac{2 \delta^3 - 2 \delta}{\delta^2 - 1} = \delta^3 - 2 \delta$ olur.
:::

::: solution exr:rgpv-braid-check
Paketin `TestBraidRelation` testi bunu kesin kesirlerle yapar. $\delta = -A^2 - A^{-2}$ için fark her seferinde $0$'dır, $\delta = 2$ için ise hiçbir zaman $0$ değildir. @eq:rgpv-braid-defect gereğince bağıntı $\delta = 2$ ile ancak ve ancak $A^2 + A^{-2} + 2 = (A + A^{-1})^2 = 0$ ise geçerlidir. Bu $A^2 = -1$, yani $A = \pm i$ demektir.
:::

::: solution exr:rgpv-lean
Ters, tek yandan tensör çarpımlarıyla (whisker) yazılmış @eq:rgpv-inverse formülüdür. `⊗≫` işareti iki morfizmanın bileşkesini alır ve aralarına gereken birleştiricileri ve birim dönüşümlerini koyar; `monoidal` taktiği ise bu tür ifadeler arasındaki eşitlikleri ispatlar. Her yarıda `whisker_exchange`, $f$'yi bir dönüşün ötesine taşır, sonra bir varsayım her iki kutuyu kaldırır ve son adım bir zikzak denklemidir.

```lean
import Mathlib.CategoryTheory.Monoidal.Rigid.Basic
open CategoryTheory MonoidalCategory

example {C : Type*} [Category C] [MonoidalCategory C] {A A' B B' : C}
    [ExactPairing A A'] [ExactPairing B B'] (f : A ⟶ B) (f' : A' ⟶ B')
    (hη : η_ A A' ≫ (f ⊗ₘ f') = η_ B B') (hε : (f' ⊗ₘ f) ≫ ε_ B B' = ε_ A A') :
    IsIso f := by
  refine ⟨(λ_ B).inv ≫ η_ A A' ▷ B ⊗≫ A ◁ (f' ▷ B ≫ ε_ B B') ≫ (ρ_ A).hom, ?_, ?_⟩
  · calc
      _ = 𝟙 A ⊗≫ (𝟙_ C ◁ f ≫ η_ A A' ▷ B) ⊗≫ A ◁ (f' ▷ B ≫ ε_ B B') ⊗≫ 𝟙 A := by
        monoidal
      _ = 𝟙 A ⊗≫ η_ A A' ▷ A ⊗≫ A ◁ ((f' ⊗ₘ f) ≫ ε_ B B') ⊗≫ 𝟙 A := by
        rw [whisker_exchange, tensorHom_def']; monoidal
      _ = 𝟙 A := by
        rw [hε]
        calc
          _ = 𝟙 A ⊗≫ (η_ A A' ▷ A ⊗≫ A ◁ ε_ A A') ⊗≫ 𝟙 A := by monoidal
          _ = 𝟙 A := by rw [ExactPairing.evaluation_coevaluation'']; monoidal
  · calc
      _ = 𝟙 B ⊗≫ (η_ A A' ≫ A ◁ f') ▷ B ⊗≫ (A ◁ ε_ B B' ≫ f ▷ 𝟙_ C) ⊗≫ 𝟙 B := by
        monoidal
      _ = 𝟙 B ⊗≫ (η_ A A' ≫ (f ⊗ₘ f')) ▷ B ⊗≫ B ◁ ε_ B B' ⊗≫ 𝟙 B := by
        rw [whisker_exchange, tensorHom_def']; monoidal
      _ = 𝟙 B := by
        rw [hη]
        calc
          _ = 𝟙 B ⊗≫ (η_ B B' ▷ B ⊗≫ B ◁ ε_ B B') ⊗≫ 𝟙 B := by monoidal
          _ = 𝟙 B := by rw [ExactPairing.evaluation_coevaluation'']; monoidal
```
:::
