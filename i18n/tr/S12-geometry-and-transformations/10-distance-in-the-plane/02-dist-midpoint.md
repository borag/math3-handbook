---
title: Bir doğru parçasının orta noktası
source: content/S12-geometry-and-transformations/10-distance-in-the-plane/02-dist-midpoint.md
source_hash: "af2da970"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 3'te bir doğru parçasının [[midpoint|orta nokta]]sını cetvel ve pergelle buldunuz (@sec:ruc-bisectors). Koordinat düzleminde ise onu aritmetikle bulabilirsiniz.

## Sayı doğrusunda

Bir sayı doğrusuyla başlayın. 3 ile 11 sayılarının orta noktası 7'dir, çünkü $7 - 3 = 4$ ve $11 - 7 = 4$. 7 sayısı, 3 ile 11'in aritmetik ortalamasıdır: $\frac{3 + 11}{2} = 7$. Aynı biçimde $-5$ ile $1$'in orta noktası $\frac{-5 + 1}{2} = -2$'dir. Herhangi iki $p$ ve $q$ sayısı için $m = \frac{p + q}{2}$ ortalamasının ikisine de uzaklığı $\frac{|q - p|}{2}$'dir.

## Düzlemde

Düzlemde birinci koordinatların ortalamasını ve ikinci koordinatların ortalamasını alın. @fig:dist-midpoint bunun neden orta noktayı verdiğini gösteriyor.

::: figure fig:dist-midpoint {fig=s12-dist-midpoint width=0.55}
$A(1, 1)$, $B(7, 5)$ ve $M(4, 3)$ noktaları. $AKM$ ve $MLB$ dik üçgenlerinin dik kenarları aynı, 3 ve 2'dir. Bu yüzden $AM = MB$.
:::

::: theorem thm:dist-midpoint (Orta nokta formülü)
$A(x_1, y_1)$ noktasından $B(x_2, y_2)$ noktasına çizilen doğru parçasının orta noktası şu noktadır:
$$
M\left(\frac{x_1 + x_2}{2}, \frac{y_1 + y_2}{2}\right) .
$$
:::

::: proof
$d = AB$ yazın. $A$'dan $M$'ye giderken birinci koordinat şu kadar değişir:
$$
\frac{x_1 + x_2}{2} - x_1 = \frac{x_2 - x_1}{2} ,
$$
ikinci koordinat ise $\frac{y_2 - y_1}{2}$ kadar değişir. İki fark da $A$'dan $B$'ye olan farkların yarısıdır. Bu yüzden @thm:dist-formula gereğince
$$
AM = \sqrt{\frac{(x_2 - x_1)^2}{4} + \frac{(y_2 - y_1)^2}{4}} = \frac{1}{2}\sqrt{(x_2 - x_1)^2 + (y_2 - y_1)^2} = \frac{d}{2} .
$$
Aynı biçimde $MB = \frac{d}{2}$ bulunur. Yani $AM = MB$ ve $AM + MB = d = AB$.

Geriye $M$'nin $AB$ doğru parçası üzerinde olduğunu göstermek kalıyor. $M$'nin $AB$ doğrusu üzerinde olmadığını varsayalım. O zaman $AMB$ bir üçgendir ve üçgen eşitsizliği (@thm:ruc-triangle-inequality) $AB < AM + MB$ verir. Bu yanlıştır, çünkü $AM + MB = AB$. $M$'nin $AB$ doğrusu üzerinde ama doğru parçasının dışında olduğunu varsayalım. O zaman $A$ ve $B$ noktalarından biri, $M$ ile diğer nokta arasında kalır. Bu yüzden $AM$ ya da $MB$, $AB$'den daha uzun olur. Bu da yanlıştır, çünkü ikisi de $\frac{d}{2}$'dir. Demek ki $M$, $AB$ doğru parçası üzerindedir ve $AM = MB$ olur: $M$ orta noktadır.
:::

@thm:dist-midpoint içindeki ifadeye **orta nokta formülü** denir. Sözle: orta noktanın birinci koordinatı iki birinci koordinatın ortalaması, ikinci koordinatı da iki ikinci koordinatın ortalamasıdır.

::: example ex:dist-mid-first (Orta nokta ve uzunluk)
$A(1, -2)$ noktasından $B(4, 2)$ noktasına çizilen doğru parçasının orta noktasını ve uzunluğunu bulun.

Çözüm. Orta nokta şudur:
$$
M\left(\frac{1 + 4}{2}, \frac{-2 + 2}{2}\right) = M(2.5, 0) .
$$
@fig:dist-mid-example içinde görüldüğü gibi bu nokta $x$ ekseni üzerindedir. Uzunluk $AB = \sqrt{(4 - 1)^2 + (2 - (-2))^2} = \sqrt{3^2 + 4^2} = \sqrt{25} = 5$ olur.
:::

::: figure fig:dist-mid-example {fig=s12-dist-mid-example width=0.4}
$A(1, -2)$ noktasından $B(4, 2)$ noktasına çizilen doğru parçasının uzunluğu 5'tir ve orta noktası $x$ ekseni üzerindeki $M(2.5, 0)$ noktasıdır.
:::

Orta nokta formülü tersine de işler. Bir ucu ve orta noktayı biliyorsanız öbür ucu bulabilirsiniz.

::: example ex:dist-other-end (Öbür uç)
$AB$ doğru parçasının bir ucu $A(-3, 5)$, orta noktası $M(1, 2)$'dir. $B$ ucunu bulun.

Çözüm. $B(x, y)$ yazın. Orta nokta formülü $\frac{-3 + x}{2} = 1$ ve $\frac{5 + y}{2} = 2$ verir. Buradan $-3 + x = 2$ ve $5 + y = 4$ olur, yani $B = (5, -1)$. Daha kısa bir düşünme yolu da var. $A$'dan $M$'ye 4 sağa ve 3 aşağı gidersiniz. $M$'den $B$'ye aynı yolu bir kez daha gidersiniz: $B = (1 + 4, 2 - 3) = (5, -1)$.
:::

Genel olarak, $A(x_1, y_1)$ bir uç ve $M(m_1, m_2)$ orta nokta ise $B = (2m_1 - x_1, 2m_2 - y_1)$ olur.

::: pitfall pit:dist-mid-subtract (Toplayın, çıkarmayın)
Bir öğrenci $(2, 8)$ ve $(6, 2)$ noktalarının orta noktasını $\left(\frac{6 - 2}{2}, \frac{8 - 2}{2}\right) = (2, 3)$ diye buluyor. Bu, farkların yarısıdır; uzunluğun bir parçasıdır, bir nokta değildir. Orta nokta toplamları kullanır: $\left(\frac{2 + 6}{2}, \frac{8 + 2}{2}\right) = (4, 5)$. Cevabın her iki koordinatta da iki ucun arasında olduğunu kontrol edin.
:::

::: check chk:dist-midpoint
1. $(-4, 7)$ noktasından $(10, -1)$ noktasına çizilen doğru parçasının orta noktasını bulun.
2. $(0.5, 3)$ noktasından $(2, -3)$ noktasına çizilen doğru parçasının orta noktasını bulun.
3. $PQ$ doğru parçasının orta noktası $(0, 0)$ ve $P = (3, -7)$'dir. $Q$'yu bulun.
:::
