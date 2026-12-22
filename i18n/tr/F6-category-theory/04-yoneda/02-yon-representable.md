---
title: Ön demetler ve temsil edilebilir funktörler
source: content/F6-category-theory/04-yoneda/02-yon-representable.md
source_hash: "e52eb655"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\operatorname{Hom}(-, X)$ funktörü, $\mathcal{C}^{\mathrm{op}} \to \mathsf{Set}$ türündeki pek çok funktörden yalnızca biridir. Bu kısım genel türü adlandırır ve bir hom-funktörüne izomorf olan funktörleri ayırır. Tanıdık yapıların çoğu bu ikinci türdendir.

## Ön demetler

::: definition def:yon-presheaf (Ön demet)
$\mathcal{C}$ bir kategori olsun. $\mathcal{C}$ üzerinde bir **ön demet** (presheaf), $F \colon \mathcal{C}^{\mathrm{op}} \to \mathsf{Set}$ funktörüdür. Ön demetlerin bir morfizması, bir doğal dönüşümdür. Küçük bir $\mathcal{C}$ kategorisi için $\mathcal{C}$ üzerindeki ön demetler, $[\mathcal{C}^{\mathrm{op}}, \mathsf{Set}]$ funktör kategorisini oluşturur (@def:fnt-functor-category).
:::

::: lean def:yon-presheaf
:::

Yani bir ön demet, her $X$ nesnesi için bir $F(X)$ kümesi verir. Her $f \colon Y \to X$ için de ters yönde bir $F(f) \colon F(X) \to F(Y)$ fonksiyonu verir. Bunlar için $F(1_X) = 1_{F(X)}$ ve $F(g \circ f) = F(f) \circ F(g)$ geçerlidir. $F(X)$ kümesinin bir elemanına $F$'nin $X$'teki bir elemanı denir. Bir $\alpha \colon F \Rightarrow G$ doğal dönüşümünün her $X$ için bir $\alpha_X \colon F(X) \to G(X)$ fonksiyonu vardır ve $f \colon Y \to X$ için karesi $\alpha_Y \circ F(f) = G(f) \circ \alpha_X$ olarak yazılır. $F$'den $G$'ye doğal dönüşümlerin sınıfını $\operatorname{Nat}(F, G)$ ile yazarız. $\mathcal{C}$ küçükse bu bir kümedir.

::: example ex:yon-presheaves (Ön demetler)
1. *Hom-funktörleri.* Yerel olarak küçük bir kategorinin her $X$ nesnesi için $\operatorname{Hom}(-, X)$ bir ön demettir ve $\operatorname{Hom}(f, X) \colon h \mapsto h \circ f$ olur (@def:fnt-hom-functors).
2. *Alt kümeler ve açık kümeler.* Kontravaryant kuvvet kümesi funktörü $\mathcal{P} \colon \mathsf{Set}^{\mathrm{op}} \to \mathsf{Set}$, $f$'yi $T \mapsto f^{-1}(T)$ fonksiyonuna gönderir (@ex:fnt-contravariant). Aynı biçimde, bir $X$ uzayının açık kümelerinin kümesi olan $X \mapsto \mathcal{T}_X$, $\mathsf{Top}$ üzerinde bir $\mathcal{T}$ ön demetidir, çünkü bir açık kümenin sürekli bir dönüşüm altındaki ters görüntüsü açıktır. Dual uzay $V \mapsto V^{*}$, bir küme olarak, $\mathsf{Vect}_K$ üzerinde bir ön demettir.
3. *Sağ etkiler.* $\mathsf{B}G$ üzerinde bir ön demet, $F(g h) = F(h) \circ F(g)$ olacak biçimde $F(g)$ fonksiyonlarıyla birlikte bir $X = F(\ast)$ kümesidir. $x \cdot g = F(g)(x)$ yazarsak bu, $x \cdot (g h) = (x \cdot g) \cdot h$ ve $x \cdot 1 = x$ olur. Yani $G$'nin $X$ üzerinde bir sağ etkisidir. $\operatorname{Hom}(-, \ast)$ ön demeti, $G$'nin kendi üzerinde sağdan çarpmayla etkisidir: $h \cdot g = h g$.
4. *Çizgeler.* @ex:cat-finite içindeki paralel çift üzerinde, $u, v \colon 0 \to 1$ ile bir ön demet, iki küme olan $F(0)$ ve $F(1)$ ile iki fonksiyon olan $F(u), F(v) \colon F(1) \to F(0)$ demektir. $F(0)$'a köşeler, $F(1)$'e ayrıtlar deyin. $e$ ayrıtı, $F(u)(e)$ köşesinden $F(v)(e)$ köşesine gider. Böylece bir ön demet, ilmeklere ve iki köşe arasında birden çok ayrıta izin veren yönlü bir çizgedir. Ön demetlerin bir morfizması, her ayrıtın uçlarını koruyan köşeler arasında bir fonksiyon ve ayrıtlar arasında bir fonksiyondur.
5. *Kısıtlama.* $X$ bir uzay olsun ve açık kümelerini kapsamayla sıralayın. $U \mapsto C(U, \mathbb{R})$ ön demeti, $V \subseteq U$ için fonksiyonların kısıtlamasını, yani $C(U, \mathbb{R}) \to C(V, \mathbb{R})$ fonksiyonuna gönderir. Ön demet adı, Bölüm 12'nin incelediği bu durumdan gelir.
:::

