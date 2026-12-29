---
title: "Alıştırmalar"
source: content/F8-model-theory/10-morley-rank/exercises.md
source_hash: "4cfcdc70"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:morr-first-ranks {level=1}
$M$, boş dilde sonsuz bir küme olsun. $5$ noktalı bir alt kümenin, $M$'den $5$ nokta çıkarılınca kalan kümenin ve boş kümenin rankını ve derecesini bulun.
:::

::: exercise exr:morr-square {level=1}
$M$, boş dilde sonsuz bir küme olsun. $\operatorname{MR}(M^2) = 2$ olduğunu gösterin ve $M^2$'nin, rankı $1$ ve derecesi $3$ olan tanımlanabilir bir alt kümesini bulun.
:::

::: exercise exr:morr-cross {level=1}
$X = \{(x, y) \in \mathbb{C}^2 : xy = 0\}$'ın ve $\mathbb{C}^2 \setminus X$'in rankını ve derecesini bulun.
:::

::: exercise exr:morr-three-vectors {level=1}
Germe ile $\mathbb{R}^3$ içinde $u = (1, 2, 0)$, $v = (0, 1, 1)$ ve $w = (1, 0, -2)$ olsun. $\{u, v, w\}$'nin boyutunu ve bütün tabanlarını bulun. Sonra $\{u, w\}$'nin $\{v\}$ üzerindeki boyutunu bulun ve boyutların toplandığını kontrol edin.
:::

::: exercise exr:morr-orders {level=2}
$\mathfrak{M}$ bir yapı ve $\varphi(x, y)$, $M$'nin sonsuz ve tanımlanabilir bir alt kümesi üzerinde kesin bir doğrusal sıralama tanımlayan bir formül olsun. $\operatorname{Th}(\mathfrak{M})$'nin ω-kararlı olmadığını gösterin. Demek ki yoğun bir sıralama ω-kararlı değildir, sonsuz bir sıralı cisim de değildir.
:::

::: exercise exr:morr-integers {level=2}
$(\mathbb{Z}, +)$'yı ele alın.

1. $2^n \mathbb{Z}$ alt gruplarının yan kümelerini kullanarak, parametresi $1$ olan formüllerden bir ikili ağaç ve $S_1(\{1\})$ içinde $2^{\aleph_0}$ tip bulun.
2. Tipler olmadan, dereceyle, $\operatorname{MR}(\mathbb{Z}) = \infty$ olduğunu gösterin. İpucu: $\mathbb{Z}$ ile $2\mathbb{Z}$'yi karşılaştırın.
:::

::: exercise exr:morr-predicates {level=2}
$\mathfrak{M}$, dili $P_0, P_1, P_2, \dots$ tekli bağıntılarından oluşan bir yapı olsun; öyle ki bütün ayrık ve sonlu $I, J \subseteq \mathbb{N}$ kümeleri için, $i \in I$ olan her $P_i$'nin içinde olan ve $j \in J$ olan hiçbir $P_j$'nin içinde olmayan bir eleman bulunsun. $\operatorname{MR}(M) = \infty$ olduğunu ve $S_1(\emptyset)$'nin $2^{\aleph_0}$ elemanı olduğunu gösterin.
:::

::: exercise exr:morr-rank-omega {level=2}
$M$, $\mathbb{N}$ içindeki, sıfırdan farklı terimleri sonlu sayıda olan $x = (x_0, x_1, \dots)$ dizilerinin kümesi olsun. $i \geq 0$ için $x \, E_i \, y$, bütün $j \geq i$ için $x_j = y_j$ olduğunu söylesin. Demek ki $E_0$ eşitliktir.

1. $E_{i+1}$'in her sınıfının $E_i$'nin sonsuz sayıda sınıfının birleşimi olduğunu gösterin. $\operatorname{MR}(M) \geq \omega$ sonucunu çıkarın.
2. $\operatorname{MR}(M) = \omega$ ve $\operatorname{MD}(M) = 1$ olduğunu gösterin. İpucu: bir formül sonlu sayıda bağıntı ve parametre kullanır. $k$, içindeki bütün indislerden büyük olsun. Hiçbir parametreyle $E_k$ bağıntısında olmayan elemanlar hakkında ne söyleyebilir?
:::

::: exercise exr:morr-product {level=2}
$T$ güçlü minimal ve $X \subseteq M^m$ ile $Y \subseteq M^n$, bir modelde boş olmayan tanımlanabilir kümeler olsun. $\operatorname{MR}(X \times Y) = \operatorname{MR}(X) + \operatorname{MR}(Y)$ olduğunu gösterin.
:::

::: exercise exr:morr-separably-closed {level=2}
Sonlu ve ayrılabilir has genişlemesi olmayan bir cisme *ayrılabilir kapalı* denir. $K$, cebirsel kapalı olmayan ayrılabilir kapalı bir cisim olsun. $K$'nin ω-kararlı olmadığını @thm:morr-macintyre olmadan gösterin. İpucu: $K \supseteq K^p \supseteq K^{p^2} \supseteq \cdots$ cisimlerine bakın.
:::

