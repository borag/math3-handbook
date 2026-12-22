---
title: Eşleme yoluyla ispatlara yeniden bakış
source: content/D2-combinatorics/01-involutions/01-invol-bijections.md
source_hash: "261c846b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

D1 birçok sayma olgusunu iki yolla ispatladı: bir kez cebirle, bir kez de sonlu kümeler arasındaki bir dönüşümle. Bu kısım ikinci yolu hatırlatır ve bu yolun, birinci yolun vermediği neyi verdiğini sorar. Sonra bir kümenin her elemanına bir ağırlık ekler, böylece tek bir eşleme üreteç fonksiyonlar arasındaki bütün bir özdeşliği ispatlar.

## Dönüşümle ispatlar

$\lvert A \rvert = \lvert B \rvert$ eşitliğini [[bijective-proof|eşleme yoluyla ispat]] ile göstermek için bir $f: A \to B$ dönüşümü verir ve bunun bir [[bijective|eşleme]] olduğunu gösterirsiniz. D1 bu yöntemi birçok kez kullandı. $S \mapsto [n] \setminus S$ tümleyeni, $[n]$ kümesinin $k$ elemanlı alt kümelerini $(n - k)$ elemanlı alt kümeleriyle eşler, dolayısıyla $\binom{n}{k} = \binom{n}{n-k}$ olur (@prop:bin-symmetry). $[n]$ kümesinin bir $S$ alt kümesi, $i \in S$ olduğunda $i$-inci harfi 1 olan ikili kelimeyle aynı nesnedir, bu yüzden $2^n$ alt küme vardır. $m$ kadın ve $n$ erkekten oluşan $k$ kişilik bir kurulda bir $j$ için $j$ kadın ve $k - j$ erkek bulunur; bu da [[vandermonde-identity|Vandermonde özdeşliği]]ni ispatlar (@thm:vandermonde). Ayrıca $C_n$ Catalan sayısı, $n$ düğümlü ikili ağaçları, $2n$ uzunluklu Dyck yollarını, $n + 1$ faktörün parantezlenişlerini ve $n + 2$ köşeli bir çokgenin üçgenlemelerini sayar ve bunlar arasında açık dönüşümler vardır (@sec:catalan-numbers).

Bu olguların her birinin cebirle bir ispatı da vardır. Binom teoremi, $(1 + x)^m(1 + x)^n = (1 + x)^{m+n}$ eşitliğinden Vandermonde özdeşliğini verir ve bir üreteç fonksiyon Catalan sayılarını verdi. Böyle bir ispat iki sayının eşit olduğunu söyler. Bir eşleme ise üç bakımdan daha fazlasını söyler.

- Eşitliği açıklar. Tümleyen, Pascal üçgeninin simetrisini $n!/(k!(n-k)!)$ formülünün yapmadığı biçimde açıklar.
- Daha çok bilgiyi korur. Bir eşleme her nesneyi bir eşine gönderir, bu yüzden dönüşümün koruduğu nesne özelliklerinin her biri bedavaya daha ince bir özdeşlik verir.
- Bir algoritmadır. Dyck yolları ile ikili ağaçlar arasındaki bir eşleme, yolları listeleyen ya da örnekleyen bir programı ağaçları listeleyen ya da örnekleyen bir programa çevirir.

Açılış resmi ikinci noktayı gösterir. $n$ yarı uzunluklu bir $P$ Dyck yolunu, @prop:gf-dyck-count ispatındaki gibi eksene ilk dönüşünde kesin: $P = U P_1 D P_2$. Burada $P_1$ ve $P_2$, yarı uzunlukları $k$ ve $n - 1 - k$ olan Dyck yollarıdır. Dolayısıyla ilk dönüşü $2k + 2$ noktasında olan yolların sayısı $C_k C_{n-1-k}$ olur. $n = 4$ için bu sayılar $5, 2, 2, 5$'tir; bunlar @fig:invol-opening içindeki dört renk sınıfıdır. Liste simetriktir ve formül bunu gösterir: $k$ yerine $n - 1 - k$ yazılınca $C_k C_{n-1-k}$ çarpımı değişmez. Bir eşleme daha fazlasını gösterir. Şu dönüşüm
$$ U P_1 D P_2 \longmapsto U P_2 D P_1 $$
ilk dönüşü $2k + 2$ noktasında olan yollardan ilk dönüşü $2(n - 1 - k) + 2$ noktasında olan yollara bir eşlemedir. Kendi tersidir ve simetrinin nedeni budur.

## Ağırlıklı kümeler

Bir üreteç fonksiyon, bütün bir sayı dizisini aynı anda kaydeder. Üreteç fonksiyonlar arasındaki bir özdeşliği bir dönüşümle ispatlamak için her nesneye bir boyut veririz.

