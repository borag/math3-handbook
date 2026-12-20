---
title: Beth sayıları ve analizin büyüklükleri
source: content/F3-set-theory/06-cardinals/07-crd-beth.md
source_hash: "f16dc0db"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Alefler, sonsuz kardinalleri sırayla, birbiri ardına dizer. Kuvvet kümesi ise $\kappa \mapsto 2^\kappa$ adımlarıyla yükselen başka bir liste verir. Bu kısım o listeyi, yani bet sayılarını tanımlar ve analizin kümelerinin büyüklüklerini listenin ilk basamaklarında bulur.

## Bet sayıları

::: definition def:crd-beth (Bet sayısı)
$\alpha$ ordinali üzerinde özyinelemeyle şunları tanımlayalım:

1. $\beth_0 = \aleph_0$;
2. $\beth_{\alpha + 1} = 2^{\beth_\alpha}$;
3. $\lambda$ bir limit ordinal ise $\beth_\lambda = \sup \{\beth_\alpha : \alpha < \lambda\}$.

$\beth_\alpha$ kardinaline, indeksi $\alpha$ olan **bet sayısı** (beth number) denir.
:::

::: lean def:crd-beth
:::

Buna göre $\beth_1 = 2^{\aleph_0} = \mathfrak{c}$ ve $\beth_2 = 2^{\mathfrak{c}}$ olur. $\beth$ harfi, $\aleph$ harfinden sonra gelen, İbrani alfabesinin ikinci harfidir. Cantor teoremine göre $\beth_\alpha < \beth_{\alpha + 1}$ olur ve alefler gibi $\alpha \mapsto \beth_\alpha$ dönüşümü de bir normal fonksiyondur.

$\alpha$ üzerinde tümevarımla $\aleph_\alpha \le \beth_\alpha$ olur. $\alpha = 0$ durumunda bu bir eşitliktir. $\aleph_\alpha \le \beth_\alpha$ ise $\aleph_{\alpha + 1}$, $\aleph_\alpha$'dan büyük olan en küçük kardinaldir ve $\beth_{\alpha + 1} > \beth_\alpha \ge \aleph_\alpha$ olur. Dolayısıyla $\aleph_{\alpha + 1} \le \beth_{\alpha + 1}$ bulunur. Limit adımlarında iki tarafta da supremum alınır.

*Genelleştirilmiş süreklilik hipotezi*, her $\alpha$ için $\aleph_\alpha = \beth_\alpha$ olduğunu, yani $2^{\aleph_\alpha} = \aleph_{\alpha + 1}$ olduğunu söyler. ZFC ne bu önermeyi ne de değillemesini ispatlar. ZFC'nin $2^\kappa$ kuvvetleri hakkında neyi ispatladığını Bölüm 8 anlatır.

## Analizin büyüklükleri

@fig:crd-beth-ladder içindeki resmin gösterdiği gibi, analizin kümeleri bet merdiveninin ilk üç basamağında yer alır. $|\mathbb{N}| = |\mathbb{Q}| = \beth_0$ olur ve @prop:crd-continuum gereğince $|\mathbb{R}| = |\mathbb{R}^n| = \beth_1$ olur. Sonraki basamağın kümeleri, bütün fonksiyonların ve bütün alt kümelerin kümeleridir.

::: figure fig:crd-beth-ladder {fig=f3-crd-beth-ladder width=1}
$\beth_0$, $\beth_1$ ve $\beth_2$ bet sayıları ve her birinin büyüklüğündeki analiz kümeleri. Her basamak, altındaki basamağın kuvvet kümesidir.
:::

::: proposition prop:crd-continuous-functions (Sürekli fonksiyonlar)
$\mathbb{R}$'den $\mathbb{R}$'ye sürekli fonksiyonların $C(\mathbb{R})$ kümesinin büyüklüğü $\mathfrak{c}$'dir. $\mathbb{R}$'den $\mathbb{R}$'ye bütün fonksiyonların $\mathbb{R}^{\mathbb{R}}$ kümesinin büyüklüğü $2^{\mathfrak{c}}$'dir.
:::

