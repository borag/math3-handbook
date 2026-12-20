---
title: Doğru üzerinde ve düzlemde uzaklıklar
source: content/N3-real-analysis/01-metric-spaces/01-ms-distances.md
source_hash: "bcdf82c0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Gerçek doğru üzerinde $x$ ve $y$ sayıları arasındaki uzaklık $|x - y|$'dir, yani aralarındaki aralığın uzunluğudur. N1, bir limitin her tanımında bu uzaklığı kullandı: $a_n \to L$, $|a_n - L|$ değerinin küçük olması ve küçük kalması demektir (@def:sequence-limit). Bu uzaklık hakkındaki üç olgu işin büyük kısmını yaptı. Her $x$, $y$ ve $z$ gerçek sayısı için:

1. $|x - y| \ge 0$ ve $|x - y| = 0$ yalnızca $x = y$ için doğrudur;
2. $|x - y| = |y - x|$;
3. $|x - z| \le |x - y| + |y - z|$.

İlk ikisi mutlak değerin kurallarından çıkar (@prop:reals-abs-rules). Üçüncüsü, toplamları $x - z$ olan $x - y$ ve $y - z$ sayılarına uygulanan N1'in üçgen eşitsizliğidir (@thm:reals-triangle). Sözle söylersek, üçüncü kural şunu der: üçüncü bir $y$ noktasından geçen dolambaçlı yol, $x$'ten $z$'ye giden doğrudan yoldan hiçbir zaman daha kısa değildir (@fig:ms-triangle).

::: figure fig:ms-triangle {fig=n3-ms-triangle width=0.9}
Bir dolambaç olarak $d(x, z) \le d(x, y) + d(y, z)$ üçgen eşitsizliği. (a) $x$'ten $y$ üzerinden $z$'ye giden yol, düz yoldan daha uzundur. (b) $y$, $x$'ten $z$'ye giden doğru parçası üzerinde olduğunda dolambaç hiçbir şey kaybettirmez ve iki taraf eşittir.
:::

## Düzlemde üç uzaklık

Düzlemin bir noktası, gerçek sayıların $x = (x_1, x_2)$ ikilisidir. Düzlemin $x$ ve $y$ noktaları arasındaki uzaklığı ölçmenin doğal birkaç yolu vardır. Her yol, koordinatların $|x_1 - y_1|$ ve $|x_2 - y_2|$ farklarını birleştirir.

[Öklid uzaklığı]{.idx}, Pisagor teoremine göre $x$'ten $y$'ye giden doğru parçasının uzunluğudur:
$$ d_2(x, y) = \sqrt{(x_1 - y_1)^2 + (x_2 - y_2)^2} . $$
[Taksi uzaklığı]{.idx}, kare bloklardan oluşan bir şehirdeki araba gibi yalnızca eksenlere paralel ilerleyerek $x$'ten $y$'ye giden en kısa yolun uzunluğudur:
$$ d_1(x, y) = |x_1 - y_1| + |x_2 - y_2| . $$
[Maksimum uzaklık]{.idx}, iki farkın büyük olanıdır:
$$ d_\infty(x, y) = \max \big( |x_1 - y_1|, |x_2 - y_2| \big) . $$
Satranç tahtasındaki bir şahın $x$ karesinden $y$ karesine gitmesi için $d_\infty(x, y)$ hamle gerekir, çünkü her hamle her koordinatı en çok 1 değiştirir.

::: example ex:ms-three-distances (İki nokta arasında üç uzaklık)
$x = (1, 2)$ ve $y = (4, 6)$ olsun. Koordinat farkları $3$ ve $4$'tür. Buna göre $d_2(x, y) = \sqrt{9 + 16} = 5$, $d_1(x, y) = 3 + 4 = 7$ ve $d_\infty(x, y) = \max(3, 4) = 4$ olur.
:::

