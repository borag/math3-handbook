---
title: İkinci türev testi
source: content/N2-multivariable-calculus/07-extrema/03-ext-second-test.md
source_hash: "24b55783"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

N1'in testi, $f'(c) = 0$ ve $f''(c) > 0$ olduğunda kesin yerel minimum elde edildiğini söyler (@thm:second-derivative-test). Çok değişkenli durumda $f''(c)$'nin yerini Hesse matrisi, işaretin yerini ise @sec:ext-quadratic kısmındaki türü alır.

::: theorem thm:second-derivative-test-rn ($\mathbb{R}^n$ içinde ikinci türev testi) {lean="none: the proof needs Taylor's formula of order two in R^n, which this library has not stated yet"}
$U \subseteq \mathbb{R}^n$ açık olsun, $f \colon U \to \mathbb{R}$ fonksiyonu $C^2$ sınıfından olsun ve $\mathbf{a} \in U$ noktası $f$'nin bir kritik noktası olsun. $H = H_f(\mathbf{a})$ alın.

1. $H$ pozitif tanımlı ise $f$'nin $\mathbf{a}$ noktasında kesin yerel minimumu vardır.
2. $H$ negatif tanımlı ise $f$'nin $\mathbf{a}$ noktasında kesin yerel maksimumu vardır.
3. $H$ belirsiz ise $f$'nin $\mathbf{a}$ noktasında yerel ekstremumu yoktur. Bütün küçük $t \ne 0$ için $f(\mathbf{a} + t\mathbf{u}) > f(\mathbf{a})$ ve $f(\mathbf{a} + t\mathbf{v}) < f(\mathbf{a})$ olacak şekilde $\mathbf{u}$ ve $\mathbf{v}$ yönleri vardır.
:::

::: proof
1. Peano kalanlı Taylor formülüne (@eq:hder-taylor-peano) ve $\nabla f(\mathbf{a}) = \mathbf{0}$ eşitliği gereğince şu olur:
$$ f(\mathbf{a} + \mathbf{h}) - f(\mathbf{a}) = \tfrac12 \, \mathbf{h}^{\mathsf T} H \mathbf{h} + r(\mathbf{h}), \qquad \frac{r(\mathbf{h})}{\lVert \mathbf{h} \rVert^2} \to 0 \text{ şu durumda: } \mathbf{h} \to \mathbf{0} . $$
@lem:ext-definite-bound içindeki $m > 0$ sayısını alın; böylece $\mathbf{h}^{\mathsf T} H \mathbf{h} \ge m \lVert \mathbf{h} \rVert^2$ olur. $B(\mathbf{a}, \delta) \subseteq U$ olacak ve $\lVert \mathbf{h} \rVert < \delta$ için $|r(\mathbf{h})| \le \tfrac{m}{4} \lVert \mathbf{h} \rVert^2$ olacak biçimde $\delta > 0$ seçin. O zaman $0 < \lVert \mathbf{h} \rVert < \delta$ için şu olur:
$$ f(\mathbf{a} + \mathbf{h}) - f(\mathbf{a}) \ge \tfrac{m}{2} \lVert \mathbf{h} \rVert^2 - \tfrac{m}{4} \lVert \mathbf{h} \rVert^2 = \tfrac{m}{4} \lVert \mathbf{h} \rVert^2 > 0 . $$
Böylece $f$'nin $\mathbf{a}$ noktasında kesin yerel minimumu vardır.
2. Hesse matrisi $-H$ pozitif tanımlı olan $-f$ fonksiyonuna 1. maddeyi uygulayın.
3. $H$ belirsiz olduğundan, $\mathbf{u}^{\mathsf T} H \mathbf{u} > 0$ ve $\mathbf{v}^{\mathsf T} H \mathbf{v} < 0$ olacak biçimde $\mathbf{u}$ ve $\mathbf{v}$ vektörleri vardır. Küçük $|t|$ için $\varphi(t) = f(\mathbf{a} + t\mathbf{u})$ alın. Zincir kuralı gereğince $\varphi'(0) = \nabla f(\mathbf{a}) \cdot \mathbf{u} = 0$ olur ve @eq:hder-second-along-segment gereğince $\varphi''(0) = \mathbf{u}^{\mathsf T} H \mathbf{u} > 0$ olur. N1'in testi (@thm:second-derivative-test), $\varphi$'nin 0'da kesin yerel minimumu olduğunu verir. Dolayısıyla küçük $t \ne 0$ için $f(\mathbf{a} + t\mathbf{u}) > f(\mathbf{a})$ olur. Aynı biçimde küçük $t \ne 0$ için $f(\mathbf{a} + t\mathbf{v}) < f(\mathbf{a})$ olur. Böylece $\mathbf{a}$ çevresindeki her yuvar, $f(\mathbf{a})$'dan hem büyük hem küçük değerler içerir.
:::

@exr:ext-second-test-full alıştırmasında, kalanın Lagrange biçimiyle ikinci bir ispat verilir.

$H$ yarı tanımlı olup tanımlı olmadığında teorem hiçbir şey söylemez. O zaman bir özdeğer 0'dır ve üçüncü ve daha yüksek mertebeden terimler belirleyicidir. @sec:ext-saddle kısmında neler olabileceği gösterilir.

## İki değişken

İki değişkenli durumda @prop:ext-two-by-two-forms, teoremi tek bir sayıyla, Hesse matrisinin determinantıyla yapılan bir teste dönüştürür.

