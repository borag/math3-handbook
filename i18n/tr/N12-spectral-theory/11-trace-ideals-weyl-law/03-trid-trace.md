---
title: "İz"
source: content/N12-spectral-theory/11-trace-ideals-weyl-law/03-trid-trace.md
source_hash: "a4e4591f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

N7, pozitif bir iz sınıfı operatörün izini özdeğerlerinin toplamı olarak tanımladı. Her $A \in \mathcal{S}_1$ için iz, köşegen elemanlarının bir toplamıdır.

::: proposition prop:trid-trace (İz)
$A \in \mathcal{S}_1$ ve $(u_k)$, $\mathcal{H}$'nin bir ortonormal tabanı olsun. O zaman $\sum_k \langle u_k, A u_k \rangle$ mutlak yakınsar ve değeri olan $\operatorname{tr} A$ tabana bağlı değildir. İz doğrusaldır, $|\operatorname{tr} A| \le \lVert A \rVert_{\mathcal{S}_1}$'dir ve her sınırlı $B$ için $\operatorname{tr}(AB) = \operatorname{tr}(BA)$'dır.
:::

::: proof
$\sum_n s_n < \infty$ ve $\lVert a_n \rVert, \lVert b_n \rVert \le 1$ olmak üzere $Ax = \sum_n s_n \langle a_n, x \rangle b_n$ olsun. O zaman $k$'ye göre Cauchy-Schwarz eşitsizliği ve Parseval özdeşliği (@thm:hilb-parseval) gereğince $\sum_k \sum_n s_n |\langle a_n, u_k \rangle| \, |\langle u_k, b_n \rangle| \le \sum_n s_n < \infty$ olur. Demek ki çift katlı toplam iki sırada da toplanabilir ve
$$ \sum_k \langle u_k, A u_k \rangle = \sum_n s_n \sum_k \langle a_n, u_k \rangle \langle u_k, b_n \rangle = \sum_n s_n \langle a_n, b_n \rangle , $$ {#eq:trid-trace-pairs}
elde edilir; bu, $(u_k)$'ya bağlı değildir. $Ax = \sum_n s_n \langle e_n, x \rangle \tilde e_n$ Schmidt açılımı bu biçimdedir, dolayısıyla $|\operatorname{tr} A| \le \sum_n s_n$'dir. Doğrusallık açıktır. Ayrıca $BAx = \sum_n s_n \langle e_n, x \rangle B \tilde e_n$ ve $ABx = \sum_n s_n \langle B^* e_n, x \rangle \tilde e_n$'dir. $\lVert B \rVert$'ye bölündükten sonra ikisi de yukarıdaki biçimdedir ve @eq:trid-trace-pairs iki iz için de $\sum_n s_n \langle e_n, B \tilde e_n \rangle$ verir.
:::

Pozitif $A$ için özvektörlerden oluşan bir taban N7'nin izini verir, $T \in \mathcal{S}_2$ için ise $\operatorname{tr} T^* T = \sum_k \lVert T u_k \rVert^2 = \lVert T \rVert_{\mathcal{S}_2}^2$'dir.

::: proposition prop:trid-trace-holder (İz için Hölder eşitsizliği)
$1 < p < \infty$ ve $\frac1p + \frac1q = 1$ olsun. $A \in \mathcal{S}_p$ ve $B \in \mathcal{S}_q$ ise $|\operatorname{tr}(AB)| \le \lVert A \rVert_{\mathcal{S}_p} \lVert B \rVert_{\mathcal{S}_q}$'dur. $\lVert B \rVert_{\mathcal{S}_q}$'nun yerine $\lVert B \rVert$ konursa, aynısı $A \in \mathcal{S}_1$ ve sınırlı $B$ için de geçerlidir.
:::

Bu, $r = 1$ ile @thm:trid-holder teoreminden, @thm:trid-ideal teoreminden ve $|\operatorname{tr}(AB)| \le \lVert AB \rVert_{\mathcal{S}_1}$ eşitsizliğinden çıkar. @exr:trid-trace-holder Horn eşitsizliğini kullanmaz.

::: theorem thm:trid-duality (Dualite)
$B$ için $\ell_B(A) = \operatorname{tr}(AB)$ olsun.

1. $1 < p < \infty$ ve $\frac1p + \frac1q = 1$ olsun. O zaman $B \mapsto \ell_B$, $\mathcal{S}_q$'dan $\mathcal{S}_p$'nin dualinin üzerine bir izometrik izomorfizmadır.
2. $B \mapsto \ell_B$, $B(\mathcal{H})$'den $\mathcal{S}_1$'in dualinin üzerine bir izometrik izomorfizmadır.
3. $B \mapsto \ell_B$, $\mathcal{S}_1$'den $\mathcal{S}_\infty$'un dualinin üzerine bir izometrik izomorfizmadır.
:::

::: proof
$x, y \in \mathcal{H}$ için $\theta_{x, y} z = \langle x, z \rangle y$ olsun; bunun rankı bir, tekil değeri $\lVert x \rVert \lVert y \rVert$'dir. O zaman @eq:trid-trace-pairs gereğince $\operatorname{tr}(\theta_{x, y} B) = \langle x, B y \rangle$'dir. $\mathcal{S}_p$, $\mathcal{S}_1$ ya da $\mathcal{S}_\infty$ için $X$; $\mathcal{S}_q$, $B(\mathcal{H})$ ya da $\mathcal{S}_1$ için $Y$ yazın.

*Adım 1, $\lVert \ell_B \rVert \le \lVert B \rVert_Y$.* Madde 1 ve 2'de bu, @prop:trid-trace-holder önermesidir. Madde 3'te aynı önerme gereğince $|\operatorname{tr}(AB)| = |\operatorname{tr}(BA)| \le \lVert B \rVert_{\mathcal{S}_1} \lVert A \rVert$'dır.

*Adım 2, her fonksiyonel bir $\ell_B$'dir.* $\ell \in X^*$ ve $\beta(x, y) = \ell(\theta_{x, y})$ olsun. O zaman $|\beta(x, y)| \le \lVert \ell \rVert \lVert x \rVert \lVert y \rVert$'dir ve $\beta$, $y$'ye göre doğrusal, $x$'e göre eşlenik doğrusaldır. Sabit tutulan $y$ için @thm:hilb-riesz-frechet, $\beta(x, y) = \langle x, B y \rangle$ olan bir $By$ vektörü verir ve $B$ doğrusal ve sınırlıdır. Demek ki sonlu ranklı her $A$ için $\ell(A) = \operatorname{tr}(AB)$'dir.

*Adım 3, $\lVert B \rVert_Y \le \lVert \ell \rVert$.* $n \le N$ için $(x_n)$ ve $(y_n)$ ortonormal ve $A = \sum_{n \le N} c_n \theta_{y_n, x_n}$ olsun; tekil değerleri $|c_n|$'dir. O zaman $\ell(A) = \sum_n c_n \langle y_n, B x_n \rangle$'dir, dolayısıyla $c$'nin $\ell^p$, $\ell^1$ ya da $\ell^\infty$ normuyla şu geçerlidir:
$$ \Big| \sum_{n \le N} c_n \langle y_n, B x_n \rangle \Big| \le \lVert \ell \rVert \, \lVert c \rVert_{X} , $$ {#eq:trid-duality-test}
Madde 2'de $N = 1$, $\lVert B \rVert \le \lVert \ell \rVert$ verir. Madde 1 ve 3'te önce $B$'nin kompakt olmadığını varsayalım. O zaman $B^* B$ kompakt değildir ve bir $\varepsilon > 0$ için $[\varepsilon^2, \infty)$'a ait spektral alt uzayı sonsuz boyutludur. Onun içinde, her biri önceki $x_m$ ve $B^* B x_m$'lere ortogonal olan $x_n$ birim vektörlerini seçin ve $y_n = Bx_n / \lVert Bx_n \rVert$ deyin. O zaman $(y_n)$ ortonormaldir ve $\langle y_n, B x_n \rangle = \lVert B x_n \rVert \ge \varepsilon$'dur; $c_n = 1$ ile @eq:trid-duality-test büyük $N$ için bozulur. Demek ki $B$ kompakttır. $x_n = e_n$ ve $y_n = \tilde e_n$ Schmidt çiftleriyle @eq:trid-duality-test, $\sum_{n \le N} c_n s_n(B) \le \lVert \ell \rVert \lVert c \rVert_X$ olur. Madde 1'de $c_n = s_n^{q - 1}$, madde 3'te $c_n = 1$ seçimi $(\sum_{n \le N} s_n^q)^{1/q} \le \lVert \ell \rVert$ ve $\sum_{n \le N} s_n \le \lVert \ell \rVert$ verir. Demek ki $\lVert B \rVert_Y \le \lVert \ell \rVert$ ile $B \in Y$'dir ve Adım 1 gereğince $\ell_B$, $X$ üzerinde tanımlı ve süreklidir. Sonlu ranklı operatörler $X$'te yoğundur: $N$ terimden sonra kesilen Schmidt açılımının $A$'dan farkı, tekil değerleri $s_{N+1}, s_{N+2}, \ldots$ olan bir operatördür. Sürekli $\ell$ ve $\ell_B$ fonksiyonelleri onların üzerinde eşittir, dolayısıyla $\ell = \ell_B$'dir.
:::

Köşegen operatörler üzerinde bu dualite $(\ell^p)^* = \ell^q$'dur.

::: theorem thm:trid-lidskii (Lidskii teoremi)
$A \in \mathcal{S}_1$ olsun ve $\lambda_n$'ler onun, her biri cebirsel katlılığı kadar listelenen sıfırdan farklı özdeğerleri olsun. O zaman $\sum_n |\lambda_n| < \infty$ ve $\operatorname{tr} A = \sum_n \lambda_n$ olur.
:::

*Normal $A$ için ispat.* $A_1 = \frac12 (A + A^*)$ ve $A_2 = \frac{1}{2i} (A - A^*)$ operatörleri kompakt ve öz-eşleniktir ve $A^* A = A A^*$ olduğundan $A_1 A_2 = A_2 A_1$'dir. @thm:cst-spectral gereğince $\mathcal{H}$, $\ker A_1$'in ve $A_1$'in $\mu \ne 0$ için, her biri sonlu boyutlu olan özuzaylarının ortogonal toplamıdır. $A_2$, $A_1$ ile değişmeli olduğundan bu uzayların her birini kendi içine götürür. Sonlu boyutlu bir özuzay üzerinde $A_2$, özvektörlerden oluşan ortonormal bir tabanı olan Hermitsel bir matristir. $\ker A_1$ üzerinde @thm:cst-spectral, çekirdeğinin bir ortonormal tabanıyla birlikte, $A_2$'nin kısıtlamasına uygulanır. Bunlar birlikte, $A e_n = \lambda_n e_n$ ve $A^* e_n = \overline{\lambda_n} e_n$ olan bir $(e_n)$ ortonormal tabanı verir. Bu tabanda $A$ köşegendir, dolayısıyla cebirsel ve geometrik katlılıklar eşittir. O zaman $A^* A e_n = |\lambda_n|^2 e_n$'dir, dolayısıyla $|A| e_n = |\lambda_n| e_n$'dir ve azalan sırada $|\lambda_n| \ne 0$ sayıları $s_n(A)$'lardır. Böylece $\sum_n |\lambda_n| = \lVert A \rVert_{\mathcal{S}_1} < \infty$'dur ve $(e_n)$ tabanındaki iz $\sum_n \langle e_n, A e_n \rangle = \sum_n \lambda_n$'dir. Öz-eşlenik $A$, $A_2 = 0$ durumudur. Genel $A$ için özvektörlerden oluşan bir taban yoktur ve Lidskii'nin ispatı, bir tam fonksiyon olarak $\det(I + zA)$ determinantını kullanır [@simon2005, Bölüm 3].

::: example ex:trid-mercer (Bir integral operatörün izi)
$k$, $[0, 1]^2$ üzerinde bir Mercer çekirdeği olsun. @thm:cst-mercer gereğince $T_k \in \mathcal{S}_1$'dir ve $\operatorname{tr} T_k = \int_0^1 k(x, x) \, dx$'tir; bu, özvektörlerden oluşan bir tabandaki izdir. $k(x, y) = \min(x, y)$ için operatör $J J^*$'dır, çünkü $J J^* g(x) = \int_0^x \int_s^1 g(y) \, dy \, ds = \int_0^1 \min(x, y) g(y) \, dy$'dir. $\int_0^1 x \, dx = \frac12$ olan izi, @ex:trid-volterra örneğindeki gibi, $\lVert J^* \rVert_{HS}^2 = \lVert J \rVert_{HS}^2$'dir.
:::

::: check chk:trid-trace
1. $A$'nın $\mathbb{C}^2$'nin bir tabanındaki matrisi $\begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$ olsun. $\operatorname{tr} A$'yı $\lVert A \rVert_{\mathcal{S}_1}$ ile karşılaştırın.
2. $[0, 1]^2$ üzerindeki $k(x, y) = e^{x + y}$ çekirdeği için $\operatorname{tr} T_k$'yi bulun.
:::
