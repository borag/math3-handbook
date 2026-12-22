---
title: "Köşeleri olan fonksiyonların türevleri"
source: content/N7-functional-analysis/12-schwartz-distributions/01-lcvx-examples.md
source_hash: "7cad13ed"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{R}$ üzerinde $f(x) = \frac12 |x|$ olsun. $x \ne 0$ için $f'(x) = \frac12 \operatorname{sign} x$ ve $f''(x) = 0$'dır. Demek ki noktasal ikinci türev köşeyi unutur.

$\varphi$, sınırlı bir aralığın dışında $0$ olan bir $C^2$ fonksiyonu olsun. Bir $C^2$ fonksiyonu $g$ için iki kısmi integrasyon $\int g'' \varphi \, dx = \int g \, \varphi'' \, dx$ verir. Sağ taraf $g = f$ için de anlamlıdır. $(0, \infty)$ üzerinde şu geçerlidir:
$$ \int_0^\infty \frac{x}{2} \, \varphi''(x) \, dx = \Big[ \frac{x}{2} \, \varphi'(x) \Big]_0^\infty - \int_0^\infty \frac12 \, \varphi'(x) \, dx = \frac12 \, \varphi(0) , $$
ve $(-\infty, 0)$ üzerindeki integral de $\frac12 \varphi(0)$ verir. Buradan şu çıkar:
$$ \int_{\mathbb{R}} f(x) \, \varphi''(x) \, dx = \varphi(0) . $$ {#eq:lcvx-corner}
Demek ki $f''$, @fig:lcvx-opening içindeki tümseklerin yaptığı gibi, $\varphi$ üzerinde $0$'daki değerlendirme olarak etki eder. Kısım 12.5, $\int g \varphi \, dx = \varphi(0)$ eşitliğini böyle $\varphi$'lerin hepsi için sağlayan yerel integrallenebilir bir $g$ fonksiyonunun bulunmadığını gösterir. Demek ki $f''$ yeni bir nesnedir: kompakt destekli pürüzsüz fonksiyonlar üzerinde bir doğrusal dönüşüm.

Böyle bir $u$ dönüşümü sürekli olmalıdır. Türevi $\varphi \mapsto - u(\varphi')$ olacaktır, dolayısıyla test fonksiyonlarının yakınsaması onların bütün türevlerini denetlemelidir. Sıradaki iki uzayın gösterdiği gibi, tek başına hiçbir norm bunu yapmaz.

## İyi bir normu olmayan iki uzay

Birinci uzay, G1'in yakınsamasıyla, yani kompakt kümeler üzerinde düzgün yakınsamayla (@def:fsp-compact-convergence) $C(\mathbb{R})$'dir. $k = 1, 2, \ldots$ için şöyle tanımlayalım:
$$ p_k(g) = \sup_{|x| \le k} |g(x)| . $$
O zaman kompakt kümeler üzerinde düzgün olarak $g_j \to g$ olması, ancak ve ancak her $k$ için $p_k(g_j - g) \to 0$ ise geçerlidir. Hiçbir $p_k$ bir norm değildir, çünkü sürekli bir fonksiyon $[-k, k]$ üzerinde sıfır olup başka yerlerde sıfırdan farklı olabilir.

İkinci uzay, $[0, 1]$ üzerindeki pürüzsüz fonksiyonların uzayı olan $C^\infty[0, 1]$'dir; yakınsaması bütün türevlerin yakınsamasıdır: her $i$ için $[0, 1]$ üzerinde düzgün olarak $g_j^{(i)} \to g^{(i)}$ olduğunda $g_j \to g$ olur. $k = 0, 1, 2, \ldots$ için şöyle tanımlayalım:
$$ q_k(g) = \max_{0 \le i \le k} \sup_{0 \le x \le 1} |g^{(i)}(x)| . $$
Her $q_k$ bir normdur, ama $q_0$ bu yakınsamayı vermez. $g_j(x) = \sin(j x)/j$ fonksiyonları için $q_0(g_j) \le 1/j \to 0$ olur, oysa $g_j'(x) = \cos(j x)$'tir, dolayısıyla her $j$ için $q_1(g_j) = 1$ olur.

İki uzayda da yakınsamayı, her biri bir norma benzeyen $p_k$ ya da $q_k$ fonksiyonlarının bir dizisi verir. Kısım 12.2 böyle bir aileden bir topoloji kurar, Kısım 12.3 ise ona bir metrik bulur. @exr:lcvx-smooth-no-norm alıştırması, hiçbir normun $C^\infty[0, 1]$'in topolojisini vermediğini gösterir.

## Plan

Kısım 12.2 yerel dışbükey uzayları tanımlar ve onlar için Hahn-Banach teoremini verir. Kısım 12.3, Bölüm 5'in teoremlerinin geçerli olduğu Fréchet uzaylarını işler. Kısım 12.4-12.6 test fonksiyonlarını ve distribüsyonları kurar ve distribüsyonların türevlerini alır. Kısım 12.7 temel çözümleri bulur ve Kısım 12.8, N5'e geri döner.

::: check chk:lcvx-examples
1. $g(x) = |x - 1|$ olsun. @eq:lcvx-corner eşitliğindeki gibi bir $\varphi$ için $\int g \, \varphi'' \, dx$'i $\varphi$ cinsinden ifade edin.
2. $g \mapsto \sup_{|x| \le 1} |g'(x)|$, $C^1(\mathbb{R})$ üzerinde bir norm mudur?
3. $[0, 1]$ üzerinde $g(x) = x^2$ için $q_0(g)$, $q_1(g)$ ve $q_2(g)$'yi bulun.
:::
