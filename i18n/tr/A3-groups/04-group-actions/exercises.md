---
title: Alıştırmalar
source: content/A3-groups/04-group-actions/exercises.md
source_hash: "efb631d4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:act-orbits-examples {level=1}
Her etki için yörüngeleri ve verilen noktanın sabitleyenini bulun. Grubun sonlu olduğu yerlerde yörünge-sabitleyen teoremini kontrol edin.

1. $S_6$ içinde $g = (1\ 2\ 3)(4\ 5)$ ile üretilen devirli grup, $\{1, \dots, 6\}$ üzerinde etki ediyor; nokta 1.
2. Düzlemin orijin etrafındaki dönmelerinden oluşan grup, $\mathbb{R}^2$ üzerinde etki ediyor; nokta $(1, 0)$.
3. $\mathrm{GL}_2(\mathbb{R})$, $\mathbb{R}^2$ üzerinde $A \cdot v = Av$ ile etki ediyor; nokta $(1, 0)$.
4. $D_4$, karenin dört kenarı üzerinde etki ediyor; üst kenar.
:::

::: exercise exr:act-classes-d4 {level=1}
$D_4$ içinde $C_{D_4}(r)$, $C_{D_4}(r^2)$ ve $C_{D_4}(s)$ merkezleyenlerini bulun. Her birinin indeksinin @ex:act-classes örneğindeki sınıfın büyüklüğüne eşit olduğunu kontrol edin.
:::

::: exercise exr:act-tetrahedron {level=1}
Düzgün bir dörtyüzlünün dönmeler grubunun mertebesini üç yolla bulun: 4 köşe üzerindeki etkisinden, 4 yüz üzerindeki etkisinden ve 6 ayrıt üzerindeki etkisinden. Her seferinde sabitleyeni betimleyin.
:::

::: exercise exr:act-check-action {level=1}
Hangi kuralların grubun küme üzerindeki bir etkisini tanımladığına karar verin.

1. $G$, alt kümelerinin kümesi üzerinde, $g \cdot A = gA = \{ga : a \in A\}$.
2. $G$, kendi üzerinde, $g \cdot x = x g^{-1}$.
3. $(\mathbb{R}, +)$, $\mathbb{R}^2$ üzerinde, $t \cdot (x, y) = (x + t, y)$.
4. $(\mathbb{R}, +)$, $\mathbb{R}^2$ üzerinde, $t \cdot (x, y) = (x + ty, y)$.
5. $\mathbb{R}^{\times}$, $\mathbb{R}$ üzerinde, $a \cdot x = a^2 x$. Bu etki sadık mıdır?
:::

::: exercise exr:act-necklaces-count {level=2}
3 renkli 5 boncuklu kolyeleri ve 3 renkli 6 boncuklu kolyeleri saymak için @eq:act-necklaces eşitliğini kullanın. İlki için cevabı, @ex:act-necklaces örneğinden sonra gelen asal sayılar için verilen akıl yürütmeyle kontrol edin.
:::

::: exercise exr:act-cube-faces {level=2}
Burnside lemmasını ve @ex:act-cube-colourings örneğindeki sınıfları kullanın.

1. Bir küpün yüzlerini, her yüze bir renk gelecek biçimde altı farklı renkle, dönmeler farkı gözetilmeden kaç yolla boyayabilirsiniz?
2. Üç yüzü kırmızı, üç yüzü mavi olarak, dönmeler farkı gözetilmeden kaç yolla boyayabilirsiniz? Desenleri betimleyin.
:::

::: exercise exr:act-normalizers-s4 {level=2}
$S_4$ içinde $\langle (1\ 2\ 3) \rangle$ ve $\langle (1\ 2\ 3\ 4) \rangle$ alt gruplarının normalleyenlerini ve $(1\ 2)$ elemanının merkezleyenini bulun. $\langle (1\ 2\ 3) \rangle$, $\langle (1\ 2\ 3\ 4) \rangle$ ve $\langle (1\ 2) \rangle$ alt gruplarının her birinin eşleniklerini saymak için @prop:act-class-size önermesini kullanın ve sayıları @fig:act-classes-s4 içindeki resimle karşılaştırın.
:::

