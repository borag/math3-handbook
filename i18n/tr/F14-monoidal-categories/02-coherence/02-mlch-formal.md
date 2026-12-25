---
title: Formel morfizmalar
source: content/F14-monoidal-categories/02-coherence/02-mlch-formal.md
source_hash: "d5835584"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

“Birleştiricilerden ve birim dönüşümlerinden oluşan her diyagram değişmelidir.” Bu, olduğu gibi doğru mudur? $\mathcal{C}$, içinde $(A \otimes A) \otimes A$ ile $A \otimes (A \otimes A)$ nesnelerinin rastlantıyla aynı nesne olduğu bir kategori olsun. O zaman $\alpha_{A, A, A}$ ve birim morfizma, bu nesneden kendisine giden iki dönüşümdür ve hiçbir şey onları eşit olmaya zorlamaz. @sec:mlch-limits kısmında bunların farklı olduğu bir kategori göreceğiz. Demek ki kesin bir önerme, nesnelerden değil, her zaman farklı olan $(a \otimes a) \otimes a$ ve $a \otimes (a \otimes a)$ ifadelerinden söz etmelidir.

## Sözcükler

::: definition def:mlch-word (Sözcük, yalın sözcük, normal biçim)
$S$ bir küme olsun. $S$ üzerindeki *sözcükler*, şu kurallarla elde ettiğimiz ifadelerdir. Her $s \in S$ bir sözcüktür ve $I$ sembolü bir sözcüktür. $v$ ve $w$ birer sözcükse $(v \otimes w)$ de bir sözcüktür. Bir $v$ sözcüğünün *yalın sözcüğü* $\bar v$, sözcüğün $S$'den gelen harflerinin soldan sağa okunan sonlu dizisidir. Yani
$$ \bar s = s , \qquad \bar I = () , \qquad \overline{v \otimes w} = \bar v \, \bar w , $$
burada $()$ boş dizidir ve $\bar v \, \bar w$, $\bar v$ dizisinin ardına $\bar w$ dizisinin gelmesiyle oluşan dizidir. Harflerden oluşan sonlu bir $p$ dizisi için *normal biçim* $r(p)$, şunları sağlayan sözcüktür:
$$ r(()) = I , \qquad r(s) = s , \qquad r(s \, p) = s \otimes r(p) \quad \text{şu durumda: } p \neq () . $$
:::

En dıştaki parantezleri yazmayız. $a, b, c, d$ dizisinin normal biçimi $a \otimes (b \otimes (c \otimes d))$ sözcüğüdür. Bir harf bir sözcükte birkaç kez geçebilir. @fig:mlch-words bir sözcüğü ağaç olarak gösterir. Yalın sözcük, ağacı ve $I$ sembollerini unutur, harflerin sırasını ise korur.

::: figure fig:mlch-words {fig=f14-mlch-words width=0.95}
Bir sözcük ve yalın sözcüğü. Solda: ağaç olarak $((I \otimes a) \otimes (b \otimes I)) \otimes c$ sözcüğü; her $\otimes$ için bir düğüm vardır. Dalların uçlarındaki harfleri soldan sağa okuruz ve iki birimi dışarıda bırakırız. Sağda: aynı yalın sözcüğün normal biçimi, $a \otimes (b \otimes c)$.
:::

## Serbest monoidal kategori

Morfizmalar için $\alpha$, $\lambda$ ve $\rho$ dönüşümlerinin oluşturabildiği bütün ifadeleri alırız ve bunlardan ikisini yalnızca aksiyomlar bizi zorlarsa özdeşleştiririz.

::: definition def:mlch-free (Serbest monoidal kategori)
$S$ bir küme olsun. $S$ üzerindeki *formel ifadeler* aşağıdaki gibi kurulur; her birinin $S$ üzerindeki sözcükler arasında bir kaynağı ve bir hedefi vardır. Bütün $u$, $v$ ve $w$ sözcükleri için şu ifadeler vardır:
$$ 1_v \colon v \to v , \quad \alpha_{u, v, w} \colon (u \otimes v) \otimes w \to u \otimes (v \otimes w) , \quad \lambda_v \colon I \otimes v \to v , \quad \rho_v \colon v \otimes I \to v , $$
ve ters yönde $\alpha_{u, v, w}^{-1}$, $\lambda_v^{-1}$ ve $\rho_v^{-1}$. $f \colon u \to v$ ve $g \colon v \to w$ birer ifadeyse $g \circ f \colon u \to w$ de bir ifadedir. $f \colon v \to w$ ve $f' \colon v' \to w'$ birer ifadeyse $f \otimes f' \colon v \otimes v' \to w \otimes w'$ de bir ifadedir.

