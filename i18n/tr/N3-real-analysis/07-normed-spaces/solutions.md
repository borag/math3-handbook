---
title: Çözümler
source: content/N3-real-analysis/07-normed-spaces/solutions.md
source_hash: "68dc1660"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:nsp-normed
1. $x - x^2$ fonksiyonu $[0, 1]$ üzerinde en az $0$'dır ve maksimumu $x = \tfrac12$ noktasında $\tfrac14$'tür. Yani $\lVert f \rVert_\infty = \tfrac14$ ve $\lVert f \rVert_1 = \tfrac12 - \tfrac13 = \tfrac16$.
2. Birincisi bir norm değildir, çünkü $\lVert (0, 1) \rVert = 0$. İkincisi bir normdur: yalnızca $x_1 = x_2 = 0$ olduğunda $0$'dır, homojendir ve üçgen eşitsizliği terim terim sağlanır.
3. $x^{(n)} = (1, \tfrac12, \dots, \tfrac1n, 0, 0, \dots)$ dizileri $c_{00}$ içindedir ve $x = (1/k)$ için $\lVert x^{(n)} - x \rVert_\infty = \tfrac{1}{n+1}$ olur. Yani $\ell^\infty$ içinde $x^{(n)} \to x$ ve $x$ dizisi $c_{00}$ içinde değildir. @thm:mtop-closure-limits gereğince $x$, $c_{00}$ kümesinin kapanışındadır, dolayısıyla $c_{00}$ kapalı değildir.
:::

::: answer chk:nsp-uniform
1. $x > 0$ için $(1 - n x^2)/(1 + n x^2)^2$ türevi $x = 1/\sqrt n$ noktasında sıfırlanır ve $f_n$ tek fonksiyondur. Yani $\lVert f_n \rVert_\infty = f_n(1/\sqrt n) = 1/(2\sqrt n) \to 0$ ve $f_n$, $\mathbb{R}$ üzerinde düzgün olarak $0$'a yakınsar.
2. $\gamma(t) = (t, 0)$ dönüşümüne düzgün yakınsar, çünkü $d_2(\gamma_n(t), \gamma(t)) = |\sin nt|/n \le 1/n$.
3. Hayır. $m \ne n$ için $f_n$ tümseği $n + \tfrac12$ noktasında $1$ değerini alır, orada $f_m$ ise $0$'dır. Yani $\sup |f_n - f_m| = 1$.
:::

::: answer chk:nsp-banach
1. Evet. $f_n(0) = 0$ ve $f_n \to f$ düzgün ise $f(0) = 0$ olur. Yani küme, $C[0, 1]$ Banach uzayının kapalı bir alt uzayıdır. İkinci küme bir alt uzay değildir: $0$'ı içermez.
2. $[-1, 1]$ üzerinde $|x^k/k^2| \le 1/k^2 = M_k$ ve $\sum M_k$ yakınsar. Kuyruk sınırı $\lVert f - s_{10} \rVert_\infty \le \sum_{k > 10} 1/k^2 < \int_{10}^\infty dx/x^2 = \tfrac{1}{10}$ verir. Kuyruk $\pi^2/6 - \sum_{k \le 10} 1/k^2 \approx 0.0952$ değerindedir ve $x = 1$ noktasında ulaşılır.
3. Evet. $\lVert x_k \rVert_1 = 2^{-k}$ normlarının toplamı sonludur ve $\ell^1$ tamdır. $s_n = (\tfrac12, \dots, 2^{-n}, 0, \dots)$ kısmi toplamının $(2^{-k})$ dizisine uzaklığı $\sum_{k > n} 2^{-k} = 2^{-n}$'dir. Yani toplam, $(\tfrac12, \tfrac14, \tfrac18, \dots)$ dizisidir.
:::

