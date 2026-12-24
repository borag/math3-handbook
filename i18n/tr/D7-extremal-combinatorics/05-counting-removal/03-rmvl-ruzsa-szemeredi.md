---
title: Ruzsa ve Szemerédi teoremi
source: content/D7-extremal-combinatorics/05-counting-removal/03-rmvl-ruzsa-szemeredi.md
source_hash: "a7f71914"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Artık baştaki soruyu yanıtlayabiliriz. Altı nokta koşulunu sağlayan bir sistemde en çok $o(n^2)$ üçlü vardır.

::: theorem thm:rmvl-ruzsa-szemeredi (Ruzsa ve Szemerédi)
Her $\varepsilon > 0$ için öyle bir $n_0$ vardır ki $f(n; 6, 3) \le \varepsilon n^2$ eşitsizliği bütün $n \ge n_0$ için sağlanır. Başka bir deyişle $f(n; 6, 3) = o(n^2)$ olur.
:::

Bu teoreme **Ruzsa-Szemerédi teoremi** (Ruzsa-Szemerédi theorem) denir; $(6, 3)$ teoremi adı da kullanılır. Düşünce şudur. Üçlülerin çizgesinde en çok $n^2$ üçgen vardır ve bu, $n^3$ ile karşılaştırıldığında azdır. Ama bu üçgenlerin ortak ayrıtı yoktur, bu yüzden her biri kendine ait bir silme gerektirir.

::: proof
$S$, $n$ nokta üzerinde altı nokta koşulunu sağlayan bir üçlüler kümesi olsun. @lem:rmvl-linear gereğince bu kümenin $t \ge \lvert S \rvert - \frac{n}{4}$ üçlüsü olan doğrusal bir $S'$ alt kümesi vardır. $G$, $S'$ kümesindeki üçlülerin çizgesi olsun. @prop:rmvl-triangles gereğince bu çizgenin üçgenleri $S'$ kümesinin $t$ üçlüsüdür ve bunların hiçbir ikisinin ortak ayrıtı yoktur. Dolayısıyla $3t \le \binom{n}{2}$ olur ve bütün üçgenleri yok etmek için $G$ çizgesinden en az $t$ ayrıt silinmelidir.

$\delta$, @thm:rmvl-triangle-removal teoreminin $\frac{\varepsilon}{2}$ için verdiği sayı olsun. $n \ge \frac{1}{\delta}$ ise $G$ çizgesinde $t \le \frac{n^2}{6} \le \delta n^3$ üçgen vardır. Dolayısıyla en çok $\frac{\varepsilon}{2} n^2$ silme yeterlidir ve $t \le \frac{\varepsilon}{2} n^2$ olur. $n \ge \frac{1}{\varepsilon}$ için ayrıca $\frac{n}{4} \le \frac{\varepsilon}{2} n^2$ olur. Dolayısıyla $\lvert S \rvert \le \varepsilon n^2$ eşitsizliği $n \ge n_0 = \max\left( \frac{1}{\delta}, \frac{1}{\varepsilon} \right)$ için sağlanır.
:::

## Alt sınır

