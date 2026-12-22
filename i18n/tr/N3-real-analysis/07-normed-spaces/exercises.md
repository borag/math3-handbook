---
title: Alıştırmalar
source: content/N3-real-analysis/07-normed-spaces/exercises.md
source_hash: "eb7e18d4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:nsp-norms-practice {level=1}
1. $[0, 1]$ üzerinde $f(x) = x^3 - x$ ve $f(x) = \sin(\pi x)$ için $\lVert f \rVert_\infty$, $\lVert f \rVert_1$ ve $\lVert f \rVert_{C^1}$ değerlerini bulun.
2. $x_k = 2^{-k}$, $k \ge 1$ dizisi için $\lVert x \rVert_1$, $\lVert x \rVert_2$ ve $\lVert x \rVert_\infty$ değerlerini bulun.
3. $x_k = k^{-p}$ dizisi hangi gerçek $p$ değerleri için $\ell^1$ içinde, $\ell^2$ içinde, $\ell^\infty$ içinde ve $c_0$ içinde yer alır?
:::

::: exercise exr:nsp-uniform-or-not {level=1}
$f_n$ dizisinin verilen küme üzerinde düzgün yakınsayıp yakınsamadığına karar verin ve noktasal limiti bulun.

1. $[0, 1]$ üzerinde ve $\mathbb{R}$ üzerinde $f_n(x) = x/n$.
2. $[0, 1]$ üzerinde ve $[1, 2]$ üzerinde $f_n(x) = nx/(1 + n^2 x^2)$.
3. $\mathbb{R}$ üzerinde $f_n(x) = \sqrt{x^2 + 1/n^2}$.
4. $[0, 2\pi]$ üzerinde $\gamma_n(t) = (\cos t, \sin t) + \tfrac1n (\cos nt, \sin nt)$, $d_2$ ile $\mathbb{R}^2$ içine giden dönüşümler olarak.
:::

::: exercise exr:nsp-matrix-norms {level=1}
$A$, satırları $(2, -1)$ ve $(1, 3)$ olan matris olsun.

1. @ex:nsp-operators yardımıyla, $\mathbb{R}^2$ üzerindeki $\lVert \cdot \rVert_\infty$ normu için $\lVert A \rVert$ değerini bulun.
2. İki tarafta da $\lVert \cdot \rVert_1$ normu alındığında bir matrisin normunun en büyük sütun toplamı $\max_j \sum_i |a_{ij}|$ olduğunu gösterin. Bu norm için $\lVert A \rVert$ değerini bulun.
3. Her iki norm için $\lVert A^2 \rVert \le \lVert A \rVert^2$ olduğunu gösterin ve iki tarafı karşılaştırın.
:::

::: exercise exr:nsp-integral-operator-norm {level=2}
$k$, $[a, b]^2$ üzerinde sürekli olsun ve $T$, $C[a, b]$ üzerinde @sec:nsp-operators içindeki integral operatörü olsun.

1. $k \ge 0$ ise $\lVert T \rVert = \max_x \int_a^b k(x, y) \, dy$ olduğunu gösterin. $f = 1$ alın.
2. $[0, 1]^2$ üzerinde $k(x, y) = x - y$ için $\lVert T \rVert$ değerini bulun.
3. Genel durumda $x_0$, $\int_a^b |k(x, y)| \, dy$ ifadesinin en büyük olduğu bir nokta olsun ve $f_\varepsilon(y) = k(x_0, y)/(|k(x_0, y)| + \varepsilon)$ olsun. $Tf_\varepsilon(x_0) \ge \int_a^b |k(x_0, y)| \, dy - \varepsilon (b - a)$ olduğunu gösterin ve $\lVert T \rVert = \max_x \int_a^b |k(x, y)| \, dy$ sonucunu çıkarın.
:::

::: exercise exr:nsp-c0-closed {level=2}
1. $c_0$ kümesinin $\ell^\infty$ uzayının kapalı bir alt uzayı olduğunu gösterin. Yani $c_0$ bir Banach uzayıdır.
2. $c_{00}$ kümesinin $c_0$ içinde yoğun olduğunu gösterin: her $x \in c_0$, $c_{00}$ içindeki dizilerin limitidir.
3. $c_{00}$ kümesinin $\ell^\infty$ içindeki kapanışının $c_0$ olduğunu gösterin. $(1, 1, 1, \dots)$ dizisinin $c_0$ kümesine uzaklığını bulun.
:::

