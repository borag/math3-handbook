---
title: İlk kullanımlar
source: content/N3-real-analysis/09-baire/03-baire-first-uses.md
source_hash: "523151e1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım Baire kategori teoreminden üç sonuç çıkarır. Yalıtılmış noktası olmayan tam bir uzay sayılamazdır. Rasyonel sayılar bir $G_\delta$ kümesi değildir. Ayrıca $\mathbb{R}$ üzerinde, her rasyonel noktada sürekli ve her irrasyonel noktada süreksiz olan hiçbir fonksiyon yoktur; oysa N1'deki Thomae fonksiyonu her irrasyonel noktada sürekli ve her rasyonel noktada süreksizdir.

## Yalıtılmış noktası olmayan tam uzaylar

::: proposition prop:baire-perfect-uncountable (Yalıtılmış noktası olmayan tam uzaylar)
$X$, hiçbir noktası yalıtılmış olmayan boş olmayan bir tam metrik uzay olsun. O zaman $X$ sayılamazdır.
:::

::: proof
$X$'in sayılabilir olduğunu varsayalım: $X = \{ a_1, a_2, a_3, \dots \}$ olsun ($X$ sonluysa liste sonludur). $a_n$ yalıtılmış olmadığı için her $\{a_n\}$ kümesi hiçbir yerde yoğun olmayan bir kümedir (@ex:baire-nowhere-dense, 6. madde). Böylece $X$, hiçbir yerde yoğun olmayan kümelerin sayılabilir bir birleşimidir, yani kendi içinde birinci kategoridendir. Bu, @cor:baire-category sonucunun 2. maddesiyle çelişir.
:::

::: lean prop:baire-perfect-uncountable
:::

Bu, @sec:cmpl-nested kısmındaki akıl yürütmenin kategori diliyle söylenişidir. $X = \mathbb{R}$ alınırsa $\mathbb{R}$'nin sayılamaz olduğu yeniden ispatlanır. Cantor kümesi $\mathbb{R}$ içinde kapalıdır, bu yüzden tamdır, ve yalıtılmış noktası yoktur. $C$'nin her $x$ noktasının üçlü basamakları $0$ ve $2$'dir (@prop:cpt-cantor-digits) ve $n$'inci basamağı değiştirmek, $C$ içinde $x$'ten $2 \cdot 3^{-n}$ uzaklıkta bir nokta verir. Böylece önerme, $C$'nin sayılamaz olduğunu yeniden ispatlar.

İspat daha fazlasını verir. Yalıtılmış noktası olmayan tam bir uzayda sayılabilir bir küme birinci kategoridendir, bu yüzden tümleyeni rezidüeldir ve özellikle yoğundur. Aynısı uzayın boş olmayan her açık kümesinde de geçerlidir.

## Rasyonel sayılar bir G-delta kümesi değildir

::: proposition prop:baire-rationals (Rasyonel sayılar bir G-delta kümesi değildir)
$\mathbb{Q}$ kümesi, $\mathbb{R}$'nin bir $G_\delta$ kümesi değildir. Dolayısıyla irrasyonel sayılar kümesi, $\mathbb{R}$'nin bir $F_\sigma$ kümesi değildir.
:::

::: proof
Her $U_n$ kümesi $\mathbb{R}$ içinde açık olmak üzere $\mathbb{Q} = \bigcap_n U_n$ olduğunu varsayalım. Her $U_n$ kümesi $\mathbb{Q}$'yu içerir, bu yüzden yoğundur. Her $q$ rasyonel sayısı için $V_q = \mathbb{R} \setminus \{q\}$ kümesi açık ve yoğundur. Bütün $U_n$ ve bütün $V_q$ kümelerinden oluşan aile sayılabilirdir ve kesişimi şudur:
$$ \bigcap_n U_n \cap \bigcap_{q \in \mathbb{Q}} V_q = \mathbb{Q} \setminus \mathbb{Q} = \varnothing . $$
$\mathbb{R}$ tam olduğu için bu, @thm:baire-category ile çelişir. İkinci iddia tümleyenler alınarak elde edilir.
:::

::: lean prop:baire-rationals
:::