::: answer chk:nsp-limits
1. $C[0, 1]$ içinde $\lVert x^n/n \rVert_\infty = 1/n \to 0$. $C^1[0, 1]$ içinde dizi yakınsamaz. $\lVert \cdot \rVert_{C^1}$ için bir $h$ limiti aynı zamanda düzgün limittir, yani $h = 0$. Ama $\lVert x^n/n \rVert_{C^1} \ge \lVert x^{n-1} \rVert_\infty = 1$.
2. $x = 1$ noktasında değer $0$'dır ve $x < 1$ için $n x^n \to 0$. Yani limit $0$'dır. Türev $x = n/(n + 1)$ noktasında sıfırlanır ve $\lVert f_n \rVert_\infty = \big( n/(n + 1) \big)^{n+1} \to 1/e$. Yakınsama düzgün değildir. Yine de $\int_0^1 f_n = n/\big( (n + 1)(n + 2) \big) \to 0$. Düzgün yakınsama, integrallerin limiti için yeterlidir, gerekli değildir.
3. Izgara $0, \tfrac12, 1$ noktalarıdır ve değerler $0, \tfrac14, 0$'dır. Yani $m = \tfrac14$. İki hücre de $(0 + \tfrac14 + \tfrac12)/2 = \tfrac38$ verir, yani $M = \tfrac38$. Gerçek değer $\tfrac14$'tür ve $M - m = \tfrac18 \le Lh/2 = \tfrac14$.
:::

::: answer chk:nsp-operators
1. Satır toplamları $3$ ve $4$'tür, dolayısıyla norm $4$'tür. $(1, 1)$ vektörü ikinci satırda $|3 + 1| = 4$ verir.
2. Sup normuyla sınırlı değildir: $f_n(x) = \sin(nx)$ için $\lVert f_n \rVert_\infty \le 1$ ve $f_n'(0) = n$. $\lVert \cdot \rVert_{C^1}$ ile sınırlıdır, çünkü $|f'(0)| \le \lVert f' \rVert_\infty \le \lVert f \rVert_{C^1}$.
3. Burada $T1 = x/2$ ve $Tx = x \int_0^1 y^2 \, dy = x/3$. Yani $k \ge 1$ için $T^k 1 = (x/2)(1/3)^{k-1}$. @sec:nsp-operators gereğince $\lVert T \rVert = \tfrac12$, dolayısıyla $\lVert T^k \rVert \le 2^{-k}$. $\sum_k T^k$ serisi, $L(C[0, 1])$ Banach uzayında mutlak yakınsar, dolayısıyla @thm:nsp-absolute-series gereğince yakınsar.
:::

::: answer chk:nsp-finite-dim
1. En iyi sabitler $a = \tfrac13$ ve $b = 1$'dir. $(1, 1, 1)$ vektörü solda, $(1, 0, 0)$ vektörü sağda eşitlik verir.
2. Evet. Uzayın tabanı $1, x, x^2$'dir, yani sonlu boyutludur ve @cor:nsp-finite-dim uygulanır.
3. $x = e_1 = (1, 0, 0, \dots)$ alın. $y \in Y$ için $x - y$ vektörünün ilk terimi $1$'dir, dolayısıyla $\lVert x - y \rVert_\infty \ge 1$.
:::

## Alıştırmalar

::: solution exr:nsp-norms-practice
1. $f(x) = x^3 - x$ için: $|f|$, $x = 1/\sqrt3$ noktasında $2/(3\sqrt3) \approx 0.385$ maksimumuna sahiptir ve $\lVert f \rVert_1 = \int_0^1 (x - x^3) \, dx = \tfrac14$. $3x^2 - 1$ türevinin sup değeri $2$'dir, dolayısıyla $\lVert f \rVert_{C^1} = 2 + 2/(3\sqrt3)$. $f(x) = \sin(\pi x)$ için: $\lVert f \rVert_\infty = 1$, $\lVert f \rVert_1 = 2/\pi$ ve $\lVert f \rVert_{C^1} = 1 + \pi$.
2. $\lVert x \rVert_1 = 1$, $\lVert x \rVert_2 = (\sum 4^{-k})^{1/2} = 1/\sqrt3$ ve $\lVert x \rVert_\infty = \tfrac12$.
3. Dizi $p > 1$ için $\ell^1$ içindedir, $p > \tfrac12$ için $\ell^2$ içindedir, $p \ge 0$ için $\ell^\infty$ içindedir ve $p > 0$ için $c_0$ içindedir.
:::