::: exercise exr:nsp-dini-fails {level=2}
Dini teoreminin (@prop:nsp-dini) dört varsayımı vardır: $K$ kompakttır, $f_n$ fonksiyonları süreklidir, dizi monotondur ve limit süreklidir. Her varsayım için, o varsayımın bozulduğu, diğer üçünün sağlandığı ve yakınsamanın düzgün olmadığı bir örnek verin.
:::

::: exercise exr:nsp-polynomials-incomplete {level=2}
$P$, $[0, 1]$ üzerindeki polinomların uzayı olsun ve sup normu ile donatılsın.

1. $p_n(x) = \sum_{k \le n} x^k/k!$ Taylor polinomlarının, $P$ içinde limiti olmayan bir Cauchy dizisi oluşturduğunu gösterin.
2. Her $n$ için, derecesi en çok $n$ olan polinomların $C[0, 1]$ içinde kapalı bir alt uzay oluşturduğunu gösterin.
3. $p \mapsto p(2)$ dönüşümünün $P$ üzerinde doğrusal olduğunu ve sınırlı olmadığını gösterin.
:::

::: exercise exr:nsp-power-series-uniform {level=2}
1. $\sum_{n \ge 1} x^n/n^2$ serisinin $[-1, 1]$ üzerinde düzgün yakınsadığını ve toplamının orada sürekli olduğunu gösterin.
2. $\sum_{n \ge 1} x^{n-1}/n$ türev serisinin her $r < 1$ için $[-r, r]$ üzerinde düzgün yakınsadığını gösterin.
3. Madde 1'deki $f$ toplamının $(-1, 1)$ üzerinde türevlenebilir olduğunu ve $f'(x) = \sum_{n \ge 1} x^{n-1}/n$ olduğunu çıkarın.
:::

::: exercise exr:nsp-volterra {level=2}
$V$, $C[0, 1]$ üzerinde $(Vf)(x) = \int_0^x f(t) \, dt$ ile tanımlı doğrusal dönüşüm olsun.

1. $|V^k f(x)| \le \lVert f \rVert_\infty \, x^k/k!$ olduğunu gösterin ve $\lVert V^k \rVert \le 1/k!$ sonucunu çıkarın.
2. $|\lambda| \ge 1$ için $\lVert \lambda V \rVert \ge 1$ olmasına rağmen, $S = \sum_k \lambda^k V^k$ serisinin her gerçek $\lambda$ için $L(C[0, 1])$ içinde yakınsadığını gösterin.
3. $(I - \lambda V) S = S (I - \lambda V) = I$ olduğunu gösterin; burada $I$ birim dönüşümdür. Yani $f - \lambda V f = g$ denkleminin $C[0, 1]$ içinde tek bir $f = Sg$ çözümü vardır.
4. $g = 1$ için $f$ fonksiyonunu bulun.
:::

::: exercise exr:nsp-lean {level=2 lean=true}
Bu olguları Mathlib ile Lean 4 içinde ifade edin ve her birini kütüphanenin bir lemmasıyla ispatlayın. Mathlib sınırlı doğrusal dönüşümler için `E →L[ℝ] F` yazar ve bunlara sürekli doğrusal dönüşümler der; operatör normu için `‖T‖` yazar.

1. $\lVert Tx \rVert \le \lVert T \rVert \, \lVert x \rVert$ sınırı.
2. Her $x$ için $\lVert Tx \rVert \le M \lVert x \rVert$ ve $M \ge 0$ ise $\lVert T \rVert \le M$.
3. @thm:nsp-bounded-continuous içindeki $\lVert ST \rVert \le \lVert S \rVert \, \lVert T \rVert$ sınırı.
4. Bir Banach uzayında mutlak yakınsak bir seri yakınsar (@thm:nsp-absolute-series).
:::

::: lean exr:nsp-lean
:::

::: exercise exr:nsp-certified-sup-compute {level=2 compute=true}
1. @alg:nsp-certified-sup için bir program yazın. Programı $[0, 1]$ üzerinde $x^n (1 - x)$ fonksiyonunda, Lipschitz sabiti $2n + 1$ ile kontrol edin; bu fonksiyonun maksimumu $n^n/(n + 1)^{n+1}$ değeridir.
2. Bir hücreyi yalnızca sınırı o ana kadarki en iyi değeri $\tau$ toleransından fazla aşıyorsa bölen uyarlanabilir bir sürüm yazın. $n = 20$ ve $\tau = 10^{-6}$ için iki sürümün gerek duyduğu $f$ değeri sayılarını karşılaştırın.
3. Programı kullanarak @ex:nsp-cosine-series içindeki seri için ve $n = 2, 5, 10$ değerlerinde $\lVert s_n - f \rVert_\infty$ değerini bulun. $t_n$ kuyruğuyla karşılaştırın.
:::

