---
title: "Ağaçlar üzerinde etki eden gruplar"
source: content/G17-geometric-group-theory/06-bass-serre-theory/01-bsth-opening.md
source_hash: "3ba17bbd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{Z}$ grubu doğruyu tam adımlarla hareket ettirir. Her yörüngenin noktalarını yapıştırdığımızda bir köşesi ve bir ayrıtı olan bir çember elde ederiz. Bu yüzden ilmekleri olan çizgelere ihtiyacımız var ve ayrıtların yönlerine ihtiyacımız var.

## Yönlü ayrıtları olan çizgeler

Bu bölümde *çizge*, bağlantılı bir topolojik çizgedir (@def:svk-graph). Her $e$ ayrıtının bir *başlangıcı* $e_-$ ve bir *bitişi* $e_+$ vardır. Bu ikisi eşit olabilir ve iki köşe birkaç ayrıtla birleştirilebilir. Bir Cayley çizgesinde her $(g, s)$ ikilisi için $g$'den $gs$'ye bir ayrıt vardır. Bir yol bir ayrıttan ileriye ya da geriye doğru geçebilir. Bir yol, bir ayrıttan geçip hemen ardından aynı ayrıttan geri dönmüyorsa *indirgenmiş*tir.

Bir *ağaç*, ayrıtları birbirinden farklı olan pozitif uzunluklu hiçbir kapalı yolu bulunmayan bir çizgedir. O zaman pozitif uzunluklu hiçbir kapalı yol indirgenmiş değildir. Çünkü böyle bir yolun en kısa kapalı parçası farklı köşelerden geçer ve geri dönmez, dolayısıyla ayrıtları birbirinden farklıdır. Buna göre bir ağacın herhangi iki $v$ ve $w$ köşesi, tek bir indirgenmiş yolun uçlarıdır. Bu yol için $[v, w]$, uzunluğu için $d(v, w)$ yazarız.

::: lemma lem:bsth-local (Bir ağaca giden yerel birebir dönüşümler)
$f \colon X \to T$, bir çizgeden bir ağaca giden, köşeleri köşelere ve ayrıtları ayrıtlara gönderen ve yönleri koruyan bir dönüşüm olsun. $X$'in her köşesinde, o köşede başlayan farklı ayrıtların görüntülerinin farklı olduğunu, o köşede biten farklı ayrıtlar için de aynısının geçerli olduğunu varsayalım. O zaman $f$ birebirdir ve $X$ bir ağaçtır.
:::

::: proof
İndirgenmiş bir yolun görüntüsü indirgenmiş bir yoldur. İki $v \neq w$ köşesi için $f(v) = f(w)$ ise $v$'den $w$'ye giden indirgenmiş bir yolun görüntüsü, pozitif uzunluklu, kapalı ve indirgenmiş bir yoldur. Bu, $T$ içinde olanaksızdır. Demek ki $f$ köşeler üzerinde birebirdir. O zaman görüntüsü aynı olan iki ayrıtın başlangıcı da aynıdır, dolayısıyla bu ayrıtlar eşittir. $X$ içindeki kapalı indirgenmiş bir yolun görüntüsü kapalı ve indirgenmiştir, dolayısıyla uzunluğu $0$'dır.
:::

Bir ağacın parçalarını da büzebiliriz. $E'$, bir $T$ ağacının ayrıtlarından oluşan bir küme olsun ve $T$'den bu ayrıtlar çıkarılınca kalan her bileşeni bir noktaya büzelim. Sonuç yine bir ağaçtır. Çünkü onun kapalı indirgenmiş bir yoluna, bileşenlerin içindeki indirgenmiş yolları ekleyebiliriz. Bu, $T$ içinde kapalı indirgenmiş bir yol verir, dolayısıyla uzunluğu $0$'dır.

## Etkiler

::: definition def:bsth-action (Ağaç üzerinde etki)
Bir $G$ grubunun, bir $T$ ağacının köşeleri ve ayrıtları üzerindeki, $g$'nin $e$'nin uçlarını $ge$'nin uçlarına götürdüğü bir etkisine $G$'nin $T$ için **ağaç üzerinde etki**si (action on a tree) denir. $ge = e$ ise ve $g$, $e$'nin uçlarını değiş tokuş ediyorsa $g$ elemanı $e$'yi *ters çevirir*. Hiçbir eleman bir ayrıtı ters çevirmiyorsa etki *ters çevirmesiz*dir.
:::

