---
title: Yoneda lemması
source: content/F14-monoidal-categories/07-enriched-categories/06-enrc-yoneda.md
source_hash: "1c90d5c0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Dört arkadaş uzun bir sokakta, $0$, $1$, $4$ ve $6$ numaralarda oturuyor. $1$'den $6$'ya ne kadar uzaklık olduğunu bilmek istiyorsunuz, ama her $z$ arkadaşı size yalnızca $d(z, 6)$ ve $d(z, 1)$ uzaklıklarını söylüyor. $d(z, 6) - d(z, 1)$ farkı $0$'daki ve $1$'deki arkadaşlar için $5$, $4$'teki için $-1$, $6$'daki için $-5$'tir. En büyük fark cevaptır. Bu neden her zaman işe yarar?

## Zayıf biçim

Kovaryant Yoneda lemmasında (@cor:yon-covariant) bir $u \in F(a)$ elemanı $\operatorname{Hom}(a, b) \to F(b)$, $f \mapsto F(f)(u)$ dönüşümünü verir. Zenginleştirilmiş durumda bunun için @eq:enrc-action içinde $f \cdot u$ yazdık.

::: theorem thm:enrc-weak-yoneda (Zayıf Yoneda lemması)
$\mathcal{V}$ bir kapalı monoidal kategori, $\mathcal{A}$ bir $\mathcal{V}$-kategorisi, $a$, $\mathcal{A}$'nın bir nesnesi ve $F \colon \mathcal{A} \to \mathcal{V}$ bir $\mathcal{V}$-funktörü olsun. $\theta \mapsto \theta_a^\flat \circ j_a$ fonksiyonu, $\mathcal{A}(a, -) \Rightarrow F$ $\mathcal{V}$-doğal dönüşümlerinden $I \to F(a)$ morfizmalarına birebir örten bir fonksiyondur. Tersi, $u$'yu $\theta_b^\flat = 1_{\mathcal{A}(a, b)} \cdot u \colon \mathcal{A}(a, b) \to F(b)$ olan dönüşüme gönderir.
:::

