---
title: Alıştırmalar
source: content/A15-finite-group-theory/09-classical-groups/exercises.md
source_hash: "ca9939ea"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:liet-sp62 {level=1}
$\mathrm{Sp}_6(2)$'nin mertebesini hesaplayın. $\mathbb{F}_2^6$ üzerindeki formun kaç tümüyle izotrop düzlemi vardır?
:::

::: exercise exr:liet-lines {level=1}
$B$, $\mathbb{F}_q^4$ üzerinde dejenere olmayan bir alterne form olsun. $(q + 1)(q^2 + 1)$ tane tümüyle izotrop düzlem bulunduğunu ve bunların $q + 1$ tanesinin verilen bir noktayı içerdiğini gösterin.
:::

::: exercise exr:liet-dihedral {level=1}
$\mathrm{O}_2^+(q)$'nun mertebesi $2(q - 1)$ olan bir dihedral grup ve $\mathrm{O}_2^-(q)$'nun mertebesi $2(q + 1)$ olan bir dihedral grup olduğunu gösterin. $\mathrm{O}_2^+(3)$ hangi gruptur? Burada $\mathbb{Z}/2$ ve Klein dörtlü grubu da, mertebeleri 2 ve 4 olan dihedral gruplar sayılır.
:::

::: exercise exr:liet-sp2 {level=1}
1. Matrislerle $\mathrm{Sp}_2(q) = \mathrm{SL}_2(q)$ olduğunu gösterin.
2. $\mathrm{Sp}_{2m}(q)$'nun kaç simplektik transveksiyonu, $\mathrm{SL}_{2m}(q)$'nun kaç transveksiyonu vardır?
:::

::: exercise exr:liet-two-squares {level=2}
$\mathbb{F}_q$'nun her elemanının iki karenin toplamı olduğunu gösterin. $c \ne 0$ için $x^2 + y^2 = c$ olan $(x, y)$ ikililerinin sayısını bulun.
:::

::: exercise exr:liet-zeros {level=2}
$Q$, $V = \mathbb{F}_q^n$ üzerinde, dejenere olabilen bir kuadratik form olsun.

1. $R$, $Q(r) = 0$ olan $r \in V^\perp$'lerin kümesi ve $k = \dim R$ olsun. $Q$'nun sıfırlarının sayısını, dejenere olmayan bir formun sıfırlarının sayısıyla ifade edin.
2. $n = 2m$ olsun ve $Q$, tipi $\varepsilon$ olan, dejenere olmayan bir form olsun. $c \ne 0$ için $Q(v) = c$'nin kaç çözümü vardır?
3. $\mathbb{F}_2^4$ üzerindeki bir kuadratik form için sıfırların sayısı hangi değerleri alabilir?
:::

::: exercise exr:liet-sp-polynomial {level=2}
$M$, $\mathrm{Sp}_{2m}(q)$'nun bir elemanının matrisi olsun ve $\chi(X) = \det(X - M)$ olsun.

1. @thm:liet-sp-generate teoremini kullanmadan $\det M = \pm 1$ olduğunu gösterin. İşaret nerede belirlenir?
2. $\chi(X) = X^{2m}\chi(X^{-1})$ olduğunu gösterin.
3. $q$ tek sayı olsun. $\chi$'nin $-1$ kökünün katlılığının çift sayı olduğunu ve aynısının 1 kökü için de geçerli olduğunu gösterin.
:::

::: exercise exr:liet-rank-three {level=2}
$m \ge 2$ olsun. $\mathrm{Sp}_{2m}(q)$'nun $\mathbb{F}_q^{2m}$'nin noktaları üzerindeki rankının 3 olduğunu gösterin ve bir nokta sabitleyeninin üç yörüngesinin uzunluklarını bulun.
:::

::: exercise exr:liet-hermitian-points {level=2}
$B$, $V = \mathbb{F}_{q^2}^n$ üzerinde dejenere olmayan bir Hermitsel form olsun. $Q(v) = B(v, v)$'nin, $\mathbb{F}_q$ üzerinde $2n$ boyutlu bir uzay olarak $V$ üzerinde bir kuadratik form olduğunu gösterin ve tipini bulun. Buradan $V$'nin izotrop noktalarının sayısını elde edin.
:::

::: exercise exr:liet-psu32 {level=2}
$V = \mathbb{F}_4^3$, dejenere olmayan bir Hermitsel formla alınsın.

1. $V$'nin 9 izotrop noktası ve 12 başka noktası olduğunu, bu 12 noktanın da ikişer ikişer ortogonal noktalardan dört üçlü oluşturduğunu gösterin.
2. $\mathrm{PSU}_3(2)$'nin mertebesinin 72 olduğunu ve çözülebilir olduğunu gösterin.
:::

::: exercise exr:liet-o4minus {level=2}
$\mathrm{O}_4^-(2) \cong S_5$ olduğunu gösterin. İzotrop noktaları kullanın.
:::