$o(n^2)$ sınırı ne kadar iyidir? $r_3(n)$, $\{1, \dots, n\}$ kümesinin aritmetik dizi oluşturan üç terim içermeyen en büyük alt kümesinin büyüklüğü olsun. Buna göre $r_3(9) = 5$ olur; örneğin $\{1, 2, 6, 8, 9\}$ kümesi bunu gösterir. $\{1, \dots, a + b\}$ kümesini ilk $a$ sayıya ve son $b$ sayıya ayırırsak şunu görürüz:
$$ r_3(a + b) \le r_3(a) + r_3(b) . $$ {#eq:rmvl-subadditive}

::: proposition prop:rmvl-lower (Aritmetik dizilerden bir alt sınır)
Bütün $n \ge 3$ için $f(n; 6, 3) \ge \dfrac{n \, r_3(n)}{64}$ olur.
:::

::: proof
$m$, $3m \le n$ koşulunu sağlayan en büyük tek sayı olsun. O hâlde $n < 3(m + 2)$, dolayısıyla $n \le 3m + 5 \le 8m$ olur. $q = \frac{m+1}{2}$ olsun ve $A \subseteq \{1, \dots, q\}$, $r_3(q)$ elemanlı ve aritmetik dizi oluşturan üç terim içermeyen bir küme olsun.

$A$ kümesi $m$ modülüne göre de aritmetik dizi içermez. $x, y, z \in A$ için hem $x + y$ hem de $2z$, 2 ile $m + 1$ arasındadır. Farkları $m$'den küçüktür. Dolayısıyla $x + y \equiv 2z \pmod m$ denkliği $x + y = 2z$ denklemini verir ve buradan $x = y = z$ çıkar. @prop:rmvl-construction gereğince $3m \le n$ nokta üzerinde altı nokta koşulunu sağlayan $m \, r_3(q)$ üçlü vardır. $n \le 3m + 5 \le 8q$ olduğundan @eq:rmvl-subadditive eşitsizliği $r_3(n) \le 8 \, r_3(q)$ verir. Dolayısıyla üçlülerin sayısı en az $\frac{n}{8} \cdot \frac{r_3(n)}{8}$ olur.
:::

İki sonuç birlikte $\frac{n \, r_3(n)}{64} \le o(n^2)$ olduğunu, dolayısıyla $r_3(n) = o(n)$ olduğunu söyler. Bu, K. F. Roth'un 1953 tarihli bir teoremidir [@roth1953]. Onu çizgelerdeki üçgenlerle ispatladık. @sec:rmvl-corners kısmında onu ikinci kez, düzlemdeki noktalar üzerine bir teoremden elde ederiz.

$r_3(n)$ ne kadar büyüktür? 1946'da F. A. Behrend aritmetik dizi içermeyen büyük kümeler kurdu [@behrend1946]. Öyle bir $c > 0$ sabiti vardır ki şu sağlanır:
$$ r_3(n) \ge n \, e^{-c \sqrt{\log n}} \quad \text{her sayı için: } n \ge 1 . $$ {#eq:rmvl-behrend}
Bunu ispatsız ifade ediyoruz, çünkü Behrend kümelerinin yeri D8'dir. $e^{c \sqrt{\log n}}$ fonksiyonu, $\gamma > 0$ olan her $n^{\gamma}$ kuvvetinden daha yavaş büyür. Dolayısıyla $f(n; 6, 3) \ge n^{2 - \gamma}$ eşitsizliği her sabit $\gamma > 0$ ve bütün büyük $n$ için sağlanır ve $f(n; 6, 3)$'ün gerçek mertebesi $n$'nin bir kuvveti değildir.

::: example ex:rmvl-power ($\varepsilon$'un hiçbir kuvveti çıkarma için yeterli değildir)
Behrend kümeleri ayrıca @thm:rmvl-triangle-removal içindeki $\delta$'nın $\varepsilon$'un bir kuvveti olamayacağını gösterir. $\delta = \varepsilon^C$ seçiminin en az bir $C \ge 1$ ve bütün küçük $\varepsilon$ için işe yaradığını varsayalım. $m$ büyük bir tek sayı olsun. @prop:rmvl-lower önermesinin ispatı ve @eq:rmvl-behrend gereğince $n = 3m$ köşe üzerinde, $t \ge n^{2 - \gamma}$ tane ayrıt ayrık üçgeni olan ve başka üçgeni olmayan bir çizge vardır. $\gamma = \frac{1}{2C}$ ve $\varepsilon = \frac{1}{2} n^{-\gamma}$ alalım. Bu çizge $t > \varepsilon n^2$ silme gerektirir. Ama en çok $n^2$ üçgeni vardır ve büyük $n$ için şu sağlanır:
$$ \varepsilon^C n^3 = 2^{-C} \, n^{3 - 1/2} > n^2 $$
Dolayısıyla teorem $\varepsilon n^2$ silmenin yetmesini sağlardı; bu bir çelişkidir.
:::

$f(n; 6, 3)$ için bilinen en iyi üst sınırlar çıkarma lemmasındaki en iyi sınırlardan gelir ve alt sınırdan uzaktır. D. Conlon ve J. Fox'un derleme makalesi bilinenleri anlatır [@conlonfox2013].

::: pitfall pit:rmvl-six (Altı nokta, yedi değil)
6 ve 3 sayıları önemlidir. Yalnızca 4 noktanın 2 üçlü içermesini yasaklarsak iki üçlünün en çok bir ortak noktası olur ve yaklaşık $\frac{n^2}{6}$ üçlüden oluşan sistemler vardır (Steiner üçlü sistemleri). 7 noktanın 4 üçlü içermesini yasaklarsak üçlü sayısının $o(n^2)$ olmak zorunda olup olmadığını kimse bilmiyor. @exr:rmvl-seven-four bir alt sınır verir.
:::

::: check chk:rmvl-ruzsa-szemeredi
1. @thm:rmvl-ruzsa-szemeredi teoreminin ispatında $G$ neden en az $t$ silme gerektirir?
2. @prop:rmvl-lower önermesindeki alt sınırı $n = 9$ için hesaplayın. Onu $f(9; 6, 3) = 6$ ile karşılaştırın.
3. $r_3(n) \le \frac{2n + 2}{3}$ eşitsizliğini $r_3(3) = 2$ ve @eq:rmvl-subadditive kullanarak gösterin.
:::
