---
title: "Krull boyutu"
source: content/A7-commutative-algebra/01-prime-spectrum/07-prsp-dimension.md
source_hash: "a3f43387"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir nokta bir eğrinin, bir eğri de bir yüzeyin üzerinde yer alır. @fig:prsp-opening içinde $(2, x)$ kapalı noktası $V(2)$ lifinin üzerindedir, bu lif de bütün $V(0)$ yüzeyinin içindedir. @thm:prsp-irreducible gereğince bu indirgenemez kapalı kümeler $(2, x) \supsetneq (2) \supsetneq (0)$ asallarıdır. Böyle zincirlerdeki adımları saymak her halka için bir boyut verir.

::: definition def:prsp-chain (Asal idealler zinciri)
Bir $A$ halkasında uzunluğu $n$ olan bir **asal idealler zinciri** (chain of prime ideals), $A$'nın asal ideallerinin bir $\mathfrak{p}_0 \subsetneq \mathfrak{p}_1 \subsetneq \dots \subsetneq \mathfrak{p}_n$ dizisidir.
:::

::: lean def:prsp-chain
:::

Uzunluk asalları değil, kesin kapsamaları sayar. Tek başına bir asal, uzunluğu $0$ olan bir zincirdir.

::: definition def:prsp-krull-dimension (Krull boyutu)
Sıfırdan farklı bir $A$ halkasının $\dim A$ **Krull boyutu** (Krull dimension), $A$'nın asal idealler zincirlerinin uzunluklarının supremumudur. Bu, bir $0, 1, 2, \dots$ sayısı ya da $\infty$'dur. Sıfır halkası için $\dim 0 = -\infty$ deriz.
:::

::: lean def:prsp-krull-dimension
:::

::: definition def:prsp-height (Bir asal idealin yüksekliği)
$A$'nın bir $\mathfrak{p}$ asal ideali için **asal idealin yüksekliği** (height of a prime ideal), $\mathfrak{p}$'de biten $\mathfrak{p}_0 \subsetneq \dots \subsetneq \mathfrak{p}_n = \mathfrak{p}$ asal idealler zincirlerinin uzunluklarının $\operatorname{ht}(\mathfrak{p})$ supremumudur.
:::

::: lean def:prsp-height
:::

Sıfır halkasının hiç zinciri yoktur ve boş kümenin supremumu $-\infty$'dur. $\mathfrak{p}$'nin yüksekliği $\mathfrak{p}$'den aşağıya bakar ve minimal asallar, yüksekliği $0$ olan asallardır. Bölüm 2, $\operatorname{ht}(\mathfrak{p})$'nin, yalnızca $\mathfrak{p}$'nin içindeki asalları gören bir halkanın, yani $\mathfrak{p}$'de yerelleştirmenin boyutu olduğunu gösterir.

::: example ex:prsp-dim-small (Boyutu 0 ve 1 olan halkalar)
Bir cismin yalnız bir asalı, $(0)$ vardır, dolayısıyla boyutu $0$'dır. $k[x]/(x^2)$ halkasının yalnız bir asalı vardır, dolayısıyla onun da boyutu $0$'dır. $\mathbb{Z}/12$ halkasının asalları $(2)$ ve $(3)$'tür ve hiçbiri ötekini içermez, dolayısıyla $\dim\mathbb{Z}/12 = 0$'dır. Boyutu $0$ olan bir halka, her asalı maksimal olan bir halkadır.

$A$, $\mathbb{Z}$ ya da $k[x]$ gibi, cisim olmayan bir esas ideal bölgesi olsun. Sıfırdan farklı bir asal, $p$ indirgenemez olmak üzere $(p)$'dir ve maksimaldir (A4, @prop:ufd-pid-irreducible-maximal). Dolayısıyla her zincir $(0) \subsetneq (p)$ biçimindedir ya da daha kısadır. Sıfırdan farklı ve tersinir olmayan bir eleman, $(0)$ olmayan bir maksimal idealin içindedir, dolayısıyla böyle bir zincir vardır ve $\dim A = 1$'dir. Burada $\operatorname{ht}(0) = 0$ ve $\operatorname{ht}(p) = 1$'dir.
:::

