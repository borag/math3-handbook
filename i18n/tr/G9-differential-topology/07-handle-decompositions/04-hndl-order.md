---
title: Sıra ve dualite
source: content/G9-differential-topology/07-handle-decompositions/04-hndl-order.md
source_hash: "0e04a71d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir Morse fonksiyonunun bir yerel minimumun altında bir eyer noktası olabilir. Bu yüzden kulpların listesinde bir 1-kulp bir 0-kulptan önce gelebilir. Bu kısım listeyi sıraya koyar, onu tepeden okur ve gerekli olmayan $0$ ve $n$ indeksli kulpları kaldırır.

## İndekslerine göre sıralanmış kulplar

$h$'nin $W$'ye, sonra da $h'$'nin $W \cup h$'ye yapıştırıldığını varsayalım. $h'$'nin yapıştırma bölgesi $h$'ye değmiyorsa $h'$, $W$'nin kendisine yapıştırılmıştır ve sıra önemli değildir. $h$'nin üzerinden geçen bir $h'$ kulbu ise önce $h$'den uzaklaştırılmalıdır. Engel, $h$'nin kuşak küresidir.

::: theorem thm:hndl-rearrangement (Yeniden düzenleme) {lean="none: Mathlib has no gluing of manifolds along a boundary"}
$W$, $\partial W = V \sqcup V'$ olan kompakt bir $n$-manifold olsun.

1. $W \cup h$, $W$'den $V'$ üzerinde bir $\lambda$-kulp ile, $W \cup h \cup h'$ de $W \cup h$'den üst sınır üzerinde bir $\mu$-kulp ile elde edilsin ve $\mu \leq \lambda$ olsun. O zaman $h'$'nin yapıştırma dönüşümü, $W \cup h$'nin üst sınırında, görüntüsü $V' \setminus \varphi(S^{\lambda-1} \times D^{n-\lambda})$ içinde kalan bir dönüşüme izotoptur; burada $\varphi$, $h$'nin yapıştırma dönüşümüdür. Dolayısıyla $W \cup h \cup h'$, iki kulbun aynı anda yapıştırıldığı $W$'ye difeomorftur.
2. $W$'nin $V$'ye göre, indekslerin azalmadığı ve aynı indeksli bütün kulpların aynı anda yapıştırıldığı bir kulp ayrışımı vardır. Verilen bir ayrışımdan, her indeksten aynı sayıda kulbu olan böyle bir ayrışım elde ederiz.
3. Öyle bir $f \colon W \to [-\frac12, n + \frac12]$ Morse fonksiyonu vardır ki $f^{-1}(-\frac12) = V$ ve $f^{-1}(n + \frac12) = V'$ olur ve $\lambda$ indeksli her $p$ kritik noktasında $f(p) = \lambda$ olur.
:::