## Temsil edilebilir funktörler

::: definition def:yon-representable (Temsil edilebilir funktör)
$\mathcal{C}$ yerel olarak küçük bir kategori olsun. Bir $A$ nesnesi ve bir $\alpha \colon \operatorname{Hom}(-, A) \Rightarrow F$ doğal izomorfizması varsa, $\mathcal{C}$ üzerindeki $F$ ön demetine **temsil edilebilir funktör** (representable functor) denir. $(A, \alpha)$ ikilisi $F$'nin bir temsilidir ve $A$, $F$'yi temsil eder. Aynı biçimde, bir $G \colon \mathcal{C} \to \mathsf{Set}$ funktörü, bir $A$ nesnesi için $\operatorname{Hom}(A, -)$'ye doğal olarak izomorfsa temsil edilebilirdir.
:::

::: lean def:yon-representable
:::

Hom-funktörleri, $\alpha$ birim olacak biçimde temsil edilebilirdir. İlk ilginç örnek kuvvet kümesidir.

::: proposition prop:yon-power-set (Kuvvet kümesi temsil edilebilirdir)
Kontravaryant kuvvet kümesi funktörü $\mathcal{P} \colon \mathsf{Set}^{\mathrm{op}} \to \mathsf{Set}$, $\{0, 1\}$ ile temsil edilir. $\alpha_X \colon \operatorname{Hom}(X, \{0, 1\}) \to \mathcal{P}(X)$, $\chi \mapsto \chi^{-1}(1)$ fonksiyonları bir doğal izomorfizma oluşturur.
:::

::: proof
Her $\alpha_X$ birebir örtendir. Tersi, bir $S$ alt kümesini, $S$ üzerinde $1$ ve $S$ dışında $0$ olan gösterge fonksiyonuna gönderir. Doğallık için $f \colon Y \to X$ ve $\chi \colon X \to \{0, 1\}$ alın. O zaman
$$ \alpha_Y(\chi \circ f) = (\chi \circ f)^{-1}(1) = f^{-1}(\chi^{-1}(1)) = \mathcal{P}(f)(\alpha_X(\chi)) . $$
Böylece $f$'nin karesi değişmelidir ve $\alpha$ bir doğal izomorfizmadır (@def:fnt-natural-iso).
:::

::: lean prop:yon-power-set
:::

@fig:yon-representable içindeki resim bu birebir örten fonksiyonu üç elemanlı bir küme için çizer. Aynı ispat uzaylar için de işler, tek bir değişiklikle: iki noktalı kümeye, ancak ve ancak $\chi^{-1}(1)$ açık ise $\chi$'nin sürekli olduğu bir topoloji gerekir. Açık kümeleri $\varnothing$, $\{1\}$ ve $S$ olan Sierpiński uzayı $S = \{0, 1\}$ (G1, @ex:tsp-five) bu uzaydır.

