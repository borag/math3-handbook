---
title: Gauss uzayında Poincaré eşitsizliği
source: content/P8-high-dimensional-probability/05-entropy-method/02-lsi-poincare.md
source_hash: "e6332f65"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Rastgele bir işaret için bir fonksiyonun iki değeri vardır ve varyansı, bu değerlerin farkının karesinin dörtte biridir. Bu kısımda ve @sec:lsi-gross kısmında $\varepsilon^{(i)}$, $\varepsilon$ vektörünün $\varepsilon_i$ işareti *çevrilmiş* hâli olsun. O zaman @thm:lsi-efron-stein, her $f : \{-1, 1\}^n \to \mathbb{R}$ için şunu söyler:
$$ \operatorname{Var} f(\varepsilon) \le \frac14 \sum_{i=1}^n \mathbb{E} \big( f(\varepsilon) - f(\varepsilon^{(i)}) \big)^2 . $$ {#eq:lsi-cube-poincare}
Sabit $\frac14$'tür, $\frac12$ değildir, çünkü $\varepsilon_i$'nin bağımsız bir kopyası $\varepsilon_i$'ye $\frac12$ olasılıkla eşittir.

Çok sayıda işaretin normalleştirilmiş toplamı neredeyse bir Gauss değişkenidir. İşaretlerden birinin çevrilmesi onu küçük bir adım kadar oynatır, bu yüzden @eq:lsi-cube-poincare içindeki farklar türevlere dönüşür.

::: theorem thm:lsi-poincare (Gauss Poincaré eşitsizliği) {lean="none: not in Mathlib"}
1. $f : \mathbb{R}^n \to \mathbb{R}$ sürekli türevlenebilir olsun ve $f(g)$ ile $\lvert \nabla f(g) \rvert$ karesi integrallenebilir olsun. O zaman
$$ \operatorname{Var} f(g) \le \mathbb{E} \lvert \nabla f(g) \rvert^2 . $$ {#eq:lsi-poincare}
2. $f$ $L$-Lipschitz ise $\operatorname{Var} f(g) \le L^2$ olur.
:::

Bu eşitsizliğe **Gauss Poincaré eşitsizliği** (Gaussian Poincaré inequality) denir. Merkezî limit teoremi yalnızca sınırlı sürekli fonksiyonların ortalamalarının limitlerini verir. Bu yüzden bir yuvarın dışında $0$ olan fonksiyonlarla başlarız ve bu koşulu sonda kaldırırız.

::: proof
*Adım 1: $f$'nin her mertebeden sürekli türevleri vardır ve $f$ bir yuvarın dışında $0$'dır.* $\varepsilon_{kj}$, $k \le n$ ve $j \le m$ olmak üzere, bağımsız rastgele işaretler olsun. Koordinatları $m^{-1/2} \sum_j \varepsilon_{kj}$ olan $S_m$ vektörü dağılımda $g$'ye yakınsar (@thm:lind-multivariate). O zaman $f(S_m)$, $nm$ işaretin bir fonksiyonudur. $\varepsilon_{kj}$'nin çevrilmesi $S_m$'yi $k$ ekseni boyunca $2/\sqrt m$ kadar oynatır. Taylor formülüne göre bu, $f(S_m)$'yi $\pm \frac{2}{\sqrt m} \partial_k f(S_m) + r$ kadar değiştirir; burada $\lvert r \rvert \le C/m$'dir ve $C$ yalnızca $f$'ye bağlıdır. Bu değişimin karesi $\frac4m \partial_k f(S_m)^2$'den en çok $C' m^{-3/2}$ kadar farklıdır. Her $k$ için $m$ işaret vardır, bu yüzden @eq:lsi-cube-poincare şunu verir:
$$ \operatorname{Var} f(S_m) \le \mathbb{E} \lvert \nabla f(S_m) \rvert^2 + \frac{n C'}{4 \sqrt m} . $$ {#eq:lsi-clt-step}
$f$, $f^2$ ve $\lvert \nabla f \rvert^2$ fonksiyonları sınırlı ve süreklidir. $m \to \infty$ alınca @eq:lsi-poincare elde edilir.

*Adım 2: $f$, madde 1'deki gibidir.* $\chi : \mathbb{R}^n \to [0, 1]$ fonksiyonunun her mertebeden türevleri olsun; $\lvert x \rvert \le 1$ için $\chi = 1$ ve $\lvert x \rvert \ge 2$ için $\chi = 0$ olsun. $R \ge 1$ için $f_R(x) = \chi(x/R) f(x)$ diyelim. O zaman $\lvert f_R \rvert \le \lvert f \rvert$ olur ve yalnızca $\chi$'ye bağlı bir $C$ sayısı için $\lvert \nabla f_R \rvert \le \lvert \nabla f \rvert + C \lvert f \rvert$ olur. $R \to \infty$ iken $f_R$ ve $\nabla f_R$, her noktada sırasıyla $f$ ve $\nabla f$'ye yakınsar. Baskın yakınsaklık gereğince @eq:lsi-poincare eşitsizliğini $f_R$ için ispatlamak yeterlidir. Bu fonksiyon sürekli türevlenebilirdir ve bir yuvarın dışında $0$'dır. $\rho \ge 0$ fonksiyonunun her mertebeden türevleri olsun, integrali $1$ olsun ve bir yuvarın dışında $\rho = 0$ olsun. $\int f_R(x - \delta y) \rho(y) \, dy$ ortalamaları Adım 1'de kullanılabilir. $\delta \to 0$ iken bunlar ve gradyanları $f_R$ ve $\nabla f_R$'ye düzgün yakınsar.

*Adım 3: $f$ $L$-Lipschitz'dir.* @lem:cms-smoothing içindeki $f_\delta$ fonksiyonları $\lvert \nabla f_\delta \rvert \le L$ ve $\lvert f_\delta - f \rvert \le \delta L \sqrt n$ koşullarını sağlar. Adım 2'ye göre $\operatorname{Var} f_\delta(g) \le L^2$ olur. $\delta \to 0$ alalım.
:::

Doğrusal bir $f(x) = \langle a, x \rangle$ fonksiyonu için @eq:lsi-poincare eşitsizliğinin her iki tarafı $\lvert a \rvert^2$'dir, bu yüzden daha küçük bir sabit mümkün değildir. Boyut işin içine girmez.

::: example ex:lsi-maximum (n Gauss değişkeninin en büyüğü)
$\max_i x_i$ fonksiyonu $1$-Lipschitz'dir (@ex:cms-maximum), bu yüzden her $n$ için $\operatorname{Var} \max_i g_i \le 1$ olur. $n = 1$ için bu bir eşitliktir. $n = 2$ için varyans $1 - \frac1\pi = 0.68$'dir. $n = 10$, $10^3$ ve $10^6$ için $0.344$, $0.123$ ve $0.062$'dir (@fig:lsi-maximum). Bu üç sayının $\log n$ ile çarpımları $0.79$, $0.85$ ve $0.85$'tir.

Eşitsizlik gradyanın uzunluğunun $1$ olduğunu görür, ama yönünün $g$ ile değiştiğini görmez: her koordinat yalnızca $\frac1n$ olasılıkla en büyüktür. @exr:lsi-superconcentration bunu kullanır ve bir $C / \log n$ sınırını ispatlar.
:::

::: check chk:lsi-poincare
1. Doğru üzerinde $f(x) = x^2$ için $\operatorname{Var} f(g)$ ve $\mathbb{E} f'(g)^2$ değerlerini bulun.
2. @thm:lsi-poincare içindeki madde 2, $\mathbb{R}^n$'deki standart bir Gauss vektörü için $\operatorname{Var} \lvert g \rvert$ hakkında ne söyler?
:::
