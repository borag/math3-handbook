---
title: Düzlem bölüntüleri ve eşkenar dörtgen döşemeleri
source: content/D2-combinatorics/02-lgv/04-lgv-plane-partitions.md
source_hash: "4fc1c4a8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

D1'deki bir bölüntü, zayıf biçimde azalan bir sayı dizisidir. Bir düzlem bölüntüsü ise zayıf biçimde azalan bir dizilimdir. Bu kısım, bir kutuya sığan düzlem bölüntülerini sayar. Bunların üç görünümü vardır: küp yığınları, bir altıgenin eşkenar dörtgenlerle döşemeleri ve kesişmeyen kafes yolu aileleri. Yollar sayımı bir determinanta çevirir.

## Kutudaki düzlem bölüntüleri

::: definition def:lgv-plane-partition (Düzlem bölüntüsü)
$a, b, c \ge 1$ olsun. $a \times b \times c$ kutusundaki bir **düzlem bölüntüsü** (plane partition), her satır boyunca ve her sütunda aşağı doğru zayıf biçimde azalan, yani $\pi_{ij} \ge \pi_{i,j+1}$ ve $\pi_{ij} \ge \pi_{i+1,j}$ koşullarını sağlayan, $0 \le \pi_{ij} \le c$ olan tam sayılardan oluşan $a \times b$ boyutlu bir $\pi = (\pi_{ij})$ dizilimidir. Bunların sayısını $\operatorname{PP}(a, b, c)$ ile yazarız.
:::

::: lean def:lgv-plane-partition
:::

Sıfırları atarsak $\pi$'nin her satırı, @def:integer-partition içindeki gibi, en çok $b$ parçalı ve her parçası en çok $c$ olan bir bölüntüdür. Bu yüzden $a = 1$ için sayı, bu tür bölüntülerin sayısıdır: $\operatorname{PP}(1, b, c) = \binom{b + c}{b}$ (@exr:lgv-one-row). $2 \times 3 \times 2$ kutusundaki bir düzlem bölüntüsü şu dizilimdir:
$$ \pi = \begin{pmatrix} 2 & 2 & 1 \\ 2 & 1 & 0 \end{pmatrix} $$
Kutunun tabanındaki her $(i, j)$ karesinin üzerine, @fig:lgv-cubes içindeki gibi, $\pi_{ij}$ birim küp koyun. Koşullar, küplerin arka köşeye doğru itildiğini söyler: yığın, her küpün arkasındaki, solundaki ve altındaki küpleri de içerir.

::: figure fig:lgv-cubes {fig=d2-lgv-cubes width=0.8}
$\pi$ düzlem bölüntüsü, $2 \times 3 \times 2$ kutusunun köşesinde sekiz küplük bir yığın olarak. $\pi$'nin satırları tabanın bir ekseni boyunca, sütunları öbür ekseni boyunca uzanır ve $\pi_{ij}$, $(i, j)$ karesindeki yığının yüksekliğidir. Üç yöndeki yüzler farklı renktedir.
:::

Bu resim, dizilimin gizlediği bir simetriyi gösterir. Kutudaki bir küp kümesi, ancak ve ancak her küple birlikte koordinatları ondan küçük ya da ona eşit olan bütün küpleri de içeriyorsa bu türden bir yığındır. Bu koşul üç ekseni aynı biçimde ele alır, bu yüzden $a$, $b$ ve $c$'nin yerlerini değiştirdiğimizde $\operatorname{PP}(a, b, c)$ değişmez.

## Eşkenar dörtgen döşemeleri

Yığını, uzaktan $(1, 1, 1)$ yönünde bakan gözün gördüğü gibi düzlemde çizin. $e_1$, $e_2$ ve $e_3$, düzlemde birbirleriyle $120°$ açı yapan üç birim vektör olsun ve $e_3$ yukarıyı göstersin. Uzaydaki $(x, y, z)$ noktasını $x e_1 + y e_2 + z e_3$ noktasına gönderin. Kutu, açıları $120°$ ve kenarları $a$, $b$, $c$, $a$, $b$, $c$ olan bir $H(a, b, c)$ altıgenine gider. Uzayda eksenlerden ikisine paralel olan her birim kare, kenarları 1 ve açıları $60°$ ile $120°$ olan bir dörtgene gider. Böyle bir dörtgene [eşkenar dörtgen]{.idx} denir.

