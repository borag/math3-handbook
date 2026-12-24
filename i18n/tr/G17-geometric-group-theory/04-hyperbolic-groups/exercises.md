---
title: Alıştırmalar
source: content/G17-geometric-group-theory/04-hyperbolic-groups/exercises.md
source_hash: "ebb64f35"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:hypg-cycle {level=1}
$\mathbb{Z}/6$'nın $1$ üretecine göre Cayley çizgesi, uzunluğu $6$ olan bir çemberdir. Bu çizgenin $\delta = \frac32$ için $\delta$-hiperbolik olduğunu ve daha küçük hiçbir $\delta$ için böyle olmadığını gösterin.
:::

::: exercise exr:hypg-three-words {level=1}
$F(a, b)$ içinde $g = ab^2a^{-1}$, $h = aba$ ve $k = ba$ olsun. $(g \mid h)_1$, $(h \mid k)_1$, $(g \mid k)_1$ ve $(1 \mid h)_g$ değerlerini indirgenmiş kelimelerden hesaplayın, ilkini ve sonuncusunu tanımla kontrol edin.
:::

::: exercise exr:hypg-two-words {level=1}
$\langle a, b, c, d \mid [a, b][c, d] \rangle$ içinde Dehn algoritmasını kullanarak, uzunluğu $10$ olan şu iki kelimeden hangisinin $1$ olduğuna karar verin:
$$ d\,b^{-1}c\,d\,c^{-1}d^{-1}a\,b\,a^{-1}d^{-1} , \qquad a\,b\,a^{-1}b^{-1}c\,d\,c^{-1}d\,c^{-1}d^{-1} . $$
:::

::: exercise exr:hypg-four-groups {level=1}
$\mathbb{Z}$, $\mathbb{Z} \times \mathbb{Z}/2$, $\mathbb{Z}^2$ ve $F_2 \times \mathbb{Z}$ gruplarından hangileri hiperboliktir?
:::

::: exercise exr:hypg-tree-morse {level=2}
$\gamma \colon [a, b] \to T$, bir $T$ ağacında sabitleri $(L, C)$ olan bir kuazi jeodezik ve $p \in [\gamma(a), \gamma(b)]$ olsun. Her $\epsilon > 0$ için bir $\gamma(t)$ noktasının $p$'ye uzaklığının en çok $\frac12(C + \epsilon)$ olduğunu gösterin. $\frac12 C$ yerine daha küçük bir sayı konamayacağını bir örnekle gösterin.
:::

::: exercise exr:hypg-finite-index {level=2}
$G$ sonlu üreteçli bir grup olsun. Sonlu indeksli bir alt grubun ancak ve ancak $G$ hiperbolik ise hiperbolik olduğunu gösterin. Aynısını, sonlu bir normal $N$ alt grubuna göre $G/N$ bölümü için gösterin.
:::

::: exercise exr:hypg-bs {level=2}
$m, n \geq 1$ olsun. $BS(m, n)$'nin bir hiperbolik grubun hiçbir alt grubuna izomorf olmadığını gösterin. $a$, $\mathbb{R}$ üzerinde $u \mapsto u + 1$ ile, $t$ ise $u \mapsto \frac nm u$ ile etki etsin; $m \neq n$ ve $m = n$ durumlarına bakın.
:::

::: exercise exr:hypg-index {level=2}
$a = \begin{pmatrix} 1 & 3 \\ 0 & 1 \end{pmatrix}$ ve $b = \begin{pmatrix} 1 & 0 \\ 3 & 1 \end{pmatrix}$ matrislerinin bir $F$ serbest grubunun tabanı olduğunu gösterin. $F$'nin $SL(2, \mathbb{Z})$ içindeki indeksi sonlu mudur? $(n, n + 1)$ vektörlerine bakın; bunlar $n \geq 3$ için hem $|x| > 1.4 |y|$ hem de $|y| > 1.4 |x|$ kümesinin dışında kalır.
:::

::: exercise exr:hypg-fixed-points {level=3}
$g$, bir $G$ hiperbolik grubunun sonsuz mertebeli bir elemanı olsun. $g$'nin $\partial G$'nin tam olarak iki noktasını sabit bıraktığını gösterin. $1$'den çıkan $r$ ışınıyla verilen üçüncü bir sabit nokta için, @lem:hypg-broken sonucunu $r(s)$, $1$, $g^N$, $g^Nr(s)$ noktalarına uygulayın.
:::

::: exercise exr:hypg-free-product {level=3}
$A$ ve $B$, aşikâr olmayan ve ikisinin birden mertebesi $2$ olmayan sonlu gruplar olsun. $A * B$'nin hiperbolik olduğunu ve $\partial(A * B)$'nin bir Cantor kümesi olduğunu gösterin.
:::

::: exercise exr:hypg-conjugacy {level=3}
$G$ $\delta$-hiperbolik olsun ve $u, v \in G$ eşlenik olsun. $c = 4\delta + 3\max(|u|, |v|)$ alın. Uzunluğu $B(c)$'nin eleman sayısından küçük olan bir $x$ için $u = x^{-1}vx$ olduğunu gösterin. Buradan, herhangi iki kelimenin $G$ içinde eşlenik olup olmadığına karar veren bir algoritma bulunduğu sonucunu çıkarın.
:::

::: exercise exr:hypg-cone-types {level=4 source=cannon1984}
$G$, $S$ için $\delta$-hiperbolik olsun. $g \in G$ elemanının koni tipi, $|gh| = |g| + |h|$ eşitliğini sağlayan bütün $h \in G$ elemanlarının kümesidir.

1. $k \geq 2\delta + 3$ bir tam sayı olsun. $g$'nin koni tipinin, $|gh| < |g|$ koşulunu sağlayan bütün $h \in B(k)$ elemanlarının kümesi tarafından belirlendiğini gösterin. Demek ki $G$'nin yalnızca sonlu sayıda koni tipi vardır.
2. $s_n$, uzunluğu $n$ olan elemanların sayısı olsun. $\sum_n s_nt^n$ serisinin bir rasyonel fonksiyon olduğunu gösterin. Her eleman için bir jeodezik kelime, sözlük sırasına göre ilk olanı, seçin ve bu kelimeleri sonlu sayıda durumu olan bir makineye okutun.
:::

::: exercise exr:hypg-octagon-constant {level=2 compute=true}
Üreteçleri sekiz kenar eşleştirmesi olan sekizgen grubunun $B(1)$ ve $B(2)$ yuvarları için @alg:hypg-four-points ile verilen sabiti hesaplayın. Bu sabiti veren dört nokta bulun. Sonra aynısını $457$ noktası olan $B(3)$ için yapın. Bu sayılar grubun tamamı hakkında ne söyler?
:::

::: exercise exr:hypg-lean-sinh {level=2 lean=true}
@prop:hypg-plane içindeki sabitin arkasındaki denklem olan $\sinh(\log(1 + \sqrt2)) = 1$ eşitliğini Lean'de ispatlayın.
:::

## Konuşalım

1. Hiperbolik düzlemde yanlış bir yönde yola çıkan bir yürüyüşçünün neden hedeften çok uzakta kaldığını formül kullanmadan açıklayın. Bunu, sokakları ızgara biçiminde olan bir kentle karşılaştırın.
2. Bir ağaçta, bir ızgarada ve sekizgenlerle yapılan bir döşemede büyük bir üçgen çizin. Bir kenarın hangi noktası diğer iki kenara en uzaktır? Bu noktanın uzaklığı üçgenle birlikte nasıl büyür?
