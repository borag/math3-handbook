---
title: "Bir afin cebirin boyutu"
source: content/A7-commutative-algebra/06-nullstellensatz/06-nlst-dimension.md
source_hash: "e3ef43f9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir afin bölge için, asal zincirleriyle tanımlanan boyut (Bölüm 1), kesirler cisminin aşkınlık derecesine (A5) eşittir. Bu kısımda $A = k[a_1, \dots, a_n]$, bir $k$ cismi üzerinde bir afin bölge, $K = k(a_1, \dots, a_n)$ ise onun kesirler cismidir. A5, @thm:aclo-degree-invariant gereğince $a_i$'lerin bazıları $K$'nin $k$ üzerinde bir aşkınlık tabanını oluşturur. Demek ki $d = \operatorname{trdeg}_k K$ en çok $n$'dir.

## İki lemma

::: lemma lem:nlst-dimension-drop (Aşkınlık derecesi düşer)
$A$, $k$ üzerinde bir afin bölge ve $\mathfrak{p} \neq (0)$, $A$'nın bir asal ideali olsun. $A/\mathfrak{p}$'nin kesirler cisminin $k$ üzerindeki aşkınlık derecesi, $A$'nın kesirler cismininkinden küçüktür.
:::

::: proof
$d$ ve $e$, $A$ ve $A/\mathfrak{p}$ için aşkınlık dereceleri olsun. $\mathfrak{p}$ modülündeki sınıfları $A/\mathfrak{p}$ için bir aşkınlık tabanı oluşturan $g_1, \dots, g_e \in A$ seçin. $A$ içinde $g_1, \dots, g_e$ arasındaki bir polinom bağıntısı, sınıfları arasında da aynı bağıntıyı verir. Demek ki $g_1, \dots, g_e$, $k$ üzerinde cebirsel bağımsızdır ve $e \leq d$ olur.

$e = d$ olduğunu varsayalım. O zaman $g_1, \dots, g_d$, $K$'nin $k$ üzerinde bir aşkınlık tabanını oluşturur. $h \neq 0$ olan bir $h \in \mathfrak{p}$ alın. $h$, $k(g_1, \dots, g_d)$ üzerinde cebirseldir. Paydalar yok edildikten sonra $c_s \neq 0$ olan bir
$$ c_0 + c_1 h + \dots + c_s h^s = 0 , \qquad c_i \in k[g_1, \dots, g_d] , $$
bağıntısı vardır. $s$'si olabildiğince küçük olan birini seçin. O zaman $s \geq 1$'dir. Ayrıca $c_0 \neq 0$'dır, çünkü aksi hâlde $A$ tamlık bölgesinde $h$'ye bölebilirdik. $\mathfrak{p}$ modülünde bağıntı, $c_0$'ın sınıfının $0$ olduğunu söyler. Ama $c_0$, $g_1, \dots, g_d$'nin sıfırdan farklı bir polinomudur ve bunların sınıfları cebirsel bağımsızdır; bu bir çelişkidir. Demek ki $e < d$ olur.
:::

::: lean lem:nlst-dimension-drop
:::

::: lemma lem:nlst-height-one (Yüksekliği bir olan asallar)
$A$, kesirler cisminin $k$ üzerindeki aşkınlık derecesi $d$ olan, $k$ üzerinde bir afin bölge olsun. $\mathfrak{p}$, yüksekliği $1$ olan bir asal ideal olsun. O zaman $A/\mathfrak{p}$'nin kesirler cisminin $k$ üzerindeki aşkınlık derecesi $d - 1$'dir.
:::

::: proof
@prop:nlst-finite-field-normalization gereğince $A$, bir $P = k[y_1, \dots, y_r]$ polinom halkası üzerinde sonludur. $K$, $k(y_1, \dots, y_r)$ üzerinde cebirsel olduğundan $r = d$ olur. $\mathfrak{q} = \mathfrak{p} \cap P$ diyelim.

