---
title: Üstel üreteç fonksiyonlar
source: content/D1-discrete-mathematics/07-generating-functions/06-exponential-gf.md
source_hash: "bdc2a722"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sıradan üreteç fonksiyonların çarpımı, büyüklükleri toplanan nesne çiftlerini sayar. Bölüm 1-5'te gördüğümüz nesnelerin çoğu, $[n]$ gibi bir etiket kümesi üzerinde yaşar: permütasyonlar, düzensiz sıralamalar, fonksiyonlar ve örten fonksiyonlar. Böyle bir nesneyi iki daha küçük nesneden kurmak için etiketleri iki kümeye ayırır ve her kümeye bir nesne koyarız. Ayırma yollarının sayısı sayıma bir binom katsayısı ekler ve ikinci bir tür üreteç fonksiyon bu katsayıyı kendi içine alır.

::: definition def:exponential-generating-function (Üstel üreteç fonksiyon)
$(a_n)_{n \ge 0}$ dizisinin **üstel üreteç fonksiyon**u (exponential generating function) şu formal kuvvet serisidir:
$$ \hat{A}(x) = \sum_{n \ge 0} a_n \frac{x^n}{n!} = a_0 + a_1 x + a_2 \frac{x^2}{2} + a_3 \frac{x^3}{6} + \dots . $$
:::

::: lean def:exponential-generating-function
:::

Yani $a_n$, $x^n$ katsayısının $n!$ katıdır. İlk birkaç örnek: $1, 1, 1, \dots$ dizisinin üstel üreteç fonksiyonu şudur:
$$ E(x) = \sum_{n \ge 0} \frac{x^n}{n!} = 1 + x + \frac{x^2}{2} + \frac{x^3}{6} + \dots , $$
$[n]$ kümesinin permütasyon sayıları olan $n!$ dizisinin üstel üreteç fonksiyonu ise $\sum_{n \ge 0} n! \frac{x^n}{n!} = \frac{1}{1 - x}$ olur. N1'de $E(x)$ serisi $e^x$ üstel fonksiyonudur. Burada ise adı olan bir formal seridir.

## Çarpım