::: definition def:lgv-lozenge-tiling (Eşkenar dörtgen döşemesi)
Düzlemde $u, v \in \mathbb{Z}$ olmak üzere $u e_1 + v e_2$ noktalarından geçen ve $e_1$, $e_2$, $e_3$'e paralel olan doğrular düzlemi birim üçgenlere böler. Bir eşkenar dörtgen, ortak bir kenarı olan iki birim üçgenin birleşimidir. Bir bölgenin **eşkenar dörtgen döşemesi** (lozenge tiling), bölgeyi örten ve ortak iç noktası olmayan eşkenar dörtgenlerden oluşan bir kümedir.
:::

::: lean def:lgv-lozenge-tiling
:::

Bir eşkenar dörtgenin iki kenarı üç vektörden ikisine paraleldir, dolayısıyla üç tür eşkenar dörtgen vardır. $e_1 + e_2 + e_3 = 0$ olduğuna dikkat edin. Bu yüzden bir eşkenar dörtgenin kısa köşegeni üçüncü vektöre paraleldir ve her birim üçgenin üç yönün her birinde birer kenarı vardır. $(1, 1, 1)$ yönünden bakan göz, her yığının üstünü ve $+x$ ile $+y$ boyunca bakan yüzleri görür. Küp olmayan yerlerde tabanı ve iki arka duvarı görür. Bu yüzler, @fig:lgv-lozenges içindeki gibi $H(a, b, c)$'nin bir eşkenar dörtgen döşemesini oluşturur. $ab$ üst yüz, $+x$ boyunca bakan $bc$ yüz ve $+y$ boyunca bakan $ca$ yüz vardır.

::: figure fig:lgv-lozenges {fig=d2-lgv-lozenges width=0.62}
$\pi$ düzlem bölüntüsü, $H(2, 3, 2)$ altıgeninin bir eşkenar dörtgen döşemesi olarak. Her türün eşkenar dörtgenleri ayrı renktedir. Yığınların üstleri ve taban aynı renkteki eşkenar dörtgenleri verir.
:::

## Yol aileleri

Yollar, yan yana duran iki kafes yolu hakkında bir lemmadan gelir. Bir kafes yolu için E adımlarının yükseklikleri, bu adımların sırayla $y$-koordinatlarıdır.

