---
title: "Üstte bulunma ve yukarı çıkma"
source: content/A7-commutative-algebra/05-integral-extensions/04-intx-going-up.md
source_hash: "e6f9dec2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$A \subseteq B$ olsun. $B$'nin her $\mathfrak{q}$ asalının daraltılmışı, $A$'nın $\mathfrak{q} \cap A$ asalıdır; bu, $\mathfrak{q}$'nun @prop:prsp-functorial içindeki $\operatorname{Spec} B \to \operatorname{Spec} A$ dönüşümü altındaki görüntüsüdür. Bu kısım, $A$'nın hangi asallarına ulaşıldığını ve iki halkanın asal zincirlerinin nasıl karşılaştırıldığını sorar.

::: definition def:intx-lying-over (Üstte bulunma, yukarı çıkma, aşağı inme ve karşılaştırılamazlık)
$A \subseteq B$ olsun. $\mathfrak{q} \cap A = \mathfrak{p}$ olduğunda $B$'nin $\mathfrak{q}$ asalı $A$'nın $\mathfrak{p}$ asalının üstünde bulunur. Genişlemenin şu özellikleri vardır:

1. $A$'nın her asalının üstünde $B$'nin bir asalı bulunduğunda **üstte bulunma** (lying over);
2. $A$'nın $\mathfrak{p} \subseteq \mathfrak{p}'$ asalları ve $\mathfrak{p}$'nin üstündeki $\mathfrak{q}$ için $\mathfrak{p}'$'nün üstünde bir $\mathfrak{q}' \supseteq \mathfrak{q}$ asalı bulunduğunda **yukarı çıkma** (going up);
3. $A$'nın $\mathfrak{p}' \subseteq \mathfrak{p}$ asalları ve $\mathfrak{p}$'nin üstündeki $\mathfrak{q}$ için $\mathfrak{p}'$'nün üstünde bir $\mathfrak{q}' \subseteq \mathfrak{q}$ asalı bulunduğunda **aşağı inme** (going down);
4. $B$'nin, $A$'nın aynı asalının üstündeki iki $\mathfrak{q} \subseteq \mathfrak{q}'$ asalı eşit olduğunda **karşılaştırılamazlık** (incomparability).
:::

::: lean def:intx-lying-over
:::

$\mathfrak{p}$'nin üstündeki asallar @def:lclz-fibre tanımındaki lifi oluşturur. Üstte bulunma her lifin boş olmadığını, karşılaştırılamazlık ise hiçbir lifin biri ötekinin içinde olan iki asal içermediğini söyler (@fig:intx-lying-over). $k[x] \subseteq k[x, 1/x]$ genişlemesinde, $x$ yukarıda tersinir olduğundan $(x)$'in üstünde hiçbir asal yoktur. Demek ki üstte bulunma geçersizdir ve bu genişleme tam değildir.

::: figure fig:intx-lying-over {fig=a7-intx-lying-over width=0.9}
$\mathbb{Z} \subseteq \mathbb{Z}[\sqrt{-5}]$ için üstte bulunma ve karşılaştırılamazlık. $\mathbb{Z}[\sqrt{-5}]$'in spektrumu $\mathbb{Z}$'ninkinin üstüne çizilmiştir ve her sütun, tek bir asal üzerindeki, $p$ modülünde $x^2 + 5$'ten okunan liftir. Hiçbir sütun boş değildir ve bir sütunun hiçbir iki noktası biri ötekinin içinde değildir. İçi boş küçük noktalar $(0)$ jenerik noktalarıdır, içi boş büyük nokta ise atıl $(11)$ asalıdır.
:::

## Tamlık bölgelerinin tam genişlemeleri

::: proposition prop:intx-field (Bir tam genişlemede cisimler)
$A \subseteq B$ bir tam genişleme olsun.

