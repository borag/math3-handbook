---
title: Alıştırmalar
source: content/D1-discrete-mathematics/14-ramsey/exercises.md
source_hash: "096ca407"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:ram-small-values {level=1}
1. $s \le s'$ ve $t \le t'$ iken $R(s, t) \le R(s', t')$ olduğunu gösterin.
2. @ex:ram-blocks örneğini genelleştirin: $s - 1$ köşeli $t - 1$ blok kullanarak $R(s, t) > (s - 1)(t - 1)$ olduğunu gösterin.
3. $R(3, 5)$ için @eq:ram-recursion ile bir üst sınır, madde 2 ile bir alt sınır bulun. İki sınırı da @fig:ramsey-table ile karşılaştırın.
:::

::: exercise exr:ram-petersen {level=1}
Petersen çizgesinin dış köşeleri $0, \dots, 4$ olup ayrıtları $\{i, i + 1 \bmod 5\}$'tir, iç köşeleri $5, \dots, 9$ olup ayrıtları $\{5 + i, 5 + (i + 2 \bmod 5)\}$'tir, kolları ise $\{i, 5 + i\}$'dir.

1. Petersen çizgesinde üçgen olmadığını gösterin.
2. İçinde 4 elemanlı bir bağımsız küme bulun.
3. 5 elemanlı bir bağımsız kümesi olmadığını gösterin. (Bir bağımsız kümede en çok 2 dış ve en çok 2 iç köşe vardır.)
4. Petersen çizgesinin ayrıtlarını kırmızıya, $K_{10}$'un öbür ayrıtlarını maviye boyayın. Bu boyama $R(3, 5)$ hakkında ne ispatlar?
:::

::: exercise exr:ram-schur-small {level=1}
1. $\{1, \dots, 8\}$ kümesini üç toplamsız kümeye ayırın.
2. 2'nin kuvvetlerinden oluşan $\{1, 2, 4, 8, \dots\}$ kümesi toplamsız mıdır? 3'ün kuvvetlerinden oluşan küme toplamsız mıdır?
3. $\{n + 1, \dots, 2n + 1\}$ kümesinin, $\{1, \dots, 2n + 1\}$ kümesinin $n + 1$ elemanlı toplamsız bir alt kümesi olduğunu gösterin.
:::

::: exercise exr:ram-infinite-examples {level=1}
Birbirinden farklı pozitif tam sayıların $\{i, j\}$ ikilisini aşağıdaki gibi boyayın. Her durumda sonsuz bir tek renkli küme bulun ve öbür renkte sonsuz bir küme olup olmadığına karar verin.

1. $3$, $j - i$ sayısını bölüyorsa kırmızı, bölmüyorsa mavi.
2. $i + j$ bir asal sayıysa kırmızı, değilse mavi.
3. $i$ ile $j$'nin ondalık basamak sayıları eşitse kırmızı, değilse mavi.
:::

::: exercise exr:ram-binomial-bound {level=2}
1. @eq:ram-binomial ile $t \ge 1$ için $R(3, t) \le t(t + 1)/2$ olduğunu gösterin.
2. Bu sınırı $t = 4, 5, 6$ için hesaplayın ve $R(3, 4) = 9$, $R(3, 5) = 14$, $R(3, 6) = 18$ değerleriyle karşılaştırın.
3. $\binom{2m}{m} \ge 4^m / (2m + 1)$ olduğunu gösterin. $s = t = k$ için @eq:ram-binomial ile $c < 4$ olmak üzere $c^k$ biçiminde bir sınır elde edilemeyeceği sonucuna varın.
:::

::: exercise exr:ram-multicolor-bound {level=2}
1. $r$ üzerinde tümevarımla, @eq:ram-triangle-colors ile her $r \ge 1$ için $R_r(3) \le 3 \cdot r!$ olduğunu ispatlayın.
2. @eq:ram-triangle-colors ile $R_4(3)$ ve $R_5(3)$ için elde edilen sınırları hesaplayın ve $3 \cdot 4!$ ile $3 \cdot 5!$ değerleriyle karşılaştırın.
3. @thm:schur teoremini kullanarak, $\{1, \dots, 3 \cdot r! - 1\}$ kümesinin $r$ renkle her boyamasında $x$, $y$ ve $x + y$ sayılarının aynı renkte olduğu bir üçlü bulunduğunu çıkarın.
:::

