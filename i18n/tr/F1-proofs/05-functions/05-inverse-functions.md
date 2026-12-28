---
title: Ters fonksiyonlar
source: content/F1-proofs/05-functions/05-inverse-functions.md
source_hash: "edce2110"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$f(x) = 3x + 2$ fonksiyonu önce 3 ile çarpar, sonra 2 ekler. Bunu geri almak için önce 2 çıkarır, sonra 3'e bölersiniz. Bunu yapan $g(y) = \tfrac{y - 2}{3}$ fonksiyonu $f$'nin tersidir. Bu kısım hangi fonksiyonların geri alınabileceğini sorar ve cevap şu: tam da birebir örten fonksiyonlar.

## Bir fonksiyonun tersi

::: definition def:inverse-function (Ters fonksiyon)
$f \colon A \to B$ olsun. Bir $g \colon B \to A$ fonksiyonu şu iki eşitliği sağlıyorsa $g$'ye $f$'nin bir **ters fonksiyon**u (inverse function) denir:
$$ g \circ f = \operatorname{id}_A \qquad\text{ve}\qquad f \circ g = \operatorname{id}_B , $$
yani her $a \in A$ için $g(f(a)) = a$ ve her $b \in B$ için $f(g(b)) = b$ olmalıdır. Tersi olan bir fonksiyona tersinir denir.
:::

::: lean def:inverse-function
:::

İki eşitlik de gereklidir. Birincisi $g$'nin $f$'yi geri aldığını söyler. İkincisi $f$'nin $g$'yi geri aldığını söyler. $f(x) = 3x + 2$ ve $g(y) = \tfrac{y - 2}{3}$ için ikisini de kontrol ediyoruz:
$$ g(f(x)) = \frac{(3x + 2) - 2}{3} = x, \qquad f(g(y)) = 3 \cdot \frac{y - 2}{3} + 2 = y . $$

Bir fonksiyonun en çok bir tersi vardır. $g$ ve $h$ fonksiyonlarının $f$'nin tersleri olduğunu varsayalım. O zaman @prop:fun-comp-assoc gereğince
$$ g = g \circ \operatorname{id}_B = g \circ (f \circ h) = (g \circ f) \circ h = \operatorname{id}_A \circ h = h . $$
Yani “tersi” diyebiliriz ve onu $f^{-1}$ diye yazarız. $f$ ve $f^{-1}$ birbirini geri alır, bu yüzden $f$, $f^{-1}$'in tersidir ve $(f^{-1})^{-1} = f$ olur.

## Ters fonksiyonlar ve birebir örten fonksiyonlar

::: theorem thm:bijective-iff-inverse (Bir fonksiyon ancak ve ancak birebir örten ise tersinirdir)
Bir $f \colon A \to B$ fonksiyonunun, ancak ve ancak $f$ birebir örten ise bir ters fonksiyonu vardır.
:::

::: proof
Önce $f$'nin bir $g$ tersi olduğunu varsayalım. $f$'nin birebir olduğunu göstermek için $f(a) = f(a')$ olsun. İki tarafa $g$ uygulayın: $g(f(a)) = g(f(a'))$, yani $a = a'$. $f$'nin örten olduğunu göstermek için $b \in B$ alın. O zaman $a = g(b)$, $A$'nın bir elemanıdır ve $f(a) = f(g(b)) = b$ olur. Demek ki $f$ birebir örtendir.

Şimdi $f$'nin birebir örten olduğunu varsayalım. $b \in B$ alın. $f$ örten olduğu için $f(a) = b$ olan bir $a \in A$ vardır. $f$ birebir olduğu için böyle yalnızca bir $a$ vardır: $f(a) = b = f(a')$ ise $a = a'$ olur. Yani $b$'yi, $f(a) = b$ olan tek $a \in A$ elemanına gönderen kural, her $b \in B$ elemanına $A$'nın tek bir elemanını karşılık getirir. Bu kural bir $g \colon B \to A$ fonksiyonu tanımlar. Tanımı gereği her $b \in B$ için $f(g(b)) = b$ olur. Her $a \in A$ için $g(f(a))$ elemanı, $f$'nin $f(a)$'ya gönderdiği tek elemandır. $a$'nın kendisi de böyle bir eleman olduğundan $g(f(a)) = a$ olur. Yani $g$, $f$'nin bir tersidir.
:::

