---
title: "Bütün uzayda teklik"
source: content/N9-partial-differential-equations/05-heat-equation/06-pht-growth.md
source_hash: "a1f7490f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Büyüme sınırıyla bir maksimum ilkesi

$\mathbb{R}^n$ üzerinde yegâne sınır başlangıçtır: $t = 0$. Bir önceki kısmın ispatı bir en büyük değer noktası gerektirir ve sınırsız bir küme üzerinde böyle bir nokta olmayabilir: sonsuzdan içeri ısı gelebilir. Demek ki büyük $|x|$ için $u$'yu, @thm:pht-cauchy teoreminde veriler için olan sınırın aynısıyla sınırlarız.

Çözümün büyümesine izin verilenden daha hızlı büyüyen bir karşılaştırma fonksiyonu kullanırız. $S > 0$ için şunu alın:
$$ \Phi_S(x, t) = \frac{1}{(S - t)^{n/2}} \exp\Big( \frac{|x|^2}{4(S - t)} \Big) , \qquad x \in \mathbb{R}^n , \; t < S . $$ {#eq:pht-barrier}
Bu, sabit bir çarpan farkıyla, $t$ yerine $t - S$ konmuş çekirdektir, dolayısıyla aynı hesap $\Phi_S$'nin ısı denklemini çözdüğünü gösterir. $t = S$'de sonsuz olur. @fig:pht-growth onu $u$ için bir sınırla karşılaştırıyor.

::: figure fig:pht-growth {fig=n9-pht-growth width=0.8}
$A = 1$ ve $a = \frac14$ ile $A e^{ax^2}$ sınırı (kesikli) ve $n = 1$, $S = \frac12$ ve $\mu = 0.1$, $0.01$, $0.001$ ile $\mu \Phi_S(x, 0)$ karşılaştırma fonksiyonu (düz çizgi). Düşey ölçek logaritmiktir. Düz çizgiyle çizilen her eğri kesikli eğriyi keser ve oradan itibaren, her $t \ge 0$ anında, ondan daha büyüktür. $\mu$ azalınca kesişme dışarı doğru kayar.
:::

::: theorem thm:pht-growth (Büyüme sınırıyla maksimum ilkesi) {lean="none: needs the weak maximum principle for the heat equation and the Gaussian comparison functions, which Mathlib does not have"}
$T > 0$ olsun, $u$, $\mathbb{R}^n \times [0, T]$ üzerinde sürekli olsun ve $u_t$, $u_{x_i}$ ve $u_{x_i x_j}$, $\mathbb{R}^n \times (0, T]$ üzerinde sürekli olsun. Orada $u_t \le \Delta u$ olduğunu ve $A, a > 0$ sabitleriyle şunun geçerli olduğunu varsayalım:
$$ u(x, t) \le A e^{a|x|^2} \qquad \text{şunların hepsi için: } x \in \mathbb{R}^n , \; 0 \le t \le T . $$ {#eq:pht-growth-solution}
O zaman şu geçerlidir:
$$ \sup_{\mathbb{R}^n \times [0, T]} u = \sup_{\mathbb{R}^n} u(\cdot, 0) . $$ {#eq:pht-growth-maximum}
:::

::: proof
$M = \sup u(\cdot, 0)$ olsun. $M = \infty$ ise ispatlanacak bir şey yoktur. Plan. Adım 1, uzunluğu yalnızca $a$'ya bağlı olan kısa bir zaman aralığında $u \le M$ olduğunu ispatlar. Adım 2 bunu her aralığın sonundan başlayarak yineler.

Adım 1. Önce $T \le \frac{1}{8a}$ olduğunu varsayalım ve $S = \frac{3}{16a}$ alalım. O zaman $0 \le t \le T$ için $S - t$, $\frac{1}{16a}$ ile $\frac{3}{16a}$ arasındadır ve şu geçerlidir:
$$ \frac{1}{4(S - t)} \ge \frac{1}{4S} = \frac{4a}{3} > a . $$
$\mu > 0$ ve $v = u - \mu \Phi_S$ olsun. O zaman $v_t \le \Delta v$'dir. $|x| = r$ ve $0 \le t \le T$ için $v(x, t) \le A e^{ar^2} - \mu S^{-n/2} e^{4ar^2/3}$'tür. Sağ taraf $r \to \infty$ iken $-\infty$'a ıraksar. Demek ki, $r_0$ $\mu$'ye bağlı olmak üzere, bütün $r \ge r_0$ için en çok $M$'dir.

$r \ge r_0$ ve $U$, $|x| < r$ açık yuvarı olsun. Tabanda $v \le u \le M$'dir, yanlarda ise $r$'nin seçimi gereğince $v \le M$'dir. @thm:pht-maximum gereğince $\overline{U_T}$ üzerinde $v \le M$'dir. Büyük $r$ için her $(x, t)$ noktası böyle bir silindirin içinde olduğundan, bütün $x$'ler ve $0 \le t \le T$ için $u(x, t) \le M + \mu \Phi_S(x, t)$ elde ederiz. $(x, t)$ sabit tutulurken $\mu \to 0$ olsun. Demek ki $u \le M$'dir.

Adım 2. Genel bir $T$ için $[0, T]$'yi, uzunluğu en çok $\frac{1}{8a}$ olan $[t_{j-1}, t_j]$ aralıklarına bölün. $u(x, t_{j-1} + t)$ fonksiyonu varsayımları aynı $A$ ve $a$ ile sağlar. Demek ki Adım 1 gereğince, $t_{j-1} \le t \le t_j$ için $\sup_x u(x, t) \le \sup_x u(x, t_{j-1})$'dir. Tümevarımla bu en çok $M$'dir.
:::

Teorem @eq:pht-growth-solution sınırını yalnızca üstten gerektirir. Teklik için onu $u$'ya ve $-u$'ya uygularız, dolayısıyla $|u|$ için sınıra ihtiyacımız vardır. $A$ ve $a$ sabitleri istediğimiz kadar büyük olabilir, ama bütün $t \in [0, T]$ için aynı olmalıdır.

::: example ex:pht-growth (Sınırın dışladıkları ve izin verdikleri)
$u$, $\mathbb{R} \times [0, T]$ üzerinde ısı denklemini $u(x, 0) = 0$ ile çözsün. Bütün $x$'ler ve $0 \le t \le T$ için $|u| \le 10^6 e^{100 x^2}$ ise $u = 0$'dır. $e^{|x|^3}$ biçiminde bir sınır ispat için yetmez, çünkü hiçbir $\Phi_S$ ondan büyük değildir. Bir sonraki kısım, bunun sonuç için de yetmediğini gösterir.
:::

## Cauchy problemi iyi konulmuştur

Bunun hangi veriler için ve hangi çözümler sınıfında olduğunu söylemeliyiz. $a = 0$ için $T_a = \infty$ olmak üzere $0 < T < T_a = \frac{1}{4a}$ olsun.

*Veriler.* $g$, $\mathbb{R}^n$ üzerinde süreklidir ve bir $A$ için $|g(x)| \le A e^{a|x|^2}$'dir.

*Çözümler.* $\mathcal{E}_T$, $\mathbb{R}^n \times [0, T]$ üzerinde sürekli olan, $\mathbb{R}^n \times (0, T]$ üzerinde sürekli $u_t$, $u_{x_i}$, $u_{x_i x_j}$ türevleri olan ve $\mathbb{R}^n \times [0, T]$ üzerinde bir $|u(x, t)| \le B e^{b|x|^2}$ sınırını sağlayan bütün $u$ fonksiyonlarının kümesi olsun. $B$ ve $b$ sabitleri $u$'ya bağlı olabilir.

::: corollary cor:pht-well-posed (Isı denklemi için Cauchy problemi) {lean="none: needs the solution formula and the maximum principle for the heat equation, which Mathlib does not have"}
Yukarıdaki gibi $g$ ve $T$ için
$$ u_t = \Delta u \ \text{ şurada: } \mathbb{R}^n \times (0, T] , \qquad u(x, 0) = g(x) $$
probleminin $\mathcal{E}_T$ sınıfında tek bir çözümü vardır ve $t > 0$ için onu @eq:pht-solution verir. Çözüm verilere sürekli bağlıdır: $u_1, u_2$, $g_1$ ve $g_2$ için çözümler olsun.

1. $\sup |g_1 - g_2|$ sonlu ise $\mathbb{R}^n \times [0, T]$ üzerinde şu geçerlidir:
$$ |u_1 - u_2| \le \sup |g_1 - g_2| . $$ {#eq:pht-stability}
2. Bütün $x$'ler için $|g_1(x) - g_2(x)| \le \delta e^{a|x|^2}$ ise şu geçerlidir:
$$ |u_1(x, t) - u_2(x, t)| \le \delta \, (1 - 4at)^{-n/2} \exp\Big( \frac{a|x|^2}{1 - 4at} \Big) , \qquad 0 \le t \le T . $$ {#eq:pht-stability-weight}
:::

::: proof
Varlık. $u$, $t > 0$ için @eq:pht-solution ile verilsin ve $u(x, 0) = g(x)$ olsun. @thm:pht-cauchy gereğince $u$, $\mathbb{R}^n \times [0, T]$ üzerinde süreklidir, $t > 0$ için pürüzsüzdür ve denklemi çözer. @eq:pht-solution-growth gereğince $|u|$, $b = \frac{a}{1 - 4aT}$ ve $B = A(1 - 4aT)^{-n/2}$ ile en çok $B e^{b|x|^2}$'dir. Demek ki $u \in \mathcal{E}_T$'dir.

Teklik. $u$ ve $\tilde u$, $\mathcal{E}_T$'de iki çözüm ve $w = u - \tilde u$ olsun. O zaman $w_t = \Delta w$ ve $w(\cdot, 0) = 0$'dır. $|u| \le B e^{b|x|^2}$ ve $|\tilde u| \le \tilde B e^{\tilde b|x|^2}$ ise $c = \max(b, \tilde b, 1)$ ile $|w| \le (B + \tilde B) e^{c|x|^2}$'dir. Demek ki @thm:pht-growth hem $w$'ye hem $-w$'ye uygulanır ve $w \le 0$ ve $-w \le 0$ verir.

Bağımlılık. Teklik gereğince $u_1 - u_2$, $g_1 - g_2$ verileriyle @eq:pht-solution ile verilir. @thm:pht-cauchy teoreminin 4. maddesi @eq:pht-stability eşitsizliğini verir; madde 2 ise $g_1 - g_2$ verileri için @eq:pht-solution-growth eşitsizliğidir.
:::

$X$, $\mathbb{R}^n$ üzerindeki sınırlı sürekli fonksiyonların kümesi, $Y$ de $\mathcal{E}_T$'deki sınırlı fonksiyonların kümesi olsun; ikisinde de uzaklık $\sup |u_1 - u_2|$ olsun. O zaman Cauchy problemi her $T$ için @def:pcl-well-posed anlamında iyi konulmuştur ve kestirimdeki sabit $1$'dir. $e^{a|x|^2}$ gibi büyüyen veriler için $T < T_a$ koşulu gereklidir (@pit:pht-blow-up). Bir sonraki kısmın gösterdiği gibi, $u$'nun büyümesi üzerinde hiçbir sınır olmadan teklik yanlıştır.

::: check chk:pht-growth
1. $n = 1$ için $\Phi_S$'nin $u_t = u_{xx}$ denklemini çözdüğünü doğrulayın.
2. $u$, $\mathbb{R}^n \times [0, T]$ üzerinde $u(x, 0) \ge 0$ olan sınırlı bir çözüm olsun. $u \ge 0$ için @thm:pht-growth teoreminin hangi sınırına ihtiyacınız vardır? Bu sınır sağlanır mı?
3. $u(x, t) = x$ fonksiyonu, $\mathbb{R}$ üzerinde, başlangıcı sınırsız olan bir çözümdür. $\mathcal{E}_T$'de $g(x) = x$ olan biricik çözüm bu mudur?
:::