::: exercise exr:liet-so3 {level=2}
$q$ tek sayı olsun ve $V$, $\mathbb{F}_q$ üzerindeki, izi 0 olan $2 \times 2$ matrislerin uzayı olsun.

1. Determinantın $V$ üzerinde dejenere olmayan bir kuadratik form olduğunu gösterin. $\mathrm{GL}_2(q)$'nun matrisleriyle eşlemenin, $\mathrm{PGL}_2(q)$'dan $\mathrm{SO}_3(q)$'ya, yani $\mathrm{O}_3(q)$'nun determinantı 1 olan elemanlarının grubuna bir izomorfizma verdiğini gösterin.
2. $\Omega_3(q) \cong \mathrm{PSL}_2(q)$ olduğunu gösterin.
:::

::: exercise exr:liet-omega4 {level=3}
$V$, $a, d \in \mathbb{F}_q$ ve $b \in \mathbb{F}_{q^2}$ olmak üzere $X = \begin{pmatrix} a & b \\ \bar b & d \end{pmatrix}$ matrislerinin kümesi olsun. $g \in \mathrm{SL}_2(q^2)$ olan $X \mapsto gX\bar g^T$ dönüşümlerini kullanarak her $q$ tek sayısı için $\Omega_4^-(q) \cong \mathrm{PSL}_2(q^2)$ olduğunu gösterin. $q$ çift sayı ise ne değişir?
:::

::: exercise exr:liet-sp-forms {level=3}
$B$, $\mathrm{Sp}_{2m}(2)$'nin alterne formu ve $Q$, polar formu $B$ olan bir kuadratik form olsun. $a \in V$ için $Q_a(v) = Q(v) + B(a, v)$ olsun.

1. $Q_a$'ların, polar formu $B$ olan bütün kuadratik formlar olduğunu ve $Q_a$'nın tipinin ancak ve ancak $Q(a) = 0$ ise $Q$'nun tipiyle aynı olduğunu gösterin. Her tipten kaç form vardır?
2. Birden çok form bulunan her tip için $\mathrm{Sp}_{2m}(2)$'nin o tipteki formlar üzerinde 2 kat geçişli olarak etki ettiğini gösterin.
:::

::: exercise exr:liet-s8 {level=3}
$S_8 = \mathrm{O}_6^+(2)$, $E_8$ üzerinde @thm:liet-a8 teoremindeki gibi etki etsin.

1. Sekiz harfin dörder elemanlı iki kümeye bir bölünüşünün sabitleyeninin, 35 bölünüşün tümü üzerindeki yörüngelerini bulun. Bunların hangileri verilenle doğrudaştır?
2. Boyutu 3 olan 30 tümüyle izotrop alt uzay bulunduğunu ve bir transpozisyonun bunların hiçbirini sabit bırakmadığını gösterin.
3. $A_8$'in 15 elemanlı bir küme üzerinde 2 kat geçişli olarak etki ettiğini gösterin.
:::

::: exercise exr:liet-psp43-psu42 {level=3}
1. $\mathrm{PSp}_4(3)$ ile $\mathrm{PSU}_4(2)$'nin mertebelerinin aynı olduğunu gösterin.
2. $\mathrm{PSp}_4(3)$'ün 40 nokta üzerinde ve 40 doğru üzerinde geçişli olarak etki ettiğini gösterin; burada her doğrunun 4 noktası vardır ve her nokta 4 doğru üzerindedir.
3. $\mathbb{F}_4^4$'ün bir ortogonal çatısı, ikişer ikişer ortogonal ve izotrop olmayan dört noktadan oluşan bir kümedir. $\mathrm{PSU}_4(2)$'nin izotrop olmayan 40 nokta üzerinde ve 40 çatı üzerinde, 2. maddedekiyle aynı sayılarla, geçişli olarak etki ettiğini gösterin.
:::

::: exercise exr:liet-ranks {level=4 compute=true}
Küçük $q$ ve $n$ için, dejenere olmayan her formun izometri grubu izotrop noktalar üzerinde etki etsin. Bir nokta sabitleyeninin yörüngelerini hesaplayın. Uzunlukları için formüller bulun ve bunları ispatlayın. Hangi formlar üçten az yörünge verir?
:::

::: exercise exr:liet-lean {level=2 lean=true}
Şunu Lean ile yazın: $B$, değişmeli bir halka üzerindeki bir modül üzerinde alterne bir çift doğrusal form ise $v \mapsto v + cB(a, v)a$ dönüşümü $B$'yi korur. Bunu ispatlayın.
:::

## Konuşalım

- Simplektik gruplar determinantlar üzerine bir koşul gerektirmez, ama üniter gruplar gerektirir. Basitliğin ispatı bunun bedelini nerede öder?
- Hangi ispatlarda karakteristik 2 başka bir akıl yürütme gerektirdi, hangilerinde işleri kolaylaştırdı?
- @fig:liet-opening mertebesi 5 olan bir simetri gösterir. Noktaları, mertebesi 3 olan bir simetri görünecek biçimde çizebilir misiniz?