Önce $\mathfrak{q}$'nun yüksekliğinin $1$ olduğunu gösterelim. $\mathfrak{q} = (0)$ ise $(0)$ da $\mathfrak{p}$ de $(0)$'ın üstünde bulunur; bunu @prop:intx-incomparability yasaklar. $P$'nin $(0) \subsetneq \mathfrak{q}' \subsetneq \mathfrak{q}$ olan bir $\mathfrak{q}'$ asalının var olduğunu varsayalım. $P$ halkası bir tek türlü çarpanlama bölgesidir (A4, @cor:pring-z-ufd), dolayısıyla @prop:intx-ufd-normal gereğince tam kapalıdır. @thm:intx-going-down gereğince $A$'nın, $\mathfrak{p}' \cap P = \mathfrak{q}'$ olan bir $\mathfrak{p}' \subsetneq \mathfrak{p}$ asalı vardır. O zaman $\mathfrak{p}' \neq (0)$ olur; bu, $\mathfrak{p}$'nin yüksekliğinin $1$ olmasıyla çelişir.

$\mathfrak{q}$ asalı sıfırdan farklı bir polinomu, dolayısıyla onun indirgenemez çarpanlarından birini, yani $f$'yi içerir. $(f)$ ideali, $\mathfrak{q}$'nun içinde sıfırdan farklı bir asaldır, dolayısıyla $\mathfrak{q} = (f)$ olur. $f$ polinomu sabit değildir. Diyelim ki $y_d$ onda geçiyor. $f$'nin sıfırdan farklı bir katının $y_d$'ye göre derecesi pozitiftir, dolayısıyla $y_1, \dots, y_{d-1}$'in sıfırdan farklı hiçbir polinomu $(f)$ içinde değildir. O hâlde $y_1, \dots, y_{d-1}$'in $P/\mathfrak{q}$ içindeki sınıfları cebirsel bağımsızdır. $P/\mathfrak{q}$ için aşkınlık derecesi en az $d - 1$'dir ve @lem:nlst-dimension-drop gereğince $d$'den küçüktür. Son olarak $A/\mathfrak{p}$, $P/\mathfrak{q}$ üzerinde tamdır, dolayısıyla kesirler cismi $P/\mathfrak{q}$'nunki üzerinde cebirseldir ve aşkınlık derecesi aynıdır.
:::

::: lean lem:nlst-height-one
:::

## Teorem

Bir asal idealler zincirine, ne içeride ne de bir uçta, hiçbir asal eklenemiyorsa zincir maksimaldir. Bir tamlık bölgesinde maksimal bir zincir $(0)$ ile başlar ve bir maksimal idealle biter.

::: theorem thm:nlst-dimension (Bir afin bölgenin boyutu)
$A$, bir $k$ cismi üzerinde, kesirler cismi $K$ olan bir afin bölge olsun. O zaman
$$ \dim A = \operatorname{trdeg}_k K , $$
ve $A$'nın her maksimal asal idealler zincirinin uzunluğu bu sayıdır.
:::

::: proof
$d = \operatorname{trdeg}_k K$ olsun ve $\mathfrak{p}_0 \subsetneq \mathfrak{p}_1 \subsetneq \dots \subsetneq \mathfrak{p}_m$, $A$'nın bir asallar zinciri olsun. $A/\mathfrak{p}_i$ afin bölgelerine uygulanan @lem:nlst-dimension-drop gereğince $A/\mathfrak{p}_0, \dots, A/\mathfrak{p}_m$ için aşkınlık dereceleri kesin olarak azalır. Bunlar $0$ ile $d$ arasında tam sayılardır. Demek ki $m \leq d$ olur. Özel olarak her zincir maksimal bir zincire genişletilebilir.

Zincir maksimal olsun. $m = d$ olduğunu $d$ üzerinden tümevarımla gösteririz. $d = 0$ ise $A$, $k$ cismi üzerinde cebirseldir, dolayısıyla tamdır. Demek ki $A$, @prop:intx-field gereğince bir cisimdir ve $m = 0$'dır. $d \geq 1$ olsun. $\mathfrak{p}_0 = (0)$'dır. $m = 0$ ise $(0)$ bir maksimal idealdir ve $A$ bir cisimdir. @thm:nlst-zariski gereğince $k$'nin sonlu bir genişlemesidir, dolayısıyla $d = 0$ olur; bu bir çelişkidir. Demek ki $m \geq 1$'dir ve $\mathfrak{p}_1$'in yüksekliği $1$'dir, çünkü $(0)$ ile $\mathfrak{p}_1$'in kesin olarak arasında hiçbir asal yoktur. @lem:nlst-height-one gereğince $A/\mathfrak{p}_1$ afin bölgesinin aşkınlık derecesi $d - 1$'dir. $\mathfrak{p}_1/\mathfrak{p}_1 \subsetneq \dots \subsetneq \mathfrak{p}_m/\mathfrak{p}_1$ asalları onda maksimal bir zincir oluşturur. Tümevarım gereğince $m - 1 = d - 1$ olur.
:::