@thm:prsp-irreducible gereğince asalların bir $\mathfrak{p}_0 \subsetneq \dots \subsetneq \mathfrak{p}_n$ zinciri, indirgenemez kapalı kümelerin bir $V(\mathfrak{p}_0) \supsetneq \dots \supsetneq V(\mathfrak{p}_n)$ zinciri ile aynı şeydir. Dolayısıyla $\dim A$, $\operatorname{Spec} A$'nın indirgenemez kapalı alt kümelerinin zincirlerinin uzunluklarının supremumudur. Bu tanım her topolojik uzay için anlamlıdır. Mathlib onu `topologicalKrullDim` olarak ifade eder ve bir spektrum için `ringKrullDim`'e eşit olduğunu ispatlar. $\operatorname{Spec}\mathbb{Z}$ için en uzun zincirler, uzunluğu $1$ olan $\operatorname{Spec}\mathbb{Z} \supsetneq \{(p)\}$ zincirleridir, dolayısıyla $\operatorname{Spec}\mathbb{Z}$ bir eğridir.

::: proposition prop:prsp-dim-zx ($\mathbb{Z}[x]$'in boyutu)
$\dim\mathbb{Z}[x] = 2$'dir.
:::

::: proof
$(0) \subsetneq (2) \subsetneq (2, x)$ zincirinin uzunluğu $2$'dir. Burada $\mathbb{Z}[x]/(2) \cong \mathbb{F}_2[x]$ bir tamlık bölgesi olduğundan $(2)$ asaldır ve $\mathbb{Z}[x]/(2, x) \cong \mathbb{F}_2$ olduğundan $(2, x)$ maksimaldir. $x \notin (2)$ ve $2 \neq 0$ olduğundan kapsamalar kesindir. Dolayısıyla $\dim\mathbb{Z}[x] \ge 2$'dir.

Ters yöndeki sınır için @exr:prsp-dim-zx alıştırmasının ispatladığı iki olguyu kullanırız. Birincisi, $P \cap \mathbb{Z} = 0$ olan sıfırdan farklı bir $P$ asalı, derecesi pozitif olan indirgenemez bir $f$ için $(f)$'dir. İkincisi, böyle bir $(f)$'den kesin olarak büyük olan her asal bir asal sayı içerir. $P_0 \subsetneq \dots \subsetneq P_n$ bir zincir olsun. $P_i \cap \mathbb{Z}$ idealleri, $\mathbb{Z}$'nin $i$ ile büyüyen asallarıdır, dolayısıyla ilk birkaçı $0$, ötekiler ise aynı $(p)$ idealidir. İkinci olgu gereğince zincirin en çok iki asalının $\mathbb{Z}$ ile kesişimi $0$'dır; bunlar $(0)$ ve bir $(f)$'dir. $P_i \cap \mathbb{Z} = (p)$ olan asallar, boyutu $1$ olan $V(p) \cong \operatorname{Spec}\mathbb{F}_p[x]$'in içindedir, dolayısıyla bunlardan en çok iki tane vardır. İki tane varsa küçük olan $(p)$, yani lifin jenerik noktasıdır. Dolayısıyla uzunluğu $3$ olan bir zincir $(0) \subsetneq (f) \subsetneq (p) \subsetneq P_3$ olurdu. O zaman $p$, $f$'yi böler; bu, derecesi pozitif olan indirgenemez bir $f$ için olanaksızdır. Dolayısıyla $n \le 2$'dir.
:::

::: lean prop:prsp-dim-zx
:::

Aynı sayım, üç tür noktanın ne olduğunu gösterir. $(p, f)$ kapalı noktalarının yüksekliği $2$, $(p)$ ve $(f)$ asallarının yüksekliği $1$, $(0)$'ın yüksekliği $0$'dır. @fig:prsp-chain, ispattaki zinciri bir yüzey, bir eğri ve bir nokta olarak gösterir.

::: figure fig:prsp-chain {fig=a7-prsp-chain width=0.9}
$\operatorname{Spec}\mathbb{Z}[x]$ içindeki $(0) \subsetneq (2) \subsetneq (2, x)$ zinciri, kapalı kümeler olarak okunmuş: bütün $V(0)$ yüzeyi, $2$ üzerindeki $V(2)$ lifi ve $V(2, x)$ kapalı noktası. Uzunluğu $2$ olan bir asallar zinciri, uzunluğu $2$ olan bir indirgenemez kapalı kümeler zinciridir.
:::

::: proposition prop:prsp-height-dim (Yükseklik ve boyut)
Bir $A$ halkasının her $\mathfrak{p}$ asalı için
$$ \operatorname{ht}(\mathfrak{p}) + \dim A/\mathfrak{p} \le \dim A . $$ {#eq:prsp-height-dim}
:::

::: proof
$A$ içinde bir $\mathfrak{p}_0 \subsetneq \dots \subsetneq \mathfrak{p}_r = \mathfrak{p}$ zinciri ve $A/\mathfrak{p}$ içinde bir $\mathfrak{q}_0 \subsetneq \dots \subsetneq \mathfrak{q}_s$ zinciri alın. Karşılık teoremi gereğince $\mathfrak{q}_i$'ler, $A$'nın $\mathfrak{p} \subseteq \mathfrak{p}'_0 \subsetneq \dots \subsetneq \mathfrak{p}'_s$ asalları için $\mathfrak{p}'_i/\mathfrak{p}$'dir. O zaman $\mathfrak{p}_0 \subsetneq \dots \subsetneq \mathfrak{p}_r \subseteq \mathfrak{p}'_0 \subsetneq \dots \subsetneq \mathfrak{p}'_s$'dir ve $\mathfrak{p}$'ye eşitse $\mathfrak{p}'_0$'ı atmak, uzunluğu en az $r + s$ olan bir zincir bırakır. Dolayısıyla $r + s \le \dim A$'dır ve her iki zincir üzerinden supremum almak @eq:prsp-height-dim eşitsizliğini verir.
:::

::: lean prop:prsp-height-dim
:::

Eşitsizlik kesin olabilir. $A = k[x] \times k$ olsun. @eq:prsp-spec-product gereğince $\operatorname{Spec} A$, bir doğru ile buna eklenen bir noktadan, $\mathfrak{p} = k[x] \times 0$ asalından oluşur. O zaman $\dim A = 1$'dir, $\operatorname{ht}(\mathfrak{p}) = 0$ ve $\dim A/\mathfrak{p} = \dim k = 0$'dır. Bir cisim üzerinde sonlu tipli tamlık bölgeleri için Bölüm 6 eşitliğin geçerli olduğunu gösterir.

## Polinom halkaları

$k[x_1, \dots, x_n]$ içinde
$$ (0) \subsetneq (x_1) \subsetneq (x_1, x_2) \subsetneq \dots \subsetneq (x_1, \dots, x_n) $$ {#eq:prsp-poly-chain}
zincirinin uzunluğu $n$'dir. Her ideal asaldır, çünkü $(x_1, \dots, x_i)$'ye göre bölüm halkası $k[x_{i + 1}, \dots, x_n]$'dir ve bu bir tamlık bölgesidir. Kapsamalar kesindir, çünkü $x_1 = \dots = x_i = 0$ koymanın gösterdiği gibi $x_{i + 1} \notin (x_1, \dots, x_i)$'dir. Dolayısıyla $\dim k[x_1, \dots, x_n] \ge n$'dir. Bölüm 6 eşitliği ispatlar. Sonsuz sayıda değişkenli $k[x_1, x_2, \dots]$ halkası, her $n$ için @eq:prsp-poly-chain zincirini içerir, dolayısıyla bir tamlık bölgesi olduğu hâlde boyutu $\infty$'dur.

Bölüm 7, bir Noether halkasının her asalının yüksekliğinin sonlu olduğunu gösterir ve Nagata'nın, boyutu sonsuz olan bir Noether halkası örneğini ifade eder.

::: check chk:prsp-dimension
1. $n \ge 2$ için $\dim\mathbb{Z}/n$'yi ve $\dim(\mathbb{Z} \times \mathbb{Z})$'yi bulun.
2. $\mathbb{Z}[x]$ içinde $(3, x^2 + 1)$'in yüksekliğini, orada biten, uzunluğu $2$ olan bir zincirle bulun.
3. $k[x, y, z]$ içinde $(0)$'dan başlayan, $(xy - z)$'den geçen ve uzunluğu $3$ olan bir zincir bulun.
:::