::: exercise exr:ram-erdos-small {level=2}
@thm:erdos-lower-bound ispatı, $\binom{n}{k} \, 2^{1 - \binom{k}{2}} < 1$ koşulunu sağlayan her $n$ için çalışır.

1. $k = 4$ için $\binom{n}{4} \, 2^{-5} < 1$ koşulunu sağlayan en büyük $n$'yi bulun. Bu, $R(4, 4)$ için hangi alt sınırı verir? Bunu $2^{k/2}$ ve $R(4, 4) = 18$ ile karşılaştırın.
2. Aynısını $k = 5$ için yapın.
3. $\binom{n}{k} \le n^k / k!$ ve $k! \ge (k/e)^k$ eşitsizliklerini kullanarak, sayma ispatının $k \ge 3$ için $R(k, k) > k \, 2^{k/2} / (2e)$ sonucunu verdiğini gösterin. Bu, @thm:erdos-lower-bound teoreminden ne kadar daha iyidir?
:::

::: exercise exr:ram-sum-free-size {level=2}
$A \subseteq \{1, \dots, N\}$ toplamsız bir küme olsun ve $m$, $A$'nın en büyük elemanı olsun.

1. $a \in A$ ve $a < m$ olmak üzere $m - a$ sayılarının $A$'da olmadığını gösterin.
2. $2|A| - 1 \le m \le N$ olduğunu, dolayısıyla $|A| \le (N + 1)/2$ olduğunu çıkarın.
3. $\{1, \dots, 5\}$ kümesinin 3 elemanlı bütün toplamsız alt kümelerini bulun.
:::

::: exercise exr:ram-search {level=2 compute=true}
`examples/D1/ramsey` Go paketinde @alg:ramsey-search algoritmasının `Search` fonksiyonu ve `Paley` fonksiyonu bulunur.

1. `Search` fonksiyonunu $(s, t) = (3, 4)$ için $K_8$ ve $K_9$ üzerinde, $(3, 5)$ için $K_{13}$ üzerinde çalıştırın. Sonuçlar neyi ispatlar?
2. 17 modülünde kareler $1, 2, 4, 8, 9, 13, 15, 16$'dır. Paley çizgesi $P_{17}$'nin köşeleri $0, \dots, 16$'dır ve $j - i$ sayısı 17 modülünde bir kareyse $i$ ile $j$ birleştirilir. Bu kuralın $i$ ile $j$'nin sırasına bağlı olmadığını açıklayın.
3. Programı kullanarak $P_{17}$'de 4 elemanlı bir klik ve 4 elemanlı bir bağımsız küme bulunmadığını kontrol edin. @eq:ram-recursion ile elde edilen $R(4, 4) \le 18$ sınırıyla birlikte $R(4, 4) = 18$ olduğu sonucuna varın.
:::

::: exercise exr:ram-lean {level=2 lean=true}
Sonlu boyamaları bir bilgisayar kontrol edebilir ve Lean'in `decide` taktiği bunu bir ispatın içinde yapar.

1. @ex:ram-k5 örneğindeki boyamayı `pent : Fin 5 → Fin 5 → Bool` fonksiyonu olarak tanımlayın. Burada `true` kırmızı demektir. `decide` ile birbirinden farklı hiçbir üç köşenin tek renkli bir üçgen oluşturmadığını ispatlayın.
2. @fig:schur-coloring içindeki boyamayı doğal sayılar üzerinde bir fonksiyon olarak tanımlayın. `decide` ile, $x + y \le 13$ olan hiçbir $x, y \ge 1$ için $x$, $y$ ve $x + y$ sayılarının aynı renkte olmadığını ispatlayın.
3. Aynı yöntem $R(4, 5) \le 25$ sonucunu neden uygulamada ispatlayamaz?
:::

::: lean exr:ram-lean
:::

::: exercise exr:ram-infinite-monotone {level=2}
1. @prop:ramsey-infinite-pairs önermesinden @prop:pig-infinite-monotone önermesini çıkarın.
2. Üç renkli sonsuz Ramsey teoremini kullanarak şunu gösterin: gerçek sayıların her dizisinin kesin artan, kesin azalan ya da sabit bir sonsuz alt dizisi vardır.
3. Ne kesin artan ne de sabit bir sonsuz alt dizisi olan bir dizi verin.
:::

