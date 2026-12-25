---
title: "Halkalı uzaylar"
source: content/G13-schemes/01-locally-ringed-spaces/05-lrs-ringed.md
source_hash: "69ffb2ad"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tanım

::: definition def:lrs-ringed (Halkalı uzay)
Bir **halkalı uzay** (ringed space), bir $X$ topolojik uzayı ile $X$ üzerindeki bir $\mathcal{O}_X$ halka demetinin oluşturduğu $(X, \mathcal{O}_X)$ ikilisidir. $\mathcal{O}_X$ demetine $X$'in **yapı demeti** (structure sheaf) denir. $U$ üzerindeki kesitlerine $U$ üzerindeki *fonksiyonlar* denir ve $x$'teki sapı $\mathcal{O}_{X,x}$ diye yazılır.

*Halkalı uzayların bir morfizması* $(X, \mathcal{O}_X) \to (Y, \mathcal{O}_Y)$, sürekli bir $f : X \to Y$ dönüşümü ile $Y$ üzerindeki halka demetlerinin şöyle bir morfizmasının oluşturduğu $(f, f^\flat)$ ikilisidir:
$$ f^\flat : \mathcal{O}_Y \to f_\ast\mathcal{O}_X . $$
:::

::: lean def:lrs-ringed
:::

Demek ki her açık $V \subseteq Y$ için bir $f^\flat_V : \mathcal{O}_Y(V) \to \mathcal{O}_X(f^{-1}(V))$ halka homomorfizması vardır ve bunlar kısıtlamalarla değişmelidir. $f^\flat(h)$'yi, $h$'nin $f$ boyunca geri çekmesi olarak düşünürüz. Fonksiyonlar dönüşüm olduğunda bu çoğu zaman $h \circ f$'dir. Genel olarak $f$, $f^\flat$'ı belirlemez.

