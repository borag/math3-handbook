---
title: Tam türevler için zincir kuralı
source: content/N2-multivariable-calculus/05-chain-rule/01-chain-total.md
source_hash: "860f2e1a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 4, çok değişkenli bir dönüşümün türevini bir doğrusal dönüşüm olarak tanımladı. $U \subseteq \mathbb{R}^n$ açık olsun, $\mathbf{f} \colon U \to \mathbb{R}^m$ olsun ve $\mathbf{a} \in U$ olsun. Eğer
$$ \mathbf{f}(\mathbf{a} + \mathbf{h}) = \mathbf{f}(\mathbf{a}) + T\mathbf{h} + \mathbf{r}(\mathbf{h}), \qquad \frac{\lVert \mathbf{r}(\mathbf{h}) \rVert}{\lVert \mathbf{h} \rVert} \to 0 \quad (\mathbf{h} \to \mathbf{0}) $$ {#eq:chain-total-derivative}
koşulunu sağlayan bir $T \colon \mathbb{R}^n \to \mathbb{R}^m$ doğrusal dönüşümü varsa $\mathbf{f}$ dönüşümü $\mathbf{a}$ noktasında türevlenebilirdir (@def:total-derivative). $T$ dönüşümü tektir (@thm:total-derivative-unique). Onu $D\mathbf{f}(\mathbf{a})$ diye yazarız ve $\mathbf{r}$'ye kalan deriz. $D\mathbf{f}(\mathbf{a})$ dönüşümünün standart tabanlardaki matrisi $J_{\mathbf{f}}(\mathbf{a})$ Jacobi matrisidir; bu matrisin $i$. satır ve $j$. sütundaki elemanı $\partial f_i / \partial x_j (\mathbf{a})$ kısmi türevidir (@def:jacobian-matrix, @thm:jacobian-represents-derivative). Bir $f \colon U \to \mathbb{R}$ fonksiyonu için Jacobi matrisi bir satırdır ve onun devriği $\nabla f(\mathbf{a})$ gradyanıdır (@def:gradient).

Tek değişkende zincir kuralı $(g \circ f)'(a) = g'(f(a)) \, f'(a)$ olduğunu söyler (@thm:chain-rule). $f$'nin değişkenindeki küçük bir $h$ değişimi, $f$'nin değerinde yaklaşık $f'(a) h$ kadar bir değişim verir ve $g$ bu değişimi yaklaşık $g'(f(a))$ ile çarpar. Çok değişkende sayılar doğrusal dönüşümlere, sayıların çarpımı da doğrusal dönüşümlerin bileşkesine dönüşür. Teoremi ifade etmeden önce bir örnek hesaplayalım.

::: example ex:chain-first-example (Elle ve kuralla bir bileşke)
$\mathbf{f}(x, y) = (x + y^2, \ xy)$ ve $g(u, v) = uv$ olsun ve $h = g \circ \mathbf{f}$ olsun, yani $h(x, y) = (x + y^2) xy = x^2 y + x y^3$. $\mathbf{a} = (1, 2)$ noktasında $h$'nin kısmi türevleri şunlardır:
$$ \frac{\partial h}{\partial x} = 2xy + y^3 = 12, \qquad \frac{\partial h}{\partial y} = x^2 + 3xy^2 = 13 . $$
Şimdi iki dönüşümü tek tek ele alalım. $\mathbf{a}$ noktası $\mathbf{b} = \mathbf{f}(1, 2) = (5, 2)$ noktasına gider. Jacobi matrisleri şunlardır:
$$ J_{\mathbf{f}}(1, 2) = \begin{bmatrix} 1 & 2y \\ y & x \end{bmatrix} = \begin{bmatrix} 1 & 4 \\ 2 & 1 \end{bmatrix}, \qquad J_g(5, 2) = \begin{bmatrix} v & u \end{bmatrix} = \begin{bmatrix} 2 & 5 \end{bmatrix} . $$
Çarpımları $\begin{bmatrix} 2 & 5 \end{bmatrix} \begin{bmatrix} 1 & 4 \\ 2 & 1 \end{bmatrix} = \begin{bmatrix} 12 & 13 \end{bmatrix}$ olur; bu, $h$'nin kısmi türevlerinin satırıdır. Sayılarla bir test olarak, $h(1, 2) = 10$ ve $h(1.01, 2) = 10.1202$ olur. $0.1202$ değişimi $12 \times 0.01$ değerine yakındır.
:::

@fig:chain-diagram içindeki diyagram örüntüyü gösteriyor. Her dönüşüm kendi türevini okunun üzerinde taşır ve bileşkenin türevi, iki türevin dönüşümlerle aynı sıradaki bileşkesidir.

::: figure fig:chain-diagram {fig=n2-chain-diagram width=0.8}
Diyagram olarak zincir kuralı. $\mathbf{f}$ dönüşümü $\mathbf{a} \in \mathbb{R}^n$ noktasını $\mathbf{b} = \mathbf{f}(\mathbf{a}) \in \mathbb{R}^m$ noktasına götürür. $\mathbf{g}$ dönüşümü de $\mathbf{b}$ noktasını $\mathbf{g}(\mathbf{b}) \in \mathbb{R}^p$ noktasına götürür. Her ok, başlangıç noktasındaki türevi taşır. Alttaki ok bileşkedir; türevi $D\mathbf{g}(\mathbf{b}) \circ D\mathbf{f}(\mathbf{a})$, bu türevin matrisi de $p \times n$ boyutlu $J_{\mathbf{g}}(\mathbf{b}) J_{\mathbf{f}}(\mathbf{a})$ matrisidir.
:::

::: theorem thm:chain-rule-rn ($\mathbb{R}^n$ içinde zincir kuralı)
$U \subseteq \mathbb{R}^n$ ve $V \subseteq \mathbb{R}^m$ açık olsun. $\mathbf{f} \colon U \to \mathbb{R}^m$ ve $\mathbf{g} \colon V \to \mathbb{R}^p$ dönüşümleri $\mathbf{f}(U) \subseteq V$ koşulunu sağlasın. $\mathbf{f}$ dönüşümü $\mathbf{a}$ noktasında ve $\mathbf{g}$ dönüşümü $\mathbf{b} = \mathbf{f}(\mathbf{a})$ noktasında türevlenebilirse $\mathbf{g} \circ \mathbf{f}$ bileşkesi $\mathbf{a}$ noktasında türevlenebilirdir ve şu eşitlik geçerlidir:
$$ D(\mathbf{g} \circ \mathbf{f})(\mathbf{a}) = D\mathbf{g}(\mathbf{b}) \circ D\mathbf{f}(\mathbf{a}) . $$
:::

::: proof
$A = D\mathbf{f}(\mathbf{a})$ ve $B = D\mathbf{g}(\mathbf{b})$ olsun. İki kalanı @eq:chain-total-derivative içindeki gibi yazalım:
$$ \mathbf{f}(\mathbf{a} + \mathbf{h}) = \mathbf{b} + A\mathbf{h} + \mathbf{r}(\mathbf{h}), \qquad \mathbf{g}(\mathbf{b} + \mathbf{k}) = \mathbf{g}(\mathbf{b}) + B\mathbf{k} + \mathbf{s}(\mathbf{k}) , $$
burada $\lVert \mathbf{r}(\mathbf{h}) \rVert / \lVert \mathbf{h} \rVert \to 0$ ve $\lVert \mathbf{s}(\mathbf{k}) \rVert / \lVert \mathbf{k} \rVert \to 0$. İkinci formül $\mathbf{s}(\mathbf{0}) = \mathbf{0}$ verir. Küçük $\mathbf{h}$ için $\mathbf{k}(\mathbf{h}) = \mathbf{f}(\mathbf{a} + \mathbf{h}) - \mathbf{b} = A\mathbf{h} + \mathbf{r}(\mathbf{h})$ olsun. O zaman
$$ \mathbf{g}(\mathbf{f}(\mathbf{a} + \mathbf{h})) = \mathbf{g}(\mathbf{b} + \mathbf{k}(\mathbf{h})) = \mathbf{g}(\mathbf{b}) + BA\mathbf{h} + B\mathbf{r}(\mathbf{h}) + \mathbf{s}(\mathbf{k}(\mathbf{h})) . $$
$BA$ dönüşümü doğrusaldır. Öyleyse geriye, son iki terimin $\lVert \mathbf{h} \rVert$'ye bölündüğünde 0'a yakınsadığını göstermek kalıyor.

İlk terim için @eq:rn-operator-inequality eşitsizliğinden $\lVert B\mathbf{r}(\mathbf{h}) \rVert \le \lVert B \rVert \, \lVert \mathbf{r}(\mathbf{h}) \rVert$ elde edilir ve $\lVert \mathbf{r}(\mathbf{h}) \rVert / \lVert \mathbf{h} \rVert \to 0$.

İkinci terim için, $\lVert \mathbf{h} \rVert < \delta_0$ iken $\lVert \mathbf{r}(\mathbf{h}) \rVert \le \lVert \mathbf{h} \rVert$ olacak şekilde bir $\delta_0 > 0$ seçin. Bu $\mathbf{h}$ değerleri için
$$ \lVert \mathbf{k}(\mathbf{h}) \rVert \le \lVert A \rVert \, \lVert \mathbf{h} \rVert + \lVert \mathbf{h} \rVert = (\lVert A \rVert + 1) \lVert \mathbf{h} \rVert . $$ {#eq:chain-k-bound}
$\varepsilon > 0$ olsun. $\lVert \mathbf{k} \rVert < \eta$ iken $\lVert \mathbf{s}(\mathbf{k}) \rVert \le \varepsilon \lVert \mathbf{k} \rVert$ olacak şekilde bir $\eta > 0$ vardır; $\mathbf{k} = \mathbf{0}$ için bu, $\mathbf{s}(\mathbf{0}) = \mathbf{0}$ olduğundan geçerlidir. $\delta = \min(\delta_0, \eta / (\lVert A \rVert + 1))$ olsun. $0 < \lVert \mathbf{h} \rVert < \delta$ için @eq:chain-k-bound eşitsizliğinden $\lVert \mathbf{k}(\mathbf{h}) \rVert < \eta$ elde edilir, dolayısıyla şu eşitsizlik geçerlidir:
$$ \frac{\lVert \mathbf{s}(\mathbf{k}(\mathbf{h})) \rVert}{\lVert \mathbf{h} \rVert} \le \frac{\varepsilon \lVert \mathbf{k}(\mathbf{h}) \rVert}{\lVert \mathbf{h} \rVert} \le \varepsilon (\lVert A \rVert + 1) . $$
$\varepsilon$ keyfî olduğundan bu oran 0'a yakınsar. Böylece $\mathbf{g} \circ \mathbf{f}$ bileşkesi $\mathbf{a}$ noktasında türevlenebilirdir ve türevi $BA$'dır.
:::

::: lean thm:chain-rule-rn
:::

$\mathbf{k}(\mathbf{h})$ vektörü bazı $\mathbf{h} \ne \mathbf{0}$ için $\mathbf{0}$ olabilir; örneğin $\mathbf{f}$ bir doğru boyunca sabitse böyle olur. $\lVert \mathbf{k}(\mathbf{h}) \rVert$'ye bölen bir ispat bu $\mathbf{h}$ değerlerinde bozulur. Yukarıdaki ispat hiçbir zaman $\lVert \mathbf{k} \rVert$'ye bölmez, onunla çarpar. Bunu $\lVert \mathbf{s}(\mathbf{k}) \rVert \le \varepsilon \lVert \mathbf{k} \rVert$ sınırında yapar ve bu sınır $\mathbf{k} = \mathbf{0}$ için de geçerlidir. N1'deki ispat da tek değişkende aynı güçlükle karşılaşır.

Teorem, $\mathbf{g}$'nin yalnızca kısmi türevlerini değil, tam türevini ister. Sıradaki örnek, bu varsayım olmadan formülün bozulduğunu gösteriyor.

::: example ex:chain-partials-not-enough (Kısmi türevler yetmez)
$(x, y) \ne (0, 0)$ için $g(x, y) = x^2 y / (x^2 + y^2)$ ve $g(0, 0) = 0$ olsun. Bölüm 2, $|g(x, y)| \le |y|$ olduğundan $g$'nin sürekli olduğunu gösterdi. İki eksen üzerinde $g = 0$ olduğundan orijindeki iki kısmi türev de 0'dır. $\boldsymbol{\gamma}(t) = (t, t)$ olsun. O zaman $t \ne 0$ için $g(\boldsymbol{\gamma}(t)) = t^3 / (2t^2) = t/2$ ve $(g \circ \boldsymbol{\gamma})'(0) = 1/2$ olur. Kısmi türevleri kullanan bir formül $\frac{\partial g}{\partial x}(0, 0) \cdot 1 + \frac{\partial g}{\partial y}(0, 0) \cdot 1 = 0$ verirdi. Demek ki $g$ orijinde türevlenebilir değildir: türevlenebilir olsaydı @thm:chain-rule-rn gereğince $(g \circ \boldsymbol{\gamma})'(0) = Dg(\mathbf{0})\boldsymbol{\gamma}'(0) = 0$ olurdu.
:::

Zincir kuralı, iki basit dönüşümün türevlerinden toplam ve çarpım kurallarını da verir. $s(u, v) = u + v$ dönüşümü doğrusaldır, dolayısıyla $Ds(u, v)(h, k) = h + k$ olur. $p(u, v) = uv$ çarpımı için $p(u + h, v + k) = uv + (vh + uk) + hk$ ve $|hk| \le \lVert (h, k) \rVert^2$ olduğundan $Dp(u, v)(h, k) = vh + uk$ olur.

::: proposition prop:chain-sum-product (Toplamlar ve çarpımlar)
$f, g \colon U \to \mathbb{R}$ fonksiyonları $\mathbf{a}$ noktasında türevlenebilir olsun. O zaman $f + g$ ve $fg$ de $\mathbf{a}$ noktasında türevlenebilirdir ve şu eşitlikler geçerlidir:
$$ \nabla(f + g)(\mathbf{a}) = \nabla f(\mathbf{a}) + \nabla g(\mathbf{a}), \qquad \nabla(fg)(\mathbf{a}) = g(\mathbf{a}) \nabla f(\mathbf{a}) + f(\mathbf{a}) \nabla g(\mathbf{a}) . $$
:::

::: proof
$\mathbf{F} = (f, g) \colon U \to \mathbb{R}^2$ dönüşümü, bileşenleri türevlenebilir olduğundan $\mathbf{a}$ noktasında türevlenebilirdir ve Jacobi matrisinin satırları $\nabla f(\mathbf{a})^{\mathsf T}$ ve $\nabla g(\mathbf{a})^{\mathsf T}$'dir. Şimdi $f + g = s \circ \mathbf{F}$ ve $fg = p \circ \mathbf{F}$ olur ve iki formül @thm:chain-rule-rn ile elde edilir: $s$'nin satırı $(1, 1)$, $p$'nin $(f(\mathbf{a}), g(\mathbf{a}))$ noktasındaki satırı $(g(\mathbf{a}), f(\mathbf{a}))$'dır.
:::

::: lean prop:chain-sum-product
:::

::: check chk:chain-rule
1. $\boldsymbol{\gamma}(t) = (t, t^2)$ ve $g(x, y) = xy$ olsun. $(g \circ \boldsymbol{\gamma})'(1)$ değerini önce $g(\boldsymbol{\gamma}(t)) = t^3$ ifadesinden, sonra @thm:chain-rule-rn ile hesaplayın.
2. @thm:chain-rule-rn teoreminin ispatında $\lVert \mathbf{s}(\mathbf{k}) \rVert \le \varepsilon \lVert \mathbf{k} \rVert$ sınırı neden $\mathbf{k} = \mathbf{0}$ için de geçerlidir?
:::
