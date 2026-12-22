---
title: "Genelleştirilmiş çözümler"
source: content/N9-partial-differential-equations/02-transport-characteristics/07-pfo-generalized.md
source_hash: "2b1ba470"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$u(x, t) = g(x - bt)$ formülü her $g$ fonksiyonu için anlamlıdır. Keskin kenarlı bir bulut için $g$, bir kümenin gösterge fonksiyonudur. O zaman $u$'nun kenarda türevleri yoktur ve @eq:pfo-constant orada kontrol edilemez. Ama fiziksel ifade öncekiyle aynıdır: bulut $b$ hız vektörüyle hareket eder.

Bir çıkış yolu, $u$'nun türevini almak yerine denklemi test etmektir. $\psi$, $\mathbb{R}^n \times [0, \infty)$ üzerinde $C^1$ sınıfından ve kompakt destekli olsun; $t = 0$'daki değerleri $0$ olmayabilir. $u$, @eq:pfo-constant denkleminin bir $C^1$ çözümü olsun. Denklemi $\psi$ ile çarpın ve her değişkende kısmi integrasyon yapın. Tek sınır terimi $t = 0$'dan gelir:
$$ \int_0^\infty \int_{\mathbb{R}^n} u \, (\psi_t + b \cdot \nabla \psi) \, dx \, dt + \int_{\mathbb{R}^n} g(x) \psi(x, 0) \, dx = 0 . $$ {#eq:pfo-integrated}
Bütün türevler artık $\psi$'nin üzerindedir. Denklem, $u$ ve $g$ [[locally-integrable-function|yerel integrallenebilir]] olduğunda anlamlıdır. @eq:pfo-integrated böyle her $\psi$ için sağlanıyorsa, $u$'nun taşıma denklemini $g$ başlangıç değeriyle integrallenmiş anlamda çözdüğünü söyleriz.

::: proposition prop:pfo-integrated (Pürüzlü başlangıç değerleri) {lean="none: Mathlib has no weak solutions of the transport equation tested against C1 functions with compact support"}
$b \in \mathbb{R}^n$ olsun ve $g$, $\mathbb{R}^n$ üzerinde yerel integrallenebilir olsun. O zaman $u(x, t) = g(x - bt)$, $\mathbb{R}^n \times [0, \infty)$ üzerindeki kompakt destekli her $C^1$ $\psi$ fonksiyonu için @eq:pfo-integrated denklemini çözer. Tersine, $u$, $\mathbb{R}^n \times [0, \infty)$ üzerinde yerel integrallenebilirse ve bütün bu $\psi$'ler için @eq:pfo-integrated denklemini çözüyorsa, hemen her $(x, t)$ için $u(x, t) = g(x - bt)$ olur.
:::

::: proof
Rüzgârla birlikte hareket edin: $v(y, t) = u(y + bt, t)$ ve $\eta(y, t) = \psi(y + bt, t)$ olsun. O zaman $(y + bt, t)$ noktasında $\eta_t = \psi_t + b \cdot \nabla \psi$ olur. $(y, t) \mapsto (y + bt, t)$ dönüşümü doğrusaldır ve determinantı $1$'dir, dolayısıyla @eq:pfo-integrated şu olur:
$$ \int_0^\infty \int_{\mathbb{R}^n} v(y, t) \, \eta_t(y, t) \, dy \, dt + \int_{\mathbb{R}^n} g(y) \eta(y, 0) \, dy = 0 . $$ {#eq:pfo-moving-frame}
$\psi$ kompakt destekli bütün $C^1$ fonksiyonlarını dolaşırken $\eta$ da bunların hepsini dolaşır. $\eta$ büyük $t$ için $0$ olduğundan $\int_0^\infty \eta_t \, dt = -\eta(y, 0)$ olur. Fubini teoremi (@thm:fub-fubini) gereğince şu elde edilir:
$$ \int_0^\infty \int_{\mathbb{R}^n} g(y) \eta_t(y, t) \, dy \, dt = -\int_{\mathbb{R}^n} g(y) \eta(y, 0) \, dy . $$
Demek ki @eq:pfo-moving-frame, $v(y, t) = g(y)$ için sağlanır. Bu, birinci iddiadır.

Tersine, $u$ @eq:pfo-integrated denklemini çözsün ve $w(y, t) = v(y, t) - g(y)$ olsun. Son iki eşitlik, bütün $\eta$'lar için $\iint w \, \eta_t = 0$ verir. $\chi$, $\mathbb{R}^n \times (0, \infty)$'da kompakt destekli bir $C^1$ fonksiyonu olsun. $\eta(y, t) = -\int_t^\infty \chi(y, s) \, ds$ fonksiyonu $C^1$ sınıfındandır, $\mathbb{R}^n \times [0, \infty)$'da kompakt desteklidir ve $\eta_t = \chi$'dir. Demek ki böyle bütün $\chi$'ler için $\iint w\chi = 0$ olur.

Bundan hemen her yerde $w = 0$ çıkar. $K \subset \mathbb{R}^n \times (0, \infty)$ kompakt olsun ve $K' \subset \mathbb{R}^n \times (0, \infty)$, bir $\delta > 0$ için, $K$'ya uzaklığı en çok $\delta$ olan bütün noktaları içeren kompakt bir küme olsun. $w_0$, $K'$ üzerinde $w$, başka yerde $0$ olsun; bu, integrallenebilir bir fonksiyondur. $\varepsilon < \delta$ olan bir $(\zeta_\varepsilon)$ yumuşatıcısı ve bir $p \in K$ noktası için $w_0 * \zeta_\varepsilon(p)$ evrişimi, $\chi(q) = \zeta_\varepsilon(p - q)$ ile $\iint w\chi$'dir, dolayısıyla $0$'dır. @prop:lsp-mollify gereğince $L^1$'de $w_0 * \zeta_\varepsilon \to w_0$ olur, dolayısıyla $K$ üzerinde hemen her yerde $w = 0$'dır. Sayılabilir sayıda $K$ kümesi $\mathbb{R}^n \times (0, \infty)$'u örter. Buradan hemen her yerde $v(y, t) = g(y)$, yani $u(x, t) = g(x - bt)$ çıkar.
:::

Demek ki integrallenmiş denklemin her $g$ için, ölçüsü $0$ olan bir küme dışında, tek bir çözümü vardır. $C^1$ sınıfından $g$ için bu, @prop:pfo-constant önermesinin çözümüdür. $1 \le p < \infty$ olmak üzere $L^p(\mathbb{R}^n)$'deki $g$ için $\lVert u(\cdot, t) \rVert_p$ normu sabittir ve $t \to 0$ iken $L^p$'de $u(\cdot, t) \to g$ olur, çünkü öteleme $L^p$'de süreklidir (@prop:lsp-translation).

::: example ex:pfo-jump (Bir sıçrama $b$ hızıyla hareket eder)
$n = 1$ olsun ve $x < 0$ için $g = 1$, $x > 0$ için $g = 0$ olsun. @prop:pfo-integrated gereğince çözüm $x < bt$ için $1$, $x > bt$ için $0$'dır. Sıçrama başka bir $s$ hızıyla hareket edebilir miydi? $x < st$ için $u = 1$, $x > st$ için $0$ olsun. Sıçramanın çevresindeki bir $[\alpha, \beta]$ aralığı için içindeki miktar, $\int_\alpha^\beta u \, dx = st - \alpha$, $s$ hızıyla büyür. Sol uçtan geçen akış $b \cdot 1$ getirir ve sağ uçtan hiçbir şey çıkmaz. Demek ki denge $s = b$ gerektirir ve önerme de aynısını söyler.
:::

Başlangıç değerlerindeki sıçramalar aynı büyüklükte sıçramalar olarak kalır, köşeler de köşe olarak kalır. Bölüm 5'in ısı denkleminin aksine, denklem hiçbir şeyi pürüzsüzleştirmez.

$u_t + uu_x = 0$ gibi doğrusal olmayan bir denklem için de, $u_t + (\frac12 u^2)_x = 0$ denge yasasından integrallenmiş bir denklem yazılabilir. Bu, çözümün @thm:pfo-breaking teoreminin $T$ anından sonra bir sıçramayla sürmesine izin verir. Ama o zaman teklik bozulur ve bir çözüm seçmek için bir koşul daha gerekir. Bölüm 10 bu problemi ele alır.

::: check chk:pfo-generalized
1. $\mathbb{R}$ üzerinde $g(x) = |x|$ olsun. $u(x, t) = g(x - bt)$, @eq:pfo-constant denklemini hangi küme üzerinde alışılmış anlamda sağlar?
2. $n = 1$, $b = 0$, $u = 1$ ve $g = 0$ için @eq:pfo-integrated denkleminin sol tarafını hesaplayın. Hangi $\psi$'ler, $u$'nun bu $g$ ile bir çözüm olmadığını gösterir?
3. $g_k \in C^1(\mathbb{R}^n)$ olmak üzere $g_k \to g$ düzgün olsun. Başlangıç değerleri $g_k$ olan çözümlerin $g(x - bt)$'ye düzgün yakınsadığını gösterin.
:::
