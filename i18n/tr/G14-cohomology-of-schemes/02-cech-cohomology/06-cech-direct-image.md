---
title: "Direkt görüntüler ve afin morfizmalar"
source: content/G14-cohomology-of-schemes/02-cech-cohomology/06-cech-direct-image.md
source_hash: "6358ae6d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kohomoloji modüllerinin aileleri

$f : X \to Y$ şemaların bir morfizması olsun. $V \subseteq Y$ açık kümesi için $H^i(f^{-1}(V), \mathcal{F})$ grupları, $X$'in $V$ üzerindeki parçasının kohomolojisidir. Bölüm 1 bunları $R^if_\ast\mathcal{F}$ demetinde topladı (@def:shfc-direct-image). Bu, $V \mapsto H^i(f^{-1}(V), \mathcal{F})$ ön demetine eşlik eden demettir (@prop:shfc-direct-image). Kuazi koherent demetler için, $V$ afin kümeleri üzerinde son adıma ihtiyacımız yoktur.

::: theorem thm:cech-direct-image (Yüksek direkt görüntüler kuazi koherenttir) {lean="none: the statement uses higher direct images of quasi-coherent sheaves, which this library has not stated yet"}
$f : X \to Y$, şemaların bir kuazi kompakt ve kuazi ayrılmış morfizması ve $\mathcal{F}$, $X$ üzerinde bir kuazi koherent demet olsun. O zaman her $i \geq 0$ için $R^if_\ast\mathcal{F}$ kuazi koherenttir. Her $V \subseteq Y$ afin açık kümesi için
$$ H^i(f^{-1}(V), \mathcal{F}) \to \Gamma(V, R^if_\ast\mathcal{F}) $$ {#eq:cech-direct-image}
kanonik dönüşümü bir izomorfizmadır.
:::

::: proof
$V = \operatorname{Spec} B$ ve $N = H^i(f^{-1}(V), \mathcal{F})$ olsun; bu bir $B$-modülüdür. $f^{-1}(V)$ şeması kuazi kompakt ve kuazi ayrılmıştır. $b \in B$ için $D(b)$'nin ters görüntüsü, $f^{-1}(V)$'nin, $b$ fonksiyonunun tersinir olduğu alt kümesidir. Demek ki @prop:cech-localize gereğince $H^i(f^{-1}(D(b)), \mathcal{F}) = N_b$'dir ve $D(b)$'den $D(bb')$'ye kısıtlama, $N_b \to N_{bb'}$ yerelleştirmesidir. Buradan, $V$ üzerindeki $V' \mapsto H^i(f^{-1}(V'), \mathcal{F})$ ön demetinin bütün $D(b)$ kümeleri üzerinde $\widetilde{N}$ demetiyle uyuştuğu çıkar. Bu kümeler bir tabandır, dolayısıyla eşlik eden demetler eşittir: $R^if_\ast\mathcal{F}|_V = \widetilde{N}$. Bunun $V$ üzerindeki kesitleri $N$'dir.
:::

::: example ex:cech-direct-image (Bir taban üzerinde doğru ve çıkarılmış bir nokta)

1. $p : \mathbb{P}^1_Y \to Y$ izdüşüm olsun. Her $V = \operatorname{Spec} B$ afin açık kümesi üzerinde $H^1(p^{-1}(V), \mathcal{O}(m))$ modülü $B$ üzerinde serbesttir ve @ex:cech-line örneğinin tek terimlileri bir tabanıdır. Demek ki $m \leq -2$ için $R^1p_\ast\mathcal{O}(m) \cong \mathcal{O}_Y^{-m-1}$ ve $m \geq 0$ için $p_\ast\mathcal{O}(m) \cong \mathcal{O}_Y^{m+1}$'dir.
2. $j : \mathbb{A}^2_k \setminus \{0\} \to \mathbb{A}^2_k$ içerme olsun. O zaman $j_\ast\mathcal{O} = \mathcal{O}$'dur ve $R^1j_\ast\mathcal{O}$, tabanı $a, b \geq 1$ olan $x^{-a}y^{-b}$'ler olan $k[x, y]$-modülünün demetidir. Orijinin dışındaki bütün sapları $0$'dır. Kuazi koherenttir, ama koherent değildir, çünkü modül sonlu üretilmiş değildir: $x$ ve $y$ ile çarpma daha büyük $a$ ve $b$ üslerine götürmez.
:::

## Afin morfizmalar

::: corollary cor:cech-affine-morphism (Afin morfizmalar kohomolojiyi korur) {lean="none: the statement uses higher direct images of quasi-coherent sheaves, which this library has not stated yet"}
$f : X \to Y$, şemaların bir afin morfizması ve $\mathcal{F}$, $X$ üzerinde bir kuazi koherent demet olsun. O zaman $i > 0$ için $R^if_\ast\mathcal{F} = 0$'dır ve
$$ H^i(Y, f_\ast\mathcal{F}) \to H^i(X, \mathcal{F}) $$ {#eq:cech-affine-morphism}
kanonik dönüşümü her $i \geq 0$ için bir izomorfizmadır.
:::

::: proof
$V \subseteq Y$ afin ise $f^{-1}(V)$ şeması afindir. Demek ki @thm:cech-affine gereğince $i > 0$ için $H^i(f^{-1}(V), \mathcal{F}) = 0$'dır. Afin kümeler $Y$'nin bir tabanıdır, dolayısıyla eşlik eden demet $0$'dır. İkinci iddia @cor:shfc-leray sonucudur.
:::

Bir kapalı daldırma için bu, @eq:shfc-closed eşitliğidir. Sonraki örneğin iki yaprağı vardır.

::: example ex:cech-double-cover (Doğrunun çift örtüleri)
$k$ bir cisim, $g \geq 0$ ve $q(t) \in k[t]$, derecesi en çok $2g + 2$ olan, sıfırdan farklı bir polinom olsun. $C$, şu iki afin eğriden yapıştırılan eğri olsun:
$$ w^2 = q(t) \quad \text{ve} \quad v^2 = u^{2g+2}q(1/u) , \qquad u = t^{-1}, \quad v = t^{-g-1}w . $$ {#eq:cech-double-cover}
$w$'yi unutan $f : C \to \mathbb{P}^1_k$ morfizması afindir. Koordinatı $t$ olan küme üzerindeki fonksiyonların $k[t]$ üzerindeki tabanı $1, w$'dir. Öteki küme üzerinde $k[t^{-1}]$ üzerindeki tabanları $1, v$'dir. $w$'nin iki küme üzerindeki katları $w\,k[t]$ ve $w\,t^{-g-1}k[t^{-1}]$'dir. Bu, @sec:cech-opening içindeki $\mathcal{O}(-g-1)$ doğru demetinin yapıştırılmasıdır. Demek ki
$$ f_\ast\mathcal{O}_C \cong \mathcal{O} \oplus \mathcal{O}(-g-1) , \qquad H^1(C, \mathcal{O}_C) \cong H^1(\mathbb{P}^1_k, \mathcal{O}(-g-1)) , $$ {#eq:cech-double-genus}
eşitlikleri geçerlidir ve son uzayın boyutu $g$'dir. $C$'nin kendisi üzerinde de sayabiliriz. Eksik tek terimliler, $-g - 1 < m < 0$ olan $w\,t^m$'lerdir ve sayıları $g$'dir. $g = 1$ ve $q = t^3 + t$ için bu, $w/t$'dir, yani @eq:cech-cubic içindeki $y/x$ fonksiyonudur.
:::

## İzdüşüm formülü

$f : X \to Y$ halkalı uzayların bir morfizması, $\mathcal{F}$ bir $\mathcal{O}_X$-modülü ve $\mathcal{E}$ bir $\mathcal{O}_Y$-modülü olsun. Bir $e \in \mathcal{E}(V)$ kesitinin bir $f^\ast e$ geri çekmesi vardır; bu, $f^\ast\mathcal{E}$'nin $f^{-1}(V)$ üzerindeki bir kesitidir. $s \mapsto s \otimes f^\ast e$ dönüşümü, $f^{-1}(V)$ üzerinde bir $\mathcal{F} \to \mathcal{F} \otimes f^\ast\mathcal{E}$ morfizmasıdır ve $H^i(f^{-1}(V), \cdot)$ gruplarının bir dönüşümünü indükler. Sonuç, sınıfa ve $e$'ye göre $\mathcal{O}_Y(V)$ üzerinde çift doğrusaldır ve kısıtlamalarla değişmelidir. Böylece eşlik eden demetlerin şu morfizmasını elde ederiz:
$$ \pi^i : R^if_\ast\mathcal{F} \otimes_{\mathcal{O}_Y} \mathcal{E} \to R^if_\ast(\mathcal{F} \otimes_{\mathcal{O}_X} f^\ast\mathcal{E}) . $$ {#eq:cech-projection}

::: proposition prop:cech-projection (İzdüşüm formülü) {lean="none: the statement uses higher direct images of modules on ringed spaces, which this library has not stated yet"}
$\pi^i$ morfizması $\mathcal{F}$'de ve $\mathcal{E}$'de doğaldır. $\mathcal{E}$ sonlu ranklı yerel serbest ise $\pi^i$ her $i \geq 0$ için bir izomorfizmadır.
:::

::: proof
Kuruluş doğaldır. $\pi^i$'nin bir izomorfizma olup olmadığı $Y$ üzerinde yerel bir sorudur, dolayısıyla $\mathcal{E} = \mathcal{O}_Y^r$ varsayabiliriz. İki yan da $\mathcal{E}$'ye göre toplamsaldır ve $\mathcal{E} = \mathcal{O}_Y$ için morfizma, $R^if_\ast\mathcal{F}$'nin birim dönüşümüdür.
:::

@ex:cech-double-cover örneğinde $\mathcal{F} = \mathcal{O}_C$ ve $\mathcal{E} = \mathcal{O}(m)$ için $f_\ast(f^\ast\mathcal{O}(m)) \cong \mathcal{O}(m) \oplus \mathcal{O}(m - g - 1)$ elde ederiz. Demek ki bütün $h^i(C, f^\ast\mathcal{O}(m))$ sayıları $\mathbb{P}^1_k$'nin tablosundan çıkar. $g = 1$ ve $m = 2$ için $f_\ast(f^\ast\mathcal{O}(2)) \cong \mathcal{O}(2) \oplus \mathcal{O}$'dur, dolayısıyla $h^0 = 3 + 1 = 4$ ve $h^1 = 0$'dır.

$\mathcal{E}$ üzerindeki hipotezden vazgeçilemez. Bir açık daldırma için bunu @exr:cech-projection-fails gösterir.

::: check chk:cech-direct-image

1. $f : \mathbb{A}^1_k \setminus \{0\} \to \mathbb{A}^1_k$ içerme olsun. $f_\ast\mathcal{O}$ ve $R^1f_\ast\mathcal{O}$ nedir? $f_\ast\mathcal{O}$ koherent midir?
2. @ex:cech-double-cover örneğinde $q$'nun derecesi $5$ olsun. Hangi $g$'leri alabiliriz ve en küçüğü için $h^1(C, \mathcal{O}_C)$ nedir?
3. $g = 1$ ve $g = 2$ için $f^\ast\mathcal{O}(1)$'in $h^0$ ve $h^1$'ini hesaplayın.
:::