::: exercise exr:ram-r34 {level=3}
Bu alıştırmada $R(3, 4) = 9$ olduğunu ispatlayacaksınız.

1. $K_9$'un kırmızı üçgeni ve mavi $K_4$'ü olmayan bir boyamasını alın. Her köşenin en çok 3 kırmızı ve en çok 5 mavi ayrıtı olduğunu gösterin.
2. Her köşenin tam 3 kırmızı ayrıtı olduğunu çıkarın ve el sıkışma lemmasını (@thm:handshake) kullanarak bir çelişkiye ulaşın. Böylece $R(3, 4) \le 9$ olur.
3. $0, \dots, 7$ köşeli $K_8$'in ayrıtlarını boyayın: $j - i \equiv \pm 1$ ya da $4 \pmod 8$ ise $\{i, j\}$ ayrıtı kırmızıdır. Kırmızı üçgen ve mavi $K_4$ olmadığını gösterin. Böylece $R(3, 4) > 8$ olur.
4. Madde 2'yi genelleştirin: $R(s - 1, t)$ ve $R(s, t - 1)$ ikisi de çiftse $R(s, t) \le R(s - 1, t) + R(s, t - 1) - 1$ olur.
:::

::: exercise exr:ram-goodman {level=3}
$K_6$'nın ayrıtlarını kırmızı ve maviye boyayın. Ortak bir köşede buluşan iki ayrıta bir açı deyin. İki ayrıtı farklı renkteyse açıya karma açı deyin.

1. $r$ kırmızı ayrıtı olan bir köşede $r(5 - r)$ karma açı vardır. Bunun en çok 6 olduğunu gösterin.
2. Tek renkli olmayan bir üçgenin tam iki karma açısı olduğunu, tek renkli bir üçgenin ise hiç karma açısı olmadığını gösterin.
3. 20 üçgenden en çok 18'inin tek renkli olmadığını, dolayısıyla her boyamada en az iki tek renkli üçgen bulunduğunu çıkarın.
4. Tam iki tek renkli üçgeni olan bir $K_6$ boyaması bulun.
:::

::: exercise exr:ram-vdw-9 {level=3}
$W(2, 3) = 9$ olduğunu ispatlayın: $\{1, \dots, 9\}$ kümesinin kırmızı ve mavi her boyamasında 3 terimli tek renkli bir aritmetik dizi vardır. @ex:ram-vdw ile birlikte bu, kesin değeri verir.
:::

::: exercise exr:ram-r333 {level=4}
Greenwood ve Gleason, $K_{16}$'nın üç renkli ve tek renkli üçgeni olmayan bir boyamasını buldular. Köşe kümesi olarak 16 elemanlı $\mathbb{F}_{16}$ cismini alın. Sıfırdan farklı küpler, çarpımsal grubun 5 mertebeli bir $C$ alt grubunu oluşturur ve çarpımsal grup, bir $g$ üreteci için $C$, $gC$ ve $g^2 C$ yan kümelerinin birleşimidir.

1. $\{x, y\}$ ayrıtını, $x - y$ elemanını içeren yan kümeye göre boyayın. Rengin $x$ ile $y$'nin sırasına bağlı olmadığını açıklayın.
2. Ancak ve ancak $a + b \in C$ olacak biçimde $a, b \in C$ varsa tek renkli bir üçgen bulunduğunu gösterin.
3. Böyle $a$ ve $b$ bulunmadığını gösterin. $R(3, 3, 3) = 17$ sonucuna varın.
:::

## Konuşalım

- @thm:erdos-lower-bound ispatı hemen hemen her boyamanın iyi olduğunu gösterir ama bir tane vermez. Böyle bir ispatın boyama hakkında size bir şey söyleyip söylemediğini ve onu bir inşa kadar ikna edici bulup bulmadığınızı tartışın.
- Bir bilgisayar, bir insanın kontrol edemeyeceği kadar büyük aramalarla $R(4, 5) = 25$ ve $S(5) = 160$ sonuçlarını ispatladı. Böyle bir sonucu neyin güvenilir kıldığını ve bir ispat asistanında yapılacak kontrolün ne katacağını tartışın.
- “Tam düzensizlik olanaksızdır.” Günlük hayattan ya da başka bir konudan, Ramsey teoremi biçiminde bir önerme bulun. Renklerin ve tek renkli kümenin rolünü neyin oynadığını söyleyin.
