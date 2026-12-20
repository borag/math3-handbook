---
title: Halka homomorfizmaları
source: content/A4-rings/01-rings-ideals/05-rng-homomorphisms.md
source_hash: "676d28dd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$5$ modülünde indirgeme her tam sayıyı kendi kalan sınıfına götürür ve iki işleme de saygı gösterir: toplamın kalanı kalanların toplamıdır, çarpım için de aynısı geçerlidir. A3, tek bir işleme saygı gösteren dönüşüme [[group-homomorphism|homomorfizma]] demişti. İki halka arasındaki bir dönüşüm ise her iki işleme ve birim elemana saygı göstermelidir.

## Tanım

::: definition def:rng-homomorphism (Halka homomorfizması)
$R$ ve $S$ iki halka olsun. Her $a, b \in R$ için şu koşulları sağlayan bir $\varphi : R \to S$ dönüşümüne **halka homomorfizması** (ring homomorphism) denir:
$$ \varphi(a + b) = \varphi(a) + \varphi(b), \qquad \varphi(ab) = \varphi(a)\varphi(b), \qquad \varphi(1) = 1 . $$
:::

::: lean def:rng-homomorphism
:::

Birinci kural, $\varphi$'nin toplamsal gruplar arasında bir homomorfizma olduğunu söyler. Bu yüzden A3'e göre (@def:hom-homomorphism) $\varphi(0) = 0$ ve $\varphi(-a) = -\varphi(a)$ olur. Üçüncü kural, ilk ikisinden çıkmaz. $\mathbb{Z} \to \mathbb{Z} \times \mathbb{Z}$, $a \mapsto (a, 0)$ dönüşümü toplama ve çarpmaya saygı gösterir, ama $1$'i $(1, 0)$'a götürür ve bu, birim eleman $(1, 1)$ değildir. Bu dönüşümü halka homomorfizması saymayız.

Bir halka homomorfizması tersinir elemanları tersinir elemanlara götürür: $ab = 1$ ise $\varphi(a)\varphi(b) = \varphi(1) = 1$ olur. Böylece $\varphi$, $R^{\times} \to S^{\times}$ biçiminde bir grup homomorfizmasına kısıtlanır.

## Örnekler

::: example ex:rng-homomorphisms (Halka homomorfizmaları)
1. $\mathbb{Z} \to \mathbb{Z}/n$, $a \mapsto a \bmod n$ indirgemesi, @prop:pc-congruence-arithmetic gereğince bir halka homomorfizmasıdır. @fig:rng-reduction içindeki resim, $n = 5$ için tam sayı doğrusunu beş noktalı bir çemberin etrafına sarar.
2. $R$ değişmeli bir halka ve $c \in R$ olsun. $c$'de değerlendirme, $R[x] \to R$, $f \mapsto f(c)$ dönüşümüdür. Bu bir halka homomorfizmasıdır, çünkü $(f + g)(c) = f(c) + g(c)$ ve $(fg)(c) = f(c)g(c)$ olur. İkinci kural, $R$'de $ab = ba$ özelliğini kullanır. @fig:rng-evaluation içindeki resim, gerçek polinomlar üzerinde $2$'de değerlendirmeyi gösterir.
3. Karmaşık eşlenik alma, $\mathbb{C} \to \mathbb{C}$, $z \mapsto \bar z$, bir halka homomorfizmasıdır: $\overline{z + w} = \bar z + \bar w$ ve $\overline{zw} = \bar z \bar w$. Bu dönüşüm $\mathbb{Z}[i]$'yi kendi içine götürür.
4. Bir alt halkanın $S \to R$ içerme dönüşümü bir halka homomorfizmasıdır.
5. $\mathbb{Z}[i] \to \mathbb{Z}/5$, $a + bi \mapsto a + 2b \bmod 5$ dönüşümü bir halka homomorfizmasıdır. Toplamlara saygı gösterir. Çarpımlar için $(a + bi)(c + di) = (ac - bd) + (ad + bc)i$ ifadesi $ac - bd + 2(ad + bc)$'ye gider ve $(a + 2b)(c + 2d) = ac + 2(ad + bc) + 4bd$ olur. İkisi $5$ modülünde eşittir, çünkü $4bd \equiv -bd$ olur. Bunun nedeni, $\mathbb{Z}/5$'te $2^2 = 4 = -1$ olmasıdır; yani $2$, $i$'nin rolünü oynar.
6. Determinant, $M_n(\mathbb{R}) \to \mathbb{R}$, çarpımlara ve birim elemana saygı gösterir, ama $n \geq 2$ için toplamlara saygı göstermez: $\det(I_2 + I_2) = 4$ iken $\det I_2 + \det I_2 = 2$ olur. Dolayısıyla bir halka homomorfizması değildir.
:::