::: proof
$\mathbb{Q}$ üzerinde aynı değerleri alan iki sürekli fonksiyon her yerde aynı değeri alır. Her $x$ gerçek sayısı, $q_n$ rasyonel sayılarından oluşan bir dizinin limitidir ve $f(x) = \lim f(q_n) = \lim g(q_n) = g(x)$ olur. Böylece $f \mapsto f \restriction \mathbb{Q}$ dönüşümü, $C(\mathbb{R})$'den ${}^{\mathbb{Q}}\mathbb{R}$'ye bir bire bir fonksiyondur ve

$$
|C(\mathbb{R})| \le \mathfrak{c}^{\aleph_0} = (2^{\aleph_0})^{\aleph_0} = 2^{\aleph_0 \cdot \aleph_0} = \mathfrak{c}.
$$

Sabit fonksiyonlar $\mathfrak{c}$ tane sürekli fonksiyon verir, dolayısıyla $|C(\mathbb{R})| = \mathfrak{c}$ olur. Bütün fonksiyonlar için $|\mathbb{R}^{\mathbb{R}}| = \mathfrak{c}^{\mathfrak{c}}$ ve

$$
2^{\mathfrak{c}} \le \mathfrak{c}^{\mathfrak{c}} \le (2^{\mathfrak{c}})^{\mathfrak{c}} = 2^{\mathfrak{c} \cdot \mathfrak{c}} = 2^{\mathfrak{c}},
$$

olur (@prop:crd-power-laws ve @thm:crd-hessenberg gereğince).
:::

::: lean prop:crd-continuous-functions
:::

Demek ki $C(\mathbb{R})$ kümesi $\beth_1$ basamağında, $\mathbb{R}^{\mathbb{R}}$ kümesi $\beth_2$ basamağında yer alır. $\mathbb{R}$'den $\mathbb{R}$'ye fonksiyonların çoğu, büyüklük anlamında, sürekli değildir: sürekli olanlar, daha küçük olan $\mathfrak{c} < 2^{\mathfrak{c}}$ kardinalinin bir kümesini oluşturur.

::: example ex:crd-open-sets ($\mathbb{R}$'nin açık kümeleri)
$\mathbb{R}$'nin her $U$ açık kümesi, uçları rasyonel olan ve $U$ içinde kalan $(p, q)$ açık aralıklarının birleşimidir. Dolayısıyla $U$, $\{(p, q) \in \mathbb{Q}^2 : (p, q) \subseteq U\}$ kümesiyle belirlenir. Bu, açık kümelerden büyüklüğü $2^{\aleph_0} = \mathfrak{c}$ olan $\mathcal{P}(\mathbb{Q}^2)$ kümesine bir bire bir fonksiyon verir. $x \in \mathbb{R}$ için $(x, \infty)$ açık kümelerinin hepsi birbirinden farklıdır, bu yüzden tam olarak $\mathfrak{c}$ tane açık küme vardır. Bunların tümleyenleri, $\mathfrak{c}$ tane kapalı küme olduğunu gösterir.
:::

$\mathbb{R}$'nin $2^{\mathfrak{c}}$ tane alt kümesi vardır, bu yüzden $\mathbb{R}$'nin alt kümelerinin çoğu ne açıktır ne de kapalıdır. Aynı sayım, $\mathbb{R}$'nin yalnızca $\mathfrak{c}$ tane sayılabilir alt kümesi olduğunu gösterir: her biri bir dizinin görüntü kümesidir ve $\mathfrak{c}^{\aleph_0} = \mathfrak{c}$ tane dizi vardır.

::: check chk:crd-beth
1. $\mathcal{P}(\mathcal{P}(\mathbb{N}))$ kümesinin büyüklüğü hangi bet sayısıdır?
2. $|C([0, 1])|$, $\mathfrak{c}$'den küçük mü, ona eşit mi, yoksa büyük mü?
3. Genelleştirilmiş süreklilik hipotezi altında $\beth_3$ bir alef olarak nedir?
:::
