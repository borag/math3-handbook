---
title: Birden çok kısıt
source: content/N2-multivariable-calculus/09-lagrange/03-lag-several.md
source_hash: "3253c969"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathbb{R}^3$ içindeki bir eğri çoğu zaman iki denklemle verilir; örneğin bir düzlemin bir küreden kestiği çember. Genel olarak $\mathbb{R}^n$ içindeki $g_1 = c_1, \dots, g_m = c_m$ gibi $m$ denklem, bağımsız olduklarında boyutu $n - m$ olan bir küme belirler. Bu denklemleri tek bir dönüşümde toplarız: $\mathbf{g} = (g_1, \dots, g_m) \colon U \to \mathbb{R}^m$. Böylece kısıt $\mathbf{g}(\mathbf{x}) = \mathbf{c}$ olur. $D\mathbf{g}(\mathbf{a})$ Jacobi matrisi (@def:jacobian-matrix), satırları $\nabla g_1(\mathbf{a}), \dots, \nabla g_m(\mathbf{a})$ olan $m \times n$ matristir.

Tek kısıtta koşul $\nabla g(\mathbf{a}) \ne \mathbf{0}$ idi. $m$ kısıtta koşul, $m$ gradyanın doğrusal bağımsız olmasıdır, yani $D\mathbf{g}(\mathbf{a})$ matrisinin rankının $m$ olmasıdır. O zaman $\mathbf{c}$, $\mathbf{a}$ yakınında Bölüm 8'deki anlamda bir regüler değerdir (@def:regular-value).

## Kısıt kümesinin bir noktasından geçen eğriler

@sec:lag-curve kısmında, $\nabla f(\mathbf{a})$ vektörünün, bir $\mathbf{a}$ uç noktasından geçen ve $S$ içinde kalan her eğrinin hız vektörüne ortogonal olduğunu gördük. Bunu kullanmak için böyle çok sayıda eğriye ihtiyacımız var. Sıradaki lemma, $D\mathbf{g}(\mathbf{a})$ matrisinin çekirdeğindeki her vektörün böyle bir eğrinin hız vektörü olduğunu söyler. Bölüm 8 bu çekirdeğe $S$'nin $\mathbf{a}$ noktasındaki teğet uzayı der (@def:tangent-space-level-set, @prop:tangent-space-kernel).

::: lemma lem:lag-tangent-curves (Hız vektörü verilmiş eğriler)
$U$, $\mathbb{R}^n$ içinde açık bir küme olsun. $\mathbf{g} \colon U \to \mathbb{R}^m$, $m < n$ olmak üzere $C^1$ sınıfından olsun. $S = \{\mathbf{x} \in U : \mathbf{g}(\mathbf{x}) = \mathbf{c}\}$ olsun ve $\mathbf{a}$, $S$'nin $D\mathbf{g}(\mathbf{a})$ matrisinin rankının $m$ olduğu bir noktası olsun. O zaman $D\mathbf{g}(\mathbf{a}) \mathbf{v} = \mathbf{0}$ koşulunu sağlayan her $\mathbf{v}$ için bir $\delta > 0$ ve $\boldsymbol{\gamma}(0) = \mathbf{a}$, $\boldsymbol{\gamma}'(0) = \mathbf{v}$ olan $C^1$ sınıfından bir $\boldsymbol{\gamma} \colon (-\delta, \delta) \to S$ eğrisi vardır.
:::

::: proof
$D\mathbf{g}(\mathbf{a})$ matrisinin rankı $m$ olduğu için $m$ tane doğrusal bağımsız sütunu vardır. Değişkenleri, bu sütunlar son $m$ sütun olacak biçimde numaralandırın. $\mathbf{x} = (\mathbf{u}, \mathbf{w})$ yazın; burada $\mathbf{u}$, $\mathbb{R}^{n-m}$ içinde ve $\mathbf{w}$, $\mathbb{R}^m$ içindedir. Ayrıca $\mathbf{a} = (\mathbf{b}, \mathbf{a}_2)$ yazın. Matrisi de aynı biçimde bölün: $D\mathbf{g}(\mathbf{a}) = (A \;\; B)$; burada $A$ matrisi $m \times (n - m)$, $B$ matrisi $m \times m$ boyutundadır. $B$ matrisi tersinirdir.

