---
title: Yoneda lemması
source: content/F6-category-theory/04-yoneda/03-yon-lemma.md
source_hash: "b37793e4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir hom-funktöründen çıkan bir doğal dönüşüm büyük bir nesne gibi görünür: kategorinin her nesnesinde bir fonksiyon ve her morfizma için bir kare. Bu kısım onun tek bir eleman olduğunu gösterir. Bu sonuca **Yoneda lemması** (Yoneda lemma) denir. İspat, @thm:yon-cayley ispatında olduğu gibi, $1_X$ elemanını tek bir karenin içinde izler.

## Lemma

$F$, $\mathcal{C}$ üzerinde bir ön demet olsun ve $X$ bir nesne olsun. Bir $\alpha \colon \operatorname{Hom}(-, X) \Rightarrow F$ doğal dönüşümünün bir $\alpha_X \colon \operatorname{Hom}(X, X) \to F(X)$ bileşeni vardır ve $\operatorname{Hom}(X, X)$ kümesinin özel bir elemanı vardır: $1_X$.

::: theorem thm:yon-lemma (Yoneda lemması)
$\mathcal{C}$ yerel olarak küçük bir kategori, $F$ bu kategori üzerinde bir ön demet ve $X$ de $\mathcal{C}$'nin bir nesnesi olsun.

1. Aşağıdaki
$$ \theta \colon \operatorname{Nat}(\operatorname{Hom}(-, X), F) \to F(X) , \qquad \alpha \mapsto \alpha_X(1_X) , $$
fonksiyonu birebir örtendir. Tersi, $x \in F(X)$ elemanını, $f \colon Y \to X$ için $\alpha^x_Y(f) = F(f)(x)$ bileşenlerine sahip $\alpha^x$ dönüşümüne gönderir.
2. $\mathcal{C}$ küçük olsun. O zaman $\theta$, $X$'te ve $F$'de doğaldır. $h \colon X' \to X$ için ve bir $\beta \colon F \Rightarrow G$ ön demet morfizması için
$$ \theta(\alpha \circ \operatorname{Hom}(-, h)) = F(h)(\theta(\alpha)) , \qquad \theta(\beta \circ \alpha) = \beta_X(\theta(\alpha)) . $$
:::

::: lean thm:yon-lemma
:::

