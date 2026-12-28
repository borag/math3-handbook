---
title: Örgü grubu
source: content/F14-monoidal-categories/05-braided-categories/03-brcr-braid-group.md
source_hash: "d1eeb603"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$n$ ipli ve çaprazlamalı bir resim, yukarıdan aşağıya okunan bir çaprazlamalar listesidir. İki liste ne zaman aynı ip örgüsünü verir? Yang-Baxter denklemini bir kural olarak alırız, ortak ipi olmayan çaprazlamalar için bir kural ekleriz ve ortaya çıkan grubun nasıl göründüğünü sorarız.

## Üreteçler ve bağıntılar

::: definition def:brcr-braid-group (Örgü grubu)
$n \ge 1$ olsun. $B_n$ **örgü grubu** (braid group), üreteçleri $s_1, \dots, s_{n - 1}$ ve bağıntıları aşağıdakiler olan gruptur:
$$ s_i s_{i + 1} s_i = s_{i + 1} s_i s_{i + 1} \quad (1 \le i \le n - 2) , \qquad s_i s_j = s_j s_i \quad (\lvert i - j \rvert \ge 2) . $$ {#eq:brcr-braid-relations}
Elemanlarına $n$ ipli *ip örgüleri* denir. $B_0 = B_1 = 1$ alırız.
:::

Bir resimde $s_i$ tek bir çaprazlamadır: $i$ numaralı yerdeki ip $i + 1$ numaralı yere gider ve $i + 1$ numaralı yerden $i$ numaralı yere giden ipin üzerindedir. $s_i^{-1}$ tersi, $i$ numaralı yerden gelen ipin altta olduğu çaprazlamadır. Bu cildin bütün morfizmalarında olduğu gibi, $ab$ çarpımı önce $b$, sonra $a$ demektir. Demek ki $b$, $a$'nın üstünde durur ve bir sözcüğün son harfi en yukarıdaki çaprazlamadır. @fig:brcr-generators bağıntıları gösterir.

::: figure fig:brcr-generators {fig=f14-brcr-generators width=0.95}
$B_4$'ün bağıntıları. Solda: düz bir ipin yanında $s_1 s_2 s_1 = s_2 s_1 s_2$, yani Yang-Baxter denklemi. Ortada: $s_2 s_3 s_2 = s_3 s_2 s_3$. Sağda: $s_1 s_3 = s_3 s_1$; ortak ipi olmayan iki çaprazlama iki sıradan herhangi biriyle yapılabilir.
:::

*Uzayda ip örgüleri.* Uzayda, $n$ noktadan bunların altındaki $n$ noktaya birbirine değmeden inen $n$ eğriyle de başlanabilir. Böyle iki sistem, uçlar sabit kalırken ve ipler birbirine değmezken birinden öbürüne götürülebiliyorsa aynıdır. Artin 1925'te bu sınıfların $B_n$ grubunu oluşturduğunu buldu [@artin1925]. Bir ispat [@kasselturaev2008] kaynağında, Bölüm 1'dedir. G5 aynı grupla bir temel grup olarak karşılaşır (@prop:covr-braids). Bizim ispatlarımız yalnızca bağıntıları kullanır.

## Örgü grubundan çıkan dönüşümler

Von Dyck teoremi (@thm:pres-dyck) gereğince, üreteçler için @eq:brcr-braid-relations bağıntılarını sağlayan görüntüler seçersek $B_n$'den çıkan bir homomorfizma elde ederiz. Bunu üç kez yaparız.

::: proposition prop:brcr-first-maps (Üç homomorfizma)
1. $\pi(s_i) = (i \ \ i + 1)$ olan örten bir $\pi \colon B_n \to S_n$ homomorfizması vardır. Bir $b$ ip örgüsünün, üstte $i$ numaralı yerde başlayan ipi altta $\pi(b)(i)$ numaralı yerde biter.
2. Bütün $i$ için $e(s_i) = 1$ olan bir $e \colon B_n \to \mathbb{Z}$ homomorfizması, yani *üs toplamı* vardır. $n = 2$ için bu bir izomorfizmadır.
3. Şu eşitliklerle verilen bir $B_3 \to \operatorname{SL}_2(\mathbb{Z})$ homomorfizması vardır:
$$ s_1 \mapsto P = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix} , \qquad s_2 \mapsto Q = \begin{pmatrix} 1 & 0 \\ -1 & 1 \end{pmatrix} . $$ {#eq:brcr-sl2}

Demek ki $n \ge 3$ için $B_n$ değişmeli değildir ve $s_i$'nin mertebesi sonsuzdur.
:::

::: proof
1. Permütasyonların bileşkesi fonksiyonlar gibi alınır. $(1\ 2)(2\ 3)(1\ 2)$ ve $(2\ 3)(1\ 2)(2\ 3)$ çarpımlarının ikisi de $(1\ 3)$'tür ve aynısı $i$, $i + 1$, $i + 2$ için de geçerlidir. Ayrık çiftlerin yer değiştirmeleri birbiriyle değişmelidir. Demek ki $\pi$ vardır ve @prop:alt-transpositions-generate gereğince örtendir. İpler hakkındaki önerme $s_i$ ve $s_i^{-1}$ için geçerlidir. $ab$ çarpımında bir ip önce $b$'den geçerek $i$'den $\pi(b)(i)$'ye, sonra $a$'dan geçerek $\pi(a)(\pi(b)(i)) = \pi(ab)(i)$'ye gider.

2. Her bağıntının iki tarafında aynı sayıda harf vardır. Demek ki $e$ vardır. $B_2$ grubu $s_1$ ile, bağıntı olmadan üretilir ve $e(s_1^k) = k$ olur.

3. Şunu hesaplarız:
$$ P Q = \begin{pmatrix} 0 & 1 \\ -1 & 1 \end{pmatrix} , \qquad P Q P = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix} = Q P Q . $$ {#eq:brcr-pqp}

$n \ge 3$ için $\pi$'nin görüntüsü $S_n$ değişmeli değildir. $e(s_i^k) = k$ olduğundan $s_i$'nin mertebesi sonsuzdur.
:::

::: example ex:brcr-sl2 (Eksi bire giden bir ip örgüsü)
$PQP$ matrisinin karesi $-1$'dir. @eq:brcr-pqp eşitliğinden $(PQ)^3 = PQP \cdot QPQ = (PQP)^2 = -1$ de elde ederiz. Demek ki $(s_1 s_2)^3$, $-1$'e ve $(s_1 s_2)^6$, 1'e gider. Ama $(s_1 s_2)^6$ aşikâr ip örgüsü değildir, çünkü üs toplamı 12'dir.
:::

::: example ex:brcr-reverse (Üç çarpanı ters sıraya koymak)
@eq:brcr-yang-baxter eşitliğinin iki tarafının resimleri $s_1 s_2 s_1$ ve $s_2 s_1 s_2$'dir; bunlar aynı ip örgüsüdür. Şimdi $C$, $A$'nın önünden geçsin: her iki tarafta $\sigma_{A, C}$'nin yerine $\sigma_{C, A}^{-1}$ koyarız. O zaman ip örgüleri $s_1 s_2^{-1} s_1$ ve $s_2 s_1^{-1} s_2$ olur. İkisinin de üs toplamı 1, permütasyonu $(1\ 3)$'tür. Matrisleri şunlardır:
$$ P Q^{-1} P = \begin{pmatrix} 2 & 3 \\ 1 & 2 \end{pmatrix} \qquad \text{ve} \qquad Q P^{-1} Q = \begin{pmatrix} 2 & -1 \\ -3 & 2 \end{pmatrix} . $$
Demek ki ip örgüleri farklıdır. Her iki resimde de $A$, $B$'nin; $B$, $C$'nin; $C$ de $A$'nın üzerindedir, yani bir döngü vardır.
:::

## Tam burgu

$n$ ipin alt uçlarını bir elinizde tutun ve elinizi bir tam tur döndürün. Her ip yerine geri döner (@fig:brcr-full-twist). Bu ip örgüsü bütün öbürleriyle değişmelidir.

::: proposition prop:brcr-full-twist (Tam burgu)
$n \ge 2$ ve $c = s_1 s_2 \cdots s_{n - 1}$ olsun. $c^n$ *tam burgusu*, $B_n$'nin her elemanı ile değişmelidir. Üs toplamı $n(n - 1)$'dir, dolayısıyla mertebesi sonsuzdur.
:::

::: proof
*Birinci kural: $j \le n - 2$ için $c s_j = s_{j + 1} c$.* $s_j$ harfi $s_{j + 2}, \dots, s_{n - 1}$ ile değişmelidir ve $s_{j + 1}$'e rastlayana kadar sola gidebilir. O zaman $s_j s_{j + 1} s_j = s_{j + 1} s_j s_{j + 1}$ olur ve yeni ilk harf $s_{j + 1}$, $s_1, \dots, s_{j - 1}$ ile değişmeli olduğundan en başa gider.

*İkinci kural: $c^2 s_{n - 1} = s_1 c^2$.* $c' = s_1 \cdots s_{n - 2}$ ve $d = s_2 \cdots s_{n - 1}$ olsun. Demek ki $c = c' s_{n - 1} = s_1 d$. $c'$'nün her harfi için birinci kural $c c' = d c$ verir. Buradan $c^2 = c c' s_{n - 1} = d c s_{n - 1}$ ve $s_1 c^2 = s_1 d \, c s_{n - 1} = c^2 s_{n - 1}$ elde edilir.

*Birlikte.* $s_j$'yi $c^n = c^{j - 1} \cdot c^2 \cdot c^{n - 1 - j}$ içinden sağdan sola taşırız. $s_j$ önce $s_{n - 1}$, sonra $s_1$, sonra yeniden $s_j$ olur. Demek ki her $j$ için $c^n s_j = s_j c^n$ olur. Üs toplamı $n$ çarpı $n - 1$'dir ve 0 değildir.
:::

::: figure fig:brcr-full-twist {fig=f14-brcr-full-twist width=0.85}
Üç ip üzerinde tam burgu, $(s_1 s_2)^3$. Her $s_1 s_2$, sağdaki ipi öbür ikisinin arkasından sola götürür. Altı çaprazlama vardır; her ip çifti için iki tane.
:::

@fig:brcr-full-twist içinde üs toplamı $6$'dır ve $\operatorname{SL}_2(\mathbb{Z})$ içindeki görüntü $-1$'dir. $n = 2$ için tam burgu $s_1^2$'dir, yani @fig:brcr-double-swap içindeki çift çaprazlamadır.

## Artin'in bir serbest grup üzerindeki etkisi

Matrisler bütün ip örgülerini ayırt etmez. Bunu yapan bir homomorfizma var mıdır? Artin, düzlemin yerine bir serbest grup koyarak bir tane buldu.

::: proposition prop:brcr-artin-action (Artin'in etkisi)
$F_n$, $x_1, \dots, x_n$ üzerindeki serbest grup olsun. $B_n$'nin $F_n$ üzerinde otomorfizmalarla, aşağıdaki eşitlikleri sağlayan tam olarak bir etkisi vardır:
$$ s_i \cdot x_i = x_{i + 1} , \qquad s_i \cdot x_{i + 1} = x_{i + 1}^{-1} x_i x_{i + 1} , \qquad s_i \cdot x_j = x_j \quad (j \neq i, \ i + 1) . $$ {#eq:brcr-artin}

1. Her $b$ ip örgüsü $X = x_1 x_2 \cdots x_n$'yi sabit bırakır ve $b \cdot x_i$, $x_{\pi(b)(i)}$'nin bir eşleniğidir.
2. Tam burgu $c^n \cdot x = X^{-1} x X$ ile etki eder.
:::

::: proof
@eq:brcr-artin formülleri bir $F_n \to F_n$ homomorfizması tanımlar. $x_i \mapsto x_i x_{i + 1} x_i^{-1}$ ve $x_{i + 1} \mapsto x_i$ olan homomorfizma bunun tersidir. Demek ki $s_i$ bir otomorfizmayla etki eder. $s_i \cdot (x_i x_{i + 1}) = x_{i + 1} x_{i + 1}^{-1} x_i x_{i + 1} = x_i x_{i + 1}$ olduğundan bu otomorfizma $X$'i sabit bırakır.

Bağıntıları kontrol ederiz. $\lvert i - j \rvert \ge 2$ ise $s_i$ ve $s_j$ farklı üreteçleri değiştirir ve birbiriyle değişmelidir. Öbür bağıntı için $i = 1$ ve $n = 3$ alın, çünkü öbür üreteçler sabit kalır. Önce son harfi uygularız:
$$ \begin{aligned} s_1 s_2 s_1 &\colon & x_1 &\mapsto x_2 \mapsto x_3 \mapsto x_3 , & x_2 &\mapsto x_2^{-1} x_1 x_2 \mapsto x_3^{-1} x_1 x_3 \mapsto x_3^{-1} x_2 x_3 , \\ s_2 s_1 s_2 &\colon & x_1 &\mapsto x_1 \mapsto x_2 \mapsto x_3 , & x_2 &\mapsto x_3 \mapsto x_3 \mapsto x_3^{-1} x_2 x_3 . \end{aligned} $$
İki taraf $x_1$ ve $x_2$ üzerinde aynıdır ve $x_1 x_2 x_3$'ü sabit bırakır. Demek ki $x_3$ üzerinde de aynıdır. @thm:pres-dyck gereğince $B_n$'den $F_n$'nin otomorfizmalarına bir homomorfizma vardır.

1. Her iki önerme $s_i$ ve $s_i^{-1}$ için geçerlidir ve $\pi(ab) = \pi(a) \circ \pi(b)$ olduğundan çarpımlara geçer.

2. $j < n$ için $s_{n - 1}, \dots, s_{j + 1}$ harfleri $x_j$'yi sabit bırakır, sonra $s_j$ onu $x_{j + 1}$'e gönderir ve $s_{j - 1}, \dots, s_1$ harfleri $x_{j + 1}$'i sabit bırakır. Demek ki $c \cdot x_j = x_{j + 1}$ olur. $x_n = (x_1 \cdots x_{n - 1})^{-1} X$ olduğundan ve $c$, $X$'i sabit bıraktığından $c \cdot x_n = (x_2 \cdots x_n)^{-1} X = X^{-1} x_1 X$ elde ederiz. Şimdi $c$'yi $x_j$'ye tekrar tekrar uygulayın. $n - j$ adımdan sonra $x_n$, bir adım daha sonra $X^{-1} x_1 X$, $j - 1$ adım daha sonra $X^{-1} x_j X$ elde ederiz.
:::

Formüller bir resimden gelir. Düzleme yukarıdan bakın; ipler hareket eden noktalardır. $x_i$, $i$ noktasının çevresinde bir ilmek olsun. İki nokta yer değiştirdiğinde, @fig:brcr-artin-action içindeki gibi, ilmekleri önlerinde iterler.

::: figure fig:brcr-artin-action {fig=f14-brcr-artin-action width=0.95}
$s_1$'in üç ilmek üzerindeki etkisi, yukarıdan görünüş. Solda: üç noktanın çevresinde, aşağıdaki bir taban noktasında başlayan $x_1$, $x_2$, $x_3$ ilmekleri. Oklar 1 ve 2 noktalarının yer değiştirmesini gösterir. Soldan gelen nokta önden, yani taban noktasının olduğu taraftan geçer. Sağda: yer değiştirmeden sonraki ilmekler. $x_1$ ilmeği şimdi ikinci yerin çevresinden dolanır. $x_2$ ilmeği birinci yerin çevresinden dolanır, ama önce ikincinin arkasından geçer; dolayısıyla eski ilmekler cinsinden $x_2^{-1} x_1 x_2$'dir.
:::

Artin bu etkinin sadık olduğunu ispatladı: bütün $x \in F_n$ için $b \cdot x = x$ ise $b = 1$ olur [@artin1925]; kesin bir ispatı [@artin1947] kaynağındadır. Başka bir ispat [@kasselturaev2008] kaynağında, Bölüm 1'dedir. Bu sonucu ispatsız ifade ediyoruz ve daha sonra kullanmıyoruz. Sonuç, iki ip örgüsünü karşılaştırmak için bir yöntem verir: her ikisini $x_1, \dots, x_n$'ye uygulayın ve tek olan indirgenmiş kelimeleri karşılaştırın (@thm:pres-reduced-unique). `examples/F14/braids` Go paketi bunu yapar.

::: check chk:brcr-braid-group
1. $\pi(s_1 s_2)$'yi bulun. $s_1 s_2$'nin hangi ipi öbürlerinden hiçbirinin önünde değildir?
2. $s_1^2 \cdot x_1$ ve $s_1^2 \cdot x_2$'yi hesaplayın.
3. Hangi $b \in B_2$ ip örgüleri $b \cdot x_1 = x_1$ eşitliğini sağlar?
:::
