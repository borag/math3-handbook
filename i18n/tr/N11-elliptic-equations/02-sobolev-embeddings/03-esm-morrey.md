---
title: "Morrey eşitsizliği"
source: content/N11-elliptic-equations/02-sobolev-embeddings/03-esm-morrey.md
source_hash: "d6e2b286"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$p > n$ için ince bir sivri uç pahalıdır. Yüksekliği $1$ olan koninin $\int |\nabla u|^p \, dx = \omega_n \varepsilon^{n-p}$ enerjisi, $\varepsilon \to 0$ için $\infty$'a gider. Demek ki $\nabla u \in L^p$ olmasının, $u$'nun yakın iki noktadaki farkını sınırlamasını bekleriz. İspat için $u(x)$'i bir ortalamayla karşılaştırırız.

## Ortalamasına karşı bir fonksiyon

::: definition def:esm-riesz-potential (Riesz potansiyeli)
$f \colon \mathbb{R}^n \to [0, \infty]$ ölçülebilir olsun. $f$'nin $1$ mertebeli **Riesz potansiyeli** (Riesz potential) şudur:
$$ I_1 f(x) = \int_{\mathbb{R}^n} \frac{f(y)}{|x - y|^{n-1}} \, dy \in [0, \infty] , \qquad x \in \mathbb{R}^n . $$ {#eq:esm-riesz-potential}
Bir alt küme üzerindeki bir $f$ fonksiyonu için, alt kümenin dışında $f = 0$ alırız.
:::

$0 < \alpha < n$ olan $|x - y|^{\alpha - n}$ ile $\alpha$ mertebeli potansiyel elde edilir. Birçok kitap öne bir sabit çarpan koyar. $n = 3$ ve $\alpha = 2$ için bu, $\frac{1}{4\pi}$ çarpanı farkıyla, N9'un Newton potansiyelidir.

::: lemma lem:esm-riesz-potential (Ortalamasına karşı bir fonksiyon)
$K \subset \mathbb{R}^n$ açık, sınırlı ve dışbükey olsun, $d$ onun çapı olsun ve $u \in W^{1,1}(K)$ olsun. O zaman hemen her $x \in K$ için şu geçerlidir:
$$ |u(x) - u_K| \le \frac{d^n}{n |K|} \int_K \frac{|\nabla u(y)|}{|x - y|^{n-1}} \, dy . $$ {#eq:esm-mean-bound}
$u$ ayrıca $K$'de $C^1$ sınıfındansa bu, her $x \in K$ için geçerlidir.
:::

::: proof
Plan: $C^1$ sınıfından bir fonksiyon için doğru parçası boyunca $x$'ten $y$'ye gidin ve $y$ üzerinden ortalama alın. Genel $u$ için limit alın.

*$u \in C^1(K) \cap W^{1,1}(K)$ durumu.* $K$ üzerinde $g = |\nabla u|$ ve dışarıda $g = 0$ olsun. $x \ne y$ olan $x, y \in K$ için $\xi = \frac{y - x}{|y - x|}$ olsun. $x$'ten $y$'ye giden doğru parçası $K$'nin içindedir, dolayısıyla şu geçerlidir:
$$ |u(x) - u(y)| \le \int_0^{|y - x|} g(x + \rho \xi) \, d\rho \le \int_0^\infty g(x + \rho \xi) \, d\rho . $$
$y \in K$ üzerinden ortalama alın. Son integral yalnızca $\xi$ yönüne bağlıdır ve $K$ açık olduğundan $K \subset B_d(x)$'tir. $x$'in çevresindeki kutupsal koordinatlarda (@thm:cvar-polar; $n = 1$ için küre, sayma ölçüsüyle $\{-1, 1\}$'dir) şu geçerlidir:
$$ |u(x) - u_K| \le \frac{1}{|K|} \int_0^d t^{n-1} \, dt \int_{S^{n-1}} \int_0^\infty g(x + \rho \xi) \, d\rho \, d\sigma(\xi) = \frac{d^n}{n |K|} \int_{\mathbb{R}^n} \frac{g(y)}{|x - y|^{n-1}} \, dy . $$
Son adımda $d\rho = \rho^{1-n} \rho^{n-1} \, d\rho$ yazdık ve kutupsal koordinatlardan geri döndük.

*Genel durum.* @thm:esb-meyers-serrin gereğince $W^{1,1}(K)$'de $u_j \to u$ olan $u_j \in C^\infty(K) \cap W^{1,1}(K)$'ler vardır. Ortalamalar yakınsar. $f \ge 0$ olan $f \in L^1(K)$ için Tonelli teoremi şunu verir:
$$ \int_K I_1 f \, dx = \int_K f(y) \int_K \frac{dx}{|x - y|^{n-1}} \, dy \le n \omega_n d \int_K f \, dy , $$ {#eq:esm-potential-l1}
çünkü $K \subset B_d(y)$ ve $\int_{B_d} |z|^{1-n} \, dz = n \omega_n d$'dir. $f = \big| |\nabla u_j| - |\nabla u| \big| \le |\nabla u_j - \nabla u|$ ile $L^1(K)$'de $I_1 |\nabla u_j| \to I_1 |\nabla u|$ olduğunu görürüz. Bir alt dizi için $u_j$ ve $I_1 |\nabla u_j|$, $K$'de hemen her yerde yakınsar ve @eq:esm-mean-bound limite geçer.
:::

Yarıçapı $r$ olan bir $K$ yuvarı için çarpan $\frac{(2r)^n}{n \omega_n r^n} = \frac{2^n}{n \omega_n}$'dir. $r$'ye bağlı değildir.

## Hölder sürekliliği

::: definition def:esm-holder-space (Hölder uzayları)
$U \subset \mathbb{R}^n$ açık, $0 < \gamma \le 1$ ve $m \ge 0$ bir tam sayı olsun. $u \colon U \to \mathbb{R}$ için şöyle tanımlayalım:
$$ [u]_\gamma = \sup_{x, y \in U, \, x \ne y} \frac{|u(x) - u(y)|}{|x - y|^\gamma} . $$ {#eq:esm-seminorm}
$C^{m,\gamma}(\bar U)$ *Hölder uzayı*, $|\alpha| \le m$ olan bütün $\partial^\alpha u$'ları sınırlı olan ve $|\alpha| = m$ için $[\partial^\alpha u]_\gamma < \infty$ olan bütün $u \in C^m(U)$'ların kümesidir. Normu şudur:
$$ \lVert u \rVert_{C^{m,\gamma}(\bar U)} = \sum_{|\alpha| \le m} \sup_U |\partial^\alpha u| + \sum_{|\alpha| = m} [\partial^\alpha u]_\gamma . $$
:::

$[u]_\gamma < \infty$ ise $u$ düzgün süreklidir. Demek ki $\bar U$'ya tek bir sürekli genişletmesi vardır ve gösterimdeki çizgi yerindedir.

::: theorem thm:esm-morrey (Morrey eşitsizliği)
$n \ge 1$, $n < p < \infty$ ve $\gamma = 1 - \frac np$ olsun. Her $u \in W^{1,p}(\mathbb{R}^n)$, sürekli bir fonksiyona hemen her yerde eşittir; ona da $u$ deriz. Yalnızca $n$ ve $p$'ye bağlı $C$ sabitleriyle, $\mathbb{R}^n$'deki bütün $x \ne y$'ler için, **Morrey eşitsizliği** (Morrey's inequality) geçerlidir:
$$ |u(x) - u(y)| \le C \, |x - y|^\gamma \, \lVert \nabla u \rVert_{L^p(B)} , \qquad B = B_{2|x-y|}(x) , $$ {#eq:esm-morrey}
ve $\sup |u| \le C \lVert u \rVert_{W^{1,p}(\mathbb{R}^n)}$'dir. Özellikle $u \in C^{0,\gamma}(\mathbb{R}^n)$'dir.
:::

::: proof
Plan: bir test fonksiyonu için lemmayı, iki noktayı da içeren tek bir dışbükey kümeye uygularız. $p > n$ için $|z|^{1-n}$, $0$'ın yakınında $L^{p'}$'de olduğundan, Hölder eşitsizliği potansiyeli sınırlar. Sonra limit alırız.

*Potansiyel.* $R > 0$ ve $f \ge 0$ olan $f \in L^p(B_R(x))$ alalım. Hölder eşitsizliği ve @prop:cvar-power-integrable gereğince şu geçerlidir:
$$ \int_{B_R(x)} \frac{f(y)}{|x - y|^{n-1}} \, dy \le \lVert f \rVert_{L^p(B_R(x))} \Big( \int_{B_R} |z|^{-(n-1)p'} \, dz \Big)^{1/p'} = \Big( \frac{n \omega_n}{\gamma p'} \Big)^{1/p'} R^\gamma \, \lVert f \rVert_{L^p(B_R(x))} . $$ {#eq:esm-potential-holder}
Burada $n - (n-1) p' = p' \big( \frac{n}{p'} - n + 1 \big) = p' \big( 1 - \frac np \big) = \gamma p' > 0$'dır.

*İki nokta.* $u$ bir test fonksiyonu, $x \ne y$ ve $r = |x - y|$ olsun. @fig:esm-morrey içindeki $K = B_{2r}(x) \cap B_{2r}(y)$ *merceği* dışbükeydir ve $x$ ile $y$'yi içerir. Çapı en çok $4r$'dir. $x$ ile $y$'nin ortasının çevresindeki $r$ yarıçaplı yuvarı içerir, dolayısıyla $|K| \ge \omega_n r^n$'dir. $x$ noktası için lemma ve $R = 2r$ ile, $K$ üzerinde $f = |\nabla u|$ ve $K$'nin dışında $f = 0$ alınarak @eq:esm-potential-holder, şunu verir:
$$ |u(x) - u_K| \le \frac{(4r)^n}{n \omega_n r^n} \Big( \frac{n \omega_n}{\gamma p'} \Big)^{1/p'} (2r)^\gamma \, \lVert \nabla u \rVert_{L^p(K)} = C r^\gamma \, \lVert \nabla u \rVert_{L^p(K)} . $$
Aynı sınır $|u(y) - u_K|$ için de geçerlidir. $K \subset B_{2r}(x)$ olduğundan ikisinin toplamı @eq:esm-morrey eşitsizliğidir.

*Büyüklük.* $u$ bir test fonksiyonu ve $B = B_1(x)$ olsun. O zaman Hölder eşitsizliği gereğince $|u_B| \le |B|^{-1/p} \lVert u \rVert_{L^p(B)}$'dir. $K = B$ için lemma ve $R = 1$ ile @eq:esm-potential-holder, $|u(x) - u_B|$'yi $C \lVert \nabla u \rVert_{L^p}$ ile sınırlar. Demek ki bütün $x$'ler için $|u(x)| \le C \lVert u \rVert_{W^{1,p}}$'dir.

*Limitler.* $u \in W^{1,p}(\mathbb{R}^n)$ olsun ve $W^{1,p}(\mathbb{R}^n)$'de $u_j \to u$ test fonksiyonları alın. $u_j - u_k$ için son sınır gereğince bunlar düzgün yakınsar. Limit süreklidir ve hemen her yerde $u$'ya eşittir. İki eşitsizlik de limite geçer.
:::

::: figure fig:esm-morrey {fig=n11-esm-morrey width=0.7}
Aralarındaki uzaklık $r$ olan iki nokta, $x$ ve $y$, çevrelerindeki $2r$ yarıçaplı yuvarlar ve bunların $K$ merceği. Her noktadaki değer, $K$ üzerindeki ortalamayla karşılaştırılır. Ortanın çevresindeki $r$ yarıçaplı kesikli yuvar $K$'nin içindedir.
:::

::: example ex:esm-morrey-sharp (Üs en iyisidir)
$p > n$, $\gamma = 1 - \frac np$ ve $\gamma < \beta \le 1$ olsun. $\gamma < b < \beta$ olan bir $b$ seçin. $a = -b$ ile @prop:esb-powers gereğince $|x|^b$ fonksiyonu, $(1 - b) p < (1 - \gamma) p = n$ olduğundan, $W^{1,p}(B_1)$'dedir. Ama $x \to 0$ için $\frac{|x|^b - 0}{|x|^\beta} \to \infty$'dur. Demek ki hiçbir $\beta > \gamma$ üssü olanaklı değildir. $n = 2$ ve $p = 4$ için üs $\gamma = \frac12$'dir.
:::

Ölçekleme de $\gamma$ üssünü verir: $|u(x) - u(y)| \le C |x - y|^\gamma \lVert \nabla u \rVert_{L^p}$ bütün test fonksiyonları için geçerliyse, $u_r$ için @eq:esm-scaling bizi $r^\gamma = r^{1 - n/p}$'ye götürür. $n = 1$ için lemma gerekmez. Orada $u(x) - u(y) = \int_y^x u' \, dt$ için Hölder eşitsizliği, $1$ sabitiyle $\gamma = 1 - \frac1p$ verir.

::: check chk:esm-morrey
@eq:esm-potential-holder içindeki sabit $p \to n$ için $\infty$'a gider. Buna hangi integral neden olur? Bu, ispatın bir rastlantısı mıdır?
:::
