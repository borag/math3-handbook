---
title: Denklem sistemleri
source: content/C1-numerical-analysis/02-nonlinear-equations/07-nle-systems.md
source_hash: "1c6264ff"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$x^2 + y^2 = 4$ çemberi ile $y = x^2 - 1$ parabolü iki noktada kesişir. $(1, 1)$ yakınındaki kesişim noktasını bulmak için iki bilinmeyenli iki denklemi çözmemiz gerekir: $\mathbf{f}(\mathbf{x}) = \mathbf{0}$, burada
$$ \mathbf{f}(x, y) = \begin{pmatrix} x^2 + y^2 - 4 \\ x^2 - y - 1 \end{pmatrix} . $$
İkiye bölme yönteminin düzlemde bir karşılığı yoktur ama sabit nokta yinelemesi ve Newton yöntemi buraya taşınır.

## $\mathbb{R}^n$ içinde sabit noktalar

::: proposition prop:nle-contraction-rn (Bir normda büzülme dönüşümleri)
$\lVert \cdot \rVert$, $\mathbb{R}^n$ üzerinde bir norm olsun, $D \subseteq \mathbb{R}^n$ kapalı olsun ve $\mathbf{g} : D \to D$ dönüşümü $L < 1$ için $\lVert \mathbf{g}(\mathbf{x}) - \mathbf{g}(\mathbf{y}) \rVert \le L \lVert \mathbf{x} - \mathbf{y} \rVert$ eşitsizliğini sağlasın. O zaman $\mathbf{g}$'nin $D$ içinde tek bir $\mathbf{p}$ sabit noktası vardır ve her $\mathbf{x}_0 \in D$ başlangıcından çıkan $\mathbf{x}_{n + 1} = \mathbf{g}(\mathbf{x}_n)$ noktaları $\lVert \mathbf{x}_n - \mathbf{p} \rVert \le L^n \lVert \mathbf{x}_1 - \mathbf{x}_0 \rVert / (1 - L)$ eşitsizliğini sağlar.
:::

::: proof
Tümevarımla $\lVert \mathbf{x}_{k + 1} - \mathbf{x}_k \rVert \le L^k \lVert \mathbf{x}_1 - \mathbf{x}_0 \rVert$ bulunur. Geometrik seriyi toplarsak $m > n$ için $\lVert \mathbf{x}_m - \mathbf{x}_n \rVert \le L^n \lVert \mathbf{x}_1 - \mathbf{x}_0 \rVert / (1 - L)$ elde ederiz. Demek ki dizi Cauchy dizisidir ve bir $\mathbf{p}$ limiti vardır. $D$ kapalı olduğu için bu limit $D$ içindedir. $\mathbf{g}$ sürekli olduğundan $\mathbf{p} = \mathbf{g}(\mathbf{p})$ olur. Sınırı elde etmek için $m \to \infty$ alın. İki sabit nokta $\lVert \mathbf{p} - \mathbf{q} \rVert \le L \lVert \mathbf{p} - \mathbf{q} \rVert$ eşitsizliğini sağlardı, bu yüzden birbirine eşittirler.
:::

::: lean prop:nle-contraction-rn
:::

Bu, @thm:cmap-banach teoreminin $\mathbb{R}^n$ için hâlidir ve normun seçimi önemlidir. $A$'nın satırları $(0.5, 1)$ ve $(0, 0.5)$ ise $\mathbf{g}(\mathbf{x}) = A \mathbf{x}$ dönüşümünde $\lVert A \rVert_\infty = 1.5$ olur. $\max(\lvert x_1 \rvert, 4 \lvert x_2 \rvert)$ normunda ise $L = 0.75$ ile bir büzülme dönüşümüdür, çünkü $\lvert 0.5 x_1 + x_2 \rvert \le 0.5 \lVert \mathbf{x} \rVert + \lVert \mathbf{x} \rVert/4$.

## Sistemler için Newton yöntemi

$\mathbf{x}_n$ yakınında $\mathbf{f}(\mathbf{x}_n + \mathbf{s}) \approx \mathbf{f}(\mathbf{x}_n) + J_{\mathbf{f}}(\mathbf{x}_n) \mathbf{s}$ olur. Burada @def:jacobian-matrix içindeki [[jacobian-matrix|Jacobi matrisi]] kullanılır. Sağ tarafı $\mathbf{0}$'a eşitlemek adımı verir.