::: proposition prop:gf-binomial-convolution (Üstel üreteç fonksiyonların çarpımı)
$\hat{A}(x)$ ve $\hat{B}(x)$, sırasıyla $(a_n)$ ve $(b_n)$ dizilerinin üstel üreteç fonksiyonları olsun. O zaman $\hat{A}(x) \hat{B}(x)$, şu dizinin üstel üreteç fonksiyonudur:
$$ c_n = \sum_{k=0}^{n} \binom{n}{k} a_k b_{n-k} . $$ {#eq:gf-binomial-convolution}
:::

::: proof
@eq:gf-convolution gereğince $\hat{A}(x) \hat{B}(x)$ çarpımında $x^n$ katsayısı şudur:
$$ \sum_{k=0}^{n} \frac{a_k}{k!} \cdot \frac{b_{n-k}}{(n-k)!} = \frac{1}{n!} \sum_{k=0}^{n} \frac{n!}{k! \, (n-k)!} a_k b_{n-k} = \frac{c_n}{n!} . $$
:::

::: lean prop:gf-binomial-convolution
:::

Sayma anlamı, çarpma ilkesinin etiketli biçimidir. $a_k$, $k$ etiketli her küme üzerindeki $\mathcal{A}$ türünden yapıların sayısı, $b_k$ de $\mathcal{B}$ türünden yapıların sayısı olsun. $[n]$ kümesinde, $\mathcal{A}$ parçası için etiketlerin $S$ kümesini seçin. $S$ üzerine bir $\mathcal{A}$ yapısı, $[n] \setminus S$ üzerine bir $\mathcal{B}$ yapısı koyun. $\lvert S \rvert = k$ ise $S$ için $\binom{n}{k}$ seçim, $S$ üzerinde $a_k$ seçim, geri kalanda $b_{n-k}$ seçim vardır. Böylece $[n]$ üzerinde bu tür yapı çiftlerinin sayısı $c_n$'dir ve bunların üstel üreteç fonksiyonu $\hat{A}(x)\hat{B}(x)$'tir.

Tümevarımla, $j$ tane üstel üreteç fonksiyonun çarpımı, $[n]$ kümesini bazıları boş olabilen $S_1, \dots, S_j$ gibi $j$ etiketli kümeye ayırma ve $S_i$ üzerine $i$. türden bir yapı koyma yollarını sayar.

::: proposition prop:gf-exp-add ($E$ serisi toplamları çarpımlara çevirir)
Her $a$ ve $b$ sayısı için $E(ax) E(bx) = E((a + b) x)$ olur. Özel olarak $E(x) E(-x) = 1$ ve her $j \ge 0$ tam sayısı için $E(x)^j = E(jx) = \sum_{n \ge 0} j^n \frac{x^n}{n!}$ olur.
:::

::: proof
$E(ax)$ serisi, $a^n$ dizisinin üstel üreteç fonksiyonudur. @prop:gf-binomial-convolution gereğince $E(ax)E(bx)$ çarpımı, binom teoremi (@prop:bin-expansion) gereğince $\sum_k \binom{n}{k} a^k b^{n-k} = (a + b)^n$ dizisinin üstel üreteç fonksiyonudur. $a = 1$ ve $b = -1$ için bu $E(0 \cdot x) = 1$ verir ve $j$ üzerinden tümevarım $E(x)^j = E(jx)$ verir.
:::

::: lean prop:gf-exp-add
:::

Tam sayı olan $j$ değerleri için son formülün bir sayma ispatı da vardır. $[n]$ kümesinden $[j]$ kümesine giden bir fonksiyon, $[n]$ kümesini $f^{-1}(1), \dots, f^{-1}(j)$ gibi $j$ etiketli kümeye ayırır ve her kümede tek bir yapı vardır. Bu yüzden $E(x)^j$ fonksiyonları sayar ve @thm:count-functions gereğince bunların sayısı $j^n$'dir.

## Düzensiz sıralamalara yeniden bakış

$[n]$ kümesinin bir $\sigma$ permütasyonu, $[n]$ kümesini iki kümeye ayırır: sabit noktalarının $S$ kümesi ve geri kalan küme. Geri kalan kümede $\sigma$ bir düzensiz sıralamadır (@def:derangement). Tersine, bir $S$ kümesi ve $[n] \setminus S$ üzerinde bir düzensiz sıralama, sabit noktalar kümesi $S$ olan bir permütasyon verir. @fig:gf-egf-derangements içindeki resim, $[7]$ kümesinin bir permütasyonu için bu ayırmayı gösterir.

::: figure fig:gf-egf-derangements {fig=d1-egf-derangements width=0.85}
$[7]$ kümesinin bir permütasyonu, üst sıradan alt sıraya giden oklar olarak. Sabit noktaları 2 ve 5'tir, gri oklarla gösterilmiştir. Öbür beş sayıda, yani 1, 3, 4, 6 ve 7'de permütasyon bir düzensiz sıralamadır.
:::

Bir $S$ kümesi üzerinde “bütün noktalar sabit” diye tek bir yapı vardır ve üstel üreteç fonksiyonu $E(x)$'tir. $\hat{D}(x) = \sum D_n x^n/n!$ olsun. @prop:gf-binomial-convolution gereğince şunlar geçerlidir:
$$ n! = \sum_{k=0}^{n} \binom{n}{k} D_{n-k} \qquad \text{ve} \qquad \frac{1}{1 - x} = E(x) \, \hat{D}(x) . $$
@prop:gf-exp-add ile $E(x)$'in tersi olan $E(-x)$ ile çarpın:
$$ \hat{D}(x) = \frac{E(-x)}{1 - x} . $$ {#eq:gf-derangement-egf}
Kısım 2'deki tabloya göre $1 - x$ ile bölmek kısmi toplamları oluşturur. Böylece $x^n$ katsayısı $\sum_{k=0}^n \frac{(-1)^k}{k!}$ olur ve $D_n = n! \sum_{k=0}^{n} (-1)^k/k!$ elde edilir. Bu, Bölüm 5'in içerme ve dışlama ilkesiyle ispatladığı @thm:derangement-count teoremidir. Denklem bir indirgeme bağıntısı da verir: $(1 - x)\hat{D}(x) = E(-x)$ eşitliği, $n \ge 1$ için $\frac{D_n}{n!} - \frac{D_{n-1}}{(n-1)!} = \frac{(-1)^n}{n!}$ der, yani $D_n = n D_{n-1} + (-1)^n$.

## Örten fonksiyonlar ve küme bölüntüleri

$[n]$ kümesinden $[k]$ kümesi üzerine bir örten fonksiyon, $[n]$ kümesini $f^{-1}(1), \dots, f^{-1}(k)$ etiketli $k$ kümesine ayırır ve şimdi bunların hiçbiri boş olmamalıdır. $m$ etiketli bir küme üzerinde, $m \ge 1$ ise “boş olmayan bir küme” diye tek bir yapı vardır, $m = 0$ ise hiç yoktur. Bunun üstel üreteç fonksiyonu $E(x) - 1$'dir.

::: proposition prop:gf-surjection-egf (Örten fonksiyonların serisi)
Her $k \ge 0$ için şu eşitlik geçerlidir:
$$ \sum_{n \ge 0} \operatorname{Sur}(n, k) \, \frac{x^n}{n!} = \bigl( E(x) - 1 \bigr)^k . $$
:::

::: proof
$k$ tane üstel üreteç fonksiyonun çarpımının sayma anlamına göre, $(E(x) - 1)^k$ içinde $x^n/n!$ katsayısı, $[n]$ kümesini her biri boş olmayan $k$ etiketli $S_1, \dots, S_k$ kümesine ayırma yollarının sayısıdır. Bu ayırmalar, $S_i = f^{-1}(i)$ ile $[k]$ üzerine örten $f$ fonksiyonlarıyla eşleşir (@def:surjection-count).
:::

::: lean prop:gf-surjection-egf
:::

Kuvveti binom teoremiyle açın ve $E(x)^{k-j} = E((k-j)x)$ eşitliğini kullanın:
$$ \bigl( E(x) - 1 \bigr)^k = \sum_{j=0}^{k} \binom{k}{j} (-1)^j E(x)^{k-j} = \sum_{n \ge 0} \Bigl( \sum_{j=0}^{k} (-1)^j \binom{k}{j} (k - j)^n \Bigr) \frac{x^n}{n!} . $$
Katsayıları @prop:gf-surjection-egf ile karşılaştırın: bu, Bölüm 5'teki @eq:ie-surjections formülüdür ve içerme ve dışlama kullanılmadan yeniden bulunmuştur.

Blokların $1, \dots, k$ etiketlerini unutursak, $[k]$ üzerine bir örten fonksiyon, $[n]$ kümesinin boş olmayan $k$ bloğa bir bölüntüsü olur. Her bölüntü $k!$ örten fonksiyondan gelir, bu yüzden ikinci tür Stirling sayısı $S(n, k) = \operatorname{Sur}(n, k)/k!$ olur (@prop:ie-stirling-formula). Bölüm 8 bu sayıları inceler (@def:stirling-second). Bunların $n$ üzerinden üstel üreteç fonksiyonu şudur:
$$ \sum_{n \ge 0} S(n, k) \, \frac{x^n}{n!} = \frac{\bigl( E(x) - 1 \bigr)^k}{k!} . $$ {#eq:gf-stirling-egf}
$k = 2$ için bu $\frac12 (E(2x) - 2E(x) + 1)$ olur, dolayısıyla $n \ge 1$ için $S(n, 2) = \frac12 (2^n - 2) = 2^{n-1} - 1$ bulunur. $(E(x) - 1)^k$ serisinde derecesi $k$'den küçük terim yoktur, bu yüzden $x^n$ katsayısına yalnızca $k \le n$ olan terimler katkı yapar. Böylece @eq:gf-stirling-egf ifadesinin bütün $k \ge 0$ üzerinden toplamı, tıpkı Kısım 5'teki sonsuz çarpım gibi, bir formal kuvvet serisidir ve $[n]$ kümesinin boş olmayan bloklara bütün bölüntülerini sayar. @exr:gf-bell-egf alıştırması bu seriyle çalışır.

## Hangi türü kullanmalı

Her iki üreteç fonksiyon türü de aynı diziyi tutar ve seçim, hangi çarpımın sayıma uyduğuna bağlıdır. Nesneler yalnızca büyüklükleriyle yapıştırılıyorsa ve paylaştırılacak etiket yoksa sıradan türü kullanın: döşemeler, parçalardan kurulan kelimeler, madenî para toplamları, tam sayı bölüntüleri ve etiketsiz düğümlü ağaçlar. Nesneler etiketli noktalar üzerinde yaşıyorsa ve etiketlerin ayrılması yapının bir parçasıysa üstel türü kullanın: permütasyonlar, fonksiyonlar, örten fonksiyonlar ve küme bölüntüleri. $n!$ dizisi farkı gösterir. Sıradan üreteç fonksiyonu $\sum n! \, x^n$'nin basit bir biçimi yoktur, ama üstel üreteç fonksiyonu $\frac{1}{1 - x}$'tir.

::: check chk:gf-egf
1. $2^n$ dizisinin ve $(-1)^n$ dizisinin üstel üreteç fonksiyonunu yazın.
2. $D_4$'ü hesaplamak için @eq:gf-derangement-egf eşitliğini kullanın.
3. $S(4, 2)$'yi bulmak için @eq:gf-stirling-egf eşitliğini kullanın.
:::
