---
title: Grafonlar ve yoğunluklar
source: content/D7-extremal-combinatorics/11-graph-limits/02-glim-graphons.md
source_hash: "6b3fbec6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Fonksiyon olarak matris

::: definition def:glim-graphon (Grafon)
Bütün $x, y$ için $W(x, y) = W(y, x)$ koşulunu sağlayan bir $W \colon [0, 1]^2 \to [0, 1]$ Borel fonksiyonuna **grafon** (graphon) denir. Hemen her yerde eşit olan iki grafon aynı grafon sayılır.
:::

$[0, 1]$ aralığının noktalarını sonsuz bir çizgenin köşeleri, $W(x, y)$ değerini de $xy$ ayrıtının olasılığı olarak düşünün. Bir grafonu bir matris gibi çizeriz: $x$ yukarıdan aşağıya, $y$ soldan sağa ilerler. Bazen $[0, 1]$ dışında değerlere ihtiyaç duyarız, örneğin iki grafonun farkı için. *Sınırlı simetrik fonksiyon*, $U(x, y) = U(y, x)$ koşulunu sağlayan sınırlı bir $U \colon [0, 1]^2 \to \mathbb{R}$ Borel fonksiyonudur.

Her çizge bir grafon verir. $G$'nin köşeleri $1, \dots, n$ olsun. $[0, 1]$ aralığını soldan sağa, uzunluğu $\frac{1}{n}$ olan $I_1, \dots, I_n$ aralıklarına bölün; burada $I_i = [\frac{i-1}{n}, \frac{i}{n})$ olur ve 1 noktası $I_n$'ye eklenir. $x \in I_i$ ve $y \in I_j$ için, $ij$ ikilisi $G$'nin bir ayrıtıysa $W_G(x, y) = 1$, değilse $W_G(x, y) = 0$ olsun. @fig:glim-graphon bir örnek gösteriyor.

::: figure fig:glim-graphon {fig=d7-glim-graphon width=1}
(a) Köşeleri $1, \dots, 5$ ve ayrıtları $12, 13, 23, 34, 45$ olan bir çizge. (b) Komşuluk matrisi. (c) $W_G$ grafonu; değerin 1 olduğu yerler siyahtır. $x$ ekseni aşağıyı, $y$ ekseni sağı gösterir.
:::

Daha genel olarak, $J_1, \dots, J_k$, $[0, 1]$ aralığının aralıklara bir bölüntüsü olsun. Her $J_i \times J_j$ bloğu üzerinde sabit bir değer alan bir fonksiyon, bu bloklara sahip bir *basamak fonksiyonu*dur. $W_G$, $n^2$ tane $I_i \times I_j$ bloğu olan ve 0 ile 1 değerlerini alan bir basamak fonksiyonudur. $I_i \times I_i$ blokları üzerinde 0'dır, çünkü $G$'nin ilmeği yoktur.

## Küçük çizgelerin yoğunlukları

@sec:szrl-quasirandom kısmından hatırlayın: $\hom(H, G)$, $H$'nin köşelerinden $G$'nin köşelerine giden ve $H$'nin her ayrıtını $G$'nin bir ayrıtına götüren dönüşümlerin sayısıdır. Bütün dönüşümlerin sayısı $v(G)^{v(H)}$'dir.

