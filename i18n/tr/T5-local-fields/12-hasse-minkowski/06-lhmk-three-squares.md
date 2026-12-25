---
title: "Üç kare"
source: content/T5-local-fields/12-hasse-minkowski/06-lhmk-three-squares.md
source_hash: "d19bef46"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Hangi sayılar üç karenin toplamıdır? İlk sayıları deneyin: $1$, $2 = 1 + 1$, $3 = 1 + 1 + 1$, $4$, $5 = 4 + 1$, $6 = 4 + 1 + 1$. $7$ sayısı olmaz. @fig:lhmk-three-squares, $256$'ya kadar olan sayıları sekizerlik satırlarda gösterir. Olmayan sayılar $7$'nin sütununu doldurur; $4$ ve $8$'in sütunlarında da birkaç tane daha vardır.

::: figure fig:lhmk-three-squares {fig=t5-lhmk-three-squares width=0.95}
$1$'den $256$'ya kadar olan sayılar, satırları sekizerlik olan dört blokta. Her satırın solunda onun ilk sayısı vardır. Dolu bir hücre, üç karenin toplamı olmayan bir sayıdır. $7$, $15$, $23$ ve benzerlerinin sütunu doludur. Öteki dolu hücreler böyle sayıların $4$ ve $16$ katlarıdır.
:::

::: theorem thm:lhmk-three-squares (Üç kare) {lean="none: this library has only one direction, for one class of numbers modulo 8"}
$n \geq 1$ bir tam sayı olsun. O zaman $n = x^2 + y^2 + z^2$'nin, ancak ve ancak $n$, $a, b \geq 0$ ile $4^a(8b + 7)$ biçiminde değilse, $x, y, z \in \mathbb{Z}$ olan bir çözümü vardır.
:::

Bu, [[three-square-theorem|üç kare teoremidir]]. T1 onu ifade etti (@prop:sqs-three-squares) ve koşulun gerekli olduğunu ispatladı (@prop:sqs-three-squares-obstruction). Şimdi zor yönü ispatlayabiliriz. Hasse ve Minkowski'nin teoremi $x, y, z$ rasyonel sayılarını verir. Sonraki lemma onları tam sayı yapar.