::: lean thm:nlst-dimension
:::

Cebirsel kapalı bir cisim üzerindeki bir $X$ indirgenemez varyetesi için $\dim k[X]$, $X$ üzerindeki cebirsel bağımsız fonksiyonların en büyük sayısıdır.

::: corollary cor:nlst-polynomial-dimension (Bir polinom halkasının boyutu)
$k$ bir cisim ve $P = k[x_1, \dots, x_n]$ olsun.

1. $\dim P = n$'dir ve $P$'nin her maksimal idealinin yüksekliği $n$'dir.
2. $P$ içinde yüksekliği $1$ olan asallar, $f$ indirgenemez olmak üzere $(f)$ idealleridir ve böyle $f$ için $\dim P/(f) = n - 1$ olur.
3. $k$ üzerinde bir $A \neq 0$ afin cebiri bir $k[y_1, \dots, y_d]$ polinom halkası üzerinde sonlu ise $\dim A = d$ olur. Özel olarak $d$ yalnızca $A$'ya bağlıdır ve $A$, $n$ elemanla üretiliyorsa $\dim A \leq n$ olur.
:::

::: proof
1. $k(x_1, \dots, x_n)$ cisminin aşkınlık tabanı $x_1, \dots, x_n$'dir. $(0)$'dan bir $\mathfrak{m}$ maksimal idealine giden, olabilecek en büyük uzunluktaki bir asallar zinciri, $P$'nin maksimal bir zinciridir, dolayısıyla uzunluğu $n$'dir.
2. $\mathfrak{p}$'nin yüksekliği $1$ olsun. $\mathfrak{p}$ indirgenemez bir $f$ polinomu içerir ve $(f)$ asal olmak üzere $(0) \subsetneq (f) \subseteq \mathfrak{p}$ olur. Demek ki $\mathfrak{p} = (f)$'dir. Tersine, $f$ indirgenemez olsun ve $\mathfrak{q}$, $(0) \neq \mathfrak{q} \subseteq (f)$ olan bir asal olsun. O zaman $\mathfrak{q}$ indirgenemez bir $g$ içerir ve $f$, $g$'yi böler. Demek ki $(g) = (f)$ ve $\mathfrak{q} = (f)$ olur. $P/(f)$'nin boyutu @lem:nlst-height-one ile teoremden çıkar.
3. @cor:intx-dimension gereğince $\dim A = \dim k[y_1, \dots, y_d]$'dir ve bu, 1. madde gereğince $d$'dir. @prop:nlst-finite-field-normalization gereğince böyle $d$'lerden biri en çok $n$'dir.
:::

::: lean cor:nlst-polynomial-dimension
:::

@fig:nlst-chain, @eq:prsp-poly-chain zincirini $n = 3$ için, değişkenler $z$, $y$, $x$ sırasında olmak üzere çizer.

::: figure fig:nlst-chain {fig=a7-nlst-chain width=0.8}
$k[x, y, z]$ içinde maksimal bir asallar zinciri ve ona karşılık gelen varyeteler. $(0) \subsetneq (z) \subsetneq (y, z) \subsetneq (x, y, z)$ asalları büyür, varyeteler ise uzaydan bir düzleme, bir doğruya ve bir noktaya küçülür. Zincirin uzunluğu $3$'tür.
:::