::: solution exr:nsp-uniform-or-not
1. Limit $0$'dır. $[0, 1]$ üzerinde $\sup |x/n| = 1/n$ ve yakınsama düzgündür. $\mathbb{R}$ üzerinde sup sonsuzdur ve yakınsama düzgün değildir.
2. Limit $0$'dır. $x = 1/n$ noktasındaki değer $\tfrac12$'dir, dolayısıyla $[0, 1]$ üzerinde yakınsama düzgün değildir. $[1, 2]$ üzerinde $f_n(x) \le nx/(n^2 x^2) \le 1/n$ ve yakınsama düzgündür.
3. Limit $|x|$'tir ve @prop:nsp-derivative-limit ispatındaki gibi $0 \le f_n(x) - |x| \le 1/n$. Yakınsama düzgündür.
4. Limit $(\cos t, \sin t)$ çemberidir ve her $t$ için uzaklık $1/n$'dir. Yakınsama düzgündür.
:::

::: solution exr:nsp-matrix-norms
1. Satır toplamları $3$ ve $4$'tür, dolayısıyla $\lVert A \rVert = 4$.
2. $\lVert x \rVert_1 \le 1$ için $\lVert Ax \rVert_1 \le \sum_i \sum_j |a_{ij}| |x_j| = \sum_j |x_j| \sum_i |a_{ij}|$ olur ve bu en çok en büyük sütun toplamıdır. En büyük toplama sahip sütunun birim vektörü $e_j$ eşitlik verir. Burada sütun toplamları $3$ ve $4$'tür, dolayısıyla $\lVert A \rVert = 4$.
3. $A^2$ matrisinin satırları $(3, -5)$ ve $(5, 8)$'dir. En büyük satır toplamı ve en büyük sütun toplamı ikisi de $13$'tür ve $13 \le 16 = \lVert A \rVert^2$.
:::

::: solution exr:nsp-integral-operator-norm
1. $f = 1$ için $Tf(x) = \int_a^b k(x, y) \, dy$, dolayısıyla $\lVert T1 \rVert_\infty$, @sec:nsp-operators içindeki sınıra eşittir. Sınır en çok $\lVert T \rVert$'dir ve $\lVert T \rVert$ en çok sınırdır.
2. Burada $\int_0^1 |x - y| \, dy = \tfrac12 (x^2 + (1 - x)^2)$ olur ve bunun maksimumu $x = 0$ ve $x = 1$ noktalarında $\tfrac12$'dir. $f = -1$ fonksiyonu $Tf(0) = \int_0^1 y \, dy = \tfrac12$ verir. Yani $\lVert T \rVert = \tfrac12$.
3. $f_\varepsilon$ fonksiyonu sürekli ve $|f_\varepsilon| \le 1$'dir. $k^2/(|k| + \varepsilon) = |k| - \varepsilon |k|/(|k| + \varepsilon) \ge |k| - \varepsilon$ olduğundan,
$$ Tf_\varepsilon(x_0) = \int_a^b \frac{k(x_0, y)^2}{|k(x_0, y)| + \varepsilon} \, dy \ge \int_a^b |k(x_0, y)| \, dy - \varepsilon (b - a) . $$
Yani $\lVert T \rVert$, her $\varepsilon > 0$ için sınırdan $\varepsilon (b - a)$ çıkarılmış değerden küçük değildir.
:::