::: exercise exr:act-order-p-cubed {level=2}
$p$ asal olmak üzere, $G$ mertebesi $p^3$ olan ve değişmeli olmayan bir grup olsun.

1. $|Z(G)| = p$ olduğunu gösterin.
2. $G/Z(G)$ grubunun değişmeli olduğunu ve devirli olmadığını gösterin. $G/Z(G) \cong \mathbb{Z}/p \times \mathbb{Z}/p$ olduğu sonucuna varın.
3. Her iki iddiayı $D_4$ ve $Q_8$ için kontrol edin.
:::

::: exercise exr:act-heisenberg {level=2}
$p$ bir asal olsun ve $H$, çarpma işlemi altında
$$ \begin{pmatrix} 1 & a & c \\ 0 & 1 & b \\ 0 & 0 & 1 \end{pmatrix} , \qquad a, b, c \in \mathbb{Z}/p , $$
matrislerinin grubu olsun.

1. $|H| = p^3$ olduğunu ve $H$ grubunun değişmeli olmadığını gösterin.
2. Merkezin $a = b = 0$ olan matrislerden oluştuğunu gösterin.
3. Merkezin dışındaki her sınıfın $p$ elemanı olduğunu gösterin ve sınıf denklemini yazın.
4. $p = 2$ için sonucu $D_4$ grubunun sınıf denklemiyle karşılaştırın.
:::

::: exercise exr:act-cube-axes-s3 {level=2}
Bir küpün dönmeleri, üç yüz eksenini, yani karşılıklı yüzlerin merkezlerinden geçen doğruları permüte eder. Bu, dönmeler grubundan $S_3$ grubuna bir homomorfizma verir.

1. Bu homomorfizmanın örten olduğunu gösterin.
2. Çekirdeğinin dört elemanı olduğunu gösterin ve bu elemanları adlandırın.
3. Sonucu @ex:act-cube-s4 örneğinin yardımıyla $S_4$ içinde okuyun: çekirdek, $S_4$ grubunun hangi normal alt grubudur ve $S_3$ hangi bölümdür?
:::

::: exercise exr:act-necklaces-compute {level=2 compute=true}
@alg:act-burnside algoritmasının paketini kullanın.

1. $n \leq 12$ için 2 renkli $n$ boncuklu kolyeleri `CountOrbits` ve `Induced` ile sayın ve @eq:act-necklaces ile karşılaştırın.
2. Bilezik, ayrıca ters çevirebileceğiniz bir kolyedir, bu yüzden grup $D_n$ olur. 2 renkli 6 boncuklu bilezikleri sayın. @fig:act-necklaces içindeki resimdeki hangi iki kolye tek bir bilezik olur?
:::

::: exercise exr:act-smallest-prime-proof {level=3}
@cor:act-smallest-prime-index sonucunu ispatlayın. $H$ alt grubunun indeksi $p$ olsun ve $K$, @prop:act-coset-action önermesindeki gibi $G$ grubunun $H$ alt grubunun $p$ yan kümesi üzerindeki etkisinin çekirdeği olsun.

1. $[G : K] = p \, [H : K]$ olduğunu ve $[G : K]$ sayısının $p!$ sayısını böldüğünü gösterin.
2. $[H : K]$ sayısının $(p - 1)!$ sayısını böldüğünü ve $[H : K]$ sayısının her asal çarpanının $|G|$ sayısını böldüğünü gösterin.
3. $[H : K] = 1$ olduğu, yani $H = K$ alt grubunun normal olduğu sonucuna varın.
:::

::: exercise exr:act-index-two-odd {level=3}
$|G| = 2m$ olsun ve $m$ tek sayı olsun.

1. Cauchy teoremine göre $G$ grubunun mertebesi 2 olan bir $t$ elemanı vardır. $G$ grubunun kendi üzerindeki soldan çarpma etkisinde $t$ elemanının $m$ tane ayrık transpozisyonun çarpımı olarak etki ettiğini gösterin.
2. $G$ grubunun indeksi 2 olan bir normal alt grubu olduğunu göstermek için işareti (@def:permutation-sign) kullanın.
3. $m > 1$ tek sayı olmak üzere mertebesi $2m$ olan hiçbir grubun basit olmadığı sonucuna varın ve iddiayı $D_5$ için kontrol edin.
:::

