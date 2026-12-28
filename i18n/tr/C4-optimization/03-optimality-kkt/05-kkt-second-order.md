---
title: İkinci mertebeden koşullar
source: content/C4-optimization/03-optimality-kkt/05-kkt-second-order.md
source_hash: "13278130"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir KKT noktasının minimum noktası olması gerekmez, tıpkı bir kritik noktanın minimum noktası olmasının gerekmemesi gibi. Kısıtsız durumda Hesse matrisi karar verir. Kısıtlı durumda iki değişiklik gerekir. $f$'nin Hesse matrisinin yerini, kısıtların eğriliğini taşıyan Lagrange fonksiyonunun Hesse matrisi alır. Ayrıca yalnızca birinci mertebenin bir şey söylemediği yönler test edilir. Bu kısımda $f$, $g_i$ ve $h_j$ fonksiyonları $C^2$ sınıfındandır.

## Kritik koni

$x^*$, $(\lambda^*, \nu^*)$ çarpanlarıyla bir KKT noktası olsun. $\mathcal{F}(x^*)$ doğrusallaştırılmış konisindeki $d$ için @eq:kkt-conditions içindeki ilk satır şunu verir:
$$ \langle \nabla f(x^*), d \rangle = - \sum_{i \in \mathcal{A}(x^*)} \lambda^*_i \langle \nabla g_i(x^*), d \rangle - \sum_j \nu^*_j \langle \nabla h_j(x^*), d \rangle \ge 0 , $$
çünkü her $\lambda^*_i \ge 0$, her $\langle \nabla g_i(x^*), d \rangle \le 0$ ve son toplam sıfırdır. Eşitsizlik kesinse $f$, $d$ boyunca birinci mertebeden artar. Eşitliğin sağlandığı yönler, ikinci mertebenin karar vermesi gereken yönlerdir.

::: definition def:kkt-critical-cone (Kritik koni)
$(\lambda^*, \nu^*)$ çarpanlarıyla bir $x^*$ KKT noktasının **kritik koni**si (critical cone) şudur:
$$ \mathcal{C}(x^*, \lambda^*) = \{ d \in \mathcal{F}(x^*) : \langle \nabla g_i(x^*), d \rangle = 0 \text{ şu koşulu sağlayan her } i \in \mathcal{A}(x^*) \text{ için: } \lambda^*_i > 0 \} . $$
:::

::: lean def:kkt-critical-cone
:::

Yukarıdaki hesaba göre $\mathcal{C}(x^*, \lambda^*)$, $\langle \nabla f(x^*), d \rangle = 0$ olan $d \in \mathcal{F}(x^*)$ elemanlarının kümesidir. $\lambda^*_i > 0$ olan bir aktif kısıt, kritik bir yön boyunca aktif kalmalıdır. $\lambda^*_i = 0$ olan bir aktif kısıtın ise yalnızca sağlanmaya devam etmesi gerekir.

::: theorem thm:kkt-second-order (İkinci mertebeden koşullar) {lean="none: Mathlib has no second order conditions for constrained problems"}
$x^*$, $(\lambda^*, \nu^*)$ çarpanlarıyla bir KKT noktası olsun ve $H = \nabla^2_{xx} \mathcal{L}(x^*, \lambda^*, \nu^*)$, Lagrange fonksiyonunun $x$'e göre Hesse matrisi olsun.

1. $x^*$ bir yerel minimum noktasıysa ve $x^*$ noktasında LICQ sağlanıyorsa, her $d \in \mathcal{C}(x^*, \lambda^*)$ için $d^{\mathsf T} H d \ge 0$'dır.
2. $\mathcal{C}(x^*, \lambda^*)$ içindeki her $d \ne 0$ için $d^{\mathsf T} H d > 0$ ise $x^*$ bir kesin yerel minimum noktasıdır.
:::

::: proof
Madde 1'in ispatı @exr:kkt-second-order-proof alıştırmasıdır. Madde 2 için $x^*$'ın bir kesin yerel minimum noktası olmadığını varsayın. O zaman $x_k \ne x^*$, $x_k \to x^*$ ve $f(x_k) \le f(x^*)$ olan $x_k \in S$ noktaları vardır. $t_k = \lVert x_k - x^* \rVert$ ve $\lVert d_k \rVert = 1$ olmak üzere $x_k = x^* + t_k d_k$ yazın. $d_k \to d$ olan bir alt diziye geçin; böylece $\lVert d \rVert = 1$'dir ve @prop:kkt-tangent-linearized gereğince $d \in T_S(x^*) \subseteq \mathcal{F}(x^*)$ olur.

$f(x_k) \le f(x^*)$ eşitsizliğinden ve Taylor formülünden $\langle \nabla f(x^*), d \rangle \le 0$ çıkar. @def:kkt-critical-cone tanımından önceki hesap ters eşitsizliği verir, dolayısıyla $\langle \nabla f(x^*), d \rangle = 0$ ve $d \in \mathcal{C}(x^*, \lambda^*)$ olur.

$\mathcal{L}(x, \lambda^*, \nu^*)$ yerine $\mathcal{L}(x)$ yazın. Olurlu bir $x$ için $\mathcal{L}(x) \le f(x)$ olur, çünkü $\lambda^*_i g_i(x) \le 0$ ve $h_j(x) = 0$'dır. Ayrıca tamamlayıcı gevşeklik gereğince $\mathcal{L}(x^*) = f(x^*)$ ve $\nabla \mathcal{L}(x^*) = 0$ olur. İkinci mertebeden Taylor formülü şunu verir:
$$ \mathcal{L}(x^*) + \tfrac12 t_k^2 \, d_k^{\mathsf T} H d_k + o(t_k^2) = \mathcal{L}(x_k) \le f(x_k) \le f(x^*) = \mathcal{L}(x^*) . $$
$t_k^2$'ye bölüp $k \to \infty$ alın: $d^{\mathsf T} H d \le 0$. Sıfırdan farklı $d$ kritik konide olduğundan bu, varsayımla çelişir.
:::