@eq:lrs-stalk-map gereğince $f^\flat$ morfizması, her $x \in X$ için saplar üzerinde bir halka homomorfizması verir:
$$ f^\flat_x : \mathcal{O}_{Y,f(x)} \to \mathcal{O}_{X,x} , \qquad h_{f(x)} \mapsto f^\flat(h)_x . $$ {#eq:lrs-stalk-ring}

$f : X \to Y$ ile $g : Y \to Z$'nin bileşkesinin dönüşümü $g \circ f$, homomorfizmaları ise $\mathcal{O}_Z(V) \to \mathcal{O}_Y(g^{-1}(V)) \to \mathcal{O}_X(f^{-1}(g^{-1}(V)))$'dir. Saplar üzerinde bu, $(g \circ f)^\flat_x = f^\flat_x \circ g^\flat_{f(x)}$'tir. Demek ki halkalı uzaylar bir kategori oluşturur. Bir morfizma, ancak ve ancak $f$ bir homeomorfizma ve $f^\flat$ demetlerin bir izomorfizması ise bir izomorfizmadır. Çoğu zaman $(X, \mathcal{O}_X)$ için $X$, $(f, f^\flat)$ için $f$ yazarız.

## Örnekler

::: example ex:lrs-ringed (Beş halkalı uzay)
1. *Sürekli fonksiyonlar.* $\mathcal{C}_X(U)$, bir $X$ topolojik uzayı üzerinde sürekli $U \to \mathbb{R}$ fonksiyonlarının halkası olsun. O zaman $(X, \mathcal{C}_X)$ bir halkalı uzaydır. Sürekli bir $f : X \to Y$ dönüşümü, $f^\flat(h) = h \circ f$ olan bir morfizma verir.
2. *Regüler fonksiyonlar.* G7'nin her fonksiyonlu uzayı (@def:vspc-space), dolayısıyla her ön varyete, regüler fonksiyonlar demetiyle bir halkalı uzaydır.
3. *Sonlu bir küme.* $X$'in, her biri açık olan $n$ noktası olsun ve $\mathcal{O}_X(U)$, bütün $U \to k$ fonksiyonlarının halkası olsun. Bunlar yerel sabittir, dolayısıyla $\mathcal{O}_X = \underline{k}$ ve $\Gamma(X, \mathcal{O}_X) = k^n$'dir. $n = 2$ ve $1 + 1 \ne 0$ için bu, parabolün $y = 1$ ile kesişimidir.
4. *Bir nokta.* Bir nokta üzerindeki bir halka demeti bir $A$ halkasıdır. Her $A$ halkası için bir $(\{\ast\}, A)$ halkalı uzayı elde ederiz. $A = k[\varepsilon]$ için bu, çift katlı noktadır.
5. *İki nokta.* Bir $R \to K$ halka homomorfizmasıyla birlikte @ex:lrs-two-point uzayı.
:::

$k \times k$ halkası üçüncü örnekte iki noktaya aittir, ama yalnız bir noktası olan bir halkalı uzay da verir. Sonraki kısım ikincisini dışlar.

::: example ex:lrs-map-from-point (Bir noktadan çıkan morfizmalar)
$P = (\{\ast\}, A)$ ve $Y$ bir halkalı uzay olsun. Bir $P \to Y$ morfizması, görüntü olan bir $y \in Y$ noktasından ve $y$'yi içeren bütün açık $V$'ler için uyumlu $\mathcal{O}_Y(V) \to A$ halka homomorfizmalarından oluşur. ($y$'yi içermeyen $V$ için hedef sıfır halkasıdır.) Bunlar, kolimitten çıkan tek bir homomorfizmayla aynı şeydir. Demek ki bir $P \to Y$ morfizması, bir $\mathcal{O}_{Y,y} \to A$ halka homomorfizmasıyla birlikte bir $y$ noktasıdır. Bir $Y = (\{\ast\}, B)$ noktası için $P \to Y$ morfizmaları, karşıt yöndeki $B \to A$ halka homomorfizmalarıdır.
:::

## Fonksiyonlu uzaylar

$k$ üzerindeki bir $X$ fonksiyonlu uzayında bir $h_x$ filizinin bir $h(x) \in k$ değeri vardır ve bu, bir $\mathcal{O}_{X,x} \to k$ halka homomorfizması verir. Sabitlerden dolayı örtendir. $h(x) \ne 0$ ise, @def:vspc-space tanımının üçüncü koşulu gereğince $1/h$, $x$ çevresindeki $D(h)$ açık kümesi üzerinde bir regüler fonksiyondur, dolayısıyla $h_x$ tersinirdir. $h(x) = 0$ ise $h_x$ tersinir değildir, çünkü $h_x g_x = 1$, $0 \cdot g(x) = 1$ verirdi. Demek ki değeri $0$ olan filizler, tam olarak tersinir olmayan elemanlardır.

G7'de bir morfizma, bir özelliği olan bir dönüşümdür: $h \circ \varphi$ bileşkeleri regülerdir. Halkalı uzaylar için $f^\flat$ homomorfizması ek bir veridir. $f^\flat$, $k$ üzerinde doğrusal ise iki kavram uyuşur.

::: proposition prop:lrs-functions (Fonksiyonlu uzaylar halkalı uzaylardır) {lean="none: the proof is long and is left to a later pass"}
$k$ cebirsel kapalı bir cisim, $X$ ve $Y$ ise $k$ üzerinde G7 anlamında fonksiyonlu uzaylar olsun.

1. $X$, regüler fonksiyonlarıyla bir halkalı uzaydır. $\mathcal{O}_X$'in $U$ üzerindeki bir kesiti bir $U \to k$ fonksiyonudur ve değerleriyle belirlenir.
2. $\varphi^*(h) = h \circ \varphi$ olmak üzere $\varphi \mapsto (\varphi, \varphi^*)$ kuralı, fonksiyonlu uzayların $X \to Y$ morfizmalarından, bütün $f^\flat_V$ homomorfizmaları $k$-doğrusal olan $(f, f^\flat) : X \to Y$ halkalı uzay morfizmalarına bir birebir eşlemedir.
:::

İspat @exr:lrs-functions alıştırmasıdır.

::: remark rem:lrs-linear (Doğrusallık neden gerekir)
Karmaşık eşlenik alma, $\mathbb{C}$ cisminin bir otomorfizmasıdır. Birim dönüşümle birlikte, $(\{\ast\}, \mathbb{C})$ noktasından kendisine halkalı uzayların bir morfizmasıdır. $(\varphi, \varphi^*)$ biçiminde değildir ve $\mathbb{C}$-doğrusal değildir. Bölüm 4'te $k$ cismi bir tabandır ve doğrusallık, bir morfizmanın tabana uyması koşulu olur.
:::

::: check chk:lrs-ringed
1. $(\{\ast\}, \mathbb{Z})$'den $(\{\ast\}, \mathbb{Q})$'ya giden morfizmalar nelerdir ve öteki yöndeki morfizmalar nelerdir?
2. $X$, ayrık topolojili sonlu bir küme ve $\mathcal{O}_X = \underline{k}$ olsun. $\mathcal{O}_{X,x}$ nedir?
3. Aynı sürekli dönüşüme sahip, halkalı uzayların iki farklı morfizmasını verin.
:::
