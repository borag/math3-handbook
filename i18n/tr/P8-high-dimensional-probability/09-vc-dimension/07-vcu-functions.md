---
title: Fonksiyon sınıfları
source: content/P8-high-dimensional-probability/09-vc-dimension/07-vcu-functions.md
source_hash: "94ff0a31"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İkiden fazla değer alan fonksiyonlardan oluşan bir sınıfın büyüme fonksiyonu yoktur. Ama @thm:vcu-symmetrization onun için de geçerlidir ve $R_N(\mathcal{F})$'yi doğrudan sınırlayabiliriz.

::: proposition prop:vcu-linear-functions (Doğrusal fonksiyonlar) {lean="none: Mathlib has no Rademacher complexity"}
$B, R > 0$ olsun, $P$, $\mathbb{R}^n$ üzerinde hemen hemen kesin olarak $\lvert X_1 \rvert \le R$ koşulunu sağlayan bir dağılım olsun ve $\mathcal{F}$, $\lvert w \rvert \le B$ olmak üzere $x \mapsto \langle w, x \rangle$ fonksiyonlarından oluşsun. O hâlde şu geçerlidir:
$$ R_N(\mathcal{F}) \le \frac{BR}{\sqrt N} . $$ {#eq:vcu-linear-functions}
:::

::: proof
$v = \sum_i \varepsilon_i X_i$ diyelim. $\langle w, v \rangle$'nin $\lvert w \rvert \le B$ üzerindeki supremumu $B \lvert v \rvert$'dir ve $v \ne 0$ ise $w = Bv/\lvert v \rvert$ bu değere ulaşır. Örneklemi sabit tutarsak işaretler bağımsızdır ve beklenen değerleri $0$'dır, bu yüzden $\mathbb{E} \lvert v \rvert^2 = \sum_i \lvert X_i \rvert^2 \le NR^2$ olur. Cauchy-Schwarz eşitsizliği gereğince $\mathbb{E} \lvert v \rvert \le R \sqrt N$ olur. Dolayısıyla $R_N(\mathcal{F}) = \frac BN \mathbb{E} \lvert v \rvert \le BR/\sqrt N$ elde ederiz.
:::

$n$ boyutu sınırda yer almaz. $\{\langle w, x \rangle > 0\}$ yarı uzaylarının VC boyutu $n$'dir ve $n \ge N$ için @thm:vcu-uniform onlar hakkında hiçbir şey söylemez.

Bir karar, $\langle w, x \rangle$'in bir fonksiyonunu, örneğin bir maliyeti kullanır. Bir Lipschitz fonksiyonu için işaretli toplamlar, fonksiyonun sabitinden daha büyük bir çarpanla büyümez. Aşağıdaki $t$ vektörleri, fonksiyonların örneklem noktalarındaki değerleridir.

::: theorem thm:vcu-contraction (Büzülme ilkesi) {lean="none: not in Mathlib"}
$T \subset \mathbb{R}^N$ sınırlı ve boş olmayan bir küme olsun ve $\varphi_1, \ldots, \varphi_N \colon \mathbb{R} \to \mathbb{R}$ fonksiyonları, ortak bir $\ell > 0$ ile, bütün $u, v$ için $\lvert \varphi_i(u) - \varphi_i(v) \rvert \le \ell \lvert u - v \rvert$ koşulunu sağlasın.

1. Her zaman şu geçerlidir:
$$ \mathbb{E} \sup_{t \in T} \sum_{i=1}^N \varepsilon_i \varphi_i(t_i) \le \ell \; \mathbb{E} \sup_{t \in T} \sum_{i=1}^N \varepsilon_i t_i . $$ {#eq:vcu-contraction}
2. Bütün $i$ için $\varphi_i(0) = 0$ ise şu geçerlidir:
$$ \mathbb{E} \sup_{t \in T} \Big\lvert \sum_{i=1}^N \varepsilon_i \varphi_i(t_i) \Big\rvert \le 2 \ell \; \mathbb{E} \sup_{t \in T} \Big\lvert \sum_{i=1}^N \varepsilon_i t_i \Big\rvert . $$ {#eq:vcu-contraction-two}
:::

Buna **Rademacher ortalamaları için büzülme ilkesi** (contraction principle for Rademacher averages) denir. İspat her seferinde bir koordinatı değiştirir (@fig:vcu-contraction). Bir işaret üzerinden alınan ortalama, iki $s, t \in T$ noktası üzerinden bir supremumdur ve Lipschitz koşulu orada uygulanır.

::: figure fig:vcu-contraction {fig=p8-vcu-contraction width=0.9 panels=2}
(a) Düzlemin dokuz noktasından oluşan bir $T$ kümesi. (b) $\varphi(u) = \lvert u \rvert$ için $(\varphi(t_1), \varphi(t_2))$ noktalarından oluşan $\varphi(T)$ kümesi. Kesikli doğrular, $\pm t_1 \pm t_2$'nin her bir küme üzerindeki en büyük değerlerini gösterir. Bunların dört işaret seçimi üzerinden ortalamaları $1.725$ ve $0.85$'tir.
:::

::: proof
$\ell$'ye bölelim, böylece $\ell = 1$ alabiliriz.

*Madde 1.* $\varepsilon_1$ dışındaki bütün işaretleri sabit tutalım ve $a(t)$ öbür terimlerin toplamı olsun; bu, $T$ üzerinde sınırlı bir fonksiyondur. O zaman $\varepsilon_1$ üzerinden ortalama şudur:
$$ \mathbb{E} \sup_{t \in T} \big( a(t) + \varepsilon_1 \varphi_1(t_1) \big) = \frac12 \sup_{s, t \in T} \big( a(s) + a(t) + \varphi_1(s_1) - \varphi_1(t_1) \big) \le \frac12 \sup_{s, t \in T} \big( a(s) + a(t) + \lvert s_1 - t_1 \rvert \big) . $$
$s$ ile $t$'nin yerlerini değiştirirsek son ifade değişmez. Bu yüzden mutlak değeri kaldırabiliriz ve ifade $\mathbb{E} \sup_{t \in T} ( a(t) + \varepsilon_1 t_1 )$'e eşittir. Öbür işaretler üzerinden ortalama alalım. Bu, $\varphi_1(t_1)$'in yerine $t_1$'i koyar. Aynı yolla $2, \ldots, N$ koordinatlarını birbiri ardına değiştirelim.

*Madde 2.* $T_0 = T \cup \{0\}$ olsun. $\varphi_i(0) = 0$ olduğundan $\sum_i \varepsilon_i \varphi_i(t_i)$'nin $T_0$ üzerindeki supremumu negatif değildir ve aynısı $\sum_i (-\varepsilon_i) \varphi_i(t_i)$ için de geçerlidir. Bu yüzden mutlak değerin $T$ üzerindeki supremumu en çok bu ikisinin toplamıdır. İkisinin beklenen değeri aynıdır. $T_0$ için madde 1 gereğince @eq:vcu-contraction-two eşitsizliğinin sol tarafı en çok $2 \, \mathbb{E} \sup_{t \in T_0} \sum_i \varepsilon_i t_i$'dir ve bu da en çok sağ taraf kadardır.
:::

Madde 2'de $0$'daki koşul gereklidir. $T = \{0\}$ ve $\varphi_i = 1$ için sağ taraf $0$'dır, sol taraf ise değildir. Bir $\mathcal{F}$ sınıfı ve $\ell$-Lipschitz bir $\varphi$ fonksiyonu için, her örnekleme uygulanan madde 1 şunu verir: $R_N(\varphi \circ \mathcal{F}) \le \ell R_N(\mathcal{F})$.

::: example ex:vcu-margin (Marjlı bir karar)
Veriler, $\lvert X_i \rvert \le 1$ ve $Y_i = \pm 1$ olan $(X_i, Y_i)$ ikilileridir. $\lvert w \rvert \le 1$ olan bir $w$ vektörünün kuralı, $\langle w, x \rangle > 0$ ise $+1$, aksi hâlde $-1$ der. Kural $(x, y)$'de yanlışsa $y \langle w, x \rangle \le 0$ olur. Bir $\gamma > 0$ marjı için, $u \le 0$ ise $\varphi(u) = 1$, $0 \le u \le \gamma$ ise $\varphi(u) = 1 - u/\gamma$ ve $u \ge \gamma$ ise $\varphi(u) = 0$ olsun. Bu fonksiyon $\frac1\gamma$-Lipschitz'dir ve $\mathbf{1}_{u \le 0} \le \varphi(u) \le \mathbf{1}_{u < \gamma}$ sağlanır (@fig:vcu-margin).

Verileri sabit tutarsak $\varepsilon_i Y_i$ değişkenleri bağımsız rastgele işaretlerdir, bu yüzden $(x, y) \mapsto y \langle w, x \rangle$ fonksiyonlarının Rademacher karmaşıklığı @prop:vcu-linear-functions içindekiyle aynıdır. @eq:vcu-contraction ve @thm:vcu-symmetrization ile şunu elde ederiz:
$$ \mathbb{E} \sup_{\lvert w \rvert \le 1} \Big( \mathbb{P}\big( Y \langle w, X \rangle \le 0 \big) - \frac1N \#\big\{ i : Y_i \langle w, X_i \rangle < \gamma \big\} \Big) \le \frac{2}{\gamma \sqrt N} , $$ {#eq:vcu-margin}
burada $(X, Y)$ yeni bir ikilidir ve $\mathbb{P}$, $w$ sabit tutulduğunda onun dağılımıdır. (Supremum ölçülebilirdir, çünkü verilere göre üstten yarı süreklidir.) $\gamma = 0.1$ ve $N = 40\,000$ için sağ taraf, her boyutta $0.1$'dir. Bu durumda, örneklemin $Y_i \langle w, X_i \rangle < 0.1$ olan az sayıda noktasına sahip bir kural, ortalamada, az sayıda yeni nokta için yanlıştır.
:::

::: figure fig:vcu-margin {fig=p8-vcu-margin width=0.9 panels=2}
(a) Birim diskte $Y_i = 1$ (dolu noktalar) ve $Y_i = -1$ (içi boş noktalar) olan noktalar, $\langle w, x \rangle = 0$ doğrusu (kalın) ve $\gamma = 0.2$ için $\langle w, x \rangle = \pm \gamma$ doğruları (kesikli). (b) $u \le 0$ ve $u < \gamma$'nın göstergeleri (ince) arasındaki $\varphi$ fonksiyonu (kalın). (b) kısmı ölçekli değildir.
:::

::: check chk:vcu-functions
1. $N = 1$, $T = \{-1, 1\}$ ve $\varphi(u) = \lvert u \rvert$ ile @eq:vcu-contraction eşitsizliğinin iki tarafının farklı olabileceğini gösterin.
2. $\mathcal{F}$, $\lvert w \rvert \le B$ ve $\lvert b \rvert \le b_0$ olmak üzere $\langle w, x \rangle + b$ fonksiyonlarından oluşsun. $R_N(\mathcal{F})$'yi sınırlayın.
3. @eq:vcu-margin eşitsizliğinde $\gamma \to 0$ için ne olur?
:::