1. $A$ ve $B$ tamlık bölgeleri ise $A$ ancak ve ancak $B$ bir cisim ise bir cisimdir.
2. $\mathfrak{q}$, $B$'nin bir asalı ve $\mathfrak{p} = \mathfrak{q} \cap A$ olsun. O zaman $\mathfrak{q}$ ancak ve ancak $\mathfrak{p}$ maksimal ise maksimaldir.
:::

::: proof
1. $A$ bir cisim ve $b \in B$ sıfırdan farklı olsun. $b$ için, derecesi $n$ en küçük olan bir @eq:intx-integral-equation denklemi alın. $a_n = 0$ ise $b$ ile derecesi $n - 1$ olan bir denklemin çarpımı sıfırdır ve $B$ bir tamlık bölgesi olduğundan bu daha kısa bir denklem verir. Demek ki $a_n \neq 0$ olur ve
$$ b \cdot (b^{n-1} + a_1 b^{n-2} + \dots + a_{n-1}) = -a_n $$
eşitliği, $b$'nin tersinin $-a_n^{-1}(b^{n-1} + \dots + a_{n-1}) \in B$ olduğunu gösterir. Şimdi $B$ bir cisim ve $a \in A$ sıfırdan farklı olsun. O zaman $a^{-1} \in B$, $a^{-n} + a_1 a^{-n+1} + \dots + a_n = 0$ ile $A$ üzerinde tamdır. $a^{n-1}$ ile çarpmak $a^{-1} = -(a_1 + a_2 a + \dots + a_n a^{n-1}) \in A$ verir.
2. $A/\mathfrak{p} \to B/\mathfrak{q}$ dönüşümü birebirdir, çekirdeği $(\mathfrak{q} \cap A)/\mathfrak{p} = 0$'dır. Bir tam bağımlılık denklemini $\mathfrak{q}$ modülünde indirgemek, $B/\mathfrak{q}$'nun $A/\mathfrak{p}$ üzerinde tam olduğunu gösterir. İkisi de tamlık bölgesidir, dolayısıyla 1. madde uygulanır: $B/\mathfrak{q}$ ancak ve ancak $A/\mathfrak{p}$ bir cisim ise bir cisimdir.
:::

::: lean prop:intx-field
:::

## Üstte bulunma

::: theorem thm:intx-lying-over (Üstte bulunma)
$A \subseteq B$ bir tam genişleme olsun. $A$'nın her $\mathfrak{p}$ asalı için $B$'nin, $\mathfrak{q} \cap A = \mathfrak{p}$ olan bir $\mathfrak{q}$ asalı vardır.
:::

::: proof
$S = A \setminus \mathfrak{p}$ olsun ve $B_{\mathfrak{p}} = S^{-1}B$ koyun. @prop:intx-normal-local ispatının birinci yarısı gereğince $A_{\mathfrak{p}} \subseteq B_{\mathfrak{p}}$ bir tam genişlemedir. $B_{\mathfrak{p}}$ halkası, $A_{\mathfrak{p}}$'yi içerdiğinden sıfır değildir, dolayısıyla bir $\mathfrak{n}$ maksimal ideali vardır. @prop:intx-field önermesinin 2. maddesi gereğince $\mathfrak{n} \cap A_{\mathfrak{p}}$, $A_{\mathfrak{p}}$'nin bir maksimal idealidir. Bu yerel halkanın yalnızca $\mathfrak{p}A_{\mathfrak{p}}$ maksimal ideali vardır (@prop:lclz-local), dolayısıyla $\mathfrak{n} \cap A_{\mathfrak{p}} = \mathfrak{p}A_{\mathfrak{p}}$ olur. $\mathfrak{q}$, $\mathfrak{n}$'nin $B$ içindeki ters görüntüsü olsun; bu, $B$'nin bir asalıdır. $A \to B \to B_{\mathfrak{p}}$ ve $A \to A_{\mathfrak{p}} \to B_{\mathfrak{p}}$ dönüşümleri örtüşür. Demek ki $\mathfrak{q} \cap A$, $\mathfrak{p}A_{\mathfrak{p}}$'nin $A$ içindeki ters görüntüsüdür; bu da @thm:lclz-prime-correspondence gereğince $\mathfrak{p}$'dir.
:::

