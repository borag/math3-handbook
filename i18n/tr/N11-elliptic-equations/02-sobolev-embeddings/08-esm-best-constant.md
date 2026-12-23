---
title: "En iyi sabit"
source: content/N11-elliptic-equations/02-sobolev-embeddings/08-esm-best-constant.md
source_hash: "4932da1f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## En iyi fonksiyonlar kabarcıklardır

@thm:esm-sobolev teoreminin $K_{n,p}$ sabiti ispattan geldi. En iyi sabit bir ispata bağlı değildir. $n \ge 3$ ve $p = 2$ için şudur:
$$ S_n = \sup_{u} \frac{\lVert u \rVert_{L^{2^*}(\mathbb{R}^n)}}{\lVert \nabla u \rVert_{L^2(\mathbb{R}^n)}} = \frac{1}{\sqrt{\pi n (n - 2)}} \Big( \frac{\Gamma(n)}{\Gamma(n/2)} \Big)^{1/n} , $$ {#eq:esm-best-constant}
burada $u$, $0$ olmayan bütün test fonksiyonları üzerinde dolaşır. Değeri Aubin ve Talenti buldu [@aubin1976; @talenti1976]. Onu ispatsız ifade ediyoruz. Hiçbir test fonksiyonu ona erişmez. $S_n$'li eşitsizlik, $\nabla u \in L^2(\mathbb{R}^n)$ olan bütün $u \in L^{2^*}(\mathbb{R}^n)$ için geçerlidir. Bunların arasında, $u = 0$ dışında, eşitlik ancak ve ancak şu fonksiyonlar için sağlanır:
$$ u(x) = a \, \big( 1 + b^2 |x - x_0|^2 \big)^{-(n-2)/2} , \qquad a \ne 0 , \ b > 0 , \ x_0 \in \mathbb{R}^n . $$ {#eq:esm-extremals}
Bunlar *ekstremal fonksiyonlardır*. Sabit çarpanlar farkıyla, tek bir kabarcığın ötelemeleri ve ölçeklenmiş kopyalarıdır. Oran ölçekleme altında değişmez. Demek ki tek bir ekstremal fonksiyon, bir noktada yoğunlaşan bütün bir aile verir ve $L^{2^*}$'a gömmenin neden kompakt olmadığını bir kez daha görürüz.

::: example ex:esm-extremal (Uzaydaki değer)
$n = 3$ ve $r = |x|$ ile $u = (1 + r^2)^{-1/2}$ olsun. O zaman $|\nabla u|^2 = r^2 (1 + r^2)^{-3}$'tür ve $r = \tan t$ ile şunlar geçerlidir:
$$ \int |\nabla u|^2 \, dx = 4\pi \int_0^\infty \frac{r^4 \, dr}{(1 + r^2)^3} = \frac{3\pi^2}{4} , \qquad \int u^6 \, dx = 4\pi \int_0^\infty \frac{r^2 \, dr}{(1 + r^2)^3} = \frac{\pi^2}{4} . $$
Demek ki oran şudur:
$$ \Big( \frac{\pi^2}{4} \Big)^{1/6} \Big( \frac{3\pi^2}{4} \Big)^{-1/2} = \frac{2^{2/3}}{\sqrt 3 \, \pi^{2/3}} = 0.42726 . $$
Bu, $n = 3$ için @eq:esm-best-constant değeridir. $n = 4$ ve $n = 5$ için formül $0.31219$ ve $0.25983$ verir.

$u$ fonksiyonu $L^2(\mathbb{R}^3)$'te değildir, dolayısıyla $H^1(\mathbb{R}^3)$'te değildir. Ama orada olan fonksiyonların bir limitidir. $\chi$, $B_1$ üzerinde $\chi = 1$ ve $B_2$'nin dışında $\chi = 0$ olan bir kesme fonksiyonu olsun. $u(x) \chi(x/R)$'nin gradyanı ile $u$'nunki arasındaki farkın $L^2$'deki normu en çok, $\nabla u$'nun $|x| > R$ üzerindeki normu artı $\frac CR \big( \int_{R < |x| < 2R} u^2 \, dx \big)^{1/2} \le C R^{-1/2}$'dir. Demek ki $u \, \chi(\cdot/R)$'lerin oranları $0.42726$'ya yakınsar.
:::

@fig:esm-extremal ekstremal fonksiyonu benzer biçimdeki başka fonksiyonlarla karşılaştırıyor.

::: figure fig:esm-extremal {fig=n11-esm-extremal width=0.95}
(a) $a = 0.3$, $0.5$ ve $1.5$ için $\mathbb{R}^3$'te $u_a(x) = (1 + |x|^2)^{-a}$ fonksiyonları, $r = |x|$'in fonksiyonları olarak. (b) $a$'nın bir fonksiyonu olarak $\lVert u_a \rVert_{L^6} / \lVert \nabla u_a \rVert_{L^2}$ oranı. $a \le \frac14$ için iki norm da sonsuzdur. $0.42726$ maksimumu $a = \frac12$'dedir ve kesikli çizgi en iyi sabiti gösterir.
:::

Ekstremal fonksiyonlar hiçbir yerde $0$ değildir. Demek ki sınırlı bir $U$ üzerinde, $H_0^1(U)$'daki $\lVert u \rVert_{L^{2^*}} \le S_n \lVert \nabla u \rVert_{L^2}$ eşitsizliğinin en iyi sabiti aynıdır, çünkü bir test fonksiyonunu $U$'ya sığana dek ölçekleyebiliriz. Ama $H_0^1(U)$'daki hiçbir $u \ne 0$ fonksiyonu eşitliği vermez: $0$ ile genişletildiğinde @eq:esm-extremals fonksiyonlarından biri olurdu ve bunlar hiçbir yerde $0$ değildir.

## Üs bir olunca: hacim ve yüzey

$p = 1$ için eşitsizlik kümelerle ilgilidir. $u$ olarak, bir $E$ kümesi üzerinde $1$, dışında $0$ olan fonksiyonu alın. Fonksiyon sıçrar ve gradyanı $\partial E$ üzerinde oturur. Demek ki $\lVert \nabla u \rVert_{L^1}$, $\partial E$'nin alanı olmalıdır.

::: proposition prop:esm-isoperimetric (Bir izoperimetrik eşitsizlik)
$n \ge 2$ olsun ve $E \subset \mathbb{R}^n$ bir Lipschitz bölgesi, örneğin sınırı $C^1$ sınıfından olan sınırlı bir açık küme olsun. $S(\partial E)$ sınırın alanı olsun. O zaman şu geçerlidir:
$$ |E|^{(n-1)/n} \le \frac{1}{2 \sqrt n} \, S(\partial E) . $$ {#eq:esm-isoperimetric}
:::

::: proof
$u_\varepsilon(x) = \int_E \rho_\varepsilon(x - y) \, dy$ olsun; bu, $\mathbb{R}^n$ üzerinde bir test fonksiyonudur. Türevi $\rho_\varepsilon(x - y)$'ye düşer ve $x$'e göre türev, $y$'ye göre türevin eksi işaretlisidir. Demek ki diverjans teoremi (@thm:esb-divergence) şunu verir:
$$ \nabla u_\varepsilon(x) = -\int_E \nabla_y \, \rho_\varepsilon(x - y) \, dy = -\int_{\partial E} \rho_\varepsilon(x - y) \, \nu(y) \, dS(y) . $$
$\int \rho_\varepsilon = 1$ olduğundan Tonelli teoremi $\lVert \nabla u_\varepsilon \rVert_{L^1} \le \int_{\partial E} \int_{\mathbb{R}^n} \rho_\varepsilon(x - y) \, dx \, dS(y) = S(\partial E)$ verir. $p = 1$ ile @thm:esm-sobolev gereğince $\lVert u_\varepsilon \rVert_{L^{n/(n-1)}} \le \frac{1}{2\sqrt n} S(\partial E)$'dir. $\varepsilon \to 0$ için sol taraf $|E|^{(n-1)/n}$'ye yakınsar (@prop:lsp-mollify).
:::

En iyi sabit yuvara aittir. Orada $|E| = \omega_n r^n$ ve $S(\partial E) = n \omega_n r^{n-1}$'dir, dolayısıyla iki tarafın oranı şudur:
$$ \frac{|E|^{(n-1)/n}}{S(\partial E)} = \frac{1}{n \, \omega_n^{1/n}} . $$ {#eq:esm-ball-quotient}
Düzlemde bu $\frac{1}{2\sqrt\pi} = 0.282$'dir; @eq:esm-isoperimetric içinde ise $\frac{1}{2\sqrt2} = 0.354$ vardır. Düzlem eğrileri için @thm:fwrk-isoperimetric, en iyi sabiti Fourier serileriyle ispatlar. Bütün boyutlarda @eq:esm-ball-quotient içindeki sayı, kümeler için ve ayrıca $p = 1$ ile @thm:esm-sobolev teoreminin eşitsizliğinde fonksiyonlar için en iyi sabittir. Fonksiyonlar için, $W^{1,1}(\mathbb{R}^n)$'deki hiçbir $u \ne 0$ eşitliği vermez: en iyi fonksiyon bir yuvar üzerinde $1$, dışında $0$ olurdu ve bu sıçrama $W^{1,1}$'de değildir.

::: check chk:esm-best-constant
@eq:esm-best-constant ile $S_4$'ü hesaplayın. $n = 4$ için, $x_0 = 0$ ve $u(0) = 1$ olan @eq:esm-extremals fonksiyonlarından hangisinin $|x| = 1$'deki değeri $\frac12$'dir?
:::
