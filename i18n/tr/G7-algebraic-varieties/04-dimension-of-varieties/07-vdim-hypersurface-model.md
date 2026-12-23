---
title: "Hiperyüzeyler yeter"
source: content/G7-algebraic-varieties/04-dimension-of-varieties/07-vdim-hypersurface-model.md
source_hash: "57a50f87"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir uzay eğrisini izdüşürmek

$\operatorname{char} k \ne 2$ ve $X \subseteq \mathbb{A}^3$, $y^2 = x + 1$, $z^2 = x - 1$ eğrisi olsun. $u = y + z$ olmak üzere onu $(x, y, z) \mapsto (x, u)$ ile bir düzleme izdüşürün. $u^2 = 2x + 2yz$ ve $(yz)^2 = x^2 - 1$ olur. Demek ki $(u^2 - 2x)^2 = 4(x^2 - 1)$, yani şu geçerlidir:
$$ u^4 - 4xu^2 + 4 = 0 . $$ {#eq:vdim-plane-model}
$X$ üzerinde $(y + z)(y - z) = 2$'dir, dolayısıyla $u \ne 0$'dır ve şunlar geçerlidir:
$$ y = \tfrac12\Bigl( u + \frac2u \Bigr) , \qquad z = \tfrac12\Bigl( u - \frac2u \Bigr) . $$
Demek ki hiçbir bilgi kaybolmaz: uzay eğrisi @eq:vdim-plane-model düzlem eğrisine izomorftur. Genel olarak daha küçük bir kapalı küme üzerinde biraz kaybederiz. Ama indirgenemez her varyete bir hiperyüzeyle birasyoneldir.

## Ayrılabilir genişlemeler

İspat ilkel eleman teoremini kullanır ve bu, ayrılabilir bir genişleme gerektirir. Karakteristik $p$'de neyin ters gidebileceğinin bir örneği şudur. Fonksiyon cismi $k(y)$ olan doğruyu alın ve $x = y^p$ olsun. O zaman $x$, $k(y)$'nin $k$ üzerinde bir aşkınlık tabanıdır, ama $k(y)$, $k(x)$ üzerinde ayrılabilir değildir. Öteki seçim olan $y$ iyidir. İyi bir seçim her zaman vardır.

::: lemma lem:vdim-separating (Ayıran bir aşkınlık tabanı) {lean="none: Mathlib has separable extensions and transcendence bases, but not a separating transcendence basis chosen among the generators over a perfect field"}
$k$ mükemmel bir cisim ve $K = k(a_1, \dots, a_m)$ sonlu üreteçli bir genişleme cismi olsun. O zaman $a_i$ elemanlarından bazıları, $K$'nin $k$ üzerinde, şu özelliği taşıyan bir aşkınlık tabanını oluşturur: $K$, onların $k$ üzerinde ürettiği cismin sonlu ayrılabilir bir genişlemesidir.
:::

::: proof
$m$ üzerinde tümevarım. $m = 0$ için boş kümeyi alın. $a_1, \dots, a_m$ cebirsel bağımsızsa hepsini alın. Değilse $G \in k[T_1, \dots, T_m]$, $G(a_1, \dots, a_m) = 0$ olan, toplam derecesi en küçük, sıfırdan farklı bir polinom olsun. Bir $i$ için $\partial G/\partial T_i \ne 0$ olduğunu iddia ediyoruz.

Bütün kısmi türevlerin $0$ olduğunu varsayın. $G$ sabit olmadığından bu, karakteristik $0$'da olanaksızdır. Karakteristik $p$'de $G$'deki bütün üsler $p$ ile bölünür. $k$ cismi mükemmeldir, dolayısıyla $G$'nin bütün katsayıları $p$'inci kuvvettir (A5, @thm:sepn-perfect-fields). Bu nedenle $k$ üzerinde bir $H$ polinomu için $G = H^p$ olur. O zaman $H(a_1, \dots, a_m) = 0$'dır ve $H$'nin derecesi $G$'ninkinden küçüktür, bu bir çelişkidir.

$\partial G/\partial T_i \ne 0$ olsun ve $L$, $j \ne i$ olan bütün $a_j$'lerin $k$ üzerinde ürettiği cisim olsun. $T$'nin $i$ yerinde durduğu $g(T) = G(a_1, \dots, T, \dots, a_m) \in L[T]$ polinomu $a_i$'de sıfırdır. $a_i$'deki türevi $(\partial G/\partial T_i)(a_1, \dots, a_m)$'dir. $\partial G/\partial T_i$ sıfırdan farklı ve derecesi $G$'ninkinden küçük olduğundan bu $0$ değildir. Demek ki $a_i$, $g$'nin basit bir köküdür. $a_i$'nin $L$ üzerindeki minimal polinomu $g$'yi böler, dolayısıyla $a_i$ onun da basit bir köküdür ve $a_i$, $L$ üzerinde ayrılabilirdir. Tümevarımla, $j \ne i$ olan $a_j$'lerden bazıları $L$'nin $k$ üzerinde, $L$'nin onların ürettiği $E$ cismi üzerinde sonlu ve ayrılabilir olduğu bir aşkınlık tabanını oluşturur. O zaman $K = L(a_i)$, $E$ üzerinde sonlu ve ayrılabilirdir (A5, @cor:sepn-separable-tower).
:::

Cebirsel kapalı bir cisim mükemmeldir (A5, @def:sepn-perfect), dolayısıyla lemma bizim $k$ cismimiz için geçerlidir.

::: theorem thm:vdim-hypersurface-model (Her varyete bir hiperyüzeyle birasyoneldir) {lean="none: Mathlib has no birational equivalence of varieties and no primitive element theorem combined with a separating transcendence basis"}
$X$, boyutu $r$ olan indirgenemez bir kuazi projektif varyete olsun. O zaman $X$, $\mathbb{A}^{r + 1}$ içindeki indirgenemez bir hiperyüzeyle ve $\mathbb{P}^{r + 1}$ içindeki indirgenemez bir hiperyüzeyle birasyoneldir.
:::

::: proof
$K = k(X)$ cismi $k$ üzerinde sonlu üreteçlitir. @lem:vdim-separating gereğince $K$'nin $k$ üzerinde, $K$'nin $E = k(t_1, \dots, t_r)$ üzerinde sonlu ve ayrılabilir olduğu bir $t_1, \dots, t_r$ aşkınlık tabanı vardır. İlkel eleman teoremi gereğince bir $u \in K$ için $K = E(u)$ olur (A5, @thm:sepn-primitive-element).

$u$'nun $E$ üzerindeki minimal polinomunu bir ortak paydayla çarpın ve katsayılarının ortak çarpanlarına bölün. $G(u) = 0$ olan bir $G \in k[t_1, \dots, t_r][T]$ polinomu elde ederiz. Bu, $E$ üzerinde indirgenemezdir ve katsayılarının ortak çarpanı yoktur. Gauss lemması gereğince $k[t_1, \dots, t_r, T]$ içinde indirgenemezdir. Demek ki $Y = V(G) \subseteq \mathbb{A}^{r + 1}$ indirgenemez bir hiperyüzeydir (@prop:avar-hypersurface).

$T \mapsto u$ olan $k[t_1, \dots, t_r, T] \to K$ homomorfizmasını ele alın. $H$ çekirdeğin içindeyse $G$, $E[T]$ içinde, Gauss lemması gereğince $k[t_1, \dots, t_r, T]$ içinde de $H$'yi böler. Demek ki çekirdek $(G)$'dir ve $k[Y]$, $K$'nin $k[t_1, \dots, t_r, u]$ alt halkasına izomorftur. Bu halkanın kesirler cismi $E(u) = K$'dir. Demek ki $k(Y) \cong k(X)$'tir ve $X$ ile $Y$ birasyoneldir (@cor:mrat-birational). $\mathbb{P}^{r + 1}$ için $Y$'nin, @cor:pvar-hypersurface-closure gereğince bir hiperyüzey olan projektif kapanışını alın.
:::

Özel olarak indirgenemez her eğri bir düzlem eğrisiyle birasyoneldir. Teorem, $X$'in genel bir noktasıyla ilgili birçok soruyu tek bir denkleme indirger. Bölüm 5, bir varyetenin noktalarının çoğunun pürüzsüz olduğunu göstermek için onu kullanır. Teorem, $X$'in bir hiperyüzeye izomorf olduğunu söylemez ve $u$'nun başka bir seçimi başka bir hiperyüzey verebilir. Doğru ile $y^2 = x^3$ sivri noktalı eğrisinin ikisi de fonksiyon cismi $k(t)$ olan eğrinin modelleridir ve izomorf değildirler (@ex:avar-cusp).

::: check chk:vdim-hypersurface-model
1. $y^2 = x + 1$, $z^2 = x - 1$ eğrisini $(x, y, z) \mapsto (y, z)$ ile izdüşürürseniz hangi düzlem eğrisini elde edersiniz?
2. $\operatorname{char} k = p$ olsun. $k(t)$'nin $a_1 = t^p$ ve $a_2 = t^{p + 1}$ elemanlarından hangileri @lem:vdim-separating içindeki gibi ayıran bir aşkınlık tabanı oluşturur?
3. @thm:vdim-hypersurface-model teoreminin ispatı, $K$'nin $E$ üzerinde ayrılabilir olmasını nerede kullanır?
:::