::: solution exr:nsp-c0-closed
1. $0$'a yakınsayan dizilerin toplamları ve katları $0$'a yakınsar, dolayısıyla $c_0$ bir alt uzaydır. $x^{(n)} \in c_0$ dizisi $\ell^\infty$ içinde $x$'e yakınsasın ve $\varepsilon > 0$ olsun. $\lVert x^{(n)} - x \rVert_\infty < \varepsilon/2$ olacak şekilde bir $n$ alın ve $k \ge K$ için $|x^{(n)}_k| < \varepsilon/2$ olacak şekilde bir $K$ alın. O zaman $k \ge K$ için $|x_k| < \varepsilon$, yani $x \in c_0$. @thm:cmpl-closed-subspace ve @thm:nsp-ck-banach gereğince $c_0$ bir Banach uzayıdır.
2. $x \in c_0$ olsun ve $x^{(n)}$, $x$'in ilk $n$ terimini korusun, diğerlerini $0$ ile değiştirsin. O zaman $\lVert x - x^{(n)} \rVert_\infty = \sup_{k > n} |x_k| \to 0$.
3. Madde 1 ve 2'ye göre $c_{00}$ kümesinin kapanışı $c_0$ içindedir ve $c_0$'ı içerir. $x \in c_0$ için $|1 - x_k| \to 1$, dolayısıyla $\lVert (1, 1, \dots) - x \rVert_\infty \ge 1$. $0$ dizisi uzaklık olarak $1$ verir, yani uzaklık $1$'dir.
:::

::: solution exr:nsp-dini-fails
1. $K$ kompakt değil: $[0, 1)$ üzerinde $x^n$, sürekli $0$ limitine azalarak yakınsar ve sup değeri $1$'dir.
2. $f_n$ sürekli değil: $[0, 1]$ üzerinde $f_n$, $(0, 1/n)$ aralığında $1$, başka yerde $0$ olsun. Dizi azalarak $0$'a yakınsar ve her $f_n$'nin sup değeri $1$'dir.
3. Monoton değil: $[0, 1]$ üzerinde $f_n$, $[0, 2/n]$ üzerinde yüksekliği $1$ olan ve tepesi $1/n$ noktasında bulunan çadır fonksiyonu olsun. O zaman $f_n(0) = 0$ ve $n > 2/x$ için $f_n(x) = 0$. Yani $f_n \to 0$ noktasal olarak ve her $f_n$'nin sup değeri $1$'dir.
4. Limit sürekli değil: $[0, 1]$ üzerinde $x^n$ azalır ve limiti $1$ noktasında sıçrar. Düzgün bir limit, @thm:nsp-uniform-limit gereğince sürekli olurdu.
:::

::: solution exr:nsp-polynomials-incomplete
1. $p_n$ polinomları $[0, 1]$ üzerinde $e^x$'e düzgün yakınsar, dolayısıyla bir Cauchy dizisi oluştururlar. $P$ içinde $p_n \to p$ ise $[0, 1]$ üzerinde $p = e^x$ olur. O zaman her $k$ için $(0, 1)$ üzerinde $p^{(k)} = e^x$ olur, ama $p$'nin $\deg p + 1$ mertebeden türevi $0$'dır.
2. Derecesi en çok $n$ olan polinomlar, tabanı $1, x, \dots, x^n$ olan $n + 1$ boyutlu bir alt uzay oluşturur. @cor:nsp-finite-dim gereğince kapalıdır.
3. Dönüşüm doğrusaldır. $x^n$ polinomlarının $[0, 1]$ üzerindeki sup normu $1$'dir, $2$ noktasındaki değeri ise $2^n$'dir. Yani hiçbir $M$ sabiti $|p(2)| \le M \lVert p \rVert_\infty$ eşitsizliğini sağlamaz.
:::