::: figure fig:rng-reduction {fig=a4-rng-reduction width=0.55}
$\mathbb{Z} \to \mathbb{Z}/5$ indirgemesi bir sarma olarak. $0, 1, \dots, 19$ tam sayıları, her beş tam sayıda bir kez dönen bir sarmal üzerinde yer alır. Merkezden çıkan her ışın bir kalan sınıfını dış çember üzerindeki $\bar 0, \bar 1, \dots, \bar 4$ noktalarından birine taşır. Yukarı doğru ışın üzerindeki $0, 5, 10, 15$ tam sayılarının hepsi $\bar 0$'a gider ve resimde çekirdeğin tam sayıları bunlardır.
:::

::: figure fig:rng-evaluation {fig=a4-rng-evaluation width=0.8}
Gerçek polinomlar üzerinde $2$'de değerlendirme. Kalın eğriler $x - 2$, $x^2 - 4$ ve $(x - 2)(x^2 - 1)$ fonksiyonlarının grafikleridir ve hepsi daire içine alınmış $(2, 0)$ noktasından geçer: bu polinomlar çekirdekte yer alır. $x^2 + 1$ ve $x$ için çizilen ince eğriler kesikli $x = 2$ doğrusuyla $5$ ve $2$ yüksekliklerinde kesişir; bu yükseklikler onların görüntüleridir.
:::

## Tam sayılardan çıkan homomorfizmalar

Tam sayıların halkalar arasında özel bir yeri vardır. Her $R$ halkası için $\mathbb{Z}$'yi $R$'ye götürmenin tek bir yolu vardır.