::: definition def:glim-hom-density (Homomorfizma yoğunluğu)
$H$ bir çizge, $U$ sınırlı simetrik bir fonksiyon olsun. $H$'nin $U$ içindeki **homomorfizma yoğunluğu** (homomorphism density) şudur:
$$ t(H, U) = \int_{[0, 1]^{V(H)}} \ \prod_{ab \in E(H)} U(x_a, x_b) \ \prod_{a \in V(H)} dx_a . $$ {#eq:glim-hom-density}
En az bir köşesi olan bir $G$ çizgesi için $t(H, G) = \dfrac{\hom(H, G)}{v(G)^{v(H)}}$ olur.
:::

$H$'nin her köşesi için bir değişken, her ayrıtı için bir çarpan vardır. Demek ki $t(H, G)$, $H$'den $G$'ye rastgele bir dönüşümün ayrıtları ayrıtlara götürme olasılığıdır. Bir grafon için, $H$'nin her $a$ köşesine rastgele bir $x_a$ noktası seçeriz. Sonra $H$'nin her ayrıtını $W(x_a, x_b)$ olasılığıyla var ederiz; bütün seçimler bağımsızdır. $t(H, W)$, bütün ayrıtların var olma olasılığıdır.

$H$'nin hiç ayrıtı yoksa çarpım boştur ve $t(H, U) = 1$ olur. $H$'nin yalıtılmış bir köşesi, integrandda geçmeyen bir değişken üzerinden bir integral verir, bu yüzden hiçbir şeyi değiştirmez. $H$, $H_1$ ile $H_2$'nin ayrık birleşimiyse, @thm:fub-fubini gereğince şu geçerlidir:
$$ t(H, U) = t(H_1, U) \, t(H_2, U) . $$ {#eq:glim-disjoint-union}

::: proposition prop:glim-step-density (Basamak fonksiyonlarının yoğunlukları)
$U$, blokları $J_i \times J_j$ olan bir basamak fonksiyonu olsun; burada $J_i$'nin uzunluğu $\alpha_i$, fonksiyonun değerleri $1 \le i, j \le k$ için $u_{ij}$ olsun. O zaman şu geçerlidir:
$$ t(H, U) = \sum_{\theta \colon V(H) \to \{1, \dots, k\}} \ \prod_{a \in V(H)} \alpha_{\theta(a)} \prod_{ab \in E(H)} u_{\theta(a) \theta(b)} . $$ {#eq:glim-step-density}
Özel olarak, en az bir köşesi olan her $G$ çizgesi için $t(H, W_G) = t(H, G)$ olur.
:::

::: proof
$[0, 1]^{V(H)}$ küpü, bütün $\theta$ dönüşümleri üzerinden $\prod_a J_{\theta(a)}$ kutularının birleşimidir. Böyle bir kutu üzerinde integrand $\prod_{ab} u_{\theta(a)\theta(b)}$ sabit değerini alır ve kutunun hacmi $\prod_a \alpha_{\theta(a)}$'dır. $U = W_G$ için bütün $\alpha_i$'ler $\frac{1}{n}$'dir ve değerlerin çarpımı, $\theta$ ayrıtları ayrıtlara götürüyorsa 1, götürmüyorsa 0'dır. Demek ki toplam $n^{-v(H)} \hom(H, G)$'dir.
:::

@fig:glim-density, iki ayrıtlı yol için bu toplamı gösteriyor. $2^3 = 8$ kutu vardır.

::: figure fig:glim-density {fig=d7-glim-density width=1}
Köşeleri $a, c, b$ ve ayrıtları $ac$, $cb$ olan $P$ yolunun bir basamak fonksiyonundaki yoğunluğu. (a) Blok uzunlukları $\frac{1}{3}$ ve $\frac{2}{3}$ olan $W$ fonksiyonu. (b) $a$, $c$, $b$ köşelerinin blokları için sekiz seçim. Bir sütunun genişliği kutunun hacmi, yüksekliği de $W$'nin iki değerinin çarpımıdır. Siyah alan $t(P, W) = \frac{17}{54} \approx 0.315$'tir.
:::

Şekildeki yol için daha kısa bir yöntem vardır. Bir $x$ noktasının bir $W$ grafonundaki *derecesi* şudur:
$$ d_W(x) = \int_0^1 W(x, y) \, dy . $$ {#eq:glim-degree}
Ortadaki köşenin $x$ noktasını sabit tutarsak iki ayrıt bağımsız olur, bu yüzden $t(P, W) = \int_0^1 d_W(x)^2 \, dx$ olur. Şekilde dereceler birinci aralıkta $\frac{1}{3} \cdot 1 + \frac{2}{3} \cdot \frac{1}{2} = \frac{2}{3}$, ikincisinde $\frac{1}{3} \cdot \frac{1}{2} + \frac{2}{3} \cdot \frac{1}{2} = \frac{1}{2}$'dir. Sonuç $\frac{1}{3} \cdot \frac{4}{9} + \frac{2}{3} \cdot \frac{1}{4} = \frac{17}{54}$ olur.

## Üç limit

::: example ex:glim-product (xy grafonu)
$W(x, y) = xy$ olsun. $x_a$ değişkeni, $a$'daki her ayrıt için bir çarpanda geçer, bu yüzden integral çarpanlarına ayrılır:
$$ t(H, W) = \int \prod_{a} x_a^{d(a)} \, dx = \prod_{a \in V(H)} \frac{1}{d(a) + 1} , $$ {#eq:glim-product-density}
burada $d(a)$, $a$'nın $H$ içindeki derecesidir. Ayrıt yoğunluğu $t(K_2, W) = \frac{1}{4}$'dir. 4-döngünün yoğunluğu $\left( \frac{1}{3} \right)^4 = \frac{1}{81}$'dir. Ayrıt yoğunluğu $\frac{1}{4}$ olan rastgele bir çizgede bu yoğunluk yalnızca $\left( \frac{1}{4} \right)^4 = \frac{1}{256}$'dir. Cauchy ve Schwarz eşitsizliği gereğince, bu ayrıt yoğunluğuna sahip hiçbir grafon bu sayının altına inemez ve @sec:glim-sidorenko, aynı şeyin hangi $H$ çizgeleri için doğru olduğunu sorar.
:::

::: example ex:glim-half-graph (Yarı çizge)
$x + y \ge 1$ ise $W(x, y) = 1$, aksi hâlde $W(x, y) = 0$ olsun. Bu, @fig:glim-opening içindeki (b) resmidir. Ayrıt yoğunluğu bir üçgenin alanı olan $\frac{1}{2}$'dir ve $d_W(x) = x$ olur. $K_3$ üçgeninin yoğunluğu, küpteki $(x, y, z)$ noktalarından $x + y \ge 1$, $x + z \ge 1$ ve $y + z \ge 1$ koşullarını sağlayanların kümesinin hacmidir. $x' = 1 - x$ koyun, $y'$ ve $z'$ için de aynısını yapın. O zaman bu sayılardan ikisinin toplamı olan üç toplamın hepsi en çok 1'dir. Ya üç sayının hepsi en çok $\frac{1}{2}$'dir, bu $\frac{1}{8}$ verir; ya da bunlardan yalnız biri bir $s > \frac{1}{2}$ sayısıdır ve öbür ikisi en çok $1 - s$'dir. Demek ki şu geçerlidir:
$$ t(K_3, W) = \frac{1}{8} + 3 \int_{1/2}^1 (1 - s)^2 \, ds = \frac{1}{8} + \frac{1}{8} = \frac{1}{4} . $$

$F_n$ çizgelerinin grafonları $W$'ye yakındır. $x \in I_i$ ve $y \in I_j$ olsun. $i + j \ge n + 2$ ise $x + y \ge 1$ olur ve $i \ne j$ için her iki fonksiyon da 1'dir. $i + j \le n$ ise sıfır ölçülü bir kümenin dışında her ikisi de 0'dır. Fonksiyonlar en çok, $i + j = n + 1$ olan $n$ bloğun her birinin yarısında ve $i = j$ ile $i + j \ge n + 2$ koşullarını sağlayan en çok $\frac{n}{2}$ blokta farklıdır. Demek ki $\lVert W_{F_n} - W \rVert_1 \le \frac{1}{2n} + \frac{1}{2n} = \frac{1}{n}$ olur.

@sec:szrl-bounds kısmındaki $H_n$ yarı çizgesinin köşeleri $a_1, \dots, a_n, b_1, \dots, b_n$'dir ve $i \le j$ için $a_i$, $b_j$'ye komşudur. $a_n, \dots, a_1, b_1, \dots, b_n$ sırasında matrisinin iki beyaz bloğu vardır ve öbür iki blok, köşegendeki beyaz hücreleri olmadan $F_n$'ye benzer. Limitinin ayrıt yoğunluğu $\frac{1}{4}$'dir ve limitinde üçgen yoktur. Her $i$ için $a_{n+1-i}$ ile $b_i$'yi özdeşleştirir ve ilmekleri silersek $F_n$'yi elde ederiz. Adındaki katlama budur.
:::

::: example ex:glim-growing (Büyüyen çizge)
Büyüyen çizgenin $i < j$ köşeleri arasında bir ayrıt bulunma olasılığı $\frac{i}{j}$'dir. $\frac{i}{n}$ değeri $x$'e, $\frac{j}{n}$ değeri de $y$'ye yakınsa bu olasılık $\frac{x}{y}$'ye yakındır. Bu yüzden şu limiti bekleriz:
$$ W(x, y) = \frac{\min(x, y)}{\max(x, y)} , $$ {#eq:glim-growing}
burada $W(0, 0) = 0$'dır. @exr:glim-growing bunu bir sonraki kısmın uzaklığı için ispatlar. İşte $W$'nin iki yoğunluğu ve derece fonksiyonu. Ayrıt için simetriyi kullanır ve $x < y$ alırız:
$$ t(K_2, W) = 2 \int_0^1 \int_0^y \frac{x}{y} \, dx \, dy = 2 \int_0^1 \frac{y}{2} \, dy = \frac{1}{2} . $$
Üçgen için üç noktanın 6 sıralaması vardır ve $x < y < z$ için çarpım $\frac{x}{y} \cdot \frac{x}{z} \cdot \frac{y}{z} = \frac{x^2}{z^2}$'dir. Demek ki şu geçerlidir:
$$ t(K_3, W) = 6 \int_0^1 \frac{1}{z^2} \int_0^z \int_0^y x^2 \, dx \, dy \, dz = 6 \int_0^1 \frac{1}{z^2} \cdot \frac{z^4}{12} \, dz = \frac{1}{6} . $$
Derece $d_W(x) = \int_0^x \frac{y}{x} \, dy + \int_x^1 \frac{x}{y} \, dy = \frac{x}{2} + x \log \frac{1}{x}$'tir. Son köşelerin derecesi $\frac{1}{2}$'dir ve en büyük derece, $x = e^{-1/2}$ noktasında alınan $e^{-1/2} \approx 0.607$ değeridir.
:::

Çizgeler bir grafona yaklaşırken yoğunlukların yakınsadığını kabul edersek, bu örnekler @eq:glim-three-triangles içindeki sayıları verir. Bir sonraki kısım bunu ispatlar.

::: pitfall pit:glim-homs-and-copies (Dönüşümler kopya değildir)
$t(H, G)$ dönüşümleri sayar ve $H$'nin farklı köşeleri $G$'nin aynı köşesine gidebilir. Birebir olmayan dönüşümlerin sayısı en çok $\binom{v(H)}{2} n^{v(H) - 1}$'dir. Bu yüzden $n \to \infty$ olan bir çizge dizisi için fark limitte kaybolur. Sabit bir çizge için ise önemlidir. $K_2$ hiçbir 4-döngü içermediği hâlde, 4-döngünün $K_2$ içindeki yoğunluğu $\frac{2}{16} = \frac{1}{8}$'dir.
:::

::: check chk:glim-graphons
1. @fig:glim-graphon içindeki $G$ çizgesi için $t(K_3, G)$ ve $t(P, G)$ değerlerini bulun; burada $P$ iki ayrıtlı yoldur.
2. $W(x, y) = xy$ olsun. Hangi çizgenin $W$ içindeki yoğunluğu daha büyüktür: 4-döngünün mü, dört ayrıtlı yıldızın mı?
3. $G$'nin her köşesinin yerine birbirine komşu olmayan $m$ köşe, her ayrıtının yerine de iki grup arasındaki $m^2$ ayrıtın hepsini koyun. Bütün yoğunlukların aynı kaldığını gösterin.
:::
