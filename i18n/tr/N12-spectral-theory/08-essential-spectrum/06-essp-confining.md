---
title: "Hapsedici potansiyeller"
source: content/N12-spectral-theory/08-essential-spectrum/06-essp-confining.md
source_hash: "4beeb876"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sonsuzda büyüyen bir potansiyel, enerjisi sınırlı olan her durumu sınırlı bir bölgeye hapseder. O zaman esas spektrum boştur. Operatör formuyla tanımlanır, öyle ki $V$'nin yalnızca sınırlı kümeler üzerinde integrallenebilir olması gerekir.

::: theorem thm:essp-confining (Hapsedici potansiyeller)
$V$, $\mathbb{R}^n$ üzerinde, sınırlı kümeler üzerinde integrallenebilir gerçek değerli bir fonksiyon olsun; bir $c \ge 0$ sabiti için $V \ge -c$ ve $|x| \to \infty$ iken $V(x) \to \infty$ olsun. Şunları alın:
$$ q(u) = \int |\nabla u|^2 \, dx + \int V |u|^2 \, dx , \qquad Q(q) = \Big\{ u \in H^1(\mathbb{R}^n) : \int |V| |u|^2 \, dx < \infty \Big\} . $$
O zaman $q$ kapalıdır ve $-c$ ile alttan sınırlıdır; @thm:qfrm-representation teoremindeki $H$ operatörünün rezolventi de kompakttır. Demek ki $\sigma_{ess}(H) = \emptyset$'dir ve $\sigma(H)$, $\infty$'a giden, sonlu katlı özdeğerlerden oluşan bir dizidir.
:::

İspat @exr:essp-confining alıştırmasıdır. Form, $V + c \ge 0$'a uygulanan @exr:qfrm-form-sum gereğince kapalıdır. Kompaktlık için, @lem:qfrm-compact-embedding lemmasındaki gibi, $Q(q)$'nun $(q(u) + (c + 1) \lVert u \rVert^2)^{1/2}$ normundaki birim yuvarı @thm:lsp-kolmogorov-riesz teoreminin koşullarını sağlar. $\lVert \tau_h u - u \rVert \le |h| \lVert \nabla u \rVert$ olduğundan ötelemeler yakındır. Kuyruklar küçüktür, çünkü
$$ \int_{|x| > R} |u|^2 \, dx \le \frac{1}{m(R)} \int (V + c + 1) |u|^2 \, dx \le \frac{1}{m(R)} , \qquad m(R) = \inf_{|x| > R} (V(x) + c + 1) \to \infty . $$ {#eq:essp-tails}

::: example ex:essp-oscillators (Salınıcılar)
$\mathbb{R}$ üzerinde $V = x^2$ için teorem, rezolventi kompakt olan bir $H$ operatörü verir. Bu, @ex:sadj-oscillator örneğindeki salınıcıdır. $u \in C_c^\infty(\mathbb{R})$ için bir kısmi integrasyon, bütün $v \in Q(q)$ için $q(v, u) = \langle v, -u'' + x^2 u \rangle$ verir. Demek ki @thm:qfrm-representation teoreminin 4. maddesi gereğince $H$, salınıcının kapanışını genişletir ve @prop:sadj-maximal gereğince iki öz-eşlenik operatör eşittir. Demek ki, $2n + 1$ özdeğerlerinin gösterdiği gibi, $\sigma_{ess}(-\frac{d^2}{dx^2} + x^2) = \emptyset$'dir.

$\beta \ge 0$ için @eq:krel-anharmonic ile verilen $H(\beta)$ anharmonik salınıcısı, $V = x^2 + \beta x^4$ için $q$ olan $\lVert u' \rVert^2 + \lVert x u \rVert^2 + \beta \lVert x^2 u \rVert^2$ formunun operatörüdür. Bu $V$, $\infty$'a gider, dolayısıyla $H(\beta)$'nın rezolventi kompakttır ve spektrumu, özdeğerlerin bir $E_0(\beta) \le E_1(\beta) \le \cdots \to \infty$ dizisidir. Bölüm 7'nin kullandığı olgu budur.
:::

$V \to \infty$ koşulu gerekli değildir. $\mathbb{R}^2$ üzerinde $V(x, y) = x^2 y^2$ potansiyeli iki eksen üzerinde de sıfırdır ve herhangi bir enerjili klasik bir parçacık, bir eksenin çevresindeki bir kanal boyunca sonsuza kaçabilir (@fig:essp-confining). Ama $-\Delta + x^2 y^2$'nin rezolventi yine de kompakttır. Simon'ın argümanı [@simon1983] kısadır. $y$ sabit tutulduğunda, @ex:sadj-oscillator örneğinden ölçeklemeyle elde edilen $-\frac{d^2}{dx^2} + y^2 x^2 \ge |y|$ salınıcı sınırı şunu verir:
$$ \int \Big( |\partial_x u|^2 + x^2 y^2 |u|^2 \Big) \, dx \ge |y| \int |u|^2 \, dx . $$
$y$ üzerinden integral almak ve aynısını $x$ ile $y$'nin yerleri değiştirilmiş olarak yapmak $q(u) \ge \frac12 \int \big( |\nabla u|^2 + (|x| + |y|) |u|^2 \big)$ verir. Demek ki $q$'nun birim yuvarı, $\frac12 (|x| + |y|)$ hapsedici potansiyelinin formunun bir yuvarında yatar ve teoremin ispatı uygulanır. Kanallar $1/|y|$ gibi daralır ve kuantum mekaniğinde parçacığı, bu daralmanın $|y|$ bedeli hapseder.

::: figure fig:essp-confining {fig=n12-essp-confining width=0.95}
(a) $[-5, 5]^2$ karesinde $x^2 y^2 = 1$, $4$ ve $16$ düzey kümeleri. Boyalı $\{ x^2 y^2 < 4 \}$ bölgesi, eksenler boyunca uzanan, $y$ yüksekliğindeki genişliği $4/|y|$ olan dört kanalı içerir. (b) $-\frac{d^2}{dx^2} + y^2 x^2$'nin sonlu farklarla hesaplanan en küçük özdeğeri $|y|$, $y$'ye göre, $|y|$ doğrusuyla birlikte.
:::

::: check chk:essp-confining
1. $V(x) = \log(1 + x^2)$, @thm:essp-confining teoreminin koşullarını sağlar mı? $V(x) = -x^2$ sağlar mı?
2. $\int_{\{ x^2 y^2 < 1 \}} dx \, dy = \infty$ olduğunu gösterin. Bu neden kompaktlıkla çelişmez?
:::