::: lean thm:bijective-iff-inverse
:::

İspat, tersin nasıl bulunacağını da söyler: $f(a) = b$ denklemini $a$ için çözün. Denklemin her $b$ için tek bir çözümü varsa, çözüm $f^{-1}(b)$ olur. Bu, @def:preimage tanımındaki gösterimi açıklar. $f$ birebir örten olduğunda $f^{-1}(\{b\})$ ters görüntüsü, bir elemanlı $\{f^{-1}(b)\}$ kümesidir. Böylece $f^{-1}$'in iki anlamı birbiriyle uyuşur.

::: example ex:fun-inverse-root (Ters fonksiyon olarak karekök)
$h \colon [0, \infty) \to [0, \infty)$, $h(x) = x^2$ fonksiyonu @pit:fun-domain-codomain-matter gereğince birebir örtendir. Tersi $h^{-1}(y) = \sqrt{y}$ olur. Gerçekten, $x \geq 0$ için $\sqrt{x^2} = x$ ve $y \geq 0$ için $(\sqrt{y})^2 = y$ olur. Bütün $\mathbb{R}$ üzerinde birinci eşitlik bozulur: $\sqrt{(-3)^2} = 3$.
:::

$f \colon \mathbb{R} \to \mathbb{R}$ fonksiyonunun ya da bir kısmının tersi varsa, $f^{-1}$'in grafiği, $f$'nin grafiğinin $y = x$ doğrusuna göre yansımasıdır. $(a, b)$ noktasının $f$'nin grafiği üzerinde olması $b = f(a)$ demektir, yani $a = f^{-1}(b)$ demektir, yani $(b, a)$ noktasının $f^{-1}$'in grafiği üzerinde olması demektir. $y = x$ doğrusuna göre yansıma iki koordinatın yerini değiştirir. @fig:inverse-mirror içindeki resim bunu kare ve karekök için gösteriyor.

::: figure fig:inverse-mirror {fig=f1-inverse-mirror width=0.5}
$0 \leq x \leq 2$ için $y = x^2$ grafiği ve tersi $y = \sqrt{x}$ grafiği. Birinci grafiğin $(1.5, 2.25)$ noktası ile ikincinin $(2.25, 1.5)$ noktası, kesikli $y = x$ doğrusuna göre birbirinin yansımasıdır.
:::

::: proposition prop:fun-inverse-composite (Bir bileşkenin tersi)
$f \colon A \to B$ ve $g \colon B \to C$ birebir örten ise $(g \circ f)^{-1} = f^{-1} \circ g^{-1}$ olur.
:::

::: proof
$g \circ f$ bileşkesi @cor:fun-comp-bijective gereğince birebir örtendir, dolayısıyla tersi vardır. $f^{-1} \circ g^{-1}$ fonksiyonunun @def:inverse-function tanımındaki iki eşitliği sağladığını kontrol ederiz. Birleşme özelliğini kullanarak
$$ (f^{-1} \circ g^{-1}) \circ (g \circ f) = f^{-1} \circ (g^{-1} \circ g) \circ f = f^{-1} \circ \operatorname{id}_B \circ f = f^{-1} \circ f = \operatorname{id}_A , $$
ve aynı biçimde $(g \circ f) \circ (f^{-1} \circ g^{-1}) = \operatorname{id}_C$ olur. Ters tek olduğundan o, $f^{-1} \circ g^{-1}$'dir.
:::

::: lean prop:fun-inverse-composite
:::

Önce çorap, sonra ayakkabı giyersiniz. Bunu geri almak için önce ayakkabıları, sonra çorapları çıkarırsınız. Sıra tersine döner, önermedeki gibi.

## Sol ve sağ tersler

Birebir örten olmayan bir fonksiyonun tersi yoktur. Ama onu tek yönden geri alan bir fonksiyonu olabilir.

::: definition def:left-inverse (Sol ve sağ tersler)
$f \colon A \to B$ olsun. $g \circ f = \operatorname{id}_A$ ise bir $g \colon B \to A$ fonksiyonuna $f$'nin bir **sol ters**i (left inverse) denir. $f \circ h = \operatorname{id}_B$ ise bir $h \colon B \to A$ fonksiyonuna $f$'nin bir **sağ ters**i (right inverse) denir.
:::