::: solution exr:nsp-power-series-uniform
1. $[-1, 1]$ üzerinde $|x^n/n^2| \le 1/n^2$, dolayısıyla @prop:nsp-m-test uygulanır ve toplam süreklidir.
2. $[-r, r]$ üzerinde $|x^{n-1}/n| \le r^{n-1}$ ve $\sum r^{n-1}$ yakınsar. @prop:nsp-m-test önermesini uygulayın.
3. $[-r, r]$ üzerinde, madde 1'deki serinin kısmi toplamlarının türevleri süreklidir ve madde 2 gereğince düzgün yakınsar. @thm:uniform-limit-derivative gereğince $f$, $[-r, r]$ üzerinde türevlenebilirdir ve türevi belirtilen ifadedir. Her $x \in (-1, 1)$ bir $[-r, r]$ aralığının içindedir.
:::

::: solution exr:nsp-volterra
1. Tümevarımla: $|V^0 f| \le \lVert f \rVert_\infty$ ve $|V^k f(t)| \le \lVert f \rVert_\infty t^k/k!$ ise $|V^{k+1} f(x)| \le \int_0^x \lVert f \rVert_\infty t^k/k! \, dt = \lVert f \rVert_\infty x^{k+1}/(k + 1)!$. $x \in [0, 1]$ üzerinden sup alın.
2. $1$ sabiti $V1 = x$ verir, dolayısıyla $\lVert V \rVert = 1$ ve $\lVert \lambda V \rVert = |\lambda|$. Yine de $\sum_k \lVert \lambda^k V^k \rVert \le \sum_k |\lambda|^k/k! = e^{|\lambda|}$. $L(C[0, 1])$ uzayı @thm:nsp-bounded-continuous gereğince tamdır, dolayısıyla seri @thm:nsp-absolute-series gereğince yakınsar.
3. $S_n = \sum_{k \le n} \lambda^k V^k$ olsun. O zaman $(I - \lambda V) S_n = S_n (I - \lambda V) = I - \lambda^{n+1} V^{n+1}$ ve $\lVert \lambda^{n+1} V^{n+1} \rVert \le |\lambda|^{n+1}/(n + 1)! \to 0$. Sabit bir sınırlı dönüşümle bileşke, $\lVert ST \rVert \le \lVert S \rVert \, \lVert T \rVert$ sınırı gereğince $L(C[0, 1])$ üzerinde süreklidir. Yani $(I - \lambda V) S = S (I - \lambda V) = I$. $f - \lambda V f = g$ ise $f = S(I - \lambda V) f = Sg$. Tersine, $(I - \lambda V) S g = g$.
4. Burada $V^k 1 = x^k/k!$, dolayısıyla $f = \sum_k \lambda^k x^k/k! = e^{\lambda x}$. Kontrol: $e^{\lambda x} - \lambda \int_0^x e^{\lambda t} \, dt = 1$.
:::

::: solution exr:nsp-lean
Değişkenler, $E$, $F$ ve $G$ gerçek normlu uzaylarını tanımlar.

```lean
variable {E F G : Type*} [NormedAddCommGroup E] [NormedSpace ℝ E]
  [NormedAddCommGroup F] [NormedSpace ℝ F] [NormedAddCommGroup G] [NormedSpace ℝ G]

example (T : E →L[ℝ] F) (x : E) : ‖T x‖ ≤ ‖T‖ * ‖x‖ :=
  T.le_opNorm x

example (T : E →L[ℝ] F) {M : ℝ} (hM : 0 ≤ M) (h : ∀ x, ‖T x‖ ≤ M * ‖x‖) : ‖T‖ ≤ M :=
  T.opNorm_le_bound hM h

example (S : F →L[ℝ] G) (T : E →L[ℝ] F) : ‖S.comp T‖ ≤ ‖S‖ * ‖T‖ :=
  S.opNorm_comp_le T

example [CompleteSpace E] (x : ℕ → E) (h : Summable fun k => ‖x k‖) : Summable x :=
  h.of_norm
```
:::