::: proposition prop:rng-from-z (Z'den çıkan homomorfizma)
Her $R$ halkası için $\mathbb{Z} \to R$ biçiminde tek bir halka homomorfizması vardır. Bu homomorfizma $k$'yi, $R$'nin birim elemanının $k \cdot 1$ katına götürür.
:::

::: proof
$\varphi : \mathbb{Z} \to R$ bir halka homomorfizması olsun. O zaman $\varphi(1) = 1$ olur, dolayısıyla $k \geq 1$ için $\varphi(k) = \varphi(1 + \dots + 1) = k \cdot 1$, ayrıca $\varphi(0) = 0$ ve $\varphi(-k) = -(k \cdot 1)$ olur. Yani en çok bir tane vardır. Tersine, $k \mapsto k \cdot 1$ dönüşümü, $(R, +)$ grubundaki katlar kurallarıyla toplamlara saygı gösterir. Dağılma özellikleri gereğince $(j \cdot 1)(k \cdot 1) = jk \cdot (1 \cdot 1) = jk \cdot 1$ olduğundan çarpımlara da saygı gösterir ve $1$'i $1$'e götürür.
:::

::: lean prop:rng-from-z
:::

$R = \mathbb{Z}/n$ için bu homomorfizma $n$ modülünde indirgemedir. $R = M_2(\mathbb{R})$ için $k$'yi $kI_2$ skaler matrisine götürür. Bölüm 3, bir halkanın karakteristiğini tanımlamak için bunun çekirdeğini kullanır.

## Çekirdek ve görüntü

::: definition def:rng-kernel (Halka homomorfizmasının çekirdeği)
$\varphi : R \to S$ bir halka homomorfizması olsun. $\ker \varphi = \{a \in R : \varphi(a) = 0\}$ kümesine $\varphi$ **halka homomorfizmasının çekirdeği** (kernel of a ring homomorphism) denir. $\varphi$'nin görüntüsü ise $\operatorname{im} \varphi = \{\varphi(a) : a \in R\}$ kümesidir.
:::

::: lean def:rng-kernel
:::

Çekirdek, $\varphi$'nin toplamsal gruplar arasındaki bir homomorfizma olarak çekirdeğidir (@def:hom-kernel). Bu yüzden @prop:hom-injective-kernel gereğince $\varphi$ ancak ve ancak $\ker \varphi = \{0\}$ ise birebirdir. Görüntü, $S$'nin bir alt halkasıdır: $\varphi(1) = 1$'i içerir ve $\varphi(a) - \varphi(b) = \varphi(a - b)$ ile $\varphi(a)\varphi(b) = \varphi(ab)$ de içinde yer alır.

Çekirdek, $S$ sıfır halkası olmadıkça bir alt halka değildir. $1$'i ancak $\varphi(1) = 0$ ise, yani $S$'de $1 = 0$ ise içerir. Ama çekirdeğin daha güçlü bir kapalılık özelliği vardır ve bir sonraki kısım bunu tanım olarak alır.

::: example ex:rng-kernels (Çekirdekler)
1. $\mathbb{Z} \to \mathbb{Z}/n$ indirgemesinin çekirdeği, $n$'nin katlarından oluşan $n\mathbb{Z}$'dir. Görüntü, $\mathbb{Z}/n$'nin tamamıdır.
2. $\mathbb{R}[x]$ üzerinde $2$'de değerlendirmenin çekirdeği $x - 2$'yi, $x^2 - 4 = (x - 2)(x + 2)$'yi ve her $(x - 2)g$ katını içerir. Tersine, $f(2) = 0$ ise çarpan teoremi gereğince $x - 2$, $f$'yi böler. Yani çekirdek, $x - 2$'nin katlarının kümesidir. Sabitler kendilerine gittiği için görüntü $\mathbb{R}$'dir.
3. Karmaşık eşlenik almanın çekirdeği $\{0\}$'dır ve görüntüsü $\mathbb{C}$'dir.
4. @ex:rng-homomorphisms içindeki $\mathbb{Z}[i] \to \mathbb{Z}/5$ dönüşümünün çekirdeği $5$'i ve $2 - i$'yi içerir ve $(2 + i)(2 - i) = 5$ olur. Bölüm 2, çekirdeğin $2 - i$'nin katlarının kümesi olduğunu gösterir.
:::

## İzomorfizmalar

::: definition def:rng-isomorphism (Halka izomorfizması)
Birebir örten olan bir halka homomorfizmasına **halka izomorfizması** (ring isomorphism) denir. $R \to S$ biçiminde bir halka izomorfizması varsa $R$ ve $S$ halkalarına izomorf halkalar denir ve $R \cong S$ yazarız.
:::

::: lean def:rng-isomorphism
:::

Bir $\varphi$ halka izomorfizmasının ters dönüşümü de bir halka izomorfizmasıdır. Gerçekten, $x = \varphi(a)$ ve $y = \varphi(b)$ için $\varphi(ab) = xy$ olur, dolayısıyla $\varphi^{-1}(xy) = ab = \varphi^{-1}(x)\varphi^{-1}(y)$ elde edilir. Toplamlar için de aynıdır. İzomorf halkaların yapısı aynıdır: tersinir elemanlarının, sıfır bölenlerinin ve nilpotent elemanlarının sayıları aynıdır; bir sonraki kısım anlamında idealleri de aynıdır.

::: example ex:rng-isomorphisms (İzomorf halkalar)
1. @sec:rng-examples içindeki $\mathcal{P}(S) \to (\mathbb{Z}/2)^S$, $A \mapsto \chi_A$ dönüşümü bir halka izomorfizmasıdır.
2. $a + bi \mapsto \begin{bmatrix} a & -b \\ b & a \end{bmatrix}$ dönüşümü, $\mathbb{C}$'den $M_2(\mathbb{R})$'nin bir alt halkası üzerine bir halka izomorfizmasıdır. Bu tür iki matrisin çarpımı, karmaşık sayıların çarpımının matrisidir.
3. $\mathbb{Z}/6 \to \mathbb{Z}/2 \times \mathbb{Z}/3$, $a \mapsto (a \bmod 2, a \bmod 3)$ dönüşümü bir halka homomorfizmasıdır. Birebirdir, çünkü hem $2$'ye hem $3$'e bölünen bir sayı $6$'ya bölünür. İki halkanın da altı elemanı vardır, dolayısıyla dönüşüm birebir örtendir ve $\mathbb{Z}/6 \cong \mathbb{Z}/2 \times \mathbb{Z}/3$ olur.
4. $\mathbb{Z}/4$ ve $\mathbb{Z}/2 \times \mathbb{Z}/2$ izomorf değildir. İkisinin de dört elemanı vardır, ama $\mathbb{Z}/4$'te sıfırdan farklı nilpotent eleman $2$ vardır, $\mathbb{Z}/2 \times \mathbb{Z}/2$'de ise her eleman $a^2 = a$ koşulunu sağlar.
:::

::: check chk:rng-homomorphisms
1. $\mathbb{Z} \to \mathbb{Z}$, $a \mapsto 2a$ bir halka homomorfizması mıdır? $\mathbb{Z}/6 \to \mathbb{Z}/3$, $a \mapsto a \bmod 3$ bir halka homomorfizması mıdır?
2. $\mathbb{Z}[x]$ üzerinde $0$'da değerlendirmenin çekirdeğini ve görüntüsünü bulun.
3. $\mathbb{Z}/6 \to \mathbb{Z}$ biçiminde bir halka homomorfizması var mıdır?
4. $\mathbb{Z}[i] \to \mathbb{Z}/5$, $a + bi \mapsto a + 3b \bmod 5$ dönüşümünün de bir halka homomorfizması olduğunu gösterin.
:::
