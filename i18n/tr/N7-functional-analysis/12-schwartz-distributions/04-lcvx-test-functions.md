---
title: "Test fonksiyonları"
source: content/N7-functional-analysis/12-schwartz-distributions/04-lcvx-test-functions.md
source_hash: "77862952"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir distribüsyon, kompakt bir kümenin dışında sıfır olan pürüzsüz fonksiyonlar üzerinde etki eder. Bu kısım onları kurar ve integrallenebilir fonksiyonlara ve sürekli fonksiyonlara onlarla yaklaşılabildiğini gösterir.

## Tümsek

Bir aralık üzerinde sıfır olan analitik bir fonksiyon her yerde sıfırdır, dolayısıyla sıfırdan farklı, kompakt destekli pürüzsüz bir fonksiyon analitik değildir. $e^{-1/t}$ fonksiyonu böyle bir fonksiyon verir.

::: proposition prop:lcvx-bump (Tümsek fonksiyonu)
$t > 0$ için $h(t) = e^{-1/t}$ ve $t \le 0$ için $h(t) = 0$ olsun.

1. $h$ fonksiyonunun $\mathbb{R}$ üzerinde her mertebeden türevi vardır. $t > 0$ için, $P_k$ derecesi $2 k$ olan bir polinom olmak üzere, $h^{(k)}(t) = P_k(1/t) \, e^{-1/t}$ ve $t \le 0$ için $h^{(k)}(t) = 0$ olur.
2. $\mathbb{R}^n$ üzerindeki $\psi(x) = h(1 - |x|^2)$ fonksiyonunun her mertebeden türevi vardır. $|x| < 1$ için pozitiftir, $|x| \ge 1$ için $0$'dır ve $\psi(0) = 1/e$'dir.
:::

