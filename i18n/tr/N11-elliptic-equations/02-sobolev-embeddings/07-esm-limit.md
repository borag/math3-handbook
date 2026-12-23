---
title: "Sınır durumu"
source: content/N11-elliptic-equations/02-sobolev-embeddings/07-esm-limit.md
source_hash: "f58bf0c2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## $p = n$ için doğru olan

$p = n \ge 2$ sınır durumunda $\frac1n - \frac1n = 0$'dır ve insan $q = \infty$ tahmin ederdi. Tahmin yanlıştır. @ex:esb-loglog örneğinin $\log \log \frac{e}{|x|}$ fonksiyonunun birim disk üzerindeki enerjisi $2\pi$'dir ve fonksiyon sınırlı değildir. Ama @thm:esm-embedding onu $q < \infty$ olan her $L^q$'ya koyar. “Bütün $q < \infty$” ile “sınırlı” arasında bir şey olmalıdır. Onu bulmak için, $q \to \infty$ iken sabitin ne kadar hızlı büyüdüğünü sorarız.

$\varphi$, $U$ üzerinde bir test fonksiyonu olsun. $x$'ten $\xi$ yönünde sonsuza gidin ve @lem:esm-riesz-potential lemmasındaki gibi bütün yönler üzerinden ortalama alın. Bu, şunu verir:
$$ |\varphi(x)| \le \frac{1}{n \omega_n} \int_U \frac{|\nabla \varphi(y)|}{|x - y|^{n-1}} \, dy . $$ {#eq:esm-representation}

::: lemma lem:esm-potential-growth (Sabitin büyümesi)
$n \ge 2$ olsun, $U \subset \mathbb{R}^n$ açık ve $|U| < \infty$ olsun, $f \in L^n(U)$, $f \ge 0$ ve $n \le q < \infty$ olsun. O zaman şu geçerlidir:
$$ \lVert I_1 f \rVert_{L^q(U)} \le \omega_n^{1 - 1/n} \, q^{1 - 1/n + 1/q} \, |U|^{1/q} \, \lVert f \rVert_{L^n(U)} . $$ {#eq:esm-potential-growth}
:::

::: proof
$\frac1s = 1 - \frac1n + \frac1q$ olsun, dolayısıyla $1 \le s < \frac{n}{n-1}$'dir ve $k(z) = |z|^{1-n}$ olsun. Şöyle yazarız:
$$ f(y) \, k(x-y) = \big( f(y)^n k(x-y)^s \big)^{1/q} \cdot \big( k(x-y)^s \big)^{1 - 1/n} \cdot \big( f(y)^n \big)^{1/n - 1/q} . $$
Üç üssün, $\frac1q$, $1 - \frac1n$ ve $\frac1n - \frac1q$'nun toplamı $1$'dir. Üç çarpan için Hölder eşitsizliği şunu verir:
$$ I_1 f(x) \le \Big( \int_U f(y)^n k(x-y)^s \, dy \Big)^{1/q} \Big( \int_U k(x-y)^s \, dy \Big)^{1 - 1/n} \lVert f \rVert_{L^n(U)}^{1 - n/q} . $$
$M$, $\int_U k(x-y)^s \, dy$'nin $x \in \mathbb{R}^n$ üzerinden supremumu olsun. Eşitsizliğin $q$ kuvvetini alır ve Tonelli teoremiyle $x \in U$ üzerinden integral alırız. Sonuç şudur:
$$ \lVert I_1 f \rVert_{L^q(U)} \le M^{1/q + 1 - 1/n} \lVert f \rVert_{L^n(U)} = M^{1/s} \, \lVert f \rVert_{L^n(U)} . $$

*$M$ sayısı.* $B_R(x)$, $|B_R| = |U|$ olan yuvar olsun. $U \setminus B_R(x)$ ve $B_R(x) \setminus U$ parçalarının ölçüsü aynıdır ve $k(x-y)$ birincisi üzerinde daha küçüktür. Demek ki $\int_U k(x-y)^s \, dy \le \int_{B_R} |z|^{-(n-1)s} \, dz$'dir. $n - (n-1)s = ns \big( \frac1s - 1 + \frac1n \big) = \frac{ns}{q}$ ve $R^n = |U| / \omega_n$ eşitliklerinden şunu elde ederiz:
$$ M \le n \omega_n \frac{q}{ns} R^{ns/q} = \frac qs \, \omega_n^{1 - s/q} \, |U|^{s/q} . $$
$s \ge 1$ olduğundan bunun $\frac1s$ kuvveti en çok $q^{1/s} \, \omega_n^{1/s - 1/q} \, |U|^{1/q}$'dur. Bu, iddiadır.
:::

Sabitin önemli parçası $q^{1 - 1/n}$'dir. $q$ gibi büyüyen $L^q$ normları, integrallenebilir bir $e^{c|u|}$ ile birlikte gider, çünkü $q^q$ yaklaşık $e^q \, q!$'dir. Burada büyüme daha yavaştır, dolayısıyla $|u|$'nun daha yüksek bir kuvveti üstel fonksiyona sığar.

::: theorem thm:esm-trudinger (Trudinger eşitsizliği)
$n \ge 2$ olsun. Yalnızca $n$'ye bağlı, aşağıdaki özelliği taşıyan $c > 0$ ve $C$ sabitleri vardır. Her sınırlı açık $U \subset \mathbb{R}^n$ ve $\lVert \nabla u \rVert_{L^n(U)} \le 1$ olan her $u \in W_0^{1,n}(U)$ için **Trudinger eşitsizliği** (Trudinger's inequality) geçerlidir:
$$ \int_U \exp \big( c \, |u|^{n/(n-1)} \big) \, dx \le C \, |U| . $$ {#eq:esm-trudinger}
:::

::: proof
Plan: üstel fonksiyonu bir seri olarak yazın ve her terimi lemmayla sınırlayın. $q$'nun kuvvetleri faktöriyellerle karşılaşır.

*Test fonksiyonları.* $n' = \frac{n}{n-1}$ ve $A = \frac{1}{n \omega_n^{1/n}}$ olsun. $\lVert \nabla \varphi \rVert_{L^n} \le 1$ olan bir $\varphi$ test fonksiyonu için @eq:esm-representation ve lemma şunu verir:
$$ \lVert \varphi \rVert_{L^q(U)} \le A \, q^{1 - 1/n + 1/q} \, |U|^{1/q} , \qquad q \ge n . $$ {#eq:esm-growth}
Bir $m \ge n - 1$ tam sayısı için $q = m n' \ge n$ alın. O zaman $q \big( 1 - \frac1n \big) = m$'dir, dolayısıyla şu geçerlidir:
$$ \frac{1}{|U|} \int_U |\varphi|^{m n'} \, dx \le A^{m n'} (m n')^{m+1} . $$
$m^m \le e^m m!$ olduğundan, $\exp(c |\varphi|^{n'})$ serisinin $m$ numaralı terimi şunu sağlar:
$$ \frac{c^m}{m!} \cdot \frac{1}{|U|} \int_U |\varphi|^{m n'} \, dx \le n' m \, \big( c \, e \, n' A^{n'} \big)^m . $$
$c = \frac{1}{2 e n' A^{n'}}$ seçin. O zaman terimler en çok $n' m 2^{-m}$, toplamları en çok $2 n'$'dür. $0 \le m < n - 1$ için $m n' < n$'dir ve Hölder eşitsizliği ile $q = n$ için @eq:esm-growth, $|\varphi|^{m n'}$'nün ortalamasını $(A n)^{m n'}$ ile sınırlar. Bunlar yalnızca $n$'ye bağlı olan sonlu sayıda terimdir. Serinin terimleri $\ge 0$'dır, dolayısıyla terim terim integral alabiliriz (@thm:mct-monotone). Bu, iddiayı $\varphi$ için ispatlar.

*Limitler.* $\varphi_j$ test fonksiyonlarıyla $W^{1,n}(U)$'da $\varphi_j \to u$ olsun. $\varphi_j$'yi, $1$ ile $\lVert \nabla \varphi_j \rVert_{L^n}$'nin $1$'e yakınsayan maksimumuna böleriz. Bir alt dizi için yeni fonksiyonlar hemen her yerde $u$'ya yakınsar ve Fatou lemması (@thm:mct-fatou) iddiayı $u$ için verir.
:::

Genel bir $u \in W_0^{1,n}(U)$, $u \ne 0$ için teoremi $u / \lVert \nabla u \rVert_{L^n}$ için kullanın.

::: example ex:esm-trudinger-plane (Düzlemde sabitler)
$n = 2$ için $n' = 2$ ve $A^2 = \frac{1}{4\pi}$'dir, dolayısıyla $c = \frac{4\pi}{4e} = \frac\pi e = 1.156$'dır. $m = 0$ terimi $1$'dir ve ötekilerin toplamı en çok $4$'tür. Demek ki $C = 5$'tir. Enerjisi $\int_U |\nabla u|^2 \, dx = 2\pi$ olan $u \in H_0^1(U)$ ve $t > 0$ için, $u / \sqrt{2\pi}$ için Chebyshev eşitsizliği şunu verir:
$$ |\{ |u| > t \}| \le 5 \, |U| \, e^{-t^2/(2e)} . $$ {#eq:esm-gauss-tail}
Birim disk üzerindeki $u = \log \log \frac{e}{|x|}$ fonksiyonunun enerjisi budur. Burada $\{u > t\}$, yarıçapı $e^{1 - e^t}$ olan disktir, dolayısıyla $|\{u > t\}| = \pi e^{2 - 2e^t}$'dir. @fig:esm-trudinger resminin gösterdiği gibi, bu, büyük $t$ için sınırdan çok daha küçüktür.
:::

::: figure fig:esm-trudinger {fig=n11-esm-trudinger width=0.8}
Enerjisi $2\pi$ ve sınır değerleri $0$ olan fonksiyonlar için, birim diskin $u > t$ olan parçası, logaritmik bir ölçekte. Kesiksiz çizgiler: $u = \log\log \frac{e}{|x|}$ ve $\log k = 1, 4, 9$ için $w_k = \min(\log \frac{1}{|x|}, \log k) / \sqrt{\log k}$. Her $w_k$, $\sqrt{\log k}$ maksimumunda durur ve uç noktalar kesikli $e^{-2t^2}$ eğrisinin üzerindedir. Üstteki eğri, teoremin $5 e^{-t^2/(2e)}$ sınırıdır.
:::

Resmin $w_k$ fonksiyonları iki sınır gösterir. $|u|$'nun $\frac{n}{n-1}$'den büyük bir kuvveti olanaklı değildir (@exr:esm-trudinger-sharp). Ayrıca düzlemde $c$ sabiti $4\pi$'den büyük olamaz. Moser $c = 4\pi$'ye izin olduğunu ispatladı ve en iyi sabiti her $n$ için buldu [@moser1971].

::: check chk:esm-limit
$n = 3$ için üstte $|u|$'nun hangi kuvveti vardır? $n \to \infty$ için bu kuvvete ne olur?
:::