::: proof
*Madde 1.* $N$, $W \cup h$'nin üst sınırı olsun; bu, $n - 1$ boyutlu bir manifolddur. $N$, $h$'nin $B = 0 \times S^{n-\lambda-1}$ kuşak küresini ve $h'$'nin $S$ yapıştırma küresini içerir ve şu geçerlidir:
$$ \dim S + \dim B = (\mu - 1) + (n - \lambda - 1) = (n - 1) + (\mu - \lambda) - 1 < \dim N . $$ {#eq:hndl-dimension-count}
@fig:hndl-order üç adımı gösteriyor.

*Kuşak küresinden uzağa.* $j \colon S^{\mu-1} \to N$, yapıştırma küresinin gömmesi olsun. @cor:trnv-open-dense gereğince $j$'nin yakınında $B$'ye transversal olan dönüşümler vardır ve @eq:hndl-dimension-count gereğince böyle bir dönüşüm $B$ ile kesişmez. Bu dönüşüm $j$'ye yeterince yakınsa, gömmeler üzerinden $j$'ye izotoptur. Çünkü @thm:trnv-stability gereğince $j$'nin yakınındaki bütün dönüşümler gömmedir. $N$ üzerine bir retraksiyon, $j$ ile yeni dönüşüm arasındaki doğru parçalarından bir dönüşümler ailesi yapar ve bu dönüşümlerin hepsi $j$'nin yakınındadır. @thm:tubn-isotopy-extension gereğince izotopi $N$'ye genişler. Dolayısıyla $h'$'nin $\psi$ yapıştırma dönüşümü, $\psi_1(S^{\mu-1} \times 0) \cap B = \emptyset$ olan bir $\psi_1$ dönüşümüne izotoptur.

*İnceltme.* Küçük $r > 0$ için $\psi_1(u, ry)$ dönüşümünün görüntüsü, $B$'nin $\{ |x| \leq r \} \times S^{n-\lambda-1}$ tüpüyle kesişmez. Bu dönüşüm $\psi_1$'e izotoptur.

*Kulbun dışına itme.* $N$'nin $D^\lambda \times S^{n-\lambda-1}$ parçası üzerinde $x \, \partial/\partial x$ radyal alanı $B$'den uzağa doğru yönelir. Bu alanı, desteği bu parçanın yakınında olacak şekilde $N$ üzerinde bir alana genişletin. Bu alanın akışı altında $\{ |x| \leq r \} \times S^{n-\lambda-1}$ kümeleri büyür ve belli bir $T$ süresinden sonra bu kümenin görüntüsü $D^\lambda \times S^{n-\lambda-1}$'in bir komşuluğunu içerir. Akış bir difeomorfizmadır, bu yüzden $T$ süresinden sonra $\psi_1(\cdot, r \cdot)$'nin görüntüsü bu komşuluğun dışında kalır. Bu, $V' \setminus \varphi(S^{\lambda-1} \times D^{n-\lambda})$ içinde bir yapıştırma dönüşümüdür ve @prop:hndl-isotopy gereğince aynı manifoldu verir.

*Madde 2.* Herhangi bir ayrışım alın (@cor:hndl-existence). $\mu$ indeksli bir kulp, $\lambda > \mu$ indeksli bir kulbun hemen ardından geliyorsa, madde 1 bunların yerlerini değiştirmemize izin verir. Sonraki kulplar, bir difeomorfizmayla bileşkesi alınmış olarak, yapıştırma dönüşümlerini korur. Sonlu sayıda yer değiştirmeden sonra indeksler azalmaz. Madde 1 ve ispatı, $h$'nin yerini yapıştırma bölgeleri ayrık olan $\lambda$ indeksli birkaç $h_1, \dots, h_k$ kulbu aldığında da geçerlidir. Pertürbe edilmiş küre bütün $B_1, \dots, B_k$ kuşak kürelerinden kaçınır ve radyal alanlar onu bütün bu kulpların dışına aynı anda iter. Dolayısıyla $\mu = \lambda$ için, sayıları üzerinden tümevarımla, $\lambda$-kulpları aynı manifolda ayrık yapıştırma bölgeleriyle yapıştırabiliriz.

*Madde 3.* @prop:hndl-function önermesini, bütün $\lambda$-kulplar tek adımda olacak şekilde uygulayın. Bir yaka üzerindeki birkaç kulp için ispat aynıdır. Bu, fonksiyonu artan bir difeomorfizmayla değiştirdikten sonra $\lambda$ değerlerini verir.
:::

::: figure fig:hndl-order {fig=g9-hndl-order width=1.0}
Bir ucuyla bir $h$ şeridine yapıştırılmış bir $h'$ şeridi. (a) $h'$'nin ucu $h$'nin kenarı üzerinde, iki noktadan oluşan kuşak küresinin bir yanında durur. (b) Uç, kenar boyunca kuşak küresinden uzağa kayar. (c) Her iki şerit de diske yapıştırılmıştır ve sıra önemli değildir.
:::

Madde 3'teki gibi bir fonksiyona *kendini indeksleyen* fonksiyon denir. $V$'nin bir yakası ile indeksi en çok $\lambda$ olan bütün kulpların birleşimini $W_{(\lambda)}$ ile, $W_{(\lambda)}$'nın üst sınırını da $N_\lambda$ ile gösteririz. Buna göre $W_{(-1)}$ yakadır ve $W_{(n)} = W$ olur. $\mu = \lambda + 1$ için @eq:hndl-dimension-count içindeki boyutların toplamı tam $\dim N$ eder. O zaman iki küre genel olarak noktalarda kesişir ve bilgiyi bu noktalar taşır. @sec:hndl-complex bunları sayar.

## Baş aşağı

::: proposition prop:hndl-dual (Dual ayrışım) {lean="none: Mathlib has no Morse functions"}
$W$'nin $V$'ye göre, $\lambda$ indeksli $c_\lambda$ kulbu olan bir kulp ayrışımı, $V'$'ye göre, $n - \lambda$ indeksli $c_\lambda$ kulbu olan ve ters sırada bir ayrışım verir. $h^*$ dual kulbunun özü $h$'nin eş özüdür, $h^*$'ın yapıştırma küresi $h$'nin kuşak küresidir ve $h^*$'ın kuşak küresi $h$'nin yapıştırma küresidir.
:::

::: proof
@prop:hndl-function önermesindeki $f$ ve $\xi$'yi alın. O zaman $m + 1 - f$, gradyan benzeri alanı $-\xi$ ve alt sınırı $V'$ olan bir Morse fonksiyonudur. $f$'nin $\lambda$ indeksli bir kritik noktasının yeni fonksiyon için indeksi $n - \lambda$'dır ve bu noktanın inen ve çıkan diskleri yer değiştirir. Küçük bir $a > 0$ için $W$'nin, $m + 1 - f$'nin $a$ düzeyinin altında kalan parçası $V'$'nin bir yakasıdır (@thm:mrse-regular-interval) ve bu düzey $\partial W$ ile kesişmez. Dolayısıyla iddia, $a$ düzeyinden başlayarak kritik düzeylere birbiri ardına uygulanan @thm:hndl-morse teoremidir.
:::

## Fazlalık yuvarlar

::: proposition prop:hndl-one-zero-handle (Kaç yuvara ihtiyacımız var) {lean="none: Mathlib has no gluing of manifolds along a boundary"}
$W$, $\partial W = V \sqcup V'$ olan kompakt bir $n$-manifold ve $n \geq 1$ olsun. O zaman $W$'nin $V$'ye göre, indekse göre sıralanmış ve şu özellikleri taşıyan bir kulp ayrışımı vardır:

- 0-kulpların sayısı, $W$'nin $V$ ile kesişmeyen bileşenlerinin sayısıdır ve
- $n$-kulpların sayısı, $W$'nin $V'$ ile kesişmeyen bileşenlerinin sayısıdır.

Dolayısıyla bağlantılı kapalı bir manifoldun bir 0-kulplu ve bir $n$-kulplu bir ayrışımı vardır. $W$ bağlantılı ve $V \neq \emptyset \neq V'$ ise, 0-kulpları ve $n$-kulpları olmayan bir ayrışımı vardır.
:::

::: proof
*0-kulplar.* Sıralı bir ayrışım alın. $W_{(0)}$ kümesi $V \times [0, 1]$ ile $B_1, \dots, B_k$ yuvarlarından oluşur. $\lambda \geq 2$ için bir $\lambda$-kulbun yapıştırma bölgesi bağlantılıdır ve boş değildir. Bu yüzden bu kulplar bileşenler kümesinde hiçbir şeyi değiştirmez ve $W$'nin bileşenleri $W_{(1)}$'in bileşenlerine karşılık gelir. $W_{(1)}$'in bir bileşeninin bir $B_i$ yuvarını ve $W_{(0)}$'ın başka bir bileşenini içerdiğini varsayalım. O zaman bir $h$ 1-kulbu, bu bileşenin bir $B_i$ yuvarını $W_{(0)}$'ın başka bir bileşenine bağlar, çünkü aksi hâlde $W_{(1)}$ parçalara ayrılırdı. 1-kulplar aynı anda yapıştırılır, bu yüzden önce $h$'yi yapıştırabiliriz. @ex:hndl-ball-pair gereğince $W_{(0)} \cup h$, $V$ üzerinde özdeşlik olan bir dönüşümle, $B_i$'si çıkarılmış $W_{(0)}$'a difeomorftur: o örnekteki dış yakayı yalnızca üst sınır boyunca ekleriz. Diğer bütün kulplar, bu difeomorfizmayla bileşkesi alınmış aynı dönüşümlerle yapıştırılır. Böylece bir 0-kulp ve bir 1-kulp eksilir. Sonlu sayıda adımdan sonra $W_{(1)}$'in her bileşeni ya $V \times [0, 1]$'in parçalarını içerir ve hiç yuvar içermez ya da bir yuvar içerir ve $V \times [0, 1]$'den hiçbir şey içermez.

*$n$-kulplar.* $n \geq 2$ için ayrışımı @prop:hndl-dual ile baş aşağı çevirin. Yeni ayrışımın 0-kulpları, ilk ayrışımın $n$-kulplarıdır. Aynı işlem, dual 0-kulp ve dual 1-kulp çiftlerini, yani $n$-kulp ve $(n-1)$-kulp çiftlerini kaldırır. 0-kulpların sayısı artmaz. Ayrışımı geri çevirin.

*Boyut $1$.* $W$'nin bileşenleri aralıklar ve çemberlerdir (@prop:pou-one-manifolds). $V$'de ucu olmayan bir aralık bir 0-kulptur. Bir ucu $V$'de olan bir aralık bir yakadır. Her iki ucu da $V$'de olan bir aralık, bir 1-kulplu bir yakadır. Bir çember, bir 1-kulplu bir 0-kulptur. Sayılar iddia edilen sayılardır.
:::

@ex:hndl-ball-pair örneğindeki işlemin, yuvarın yerinde genel bir manifold bulunan hâlinin bir adı vardır. $W_1$ ve $W_2$, sınırları bağlantılı olan bağlantılı $n$-manifoldlar ise, $\partial W_1$'i $\partial W_2$'ye bağlayan bir 1-kulp $W_1 \natural W_2$ *sınır bağlantılı toplamını* verir. Yönlendirilmiş manifoldlar için 1-kulp, sonuç yönlendirilmiş olacak şekilde yapıştırılır. $\partial W_1$ ve $\partial W_2$ için @thm:tubn-disc gereğince bu toplam yerlere bağlı değildir ve $n \geq 3$ için $\partial(W_1 \natural W_2) = \partial W_1 \# \partial W_2$ olur. Örnek, $W \natural D^n \cong W$ olduğunu söyler.

::: example ex:hndl-solid ($g$ tüplü bir yuvar)
$W$, bir 0-kulba ve $1$ indeksli $g$ kulba ayrışımı olan bağlantılı kompakt bir 3-manifold olsun ve $W$ yönlendirilebilir olsun. O zaman $W$, $g$ ile belirlenir. Yapıştırma bölgeleri $S^2$ içinde $2g$ ayrık disktir. $\varphi$ ve $\varphi'$, yönlendirilmiş manifoldlar için böyle iki yapıştırma dönüşümleri kümesi olsun. @thm:tubn-disc gereğince $\varphi$'nin ilk diskini $\varphi'$'nin ilk diskine taşırız. Kapalı bir diski çıkarırsak bir yüzey bağlantılı kalır, çünkü bir difeomorfizma farkıyla bu disk bir haritadaki küçük yuvarlak bir disktir (@cor:tubn-disc-complement). Bu yüzden ilk diskin tümleyeninde, ilk diski oynatmadan ikinci diski yerine taşırız ve böyle devam ederiz. Disk teoreminin yönlendirmeler üzerine de bir koşulu vardır. @lem:hndl-side lemmasının 5. maddesi gereğince her 1-kulbun iki ayağından biri yönlendirmeyi korur, diğeri tersine çevirir. $D^2$'nin her iki ayakta birden yansıması sonucu değiştirmez. Bu yüzden hem $\varphi$ hem $\varphi'$ için her kulbun ilk ayağının yönlendirmeyi koruduğunu varsayabiliriz. O zaman koşul sağlanır. Dolayısıyla $W$, $\mathbb{R}^3$ içinde sınırı $g$ cinsli standart, düğümlenmemiş yüzey olan sınırlı bölge, yani $V_g$ *kulplu cismidir* ve $\partial V_g$ bu yüzeydir. $g = 1$ için bu, $D^2 \times S^1$ dolu simididir.
:::

::: check chk:hndl-order
1. @thm:hndl-rearrangement teoreminin 1. maddesinin ispatı $\mu = \lambda + 1$ için nerede başarısız olur?
2. $\mathbb{R}P^2$'nin üç kulplu ayrışımını baş aşağı çevirin. Ne elde edersiniz?
3. $V$'den $V'$'ye bir kobordizmin bir 0-kulbu ve bir 1-kulbu var. $W$ bağlantılıysa ve $V$ boş değilse bu kobordizm ne olabilir?
4. Kapalı bağlantılı bir 3-manifoldun, tek bir 0-kulbu ve tek bir 1-kulbu olan ve başka kulbu olmayan bir kulp ayrışımı olabilir mi?
:::