Lagrange fonksiyonunun Hesse matrisi $H = \nabla^2 f(x^*) + \sum_i \lambda^*_i \nabla^2 g_i(x^*) + \sum_j \nu^*_j \nabla^2 h_j(x^*)$ ifadesidir. Kısıtlar doğrusalsa bu, $f$'nin Hesse matrisidir. Kısıtlar eğriyse ek terimler önemlidir ve onlar olmadan $f$'nin Hesse matrisi yanlış cevap verebilir.

::: example ex:kkt-saddle-minimizer (Minimum noktasına dönüşen bir eyer)
$h(x, y) = x^2 - y = 0$ kısıtı altında $f(x, y) = y^2 + 2y - x^2$ fonksiyonunu minimize edin. $f$'nin Hesse matrisinin özdeğerleri $-2$ ve $2$'dir ve $f$'nin $(0, -1)$ noktasında bir eyer noktası vardır. $(0, 0)$ noktasında $\nabla f = (0, 2)$ ve $\nabla h = (0, -1)$ olur. Dolayısıyla $(0, 0)$, $\nu^* = 2$ ile bir KKT noktasıdır. LICQ sağlanır ve $\mathcal{C} = \{ d : d_2 = 0 \}$, yani $x$ eksenidir. Orada $f$'nin Hesse matrisi $d^{\mathsf T} \nabla^2 f \, d = -2 d_1^2 < 0$ verir. Ama
$$ H = \nabla^2 f + 2 \nabla^2 h = \begin{pmatrix} -2 & 0 \\ 0 & 2 \end{pmatrix} + 2 \begin{pmatrix} 2 & 0 \\ 0 & 0 \end{pmatrix} = \begin{pmatrix} 2 & 0 \\ 0 & 2 \end{pmatrix} , $$
ve bu matris $\mathcal{C} \setminus \{ 0 \}$ üzerinde pozitiftir. Demek ki $(0, 0)$ bir kesin yerel minimum noktasıdır. Doğrudan da görülür: $y = x^2$ parabolü üzerinde $f = x^2 + x^4$'tür. @fig:kkt-second-order içindeki resme bakın.
:::

::: figure fig:kkt-second-order {fig=c4-kkt-second-order width=0.7}
$f(x, y) = y^2 + 2y - x^2$ fonksiyonunun $(0, -1)$ eyer noktası çevresindeki hiperbol biçimli düzey eğrileri ve $y = x^2$ parabolü. Parabol, orijinde $f = 0$ düzey eğrisine değer ve başka yerde $f > 0$ bölgesinde kalır. Bu yüzden orijin, parabol üzerinde bir kesin minimum noktasıdır.
:::

## Eşitlik kısıtları ve indirgenmiş Hesse matrisi

Bütün kısıtlar denklemse ya da her aktif $i$ için $\lambda^*_i > 0$ ise kritik koni şu alt uzaydır:
$$ \mathcal{C} = \{ d : \langle \nabla g_i(x^*), d \rangle = 0 \text{ şu değerler için: } i \in \mathcal{A}(x^*) , \ \langle \nabla h_j(x^*), d \rangle = 0 \text{ şu değerlerin her biri için: } j \} . $$
$n \times k$ boyutlu bir $Z$ matrisinin sütunları $\mathcal{C}$'nin bir tabanı olsun. Her $d \in \mathcal{C}$, tek bir $u \in \mathbb{R}^k$ için $Z u$ biçimindedir ve $d^{\mathsf T} H d = u^{\mathsf T} (Z^{\mathsf T} H Z) u$ olur. Böylece @thm:kkt-second-order testi, $Z^{\mathsf T} H Z$ *indirgenmiş Hesse matrisinin* bir testidir. Madde 2 bu matrisin pozitif tanımlı, madde 1 ise pozitif yarı tanımlı olmasını ister. Başka bir taban, tersinir bir $B$ ile $Z' = Z B$ ve $B^{\mathsf T} (Z^{\mathsf T} H Z) B$ matrisini verir. Sylvester'ın eylemsizlik yasası (@thm:form-sylvester) gereğince bu matrisin pozitif, negatif ve sıfır özdeğerlerinin sayıları aynıdır. Dolayısıyla test tabana bağlı değildir. Pek çok kitap aynı şeyi, çerçevelenmiş bir Hesse matrisinin minörlerinin işaretleriyle test eder.

Bazı aktif $\lambda^*_i$ sıfırsa kritik koni çokyüzlü bir konidir ama alt uzay değildir. Bir kuadratik formu bir koni üzerinde test etmek daha zordur: genelde her yüzün ayrı ayrı kontrol edilmesi gerekir ve büyük $n$ için bu zor bir problemdir.

::: check chk:kkt-second-order
@ex:kkt-saddle-minimizer örneğinde kısıtı $c > 0$ olmak üzere $x^2 - c y = 0$ ile değiştirin. $(0, 0)$ noktasında $\nu^*$ değerini ve indirgenmiş Hesse matrisini bulun. Hangi $c$ değerleri için orijin bir kesin yerel minimum noktasıdır?
:::
