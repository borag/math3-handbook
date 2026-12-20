---
title: Alıştırmalar
source: content/A4-rings/11-noetherian-rings/exercises.md
source_hash: "36e3a8d7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:noeth-generators-monomial {level=1}
$F[x, y]$ içinde $I = (x^3 y, x^2 y^2, x y^4, x^5, x^2 y^3)$ olsun.

1. $I$'nın tek terimlilerini $\mathbb{N}^2$ içinde noktalar olarak çizin ve $I$'nın minimal üreteçlerini bulun.
2. $x^4 y + x y^5$ polinomu $I$ içinde midir? Ya $x^4 + x y^5$?
3. $y$'nin bir kuvveti $I$ içinde yer alır mı? Bu, $F[x, y]/I$'nın boyutu hakkında ne söyler?
:::

::: exercise exr:noeth-is-noetherian {level=1}
Hangi halkaların Noether halkası olduğuna karar verin ve her biri için bir gerekçe verin.

1. $\mathbb{Z}[x, y]/(x^2 - y^3)$.
2. Sonsuz sayıda değişkenli $\mathbb{Q}[x_1, x_2, \dots]$.
3. $\mathbb{Z}[\tfrac13, i]$.
4. $\mathbb{F}_2[x]/(x^5)$.
5. $b$ bir tek sayı olmak üzere $a/b$ biçimindeki rasyonel sayıların halkası.
:::

::: exercise exr:noeth-small-varieties {level=1}
$\mathbb{R}^2$ içinde şu afin varyeteleri çizin.

1. $V(x^2 - y^2)$ ve $V(x^2 + y^2)$.
2. $V(xy, x - 1)$ ve $V(xy, x^2 + y^2 - 4)$.
3. $V(y - x^2, y - 1)$ ve $V((y - x^2)(y - 1))$.
:::

::: exercise exr:noeth-fractions {level=2}
$R$, kesirler cismi $K$ olan bir Noether tamlık bölgesi olsun. $S \subseteq R$, $1 \in S$ olan ve $s, t \in S$ için $st \in S$ sağlayan sıfırdan farklı elemanlardan oluşan bir küme olsun. $S^{-1}R \subseteq K$, @def:idom-ring-of-fractions içindeki gibi, $a \in R$ ve $s \in S$ için $a/s$ kesirlerinin halkası olsun.

1. $S^{-1}R$'nin bir $J$ ideali için $J \cap R$'nin $R$'nin bir ideali olduğunu ve $J$'nin, $a \in J \cap R$ ve $s \in S$ olmak üzere $a/s$ kesirlerinin kümesi olduğunu gösterin.
2. $S^{-1}R$'nin Noether halkası olduğu sonucuna varın. Yani $\mathbb{Z}_{(p)}$ ve $\mathbb{Z}[\tfrac1n]$ birer Noether halkasıdır.
:::

::: exercise exr:noeth-minimal-generators {level=2}
$F[x, y]$ içinde $I = (x^3, x^2 y, y^4, x y^3) + (x^2 y^2)$ olsun.

1. $I$'nın minimal üreteçlerini bulun ve merdiveni çizin.
2. Standart tek terimlileri sıralayın ve $F[x, y]/I$'nın boyutunu bulun.
3. $F[x, y]$ içinde dört minimal üreteci olan ve bölüm halkasının boyutu $6$ olan bir tek terimli ideal bulun.
:::

::: exercise exr:noeth-surjective-injective {level=2}
$M$ bir Noether modülü ve $\varphi : M \to M$ örten bir homomorfizma olsun.