::: exercise exr:nsp-absolute-series {level=3}
@thm:nsp-absolute-series içindeki teoremin karşıtını ispatlayın. $V$, her mutlak yakınsak serinin yakınsadığı bir normlu uzay olsun ve $(x_n)$, $V$ içinde bir Cauchy dizisi olsun.

1. Her $m \ge n_j$ için $\lVert x_m - x_{n_j} \rVert < 2^{-j}$ olacak biçimde $n_1 < n_2 < \dots$ seçin.
2. $\sum_j (x_{n_{j+1}} - x_{n_j})$ serisinin mutlak yakınsadığını gösterin ve $(x_{n_j})$ alt dizisinin yakınsadığını çıkarın.
3. @prop:cmpl-cauchy-bounded yardımıyla $(x_n)$ dizisinin yakınsadığı sonucuna varın.
4. Bu sonucu kullanarak $\ell^1$ uzayının tam olduğunun ikinci bir ispatını verin.
:::

::: exercise exr:nsp-norms-induction {level=3}
Bu alıştırma @prop:nsp-norms-equivalent önermesini kompaktlık kullanmadan, boyut üzerinden tümevarımla ispatlar. $\lVert \cdot \rVert$, $e_1, \dots, e_n$ tabanlı bir $V$ uzayında bir norm olsun ve iddianın $n - 1$ boyutunda geçerli olduğunu varsayın.

1. $Y$, $e_1, \dots, e_{n-1}$ vektörlerinin toplamlarından oluşan alt uzay olsun. $Y$ uzayının $\lVert \cdot \rVert$ normu ile tam olduğunu ve dolayısıyla $V$ içinde kapalı olduğunu gösterin.
2. $\delta$, $e_n$ vektörünün $Y$ kümesine uzaklığı olsun. $\delta > 0$ olduğunu ve $y \in Y$ ile $c \in \mathbb{R}$ için $\lVert y + c e_n \rVert \ge |c| \delta$ olduğunu gösterin.
3. $\lVert y \rVert \le (1 + \lVert e_n \rVert/\delta) \lVert y + c e_n \rVert$ sonucunu çıkarın ve $\lVert x \rVert \ge a \lVert x \rVert_1$ ispatını tamamlayın.
:::

::: exercise exr:nsp-dual-c0 {level=3}
Bir $V \to \mathbb{R}$ sınırlı doğrusal dönüşümüne sınırlı doğrusal fonksiyonel denir. $e_k$, $k$ numaralı yerinde $1$, başka yerlerde $0$ olan dizi olsun.

1. $a \in \ell^1$ için $x \in c_0$ olmak üzere $\varphi_a(x) = \sum_k a_k x_k$ olsun. $\varphi_a$ dönüşümünün $c_0$ üzerinde $\lVert \varphi_a \rVert = \lVert a \rVert_1$ olan sınırlı bir doğrusal fonksiyonel olduğunu gösterin.
2. $\varphi$, $c_0$ üzerinde sınırlı bir doğrusal fonksiyonel olsun ve $a_k = \varphi(e_k)$ olsun. $\varphi$ fonksiyonelini, $a_1, \dots, a_n$ sayılarının işaretlerinden oluşan $(\pm 1, \dots, \pm 1, 0, 0, \dots)$ dizisinde deneyin ve $\sum_k |a_k| \le \lVert \varphi \rVert$ olduğunu gösterin.
3. $\varphi = \varphi_a$ olduğunu gösterin. @exr:nsp-c0-closed alıştırmasını ve $\varphi$ fonksiyonelinin sürekliliğini kullanın.
:::

::: exercise exr:nsp-riesz-best {level=3}
1. $Y$, bir $V$ normlu uzayının sonlu boyutlu bir alt uzayı olsun ve $v \in V$ olsun. $\lVert v - y_0 \rVert = \inf_{y \in Y} \lVert v - y \rVert$ eşitliğini sağlayan bir $y_0 \in Y$ bulunduğunu gösterin. $Y$ sonlu boyutlu ve $Y \ne V$ ise Riesz lemmasının $\theta = 1$ ile geçerli olduğunu çıkarın.
2. $\varphi$, $V$ üzerinde $\varphi \ne 0$ olan sınırlı bir doğrusal fonksiyonel olsun ve $Y = \{ x : \varphi(x) = 0 \}$ olsun. $Y$ kümesinin kapalı olduğunu ve $x$ noktasının $Y$ kümesine uzaklığının $|\varphi(x)|/\lVert \varphi \rVert$ olduğunu gösterin.
3. $c_0$ üzerinde $\varphi(x) = \sum_k 2^{-k} x_k$ olsun. @exr:nsp-dual-c0 alıştırmasını ve madde 2'yi kullanarak, $\lVert x \rVert_\infty = 1$ olan hiçbir $x \in c_0$ noktasının $Y$ kümesine uzaklığının $1$ olmadığını gösterin. Yani Riesz lemması $\theta = 1$ ile bozulur.
:::

