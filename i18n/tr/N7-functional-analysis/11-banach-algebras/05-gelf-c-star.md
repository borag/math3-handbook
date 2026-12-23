---
title: "$C^*$-cebirleri"
source: content/N7-functional-analysis/11-banach-algebras/05-gelf-c-star.md
source_hash: "d4db8398"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\ell^1(\mathbb{Z})$'nin Gelfand dönüşümü $C(\mathbb{T})$ üzerine örten değildir, çünkü sürekli bir fonksiyonun Fourier serisi mutlak yakınsak olmayabilir. Çoğu eleman için normu da $\ell^1(\mathbb{Z})$'nin normundan küçüktür. Bu kısım bir involüsyon ekler ve dönüşümün $C(\Delta(A))$'nın tamamı üzerine bir izometri olduğu cebirleri bulur.

::: definition def:gelf-c-star (C*-cebiri)
Birimli bir $A$ Banach cebiri üzerinde bir involüsyon, $A$'dan kendisine, bütün $a, b \in A$ ve $z \in \mathbb{C}$ için aşağıdaki eşitlikleri sağlayan bir $a \mapsto a^*$ dönüşümüdür:
$$ (a + b)^* = a^* + b^* , \quad (z a)^* = \overline{z} \, a^* , \quad (a b)^* = b^* a^* , \quad a^{**} = a $$
Birimli ve her $a$ için $\lVert a^* \rVert = \lVert a \rVert$ olan bir involüsyonu bulunan bir Banach cebirine **Banach \*-cebiri** (Banach \*-algebra) denir. Aşağıdaki eşitliği sağlayan bir Banach \*-cebirine **C\*-cebiri** (C\*-algebra) denir:
$$ \lVert a^* a \rVert = \lVert a \rVert^2 \qquad (a \in A) . $$ {#eq:gelf-c-star}
:::

::: lean def:gelf-c-star
:::

Bir $a$ elemanı $a^* = a$ ise öz-eşlenik, $a^* a = a a^*$ ise normal, $a^* a = a a^* = 1$ ise üniterdir. $1^*$ bir birim olduğundan birim öz-eşleniktir: $1^* a = (a^* 1)^* = a$ ve aynı biçimde $a 1^* = a$ olur. Her $a$, aşağıdaki öz-eşlenik elemanlarla $a = h + i k$'dir:
$$ h = \tfrac12 (a + a^*) , \qquad k = \tfrac{1}{2 i} (a - a^*) . $$
$a$ tersinir ise $a^*$ tersinirdir ve $(a^*)^{-1} = (a^{-1})^*$ olur. Demek ki $\sigma(a^*) = \{ \overline{z} : z \in \sigma(a) \}$'dır.

## Örnekler

1. Bir $H \ne \{0\}$ Hilbert uzayı için $B(H)$, Bölüm 8'in $T \mapsto T^*$ Hilbert uzayı eşleniğiyle birlikte bir C*-cebiridir. İnvolüsyonun özdeşlikleri @thm:sptr-adjoint gereğince geçerlidir; bu teorem $\lVert T^* \rVert = \lVert T \rVert$ ve $\lVert T^* T \rVert = \lVert T \rVert^2$ eşitliklerini de verir.
2. $B(H)$'nin, $I$'yı ve her $T$ ile birlikte $T^*$'ı içeren kapalı bir alt cebiri, aynı norm ve involüsyonla bir C*-cebiridir. Örneğin $T \in B(H)$ için $C^*(T)$, $B(H)$'nin $I$, $T$ ve $T^*$'ı içeren en küçük kapalı alt cebiri olsun. Bu, $T$ ve $T^*$'ın polinomlarının kümesinin kapanışıdır.
3. Kompakt bir $K$ Hausdorff uzayı için $C(K)$, $f^* = \overline{f}$ ile değişmeli bir C*-cebiridir (@exr:gelf-c-star-ck).
4. $\ell^1(\mathbb{Z})$ üzerinde $(x^*)_n = \overline{x_{-n}}$, $\lVert x^* \rVert_1 = \lVert x \rVert_1$ olan bir involüsyon tanımlar. $W$ dilinde $f$'yi $\overline{f}$'ye gönderir. Demek ki $\ell^1(\mathbb{Z})$ bir Banach \*-cebiridir. Bir C\*-cebiri değildir (@exr:gelf-c-star-ck).

Örnek 2'de $T$ normal ise $T$ ve $T^*$'ın her polinomu öteki her polinomuyla değişmelidir, dolayısıyla $C^*(T)$ değişmelidir. $B(H)$'nin öz-eşlenik, normal ve üniter elemanları [[self-adjoint-operator|öz-eşlenik]], [[normal-operator|normal]] ve [[unitary-operator|üniter]] operatörlerdir.

## Bir $C^*$-cebirinde spektrum

Öz-eşlenik operatörler için @thm:sptr-self-adjoint spektrumun gerçek olduğunu, @thm:sptr-normal-radius ise normal bir $T$ için $r(T) = \lVert T \rVert$ olduğunu gösterdi. İki olgu da her C*-cebirinde geçerlidir. İspatlar yalnızca @eq:gelf-c-star eşitliğini kullanır.

::: proposition prop:gelf-self-adjoint-real (Öz-eşlenik ve normal elemanlar)
$A$ bir C*-cebiri olsun.

1. $h \in A$ öz-eşlenik ise $\sigma(h) \subseteq \mathbb{R}$ olur.
2. $a \in A$ normal ise $r(a) = \lVert a \rVert$ olur.
:::

::: proof
Madde 1 için, $\alpha, \beta$ gerçek olmak üzere $z = \alpha + i \beta \in \sigma(h)$ ve $t \in \mathbb{R}$ olsun. $(z + i t) - (h + i t) = z - h$ olduğundan $z + i t$ sayısı $\sigma(h + i t)$'dedir. Demek ki @prop:gelf-spectrum ve @eq:gelf-c-star gereğince şu geçerlidir:
$$ |z + i t|^2 \le \lVert h + i t \rVert^2 = \lVert (h - i t)(h + i t) \rVert = \lVert h^2 + t^2 \rVert \le \lVert h \rVert^2 + t^2 . $$
Sol taraf $\alpha^2 + \beta^2 + 2 \beta t + t^2$'dir. Demek ki her gerçek $t$ için $\alpha^2 + \beta^2 + 2 \beta t \le \lVert h \rVert^2$ olur ve bu, $\beta = 0$ olmasını zorunlu kılar.

Madde 2 için önce $h$ öz-eşlenik olsun. O zaman $\lVert h^2 \rVert = \lVert h^* h \rVert = \lVert h \rVert^2$ olur. $h$'nin kuvvetleri öz-eşleniktir, dolayısıyla tümevarımla $\lVert h^{2^k} \rVert = \lVert h \rVert^{2^k}$ elde edilir. $a$ normal ve $b = a^{2^k}$ olsun. $a$ ile $a^*$ değişmeli olduğundan $b^* b = (a^* a)^{2^k}$ olur ve $a^* a$ öz-eşleniktir. Demek ki şu geçerlidir:
$$ \lVert a^{2^k} \rVert^2 = \lVert (a^* a)^{2^k} \rVert = \lVert a^* a \rVert^{2^k} = \lVert a \rVert^{2^{k+1}} . $$
$n = 2^k$ boyunca @prop:gelf-radius, $r(a) = \lVert a \rVert$ verir.
:::

::: lean prop:gelf-self-adjoint-real
:::

Madde 2, bir C*-cebirinin normunun, cebiri tarafından belirlendiğini gösterir: $\lVert a \rVert^2 = \lVert a^* a \rVert = r(a^* a)$'dır ve spektral yarıçap yalnızca çarpımları ve tersleri kullanır.

## Karmaşık fonksiyonlar için Stone-Weierstrass

Gelfand ve Naimark teoremi, metrik olmak zorunda olmayan kompakt bir Hausdorff uzayı için Stone-Weierstrass teoremini gerektirir. N3 bu teoremi kompakt metrik uzaylar için ispatladı (@thm:sw-stone-weierstrass). Bölüm 7 onu her kompakt $K$ Hausdorff uzayı ve gerçek skalerler için ispatladı (@thm:wtop-de-branges). Biz karmaşık skalerlere geçiyoruz. $C(K)$'nin bir $\mathcal{B}$ alt cebiri, her $f \in \mathcal{B}$ için $\overline{f} \in \mathcal{B}$ ise öz-eşleniktir.

::: lemma lem:gelf-complex-sw (Karmaşık Stone-Weierstrass)
$K$ kompakt bir Hausdorff uzayı olsun ve $\mathcal{B}$, karmaşık $C(K)$'nin, sabitleri içeren ve $K$'nin noktalarını ayıran öz-eşlenik bir alt cebiri olsun. O zaman $\mathcal{B}$, $C(K)$ içinde yoğundur.
:::

::: proof
$\mathcal{B}_{\mathbb{R}}$, $\mathcal{B}$'deki gerçek fonksiyonların kümesi olsun. Bu, gerçek $C(K)$'nin gerçek bir alt cebiridir ve gerçek sabitleri içerir. $f \in \mathcal{B}$ için $\operatorname{Re} f = \frac12 (f + \overline{f})$ ve $\operatorname{Im} f = \operatorname{Re}(- i f)$, $\mathcal{B}_{\mathbb{R}}$'dedir. $f(s) \ne f(t)$ ise $\operatorname{Re} f$ ya da $\operatorname{Im} f$, $s$ ve $t$'de farklı değerler alır. Demek ki $\mathcal{B}_{\mathbb{R}}$ noktaları ayırır ve @thm:wtop-de-branges gereğince gerçek $C(K)$ içinde yoğundur. $g \in C(K)$ ve $\varepsilon > 0$ olsun. $\lVert \operatorname{Re} g - u \rVert_\infty < \varepsilon$ ve $\lVert \operatorname{Im} g - v \rVert_\infty < \varepsilon$ olan $u, v \in \mathcal{B}_{\mathbb{R}}$ alın. O zaman $u + i v \in \mathcal{B}$ ve $\lVert g - (u + i v) \rVert_\infty < 2 \varepsilon$ olur.
:::

::: lean lem:gelf-complex-sw
:::

Lemma, öz-eşleniklik olmadan bozulur. Disk cebiri sabitleri içerir ve $u(z) = z$'yi içerdiğinden $\overline{\mathbb{D}}$'nin noktalarını ayırır. Kapalıdır ve $C(\overline{\mathbb{D}})$'nin tamamı değildir (@exr:gelf-not-dense alıştırmasındaki yöntemin aynısıyla).

## Değişmeli Gelfand-Naimark teoremi

Birimli değişmeli C*-cebirlerinin tam olarak $C(K)$ cebirleri olduğunu söyleyen teoreme **değişmeli Gelfand-Naimark teoremi** (commutative Gelfand-Naimark theorem) denir.

::: theorem thm:gelf-naimark (Değişmeli Gelfand-Naimark)
$A$, birimli değişmeli bir C*-cebiri olsun. O zaman $a \mapsto \hat{a}$ Gelfand dönüşümü, $A$'dan $C(\Delta(A))$ üzerine, normu koruyan, çarpımları çarpımlara gönderen ve $\widehat{a^*} = \overline{\hat{a}}$ eşitliğini sağlayan birebir örten bir dönüşümdür.
:::

::: proof
Önce, her $\varphi$ karakteri için $\varphi(a^*) = \overline{\varphi(a)}$ olur. $h, k$ öz-eşlenik olmak üzere $a = h + i k$ yazın. @lem:gelf-character-norm ve @prop:gelf-self-adjoint-real önermesinin 1. maddesi gereğince $\varphi(h) \in \sigma(h) \subseteq \mathbb{R}$'dir ve $\varphi(k)$ da gerçektir. Demek ki $\varphi(a^*) = \varphi(h - i k) = \varphi(h) - i \varphi(k) = \overline{\varphi(a)}$ olur. Bu, $\widehat{a^*} = \overline{\hat{a}}$ demektir.

$A$ değişmeli olduğundan $A$'nın her elemanı normaldir. @thm:gelf-transform teoreminin 3. maddesi ve @prop:gelf-self-adjoint-real önermesinin 2. maddesi gereğince $\lVert \hat{a} \rVert_\infty = r(a) = \lVert a \rVert$ olur. Demek ki dönüşüm normu korur ve birebirdir. $\mathcal{B}$ görüntü kümesi tamdır, dolayısıyla $C(\Delta(A))$ içinde kapalıdır. @thm:gelf-transform teoreminin 1. maddesi ve ilk adım gereğince $\mathcal{B}$, sabitleri içeren öz-eşlenik bir alt cebirdir. Noktaları ayırır: $\varphi \ne \psi$ ise bir $a$ için $\hat{a}(\varphi) = \varphi(a) \ne \psi(a) = \hat{a}(\psi)$ olur. @lem:gelf-complex-sw gereğince $\mathcal{B}$ yoğundur, dolayısıyla $\mathcal{B} = C(\Delta(A))$ olur.
:::

::: lean thm:gelf-naimark
:::

Teorem, örnek 3'ün karşıtını verir. Birimli her değişmeli C*-cebiri, kompakt bir $K$ Hausdorff uzayı için $C(K)$'dir ve @prop:gelf-ck-characters gereğince $K = \Delta(A)$ cebir tarafından belirlenir.

::: check chk:gelf-c-star
1. $u$, bir C*-cebirinin üniter bir elemanı olsun. $\lVert u \rVert = 1$ ve $\sigma(u) \subseteq \mathbb{T}$ olduğunu gösterin.
2. $a \ne 0$ için $\lVert a^* \rVert = \lVert a \rVert$ eşitliğinin @eq:gelf-c-star eşitliğinden çıktığını gösterin.
3. $B(\mathbb{C}^2)$ içinde $h$, satırları $(0, 1)$ ve $(1, 0)$ olan öz-eşlenik matris olsun. $\sigma(h)$'yi bulun ve @prop:gelf-self-adjoint-real önermesinin 2. maddesini kontrol edin.
:::