::: figure fig:yon-representable {fig=f6-yon-representable width=0.85}
$X = \{1, 2, 3\}$ için @prop:yon-power-set önermesindeki birebir örten fonksiyon. Solda: $X$'in sekiz alt kümesi, kapsamaya göre sıralı. Sağda: her biri $\chi(1)\chi(2)\chi(3)$ kelimesi olarak yazılmış sekiz $\chi \colon X \to \{0, 1\}$ fonksiyonu, $\chi^{-1}(1)$ alt kümesinin yerinde. Program, $\chi \mapsto \chi^{-1}(1)$ fonksiyonunun birebir örten olduğunu ve doğal olduğunu kontrol eder: en çok üç elemanlı kümeler arasındaki bütün $f$ fonksiyonları için $(\chi \circ f)^{-1}(1) = f^{-1}(\chi^{-1}(1))$.
:::

::: proposition prop:yon-sierpinski (Açık kümeler, Sierpiński uzayına giden fonksiyonlardır)
$\mathsf{Top}$ üzerindeki açık kümelerin $\mathcal{T}$ ön demeti, Sierpiński uzayı $S$ ile temsil edilir. $\operatorname{Hom}(X, S) \to \mathcal{T}_X$, $\chi \mapsto \chi^{-1}(1)$ fonksiyonları bir doğal izomorfizma oluşturur.
:::

::: proof
$\chi \colon X \to S$ herhangi bir fonksiyon olsun. $\varnothing$ ve $S$ açık kümelerinin ters görüntüleri $\varnothing$ ve $X$'tir ve bunlar açıktır. Dolayısıyla ancak ve ancak $\chi^{-1}(1)$ açık ise $\chi$ süreklidir. Bu yüzden $\chi \mapsto \chi^{-1}(1)$, $X \to S$ sürekli dönüşümlerinden $X$'in açık kümelerine birebir örten bir fonksiyondur ve tersi, $U$'nun gösterge fonksiyonudur. Doğallık, @prop:yon-power-set ispatındaki hesaptır.
:::

::: lean prop:yon-sierpinski
:::

@fig:yon-sierpinski içindeki resim, üç noktalı bir uzayı ve onun bir açık kümesini $S$'ye giden bir fonksiyon olarak gösterir.

::: figure fig:yon-sierpinski {fig=f6-yon-sierpinski width=0.8}
Solda: açık kümeleri $\varnothing$, $\{a\}$, $\{a, b\}$ ve $X$ olan $X = \{a, b, c\}$ uzayı, iç içe kutular olarak çizilmiş. Sağda: tek açık noktası $1$ olan Sierpiński uzayı $S$. $U = \{a, b\}$ açık kümesi, $\chi_U(a) = \chi_U(b) = 1$ ve $\chi_U(c) = 0$ olan $\chi_U$ fonksiyonudur ve vurgu renginde gösterilmiştir. Program, üç elemanlı bir küme üzerindeki $29$ topolojiyi listeler ve her biri için $S$'ye giden sürekli dönüşümlerin ve açık kümelerin $\chi \mapsto \chi^{-1}(1)$ ile eşleştiğini kontrol eder.
:::

Temsil edilebilir funktörler kovaryant funktörler arasında da ön demetler arasındaki kadar yaygındır. Sonraki örnekte madde 1, 2 ve 3 kovaryant funktörlerdir, madde 4 ise bir ön demettir.

::: example ex:yon-representable (Temsil edilebilir funktörler)
1. *Gruplar.* Unutkan funktör $U \colon \mathsf{Grp} \to \mathsf{Set}$, $\mathbb{Z}$ ile temsil edilir. $\operatorname{Hom}(\mathbb{Z}, G) \to U(G)$, $\varphi \mapsto \varphi(1)$ fonksiyonu birebir örtendir, çünkü bir $\varphi$ homomorfizması $\varphi(1)$ ile belirlenir ve her $g \in G$, $n \mapsto g^n$ homomorfizmasını verir. Bu fonksiyon doğaldır, çünkü her $\psi \colon G \to G'$ homomorfizması için $\psi(\varphi(1)) = (\psi \circ \varphi)(1)$ olur.
2. *Halkalar.* Unutkan funktör $\mathsf{CRing} \to \mathsf{Set}$, $\varphi \mapsto \varphi(x)$ ile $\mathbb{Z}[x]$ tarafından temsil edilir. Bir $R$ değişmeli halkası için tek bir $\mathbb{Z} \to R$ homomorfizması vardır ve A4, @prop:pring-universal bunu her $r \in R$ için $x \mapsto r$ olan bir homomorfizmaya tek bir biçimde genişletir.
3. *Uzaylar.* Unutkan funktör $\mathsf{Top} \to \mathsf{Set}$, $f \mapsto f(\ast)$ ile tek noktalı $\{\ast\}$ uzayı tarafından temsil edilir. Tek noktalı bir uzaydan çıkan her fonksiyon süreklidir.
4. *Doğrusal formlar.* Dual uzay, $\mathsf{Vect}_K$ üzerinde bir küme ön demeti olarak $\operatorname{Hom}(-, K)$'dir, çünkü $V$ üzerindeki bir doğrusal form, bir $V \to K$ doğrusal dönüşümüdür. Dolayısıyla onu $K$ temsil eder ve $\alpha$ birimdir.
:::