$\sim$, kaynağı ve hedefi aynı olan ifadeler üzerinde şu koşulları sağlayan en küçük denklik bağıntısı olsun:

1. $\circ$ ve $\otimes$ ile uyumludur: $f \sim g$ ve $f' \sim g'$ ise, tanımlı oldukları her durumda $f' \circ f \sim g' \circ g$ ve $f \otimes f' \sim g \otimes g'$ olur;
2. bir kategorinin yasalarını, $\otimes$ işlemini funktör yapan iki kuralı ve $\alpha^{-1}$, $\lambda^{-1}$ ile $\rho^{-1}$ ifadelerini ters yapan eşitlikleri içerir;
3. $\alpha$, $\lambda$ ve $\rho$ dönüşümlerinin doğallığını, @eq:mcc-pentagon beşgenini ve @eq:mcc-triangle üçgenini içerir.

Nesneleri $S$ üzerindeki sözcükler, morfizmaları ifadelerin sınıfları olan $\mathcal{F}(S)$ kategorisine **serbest monoidal kategori** (free monoidal category) denir. Morfizmalarına *formel morfizmalar* deriz.
:::

Kural 1 gereğince $\circ$ ve $\otimes$ işlemleri sınıflar üzerinde tanımlıdır, kural 2 ve 3 gereğince de bir monoidal kategorinin bütün aksiyomları sağlanır. Demek ki $\mathcal{F}(S)$ bir monoidal kategoridir. Her formel morfizma bir izomorfizmadır, çünkü her ifadenin yalnızca tersinir parçaları vardır.

Bu tanım, bir grubun üreteçler ve bağıntılarla tanımına benzer. $\mathcal{F}(S)$ kategorisinden çıkan bütün dönüşümleri betimleyebiliriz, ama hangi ifadelerin eşit olduğunu görmeyiz. $\varphi$ ve $\varphi_0$ birim morfizmalarsa bir [[monoidal-functor|monoidal funktör]] için katı dendiğini hatırlayın (@def:mcc-monoidal-functor).

::: proposition prop:mlch-free (Serbest monoidal kategorinin evrensel özelliği)
$\mathcal{C}$ bir monoidal kategori olsun ve her $s \in S$ için $\mathcal{C}$'nin bir $X_s$ nesnesini seçin. O zaman bütün $s \in S$ için $\operatorname{ev}_X(s) = X_s$ koşulunu sağlayan yalnız bir $\operatorname{ev}_X \colon \mathcal{F}(S) \to \mathcal{C}$ katı monoidal funktörü vardır.
:::

::: proof
Katı bir monoidal funktör $E$, $E(I) = I$ ve $E(v \otimes w) = E(v) \otimes E(w)$ eşitliklerini sağlar. Sözcüğün uzunluğu üzerinden tümevarımla, $X_s$ değerleri $E$'yi nesneler üzerinde belirler. @def:mcc-monoidal-functor içindeki eşitlikler, $\varphi$ ve $\varphi_0$ yerine birim morfizmalar alındığında $E(\alpha_{u, v, w}) = \alpha_{E(u), E(v), E(w)}$ olduğunu söyler; $\lambda$ ve $\rho$ için de aynısı geçerlidir. Demek ki $E$ üreteçler üzerinde belirlenir, sonra da bütün ifadeler üzerinde belirlenir, çünkü $E(g \circ f) = E(g) \circ E(f)$ ve $E(f \otimes g) = E(f) \otimes E(g)$. Bu, biricikliği ispatlar.

Varlık için bu eşitlikleri $E$'nin sözcükler ve ifadeler üzerindeki tanımı olarak alın. $E$ iki ifade üzerinde aynı değeri alıyorsa bu ifadelere denk deyin. Bu bağıntı $\circ$ ve $\otimes$ ile uyumludur ve aksiyomları içerir, çünkü aksiyomlar $\mathcal{C}$'de sağlanır. Demek ki bu türden en küçük bağıntı olan $\sim$ bağıntısını içerir ve $E$ sınıflar üzerinde tanımlıdır. $E$ bileşkeleri, birim morfizmaları ve bütün yapı dönüşümlerini korur, dolayısıyla katı bir monoidal funktördür.
:::

$\operatorname{ev}_X(v)$ nesnesi için $v(X)$, $\operatorname{ev}_X(f)$ morfizması için $f(X)$ yazarız. $v = (a \otimes b) \otimes I$ sözcüğü için bu, $v(X) = (X_a \otimes X_b) \otimes I$ demektir.