Kapalı fonksiyon teoremine (@thm:implicit-function) göre, $\mathbf{b}$ noktasını içeren bir $V$ açık kümesi ve $\boldsymbol{\varphi}(\mathbf{b}) = \mathbf{a}_2$ olan bir $\boldsymbol{\varphi} \colon V \to \mathbb{R}^m$ $C^1$ dönüşümü vardır. Bu dönüşüm, $V$ içindeki her $\mathbf{u}$ için $\mathbf{g}(\mathbf{u}, \boldsymbol{\varphi}(\mathbf{u})) = \mathbf{c}$ koşulunu sağlar. $\mathbf{u} = \mathbf{b}$ noktasında zincir kuralı $A + B \, D\boldsymbol{\varphi}(\mathbf{b}) = 0$ verir, yani $D\boldsymbol{\varphi}(\mathbf{b}) = -B^{-1} A$ olur.

$\mathbf{v} = (\mathbf{p}, \mathbf{q})$ vektörünü de aynı biçimde yazın. O zaman $D\mathbf{g}(\mathbf{a}) \mathbf{v} = A \mathbf{p} + B \mathbf{q} = \mathbf{0}$ olur, dolayısıyla $\mathbf{q} = -B^{-1} A \mathbf{p} = D\boldsymbol{\varphi}(\mathbf{b}) \mathbf{p}$ bulunur. $|t| < \delta$ için $\mathbf{b} + t \mathbf{p}$ noktası $V$ içinde kalacak biçimde bir $\delta > 0$ seçin ve şunu alın:
$$ \boldsymbol{\gamma}(t) = \big( \mathbf{b} + t \mathbf{p}, \; \boldsymbol{\varphi}(\mathbf{b} + t \mathbf{p}) \big) . $$
Bu eğri $C^1$ sınıfındandır, $S$ içinde kalır ve $t = 0$ anında $\mathbf{a}$ noktasından geçer. 0'daki hız vektörü $(\mathbf{p}, D\boldsymbol{\varphi}(\mathbf{b}) \mathbf{p}) = (\mathbf{p}, \mathbf{q}) = \mathbf{v}$ olur.
:::

::: lean lem:lag-tangent-curves
:::

## Teorem