::: exercise exr:morr-additive-group {level=2}
$\mathbb{C}$ cisminde $(\mathbb{C}, +)$'nın tanımlanabilir alt gruplarının yalnızca $0$ ve $\mathbb{C}$ olduğunu gösterin. $(\mathbb{C}, +)$'nın tanımlanabilir bir endomorfizmasının $0$ ya da birebir örten olduğu sonucunu çıkarın.
:::

::: exercise exr:morr-divisible {level=2}
$T$, $+$ ve $0$ içeren dilde, sıfırdan farklı burulmasız bölünebilir değişmeli grupların teorisi olsun. $T$'nin tam ve güçlü minimal olduğunu gösterin. $\operatorname{acl}(A)$'yı betimleyin ve sayılabilir modelleri sayın.
:::

::: exercise exr:morr-domain {level=2}
$R$, ω-kararlı olan, $1$'i olan, sıfır bölensiz, sonsuz ve değişmeli bir halka olsun. $R$'nin bir cisim olduğunu gösterin. $R$ o zaman neden cebirsel kapalıdır?
:::

::: exercise exr:morr-centralizers {level=2}
$G$, ω-kararlı bir teorinin bir modelinde tanımlanabilir bir grup olsun. $S \subseteq G$ için $C(S)$, $S$'nin her elemanıyla değişmeli olan elemanların grubu olsun.

1. Sonlu bir $S_0 \subseteq S$ kümesi için $C(S) = C(S_0)$ olduğunu gösterin. Demek ki $C(S)$ tanımlanabilirdir.
2. $S$ değişmeli bir alt grup olsun. $C(C(S))$'nin $S$'yi içeren tanımlanabilir ve değişmeli bir alt grup olduğunu gösterin.
:::

::: exercise exr:morr-reineke {level=3 source=reineke1975}
$G$, ω-kararlı bir teorinin bir modelinde tanımlanabilir, rankı $1$ olan bağlantılı bir grup olsun. $G$'nin değişmeli olduğunu gösterin. İpucu: değişmeli olmadığını varsayın ve şu sırayla gösterin:

1. $Z$ merkezi ve her $a \in G \setminus Z$ için $C(a)$ grubu sonludur.
2. $G \setminus Z$'nin bütün elemanları eşleniktir.
3. Hiçbir $a \in G \setminus Z$ için $a^2 \in Z$ değildir.
4. $b^{-1} a b = a^{-1}$ olan bir $b$ vardır ve bu, $\lvert C(b) \rvert = \lvert C(b^2) \rvert$ ile çelişir.
:::

::: exercise exr:morr-fiber-rank {level=3}
$T$ güçlü minimal ve $f \colon X \to Y$, $T$'nin bir modelinde, her lifinin rankı $k$ olan, $Y$ üzerine örten tanımlanabilir bir dönüşüm olsun. $\operatorname{MR}(X) = \operatorname{MR}(Y) + k$ olduğunu gösterin. Bunu $\operatorname{SL}_2(\mathbb{C}) = \{(a, b, c, d) : ad - bc = 1\}$'in rankını bulmak için kullanın.
:::

::: exercise exr:morr-abelian-subgroup {level=4}
$G$, ω-kararlı bir teorinin bir modelinde tanımlanabilir sonsuz bir grup olsun. $G$'nin sonsuz, tanımlanabilir ve değişmeli bir alt grubu olduğunu şu adımlarla gösterin.

1. Sonsuz tanımlanabilir alt gruplar arasında, rankı en küçük ve bu rank için derecesi en küçük olan bir $H$ seçin. $H$'nin her tanımlanabilir has alt grubunun sonlu olduğunu ve $H$'nin bağlantılı olduğunu gösterin.
2. $H$'nin değişmeli olmadığını varsayın; merkezi $Z$ olsun. $a \in H \setminus Z$ için $a$'nın $H$ içindeki eşleniklerinin kümesinin rankının $H$'nin rankı olduğunu gösterin.
3. $H$'nin derecesini kullanarak $H \setminus Z$'nin tek bir eşlenik eleman sınıfı olduğunu gösterin.
4. @exr:morr-reineke alıştırmasındaki gibi bitirin.
:::

::: exercise exr:morr-lean {level=2 lean=true}
Lean'de, @def:morr-pregeometry içindeki dört özelliğin her biri için bir alanı olan bir `Pregeometry X` yapısı yazın. Sonra bir cisim üzerindeki vektörlerden oluşan bir kümenin germesinin bir ön geometri olduğunu ispatlayın. *İpucu.* Mathlib'de değiştirme özelliği `mem_span_insert_exchange` adıyla vardır.
:::

## Konuşalım

- Arkadaşınız şöyle diyor: “Rank koordinatları sayar, bu yüzden her tanımlanabilir kümenin rankı sonludur.” Bu bölümün hangi kümeleri buna cevap verir?
- *Öğretin.* Sonsuz sınıflardan oluşan sonsuz bir kümenin rankının neden $1$ değil $2$ olduğunu madenî para sıralarıyla açıklayın.
- @thm:morr-bases ispatını vektör uzayları için bildiğiniz ispatla karşılaştırın. Bir cismin hangi özelliği kullanılmaz?
