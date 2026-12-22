---
title: "Cohen teoremi"
source: content/A7-commutative-algebra/03-noetherian-artinian/03-nart-cohen.md
source_hash: "f23ee8b7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir halkanın Noether halkası olduğunu göstermek için her idealin sonlu sayıda üretecini bulmamız gerekir. Cohen, asalların yettiğini ispatladı [@cohen1950]. Fikir, kötü idealler arasında olabildiğince büyük olan bir ideale bakmak ve onun asal olmak zorunda olduğunu göstermektir.

::: theorem thm:nart-cohen (Cohen teoremi)
Bir $A$ halkası ancak ve ancak $A$'nın her asal ideali sonlu üreteçli ise Noether halkasıdır.
:::

::: proof
Bir yön tanım gereği geçerlidir. Öteki yön için $A$'nın Noether halkası olmadığını, dolayısıyla sonlu üreteçli olmayan ideallerin $\Sigma$ kümesinin boş olmadığını varsayalım. $\Sigma$ içinde iki adımda bir asal buluyoruz; ayrıntılar @exr:nart-cohen alıştırmasındadır.

Birincisi, $\Sigma$'nın bir maksimal elemanı vardır. $(I_j)$, $\Sigma$ içinde bir zincir ve $I = \bigcup_j I_j$ olsun. $I$'nın $c_1, \dots, c_m$ üreteçleri olsaydı hepsi bir $I_j$'nin içinde olurdu ve o zaman $I_j = I$ sonlu üreteçli olurdu. Demek ki $I \in \Sigma$ ve Zorn lemması $\Sigma$'nın bir $P$ maksimal elemanını verir.

İkincisi, $P$ asaldır. $P$ has idealdir, çünkü $A = (1)$ sonlu üreteçlidir, dolayısıyla $\Sigma$ içinde değildir. $a, b \notin P$ ve $ab \in P$ olduğunu varsayalım. $P + (a)$ ideali $P$'den büyüktür, dolayısıyla sonlu sayıda üreteci vardır; bunlar $p_1, \dots, p_n \in P$ ve $a$ olsun. $(P : a) = \{ x \in A : xa \in P \}$ ideali $P$'yi ve $b$'yi içerir, dolayısıyla onun da sonlu sayıda üreteci vardır. O zaman
$$ P = (p_1, \dots, p_n) + a \, (P : a) , $$ {#eq:nart-cohen}
olur ve sağ tarafın sonlu sayıda üreteci vardır; bu bir çelişkidir.
:::

::: lean thm:nart-cohen
:::

@fig:nart-cohen ilk adımı $k[x_1, x_2, \dots]$ içinde gösterir. Çift numaralı değişkenlerin $J_1$ ideali sonlu üreteçli değildir ve tek numaralı değişkenleri birer birer eklemek böyle ideallerin artan bir zincirini verir. Zincirin birleşimi $\mathfrak{m} = (x_1, x_2, \dots)$'dir ve onun da sonlu bir üreteç kümesi yoktur. Burada $\mathfrak{m}$ bütün has idealler arasında maksimaldir ve teoremin öngördüğü gibi sonlu üreteçli olmayan bir asaldır.

::: figure fig:nart-cohen {fig=a7-nart-cohen width=0.95}
$k[x_1, x_2, \dots]$ halkasının sonlu üreteçli olmayan ideallerinin artan bir zinciri. Dolu bir nokta, değişkenin o satırın idealinde olduğu anlamına gelir. $J_1$ satırı çift numaralı değişkenleri içerir ve her satır tek numaralı değişkenlerden bir tanesini ekler. Zincirin $\mathfrak{m}$ birleşimi her değişkeni içerir.
:::

Aynı iki adım esas idealler için de işe yarar. Esas olmayan ideallerden oluşan bir zincirin birleşimi, yukarıdaki argüman $m = 1$ ile uygulandığında, esas değildir. İkinci adımda küçük bir değişiklik vardır.

::: proposition prop:nart-principal-primes (Esas asallar)
$A$'nın her asal ideali esas ise $A$'nın her ideali esastır.
:::

::: proof
Bunun doğru olmadığını varsayalım ve $P$, yukarıdaki gibi Zorn lemması gereğince, esas olmayan idealler arasında maksimal olsun. O zaman $P \neq A$ olur. $P$'nin asal olduğunu gösteriyoruz; bu, varsayımla çelişir. $a, b \notin P$ ve $ab \in P$ olduğunu varsayalım. $P + (a)$ ideali $P$'den büyüktür, dolayısıyla $P + (a) = (c)$ olur. $J = (P : c)$ olsun. $p \in P$ olmak üzere $c = p + ra$ yazın; o zaman $bc = bp + rab \in P$ olur, dolayısıyla $J$, $P$'yi ve $b$'yi içerir. Demek ki $J$, $P$'den büyüktür ve $J = (d)$ olur. $P = cJ$ olduğunu ileri sürüyoruz. Burada $J$'nin tanımı gereği $cJ \subseteq P$ olur. $x \in P \subseteq (c)$ ise $yc \in P$ olmak üzere $x = yc$ olur, dolayısıyla $y \in J$ ve $x \in cJ$ olur. Demek ki $P = (cd)$ esastır; bu bir çelişkidir. Dolayısıyla $P$ asaldır.
:::

::: lean prop:nart-principal-primes
:::

Demek ki her asalı esas olan bir tamlık bölgesi bir esas ideal bölgesidir. $k[x, y]$ içinde test $(x, y)$ asalında başarısız olur. $(x, y) = (f)$ ise $f$, $x$'i ve $y$'yi böler, dolayısıyla $f$ tersinirdir; oysa $(x, y)$ has idealdir.

::: check chk:nart-cohen
1. @thm:nart-cohen ispatında $(P : a)$ neden $P$'yi içerir?
2. $k[x_1, x_2, \dots]$ halkasının $J_1 = (x_2, x_4, x_6, \dots)$ idealinin sonlu üreteçli olmadığını gösterin.
3. $\mathbb{Z}[x]$'in esas olmayan bir asalını bulun.
:::