Burada $\operatorname{Hom}(-, h) \colon \operatorname{Hom}(-, X') \Rightarrow \operatorname{Hom}(-, X)$, $g \mapsto h \circ g$ dönüşümüdür. Bu dönüşüm doğaldır, çünkü $h \circ (g \circ f) = (h \circ g) \circ f$.

::: proof
İspat beş adımdan oluşur.

1. *$\alpha^x$ doğaldır.* $x \in F(X)$ ve $g \colon Y' \to Y$ olsun. $f \colon Y \to X$ için,
$$ F(g)(\alpha^x_Y(f)) = F(g)(F(f)(x)) = F(f \circ g)(x) = \alpha^x_{Y'}(f \circ g) , $$
çünkü $F$ bileşkelerin sırasını tersine çevirir. Sağ taraf, $\alpha^x_{Y'}$'nin $\operatorname{Hom}(g, X)(f)$'ye uygulanmasıdır, dolayısıyla $g$'nin karesi değişmelidir.
2. *$\theta(\alpha^x) = x$.* Tanıma göre $\theta(\alpha^x) = \alpha^x_X(1_X) = F(1_X)(x) = x$.
3. *Her $\alpha$, $x = \theta(\alpha)$ için $\alpha^x$'tir.* $\alpha$ doğal olsun ve $f \colon Y \to X$ olsun. $\alpha$'nın $f$ için karesi, her $h \in \operatorname{Hom}(X, X)$ için $\alpha_Y(h \circ f) = F(f)(\alpha_X(h))$ olduğunu söyler. $h = 1_X$ alın:
$$ \alpha_Y(f) = F(f)(\alpha_X(1_X)) = F(f)(\theta(\alpha)) = \alpha^{\theta(\alpha)}_Y(f) . $$
4. *$\theta$ birebir örtendir.* Adım 2 ve 3, $x \mapsto \alpha^x$ fonksiyonunun $\theta$'nın hem sağ hem sol tersi olduğunu söyler.
5. *Doğallık.* $h \colon X' \to X$ için $\alpha \circ \operatorname{Hom}(-, h)$ dönüşümü $1_{X'}$'yi $\alpha_{X'}(h)$'ye gönderir. Adım 3'e göre bu $F(h)(\theta(\alpha))$'dır. $\beta \colon F \Rightarrow G$ için $\beta \circ \alpha$ dönüşümü $1_X$'i $\beta_X(\alpha_X(1_X)) = \beta_X(\theta(\alpha))$'ya gönderir.
:::

Bütün fikir adım 3'tedir ve @fig:yon-lemma içindeki resim onu çizer. $\alpha$'nın $f$ için karesi $1_X$ elemanını bir yanda $f$'ye, öbür yanda $\theta(\alpha)$'ya taşır. Kare değişmeli olduğu için $\alpha_Y(f)$, $\theta(\alpha)$ tarafından belirlenir. @thm:yon-cayley ispatındaki sağdan çarpmalar, $\operatorname{Hom}(f, X)$ fonksiyonlarının rolünü oynar.

::: figure fig:yon-lemma {fig=f6-yon-lemma width=0.85}
İspatın karesi. Solda: $\alpha \colon \operatorname{Hom}(-, X) \Rightarrow F$ doğal dönüşümünün $f \colon Y \to X$ için doğallık karesi. Sağda: aynı kare elemanlar üzerinde. Birim $1_X$, üst kenar boyunca $x = \alpha_X(1_X)$'e ve sol kenar boyunca $f$'ye gider, dolayısıyla $\alpha_Y(f) = F(f)(x)$. Program, paralel çift üzerinde ön demetler olarak $200$ rastgele çizge alır, $\operatorname{Hom}(-, 0)$'dan ve $\operatorname{Hom}(-, 1)$'den çıkan her doğal dönüşümü listeler ve bu eşitliği her biri için kontrol eder.
:::

Madde 2'deki iki eşitlik, iki karenin değişmeli olduğunu söyler: biri bir $h$ morfizması için, öbürü bir $\beta$ ön demet morfizması için. @fig:yon-naturality içindeki resim bunları çizer. Sözle: $\theta$, nesnelerin ve ön demetlerin nasıl adlandırıldığına bağlı değildir.

::: figure fig:yon-naturality {fig=f6-yon-naturality width=0.9}
$\theta$'nın doğallığı. Solda: $h \colon X' \to X$ için $X$'te. Sağda: $\beta \colon F \Rightarrow G$ için $F$'de. Her karenin solundaki düşey fonksiyonlar, $\operatorname{Hom}(-, h)$ ile ve $\beta$ ile bileşke alır. Program, paralel çift üzerinde ön demetler olarak rastgele çizgeler için her iki kareyi $h = u$ ve $h = v$ için, ayrıca rastgele çizgeler arasında bir aramayla bulunan $10$ tane $\beta$ morfizması için kontrol eder.
:::

## Örnekler

Lemma her kategoride farklı bir biçim alır.

::: example ex:yon-lemma (Yoneda lemması dört kategoride)
1. *Gruplar.* $\mathcal{C} = \mathsf{B}G$ olsun ve $F$, @ex:yon-presheaves içindeki gibi $G$'nin bir $Y$ kümesi üzerindeki sağ etkisi olsun. $\operatorname{Hom}(-, \ast)$ ön demeti, sağdan çarpmalı $G$'dir ve bir doğal dönüşüm, $\sigma(h g) = \sigma(h) \cdot g$ koşulunu sağlayan bir $\sigma \colon G \to Y$ fonksiyonudur. Lemma, $\sigma$'nın $\sigma(g) = \sigma(1) \cdot g$ ile $\sigma(1)$ tarafından belirlendiğini ve her $y \in Y$ elemanının bir tane verdiğini söyler. $Y = G$ için bu, @thm:yon-cayley teoremidir.
2. *Kısmi sıralı kümeler.* $P$ bir kısmi sıralı küme ve $D$ bir aşağı küme olsun. $y \in D$ iken $F(y)$ bir elemanlı, aksi hâlde elemansız olsun. $D$ bir aşağı küme olduğu için bu bir ön demettir. Bir $\operatorname{Hom}(-, x) \Rightarrow F$ doğal dönüşümü, her $y \le x$ için bir elemanlı bir kümeden $F(y)$'ye bir fonksiyondur. $\mathord{\downarrow} x \subseteq D$ iken bir tane vardır, aksi hâlde yoktur. Lemma, ancak ve ancak $x \in D$ ise bir tane olduğunu söyler.
3. *Çizgeler.* Paralel çift üzerinde $\operatorname{Hom}(-, 0)$, tek bir köşesi olan ve ayrıtı olmayan çizgedir. $\operatorname{Hom}(-, 1)$ ise iki farklı köşe arasında tek bir ayrıtı olan çizgedir. İlk çizgeden bir $F$ çizgesine giden bir morfizma $F$'nin bir köşesini seçer. İkinciden giden bir morfizma, uçlarıyla birlikte bir ayrıt seçer. Lemma aynı şeyi söyler: $F(0)$ köşeler kümesidir ve $F(1)$ ayrıtlar kümesidir.
4. *Kümeler.* $\mathcal{C} = \mathsf{Set}$ ve $F = \mathcal{P}$ olsun. $\operatorname{Hom}(-, X) \Rightarrow \mathcal{P}$ doğal dönüşümleri, $S \subseteq X$ alt kümeleriyle eşleşir. $S$ için olan dönüşüm, $f \colon Y \to X$ fonksiyonunu $f^{-1}(S)$'ye gönderir.
:::

$F = \operatorname{Hom}(-, Y)$ durumu ayrıca belirtilmeye değecek kadar önemlidir. Bu durum sonraki kısmın temelidir.

::: corollary cor:yon-hom (Hom-funktörleri arasındaki dönüşümler)
$\mathcal{C}$ yerel olarak küçük bir kategori olsun. Her $\alpha \colon \operatorname{Hom}(-, X) \Rightarrow \operatorname{Hom}(-, Y)$ doğal dönüşümü, tek bir $h \colon X \to Y$ morfizması için, yani $h = \alpha_X(1_X)$ için, $h$ ile bileşke olan $\operatorname{Hom}(-, h)$ dönüşümüdür.
:::

::: proof
@thm:yon-lemma gereğince $\alpha = \alpha^h$ olacak biçimde tek bir $h \in \operatorname{Hom}(X, Y)$ vardır, yani $h = \alpha_X(1_X)$. $f \colon Z \to X$ için $\alpha^h_Z(f) = \operatorname{Hom}(f, Y)(h) = h \circ f$. Demek ki $\alpha^h = \operatorname{Hom}(-, h)$.
:::

::: lean cor:yon-hom
:::

## Kovaryant biçim

$\mathcal{C}$ hakkındaki her önermenin, $\mathcal{C}^{\mathrm{op}}$ hakkında bir dual önermesi vardır (@thm:cat-duality). Bir $G \colon \mathcal{C} \to \mathsf{Set}$ funktörü, $\mathcal{C}^{\mathrm{op}}$ üzerinde bir ön demettir ve $\operatorname{Hom}_{\mathcal{C}^{\mathrm{op}}}(-, A) = \operatorname{Hom}_{\mathcal{C}}(A, -)$. Böylece lemmanın ikinci bir biçimi vardır.

::: corollary cor:yon-covariant (Kovaryant Yoneda lemması)
$\mathcal{C}$ yerel olarak küçük bir kategori, $G \colon \mathcal{C} \to \mathsf{Set}$ bir funktör ve $A$ bir nesne olsun. $\alpha \mapsto \alpha_A(1_A)$ fonksiyonu, $\operatorname{Nat}(\operatorname{Hom}(A, -), G)$ kümesinden $G(A)$ kümesine birebir örten bir fonksiyondur. Tersi, $a \in G(A)$ elemanını, $f \colon A \to Y$ için $f \mapsto G(f)(a)$ bileşenlerine sahip dönüşüme gönderir.
:::

::: proof
@thm:yon-lemma teoremini $\mathcal{C}^{\mathrm{op}}$ üzerindeki $G$ ön demetine ve $A$ nesnesine uygulayın. $\mathcal{C}$'nin bir $f \colon A \to Y$ morfizması, $\mathcal{C}^{\mathrm{op}}$'un bir $Y \to A$ morfizmasıdır ve $G$ onu $G(f)$'ye gönderir.
:::

::: lean cor:yon-covariant
:::

Kovaryant biçim, işlemler hakkındaki bir soruyu yanıtlar. $U \colon \mathsf{Grp} \to \mathsf{Set}$ unutkan funktör olsun. Bir $\tau \colon U \Rightarrow U$ doğal dönüşümü, her grup için bir $\tau_G \colon G \to G$ fonksiyonudur ve her $\psi$ homomorfizması için $\psi(\tau_G(g)) = \tau_{G'}(\psi(g))$ sağlanır. $g \mapsto g^n$ fonksiyonları bu türden işlemlerdir. Başkaları var mı? @ex:yon-representable gereğince $U \cong \operatorname{Hom}(\mathbb{Z}, -)$. Dolayısıyla @cor:yon-covariant gereğince işlemler, $U(\mathbb{Z}) = \mathbb{Z}$ kümesinin elemanlarıyla eşleşir ve $n$ için olan işlem $g \mapsto g^n$'dir. Bütün gruplar üzerinde tanımlı, bütün homomorfizmalarla değişmeli olan tek değişkenli her işlem bir kuvvettir.

::: check chk:yon-lemma
1. $\mathsf{Set}$ üzerindeki $\mathcal{P}$ ön demeti ve $X = \{1, 2, 3\}$ için, $S = \{1, 2\}$ olmak üzere $\alpha^S$ dönüşümünü, $f(a) = 1$, $f(b) = 3$ olan $f \colon \{a, b\} \to X$ fonksiyonunda yazın.
2. $F$, tek bir köşesi ve iki ilmeği olan çizge olsun. $\operatorname{Hom}(-, 1)$'den $F$'ye kaç çizge morfizması vardır?
3. @cor:yon-covariant gereğince, $\mathsf{CRing} \to \mathsf{Set}$ unutkan funktöründen kendisine kaç doğal dönüşüm vardır? Bunları betimleyin.
:::