Örnekte $d_\infty \le d_2 \le d_1$ olur ve bu, bütün nokta çiftleri için geçerlidir. $a = |x_1 - y_1|$ ve $b = |x_2 - y_2|$ yazın. O zaman $\max(a, b)^2 \le a^2 + b^2 \le (a + b)^2$ olur ve karekök negatif olmayan sayıların sırasını korur. Ayrıca $a + b \le 2 \max(a, b)$ olur. Böylece
$$ d_\infty(x, y) \le d_2(x, y) \le d_1(x, y) \le 2\, d_\infty(x, y) . $$ {#eq:ms-plane-comparison}
Bu eşitsizlikler @fig:ms-opening içindeki resmi açıklar. Orijine $d_1$-uzaklığı en çok 1 olan noktaların kümesi dairenin içinde kalır, daire de $d_\infty$-uzaklığı en çok 1 olan noktaların oluşturduğu karenin içinde kalır.

@fig:ms-taxicab-paths içindeki resmin gösterdiği gibi, taksi uzaklığında iki nokta arasında birçok en kısa yol vardır; Öklid uzaklığında ise tek bir en kısa yol vardır: doğru parçası.

::: figure fig:ms-taxicab-paths {fig=n3-ms-taxicab-paths width=0.6}
$p = (0, 0)$ noktasından $q = (4, 3)$ noktasına sokaklar boyunca giden en kısa yollardan dördü. Her biri bir sırayla 4 blok sağa ve 3 blok yukarı gider, bu yüzden uzunluğu $7 = d_1(p, q)$'dur. Böyle $\binom{7}{3} = 35$ yol vardır. Kesikli doğru parçasının uzunluğu $5 = d_2(p, q)$'dur ama blokların içinden geçer.
:::

## Düzlemde üçgen eşitsizliği

Üç uzaklığın her biri, doğru üzerindeki uzaklığın üç kuralını sağlar. İlk iki kural, üçünün formüllerinden açıktır. Üçgen eşitsizliği $d_1$ ve $d_\infty$ için doğrunun üçgen eşitsizliğinden çıkar. Düzlemin $x$, $y$ ve $z$ noktalarını alın ve doğrunun üçgen eşitsizliğini her koordinata uygulayın:
$$ |x_i - z_i| \le |x_i - y_i| + |y_i - z_i| \qquad (i = 1, 2) . $$
İki eşitsizliği toplamak $d_1(x, z) \le d_1(x, y) + d_1(y, z)$ verir. $d_\infty$ için her sağ taraf en çok $d_\infty(x, y) + d_\infty(y, z)$ olur, bu yüzden iki sol tarafın büyüğü de en çok bu toplam kadardır.

$d_2$ için koordinatlar karekökün altında karışır ve bir eşitsizliğe daha ihtiyacımız vardır. @sec:ms-function-spaces kısmında bu biçimiyle gerekeceği için, onu herhangi bir $n$ uzunluğundaki listeler için ifade ediyoruz.

::: lemma lem:ms-cauchy-schwarz-sums (Toplamlar için Cauchy-Schwarz eşitsizliği)
$a_1, \dots, a_n$ ve $b_1, \dots, b_n$ gerçek sayıları için
$$ \Big| \sum_{k=1}^n a_k b_k \Big| \le \Big( \sum_{k=1}^n a_k^2 \Big)^{1/2} \Big( \sum_{k=1}^n b_k^2 \Big)^{1/2} . $$
:::

::: proof
$A = \sum a_k^2$, $B = \sum b_k^2$ ve $C = \sum a_k b_k$ olsun. $A = 0$ ise her $a_k$ sıfırdır ve iki taraf da 0'dır. $A > 0$ olsun. Her gerçek $t$ için kareler toplamı
$$ q(t) = \sum_{k=1}^n (t a_k + b_k)^2 = A t^2 + 2 C t + B $$
en az 0'dır. $t = -C/A$ alın; $q$ ikinci dereceden polinomu en küçük değerini burada alır. O zaman $q(-C/A) = B - C^2/A \ge 0$ olur, yani $C^2 \le AB$. Karekök almak $|C| \le \sqrt{A}\sqrt{B}$ verir.
:::

::: lean lem:ms-cauchy-schwarz-sums
:::

::: proposition prop:ms-euclidean-triangle (Öklid uzaklığı için üçgen eşitsizliği)
$\mathbb{R}^n$'nin her $x$, $y$ ve $z$ noktası için, $d_2(x, y) = \big( \sum_{k=1}^n (x_k - y_k)^2 \big)^{1/2}$ olmak üzere,
$$ d_2(x, z) \le d_2(x, y) + d_2(y, z) . $$
:::

::: proof
$a_k = x_k - y_k$ ve $b_k = y_k - z_k$ yazın; böylece $a_k + b_k = x_k - z_k$ olur. @lem:ms-cauchy-schwarz-sums gereğince
$$ \sum (a_k + b_k)^2 = \sum a_k^2 + 2 \sum a_k b_k + \sum b_k^2 \le \sum a_k^2 + 2 \Big(\sum a_k^2\Big)^{1/2} \Big(\sum b_k^2\Big)^{1/2} + \sum b_k^2 . $$
Sağ taraf, $(\sum a_k^2)^{1/2} + (\sum b_k^2)^{1/2}$ toplamının karesidir. Böylece $d_2(x, z)^2 \le \big(d_2(x, y) + d_2(y, z)\big)^2$ olur ve iki tarafın karekökü istenen sonucu verir.
:::

::: lean prop:ms-euclidean-triangle
:::

Aynı formüller, her $n$ için $\mathbb{R}^n$ üzerinde $n$ koordinat üzerinden toplamlar ve maksimumlarla $d_1$, $d_2$ ve $d_\infty$ uzaklıklarını tanımlar. Yukarıdaki ispatlar her $n$ için değişmeden işler. @eq:ms-plane-comparison yerine $d_\infty \le d_2 \le d_1 \le n\, d_\infty$ elde ederiz, çünkü $n$ terimli bir toplam, en büyük terimin en çok $n$ katıdır.

## Üç kural

Şimdiye kadarki bütün uzaklıklar aynı üç kurala uyar. N1'de limitlerin tek olduğunu ya da yakınsak bir dizinin sınırlı olduğunu gösteren ispatlara doğrunun ya da düzlemin başka hiçbir özelliği girmedi. Bu yüzden bir sonraki kısım, herhangi bir küme üzerinde bir uzaklığın tanımı olarak bu üç kuralı alır, sonra düzlemden çok uzak örnekler bulur.

::: check chk:ms-distances
1. Düzlemin $(-1, 3)$ ve $(2, -1)$ noktaları için $d_1$, $d_2$ ve $d_\infty$ değerlerini hesaplayın.
2. Düzlemin $d_1(x, 0) = d_\infty(x, 0)$ koşulunu sağlayan bütün $x$ noktalarını bulun.
3. @eq:ms-plane-comparison eşitsizliğini $(0, 0)$ ve $(1, 1)$ noktaları için kontrol edin ve $d_1(x, y) = 2\, d_\infty(x, y)$ olduğu durumları bulun.
:::

## R^n üzerinde normlar {#sec:ms-norms-link link=N2}

N2, üç uzaklıkla normlar biçiminde karşılaşır. Bir vektörün [[norm]]u uzunluğunu ölçer ve iki nokta arasındaki uzaklık, farklarının normudur. [[euclidean-norm]] $d_2$'yi, [[one-norm]] $d_1$'i, [[max-norm]] ise $d_\infty$'u verir. N2'de bu normlar [[equivalent-norms]]dır: her biri, @eq:ms-plane-comparison içindeki gibi, diğerinin en çok bir sabit katıdır. Bölüm 7 herhangi bir boyuttaki uzaylarda normları inceler ve fonksiyon uzaylarında iki normun denk olmak zorunda olmadığını gösterir.