::: lemma lem:lgv-side-by-side (Yan yana yollar) {lean="none: needs planar lattice-path geometry"}
$L$, E adımları $h_1 \le \dots \le h_r$ yüksekliklerinde olan ve $(x_0, y_0)$ noktasından başlayan bir kafes yolu olsun. $L'$ ise $y'_0 \le y_0$ olmak üzere $(x_0 + 1, y'_0)$ noktasından başlayan, E adımları $r' \ge r$ olmak üzere $h'_1 \le \dots \le h'_{r'}$ yüksekliklerinde olan bir kafes yolu olsun. O zaman $L$ ile $L'$ ancak ve ancak $t = 1, \dots, r$ için $h'_t < h_t$ ise kesişmez. Bu durumda, iki yolun da eriştiği her yükseklikte $L'$'nin bütün noktaları $L$'nin bütün noktalarının sağındadır.
:::

::: proof
$L$'nin eriştiği bir $h$ yüksekliğindeki noktaları, $x_0 + \lvert \{ t : h_t < h \} \rvert \le x \le x_0 + \lvert \{ t : h_t \le h \} \rvert$ olan $(x, h)$ noktalarıdır. $L'$ için de aynısı, $x_0 + 1$ ve $h'_t$ değerleriyle geçerlidir.

Bütün $t \le r$ için $h'_t < h_t$ olduğunu varsayın. $h_t \le h$ olan her $t$ için $h'_t < h$ olur. Bu yüzden $L'$'nin $h$ yüksekliğindeki en küçük $x$ değeri en az $x_0 + 1 + \lvert \{ t : h_t \le h \} \rvert$ olur ve bu, $L$'nin en büyük $x$ değerinden bir fazladır. Demek ki $L'$'nin noktaları sağdadır ve yollar kesişmez.

Şimdi bunun yerine bir $t \le r$ için $h'_t \ge h_t$ olduğunu varsayın ve böyle en küçük $t$'yi alın. $h = h_t$ olsun. $y'_0 \le y_0 \le h \le h'_t$ olduğundan iki yol da $h$ yüksekliğine erişir. $s < t$ için $h'_s < h_s \le h$ olur ve $s \ge t$ için $h'_s \ge h'_t \ge h$ olur. Bu yüzden $L'$'nin $h$ yüksekliğindeki en küçük $x$ değeri $x_0 + 1 + (t - 1) = x_0 + t$'dir. $L$'nin $h_1, \dots, h_t$ yüksekliklerindeki E adımlarının hepsi en çok $h$ yüksekliğindedir, bu yüzden $L$'nin orada en büyük $x$ değeri en az $x_0 + t$'dir ve en küçük $x$ değeri en çok $x_0 + t - 1$'dir. Böylece $(x_0 + t, h)$ noktası iki yolun da üzerindedir.
:::

::: proposition prop:lgv-plane-partition-tiling (Bir düzlem bölüntüsünün üç resmi) {lean="none: three bijections, long"}
$i = 1, \dots, a$ için $A_i = (i, -i)$ ve $B_i = (i + b, c - i)$ olsun. $a \times b \times c$ kutusundaki düzlem bölüntüleri, $H(a, b, c)$'nin eşkenar dörtgen döşemeleri ve $i = 1, \dots, a$ için $A_i$'den $B_i$'ye giden ve kesişmeyen $L_i$ kafes yollarının listeleri arasında eşlemeler vardır.
:::

::: proof
*Düzlem bölüntüleri ve yollar.* $\pi$'nin $i$. satırını, E adımları $\pi_{ib} - i \le \pi_{i,b-1} - i \le \dots \le \pi_{i1} - i$ yüksekliklerinde olan ve $A_i$'den başlayan $L_i$ yoluna gönderin. Bu yükseklikler $-i$ ile $c - i$ arasındadır, dolayısıyla $L_i$'nin $b$ tane E adımı ve $c$ tane N adımı vardır ve $B_i$'de biter. Elemanları $\{0, \dots, c\}$ içinde olan, zayıf biçimde azalan satırlardan oluşan her liste, $A_i$'lerden $B_i$'lere giden bir yol listesi verir ve tersi de doğrudur. @lem:lgv-side-by-side lemmasını $L = L_i$ ve $A_i + (1, -1)$'den başlayan $L' = L_{i+1}$'e uygulayın. $h'_t < h_t$ koşulu $\pi_{i+1,j} - i - 1 < \pi_{ij} - i$, yani $\pi_{i+1,j} \le \pi_{ij}$ olarak okunur. Demek ki $L_i$ ile $L_{i+1}$, ancak ve ancak $i$. ve $(i + 1)$. satırlar sütunlardaki koşulu sağlıyorsa kesişmez. $L_i$ yolu $-i$ ile $c - i$ arasındaki yüksekliklere erişir, bu yüzden $L_i$ ve $L_j$ ($i < j$) yollarının eriştiği bir yüksekliğe aralarındaki bütün yollar da erişir. Bütün komşu $L_i$, $L_{i+1}$ yolları kesişmiyorsa, böyle her yükseklikte yollar soldan sağa $L_i, L_{i+1}, \dots, L_j$ sırasıyla dizilir, dolayısıyla hiçbir iki yol kesişmez.

*Döşemeler ve yollar.* Bir kenarı $e_1$'e paralel olan eşkenar dörtgene birinci ya da ikinci türden eşkenar dörtgen deyin: kenarları $e_1, e_2$'ye ya da $e_1, e_3$'e paraleldir. Bunun $e_1$'e paralel iki kenarı vardır, biri üstte, biri altta. $H(a, b, c)$ içinde $e_1$'e paralel bir ayrıt alın. Altındaki birim üçgenin $e_1$'e paralel başka kenarı yoktur. Bu yüzden bir döşemede, ya ayrıtın karşı tarafına uzanan üçüncü türden bir eşkenar dörtgenin içinde yer alır, ya da ayrıt üst kenarı olacak biçimde birinci ya da ikinci türden bir eşkenar dörtgenin içinde yer alır. Aynısı ayrıtın üstündeki üçgen için de geçerlidir. Böylece ayrıt ya üçüncü türden bir eşkenar dörtgenin kısa köşegenidir, ya da ilk iki türden bir eşkenar dörtgenin alt kenarı ve bir başkasının üst kenarıdır. Altıgenin $a$ uzunluğundaki iki kenarı üzerindeki bir ayrıtın içeride yalnızca bir üçgeni vardır, bu yüzden her zaman ikinci durumdadır.

Böylece $a$ uzunluğundaki üst kenar üzerindeki her ayrıttan aşağı doğru, ilk iki türden eşkenar dörtgenlerden oluşan bir zincir iner. Zincirin her eşkenar dörtgeni üst kenarından alt kenarına götürür ve zincir, $a$ uzunluğundaki alt kenarda biter. Birinci türden bir eşkenar dörtgeni geçmek ayrıtı $e_2$ kadar, ikinci türden birini geçmek $-e_3$ kadar kaydırır. Bir ayrıtın sol ucunu, sabit bir $p_0$ noktası için $u$ ve $v$ tam sayılarıyla $p_0 + u e_2 - v e_3$ biçiminde yazın. O zaman zincir, $(u, v)$ koordinatlarında bir kafes yoludur: birinci tür için E, ikinci tür için N. $p_0$ uygun seçilirse üst kenarın ayrıtları alt ucundan sayılarak $A_1, \dots, A_a$ noktalarında, alt kenarın ayrıtları $B_1, \dots, B_a$ noktalarında durur. İki zincirin ortak ayrıtı yoktur, bu yüzden yollar kesişmez.

Tersine, kesişmeyen $L_1, \dots, L_a$ yollarını alın ve ilk iki türden eşkenar dörtgenleri bu yollar boyunca yerleştirin. Bu eşkenar dörtgenlerden ikisi üst üste binemez, çünkü ortak bir üçgen, $e_1$'e paralel kenarını iki zincirin üzerine birden koyardı. $H(a, b, c)$'nin diğer her birim üçgeninin $e_1$'e paralel kenarı yolların dışındadır, dolayısıyla bu kenar sınırda değildir. Bu yüzden üçgen, bu kenarın karşısındaki komşusuyla üçüncü türden bir eşkenar dörtgen oluşturur ve döşemeyi tamamlamanın tek yolu budur. Demek ki döşemeler ve yol aileleri birbirini belirler.
:::

@fig:lgv-lozenge-paths içindeki resim, @fig:lgv-lozenges içindeki döşemenin iki zincirini gösterir. $k$ zinciri, kutunun $k - 1 \le x \le k$ diliminde ilerler. $\pi$'nin $k$. satırının profilini izler: satırın her elemanı için bir üst yüz, aşağı inen her adım için bir yan yüz.

::: figure fig:lgv-lozenge-paths {fig=d2-lgv-lozenge-paths width=0.62}
@fig:lgv-lozenges içindeki döşeme, renklendirilmiş iki eşkenar dörtgen zinciriyle. Her zincir sağ üst kenarın bir ayrıtından başlar, üç üst yüzü ve iki yan yüzü geçer ve sol alt kenarda biter.
:::

## MacMahon formülü

::: theorem thm:lgv-macmahon-box (MacMahon'un kutu formülü) {lean="none: rests on LGV and a determinant evaluation"}
$a, b, c \ge 1$ için
$$ \operatorname{PP}(a, b, c) = \det \left( \binom{b + c}{b - i + j} \right)_{i,j=1}^{a} = \prod_{i=1}^{a} \prod_{j=1}^{b} \prod_{k=1}^{c} \frac{i + j + k - 1}{i + j + k - 2} . $$ {#eq:lgv-macmahon}
:::

::: proof
$A_1, \dots, A_a$ noktaları güneydoğu sırasındadır, $B_1, \dots, B_a$ noktaları da öyle. $A_i$'den $B_j$'ye giden bir yolun $b - i + j$ tane E adımı ve $c + i - j$ tane N adımı vardır, bu yüzden @eq:lgv-lattice-count gereğince yol matrisi, @eq:lgv-macmahon içindeki matristir. @prop:lgv-plane-partition-tiling, @lem:lgv-crossing ve @thm:lgv-noncrossing-count gereğince determinant düzlem bölüntülerini sayar.

Çarpımı $a = 1$ için ispatlarız ve $a = 2$ durumunu @exr:lgv-macmahon-two alıştırmasına bırakırız. $a = 1$ için $k$ üzerindeki çarpım teleskopik olarak sadeleşir: $\prod_{k=1}^{c} \frac{j + k}{j + k - 1} = \frac{j + c}{j}$. Sonra $\prod_{j=1}^{b} \frac{j + c}{j} = \binom{b + c}{b}$ olur ve bu, $1 \times 1$ matrisin determinantıdır.

$a$, $b$ ve $c$'nin yerlerini değiştirdiğimizde çarpım değişmez, $\operatorname{PP}(a, b, c)$ de değişmez. Bu yüzden $a = 1$ ve $a = 2$ durumları $c = 1$ ve $c = 2$ durumlarını da verir.
:::

Bütün $a$ değerleri için çarpım, daha uzun olan bir determinant hesabı gerektirir ve onu burada vermiyoruz; bkz. [@stanley1999, Bölüm 7]. `TestBox` testi, @eq:lgv-macmahon içindeki üç sayıyı bütün $a, b, c \le 5$ için birbiriyle karşılaştırır. Oradaki düzlem bölüntüsü sayımı olası satırlar üzerinde dolaşır ve çarpım rasyonel sayılarla kesin olarak hesaplanır:

```go file=examples/D2/lgv/box.go region=macmahon
p := big.NewRat(1, 1)
for i := 1; i <= a; i++ {
    for j := 1; j <= b; j++ {
        for k := 1; k <= c; k++ {
            p.Mul(p, big.NewRat(int64(i+j+k-1), int64(i+j+k-2)))
        }
    }
}
```

::: corollary cor:lgv-tilings-of-hexagon (Bir altıgenin döşemeleri) {lean="none: rests on MacMahon"}
$H(a, b, c)$'nin eşkenar dörtgen döşemelerinin sayısı @eq:lgv-macmahon içindeki çarpımdır. Özellikle $H(1, 1, 1)$'in 2, $H(2, 2, 2)$'nin 20 ve $H(3, 3, 3)$'ün 980 döşemesi vardır.
:::

::: proof
İlk iddia, @prop:lgv-plane-partition-tiling ile @thm:lgv-macmahon-box birlikte alındığında elde edilir. $a = b = c = n$ için çarpım $\prod_{i,j,k=1}^{n} \frac{i + j + k - 1}{i + j + k - 2}$'dir ve $n = 1, 2, 3$ için 2, 20 ve 980 verir.
:::

$H(1, 1, 1)$'in iki döşemesi, altıgenin bir küp olarak ve boş bir köşe olarak görülmesidir. Determinant da sayıları birkaç satırda verir: $a = b = c = 2$ için $\binom{4}{2}^2 - \binom{4}{1}\binom{4}{3} = 36 - 16 = 20$ olur.

::: check chk:lgv-plane-partitions
1. $2 \times 2 \times 1$ kutusundaki altı düzlem bölüntüsünü listeleyin ve $\operatorname{PP}(2, 2, 1) = \det \begin{pmatrix} 3 & 1 \\ 3 & 3 \end{pmatrix}$ eşitliğini kontrol edin.
2. @fig:lgv-cubes içindeki $\pi$ düzlem bölüntüsünün, $A_1 = (1, -1)$ ve $A_2 = (2, -2)$ noktalarından başlayan iki yolunu bulun.
:::