::: theorem thm:lagrange-several-constraints (Lagrange, birden çok kısıt)
$U$, $\mathbb{R}^n$ içinde açık bir küme olsun. $f \colon U \to \mathbb{R}$ ve $\mathbf{g} = (g_1, \dots, g_m) \colon U \to \mathbb{R}^m$ dönüşümleri $C^1$ sınıfından olsun ve $S = \{\mathbf{x} \in U : \mathbf{g}(\mathbf{x}) = \mathbf{c}\}$ olsun. $f$ fonksiyonunun $S$ üzerinde $\mathbf{a}$ noktasında bir yerel ekstremumu olduğunu ve $\nabla g_1(\mathbf{a}), \dots, \nabla g_m(\mathbf{a})$ gradyanlarının doğrusal bağımsız olduğunu varsayalım. O zaman şu eşitliği sağlayan tek türlü belirli $\lambda_1, \dots, \lambda_m$ sayıları vardır:
$$ \nabla f(\mathbf{a}) = \lambda_1 \nabla g_1(\mathbf{a}) + \dots + \lambda_m \nabla g_m(\mathbf{a}) . $$ {#eq:lag-several-rule}
:::

::: proof
$m = n$ ise $n$ tane bağımsız gradyan $\mathbb{R}^n$ için bir taban oluşturur ve önerme açıktır. O hâlde $m < n$ ve $M = D\mathbf{g}(\mathbf{a})$ olsun. $M$ matrisinin sıfır uzayı $N(M)$ içindeki her $\mathbf{v}$ için @lem:lag-tangent-curves, $S$ içinde $\mathbf{a}$ noktasından geçen ve hız vektörü $\mathbf{v}$ olan bir eğri verir. @prop:lag-curve-velocity ise $\nabla f(\mathbf{a}) \cdot \mathbf{v} = 0$ sonucunu verir. Demek ki $\nabla f(\mathbf{a})$, $N(M)^\perp$ içindedir.

@prop:fundamental-orthogonality gereğince $N(M) = C(M^T)^\perp$ ve @thm:complement gereğince $N(M)^\perp = (C(M^T)^\perp)^\perp = C(M^T)$ olur. $C(M^T)$ sütun uzayı, $M$ matrisinin satırlarının, yani $\nabla g_i(\mathbf{a})$ gradyanlarının doğrusal bileşimlerinin kümesidir. Böylece $\nabla f(\mathbf{a})$ böyle bir bileşimdir; @eq:lag-several-rule eşitliğinin söylediği de budur. Gradyanlar bağımsız olduğu için $\lambda_i$ sayıları tek türlü belirlidir.
:::

::: lean thm:lagrange-several-constraints
:::

$\lambda_1, \dots, \lambda_m$ sayıları yine Lagrange çarpanlarıdır (her kısıt için bir tane) ve Lagrange fonksiyonu şudur:
$$ L(\mathbf{x}, \boldsymbol{\lambda}) = f(\mathbf{x}) - \sum_{i=1}^{m} \lambda_i \big( g_i(\mathbf{x}) - c_i \big) . $$
Bu fonksiyonun kritik noktaları, @eq:lag-several-rule denkleminin $m$ kısıtla birlikte çözümleridir: $n + m$ bilinmeyenli $n + m$ denklem. @sec:lag-theorem kısmındaki yöntem, ikinci adım şu adımla değiştirilerek aynen geçerlidir: $S$ üzerinde $\nabla g_i$ gradyanlarının bağımlı olduğu noktaları bulun.

Teorem sözle şunu söyler: bir uç noktada $\nabla f$ vektörünün $S$ boyunca bir bileşeni yoktur. $\nabla f$, $S$'nin teğet uzayına ortogonaldir, bu yüzden kısıtların gradyanlarının gerdiği normal uzay içindedir.

::: example ex:lag-two-constraints (Bir elipsin en yüksek noktası)
$x + y + z = 1$ düzlemi, $x^2 + y^2 = 1$ silindirini bir elips boyunca keser. @fig:lag-two-constraints içindeki resimde olduğu gibi bu elipsin en yüksek ve en alçak noktalarını bulun. Burada $f(x, y, z) = z$, $g_1 = x^2 + y^2$ ve $c_1 = 1$, $g_2 = x + y + z$ ve $c_2 = 1$ olur.

Elips kapalı ve sınırlıdır: üzerinde $|x| \le 1$, $|y| \le 1$ ve $|z| = |1 - x - y| \le 3$ olur. Bu yüzden $f$ fonksiyonunun elips üzerinde bir en büyük ve bir en küçük değeri vardır. $\nabla g_1 = (2x, 2y, 0)$ ve $\nabla g_2 = (1, 1, 1)$ gradyanları yalnızca $\nabla g_1$ vektörü $(1, 1, 1)$ vektörünün bir katı ise bağımlıdır. Bunun için $x = y = 0$ gerekir ve böyle noktalar silindir üzerinde değildir. Bu yüzden ikinci adım hiçbir aday vermez.

@eq:lag-several-rule denklemleri şöyle yazılır:
$$ 0 = 2\lambda_1 x + \lambda_2 , \qquad 0 = 2\lambda_1 y + \lambda_2 , \qquad 1 = \lambda_2 . $$
Böylece $\lambda_2 = 1$ ve $2 \lambda_1 x = 2 \lambda_1 y = -1$ olur. O zaman $\lambda_1 \ne 0$ ve $x = y$ bulunur. Silindirden $2x^2 = 1$, yani $x = y = \pm 1/\sqrt2$ elde edilir; düzlemden de $z = 1 - 2x$ elde edilir. İki aday şunlardır:
$$ \Big( -\tfrac{1}{\sqrt2}, -\tfrac{1}{\sqrt2}, 1 + \sqrt2 \Big) \quad \text{ve} \quad \Big( \tfrac{1}{\sqrt2}, \tfrac{1}{\sqrt2}, 1 - \sqrt2 \Big) . $$
En yüksek noktada $z = 1 + \sqrt2 \approx 2.414$, en alçak noktada $z = 1 - \sqrt2 \approx -0.414$ olur.
:::

::: figure fig:lag-two-constraints {fig=n2-two-constraints width=0.6}
$x^2 + y^2 = 1$ silindiri ve $x + y + z = 1$ düzlemi bir elips boyunca kesişir. Elipsin en yüksek ve en alçak noktaları $x = y$ köşegeninin üzerindedir; orada yüksekliğin $(0, 0, 1)$ gradyanı, silindirin ve düzlemin normallerinin bir bileşimidir.
:::

Bu örneği çözmenin ikinci yolu, $f$ içine $z = 1 - x - y$ yazmaktır. Problem, tek kısıtla, $x^2 + y^2 = 1$ çemberi üzerinde $1 - x - y$ ifadesinin en büyük değerini bulmaya dönüşür. Bir kısıtı bu biçimde ortadan kaldırmak, kısıt kolayca çözülebildiğinde işe yarar; kolay çözülemediğinde aynı işi çarpanlar görür.

::: check chk:lag-several
1. $x^2 + y^2 + z^2 = 1$ küresinin $y + z = 1$ düzlemiyle kesiştiği çember üzerinde $f(x, y, z) = x$ fonksiyonunun uç değerlerini bulun.
2. Madde 1'deki iki kısıtın gradyanlarının çemberin her noktasında bağımsız olduğunu gösterin.
:::