::: example ex:nlst-plane-primes ($k[x, y]$'nin bütün asalları)
Sonuç gereğince $k[x, y]$'nin bir asalının yüksekliği $0$, $1$ ya da $2$'dir. Yüksekliği $0$ ve $1$ olanlar $(0)$ ve $f$ indirgenemez olmak üzere $(f)$ idealleridir. Yüksekliği $2$ olan bir asal maksimaldir, çünkü $\dim k[x, y] = 2$'dir. $k$ cebirsel kapalı ise bu asal, bir $(a, b)$ noktası için $(x - a, y - b)$'dir. Demek ki @fig:prsp-spec-plane, Bölüm 1'in iddia ettiği gibi, $\operatorname{Spec} k[x, y]$'nin bütün noktalarını gösterir. Bunlar düzlem, indirgenemez eğriler ve kapalı noktalardır.
:::

## İki asal arasındaki zincirler

::: proposition prop:nlst-catenary (Bir afin bölgedeki zincirler)
$A$, bir cisim üzerinde bir afin bölge olsun.

1. $A$'nın her $\mathfrak{p}$ asal ideali için
$$ \operatorname{ht}\mathfrak{p} + \dim A/\mathfrak{p} = \dim A . $$ {#eq:nlst-height-dim}
2. $\mathfrak{p} \subseteq \mathfrak{q}$ asallar olsun. $\mathfrak{p}$'den $\mathfrak{q}$'ya giden ve kendisine hiçbir asal eklenemeyen her asallar zincirinin uzunluğu $\dim A/\mathfrak{p} - \dim A/\mathfrak{q}$'dur.
:::

::: proof
Önce 2. maddeyi ispatlıyoruz. $s$, $\mathfrak{p}$'den $\mathfrak{q}$'ya giden böyle bir zincirin uzunluğu olsun. Zinciri, $\mathfrak{q}$'dan bir maksimal ideale giden ve yine başka bir asala yer kalmayan bir zincirle sürdürün. $\mathfrak{q}$ modülünde, eklenen parça $A/\mathfrak{q}$'nun maksimal bir zinciridir, dolayısıyla @thm:nlst-dimension gereğince uzunluğu $\dim A/\mathfrak{q}$'dur. $\mathfrak{p}$ modülünde, bütün zincir $A/\mathfrak{p}$'nin, uzunluğu $\dim A/\mathfrak{p}$ olan maksimal bir zinciridir. Demek ki $s = \dim A/\mathfrak{p} - \dim A/\mathfrak{q}$ olur.

1\. madde için $(0)$'dan $\mathfrak{p}$'ye giden, uzunluğu $\operatorname{ht}\mathfrak{p}$ olan bir zincir alın. Ona hiçbir asal eklenemez, dolayısıyla 2. madde $\operatorname{ht}\mathfrak{p} = \dim A - \dim A/\mathfrak{p}$ eşitliğini verir.
:::

::: lean prop:nlst-catenary
:::

Verilen iki asal arasındaki böyle zincirlerin hepsinin uzunluğunun aynı ve sonlu olduğu bir halkaya *katener* denir. Önerme, @eq:prsp-height-dim eşitsizliğini afin bölgeler için bir eşitliğe dönüştürür.

Tamlık bölgesi koşulu önemlidir. Bir düzlem ile bir doğrunun $k[x, y, z]/(xy, xz)$ halkasının, uzunlukları $2$ ve $1$ olan maksimal zincirleri vardır ve @eq:nlst-height-dim, doğrunun düzlem dışındaki noktalarında bozulur (@exr:nlst-plane-line).

Bir $A$ afin cebirinin bir $I$ ideali için $\dim A/I \leq \dim A$ olur, çünkü $A/I$'nın asalları $A$'nın asallarıdır. Sonucun 3. maddesi gereğince bir $A \neq 0$ afin cebirinin boyutu ancak ve ancak $k$ üzerinde sonlu bir cebir ise $0$'dır.

::: check chk:nlst-dimension
1. $k[x, y, z]/(xz - y^2)$'nin boyutu nedir? Onda, $(0)$ ile başlayan ve $(x, y)$'nin sınıfını içeren maksimal bir asallar zinciri söyleyin.
2. $X \subseteq \mathbb{C}^3$, $\dim \mathbb{C}[X] = 0$ olan bir indirgenemez varyete olsun. $X$ nedir?
3. $A$, boyutu $5$ olan bir afin bölge ve $\mathfrak{p}$, yüksekliği $2$ olan bir asal olsun. $A/\mathfrak{p}$'nin maksimal bir asallar zincirinin uzunluğu kaçtır?
:::