::: solution exr:nsp-certified-sup-compute
1. `examples/N3/supnorm` paketi bunu yapar. Testleri ızgarayı $n = 1, 2, 5, 20$ için ve $10$, $100$ ve $1000$ hücreyle çalıştırır. Kesin maksimumun $[m, M]$ içinde olduğunu ve $M - m \le Lh/2$ olduğunu kontrol ederler.
2. $n = 20$ için maksimum $0.017947\dots$ ve $L = 41$'dir. $10^{-6}$ farkı için ızgarada $20.5$ milyon değer gerekir ve uyarlanabilir sürüm $54\,441$ değer kullanır. $n = 1$ ve $\tau = 10^{-3}$ için sayılar $1500$ ve $209$'dur. Uyarlanabilir sürüm hücreleri yalnızca sınırın en iyi değere yakın olduğu tepe civarında böler.
3. $s_n - f$ fonksiyonunun Lipschitz sabiti $\sum_{k \le n} 1/k + \pi/2$'dir. Program $n = 2, 5, 10$ için $0.3949341$, $0.1813230$ ve $0.0951663$ değerlerini, sırasıyla $73$, $161$ ve $293$ değerle bulur. Bu sayılar, @ex:nsp-cosine-series örneğinin öngördüğü gibi $t_n$ kuyruklarına eşittir.
:::

::: solution exr:nsp-absolute-series
1. $n_1$'i $\varepsilon = \tfrac12$ ile Cauchy koşulundan seçin, sonra her $n_{j+1} > n_j$'yi $\varepsilon = 2^{-(j+1)}$ ile seçin.
2. Madde 1'e göre $\lVert x_{n_{j+1}} - x_{n_j} \rVert < 2^{-j}$, dolayısıyla seri mutlak yakınsar ve varsayım gereğince yakınsar. Kısmi toplamları $x_{n_{j+1}} - x_{n_1}$'dir, yani $(x_{n_j})$ yakınsar.
3. Yakınsak bir alt dizisi olan bir Cauchy dizisi, @prop:cmpl-cauchy-bounded gereğince aynı limite yakınsar.
4. $\ell^1$ içinde $\sum \lVert x^{(j)} \rVert_1 = S$ sonlu olsun. Her $k$ için $\sum_j |x^{(j)}_k| \le S$, dolayısıyla $y_k = \sum_j x^{(j)}_k$ toplamı vardır. Her $K$ için $\sum_{k \le K} |y_k - \sum_{j \le n} x^{(j)}_k| \le \sum_{j > n} \lVert x^{(j)} \rVert_1$. $K \to \infty$ yapın: o zaman $y \in \ell^1$ ve kısmi toplamlar $y$'ye yakınsar.
:::

::: solution exr:nsp-norms-induction
1. $Y$ üzerinde koordinatlar, $n - 1$ boyutlu $\lVert \cdot \rVert_1$ normunu verir. Varsayım gereğince bu norm, $Y$ üzerinde $\lVert \cdot \rVert$ normuna denktir, dolayısıyla $Y$, $\mathbb{R}^{n-1}$ gibi tamdır. Tam bir alt uzay, @thm:cmpl-closed-subspace gereğince kapalıdır.
2. $\delta = 0$ ise $Y$'nin noktaları $e_n$'e istenildiği kadar yaklaşır ve $e_n$ kapalı $Y$ kümesinin içinde olur, bu yanlıştır. $c \ne 0$ için $\lVert y + c e_n \rVert = |c| \, \lVert e_n - (-y/c) \rVert \ge |c| \delta$.
3. $x = y + c e_n$ olsun. Madde 2'ye göre $|c| \le \lVert x \rVert/\delta$, dolayısıyla $\lVert y \rVert \le \lVert x \rVert + |c| \, \lVert e_n \rVert \le (1 + \lVert e_n \rVert/\delta) \lVert x \rVert$. Varsayım, $\lVert y \rVert \ge a' \lVert y \rVert_1$ olacak şekilde bir $a' > 0$ verir. Yani $\lVert x \rVert_1 = \lVert y \rVert_1 + |c| \le \big( (1 + \lVert e_n \rVert/\delta)/a' + 1/\delta \big) \lVert x \rVert$.
:::

