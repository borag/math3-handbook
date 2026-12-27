---
title: Yeniden koalan formülü
source: content/N20-geometric-measure-theory/06-finite-perimeter/04-fper-coarea.md
source_hash: "7c38815c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir fonksiyonun birçok üst düzey kümesi $\{u > t\} = \{ x \in U : u(x) > t \}$ vardır. Lipschitz bir fonksiyon için @thm:arco-coarea, düzey kümelerinin alanlarının integralinin $\int |\nabla u|$ olduğunu söyler. Bir BV fonksiyonu için düzey kümeleri kötü olabilir, ama üst düzey kümelerinin çevrelerinin integrali yine doğru değeri verir.

$\mathbb{R}^2$ üzerinde $u(x) = \max(1 - |x|, 0)$ konisini alalım. Gradyanının uzunluğu birim disk üzerinde $1$'dir, dolayısıyla $|Du|(\mathbb{R}^2) = \pi$ olur. $\{u > t\}$ kümesi $0 \le t < 1$ için yarıçapı $1 - t$ olan bir disktir; $t \ge 1$ için boş küme, $t < 0$ için düzlemdir. Dolayısıyla $\int_{-\infty}^\infty P(\{u > t\}) \, dt = \int_0^1 2\pi (1 - t) \, dt = \pi$ olur. @fig:fper-coarea başka bir fonksiyonu, üst düzey kümelerinden dördüyle birlikte gösteriyor.

::: figure fig:fper-coarea {fig=n20-fper-coarea width=0.95}
Doğru üzerinde bir fonksiyon ve düzlem üzerinde bir fonksiyon. (a) Dört düzeyiyle $u$. Her düzey için $\{u > t\}$ kümesinin çevresi uç noktaların sayısıdır. (b) $p = (1.2, 0)$ olmak üzere $e^{-|x - p|^2} + e^{-|x + p|^2}$ fonksiyonunun dört üst düzey kümesi ve bunların çevreleri.
:::

