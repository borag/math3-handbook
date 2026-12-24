---
title: Hacme karşı sınır
source: content/G17-geometric-group-theory/07-amenability/01-amen-opening.md
source_hash: "6366f445"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$G$, sonlu bir $S$ üreteç kümesi olan bir grup olsun. @sec:wmet-graph kısmındaki basit Cayley çizgesini kullanırız: farklı iki $x$ ve $y$ köşesi, bir $s \in S$ için $y = xs$ ya da $x = ys$ ise bir ayrıtla birleştirilir. Köşelerden oluşan sonlu bir $F$ kümesi için $\partial F$, bir ucu $F$'de, öbür ucu dışarıda olan ayrıtların kümesi olsun. Bu ayrıtların $F$'den çıktığını söyleriz ve sayılarını köşelerin sayısı olan $|F|$ ile karşılaştırırız.

::: example ex:amen-square (Düzlem kafesinde bir kare)
$F$, $0 \leq p, q < n$ koşulunu sağlayan $(p, q) \in \mathbb{Z}^2$ noktalarının karesi olsun. Bu karenin $n^2$ noktası vardır. $F$'den çıkan bir ayrıt dört kenardan birini keser ve her kenarı $n$ ayrıt keser. Bu yüzden $|\partial F| = 4n$ olur ve $|\partial F| / |F| = \frac4n$ istediğiniz kadar küçüktür.
:::

$F_2$'nin ağacında bütün sonlu kümeler için aynı anda sayım yapabiliriz.

::: proposition prop:amen-tree-boundary (Ağaçta sınırlar)
$F$, $F_2$'nin $a, b$ tabanına göre Cayley çizgesinde köşelerden oluşan, boş olmayan sonlu bir küme olsun. $F$'nin $c$ bağlantılı parçaya ayrıldığını varsayalım. O zaman şu eşitlik geçerlidir:
$$ |\partial F| = 2|F| + 2c . $$
Özel olarak, $n$ köşeli bağlantılı bir kümeden, biçimi ne olursa olsun, tam $2n + 2$ ayrıt çıkar.
:::

::: proof
$e$, iki ucu da $F$'de olan ayrıtların sayısı olsun. $F$ kümesi bu ayrıtlarla birlikte kapalı yolu olmayan bir çizgedir, dolayısıyla $c$ ağacın birleşimidir. Sonlu bir ağacın ayrıt sayısı köşe sayısından bir eksiktir. Bu yüzden $e = |F| - c$ olur. Her köşenin dört ayrıtı vardır. $F$'nin bütün köşelerindeki ayrıtları sayarsak, $F$'nin içindeki bir ayrıt iki kez, $\partial F$'nin bir ayrıtı ise bir kez sayılır. Buradan $4|F| = 2e + |\partial F|$ ve $|\partial F| = 4|F| - 2(|F| - c) = 2|F| + 2c$ elde edilir.
:::

Demek ki $\mathbb{Z}^2$'de bir kümenin çok noktası ve dışarıya giden az ayrıtı olabilir. Ağaçta ise köşe başına ikiden fazla ayrıt çıkar ve kümenin hiçbir seçimi bunu değiştirmez.

Bu fark ne anlama gelir? Bir grubun her elemanının bir madenî parası olduğunu varsayalım. Her biri parasını, en çok $k$ adım uzaktaki bir başka elemana versin. $F_2$'de her indirgenmiş $y \neq 1$ kelimesi, parasını son harfi atılmış kelimeye verebilir. Bundan sonra her köşenin en az üç parası olur. $\mathbb{Z}^2$'de bu, hiçbir kural ve hiçbir $k$ için gerçekleşemez: büyük bir kare yalnızca biraz daha büyük bir kareden para alır ve bu karede de yeterince para yoktur. Bir grubun paraları taşıyarak zenginleşip zenginleşemeyeceğine sınır karar verir.

Banach ile Tarski, dönmelerden oluşan bir serbest grupla bir yuvardan iki yuvar elde etti (@thm:riem-banach-tarski). Hangi gruplar böyle bir şeyi mümkün kılar, hangi gruplar bunu yasaklar? Paraların, paradoksların, değişmez ölçülerin ve sınırların hepsinin iki grup sınıfı arasında aynı çizgiyi verdiğini göreceğiz. Sonunda bu çizgi bir sayıdan, bir operatörün normundan okunabilir.

::: check chk:amen-opening
1. $F_2$'nin ağacında beş köşeli bir $F$ kümesinden $16$ ayrıt çıkıyor. $F$'nin kaç bağlantılı parçası vardır?
2. Üreteçler $1$ ve $-1$ iken $\{ 0, 1, \dots, n - 1 \}$ kümesinden $\mathbb{Z}$'de kaç ayrıt çıkar? Üreteçler $\pm 1$ ve $\pm 2$ iken, $n \geq 2$ için kaç ayrıt çıkar?
3. $\mathbb{Z}^2$'de her nokta parasını en çok $k$ uzaklığındaki bir noktaya veriyor. En çok bir para alan bir nokta olduğunu gösterin.
:::