::: exercise exr:nsp-power-series-trace {level=3}
1. $f_n$ fonksiyonları $[a, b]$ üzerinde sürekli olsun ve $(f_n)$ dizisi $(a, b)$ üzerinde düzgün Cauchy olsun. $(f_n)$ dizisinin $[a, b]$ üzerinde düzgün Cauchy olduğunu gösterin.
2. $\sum a_n x^n$ serisi $(-1, 1)$ üzerinde düzgün yakınsasın. $\sum a_n$ ve $\sum (-1)^n a_n$ serilerinin yakınsadığını ve serinin $[-1, 1]$ üzerinde düzgün yakınsadığını gösterin.
3. $\sum x^n/n$ serisinin $[0, 1)$ üzerinde düzgün yakınsamadığını, $\sum (-1)^n x^n/n$ serisinin ise $[0, 1]$ üzerinde düzgün yakınsadığını gösterin.
:::

::: exercise exr:nsp-parallelogram {level=4 source=jordanvonneumann1935}
Bir norm, $x \ne 0$ için $\langle x, x \rangle > 0$ olan simetrik bir çift doğrusal form $\langle \cdot, \cdot \rangle$ ile $\lVert x \rVert^2 = \langle x, x \rangle$ sağlanıyorsa bir iç çarpımdan gelir. Jordan ve von Neumann 1935'te bunun ancak ve ancak norm şu paralelkenar yasasını sağlıyorsa geçerli olduğunu ispatladı:
$$ \lVert x + y \rVert^2 + \lVert x - y \rVert^2 = 2 \lVert x \rVert^2 + 2 \lVert y \rVert^2 . $$

1. Bir iç çarpımdan gelen bir normun bu kuralı sağladığını gösterin.
2. $\ell^1$, $\ell^\infty$ ve $C[0, 1]$ normlarının bu kuralı sağlamadığını gösterin. $e_1$ ve $e_2$ vektörlerini ve destekleri ayrık iki fonksiyonu deneyin.
3. Kural geçerli olsun ve $\langle x, y \rangle = \tfrac14 \big( \lVert x + y \rVert^2 - \lVert x - y \rVert^2 \big)$ alın. $\langle x, x \rangle = \lVert x \rVert^2$ olduğunu ve formun simetrik olduğunu gösterin.
4. Kuralı $(x + y, z)$ ve $(x - y, z)$ çiftlerine uygulayın, taraf tarafa çıkarın ve $\langle x + z, y \rangle + \langle x - z, y \rangle = 2 \langle x, y \rangle$ olduğunu gösterin. $\langle x + x', y \rangle = \langle x, y \rangle + \langle x', y \rangle$ sonucunu çıkarın.
5. $\langle c x, y \rangle = c \langle x, y \rangle$ eşitliğini önce tam sayı $c$ için, sonra rasyonel $c$ için, sonra süreklilikle gerçek $c$ için çıkarın.
:::

::: exercise exr:nsp-riesz-compact {level=4 source=riesz1918}
Riesz lemmasını 1918'de, $T$ birim yuvarı bir kompakt kümeye gönderdiğinde $C[a, b]$ içindeki $x - Tx = y$ denklemlerini incelemek için ispatladı. $V$ bir normlu uzay ve $T \in L(V)$ olsun ve $T(\{ x : \lVert x \rVert \le 1 \})$ kümesinin kapanışı kompakt olsun.

1. $N = \{ x : Tx = x \}$ kümesinin $V$ içinde kapalı bir alt uzay olduğunu gösterin.
2. $N$ kümesinin kapalı birim yuvarının, birim yuvarın $T$ altındaki görüntüsünün kapanışı içinde yer aldığını ve kompakt olduğunu gösterin.
3. $N$ uzayının sonlu boyutlu olduğunu çıkarın.
4. Sonsuz boyutlu bir normlu uzayda birim dönüşümün birim yuvarı bir kompakt kümeye göndermediğini gösterin.
:::