::: proof
Madde 1. $P_0 = 1$ ve $P_{k+1}(s) = s^2 \big( P_k(s) - P_k'(s) \big)$ olsun. $s = 1/t$ ve $ds/dt = -s^2$ ile $P_k(s) e^{-s}$'nin türevi $-s^2 (P_k'(s) - P_k(s)) e^{-s} = P_{k+1}(s) e^{-s}$'dir. Demek ki tümevarımla formül $t > 0$ üzerinde geçerlidir. $t = 0$'da $h^{(k)}(0) = 0$ olduğunu varsayın. Sağ fark bölümü $s \to \infty$ iken $h^{(k)}(t)/t = s P_k(s) e^{-s} \to 0$'dır, sol fark bölümü $0$'dır. Demek ki $h^{(k+1)}(0) = 0$ olur.

2\. madde, zincir kuralından ve $h(t) > 0$ olmasının ancak ve ancak $t > 0$ ise geçerli olmasından çıkar.
:::

::: lean prop:lcvx-bump
:::

$\mathbb{R}$ üzerinde, $|x| < 1$ için $\psi(x) = e^{-1/(1 - x^2)}$'dir. $0$'ın yakınında $\psi(x) = e^{-1} e^{-x^2 - x^4 - \cdots}$, dolayısıyla $\psi'(0) = 0$ ve $\psi''(0) = -2/e$ olur. @fig:lcvx-bump içindeki resim $\psi$'yi ve ilk iki türevini gösteriyor.

::: figure fig:lcvx-bump {fig=n7-lcvx-bump width=0.95}
$\mathbb{R}$ üzerindeki $\psi$ tümseği, birinci türevi ve ikinci türevi, $[-1.2, 1.2]$ üzerinde. Üçü de $[-1, 1]$'in dışında sıfırdır.
:::

$\psi((x - a)/r)$ fonksiyonu $B(a, r)$ yuvarında pozitiftir ve yalnızca orada pozitiftir.

## Test fonksiyonları uzayı

$\Omega$ üzerinde sürekli bir $f$ fonksiyonunun $\operatorname{supp} f$ desteği, G1'deki gibi, $f \ne 0$ olan kümenin $\Omega$ içindeki kapanışıdır.

::: definition def:lcvx-test-function (Test fonksiyonları)
$\Omega$ üzerinde bir **kompakt destekli pürüzsüz fonksiyon** (smooth function with compact support), desteği $\Omega$'nın kompakt bir alt kümesi olan bir $\varphi \in C^\infty(\Omega)$ fonksiyonudur. Bu fonksiyonlar $C_c^\infty(\Omega)$ uzayını oluşturur. Kompakt bir $K \subseteq \Omega$ kümesi için $\mathcal{D}_K$, $\operatorname{supp} \varphi \subseteq K$ olan $\varphi$'lerin, şu normlarla alınan alt uzayıdır:
$$ p_m(\varphi) = \max_{|\alpha| \le m} \sup_{x \in \Omega} |\partial^\alpha \varphi(x)| \qquad (m = 0, 1, 2, \ldots) . $$ {#eq:lcvx-pm}
$\mathcal{D}(\Omega)$ **test fonksiyonları uzayı** (space of test functions), aşağıdaki yakınsamayla $C_c^\infty(\Omega)$'dır. Her $j$ için $\operatorname{supp} \varphi_j \subseteq K$ olan ortak bir kompakt $K \subseteq \Omega$ kümesi varsa ve her $\alpha$ çoklu indisi için düzgün olarak $\partial^\alpha \varphi_j \to \partial^\alpha \varphi$ ise, bir dizi için $\mathcal{D}(\Omega)$'da $\varphi_j \to \varphi$ olur.
:::

::: lean def:lcvx-test-function
:::

Demek ki $\mathcal{D}(\Omega)$'da $\varphi_j \to \varphi$ olması, ancak ve ancak bütün $\varphi_j$'ler ve $\varphi$ aynı $\mathcal{D}_K$'nin içindeyse ve onun topolojisinde yakınsama varsa geçerlidir. Her $\mathcal{D}_K$ bir Fréchet uzayıdır; bunun ispatı, kısmi türevlerle, @exr:lcvx-smooth-complete alıştırmasının ispatıdır.

Örneğin $\mathcal{D}(\mathbb{R})$'de $\frac1j \psi \to 0$ olur. $\theta_j(x) = \psi(x - j)$ fonksiyonları her $x$'te $0$'a yakınsar, ama $\mathcal{D}(\mathbb{R})$'de yakınsamaz, çünkü $[j - 1, j + 1]$ destekleri ortak bir kompakt kümenin içinde değildir.

## Hiçbir norm bu yakınsamayı vermez

İkinci örnek $\mathcal{D}(\Omega)$'nın neden normu olmadığını gösterir. $\lVert \cdot \rVert$, $C_c^\infty(\Omega)$ üzerinde herhangi bir norm olsun. $\Omega$'nın her kompakt alt kümesini sonunda terk eden $x_k \in \Omega$ noktaları ve $\overline{B}(x_k, r_k) \subseteq \Omega$ olan $r_k > 0$ yarıçapları seçin. $\psi_k(x) = \psi((x - x_k)/r_k)$ olsun ve şöyle tanımlayalım:
$$ \theta_k = \frac{1}{k \, \lVert \psi_k \rVert} \, \psi_k . $$
O zaman $\lVert \theta_k \rVert = 1/k \to 0$ olur. Ama $\theta_k(x_k) > 0$'dır, dolayısıyla $\theta_k$'lerin destekleri $\Omega$'nın ortak bir kompakt alt kümesinin içinde değildir ve $\theta_k$, $\mathcal{D}(\Omega)$'da $0$'a yakınsamaz. Demek ki $\mathcal{D}(\Omega)$'daki yakınsama hiçbir normun yakınsaması değildir.

Schwartz, $\mathcal{D}(\Omega)$'ya, yakınsak dizileri @def:lcvx-test-function tanımındakiler olan yerel dışbükey bir topoloji verdi ve bu topolojiyi hiçbir metrik vermez [@rudin1991]. Bu bölüm yalnızca dizileri kullanır.

## Yumuşatıcılar

$\mathbb{R}^n$ üzerinde $\rho = \psi / \int \psi$ ve $\rho_\varepsilon(x) = \varepsilon^{-n} \rho(x/\varepsilon)$ olsun. O zaman $\rho_\varepsilon \ge 0$'dır, $|x| \ge \varepsilon$ için $\rho_\varepsilon = 0$'dır ve $\int \rho_\varepsilon = 1$'dir. Bu, N6'nın yumuşatıcısıdır (@def:lsp-mollifier); burada $\varphi$ bir test fonksiyonu olduğundan $\rho_\varepsilon$ diye yazılır. Bir $A$ kümesi için $A_\varepsilon$, $A$'ya uzaklığı en çok $\varepsilon$ olan noktaların kümesi olsun.

::: theorem thm:lcvx-mollifier-density (Yumuşatıcılar ve yoğunluk)
1. $g$, $\mathbb{R}^n$'nin her kompakt alt kümesi üzerinde integrallenebilir olsun. O zaman $g * \rho_\varepsilon \in C^\infty(\mathbb{R}^n)$ ve $\partial^\alpha (g * \rho_\varepsilon) = g * \partial^\alpha \rho_\varepsilon$ olur. Bir $A$ kümesinin dışında hemen her yerde $g = 0$ ise $A_\varepsilon$'un dışında $g * \rho_\varepsilon = 0$ olur.
2. $\varphi$, $\mathbb{R}^n$'de kompakt destekli ve sürekli olsun. O zaman $\varepsilon \to 0$ iken düzgün olarak $\varphi * \rho_\varepsilon \to \varphi$ olur. $\varphi \in C_c^\infty(\mathbb{R}^n)$ ise her $\alpha$ için düzgün olarak $\partial^\alpha (\varphi * \rho_\varepsilon) \to \partial^\alpha \varphi$, dolayısıyla $\mathcal{D}(\mathbb{R}^n)$'de $\varphi * \rho_\varepsilon \to \varphi$ olur.
3. $1 \le p < \infty$ olsun. O zaman $C_c^\infty(\Omega)$, $L^p(\Omega)$ içinde yoğundur. $\Omega$'da kompakt destekli her sürekli fonksiyon, $C_c^\infty(\Omega)$'daki, destekleri $\Omega$'nın ortak bir kompakt alt kümesinde olan fonksiyonların düzgün limitidir.
:::

::: proof
Madde 1. @prop:lsp-mollify önermesinden sonraki gibi, $\int g(y) \, \rho_\varepsilon(x - y) \, dy$'nin türevini integral işareti altında alın (@thm:mct-parameter-derivative). $x_0$'ın yakınında sınır, $|y - x_0| \le \varepsilon + 1$ üzerinde $|g(y)| \sup |\partial_j \rho_\varepsilon|$'dur. $x \notin A_\varepsilon$ ise $y \in A$ için $\rho_\varepsilon(x - y) = 0$ olur.

Madde 2. $\int \rho_\varepsilon = 1$ olduğundan şu geçerlidir:
$$ |\varphi * \rho_\varepsilon(x) - \varphi(x)| \le \int |\varphi(x - y) - \varphi(x)| \, \rho_\varepsilon(y) \, dy \le \sup_{|y| \le \varepsilon, \ z \in \mathbb{R}^n} |\varphi(z - y) - \varphi(z)| , $$
ve $\varphi$ düzgün sürekli olduğundan sağ taraf $0$'a yakınsar. Pürüzsüz bir $\varphi$ için $\int \varphi(x - y) \, \rho_\varepsilon(y) \, dy$'nin türevini almak, düzgün olarak $\partial^\alpha (\varphi * \rho_\varepsilon) = (\partial^\alpha \varphi) * \rho_\varepsilon \to \partial^\alpha \varphi$ verir. $\varepsilon \le 1$ için bütün destekler $(\operatorname{supp} \varphi)_1$ içindedir.

Madde 3. N6, $\Omega = \mathbb{R}^n$ için yoğunluğu @thm:lsp-dense ile ispatladı. Genel bir $\Omega$ için $K_j$, $|x| \le j$ olan ve $\mathbb{R}^n \setminus \Omega$'ya uzaklığı en az $1/j$ olan $x \in \Omega$'ların kümesi olsun; $\Omega = \mathbb{R}^n$ için $K_j$, $|x| \le j$ yuvarıdır. $K_j$'ler kompakttır, artar ve birleşimleri $\Omega$'dır. $f \in L^p(\Omega)$ ve $\eta > 0$ olsun. Baskın yakınsaklık gereğince, bir $j$ için $g = f \mathbf{1}_{K_j}$ fonksiyonu $\lVert f - g \rVert_p < \eta$ eşitsizliğini sağlar. 1\. madde ve @prop:lsp-mollify gereğince, küçük $\varepsilon < 1/(2 j)$ için $g * \rho_\varepsilon$ fonksiyonu pürüzsüzdür, desteği $(K_j)_\varepsilon \subseteq \Omega$ içindedir ve $\lVert g * \rho_\varepsilon - g \rVert_p < \eta$ olur. $K \subseteq \Omega$ kompakt desteği olan sürekli bir $\varphi$ için, $\varepsilon$'u $K$'nin $\mathbb{R}^n \setminus \Omega$'ya uzaklığının yarısından küçük alın ($\Omega = \mathbb{R}^n$ ise herhangi bir $\varepsilon$) ve 2. maddeyi kullanın.
:::

::: lean thm:lcvx-mollifier-density
:::

@fig:lcvx-mollifier içindeki resim 1. maddeyi üç sıçraması olan bir basamak fonksiyonu için gösteriyor. Her yumuşatılmış fonksiyon, basamak fonksiyonundan yalnızca sıçramalara uzaklığın en çok $\varepsilon$ olduğu yerlerde farklıdır.

::: figure fig:lcvx-mollifier {fig=n7-lcvx-mollifier width=0.95}
$[-1, 0)$ üzerinde $1$, $[0, 1)$ üzerinde $2$, başka yerlerde $0$ olan basamak fonksiyonu ve $\varepsilon = 0.5$, $0.2$ ve $0.05$ için yumuşatılmış hâlleri $g * \rho_\varepsilon$.
:::

Bilgisayarda bir fonksiyon, bir ızgara üzerindeki örneklerin listesidir ve yumuşatıcı, toplamı $1$ olan bir ağırlık listesi olur.

::: algorithm alg:lcvx-mollify (Örneklenmiş bir fonksiyonu yumuşatmak)
1. girdi: bir fonksiyonun $0 \le i < N$ için $a + i h$ noktalarındaki $g_i$ örnekleri ve bir $\varepsilon \ge h$ genişliği
2. $M = \lfloor \varepsilon / h \rfloor$ olsun ve $|m| \le M$ için $w_m = \psi(m h / \varepsilon)$ alın
3. ağırlıkların toplamı $1$ olsun diye her $w_m$'yi $\sum_m w_m$'ye bölün
4. her $i$ için $s_i = \sum_{|m| \le M} w_m \, g_{i - m}$ alın; burada ızgaranın dışında $g_{i - m} = 0$'dır
5. $s_i$ örneklerini döndürün
:::

```go file=examples/N7/distrib/distrib.go region=mollify
m := int(eps / h)
w := make([]float64, 2*m+1)
sum := 0.0
for k := -m; k <= m; k++ {
    w[k+m] = Bump(float64(k) * h / eps)
    sum += w[k+m]
}
s := make([]float64, len(g))
for i := range g {
    for k := -m; k <= m; k++ {
        if j := i - k; j >= 0 && j < len(g) {
            s[i] += w[k+m] / sum * g[j]
        }
    }
}
return s
```

3\. adım, $\int \rho_\varepsilon = 1$ eşitliğinin ayrık biçimidir.

::: check chk:lcvx-test-functions
1. @prop:lcvx-bump önermesindeki $P_1$ ve $P_2$'yi hesaplayın.
2. $\varphi_j(x) = \psi(x) \sin(j x)/j$, $\mathcal{D}(\mathbb{R})$'de yakınsar mı? $\varphi_j(x) = \psi(x) \sin(j x)/j^5$ yakınsar mı?
3. $\mathbb{R}$ üzerinde, $(0, 1) \cup (2, 3)$ kümesinde pozitif olan ve yalnızca orada pozitif olan bir test fonksiyonu verin.
:::