::: lean thm:intx-lying-over
:::

$A \subseteq B$ kapsaması önemlidir. $\mathbb{Z} \to \mathbb{Z}/2$ dönüşümü örtendir, dolayısıyla tamdır, ama $\mathbb{Z}/2$'nin hiçbir asalı $(3)$'ün üstünde bulunmaz. Tam bir $\varphi : A \to B$ dönüşümü için teorem $\varphi(A) \cong A/\ker\varphi$'ye uygulanır. Demek ki $\operatorname{Spec} B \to \operatorname{Spec} A$'nın görüntüsü $V(\ker\varphi)$ kapalı kümesidir.

::: proposition prop:intx-incomparability (Karşılaştırılamazlık)
$A \subseteq B$ bir tam genişleme ve $\mathfrak{q} \subseteq \mathfrak{q}'$, $B$'nin $\mathfrak{q} \cap A = \mathfrak{q}' \cap A$ olan asalları olsun. O zaman $\mathfrak{q} = \mathfrak{q}'$ olur.
:::

::: proof
$\mathfrak{p} = \mathfrak{q} \cap A$ koyun. @prop:intx-field önermesinin 2. maddesindeki gibi $A/\mathfrak{p} \subseteq B/\mathfrak{q}$, tamlık bölgelerinin bir tam genişlemesidir. $B/\mathfrak{q}$'nun $\bar{\mathfrak{q}}' = \mathfrak{q}'/\mathfrak{q}$ asalının $A/\mathfrak{p}$ ile kesişimi sıfırdır, çünkü sınıfı $\bar{\mathfrak{q}}'$ içinde olan bir $a \in A$, $\mathfrak{q}' \cap A = \mathfrak{p}$ içindedir. $\bar{\mathfrak{q}}'$'nün sıfırdan farklı bir $b$ elemanı olduğunu varsayalım ve $b$ için $A/\mathfrak{p}$ üzerinde, derecesi en küçük olan bir @eq:intx-integral-equation denklemi alın. @prop:intx-field ispatındaki gibi $a_n \neq 0$ olur. Ama $a_n = -b(b^{n-1} + \dots + a_{n-1})$, $\bar{\mathfrak{q}}' \cap (A/\mathfrak{p}) = 0$ içindedir; bu bir çelişkidir. Demek ki $\bar{\mathfrak{q}}' = 0$ ve $\mathfrak{q}' = \mathfrak{q}$ olur.
:::

::: lean prop:intx-incomparability
:::

## Yukarı çıkma

::: theorem thm:intx-going-up (Yukarı çıkma)
$A \subseteq B$ bir tam genişleme olsun. $\mathfrak{p} \subseteq \mathfrak{p}'$, $A$'nın asalları ve $\mathfrak{q}$, $B$'nin $\mathfrak{p}$'nin üstündeki bir asalı olsun. O zaman $B$'nin, $\mathfrak{p}'$'nün üstünde bir $\mathfrak{q}' \supseteq \mathfrak{q}$ asalı vardır.
:::

::: proof
@prop:intx-field önermesinin 2. maddesindeki gibi $A/\mathfrak{p} \subseteq B/\mathfrak{q}$ bir tam genişlemedir. @thm:intx-lying-over gereğince $\mathfrak{p}'/\mathfrak{p}$ asalının üstünde bir $\bar{\mathfrak{q}}'$ asalı vardır. Bunun $B$ içindeki $\mathfrak{q}'$ ters görüntüsü, $\mathfrak{q}$'yu içeren bir asaldır. Bir $a \in A$ ancak ve ancak sınıfı $\bar{\mathfrak{q}}' \cap (A/\mathfrak{p}) = \mathfrak{p}'/\mathfrak{p}$ içinde ise, yani $a \in \mathfrak{p}'$ ise $\mathfrak{q}'$'nün içindedir.
:::