::: definition def:nle-newton-system (Sistemler için Newton yöntemi)
$\mathbf{f} : D \to \mathbb{R}^n$, $D \subseteq \mathbb{R}^n$ açık kümesi üzerinde türevlenebilir olsun. Bu durumda **sistemler için Newton yöntemi** (Newton's method for systems)
$$ J_{\mathbf{f}}(\mathbf{x}_n) \, \mathbf{s}_n = -\mathbf{f}(\mathbf{x}_n) $$ {#eq:nle-newton-system}
doğrusal denklem sistemini çözer ve $J_{\mathbf{f}}(\mathbf{x}_n)$ tersinir olduğu sürece $\mathbf{x}_{n + 1} = \mathbf{x}_n + \mathbf{s}_n$ alır.
:::

::: lean def:nle-newton-system
:::

Bir adımın maliyeti şudur: $\mathbf{f}$'nin bir değeri, $n^2$ elemanlı bir Jacobi matrisi ve doğrusal bir denklem sisteminin Gauss yok etmesiyle çözümü, yani yaklaşık $\tfrac23 n^3$ işlem (Bölüm 7). Adımın maksimum normunu durdurma testi olarak kullanan Go kodu:

```go file=examples/C1/roots/system.go region=newton-system
x := xs[n]
fx := F(x)
for i := range fx {
    fx[i] = -fx[i]
}
s := Solve(J(x), fx) // J(x) s = -F(x)
xn := make([]float64, len(x))
size := 0.0
for i := range x {
    xn[i] = x[i] + s[i]
    size = math.Max(size, math.Abs(s[i]))
}
xs = append(xs, xn)
if size <= tol {
    break
}
```

Bir karşı örnek: $y$ sabitken birinci denklemi $x$ için, sonra $x$ sabitken ikinci denklemi $y$ için çözmek Newton yöntemi değildir. Bilinmeyenlerin birbirine bağlılığını yok sayar ve genel olarak yalnızca doğrusal yakınsar.

::: theorem thm:nle-newton-system (Sistemler için Newton yönteminin yerel yakınsaması) {lean="none: the proof needs the mean value inequality for the Jacobian matrix and the Banach lemma on inverses at each step, and it is long"}
$\mathbf{f}$, açık ve dışbükey bir $D$ kümesi üzerinde sürekli türevlenebilir olsun ve $\mathbf{f}(\mathbf{p}) = \mathbf{0}$ olsun. Öklid normunu ve onun matris normunu kullanın. $J = J_{\mathbf{f}}$, $D$ üzerinde $\lVert J(\mathbf{p})^{-1} \rVert \le \beta$ ve $\lVert J(\mathbf{x}) - J(\mathbf{y}) \rVert \le \gamma \lVert \mathbf{x} - \mathbf{y} \rVert$ koşullarını sağlasın. $\mathbf{p}$ merkezli ve yarıçapı $r < 1/(2 \beta \gamma)$ olan $B$ yuvarı $D$ içinde olsun. O zaman her $\mathbf{x}_0 \in B$ başlangıcından çıkan Newton yöntemi $B$ içinde kalır, $\mathbf{p}$'ye yakınsar ve $\mathbf{e}_n = \mathbf{x}_n - \mathbf{p}$ için şu eşitsizlik sağlanır:
$$ \lVert \mathbf{e}_{n + 1} \rVert \le 2 \beta \gamma \lVert \mathbf{e}_n \rVert^2 . $$ {#eq:nle-newton-system-bound}
:::

::: proof
$\mathbf{x} \in B$ için $E = J(\mathbf{p})^{-1} (J(\mathbf{p}) - J(\mathbf{x}))$ alın. O zaman $\lVert E \rVert \le \beta \gamma r < \tfrac12$ ve $J(\mathbf{x}) = J(\mathbf{p})(I - E)$ olur. @prop:man-neumann gereğince $J(\mathbf{x})$ tersinirdir ve $\lVert J(\mathbf{x})^{-1} \rVert \le \beta/(1 - \tfrac12) = 2\beta$ olur.

$\mathbf{x}_n \in B$ olsun. @eq:nle-newton-system ve $\mathbf{f}(\mathbf{p}) = \mathbf{0}$ eşitliklerinden
$$ \mathbf{e}_{n + 1} = J(\mathbf{x}_n)^{-1} \bigl( \boldsymbol{\varphi}(\mathbf{p}) - \boldsymbol{\varphi}(\mathbf{x}_n) \bigr) , \qquad \boldsymbol{\varphi}(\mathbf{y}) = \mathbf{f}(\mathbf{y}) - J(\mathbf{x}_n) \mathbf{y} . $$
$\mathbf{x}_n$'den $\mathbf{p}$'ye giden doğru parçası üzerinde, $\boldsymbol{\varphi}$'nin türevi $J(\mathbf{y}) - J(\mathbf{x}_n)$'nin normu en çok $\gamma \lVert \mathbf{e}_n \rVert$'dir. [[mean-value-inequality|Ortalama değer eşitsizliği]] (@thm:mean-value-inequality) $\lVert \boldsymbol{\varphi}(\mathbf{p}) - \boldsymbol{\varphi}(\mathbf{x}_n) \rVert \le \gamma \lVert \mathbf{e}_n \rVert^2$ verir ve böylece @eq:nle-newton-system-bound bulunur. Sonra $\lVert \mathbf{e}_{n + 1} \rVert \le 2 \beta \gamma r \lVert \mathbf{e}_n \rVert$ olur ve $2 \beta \gamma r < 1$ olduğundan $\mathbf{x}_{n + 1} \in B$ ve $\mathbf{e}_n \to \mathbf{0}$ olur.
:::

Çember ve parabol için $J_{\mathbf{f}}(x, y)$ matrisinin satırları $(2x, 2y)$ ve $(2x, -1)$'dir. $(1, 1)$ noktasından ilk adım $2 s_1 + 2 s_2 = 2$, $2 s_1 - s_2 = 1$ sistemini çözer, böylece $\mathbf{x}_1 = (5/3, 4/3)$ olur. Kesişim noktasında $y = (\sqrt{13} - 1)/2$ ve $x = \sqrt{y + 1}$ olur. Go örneği $n$, $\mathbf{x}_n$ ve maksimum normdaki hatayı yazdırır:

```text
0 1 1 5.2e-01
1 1.6666666666666667 1.3333333333333333 1.5e-01
2 1.5242424242424242 1.3030303030303032 6.8e-03
3 1.5175048765213659 1.3027756557168322 1.5e-05
4 1.5174899136257489 1.3027756377319948 7.4e-11
5 1.5174899135519797 1.3027756377319946 0.0e+00
6 1.5174899135519797 1.3027756377319946 0.0e+00
```

$\lVert \mathbf{e}_{n + 1} \rVert / \lVert \mathbf{e}_n \rVert^2$ oranları $0.33$ civarına yerleşir. @fig:nle-system içindeki resim noktaları gösterir.

::: figure fig:nle-system {fig=c1-nle-system width=0.9}
$x^2 + y^2 = 4$ çemberi ve $y = x^2 - 1$ parabolü için Newton yöntemi. Solda: iki eğri yaklaşık $(\pm 1.517, 1.303)$ noktalarında kesişir. Sağda: büyütülmüş kutu; $(1, 1)$ noktasından $(5/3, 4/3)$ noktasına, sonra $(1.524, 1.303)$ noktasına ve oradan kesişim noktasına giden adımlar.
:::

## Başlangıçtaki koşullar ve daha ucuz adımlar

@thm:nle-newton-system teoremi bilinmeyen kökte geçerli olan olguları varsayar. L. Kantorovich yalnızca başlangıçtaki varsayımlara dayanan bir teorem ispatladı [@kantorovich1948; @ortega2000]. $\lVert J(\mathbf{x}_0)^{-1} \rVert \le \beta$ olsun, ilk adımın uzunluğu $\eta$ olsun ve $J$'nin Lipschitz sabiti $\gamma$ olsun. $h = \beta \gamma \eta \le \tfrac12$ ise ve $\mathbf{x}_0$ merkezli, yarıçapı $(1 - \sqrt{1 - 2h})/(\beta \gamma)$ olan yuvar $D$ içindeyse, bu yuvarda bir kök vardır ve $\mathbf{x}_0$'dan başlayan Newton yöntemi o köke yakınsar.

Jacobi matrisi pahalı olduğunda, basitleştirilmiş Newton yöntemi (chord method) bütün adımlar için $J(\mathbf{x}_0)$ matrisini tutar. Böylece tek bir LU ayrışımı hepsine yeter, ancak yakınsama doğrusaldır. Türevlerin yerine sonlu farklar kullanılabilir. C. Broyden'in yöntemi her adımda matrise rankı bir olan bir matris ekleyerek onu değiştirir ve süperlineer yakınsar [@broyden1965; @kelley2003].

::: pitfall pit:nle-inverse
$J_{\mathbf{f}}(\mathbf{x}_n)^{-1}$ matrisini hesaplamayın. @eq:nle-newton-system sistemini çözün; bu daha ucuzdur ve daha doğrudur. Yakınsama karesel olması gerekirken doğrusalsa, önce Jacobi matrisini sonlu farklarla karşılaştırarak kontrol edin.
:::

::: check chk:nle-systems
1. $\mathbf{f}(x, y) = (x y - 1, x - y)$ için $J_{\mathbf{f}}$ matrisini yazın ve $(2, 1)$ noktasından bir adım atın.
2. @thm:nle-newton-system teoremi neden yalnızca $J_{\mathbf{f}}(\mathbf{p})$ matrisinin tersinir olmasını değil, $r < 1/(2 \beta \gamma)$ koşulunu da ister?
3. Basitleştirilmiş Newton yöntemi neyi kazanır, neyi kaybeder?
:::