::: theorem thm:fper-coarea (BV fonksiyonları için koalan formülü)
$u \in L^1_{\mathrm{loc}}(U)$ olsun. $t \mapsto P(\{u > t\}; U)$ fonksiyonu ölçülebilirdir, değerleri $[0, \infty]$ içindedir ve
$$ |Du|(U) = \int_{-\infty}^\infty P(\{u > t\}; U) \, dt . $$ {#eq:fper-coarea}
Her iki taraf da $\infty$ olabilir. $|Du|(U) < \infty$ ise hemen her $\{u > t\}$ kümesinin $U$ içindeki çevresi sonludur ve her $B \subset U$ Borel kümesi için
$$ |Du|(B) = \int_{-\infty}^\infty P(\{u > t\}; B) \, dt . $$ {#eq:fper-coarea-borel}
:::

$\le$ eşitsizliği katmanlı pasta formülünden gelir. Öbürü için sonucu pürüzsüz fonksiyonlarda biliyoruz ve kesin yaklaşımla limite geçiyoruz.

::: proof
$E_t = \{u > t\}$ olsun.

*Adım 1: ölçülebilirlik.* $P(E_t; U)$ tanımındaki supremumu bütün $t$'ler için sayılabilir sayıda alanın verdiğini gösterelim. $K_1 \subset K_2 \subset \dots$ kompakt kümeleri, $U$'nun her kompakt alt kümesi bunlardan birinin içinde kalacak şekilde seçilsin. $C_c^\infty(U; \mathbb{R}^n)$ içinde $|X| \le 1$ koşulunu sağlayan ve desteği $K_i$ içinde olan alanlar, ayrılabilir bir uzayın alt kümesi olarak, $\sup |X| + \sup |\nabla X|$ normuna göre ayrılabilir bir metrik uzay oluşturur. $\mathcal{D}$, bütün $i$'ler için alınan sayılabilir yoğun alt kümelerin birleşimi olsun. Destekleri $K_i$ içinde olmak üzere bu normda $X_k \to X$ ise $\int_{E_t} \operatorname{div} X_k \to \int_{E_t} \operatorname{div} X$ olur. Dolayısıyla $P(E_t; U) = \sup_{X \in \mathcal{D}} \int_{E_t} \operatorname{div} X$. $\{ (x, t) : u(x) > t \}$ ölçülebilir olduğundan, Tonelli teoremi (@thm:fub-tonelli) gereğince her $X$ için bu integral $t$'nin ölçülebilir bir fonksiyonudur.

*Adım 2: $\le$.* $u(x) = \int_0^\infty 1_{E_t}(x) \, dt - \int_{-\infty}^0 (1 - 1_{E_t}(x)) \, dt$ eşitliği vardır. $X \in C_c^\infty(U; \mathbb{R}^n)$ ve $|X| \le 1$ olsun. O zaman $\int_U \operatorname{div} X = 0$ olur ve Fubini teoremi şunu verir:
$$ \int_U u \operatorname{div} X \, dx = \int_{-\infty}^\infty \int_{E_t} \operatorname{div} X \, dx \, dt \le \int_{-\infty}^\infty P(E_t; U) \, dt . $$
Teorem uygulanabilir, çünkü $\int |u| |\operatorname{div} X| < \infty$. $X$ üzerinden supremum alalım. $|Du|(U) = \infty$ ise sağ taraf da $\infty$ olur ve @eq:fper-coarea geçerlidir.

*Adım 3: pürüzsüz fonksiyonlar.* $u \in C^\infty(U)$ olsun. Sard teoremi (@thm:pou-sard) gereğince hemen her $t$ için $u(x) = t$ ve $\nabla u(x) = 0$ olan hiçbir nokta yoktur. Böyle bir $t$ için kapalı fonksiyon teoremi (@thm:bder-implicit-function), $\{u = t\}$ kümesinin her noktasının yakınında $E_t$ açık kümesinin pürüzsüz bir grafiğin bir tarafı olduğunu gösterir. Ayrıca $U \cap \partial E_t = \{u = t\}$ olur. Dolayısıyla @prop:fper-lipschitz gereğince $P(E_t; U) = \mathcal{H}^{n-1}(\{u = t\})$. Bir $K \subset U$ kompakt kümesi için $\chi \in C_c^\infty(U)$ fonksiyonu $K$ üzerinde $1$ olsun ve @thm:arco-coarea sonucunu $K$ üzerinde $\chi u$ fonksiyonuna uygulayalım. $K$ kümesini $U$'ya doğru büyütelim. Şunu elde ederiz:
$$ \int_U |\nabla u| \, dx = \int_{-\infty}^\infty \mathcal{H}^{n-1}(\{u = t\}) \, dt = \int_{-\infty}^\infty P(E_t; U) \, dt . $$

*Adım 4: $\ge$.* $|Du|(U) < \infty$ olsun ve $u_h$, @thm:fper-approximation içindeki gibi olsun. $x$'i sabit tutalım. $u_h(x) > t$ ve $u(x) > t$ koşullarından yalnız birinin sağlandığı $t$ sayıları, uzunluğu $|u_h(x) - u(x)|$ olan bir aralık oluşturur. Dolayısıyla
$$ \int_{-\infty}^\infty \big| \{u_h > t\} \Delta E_t \big| \, dt = \int_U |u_h - u| \, dx \to 0 . $$ {#eq:fper-layer-difference}
Bir alt dizi için, hemen her $t$'de $|\{u_h > t\} \Delta E_t| \to 0$ olur. @prop:fper-semicontinuous ve Fatou lemması (@thm:mct-fatou) gereğince
$$ \int_{-\infty}^\infty P(E_t; U) \, dt \le \liminf_{h \to \infty} \int_{-\infty}^\infty P(\{u_h > t\}; U) \, dt = \lim_{h \to \infty} \int_U |\nabla u_h| \, dx = |Du|(U) . $$

*Adım 5: Borel kümeleri.* $|Du|(U) < \infty$ olsun. O zaman @eq:fper-coarea, $U$'nun her açık alt kümesi için geçerlidir, dolayısıyla @eq:fper-coarea-borel açık kümeler için geçerlidir. Sağ tarafı $t$'ye göre ölçülebilir olan ve formülü sağlayan $B$ Borel kümelerinin sınıfı açık kümeleri içerir. Bu sınıf, $B \subset B'$ olmak üzere $B' \setminus B$ farkları altında ve artan birleşimler altında kapalıdır, çünkü bütün sayılar sonludur. Dolayısıyla bütün Borel kümelerini içerir.
:::

Formül, verilen bir kümenin yakınında pürüzsüz kümeler verir: $1_E$ fonksiyonunu yumuşatır ve iyi bir düzey seçeriz.

::: corollary cor:fper-smooth-sets (Bir kümenin yakınındaki pürüzsüz kümeler)
$E \subset \mathbb{R}^n$, $|E| < \infty$ ve $P(E) < \infty$ olsun. Sınırı $C^\infty$ sınıfından ya da boş olan öyle sınırlı açık $E_h$ kümeleri vardır ki $|E_h \Delta E| \to 0$ ve $P(E_h) \to P(E)$ olur.
:::

::: proof
$\chi_R(x) = \chi(\frac xR)$ olsun; burada $\chi \in C_c^\infty(\mathbb{R}^n)$ fonksiyonu $0 \le \chi \le 1$ koşulunu ve $B(0, 1)$ üzerinde $\chi = 1$ koşulunu sağlar. $u_\varepsilon = 1_E * \rho_\varepsilon$ için @eq:fper-mollified gereğince $\int |\nabla u_\varepsilon| \le P(E)$ olur. Dolayısıyla $w = \chi_R u_\varepsilon$ şunu sağlar:
$$ \int |\nabla w| \, dx \le P(E) + \frac{\sup |\nabla \chi|}{R} |E| . $$
$R = \frac{1}{\varepsilon}$ ve $\varepsilon \to 0$ alarak, değerleri $[0, 1]$ içinde olan, $\int |w_h - 1_E| \to 0$ ve $\limsup_h \int |\nabla w_h| \le P(E)$ koşullarını sağlayan $w_h \in C_c^\infty(\mathbb{R}^n)$ fonksiyonları buluruz. $\delta_h \in (0, \frac12)$ sayıları $0$'a, $\frac{1}{\delta_h} \int |w_h - 1_E| \to 0$ olacak kadar yavaş yakınsasın. @thm:fper-coarea gereğince
$$ \int_{\delta_h}^{1 - \delta_h} P(\{w_h > t\}) \, dt \le \int |\nabla w_h| \, dx . $$
Dolayısıyla $(1 - 2\delta_h) P(\{w_h > t_h\}) \le \int |\nabla w_h|$ koşulunu sağlayan ve $w_h$ fonksiyonunun kritik değeri olmayan bir $t_h \in (\delta_h, 1 - \delta_h)$ seçebiliriz. $E_h = \{w_h > t_h\}$ kümesi sınırlı ve açıktır. Sınırı, yukarıdaki Adım 3'te olduğu gibi, boştur ya da $C^\infty$ sınıfındandır. $E_h \Delta E$ kümesinin her noktasında $|w_h - 1_E| \ge \delta_h$ olur, dolayısıyla $|E_h \Delta E| \le \frac{1}{\delta_h} \int |w_h - 1_E| \to 0$. Buradan $\limsup_h P(E_h) \le P(E)$ çıkar ve @prop:fper-semicontinuous alt sınırı verir.
:::

Bu, bütün kümeler için bir eşitsizlik verir. Eşitsizliğin sabiti en iyi sabit değildir. En iyi sabiti Bölüm 7 bulur.

::: corollary cor:fper-isoperimetric (Hacim ve çevre)
$n \ge 2$, $E \subset \mathbb{R}^n$ ve $|E| < \infty$ olsun. O zaman
$$ |E|^{(n-1)/n} \le \frac{1}{2 \sqrt n} \, P(E) . $$ {#eq:fper-isoperimetric}
:::

::: proof
$P(E) = \infty$ için gösterilecek bir şey yoktur. $P(E) < \infty$ olsun ve $E_h$, @cor:fper-smooth-sets içindeki kümeler olsun. Boş olmayan bir $E_h$ bir Lipschitz bölgesidir, dolayısıyla @prop:esm-isoperimetric ve @prop:fper-lipschitz eşitsizliği $E_h$ için verir. $E_h = \emptyset$ için eşitsizlik $0 \le 0$ olur. Şimdi $h \to \infty$ alalım.
:::

::: check chk:fper-coarea
1. @eq:fper-coarea eşitliğini $u = 1_E$ ve $u = 3 \cdot 1_E$ için kontrol edin.
2. @cor:fper-smooth-sets ispatındaki $t_h$ düzeyi neden $0$ ve $1$'den uzak kalmalıdır?
3. @eq:fper-isoperimetric, $n = 1$ ve $0 < |E| < \infty$ için ne söyler ve bu doğru mudur?
:::