Artık teoremin hangi diyagramlar hakkında olduğunu söyleyebiliriz. Bir $\mathcal{F}(S)$ içindeki bir diyagramın bir $\operatorname{ev}_X$ funktörü altındaki görüntüsüne $\mathcal{C}$'de bir **formel diyagram** (formal diagram) denir. Sözle: diyagramın her nesnesi parantezlenmiş bir sözcükle birlikte gelir. Her ok; $\alpha$, $\lambda$, $\rho$, bunların tersleri ve birim morfizmalardan $\circ$ ve $\otimes$ ile kurulur. Bir sözcükte biten bir oku yalnızca aynı sözcükte başlayan bir ok izler.

::: example ex:mlch-two-formal-routes (İki formel yol)
$v = ((I \otimes a) \otimes (b \otimes I)) \otimes c$, @fig:mlch-words içindeki sözcük olsun. Yalın sözcüğü $a, b, c$, normal biçimi $a \otimes (b \otimes c)$ olur. Bir yol önce birimleri kaldırır:
$$ ((I \otimes a) \otimes (b \otimes I)) \otimes c \xrightarrow{(\lambda_a \otimes \rho_b) \otimes 1} (a \otimes b) \otimes c \xrightarrow{\alpha_{a, b, c}} a \otimes (b \otimes c) . $$
Öbür yol önce parantezleri kaydırır ve ikinci birimle bir üçlünün ortasında karşılaşır:
$$ \begin{aligned} v &\xrightarrow{\alpha} (I \otimes a) \otimes ((b \otimes I) \otimes c) \xrightarrow{\lambda_a \otimes 1} a \otimes ((b \otimes I) \otimes c) \\ &\xrightarrow{1 \otimes \alpha_{b, I, c}} a \otimes (b \otimes (I \otimes c)) \xrightarrow{1 \otimes (1 \otimes \lambda_c)} a \otimes (b \otimes c) . \end{aligned} $$
Bunlar aynı formel morfizmadır. Üçgen gereğince $(1_b \otimes \lambda_c) \circ \alpha_{b, I, c} = \rho_b \otimes 1_c$ olur. Demek ki ikinci yol $(\lambda_a \otimes (\rho_b \otimes 1_c)) \circ \alpha_{I \otimes a, b \otimes I, c}$ morfizmasıdır. $\alpha$'nın doğallığı gereğince bu, $\alpha_{a, b, c} \circ ((\lambda_a \otimes \rho_b) \otimes 1_c)$ morfizmasına, yani birinci yola eşittir.
:::

## Katı monoidal kategoriler

::: definition def:mlch-strict (Katı monoidal kategori)
Bir monoidal kategoride her $\alpha_{A, B, C}$, her $\lambda_A$ ve her $\rho_A$ bir birim morfizma ise bu kategoriye **katı monoidal kategori** (strict monoidal category) denir.
:::

O zaman nesneler olarak $(A \otimes B) \otimes C = A \otimes (B \otimes C)$ ve $I \otimes A = A = A \otimes I$ olur, doğallık gereğince de aynı eşitlikler morfizmalar için geçerlidir. Tersine, $\otimes \colon \mathcal{D} \times \mathcal{D} \to \mathcal{D}$ bir funktör ve $I$ bir nesne olsun, bu eşitlikler de nesneler ve morfizmalar için geçerli olsun. O zaman $\mathcal{D}$, yapı dönüşümleri olarak birim morfizmalarla birlikte katı bir monoidal kategoridir. Kronecker çarpımıyla matrisler ve küçük bir $\mathcal{C}$ kategorisinin, bileşke işlemiyle birlikte alınan $\mathcal{C} \to \mathcal{C}$ funktörleri buna örnektir.

Katı bir monoidal kategoride $X_1 \otimes X_2 \otimes \dots \otimes X_n$ ifadesini parantezsiz yazabiliriz. $v(X)$ nesnesi yalnızca $v$'nin yalın sözcüğüne bağlıdır ve her $f(X)$ bir birim morfizmadır. Demek ki orada her formel diyagram, aşikâr bir nedenle, değişmelidir.

::: check chk:mlch-formal
1. $(I \otimes I) \otimes (a \otimes (b \otimes a))$ sözcüğünün yalın sözcüğünü ve normal biçimini bulun.
2. $S = \{a\}$ olsun. $\mathcal{F}(S)$'nin yalın sözcüğü $a$ olan ve en çok bir $I$ sembolü içeren sözcükleri hangileridir?
3. $a \otimes b$ sözcüğünden $b \otimes a$ sözcüğüne giden bir formel morfizma var mıdır?
4. Bir monoidal kategoride $X \otimes X = X$ olsun. $X$'ten $X$'e giden $\alpha_{X, X, X}$ ve $1_X$ oklarından oluşan iki oklu diyagram formel midir?
:::
