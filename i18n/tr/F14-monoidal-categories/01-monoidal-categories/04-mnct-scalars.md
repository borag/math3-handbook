---
title: Skalerler
source: content/F14-monoidal-categories/01-monoidal-categories/04-mnct-scalars.md
source_hash: "a6ada0df"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Birimin endomorfizmaları, @sec:mnct-opening içindeki her örnekte neden değişmelidir? $\operatorname{End}(I)$ kümesinin iki çarpımı vardır. Biri $s \circ t$ bileşkesidir, öbürü $s \otimes t$'den gelir. Yer değiştirme yasası @eq:mnct-interchange bunları birbirine bağlar ve bu yeterlidir.

## Bir küme üzerinde iki çarpım

::: theorem thm:mnct-eckmann-hilton (Eckmann-Hilton argümanı)
$S$, $\cdot$ ve $\star$ ile gösterilen iki çarpımı olan bir küme olsun. $e$, $\cdot$ için iki taraflı bir birim, $e'$ ise $\star$ için iki taraflı bir birim olsun. Bütün $a, b, c, d \in S$ için
$$ (a \star b) \cdot (c \star d) = (a \cdot c) \star (b \cdot d) $$ {#eq:mnct-two-products}
olduğunu varsayalım. O zaman $e = e'$ olur, iki çarpım eşittir ve bu çarpım değişmeli ve birleşmelidir.
:::

::: proof
Önce birimleri karşılaştıralım:
$$ e = e \cdot e = (e \star e') \cdot (e' \star e) = (e \cdot e') \star (e' \cdot e) = e' \star e' = e' . $$
Bundan sonra $e$ her iki çarpımın birimidir. $a, b \in S$ için
$$ a \cdot b = (a \star e) \cdot (e \star b) = (a \cdot e) \star (e \cdot b) = a \star b , $$
$$ a \cdot b = (e \star a) \cdot (b \star e) = (e \cdot b) \star (a \cdot e) = b \star a . $$
Demek ki bütün $a$ ve $b$ için $a \cdot b = a \star b = b \star a$ olur ve çarpım değişmelidir. Birleşme yasası için @eq:mnct-two-products eşitliğini, her iki rolde de aynı çarpımla kullanırız:
$$ (a \cdot b) \cdot c = (a \cdot b) \cdot (e \cdot c) = (a \cdot e) \cdot (b \cdot c) = a \cdot (b \cdot c) . $$
:::

Buna **Eckmann-Hilton argümanı** (Eckmann-Hilton argument) denir. @fig:mnct-eckmann-hilton bunu bir hareket olarak gösterir. Birleşme yasasını varsaymadığımıza dikkat edin.

::: figure fig:mnct-eckmann-hilton {fig=f14-mnct-eckmann-hilton width=0.95}
Eckmann-Hilton argümanı. Yan yana duran kutular $\cdot$ ile, üst üste duran kutular $\star$ ile çarpılır. Yer değiştirme yasası gereğince, dört kutudan oluşan bir karenin, önce sütunları da çarpsak önce satırları da çarpsak, bir tek değeri vardır. $e$ yazılı kutular boş yerdir. Bu yüzden $a$, $b$'nin üstündeki yerinden $b$'nin altındaki bir yere geçebilir ve beş kare aynı değere sahiptir.
:::

## Birimin endomorfizmaları

::: corollary cor:mnct-scalars (Skalerler değişmeli bir monoid oluşturur)
$\mathcal{C}$ bir monoidal kategori olsun. $s, t \in \operatorname{End}(I)$ için
$$ s \circ t = t \circ s = \lambda_I \circ (s \otimes t) \circ \lambda_I^{-1} . $$
Demek ki $\operatorname{End}(I)$, çarpımı bileşke olan değişmeli bir monoiddir.
:::

::: proof
$s \cdot t = s \circ t$ ve $s \star t = \lambda_I \circ (s \otimes t) \circ \lambda_I^{-1}$ olsun. $\cdot$ çarpımının birimi $1_I$'dir. Bu, $\star$ çarpımının da bir birimidir: $\lambda$'nın doğallığı $1_I \star t = t$ verir. $\rho$'nun doğallığı $\rho_I \circ (s \otimes 1_I) \circ \rho_I^{-1} = s$ verir ve bu, $s \star 1_I$'ye eşittir, çünkü @thm:mnct-kelly gereğince $\rho_I = \lambda_I$ olur. $\otimes$ için yer değiştirme yasası şunu verir:
$$ (a \star b) \circ (c \star d) = \lambda_I \circ ((a \circ c) \otimes (b \circ d)) \circ \lambda_I^{-1} = (a \circ c) \star (b \circ d) . $$
Demek ki @thm:mnct-eckmann-hilton uygulanabilir.
:::

@sec:mnct-opening içindeki üç önerme, bu sonucun kümeler, vektör uzayları ve funktörler için hâlidir. $\operatorname{End}(I)$'nın bir elemanına **monoidal kategorinin skaleri** (scalar of a monoidal category) denir. $K$-uzayları, temsiller ve matrisler için skalerler $K$'nin elemanlarıdır. $\mathsf{Rel}$ içinde iki skaler vardır, boş bağıntı ve birim, ve çarpım “ve” sözcüğüdür.

## İki etki

Bir monoidal kategoride bir morfizmayı bir skalerle çarpmanın iki yolu vardır. $s \in \operatorname{End}(I)$ ve $f \colon A \to B$ için şöyle tanımlayalım:
$$ s \cdot f = \lambda_B \circ (s \otimes f) \circ \lambda_A^{-1} , \qquad f \cdot s = \rho_B \circ (f \otimes s) \circ \rho_A^{-1} . $$ {#eq:mnct-actions}
Her ikisi de $A \to B$ morfizmasıdır. Yer değiştirme yasası ve $\lambda$'nın doğallığı gereğince birincisi şudur:
$$ s \cdot f = (s \cdot 1_B) \circ f = f \circ (s \cdot 1_A) . $$ {#eq:mnct-left-action}
Demek ki $1_I \cdot f = f$ ve $(s \circ t) \cdot f = (s \cdot 1_B) \circ (t \cdot 1_B) \circ f = s \cdot (t \cdot f)$ olur. $\operatorname{End}(I)$ monoidi $\operatorname{Hom}(A, B)$ üzerinde soldan ve aynı şekilde sağdan etki eder. Doğrusal dönüşümler için iki etki aynıdır. Genel olarak da böyle midir?

::: proposition prop:mnct-two-actions (İki etki farklıdır)
Öyle bir monoidal kategori, içinde bir $A$ nesnesi ve bir $s$ skaleri vardır ki $s \cdot 1_A \neq 1_A \cdot s$ olur. $(\mathbb{C}, \mathbb{C})$-çift modülleri kategorisinde $A = \overline{\mathbb{C}}$, şu etkilerle birlikte $\mathbb{C}$ grubu olsun:
$$ c \cdot z = cz , \qquad z \cdot c = z \bar{c} \qquad (c \in \mathbb{C}, \ z \in \overline{\mathbb{C}}) . $$
$s$, $I = \mathbb{C}$ üzerindeki $z \mapsto iz$ skaleri olsun. O zaman $s \cdot 1_A$, $i$ ile çarpmadır ve $1_A \cdot s$, $-i$ ile çarpmadır.
:::

::: proof
$\overline{\mathbb{C}}$ üzerindeki iki etki birbiriyle değişmelidir, bu yüzden o bir çift modüldür. $s$ dönüşümü bir çift modül morfizmasıdır, çünkü $i(czd) = c(iz)d$ olur. Şimdi bir $z \in \overline{\mathbb{C}}$ elemanını izleyelim. Solda, sırasıyla
$$ z \mapsto 1 \otimes z \mapsto i \otimes z \mapsto iz , $$
$\lambda^{-1}$, $s \otimes 1$ ve $\lambda$ ile ilerleriz. Sağda ise şunu buluruz:
$$ z \mapsto z \otimes 1 \mapsto z \otimes i \mapsto z \cdot i = z \bar{\imath} = -iz . $$
Bunlar $z = 1$ için farklıdır.
:::

Demek ki bir skalerin bir nesnenin bir tarafından öbür tarafına geçemediği durumlar vardır. $K$ üzerinde doğrusal bir monoidal kategoride (@def:mnct-linear) bu durum, $c \in K$ olmak üzere $c 1_I$ skalerleri için ortaya çıkamaz: $\otimes$ çift doğrusal olduğundan her iki etki de $f$'yi $cf$'ye gönderir. @prop:mnct-two-actions ile bir çelişki yoktur. Bütün $(\mathbb{C}, \mathbb{C})$-çift modüllerinin kategorisi $\mathbb{Q}$ üzerinde doğrusal bir monoidal kategoridir ve oradaki $s$ skaleri, $c \in \mathbb{Q}$ olmak üzere $c 1_I$ biçiminde değildir.

## Bir halkanın merkezi

Modüller üzerindeki funktörler için skalerler bilinen bir nesnedir.

::: proposition prop:mnct-center (Modüller üzerindeki funktörlerin skalerleri)
$R$ bir halka ve $\mathsf{Mod}_R$ sol $R$-modüllerin kategorisi olsun. $\mathsf{Mod}_R \to \mathsf{Mod}_R$ funktörlerinin monoidal kategorisinde $\operatorname{End}(I)$ monoidi $R$'nin merkezine izomorftur. Merkezî $c$ elemanı, bileşenleri $M \to M$, $m \mapsto cm$ olan doğal dönüşüme karşılık gelir.
:::

::: proof
$c$ merkezî olsun (@def:rng-center). $m \mapsto cm$ dönüşümü $R$-doğrusaldır, çünkü $c(rm) = r(cm)$ olur; ayrıca her $R$-doğrusal $M \to N$ dönüşümüyle değişmelidir. Demek ki bu bir $\theta^c \colon 1 \Rightarrow 1$ doğal dönüşümüdür ve $\theta^c \circ \theta^d = \theta^{cd}$ olur.

Tersine, $\theta \colon 1 \Rightarrow 1$ doğal olsun ve $c = \theta_R(1) \in R$ olsun. Bir $M$ modülü ve $m \in M$ için $f \colon R \to M$, $r \mapsto rm$ dönüşümü $R$-doğrusaldır, bu yüzden
$$ \theta_M(m) = \theta_M(f(1)) = f(\theta_R(1)) = cm . $$
$M = R$ için bu, $\theta_R(r) = cr$ verir. Ama $\theta_R$ $R$-doğrusaldır, bu yüzden $\theta_R(r) = r \theta_R(1) = rc$ olur. Demek ki $c$ merkezîdir ve $\theta = \theta^c$ olur. Farklı merkezî elemanlar $1 \in R$'de farklı değerler verir.
:::

Demek ki $R$'nin merkezini, $R$ olmadan, modüllerin kategorisinden okuyabiliriz. Bir $\mathsf{Mod}_R \simeq \mathsf{Mod}_{R'}$ denkliği, birim funktörlerden birinin doğal endomorfizmalarını öbürününkilere taşır. A6'da bu, $R$ ve $R'$ halkalarının merkezlerinin o zaman halka olarak izomorf olduğunu ispatlar (@thm:mrt-center).

::: check chk:mnct-scalars
1. @cor:mnct-scalars sonucunun ispatı Kelly teoremini nerede kullanır?
2. $\{0, 1\}$ üzerinde, her ikisinin de birimi $1$ olan iki farklı çarpım bulun. @eq:mnct-two-products eşitliğinin sağlanmadığı elemanlar bulun.
3. $R$, $K$ üzerindeki $2 \times 2$ matrislerin halkası olduğunda $\mathsf{Mod}_R \to \mathsf{Mod}_R$ funktörleri için $\operatorname{End}(I)$'yı bulun.
:::