Aynı ispat, yalıtılmış noktası olmayan tam bir uzayın sayılabilir yoğun bir alt kümesinin hiçbir zaman bir $G_\delta$ kümesi olmadığını gösterir. Rasyonel sayılar birinci kategoriden bir $F_\sigma$ kümesi, irrasyonel sayılar ise rezidüel bir $G_\delta$ kümesidir. @sec:baire-meagre kısmındaki iki küme sınıfı iki tarafta farklı davranır.

## Süreklilik noktaları

$f \colon X \to Y$, metrik uzaylar arasında bir dönüşüm olsun. $f$'nin sürekli olduğu noktaların kümesinin bir $G_\delta$ kümesi olduğunu göstereceğiz. Fikir, her noktada $f$'nin o noktanın yakınında ne kadar değiştiğini ölçmektir. Bölüm 13 bu niceliğe bir ad verir ve onu integraller için kullanır. Burada yalnızca bu niceliğin $1/n$'den küçük olduğu kümeler gerekir.

::: theorem thm:baire-continuity-points (Süreklilik noktaları bir G-delta kümesi oluşturur)
$f \colon X \to Y$, metrik uzaylar arasında bir dönüşüm olsun. $n \ge 1$ için $G_n$, şu koşulu sağlayan bir $r > 0$ sayısının bulunduğu $x \in X$ noktalarının kümesi olsun:
$$ d(f(y), f(z)) < \tfrac1n \qquad \text{şu değerlerin her biri için: } y, z \in B(x, r) . $$ {#eq:baire-small-variation}
O zaman her $G_n$ açıktır ve $f$ bir $x$ noktasında ancak ve ancak $x \in \bigcap_n G_n$ ise süreklidir. Özellikle $f$'nin süreklilik noktalarının kümesi, $X$'in bir $G_\delta$ kümesidir.
:::

::: proof
$x \in G_n$ olsun, $r$ @eq:baire-small-variation eşitsizliğindeki gibi olsun ve $x' \in B(x, r)$ alalım. Üçgen eşitsizliği gereğince $B(x', r - d(x, x'))$ yuvarı $B(x, r)$ içinde kalır, bu yüzden @eq:baire-small-variation eşitsizliği $x'$ noktasında $r - d(x, x')$ yarıçapıyla sağlanır. Böylece $B(x, r) \subseteq G_n$ olur ve $G_n$ açıktır.

$f$, $x$ noktasında sürekli olsun ve $n \ge 1$ alalım. Her $y \in B(x, r)$ için $d(f(y), f(x)) < \tfrac{1}{2n}$ olacak biçimde bir $r > 0$ vardır. $y, z \in B(x, r)$ için üçgen eşitsizliği $d(f(y), f(z)) < \tfrac1n$ verir. Böylece her $n$ için $x \in G_n$ olur.

Tersine, $x \in \bigcap_n G_n$ ve $\varepsilon > 0$ olsun. $\tfrac1n < \varepsilon$ olacak biçimde bir $n$ seçelim, $r$ de @eq:baire-small-variation eşitsizliğindeki gibi olsun. $z = x$ alınırsa her $y \in B(x, r)$ için $d(f(y), f(x)) < \varepsilon$ elde ederiz. Demek ki $f$, $x$ noktasında süreklidir.
:::

::: lean thm:baire-continuity-points
:::

İspat Baire teoremini kullanmaz ve sonuç her metrik uzayda geçerlidir. Tümleyenlerle söylenişi süreksizlik noktaları hakkında bir önermedir: bu noktalar bir $F_\sigma$ kümesi, yani $X \setminus G_n$ kapalı kümelerinin birleşimini oluşturur.

::: example ex:baire-continuity-sets (Süreklilik noktalarının kümeleri)
1. Dirichlet fonksiyonu $\mathbf{1}_{\mathbb{Q}}$ hiçbir noktada sürekli değildir (@prop:cont-dirichlet). Her yuvar, değerlerin $1$ ve $0$ olduğu bir rasyonel ve bir irrasyonel nokta içerir. Bu yüzden her $n \ge 1$ için $G_n = \varnothing$ olur ve süreklilik noktalarının kümesi $\varnothing$'dir.
2. $\mathbf{1}_C$, Cantor kümesi $C$ üzerinde $1$, başka yerlerde $0$ olan fonksiyon olsun. Bu fonksiyon $\mathbb{R} \setminus C$ açık kümesinin her noktasında süreklidir, çünkü orada noktanın yakınında $0$'dır. $C$'nin bir noktasında sürekli değildir, çünkü noktanın çevresindeki her yuvar $C$'nin bir boşluğunu içerir (@fig:baire-cantor-nowhere-dense). Böylece süreksizlik noktaları $C$ kapalı kümesini oluşturur.
3. Thomae fonksiyonu $T$, en sade biçimde yazılmış bir $p/q$ rasyonel sayısında $1/q$, irrasyonel noktalarda $0$ değerini alır. Her irrasyonel noktada sürekli, her rasyonel noktada süreksizdir (@prop:cont-thomae). Böylece süreklilik noktaları, irrasyonel sayıların oluşturduğu $G_\delta$ kümesidir.
:::

@fig:baire-thomae içindeki resim, Thomae fonksiyonunun bir $x$ irrasyonel noktasında neden sürekli olduğunu gösterir. Grafiğin $[0, 1]$ üzerindeki noktalarından yalnızca sonlu tanesi $y = \tfrac18$ doğrusunun üstündedir. Bu yüzden $x$ çevresindeki bir aralık bu noktaların birinci koordinatlarının hiçbirini içermez ve o aralıkta $0 \le T < \tfrac18$ olur. $\tfrac18$ yerine her $\varepsilon$ için aynısı geçerlidir.

::: figure fig:baire-thomae {fig=n3-baire-thomae width=0.6}
Thomae fonksiyonu $[0, 1]$ üzerinde: $q \le 30$ olan en sade biçimli kesirler için $(p/q, 1/q)$ noktaları. Kesikli $y = \tfrac18$ doğrusunun üstünde yalnızca $q \le 7$ olan $19$ nokta bulunur, bu yüzden her irrasyonel noktanın yakınında fonksiyon $\tfrac18$'in altındadır.
:::

Bir fonksiyon bunun tersini yapıp her rasyonel noktada sürekli, her irrasyonel noktada süreksiz olabilir mi? Teorem ve @prop:baire-rationals bunun olamayacağını söyler.

::: corollary cor:baire-no-rational-continuity (Süreklilik noktaları kümesi rasyonel sayılar olan fonksiyon yoktur)
Herhangi bir $Y$ metrik uzayına giden ve her rasyonel noktada sürekli, her irrasyonel noktada süreksiz olan bir $f \colon \mathbb{R} \to Y$ dönüşümü yoktur.
:::

::: proof
Böyle bir dönüşüm için süreklilik noktalarının kümesi $\mathbb{Q}$ olurdu. @thm:baire-continuity-points gereğince bu küme bir $G_\delta$ kümesidir, @prop:baire-rationals gereğince ise $\mathbb{Q}$ bir $G_\delta$ kümesi değildir.
:::

::: lean cor:baire-no-rational-continuity
:::

N1 bu soruyu @exr:cont-thomae-volterra alıştırmasında sordu. Vito Volterra soruyu 1881'de, Baire teoremi henüz yokken, farklı bir ispatla yanıtladı [@oconnor2013v]. Teorem daha fazlasını verir. $f \colon \mathbb{R} \to Y$ yoğun bir $D$ kümesinin her noktasında sürekliyse, süreklilik noktalarının $\bigcap_n G_n$ kümesi yoğun bir $G_\delta$ kümesidir, dolayısıyla rezidüeldir ve sayılamazdır (@exr:baire-dense-g-delta). Yoğun bir kümede sürekli olan bir fonksiyon, büyük bir kümede süreklidir.

::: check chk:baire-first-uses
1. $\{ 0 \} \cup \{ 1/n : n \ge 1 \}$ kümesi, $\mathbb{R}$'nin uzaklığıyla, yalıtılmış noktası olmayan tam bir uzay mıdır?
2. $x < 0$ için $f(x) = 0$ ve $x \ge 0$ için $f(x) = 1$ olan fonksiyon için @thm:baire-continuity-points içindeki $G_1$ ve $G_2$ kümelerini bulun.
3. $\mathbb{Z}$ kümesi, $\mathbb{R}$'nin bir $G_\delta$ kümesi midir?
:::