::: proof
Bir $\theta_b \colon I \to [\mathcal{A}(a, b), F(b)]$ ailesi, bir $\theta_b^\flat \colon \mathcal{A}(a, b) \to F(b)$ ailesidir. @eq:enrc-natural eşitliğine $\flat$ uygular ve @eq:enrc-flat-dot kullanırız. Demek ki $\theta$ ancak ve ancak bütün $f \colon X \to \mathcal{A}(b, c)$ ve $g \colon Y \to \mathcal{A}(a, b)$ için şu eşitlik geçerli ise $\mathcal{V}$-doğaldır:
$$ \theta_c^\flat \circ (f \cdot g) = f \cdot (\theta_b^\flat \circ g) . $$ {#eq:enrc-equivariant}
$\theta$, $\mathcal{V}$-doğal ve $u = \theta_a^\flat \circ j_a$ olsun. $\mathcal{A}(a, c)$'nin birim morfizması $f$ ve $g = j_a$ için $f \cdot j_a = f$'dir, dolayısıyla @eq:enrc-equivariant, $\theta_c^\flat = 1_{\mathcal{A}(a, c)} \cdot u$ olur. Demek ki $u$, $\theta$'yı belirler.

Tersine, $u \colon I \to F(a)$ herhangi bir morfizma ve $\theta_b^\flat = 1_{\mathcal{A}(a, b)} \cdot u$ olsun. O zaman her $g$ için $\theta_b^\flat \circ g = g \cdot u$ olur ve @eq:enrc-equivariant, @eq:enrc-action içindeki $(f \cdot g) \cdot u = f \cdot (g \cdot u)$ yasasıdır. Bu $\theta$'ya karşılık gelen morfizma $\theta_a^\flat \circ j_a = j_a \cdot u = u$'dur.
:::

Zayıf biçim $I \to F(a)$ noktalarından söz eder. $\mathcal{V} = [0, \infty]$ için böyle bir nokta $0 \ge F(a)$ eşitsizliğidir, dolayısıyla bize yalnızca $F(a) = 0$ olup olmadığını söyler. Arkadaşlar daha fazlasını bilir.

## Güçlü biçim

Yalnızca noktalarını değil $F(a)$ nesnesini elde etmek için $I$ yerine herhangi bir $X$ koyarız. İspat aynı kalır, ama $X$, $\mathcal{A}(b, c)$'nin öbür yanına geçmelidir, bu yüzden simetriye ihtiyacımız vardır.

::: theorem thm:enrc-strong-yoneda (Güçlü Yoneda lemması)
$\mathcal{V}$ bir kapalı simetrik monoidal kategori, $\mathcal{A}$ bir $\mathcal{V}$-kategorisi, $a$, $\mathcal{A}$'nın bir nesnesi ve $F \colon \mathcal{A} \to \mathcal{V}$ bir $\mathcal{V}$-funktörü olsun.

1. $\mathcal{V}$ içindeki her $X$ için $\theta \mapsto \theta_a^\flat \circ (1_X \otimes j_a)$ fonksiyonu, $\mathcal{A}(a, -)$'den $F$'ye $X$ biçimli dönüşümlerden $X \to F(a)$ morfizmalarına birebir örten bir fonksiyondur. $X$'e göre doğaldır.
2. $\mathcal{A}$ küçük ise ve $\mathcal{V}$'nin bütün küçük limitleri varsa $\omega_a^\flat \circ (1 \otimes j_a)$, $\mathcal{V}$'nin bir izomorfizmasıdır:
$$ [\mathcal{A}, \mathcal{V}](\mathcal{A}(a, -), F) \cong F(a) . $$ {#eq:enrc-yoneda}
:::

::: proof
$\theta_b \colon X \to [\mathcal{A}(a, b), F(b)]$ bir aile olsun; o zaman $\theta_b^\flat \colon X \otimes \mathcal{A}(a, b) \to F(b)$'dir. Daha önce olduğu gibi @eq:enrc-family eşitliğine $\flat$ uygularız. $B = \mathcal{A}(b, c)$ ve $A = \mathcal{A}(a, b)$ yazın. Aile ancak ve ancak şu eşitlik geçerli ise $X$ biçimli bir dönüşümdür:
$$ \theta_c^\flat \circ (1_X \otimes M) = (1_B \cdot \theta_b^\flat) \circ (\sigma_{X, B} \otimes 1_A) \colon X \otimes B \otimes A \to F(c) . $$ {#eq:enrc-equivariant-shape}
Bu geçerli olsun ve $u = \theta_a^\flat \circ (1_X \otimes j_a)$ alın. $b = a$ için $1_X \otimes 1_B \otimes j_a$ ile bileşke alırız. Solda $M \circ (1_B \otimes j_a) = 1_B$'dir ve şunu elde ederiz:
$$ \theta_c^\flat = (1_B \cdot u) \circ \sigma_{X, B} , \qquad B = \mathcal{A}(a, c) . $$ {#eq:enrc-yoneda-inverse}
Demek ki $u$, $\theta$'yı belirler. Tersine, $u \colon X \to F(a)$ verilmiş olsun ve $\theta$'yı @eq:enrc-yoneda-inverse ile tanımlayın. $\sigma$'nın doğallığı, birinci altıgen ve @eq:enrc-action gereğince
$$ \begin{aligned} \theta_c^\flat \circ (1_X \otimes M) &= (M \cdot u) \circ \sigma_{X, B \otimes A} = (1_B \cdot (1_A \cdot u)) \circ (1_B \otimes \sigma_{X, A}) \circ (\sigma_{X, B} \otimes 1_A) \\ &= (1_B \cdot \theta_b^\flat) \circ (\sigma_{X, B} \otimes 1_A) , \end{aligned} $$
olur; bu, @eq:enrc-equivariant-shape eşitliğidir. Bu $\theta$'nın morfizması $(1 \cdot u) \circ \sigma_{X, \mathcal{A}(a, a)} \circ (1_X \otimes j_a) = (j_a \cdot u) \circ \sigma_{X, I} = u$'dur. $v \colon X' \to X$ için $\theta_b \circ v$ ailesi $u \circ v$'ye gider, dolayısıyla birebir örten fonksiyon $X$'e göre doğaldır.

Madde 2 için @prop:enrc-functor-category, $v \mapsto (\omega_b \circ v)_b$'nin $\mathcal{V}(X, [\mathcal{A}, \mathcal{V}](\mathcal{A}(a, -), F))$'den $X$ biçimli dönüşümlere birebir örten doğal bir fonksiyon olduğunu söyler. Madde 1 ile birlikte $v \mapsto \omega_a^\flat \circ (1 \otimes j_a) \circ v$, her $X$ için $\mathcal{V}(X, F(a))$ üzerine birebir örten bir fonksiyondur. @cor:yon-iso gereğince bu morfizma bir izomorfizmadır.
:::

$F = \mathcal{A}(b, -)$ için ve $\mathcal{A}$ yerine $\mathcal{A}^{\mathrm{op}}$ konularak (@prop:enrc-opposite) madde 2'deki izomorfizma şu olur:
$$ [\mathcal{A}^{\mathrm{op}}, \mathcal{V}](\mathcal{A}(-, a), \mathcal{A}(-, b)) \cong \mathcal{A}(a, b) . $$ {#eq:enrc-embedding}

## Bütün noktalara uzaklıklar

::: corollary cor:enrc-kuratowski (Uzaklıklar için Yoneda)
$X$ bir Lawvere metrik uzayı olsun.

1. $g \colon X \to [0, \infty]$ bütün $x$, $y$ için $g(y) \le g(x) + d(x, y)$ koşulunu sağlasın. O zaman her $a$ noktası için $g(a) = \sup_{x} (g(x) - d(a, x))^+$ olur.
2. Bütün $x$ ve $y$ noktaları için
$$ d(x, y) = \sup_{z \in X} \bigl( d(z, y) - d(z, x) \bigr)^+ , $$ {#eq:enrc-kuratowski}
olur ve supremuma $z = x$'te ulaşılır.
3. $f, f' \colon X \to [0, \infty]$ fonksiyonlarının uzaklığı $\sup_z (f'(z) - f(z))^+$ ise $x \mapsto d(-, x)$ dönüşümü bütün uzaklıkları korur. Bir $X$ metrik uzayı için ayrıca $d(x, y) = \sup_z |d(z, y) - d(z, x)|$ olur.
:::

::: proof
Madde 1, $\mathcal{V} = [0, \infty]$ ve $F = g$ için @eq:enrc-yoneda izomorfizmasıdır. @eq:enrc-sup gereğince @eq:enrc-yoneda sol tarafı $\sup_x [d(a, x), g(x)]$'tir ve @eq:enrc-hom formülü verir. $[0, \infty]$'un izomorf nesneleri eşittir. Madde 2, aynı biçimde @eq:enrc-embedding izomorfizmasıdır. $z = x$ için terim $(d(x, y) - 0)^+$'dır. Madde 3, madde 2'yi fonksiyonların bir uzaklığı olarak okur. Bir metrik uzayda $|d(z, y) - d(z, x)|$, $(d(z, y) - d(z, x))^+$ ile $(d(z, x) - d(z, y))^+$'dan büyük olanıdır ve her iki supremum da $d(x, y)$'dir.
:::

Madde 2'yi elle de kontrol edebilirsiniz. $d(z, y) \le d(z, x) + d(x, y)$ üçgen eşitsizliği, bazı uzaklıklar $\infty$ olsa da, hiçbir terimin $d(x, y)$'den büyük olmadığını söyler. @fig:enrc-yoneda noktaları fonksiyonlar olarak gösteriyor.

::: figure fig:enrc-yoneda {fig=f14-enrc-yoneda width=0.95}
Doğrunun $p = 0, 1, 4, 6$ noktaları; her biri $z \mapsto d(z, p) = |z - p|$ fonksiyonuyla gösterilmiştir. $z = 0$ ve $z = 1$'deki düşey çubuklar $d(z, 6) - d(z, 1)$ farklarını gösterir. Her ikisi de $1$'den $6$'ya uzaklık olan $5$'tir.
:::

::: example ex:enrc-four-points (Dört arkadaş)
$|x - y|$ ile $X = \{0, 1, 4, 6\}$ olsun ve $x = 1$, $y = 6$ alın. @eq:enrc-kuratowski içindeki terimler $z = 0, 1, 4, 6$ için $(6 - 1)^+ = 5$, $(5 - 0)^+ = 5$, $(2 - 3)^+ = 0$ ve $(0 - 5)^+ = 0$'dır. $5$ supremumuna $z = 0$ ve $z = 1$'de ulaşılır.
:::

Kuratowski, 1935'te $d(-, x)$ fonksiyonlarını, her sınırlı metrik uzayı düzgün uzaklıklı bir normlu fonksiyon uzayının içine yerleştirmek için kullandı [@kuratowski1935].

::: check chk:enrc-yoneda
1. @thm:enrc-weak-yoneda teoremini doğruluk değerleri için ifade edin. Bu, ön sıralamalar hakkında hangi ifadedir?
2. Kasabada $x = c$ ve $y = b$ için @eq:enrc-kuratowski içindeki terimleri hesaplayın.
3. @thm:enrc-strong-yoneda ispatındaki hangi adım bir örgü olmadan geçersiz olur?
:::