::: lean def:left-inverse
:::

“Sol” sözcüğü, $g \circ f$ içinde $g$'nin yerine işaret eder. Bir ters fonksiyon aynı anda hem sol ters hem sağ terstir.

::: proposition prop:left-inverse-injective (Tek yönlü tersler)
$f \colon A \to B$ olsun.

1. $f$'nin bir sol tersi varsa $f$ birebirdir.
2. $f$'nin bir sağ tersi varsa $f$ örtendir.
:::

::: proof
1. $g$ bir sol ters olsun ve $f(a) = f(a')$ olsun. O zaman $a = g(f(a)) = g(f(a')) = a'$ olur.
2. $h$ bir sağ ters olsun ve $b \in B$ alın. O zaman $a = h(b)$ için $f(a) = f(h(b)) = b$ olur.
:::

::: lean prop:left-inverse-injective
:::

Bunlar, @thm:bijective-iff-inverse ispatının ilk parçasının iki yarısıdır. Karşıtları da geçerlidir, ama bir koşulla ve yeni bir fikirle. @fig:left-right-inverse içindeki resim ikisini de gösteriyor.

::: figure fig:left-right-inverse {fig=f1-left-right-inverse width=0.95}
(a) Birebir bir $f$ (siyah) ve bir sol ters $g$ (renkli). $g$ fonksiyonu $f(1) = a$ elemanını 1'e, $f(2) = b$ elemanını 2'ye geri gönderir ve $f$'nin değeri olmayan $c$ elemanını 1'e gönderir. (b) Örten bir $f$ (siyah) ve bir sağ ters $h$ (renkli). $B$'nin her elemanı için $h$, $f$'nin ona gönderdiği elemanlardan birini seçer: $h(b) = 3$, ama $h(b) = 2$ de işe yarardı.
:::

$f \colon A \to B$ birebir olsun ve $A$'nın en az bir $a_0$ elemanı olsun. Bir sol ters $g$ kurarız. $f$'nin görüntü kümesindeki bir $b$ için $f(a) = b$ olan tek bir $a$ vardır ve $g(b) = a$ alırız. Görüntü kümesinin dışındaki $b$ için $g(b) = a_0$ alırız. O zaman her $a \in A$ için $g(f(a)) = a$ olur. Görüntü kümesinin dışındaki elemanlar için $a_0$ gerekir ve $A \neq \varnothing$ koşulu onu garanti eder. ($\varnothing$'den $B$'ye boş fonksiyon birebirdir, ama $B \neq \varnothing$ için $B$'den $\varnothing$'ye hiçbir fonksiyon yoktur.)

$f \colon A \to B$ örten olsun. Bir sağ ters $h$ için her $b \in B$ için boş olmayan $f^{-1}(\{b\})$ kümesinden bir $h(b)$ elemanı seçmeliyiz. $B$ sonlu olduğunda seçimleri birer birer yaparız. $B$ sonsuz olduğunda sonsuz sayıda seçimi aynı anda yapmamız gerekir ve kümelerin olağan aksiyomları, başka bir aksiyom olmadan bunun mümkün olduğunu ispatlamaz. Bu ek aksiyom seçim aksiyomudur: boş olmayan kümelerin her ailesi için, her kümeden bir eleman seçen bir fonksiyon vardır. @exr:fun-right-inverse-choice alıştırmasında sağ tersi bu aksiyomla kuruyorsunuz.

::: check chk:fun-inverses
1. $f \colon \mathbb{R} \to \mathbb{R}$, $f(x) = 5 - 2x$ fonksiyonunun tersini bulun ve @def:inverse-function tanımındaki iki eşitliği de kontrol edin.
2. $f \colon \{1, 2\} \to \{a, b, c\}$ fonksiyonu için $f(1) = c$ ve $f(2) = a$ olsun. $f$'nin birbirinden farklı iki sol tersini bulun. $f$'nin neden sağ tersi yoktur?
3. $f \colon \mathbb{R} \to \mathbb{R}$ birebir örten bir fonksiyon olsun. $(f^{-1} \circ f)(7)$ nedir? $f^{-1}(f^{-1}(f(f(7))))$ nedir?
:::