$G$ ters çevirmesiz etki etsin. O zaman ayrıtların yönlerini, $G$ onları koruyacak şekilde, her yörünge için bir seçim yaparak seçebiliriz. $G \backslash T$ *bölüm çizgesi*nin köşeleri köşe yörüngeleri, ayrıtları ayrıt yörüngeleridir; başlangıç ve bitiş bunlara $T$'den geçer. Bu çizgenin ilmekleri ve çift ayrıtları olabilir. Bir köşenin ve bir ayrıtın sabitleyenleri için $G_v$ ve $G_e$ yazarız. $G_e$, hem $G_{e_-}$ hem de $G_{e_+}$ içindedir.

Ters çevirmeleri ortadan kaldırmak kolaydır. Her ayrıtın ortasına yeni bir köşe koyun. $e$'yi ters çeviren bir eleman artık bu köşeyi sabit bırakır. Böylece *altbölünmüş* ağaç üzerinde her etki ters çevirmesizdir.

::: example ex:bsth-three (Üç etki)
@fig:bsth-opening üç ağacı bölüm çizgeleriyle birlikte gösteriyor.

- **Bir doğru üzerinde $\mathbb{Z}$.** $n$ sayısı $x \in \mathbb{Z}$ köşesini $x + n$'ye taşır. Bölüm çizgesi bir ilmektir.
- **Kendi Cayley çizgesi üzerinde $F_2$.** Bir köşe yörüngesi vardır ve her harf için bir ayrıt yörüngesi vardır. Bölüm çizgesinin bir köşesi ve iki ilmeği vardır.
- **Bir doğru üzerinde $D_\infty$.** $x \mapsto -x$ ve $x \mapsto 1 - x$ yansımaları grubu üretir. İkincisi $0$'dan $1$'e giden ayrıtı ters çevirir, bu yüzden altbölüntü alırız. Bölüm çizgesi bir ayrıttır. İki köşesi $0$ ve $\frac12$'den gelir ve bunların sabitleyenlerinin mertebesi $2$'dir.
:::

İlk iki örnekte yalnızca $1$ elemanı bir köşeyi sabit bırakır. Böyle bir etkiye *serbest* denir.

## Serbest etkiler

Sıradaki lemma, bölüm çizgesinin bir maksimal ağacını (@def:svk-maximal-tree) yükseltir.

::: lemma lem:bsth-lift (Temsilcilerden oluşan bir ağaç)
$G$, bir $T$ ağacı üzerinde ters çevirmesiz etki etsin. Her yörüngenin tek bir köşesini içeren bir $T_0 \subseteq T$ alt ağacı vardır. $T_0 \to G \backslash T$ dönüşümü birebirdir ve görüntüsü bir maksimal ağaçtır.
:::

::: proof
Her yörüngenin en çok bir köşesini içeren alt ağaçları ele alalım. Bunlardan oluşan bir zincirin birleşimi yine böyle bir alt ağaçtır, dolayısıyla Zorn lemması (@thm:cho-zorn) gereğince maksimal bir tane, $T_0$, vardır. $T_0$'ın bir yörüngeyi atladığını varsayalım. $T_0$'dan bu yörüngenin bir köşesine giden bir yolda, yörüngesi atlanan bir ilk $w$ köşesi vardır. $w$'den önceki köşe, bir $x \in T_0$ için $gx$'tir. O zaman bir ayrıt $g^{-1}w$'yi $x$'e birleştirir ve onu $T_0$'a ekleyebiliriz. Bu, $T_0$'ın seçimiyle çelişir.

$e$ ve $ge$, $T_0$'ın ayrıtlarıysa başlangıçları aynı yörüngededir, dolayısıyla eşittir. Aynı şekilde bitişleri de eşittir ve böylece $ge = e$ olur. Demek ki bölüm çizgesine giden dönüşüm birebirdir. Görüntüsü, bütün köşeleri içeren bir ağaçtır.
:::

::: theorem thm:bsth-free (Serbest gruplar ve ağaçlar) {lean="none: Mathlib has no actions on trees"}
Bir $G$ grubu ancak ve ancak bir ağaç üzerinde serbest ve ters çevirmesiz etki ediyorsa serbesttir. Bu durumda $T_0$, @lem:bsth-lift içindeki gibi olsun ve $S$, $s \neq 1$ olan ve $T_0$'da başlayıp $sT_0$'da biten bir ayrıtın bulunduğu bütün $s \in G$ elemanlarının kümesi olsun. O zaman $S$, $G$'nin bir tabanıdır. Elemanları, $G \backslash T$'nin maksimal ağacın dışındaki ayrıtlarına karşılık gelir.
:::