::: definition def:invol-weighted-set (Ağırlıklı küme)
Her $m$ için yalnızca sonlu sayıda $a \in A$ elemanının $w(a) = m$ sağladığı bir $w: A \to \{0, 1, 2, \dots\}$ fonksiyonuyla, yani [ağırlık]{.idx} ile birlikte verilen bir $A$ kümesine **ağırlıklı küme** (weighted set) denir. Bu kümenin [üreteç fonksiyon]{.idx}u şudur:
$$ A(x) = \sum_{a \in A} x^{w(a)} = \sum_{m \ge 0} a_m x^m , \qquad a_m = \lvert \{ a \in A : w(a) = m \} \rvert . $$ {#eq:invol-weighted-gf}
:::

::: lean def:invol-weighted-set
:::

Bu koşul her $a_m$ katsayısını sonlu yapar, dolayısıyla $A(x)$, D1'deki anlamda bir [[formal-power-series|formal kuvvet serisi]] olur. İşte bildiğiniz üç ağırlıklı küme.

1. $[n]$ kümesinin alt kümeleri, ağırlık $\lvert S \rvert$ olmak üzere. Üreteç fonksiyon, @eq:bin-expansion gereğince $(1 + x)^n$ olur.
2. Bütün ikili ağaçlar, ağırlık düğüm sayısı olmak üzere. Üreteç fonksiyon, @prop:gf-catalan-equation içindeki $C(x)$ Catalan serisidir.
3. Bütün [[integer-partition|tam sayı bölüntüleri]], ağırlık bölüntüsü alınan sayı olan $\lambda_1 + \lambda_2 + \dots$ olmak üzere. Üreteç fonksiyon, @sec:integer-partitions kısmında bulunduğu gibi $\prod_{k \ge 1} 1/(1 - x^k)$ olur.

Saymanın iki kuralı ağırlıklarla da geçerlidir. $A$ ve $B$ ayrık ağırlıklı kümelerse, $A \cup B$ üzerinde her ikisiyle uyuşan ağırlığın üreteç fonksiyonu $A(x) + B(x)$ olur. $A \times B$ çarpımında $w(a, b) = w(a) + w(b)$ ağırlığı $A(x)B(x)$ verir, çünkü $x^{w(a)}x^{w(b)} = x^{w(a, b)}$. D1, $C(x) = 1 + xC(x)^2$ eşitliğini bulurken iki kuralı da adlarını anmadan kullandı: bir ikili ağaç ya boştur ya da ağırlığı 1 olan bir kök ile bir ikili ağaç çiftinden oluşur.

Ağırlıklı kümeler arasındaki bir $f: A \to B$ eşlemesi, her $a$ için $w(f(a)) = w(a)$ olduğunda [ağırlık koruyan]{.idx} bir eşlemedir. O zaman $f$, her $m$ için $A$ içindeki ağırlığı $m$ olan elemanları $B$ içindeki ağırlığı $m$ olan elemanlarla eşler. Dolayısıyla $a_m = b_m$ ve $A(x) = B(x)$ olur. Tek bir dönüşüm sonsuz sayıda eşitliği ispatlar.

::: example
Her Dyck yoluna uzunluğunun yarısını, her ikili ağaca da düğüm sayısını ağırlık olarak verin. D1'deki $w(T) = U\,w(L)\,D\,w(R)$ dönüşümü ağırlık koruyan bir eşlemedir, bu yüzden iki kümenin de üreteç fonksiyonu $C(x)$ olur. Şimdi ikinci bir ağırlık ekleyin: bir yol için ilk dönüş noktasının yarısı olan $k + 1$, sol alt ağacı $L$ olan bir ağaç için $1 + \lvert L \rvert$. Dönüşüm bu ağırlığı da korur, çünkü $U\,w(L)\,D\,w(R)$ yolunun ilk dönüşü $2\lvert L \rvert + 2$ noktasındadır. Her ağırlık için bir değişken alınınca iki kümenin serisi de şudur:
$$ \sum_{n \ge 1} \sum_{k=0}^{n-1} C_k C_{n-1-k}\, x^n y^{k+1} = x y\, C(x)\, C(xy) , $$
burada $y$ ikinci ağırlığı işaretler. $x^4$ terimi $x^4(5y + 2y^2 + 2y^3 + 5y^4)$ olur; bunlar @fig:invol-opening içindeki dört sınıftır.
:::

Bir ağırlık negatif de olabilir ya da bir halkadan değer alabilir. Sonraki kısım bu türün en basit durumunu kullanır: her eleman $+1$ ya da $-1$ işareti taşır ve eleman sayısının yerini işaretlerin toplamı alır.

::: check chk:invol-bijections
1. Uzunluğu $n$ olan ikili kelimelerin, “1 harflerinin sayısı” ağırlığına göre üreteç fonksiyonunu yazın ve bunun neden $(1 + x)^n$ olduğunu bir eşlemeyle açıklayın.
2. $U P_1 D P_2 \mapsto U P_2 D P_1$ dönüşümünü $UUDUDDUD$ yoluna uygulayın. Yolun ve görüntüsünün ilk dönüşleri nerededir?
:::