::: solution exr:nsp-dual-c0
1. Seri mutlak yakınsar ve $|\varphi_a(x)| \le \sum |a_k| |x_k| \le \lVert a \rVert_1 \lVert x \rVert_\infty$. Diğer sınır için, $a_1, \dots, a_n$ sayılarının işaretlerinden oluşan ve ardından sıfırlar gelen $s$ dizisi için $\lVert s \rVert_\infty \le 1$ ve $\varphi_a(s) = \sum_{k \le n} |a_k|$.
2. Aynı $s$ ile $\varphi(s) = \sum_{k \le n} \pm a_k = \sum_{k \le n} |a_k| \le \lVert \varphi \rVert$. $n \to \infty$ yapın: o zaman $a \in \ell^1$ ve $\lVert a \rVert_1 \le \lVert \varphi \rVert$.
3. $\varphi$ ve $\varphi_a$ dönüşümleri her $e_k$ üzerinde, doğrusallık gereğince de $c_{00}$ üzerinde aynıdır. İkisi de süreklidir ve $c_{00}$, @exr:nsp-c0-closed gereğince $c_0$ içinde yoğundur. Yani $c_0$ üzerinde aynıdırlar.
:::

::: solution exr:nsp-riesz-best
1. $d$ uzaklık olsun ve $\lVert v - y_n \rVert \to d$ olacak şekilde $y_n \in Y$ alın. $y_n$ dizisi sınırlıdır ve $Y$'nin kapalı yuvarları @cor:nsp-finite-dim gereğince kompakttır. Bir alt dizi bir $y_0 \in Y$ noktasına yakınsar ve $\lVert v - y_0 \rVert = d$. O zaman Riesz lemmasının ispatı, $\lVert v - y_0 \rVert = d$ ile $\lVert x - y \rVert \ge 1$ verir.
2. $Y$ kümesi, sürekli bir dönüşüm altında $\{ 0 \}$'ın ters görüntüsüdür, dolayısıyla kapalıdır. $y \in Y$ için $|\varphi(x)| = |\varphi(x - y)| \le \lVert \varphi \rVert \, \lVert x - y \rVert$, dolayısıyla uzaklık en az $|\varphi(x)|/\lVert \varphi \rVert$'dir. Tersine, $\lVert z \rVert \le 1$ ve $\varphi(z) > \lVert \varphi \rVert - \varepsilon$ olacak şekilde bir $z$ alın. O zaman $y = x - (\varphi(x)/\varphi(z)) z$, $Y$ içindedir ve $\lVert x - y \rVert \le |\varphi(x)|/(\lVert \varphi \rVert - \varepsilon)$.
3. @exr:nsp-dual-c0 gereğince $\lVert \varphi \rVert = \sum 2^{-k} = 1$. $\lVert x \rVert_\infty = 1$ olan bir $x \in c_0$ alın. O zaman büyük $k$ için $|x_k| < 1$, dolayısıyla $|\varphi(x)| \le \sum 2^{-k} |x_k| < 1$. Madde 2'ye göre $x$'in $Y$'ye uzaklığı $1$'den küçüktür.
:::

::: solution exr:nsp-power-series-trace
1. $\varepsilon > 0$ olsun ve $m, n \ge N$ ve $x \in (a, b)$ için $|f_n(x) - f_m(x)| < \varepsilon$ olacak şekilde $N$ alın. $x = a$ noktasında $f_n - f_m$ fonksiyonu, $(a, b)$ içindeki noktalardaki değerlerinin limitidir, dolayısıyla $|f_n(a) - f_m(a)| \le \varepsilon$. Aynısı $b$ için de geçerlidir.
2. Kısmi toplamlar polinomdur, dolayısıyla madde 1 bunların $[-1, 1]$ üzerinde düzgün Cauchy olduğunu gösterir. @prop:nsp-uniformly-cauchy gereğince $[-1, 1]$ üzerinde düzgün yakınsarlar. Özellikle seri $1$ ve $-1$ noktalarında yakınsar.
3. $\sum 1/n$ serisi ıraksar, dolayısıyla madde 2'ye göre $\sum x^n/n$ serisi $(-1, 1)$ üzerinde düzgün yakınsayamaz. $[0, 1]$ üzerinde madde 1 aynısını $[0, 1)$ için gösterir. $\sum (-1)^n x^n/n$ ve $0 \le x \le 1$ için terimler büyüklükçe azalır ve @thm:alternating-series-test, $n$ terimden sonraki kuyruğu $x^{n+1}/(n + 1) \le 1/(n + 1)$ ile sınırlar.
:::