1. $\ker \varphi \subseteq \ker \varphi^2 \subseteq \ker \varphi^3 \subseteq \cdots$ olduğunu ve zincirin bir $\ker \varphi^n$ teriminde durduğunu gösterin.
2. $\varphi(m) = 0$ olsun. $m = \varphi^n(m')$ yazın ve $m = 0$ olduğunu gösterin. Yani $\varphi$ bire birdir.
3. $\mathbb{Z}$-modülü $\mathbb{Z}[\tfrac12]/\mathbb{Z}$'nin kendisine giden, bire bir olmayan örten bir homomorfizmasını bulun. Hangi varsayım bozulur?
:::

::: exercise exr:noeth-z-x-squared {level=2}
$R = \mathbb{Z}[x]/(x^2)$ olsun ve $x$'in sınıfını $\varepsilon$ ile yazın.

1. $R$'nin Noether halkası olduğunu iki yoldan gösterin: @cor:noeth-polynomials ile ve $1, \varepsilon$ tabanlı bir $\mathbb{Z}$-modülü olarak @prop:noeth-fg-module ile.
2. $(2, \varepsilon)$ idealinin esas ideal olmadığını gösterin.
3. $(\varepsilon)$ bir asal ideal midir? Bir primer ideal midir?
:::

::: exercise exr:noeth-ideal-of-points {level=2}
$F$ bir cisim olsun.

1. Bir $a \in F^n$ noktası için $I(\{a\}) = (x_1 - a_1, \dots, x_n - a_n)$ olduğunu ve bunun bir maksimal ideal olduğunu gösterin.
2. Her sonlu $X \subseteq F^n$ kümesinin, $V(I(X)) = X$ olacak biçimde bir afin varyete olduğunu gösterin.
3. $V(f, g) = \{ (0, 0), (1, 0), (0, 1) \}$ olacak biçimde $f, g \in \mathbb{R}[x, y]$ polinomlarını bulun.
:::

::: exercise exr:noeth-power-series {level=3}
$R$ bir Noether halkası olsun. Formal kuvvet serilerinin $R[[x]]$ halkasının Noether halkası olduğunu ispatlayın. @thm:noeth-hilbert-basis ispatını izleyin, baş terim yerine en düşük terimi kullanın.

1. $R[[x]]$'in bir $I$ ideali ve $d \geq 0$ için $L_d$, $I$ içinde $a x^d + (\text{daha yüksek terimler})$ biçiminde bir eleman bulunan $a \in R$ elemanlarının ve $0$'ın kümesi olsun. $L_0 \subseteq L_1 \subseteq \cdots$ kümelerinin $R$'nin idealleri olduğunu gösterin ve $N$ ile $f_{d,j}$ elemanlarını ispattaki gibi seçin.
2. $f \in I$ olsun. $f$'nin $0, 1, \dots, N - 1$ dereceli terimlerini sırayla yok etmek için $f_{d,j}$ elemanlarının bileşimlerini çıkarın.
3. $e \geq N$ derecesi için her derecedeki bileşimin katsayıları kuvvet serileri oluşturur. Bunların $R[[x]]$ içinde yakınsadığını ve $f$'nin, $f_{N,j}$ ile $d < N$ için $f_{d,j}$ elemanlarının ürettiği ideal içinde yer aldığını gösterin.
:::

::: exercise exr:noeth-hilbert-contradiction {level=3}
@thm:noeth-hilbert-basis için ikinci bir ispat verin. $I \subseteq R[x]$ idealinin sonlu üreteçli olmadığını varsayın. En küçük dereceli bir $f_1 \in I$ seçin, sonra $I \setminus (f_1, \dots, f_k)$ içinden en küçük dereceli $f_{k+1}$ elemanını seçin.

1. $\deg f_1 \leq \deg f_2 \leq \cdots$ olduğunu gösterin.
2. $a_k$, $f_k$'nin baş katsayısı olsun. $(a_1) \subseteq (a_1, a_2) \subseteq \cdots$ zincirinin durduğunu gösterin. Böylece bir $k$ ve $r_j \in R$ için $a_{k+1} = \sum_{j \leq k} r_j a_j$ olur.
3. $f_{k+1} - \sum_{j \leq k} r_j x^{\deg f_{k+1} - \deg f_j} f_j$ elemanının $f_{k+1}$ seçimiyle çeliştiğini gösterin.
:::

::: exercise exr:noeth-dickson-induction {level=3}
@thm:noeth-dickson teoreminin 2. maddesini halkalar kullanmadan, $n$ üzerinden tümevarımla ispatlayın.

1. Doğal sayıların her sonsuz dizisinin azalmayan bir sonsuz alt dizisi olduğunu gösterin.
2. $\alpha(1), \alpha(2), \dots$, $\mathbb{N}^n$ içinde bir dizi olsun. İlk bileşenleri azalmayan bir alt diziye geçin ve diğer $n - 1$ bileşen için tümevarım varsayımını kullanın.
3. @thm:noeth-dickson teoreminin 1. maddesini 2. maddesinden çıkarın: bir tek terimli idealin sonlu bir üreteç kümesi olmasaydı, $x^{\alpha(k+1)} \notin (x^{\alpha(1)}, \dots, x^{\alpha(k)})$ olacak biçimde $I$'nın $x^{\alpha(1)}, x^{\alpha(2)}, \dots$ tek terimlilerini seçebilirdiniz.
:::

::: exercise exr:noeth-subring-not-noetherian {level=3}
$F$ bir cisim ve $S = F[x, xy, xy^2, xy^3, \dots]$ olsun. Bu, $F[x, y]$'nin $F$ ve $xy^k$ tek terimlileri tarafından üretilen alt halkasıdır.

1. Bir $x^a y^b$ tek terimlisinin ancak ve ancak $a = b = 0$ ya da $a \geq 1$ ise $S$ içinde olduğunu gösterin.
2. $S$ içinde $I_k = (x, xy, \dots, xy^k)$ olsun. $xy^{k+1} \notin I_k$ olduğunu gösterin. Böylece $I_k$ zinciri durmaz.
3. Bir Noether halkasının alt halkasının Noether halkası olması gerekmediği sonucuna varın.
:::

::: exercise exr:noeth-two-decompositions {level=3}
$F[x, y]$ içinde $I = (x^2, xy)$ olsun.

1. $M$, bir $R$ halkasının maksimal ideali ve $k \geq 1$ olsun. $M$'nin her elemanının sınıfının $R/M^k$ içinde nilpotent olduğunu ve $R$'nin $M$ dışındaki her elemanının sınıfının $R/M^k$ içinde tersinir olduğunu gösterin. $M^k$'nin $M$-primer olduğu sonucuna varın.
2. $I = (x) \cap (x^2, y) = (x) \cap (x, y)^2$ olduğunu gösterin. İkisi de radikalleri $(x)$ ve $(x, y)$ olan primer ayrışımlardır.
3. Her $c \in F$ için $I = (x) \cap (x^2, y + cx)$ olduğunu gösterin. Yani $F$ sonsuz ise $I$'nın sonsuz sayıda primer ayrışımı vardır.
:::

::: exercise exr:noeth-hilbert1890 {level=4 source=hilbert1890}
Hilbert taban teoremini formlar, yani homojen polinomlar için ifade etti. $x_1, \dots, x_n$ değişkenlerindeki formların her sonsuz $F_1, F_2, \dots$ dizisinden bir $m$ seçilebilir; öyle ki dizinin her formu, $A_i$ polinomları için $A_1 F_1 + \dots + A_m F_m$ biçimindedir.

1. Bu ifadeyi @cor:noeth-polynomials sonucundan çıkarın.
2. Tersine, Hilbert'in ifadesini her değişken sayısı için kabul edin. Önce, bir form kümesinin ürettiği bir idealin bu formlardan sonlu sayıda tanesi tarafından üretildiğini gösterin. $I$, $F[x_1, \dots, x_n]$'nin bir ideali olsun. Derecesi $d$ olan $f$ için $f^h = x_0^d f(x_1/x_0, \dots, x_n/x_0)$ olsun; bu, $x_0, \dots, x_n$ değişkenlerinde bir formdur. İlk adımı $f \in I$ için $f^h$ formlarına uygulayın, $x_0 = 1$ koyun ve $I$'nın sonlu üreteçli olduğunu gösterin.
3. Hilbert'in ifadesinin sonsuz sayıda değişkenli polinomlar için geçersiz olduğunu gösterin.
:::

::: exercise exr:noeth-noether1921 {level=4 source=noether1921}
Noether, ideal teorisini zincir koşulu üzerine kurdu. Onun @thm:noeth-lasker-noether ispatı, bu bölümdeki gibi indirgenemez ideallerden geçer.

1. Her asal idealin indirgenemez olduğunu gösterin.
2. $\mathbb{Z}$'nin indirgenemez ideallerinin $(0)$ ve $(p^k)$ idealleri olduğunu gösterin. Yani $\mathbb{Z}$ içinde bunlar primer ideallerdir.
3. $F[x, y]$ içinde $(x, y)^2 = (x^2, y) \cap (x, y^2)$ olduğunu gösterin. Yani bir primer ideal indirgenemez olmak zorunda değildir.
:::

::: exercise exr:noeth-lasker1905 {level=4 source=lasker1905}
Lasker, @thm:noeth-lasker-noether ayrışımını polinom halkaları için, Noether'in zincir koşulu olan her halka için yaptığı ispattan on altı yıl önce ispatladı.

1. $F[x, y]$ içinde $(x^2 y, x y^2) = (x) \cap (y) \cap (x^2, y^2)$ olduğunu ve sağdaki her idealin primer olduğunu gösterin.
2. Sağdaki hiçbir idealin dışarıda bırakılamayacağını gösterin.
3. $\mathbb{R}^2$ içinde $V(x^2 y, x y^2)$ kümesini bulun. Varyete, ayrışımın hangi idealini görmez?
:::

::: exercise exr:noeth-compute {level=2 compute=true}
$F[x, y, z]$ içinde $I = (x^4, y^3, z^2, x^2 y^2, xyz, x^3 z, x^2 y^2 z)$ olsun.

1. $I$'nın minimal üreteçlerini bulmak için `MinimalGenerators` kullanın. Hangi üreteci atar ve neden?
2. $F[x, y, z]/I$'nın boyutunu bulmak için `StandardMonomials` kullanın. Standart tek terimlileri, $z$'nin her kuvveti için bir katman olacak biçimde küpler olarak çizin.
3. $y z$ üretecini ekleyin. Kaç standart tek terimli kalır?
:::

## Konuşalım

- Zincir koşulu, halkanın büyüklüğü hakkında hiçbir şey söylemeyen bir sonluluk koşuludur. Sayılamaz sonsuz elemanlı $\mathbb{C}[x, y]$ halkasının bu koşulu neden sağladığını, $\mathbb{F}_2$ üzerinde $F[x_1, x_2, \dots]$ halkasının ise neden sağlamadığını bir arkadaşınızla konuşun.
- Taban teoreminin ispatı, üreteçlerin nasıl bulunacağını söylemez. Bir şeyin var olduğunu gösteren bir ispatın, hiç kimse onu hesaplayamıyorken ne kadar değeri olduğunu tartışın.
- Dickson lemması, içinde halka bulunmayan, vektör dizileri hakkında bir ifadedir. Matematikte ya da bilgisayar biliminde, bir iyi yarı sıralamanın bir sürecin durması gerektiğini gösterdiği başka yerler bulun.
- Primer ayrışım $\mathbb{Z}$ içinde tek türlüdür, $F[x, y]$ içinde tek türlü değildir. Onun hangi kısmının korunduğunu ve $(x^2, xy)$ varyetesinin $(x^2, y)$ idealini neden göremediğini bir arkadaşınıza açıklayın.