::: lean thm:intx-going-up
:::

Teoremi yinelemek bütün bir zinciri, her seferinde bir adım olmak üzere yükseltir (@fig:intx-going-up). $i$, $T^2 + 1$'in bir kökü olduğundan tam olan $\mathbb{Z}[x] \subseteq \mathbb{Z}[i][x]$ içinde $(0) \subset (x) \subset (x, 5)$ zinciri $(0) \subset (x) \subset (x, 2 + i)$'ye yükseltilir. Gerçekten $\mathbb{Z}[i][x]/(x, 2 + i) \cong \mathbb{Z}[i]/(2 + i) \cong \mathbb{F}_5$ olur, dolayısıyla $(x, 2 + i)$'nin daraltılmışı $\mathbb{Z}[x] \to \mathbb{F}_5$'in $(x, 5)$ çekirdeğidir. $(x, 2 - i)$ asalı en üst adımın ikinci bir yükseltilmişidir.

::: figure fig:intx-going-up {fig=a7-intx-going-up width=0.8}
$\mathbb{Z}[x] \subseteq \mathbb{Z}[i][x]$ içinde yukarı çıkma. $\mathbb{Z}[x]$'in $(0) \subset (x) \subset (x, 5)$ zinciri solda, yükseltilmiş zincir sağdadır. Her adım, zaten seçilmiş olan asaldan başlar ve yukarı çıkar. En üst adımın iki seçeneği vardır: $(x, 2 + i)$ ve $(x, 2 - i)$.
:::

::: corollary cor:intx-dimension (Tam genişlemeler boyutu korur)
$A \subseteq B$, $A \neq 0$ olan bir tam genişleme olsun. O zaman $\dim B = \dim A$ olur.
:::

::: proof
$\mathfrak{q}_0 \subsetneq \dots \subsetneq \mathfrak{q}_n$, @def:prsp-chain anlamında $B$'nin bir asallar zinciri olsun. $\mathfrak{q}_i \cap A$ asalları $A$'nın bir zincirini oluşturur ve @prop:intx-incomparability gereğince iki komşunun daraltılmışı hiçbir zaman aynı değildir. Demek ki $\dim A \ge n$ olur. Tersine, $\mathfrak{p}_0 \subsetneq \dots \subsetneq \mathfrak{p}_n$, $A$'nın bir zinciri olsun. @thm:intx-lying-over $\mathfrak{p}_0$'ın üstünde $\mathfrak{q}_0$'ı verir ve @thm:intx-going-up, $\mathfrak{q}_i$'si $\mathfrak{p}_i$'nin üstünde olan $\mathfrak{q}_0 \subseteq \mathfrak{q}_1 \subseteq \dots \subseteq \mathfrak{q}_n$'yi verir. Daraltılmışları birbirinden farklı olduğundan bu asallar da birbirinden farklıdır. Demek ki $\dim B \ge n$ olur. @def:prsp-krull-dimension içinde supremum almak $\dim B = \dim A$ verir.
:::

::: lean cor:intx-dimension
:::

Örneğin $\dim \mathbb{Z}[\omega] = \dim \mathbb{Z} = 1$ olur ve sivri nokta halkası $k[x]$ üzerinde tabanı $1, y$ olan sonlu bir cebir olduğundan $\dim k[x, y]/(y^2 - x^3) = \dim k[x] = 1$ olur.

::: check chk:intx-going-up
1. $\mathbb{Z}[\sqrt{-5}]$'in $(2)$'nin üstündeki bütün asallarını bulun ve bunlar için karşılaştırılamazlığı kontrol edin.
2. Karakteristiği $2$ olmayan $k$ için $k[x, y]/(y^2 - x)$'in, $k[x]$ içindeki $(x - 1)$'in üstündeki iki asalını bulun.
3. @cor:intx-dimension neden $\mathbb{Z} \subseteq \mathbb{Q}$ için geçersizdir?
:::
