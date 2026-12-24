---
title: Ent fonksiyoneli
source: content/P8-high-dimensional-probability/05-entropy-method/03-lsi-entropy.md
source_hash: "afa79f68"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Varyans, $Y^2$'nin beklenen değerinden beklenen değerin karesi çıkarılarak elde edilir. $\mathbb{E} e^{\lambda Z}$'yi denetleyen nicelik de aynı biçimdedir; $y^2$'nin yerinde dışbükey $y \log y$ fonksiyonu vardır.

::: definition def:lsi-entropy (Bir rastgele değişkenin entropisi)
$Y \ge 0$ integrallenebilir bir rastgele değişken olsun. Bu değişkenin **entropi fonksiyoneli** (entropy functional) şudur:
$$ \operatorname{Ent}(Y) = \mathbb{E}[Y \log Y] - \mathbb{E}Y \, \log \mathbb{E}Y . $$ {#eq:lsi-entropy}
:::

$y \log y \ge -\frac1e$ olduğundan ilk beklenen değer vardır ve $+\infty$ olabilir. $\log x \le x - 1$ eşitsizliğinden, $y \ge 0$ ve $m > 0$ için $y \log \frac ym \ge y - m$ elde ederiz. $\mathbb{E}Y = 0$ ise $1$ olasılıkla $Y = 0$ olur ve $\operatorname{Ent}(Y) = 0$'dır. $m = \mathbb{E}Y > 0$ için bu eşitsizliğin beklenen değeri $\operatorname{Ent}(Y) \ge 0$ verir. Eşitlik yalnızca $Y$ $1$ olasılıkla sabitse geçerlidir. Entropi, beklenen değer gibi ölçeklenir: $c \ge 0$ için $\operatorname{Ent}(cY) = c \operatorname{Ent}(Y)$. @fig:lsi-entropy bunu iki değerli bir değişken için gösteriyor.

::: figure fig:lsi-entropy {fig=p8-lsi-entropy width=0.72 panels=1}
$y \log y$ eğrisi ve eğrinin $y = 0.2$ ile $y = 2$'deki noktaları arasındaki kiriş. $Y$ bu iki değerin her birini $\frac12$ olasılıkla alıyorsa $\operatorname{Ent}(Y)$, beklenen değer olan $1.1$'deki düşey aralıktır (kalın doğru parçası). Değeri $0.427$'dir.
:::

$Z$'nin varyansı, $\mathbb{E}T = 0$ olan $T$ değişkenleri üzerinden $2\mathbb{E}[ZT] - \mathbb{E}T^2$'nin supremumudur. Entropinin de bir dual formülü vardır ve bu formül $Y$'ye göre doğrusaldır.

::: theorem thm:lsi-entropy-dual (Entropi için dual formül) {lean="none: not in Mathlib in this form"}
$Y \ge 0$ integrallenebilir olsun. O zaman
$$ \operatorname{Ent}(Y) = \sup \big\{ \mathbb{E}[YT] : T \text{ sınırlı bir rastgele değişken ve } \mathbb{E}e^T = 1 \big\} , $$ {#eq:lsi-entropy-dual}
ve $Y$'nin fonksiyonu olan $T$'leri almak yeterlidir.
:::

::: proof
$\mathbb{E}Y = 0$ ise her iki taraf da $0$'dır. $m = \mathbb{E}Y > 0$ olsun. $y > 0$ ve $s \in \mathbb{R}$ için $x = m e^s / y$ değerini $\log x \le x - 1$ eşitsizliğinde yerine koyalım ve $y$ ile çarpalım. Bu şunu verir:
$$ ys \le y \log \frac ym - y + m e^s , $$
ve bu eşitsizlik $y = 0$ için de geçerlidir. $y = Y$, $s = T$ koyalım ve beklenen değer alalım. O zaman $\mathbb{E}[YT] \le \operatorname{Ent}(Y) - m + m\,\mathbb{E}e^T = \operatorname{Ent}(Y)$ olur.

$T = \log \frac Ym$ için eşitlik olurdu, ama bu değişken sınırlı değildir. Bu yüzden $T_k$, $\log \frac Ym$'nin, $k$'den büyük olduğu yerde $k$ ile, $-k$'den küçük olduğu yerde $-k$ ile değiştirilmiş hâli olsun. O zaman $e^{T_k} \le \frac Ym + 1$ olur ve baskın yakınsaklık gereğince $\mathbb{E} e^{T_k} \to \mathbb{E} \frac Ym = 1$. $Y T_k$'nin $\{Y < m\}$ üzerindeki parçası $[-\frac me, 0]$ aralığında değerler alır ve $Y \log \frac Ym$'ye yakınsar. $\{ Y \ge m \}$ üzerindeki parça artarak $Y \log \frac Ym$'ye yakınsar. Böylece $\mathbb{E}[YT_k] \to \operatorname{Ent}(Y)$ olur; bu değer $\infty$ olduğunda da böyledir. $T_k - \log \mathbb{E}e^{T_k}$ değişkenleri @eq:lsi-entropy-dual formülünde kullanılabilir ve $Y$ ile çarpımlarının beklenen değerleri aynı limite sahiptir.
:::

Diğer koordinatlar sabit tutulup yalnızca $X_i$ üzerinden alınan entropiyi $\operatorname{Ent}^{(i)}(Y)$ ile gösterelim.

::: theorem thm:lsi-tensorization (Bağımsız değişkenlerin bir fonksiyonunun entropisi) {lean="none: not in Mathlib"}
$Y = f(X) \ge 0$ integrallenebilir olsun. O zaman
$$ \operatorname{Ent}(Y) \le \sum_{i=1}^n \mathbb{E} \operatorname{Ent}^{(i)}(Y) . $$ {#eq:lsi-tensorization}
:::

::: proof
$T$, $X$'in $\mathbb{E}e^T = 1$ koşulunu sağlayan sınırlı bir fonksiyonu olsun. $X_{k+1}, \ldots, X_n$ üzerinden alınan $\mathbb{E}_k$ beklenen değerleriyle şunu tanımlayalım:
$$ T_k = \log \frac{\mathbb{E}_k e^T}{\mathbb{E}_{k-1} e^T} \qquad (k = 1, \ldots, n) . $$
Bu değişkenler sınırlıdır ve $T_1 + \cdots + T_n = \log e^T - \log \mathbb{E}e^T = T$ olur. Fubini teoremi gereğince $\mathbb{E}^{(k)} \mathbb{E}_k e^T = \mathbb{E}_{k-1} e^T$. Payda $X_k$'yi içermez, bu yüzden $\mathbb{E}^{(k)} e^{T_k} = 1$ olur. Şimdi diğer koordinatları sabit tutarak @thm:lsi-entropy-dual ile verilen formülü $X_k$ değişkeni için kullanalım. Bu, $\mathbb{E}^{(k)}[Y T_k] \le \operatorname{Ent}^{(k)}(Y)$ verir. Dolayısıyla
$$ \mathbb{E}[YT] = \sum_{k=1}^n \mathbb{E} \, \mathbb{E}^{(k)} [Y T_k] \le \sum_{k=1}^n \mathbb{E} \operatorname{Ent}^{(k)}(Y) . $$
$T$ üzerinden supremum $\operatorname{Ent}(Y)$'dir.
:::

Demek ki her $S_i$ çarpanı üzerinde entropi için bir eşitsizlik, çarpım üzerinde bir eşitsizlik verir ve boyut yalnızca terim sayısı olarak işe karışır. Ayrık değişkenler için @eq:lsi-tensorization, bilgi teorisinin $H(X) \le \sum H(X_i)$ eşitsizliğini içerir (@exr:lsi-subadditivity).

::: check chk:lsi-entropy
1. Standart normal bir $g_1$ değişkeni için $\operatorname{Ent}(e^{\lambda g_1})$ değerini hesaplayın.
2. $0 < a \le b$ olmak üzere $a \le Y \le b$ ise @eq:lsi-entropy-dual içindeki supremuma hangi $T$ için ulaşılır?
:::