::: proposition prop:two-by-two-test (İki değişkenli ikinci türev testi) {lean="none: the proof needs Taylor's formula of order two in R^n, which this library has not stated yet"}
$U \subseteq \mathbb{R}^2$ açık olsun, $f \colon U \to \mathbb{R}$ fonksiyonu $C^2$ sınıfından olsun ve $\mathbf{a} \in U$ noktası $f$'nin bir kritik noktası olsun. Şunu alın:
$$ D = f_{xx}(\mathbf{a}) \, f_{yy}(\mathbf{a}) - f_{xy}(\mathbf{a})^2 . $$

1. $D > 0$ ve $f_{xx}(\mathbf{a}) > 0$ ise $f$'nin $\mathbf{a}$ noktasında kesin yerel minimumu vardır.
2. $D > 0$ ve $f_{xx}(\mathbf{a}) < 0$ ise $f$'nin $\mathbf{a}$ noktasında kesin yerel maksimumu vardır.
3. $D < 0$ ise $f$'nin $\mathbf{a}$ noktasında yerel ekstremumu yoktur.
4. $D = 0$ ise test hiçbir bilgi vermez.
:::

::: proof
Hesse matrisi simetriktir (@prop:hessian-symmetric); $a = f_{xx}(\mathbf{a})$, $b = f_{xy}(\mathbf{a})$ ve $c = f_{yy}(\mathbf{a})$ ile $D$ onun determinantıdır. 1'den 3'e kadar olan maddeler @prop:ext-two-by-two-forms ve @thm:second-derivative-test-rn sonuçlarından çıkar. 4. madde için $x^4 + y^4$, $-x^4 - y^4$ ve $x^4 - y^4$ fonksiyonlarının hepsinde $H_f(\mathbf{0}) = 0$ olur, dolayısıyla $D = 0$ olur. Birincisinin orijinde minimumu, ikincisinin maksimumu vardır, üçüncüsünün ise hiçbiri yoktur.
:::

$D > 0$ olduğunda $f_{xx}$ ve $f_{yy}$ aynı işaretlidir, çünkü çarpımları $f_{xy}^2 \ge 0$ değerinden büyüktür. Bu yüzden 1. ve 2. maddelerde $f_{xx}$ yerine $f_{yy}$'yi ya da izi test edebilirsiniz. @exr:ext-two-by-two-from-general alıştırmasında özdeğerlerle bir ispat verilir.

::: example ex:ext-classify-four (Dört kritik nokta yeniden)
@ex:ext-four-critical örneğindeki $f(x, y) = x^3 - 3x + y^3 - 3y$ için Hesse matrisi şudur:
$$ H_f(x, y) = \begin{bmatrix} 6x & 0 \\ 0 & 6y \end{bmatrix}, \qquad D = 36xy . $$
$(1, 1)$ noktasında $D = 36 > 0$ ve $f_{xx} = 6 > 0$: kesin yerel minimum. $(-1, -1)$ noktasında $D = 36 > 0$ ve $f_{xx} = -6 < 0$: kesin yerel maksimum. $(1, -1)$ ve $(-1, 1)$ noktalarında $D = -36 < 0$: ekstremum yok. Bu sonuç @ex:ext-four-critical örneğindeki doğrudan incelemeyle uyuşur.
:::

::: example ex:ext-box-test (Kutunun testi)
@ex:ext-box örneğindeki kutu için $S_{xx} = 128/x^3$, $S_{yy} = 128/y^3$ ve $S_{xy} = 1$ olur. $(4, 4)$ noktasında $S_{xx} = S_{yy} = 2$ ve $D = 4 - 1 = 3 > 0$ bulunur. Böylece $S$'nin $(4, 4)$ noktasında kesin yerel minimumu vardır.
:::

## Üç değişken

İkiden fazla değişkende Hesse matrisinin öncü minörlerini ya da özdeğerlerini kullanın.

::: example ex:ext-three-variables (Üç değişkenli bir minimum)
$f(x, y, z) = x^2 + 2y^2 + 3z^2 + 2xy + 2yz - 2z$ olsun. Kritik noktalar şu denklemleri sağlar:
$$ 2x + 2y = 0, \qquad 2x + 4y + 2z = 0, \qquad 2y + 6z - 2 = 0 . $$
Birinci denklem $x = -y$ verir, sonra ikinci denklem $z = -y$ verir. Üçüncü denklem $2y - 6y = 2$ olur, yani $y = -\tfrac12$. Tek kritik nokta $\mathbf{a} = (\tfrac12, -\tfrac12, \tfrac12)$ noktasıdır ve $f(\mathbf{a}) = -\tfrac12$ olur. Hesse matrisi sabittir:
$$ H = \begin{bmatrix} 2 & 2 & 0 \\ 2 & 4 & 2 \\ 0 & 2 & 6 \end{bmatrix} , $$
öncü minörleri $2$, $8 - 4 = 4$ ve $2(24 - 4) - 2(12 - 0) = 16$'dır. Hepsi pozitiftir, dolayısıyla $H$ pozitif tanımlıdır ve $f$'nin $\mathbf{a}$ noktasında kesin yerel minimumu vardır. $f$ ikinci dereceden bir polinom olduğu için Taylor formülü kesindir: $f(\mathbf{a} + \mathbf{h}) = f(\mathbf{a}) + \tfrac12 \mathbf{h}^{\mathsf T} H \mathbf{h}$. Dolayısıyla minimum globaldir.
:::

::: check chk:ext-second-test
1. $x^2 + 4xy + y^2$ fonksiyonunun $(0, 0)$ kritik noktasını sınıflandırın.
2. $(0, 0)$ noktasının $x^4 + y^2$ fonksiyonunun $D = 0$ olan bir kritik noktası olduğunu gösterin. $f$'nin orada bir ekstremumu var mı?
:::