Sonraki örnek, iki değişkenli bir polinom halkasının bölümünü gerektirir. $\mathbb{Z}[x, x^{-1}]$, $\mathbb{Z}[x, y]/(xy - 1)$ halkası olsun. Bu halkada $y$'nin sınıfı, $x$'in sınıfının tersidir.

::: proposition prop:yon-ring-units (Tersinir elemanlar temsil edilebilirdir)
Bir $R$ halkasını tersinir elemanlarının $R^{\times}$ kümesine (A4, @def:rng-unit) ve bir homomorfizmayı onun kısıtlamasına gönderen $\mathsf{CRing} \to \mathsf{Set}$ funktörü, $\mathbb{Z}[x, x^{-1}]$ ile temsil edilir. Birebir örten fonksiyon, $\varphi$'yi $\varphi(x)$'e gönderir.
:::

::: proof
Bir homomorfizma $1$'i korur, dolayısıyla tersi $b$ olan bir $a$ tersinir elemanını, tersi $\varphi(b)$ olan bir $\varphi(a)$ tersinir elemanına gönderir. Yani funktör iyi tanımlıdır. A4, @prop:rquo-universal gereğince bir $\mathbb{Z}[x, y]/(xy - 1) \to R$ homomorfizması, çekirdeği $xy - 1$'i içeren bir $\Phi \colon \mathbb{Z}[x, y] \to R$ homomorfizmasıyla aynı şeydir. A4, @prop:pring-universal önce $\mathbb{Z}[x]$'e, sonra $\mathbb{Z}[x][y]$'ye uygulanırsa böyle bir $\Phi$, $R$ içinde $ab = 1$ olan bir $(a, b) = (\Phi(x), \Phi(y))$ ikilisiyle aynı şeydir. Bir tersinir elemanın tek bir tersi vardır, dolayısıyla bu ikililer $R$'nin $a$ tersinir elemanlarıyla eşleşir. Birebir örten fonksiyon doğaldır, çünkü bir $R \to R'$ homomorfizması $a$ üzerine iki tarafta da aynı biçimde etki eder.
:::

::: lean prop:yon-ring-units
:::

Her örnekte temsil, tek bir elemanla belirlenir. $\mathcal{P}$ için bu, birim fonksiyonun görüntüsü olan $\{0, 1\}$ içindeki $\{1\}$ alt kümesidir. Gruplar üzerindeki $U$ için $1 \in \mathbb{Z}$, tersinir elemanlar için ise $x$'tir. Sonraki kısımdaki Yoneda lemması bunun hep böyle olduğunu gösterir.

::: check chk:yon-representable
1. $\mathsf{Set}$ üzerindeki $X \mapsto \mathcal{P}(X) \times \mathcal{P}(X)$ ön demetinin dört elemanlı bir küme tarafından temsil edildiğini gösterin.
2. Paralel çift üzerindeki bir ön demetin çizgesinde, $\operatorname{Hom}(-, 0)$ ve $\operatorname{Hom}(-, 1)$ için köşeler ve ayrıtlar nelerdir?
3. @prop:yon-power-set önermesindeki birebir örten fonksiyonda $\{0, 1\}$'in birim fonksiyonuna hangi alt küme karşılık gelir? @prop:yon-sierpinski önermesindeki birebir örten fonksiyonda $S$'nin birim fonksiyonuna hangi açık küme karşılık gelir?
:::