::: lemma lem:lhmk-davenport-cassels (Davenport ve Cassels) {lean="none: the proof is long and is left to a later pass"}
$Q$, $\mathbb{Q}$ üzerinde $k$ değişkenli, pozitif tanımlı ve bütün $x \in \mathbb{Z}^k$ için $Q(x) \in \mathbb{Z}$ olan bir kuadratik form olsun. Her $x \in \mathbb{Q}^k$ için şunu sağlayan bir $y \in \mathbb{Z}^k$ olduğunu varsayın:
$$ Q(x - y) < 1 . $$ {#eq:lhmk-near}
$Q$, $\mathbb{Q}$ üzerinde bir $n \geq 1$ tam sayısını temsil ediyorsa $n$'yi $\mathbb{Z}$ üzerinde temsil eder.
:::

Bu lemmaya **Davenport-Cassels lemması** (Davenport-Cassels lemma) denir.

::: proof
*Plan.* Paydası en küçük olan bir rasyonel çözüm ve onun yakınında bir tam sayı noktası alın. İkisinden geçen doğru $Q = n$ yüzeyiyle ikinci bir noktada kesişir. Bu noktanın paydasının daha küçük olduğunu gösteriyoruz.

$B$, $Q(x + y) = Q(x) + 2B(x, y) + Q(y)$ olan çift doğrusal form olsun. $x, y \in \mathbb{Z}^k$ için $2B(x, y)$ sayısı bir tam sayıdır. $t \geq 1$, $Q(x) = t^2n$ olan bir $x \in \mathbb{Z}^k$'nin var olduğu en küçük tam sayı olsun. $t = 1$ olduğunu göstermeliyiz.

@eq:lhmk-near gereğince, $z = \frac1tx - y$ için $Q(z) < 1$ olan bir $y \in \mathbb{Z}^k$ vardır. $z = 0$ ise $\frac1tx = y$, $Q(y) = n$ olan bir tam sayı noktasıdır, dolayısıyla $t = 1$'dir. $z \neq 0$ olsun. O zaman $Q$ pozitif tanımlı olduğundan $0 < Q(z) < 1$'dir. Şu tam sayıları
$$ a = Q(y) - n , \qquad b = 2nt - 2B(x, y) , \qquad t' = at + b , $$ {#eq:lhmk-dc-numbers}
ve $x' = ax + by \in \mathbb{Z}^k$ vektörünü tanımlıyoruz. İki kısa hesap ispatı bitirir. Birincisi,
$$ \begin{aligned} Q(x') &= a^2Q(x) + 2ab\,B(x, y) + b^2Q(y) \\ &= a^2t^2n + ab(2nt - b) + b^2(n + a) = n(at + b)^2 = t'^2n . \end{aligned} $$
İkincisi,
$$ \begin{aligned} tt' &= at^2 + bt = t^2Q(y) - nt^2 + 2nt^2 - 2tB(x, y) \\ &= t^2Q(y) - 2tB(x, y) + Q(x) = t^2\,Q\bigl( \tfrac1tx - y \bigr) = t^2Q(z) . \end{aligned} $$
Demek ki $t' = tQ(z)$ ve $0 < t' < t$'dir. O zaman $x'$ ve $t'$, $t$'nin seçimiyle çelişir.
:::

@fig:lhmk-davenport-cassels bir adımı gösterir.

::: figure fig:lhmk-davenport-cassels {fig=t5-lhmk-davenport-cassels width=0.75}
$x^2 + y^2 = 13$ çemberi üzerindeki adım. $(\frac{18}5, \frac15)$ rasyonel noktası $(4, 0)$ tam sayı noktasının yakınındadır. İki noktadan geçen doğru çemberle yeniden $(-2, 3)$'te kesişir. Payda $5$'ten $1$'e iner.
:::

İspat bir algoritmadır: adımı $t = 1$ oluncaya kadar yineleyin. $Q(z)$ çarpanı, paydanın ne kadar küçüldüğünü söyler.

::: example ex:lhmk-three-squares (19 için iki adım)
$43^2 + 15^2 + 15^2 = 2299 = 11^2 \cdot 19$'dur. Demek ki $\frac1{11}(43, 15, 15)$, $n = 19$ için rasyonel bir çözümdür. En yakın tam sayı noktası, $Q(y) = 18$ olan $y = (4, 1, 1)$'dir. @eq:lhmk-dc-numbers sayıları şunlardır:
$$ a = -1 , \qquad b = 2 \cdot 19 \cdot 11 - 2(172 + 30) = 14 , \qquad t' = -11 + 14 = 3 , $$
ve $x' = -(43, 15, 15) + 14(4, 1, 1) = (13, -1, -1)$'dir. Gerçekten $169 + 1 + 1 = 9 \cdot 19$'dur.

İkinci adımda $\frac13(13, -1, -1)$, $(4, 0, 0)$'ın yakınındadır. Şimdi $a = -3$, $b = 114 - 104 = 10$ ve $t' = -9 + 10 = 1$'dir. Yeni nokta $-3(13, -1, -1) + 10(4, 0, 0) = (1, 3, 3)$'tür ve $1 + 9 + 9 = 19$'dur.
:::

::: proof of=thm:lhmk-three-squares
@prop:sqs-three-squares-obstruction gereğince koşul gereklidir. Yeterli olduğunu gösteriyoruz. $Q = \langle 1, 1, 1 \rangle$ olsun ve $n \geq 1$, $4^a(8b + 7)$ biçiminde olmasın. Önce $Q$'nun $\mathbb{Q}$ üzerinde $n$'yi temsil ettiğini gösteriyoruz. @cor:lhmk-represents gereğince her yere tek tek bakabiliriz.

- $v = \infty$ için bu doğrudur, çünkü $n > 0$'dır.
- Tek sayı olan $p$ için $Q$ formu, @prop:lqfm-unimodular gereğince, izotroptur. Demek ki evrenseldir.
- $p = 2$ için $d(Q) = 1$'dir ve @cor:lqfm-values gereğince $Q$, $-1$'in sınıfında olmayan her sayıyı temsil eder. $4$, $n'$'yü bölmeyecek biçimde $n = 4^an'$ olsun. $n'$ çift sayıysa $n$ bir birimin sınıfında değildir. $n'$ tek sayıysa $n' \not\equiv 7 \pmod 8$'dir, dolayısıyla $-n'$, $8$ modülünde $1$ değildir ve $\mathbb{Q}_2$'de bir kare değildir. İki durumda da $n$, $-1$'in sınıfında değildir.

Şimdi @lem:lhmk-davenport-cassels kullanıyoruz. $Q$ formu pozitif tanımlıdır ve $\mathbb{Z}^3$ üzerindeki değerleri tam sayıdır. $x \in \mathbb{Q}^3$ için, her $i$ için $\lvert x_i - y_i \rvert \leq \frac12$ olan bir $y \in \mathbb{Z}^3$ seçin. O zaman $Q(x - y) \leq \frac34 < 1$'dir. Demek ki $Q$, $\mathbb{Z}$ üzerinde $n$'yi temsil eder.
:::

::: corollary cor:lhmk-triangular (Üç üçgensel sayı) {lean="none: the proof needs the theorem of three squares, which this library has not stated yet"}
Her $n \geq 0$ tam sayısı, $m \geq 0$ olan $\frac{m(m + 1)}2$ üçgensel sayılarından üçünün toplamıdır.
:::

::: proof
$8n + 3$ sayısı üç karenin toplamıdır: $8n + 3 = x^2 + y^2 + z^2$. Bir kare $8$ modülünde $0$, $1$ ya da $4$'tür ve toplam ancak üç karenin üçü de $1$ ise $8$ modülünde $3$'tür. Demek ki $x$, $y$, $z$ tek sayıdır ve onları pozitif alabiliriz. $x = 2k + 1$, $y = 2l + 1$, $z = 2m + 1$ yazıyoruz. O zaman $x^2 = 8 \cdot \frac{k(k + 1)}2 + 1$'dir ve $y$ ile $z$ için de aynısı geçerlidir. Demek ki
$$ n = \frac{k(k + 1)}2 + \frac{l(l + 1)}2 + \frac{m(m + 1)}2 . $$
:::

Gauss 10 Temmuz 1796'da bu teoremi günlüğüne EUREKA sözcüğüyle yazdı. Örneğin $8 \cdot 5 + 3 = 43 = 25 + 9 + 9$ eşitliği $5 = 3 + 1 + 1$'i verir.

Dört kare her zaman yeter. $n = 4^a(8b + 7)$ ise $8b + 6$ üç karenin toplamıdır, dolayısıyla $8b + 7$ dört karenin toplamıdır ve $n$ de öyledir. Bu, Lagrange teoreminin (@thm:sqs-four-squares) ikinci bir ispatıdır.

::: pitfall pit:lhmk-near (Uzaklık koşulu gereklidir)
$x^2 + 11y^2$ formunun değerleri tam sayıdır ve form pozitif tanımlıdır. $\mathbb{Q}$ üzerinde $3$'ü temsil eder, çünkü $3 = \left(\frac12\right)^2 + 11\left(\frac12\right)^2$'dir. $\mathbb{Z}$ üzerinde $3$'ü temsil etmez. @eq:lhmk-near koşulu $x = \left(\frac12, \frac12\right)$ için bozulur: $Q(x - y)$'nin en küçük değeri $3$'tür.
:::

::: check chk:lhmk-three-squares
1. $96$, $112$, $1000$ ve $2023$ sayılarından hangileri üç karenin toplamıdır?
2. $x^2 + y^2 = 2$ üzerindeki $\left(\frac75, \frac15\right)$ ile başlayın ve lemmanın bir adımını yapın.
3. $x^2 + y^2$, $x^2 + 2y^2$, $x^2 + 3y^2$ ve $x^2 + xy + y^2$ formlarından hangileri için @eq:lhmk-near geçerlidir?
:::