::: exercise exr:act-cauchy-count {level=3}
$p$, $|G|$ sayısını bölen bir asal olsun. $G$ içindeki mertebesi $p$ olan elemanların sayısının $p$ modülünde $-1$ ile denk olduğunu göstermek için @thm:act-cauchy ispatını kullanın. Sonra mertebesi $p$ olan alt grupların sayısının $p$ modülünde $1$ ile denk olduğunu gösterin. Her iki sayıyı $S_4$ ve $p = 2, 3$ için kontrol edin.
:::

::: exercise exr:act-union-conjugates {level=3}
$H$, $H \neq G$ olacak biçimde sonlu bir $G$ grubunun alt grubu olsun. $gHg^{-1}$ eşleniklerinin birleşiminin $G$ grubunun tamamı olmadığını gösterin. Birleşimin elemanlarını @prop:act-class-size önermesini kullanarak sayın.
:::

::: exercise exr:act-stabilizer-conjugate {level=3}
$G$, $X$ üzerinde etki etsin, $x \in X$ ve $g \in G$ olsun.

1. $G_{g \cdot x} = g G_x g^{-1}$ olduğunu gösterin. Bu, @prop:act-stabilizer-subgroup önermesinin 2. maddesidir.
2. $X^{hgh^{-1}} = h \cdot X^g$ olduğunu gösterin; böylece eşlenik elemanların sabit nokta sayıları aynıdır.
3. Etki geçişli olsun ve $N$ çekirdek olsun. $N$ çekirdeğinin $G_x$ alt grubunun eşleniklerinin kesişimi olduğunu gösterin.
:::

::: exercise exr:act-polya {level=4 source=polya1937}
$G$, $n$ hücreden oluşan sonlu bir $C$ kümesi üzerinde etki etsin. $g \in G$ için $c_i(g)$, $g$ elemanının $C$ üzerindeki $i$ uzunluklu devirlerinin sayısı olsun. $G$ grubunun devir indeksi şu polinomdur:
$$ Z_G(x_1, \dots, x_n) = \frac{1}{|G|} \sum_{g \in G} x_1^{c_1(g)} x_2^{c_2(g)} \cdots x_n^{c_n(g)} . $$

1. $C$ kümesinin $k$ renkle $G$ farkı gözetilmeden boyanış sayısının $Z_G(k, k, \dots, k)$ olduğunu gösterin.
2. Bir küpün yüzleri üzerinde etki eden dönmelerin devir indeksini bulun.
3. $x_i = r^i + b^i$ yerine koyun ve $r^3 b^3$ teriminin katsayısını bulun. @exr:act-cube-faces alıştırmasıyla karşılaştırın.
4. 3\. maddedeki yerine koymanın, dönmeler farkı gözetilmeden, verilen sayıda kırmızı yüzü olan boyanışları saydığını ispatlayın. Burnside lemmasını tam olarak $j$ kırmızı yüzü olan boyanışlar kümesine uygulayın.
:::

::: exercise exr:act-commuting-probability {level=4 source=gustafson1973}
Sonlu bir $G$ grubundan $x$ ve $y$ elemanlarını rastgele, bağımsız ve düzgün biçimde seçin. $k$, $G$ grubunun eşlenik sınıflarının sayısı olsun.

1. $xy = yx$ olan ikililerin sayısının $\sum_x |C_G(x)| = k \, |G|$ olduğunu gösterin. $G$ grubunun kendi üzerindeki eşleme etkisi için Burnside lemmasını kullanın.
2. $G$ değişmeli olmasın. @exr:hom-center-cyclic-quotient alıştırmasını kullanarak $|Z(G)| \leq |G|/4$ olduğunu gösterin.
3. $k \leq |Z(G)| + (|G| - |Z(G)|)/2$ olduğunu gösterin ve $x$ ile $y$ elemanlarının değişmeli olma olasılığının en çok $5/8$ olduğu sonucuna varın.
4. $D_4$ ve $Q_8$ gruplarının $5/8$ sınırına ulaştığını gösterin ve $S_3$ ile $S_4$ için olasılığı bulun.
:::