::: proof
$G$, tabanı $S$ olan serbest bir grup olsun. $G$ ile $S$'nin Cayley çizgesindeki kapalı indirgenmiş bir yol, $G$ içinde $1$ olan indirgenmiş bir kelime okur. @thm:pres-reduced-unique gereğince bu kelime boştur. Demek ki Cayley çizgesi bir ağaçtır ve $G$ onun üzerinde serbest etki eder ve ayrıtların yönlerini korur.

Şimdi $G$, $T$ üzerinde serbest ve ters çevirmesiz etki etsin; yönler de $G$'nin koruduğu yönler olsun. $gT_0$ alt ağaçları bütün köşeleri içerir. Bunlar ayrıktır: $x, y \in T_0$ olmak üzere $gx = hy$ ise $x$ ve $y$ aynı yörüngededir. Buna göre $x = y$ olur ve $g^{-1}h$, $x$'i sabit bırakır, dolayısıyla $g = h$ olur. Her $gT_0$'ı bir noktaya büzelim. Sonuç bir $T'$ ağacıdır ve köşeleri $G$'nin elemanlarına karşılık gelir.

$e$, $T'$ ağacının $1$'de başlayan bir ayrıtı olsun. Bu ayrıt bir $s \neq 1$ elemanında biter ve $s \in S$ olur. Farklı $e$ ayrıtları farklı $s$ verir, çünkü uçları aynı olan iki ayrıt $T'$ içinde bir devre oluştururdu. Her $g \in G$ için $g$'de başlayan ayrıtlar, $s \in S$ olmak üzere $gs$ elemanlarına gider. Demek ki $T'$, $G$ ile $S$'nin Cayley çizgesidir. Bağlantılıdır, dolayısıyla $S$, $G$'yi üretir. $1$'den $s$'ye giden bir ayrıt ile $1$'den $s^{-1}$'e giden bir ayrıt birlikte var olamaz. Çünkü $s$, ikincisini $s$'den $1$'e giden bir ayrıta taşırdı ve uçları $1$ ve $s$ olan iki ayrıt bulunurdu. Demek ki $S$ ve $S^{-1}$ ayrıktır ve $S$'nin harfleriyle yazılan boş olmayan indirgenmiş bir kelime, $T'$ içinde indirgenmiş bir yoldur. Bu yol kapalı değildir, dolayısıyla kelime $G$ içinde $1$ değildir. Demek ki $S$ bir tabandır. $T_0$'ın ötelemelerinin dışındaki her ayrıt yörüngesinin, $T_0$'da başlayan bir ayrıtı vardır ve bu, son iddiayı verir.
:::

Bölüm çizgesi sonluysa ve $V$ köşesi ile $E$ ayrıtı varsa rank şudur:
$$ E - (V - 1) = E - V + 1 . $$ {#eq:bsth-rank}

::: corollary cor:bsth-nielsen-schreier (Serbest grupların alt grupları) {lean="none: this is a second proof of a theorem of A3"}
Serbest bir grubun her alt grubu serbesttir.
:::

::: proof
Serbest bir grup bir ağaç üzerinde serbest ve ters çevirmesiz etki eder ve her alt grup da aynısını yapar.
:::

Bu, @thm:pres-nielsen-schreier ile verilen teoremdir ve @cor:covr-nielsen-schreier onu örtü uzaylarıyla ispatlar. Bölümün geri kalanında sabitleyenler aşikâr değildir.

::: check chk:bsth-opening
1. $\mathbb{Z}/2$, bir ayrıtı olan bir ağaç üzerinde iki köşeyi değiş tokuş ederek etki etsin. Altbölüntü neyi değiştirir?
2. $F_2$ kendi Cayley çizgesi üzerinde etki eder. $H$, çift sayıda harfi olan kelimelerin alt grubu olsun. $H \backslash T$'nin kaç köşesi ve kaç ayrıtı vardır ve $H$'nin rankı kaçtır?
3. $\mathbb{Z}/3$ grubu bir ağaç üzerinde serbest etki edebilir mi?
:::