::: solution exr:nsp-parallelogram
1. $\langle x \pm y, x \pm y \rangle$ ifadesini açın ve iki sonucu toplayın.
2. $\ell^1$ içinde $\lVert e_1 + e_2 \rVert^2 + \lVert e_1 - e_2 \rVert^2 = 8$ ve $2 \lVert e_1 \rVert^2 + 2 \lVert e_2 \rVert^2 = 4$. $\ell^\infty$ içinde sol taraf $2$, sağ taraf $4$'tür. $C[0, 1]$ içinde, sup normları $1$ olan $f$ ve $g$ alın; $f$, $[\tfrac12, 1]$ üzerinde $0$, $g$ ise $[0, \tfrac12]$ üzerinde $0$ olsun. O zaman $\lVert f \pm g \rVert_\infty = 1$ ve iki taraf $2$ ve $4$'tür.
3. Form $\tfrac14 \lVert 2x \rVert^2 = \lVert x \rVert^2$ verir. $\lVert x - y \rVert = \lVert y - x \rVert$ olduğundan simetriktir.
4. $(x + y, z)$ için yasa $\lVert x + z + y \rVert^2 + \lVert x - z + y \rVert^2 = 2 \lVert x + y \rVert^2 + 2 \lVert z \rVert^2$ verir. $(x - y, z)$ için yasa, $y$ yerine $-y$ ile aynısını verir. İkinci denklemi birinciden çıkarın. Sol taraf $4 \langle x + z, y \rangle + 4 \langle x - z, y \rangle$ olur, sağ taraf $8 \langle x, y \rangle$ olur. $z = x$ ile $\langle 2x, y \rangle = 2 \langle x, y \rangle$ elde edilir, çünkü $\langle 0, y \rangle = 0$. Şimdi $u = x + z$ ve $u' = x - z$ koyun. O zaman $\langle u, y \rangle + \langle u', y \rangle = 2 \langle (u + u')/2, y \rangle = \langle u + u', y \rangle$.
5. Toplamsallık, pozitif tam sayılar için iddiayı verir ve tanım gereğince $\langle -x, y \rangle = -\langle x, y \rangle$. $c = p/q$ için $q \langle c x, y \rangle = \langle p x, y \rangle = p \langle x, y \rangle$. $\langle cx, y \rangle = c \langle x, y \rangle$ eşitliğinin iki tarafı da $c$'ye göre süreklidir, çünkü norm süreklidir. Rasyonel sayılar $\mathbb{R}$ içinde yoğundur, dolayısıyla iddia gerçek $c$ için de geçerlidir.
:::

::: solution exr:nsp-riesz-compact
1. $N$ kümesi, sürekli doğrusal $I - T$ dönüşümü altında $\{ 0 \}$'ın ters görüntüsüdür, dolayısıyla kapalı bir alt uzaydır.
2. $x \in N$ ve $\lVert x \rVert \le 1$ ise $x = Tx$, birim yuvarın görüntüsü içindedir. Yani $N$'nin kapalı birim yuvarı, kompakt bir kümenin kapalı alt kümesidir ve kompakttır.
3. @cor:nsp-compact-ball, $N$ normlu uzayına uygulanırsa $N$ sonlu boyutludur.
4. Birim dönüşüm birim yuvarı kendisine gönderir. Kapalı birim yuvar, @cor:nsp-compact-ball gereğince yalnızca sonlu boyutta kompakttır.
:::
