---
title: Dahlquist denklik teoremi
source: content/C1-numerical-analysis/11-multistep-methods/05-lmm-equivalence.md
source_hash: "80f56f54"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir yöntem için artık iki koşulumuz var: yerel hatayı küçük tutan tutarlılık ve indirgeme bağıntısının hataları büyütmesini engelleyen sıfır kararlılık. Bu kısım, ikisinin birlikte tam olarak yakınsamanın gerektirdiği koşullar olduğunu ispatlar.

## Çok adımlı bir yöntemin yakınsaması

Çok adımlı bir yöntem $y_0, \dots, y_{k - 1}$ başlangıç değerlerine ihtiyaç duyar ve bunlar başka bir yöntemden gelir. Bu yüzden yakınsama, bu değerlerdeki $h \to 0$ iken sıfıra yakınsayan hatalara izin vermelidir. $\mathbb{R}^{d}$ üzerinde $\lvert \cdot \rvert$ maksimum normunu kullanırız ve $h$'yi, kapalı bir yöntemin denkleminin tek bir çözümü olacak kadar küçük alırız: $h \lvert \beta_k \rvert L < 1$.

::: definition def:lmm-convergent (Yakınsak çok adımlı yöntem)
Şu koşul sağlanıyorsa @eq:lmm-method yöntemine [[convergent-method|yakınsak]] denir: $f$ fonksiyonu sürekli olan ve $y$'ye göre Lipschitz koşulunu sağlayan, $[t_0, T]$ üzerindeki her @eq:osm-ivp başlangıç değer problemi için ve
$$ \max_{0 \le j < k} \lvert y(t_j) - y_j \rvert \to 0 \qquad (h \to 0) , $$
koşulunu sağlayan bütün başlangıç değerleri için hesaplanan değerler, $h \to 0$ iken $\max_{t_n \le T} \lvert y(t_n) - y_n \rvert \to 0$ koşulunu sağlar.
:::

::: lean def:lmm-convergent
:::

Sıradaki teorem **Dahlquist denklik teoremi**dir (Dahlquist's equivalence theorem) [@dahlquist1956]. İspatının planı @fig:lmm-equivalence içindeki resimdedir.

::: theorem thm:lmm-equivalence (Dahlquist denklik teoremi) {lean="none: the proof is long: it needs the bounded powers of the companion matrix and a discrete Gronwall bound"}
Doğrusal çok adımlı bir yöntem ancak ve ancak tutarlı ve sıfır kararlı ise yakınsaktır.
:::

::: figure fig:lmm-equivalence {fig=c1-lmm-equivalence width=0.85}
@thm:lmm-equivalence ispatının yapısı. Düz oklar yeterlilik kısmıdır. Yöntem $k$ değer üzerinde tek adımlı bir dönüşüme dönüşür, eşlik matrisinin uygun bir normda normu en çok 1'dir ve ayrık Gronwall lemması yerel hataları toplar. Kesikli oklar gerekliliğin kısımlarıdır ve her biri basit bir denklem üzerinde ispatlanır.
:::

## Gerekliliğin ispatı

Yöntem yakınsak olsun. $t_0 = 0$ ve $T = 1$ alabiliriz.

*Sıfır kararlılık.* $\rho$ polinomunun $\lvert \zeta \rvert > 1$ olan bir $\zeta$ köküne ya da $\lvert \zeta \rvert = 1$ olan katlı bir köküne sahip olduğunu varsayalım. İlk durumda $x_n = \zeta^{n}$, ikinci durumda $x_n = n \zeta^{n}$ olsun. @thm:lmm-difference-equation gereğince $\sum_j \alpha_j x_{n + j} = 0$ olur. $\mathbb{R}^{2}$ içinde $y' = 0$, $y(0) = 0$ problemini alın; çözümü $y = 0$'dır. $\mathbb{R}^{2}$ ile $\mathbb{C}$'yi özdeşleştirin. Yöntemin katsayıları gerçektir ve $f = 0$'dır, bu yüzden yöntem karmaşık sayılara $\mathbb{R}^{2}$ vektörlerine etki ettiği gibi etki eder ve $y_n = \sqrt{h} \, x_n$ dizisi, $j < k$ için $y_j = \sqrt{h} \, x_j$ başlangıç değerlerinden yöntemin hesapladığı dizidir. Bu değerler $h \to 0$ iken 0'a yakınsar. $h = 1/N$ olsun. $t_N = 1$ noktasında ilk durumda $\lvert y_N \rvert = \lvert \zeta \rvert^{N} / \sqrt{N}$, ikinci durumda $\lvert y_N \rvert = \sqrt{N}$ olur ve ikisi de sonsuza gider. Bu, yakınsamayla çelişir. Demek ki yöntem sıfır kararlıdır.

*Tutarlılık.* $y' = 0$, $y(0) = 1$ problemini ve $y_j = 1$ kesin başlangıç değerlerini alın. O zaman yöntem her $h$ için $y_k = -\sum_{j < k} \alpha_j = 1 - \rho(1)$ verir. $h \to 0$ iken $y_k \to 1$ olduğundan $\rho(1) = 0$ bulunur. Şimdi çözümü $y = t$ olan $y' = 1$, $y(0) = 0$ problemini alın. İspatın ilk kısmı gereğince 1, $\rho$'nun basit bir köküdür, bu yüzden $\rho'(1) \ne 0$ olur. $K = \sigma(1)/\rho'(1)$ ve $y_n = n h K$ olsun. O zaman
$$ \sum_j \alpha_j (n + j) h K = h K \big( n \rho(1) + \rho'(1) \big) = h \sigma(1) = h \sum_j \beta_j \cdot 1 , $$
yani bu $y_n$ değerleri, 0'a yakınsayan $y_j = jhK$ başlangıç değerlerinden yöntemin hesapladığı değerlerdir. $t_N = 1$ noktasında yöntem $y_N = K$ verir ve yakınsama $K = 1$ verir, yani $\rho'(1) = \sigma(1)$ olur. $\square$

## Yeterliliğin ispatı

Yöntem tutarlı ve sıfır kararlı olsun ve $f$ fonksiyonu $L$ sabitiyle Lipschitz koşulunu sağlasın. $e_n = y(t_n) - y_n$ olsun. Çözüm yöntemi $\tau_{n + k}$ kadar bir sapmayla sağlar, hesaplanan değerler ise kesin olarak sağlar. Fark şudur:
$$ \sum_{j = 0}^{k} \alpha_j e_{n + j} = h \sum_{j = 0}^{k} \beta_j \delta_{n + j} + \tau_{n + k} , \qquad \delta_m = f(t_m, y(t_m)) - f(t_m, y_m) , $$ {#eq:lmm-error-equation}
ve $\lvert \delta_m \rvert \le L \lvert e_m \rvert$ olur. Bu, hatalar için sağ tarafı küçük olan doğrusal bir fark denklemidir. $k$ hatayı üst üste dizin: $E_n = (e_n, \dots, e_{n + k - 1})$, $\mathbb{C}^{d}$ içinde $k$ bloktan oluşan bir vektör. $\alpha_k = 1$ olduğundan @eq:lmm-error-equation şunu söyler:
$$ E_{n + 1} = \mathcal{A} E_n + (0, \dots, 0, \psi_n) , \qquad \psi_n = h \sum_{j = 0}^{k} \beta_j \delta_{n + j} + \tau_{n + k} , $$
burada $\mathcal{A}$, @eq:lmm-companion matrisini bloklara uygular: $\mathcal{A} E$ vektörünün $i$. bloğu $\sum_l A_{il} E_l$ olur. Bu biçimde çok adımlı yöntem, Bölüm 10'daki gibi $k$ değer üzerinde tek adımlı bir yöntemdir.

@lem:lmm-companion-norm gereğince $B = S^{-1} A S$ ve $\lVert B \rVert_\infty \le 1$ olan bir $S$ vardır. $E_1, \dots, E_k$ bloklarına sahip $E$ için $W_i = \sum_l (S^{-1})_{il} E_l$ ve $\lVert E \rVert = \max_i \lvert W_i \rvert$ olsun. Bu bir normdur ve $\mathcal{A} E$ vektörünün blokları $W$'ye $\sum_l B_{il} W_l$ yeni bloklarını verir. Böylece
$$ \lVert \mathcal{A} E \rVert = \max_i \Big\lvert \sum_l B_{il} W_l \Big\rvert \le \max_i \sum_l \lvert B_{il} \rvert \, \lVert E \rVert \le \lVert E \rVert . $$
Bu norm $\max_i \lvert E_i \rvert$ ile denktir: yalnızca $S$'ye bağlı olan ve $c_1 \max_i \lvert E_i \rvert \le \lVert E \rVert \le c_2 \max_i \lvert E_i \rvert$ koşulunu sağlayan $c_1, c_2 > 0$ sayıları vardır.

$a_n = \lVert E_n \rVert$ ve $b = \max_j \lvert \beta_j \rvert$ olsun. O zaman $a_{n + 1} \le a_n + c_2 \lvert \psi_n \rvert$ olur. $e_n, \dots, e_{n + k - 1}$ hataları $E_n$'nin blokları, $e_{n + k}$ ise $E_{n + 1}$'in bir bloğu olduğundan
$$ \lvert \psi_n \rvert \le h b L \big( k a_n + a_{n + 1} \big)/c_1 + \lvert \tau_{n + k} \rvert . $$
$\Lambda_0 = c_2 b L k / c_1$ ile bu, $(1 - h \Lambda_0) a_{n + 1} \le (1 + h \Lambda_0) a_n + c_2 \lvert \tau_{n + k} \rvert$ verir. $h \Lambda_0 \le \frac{1}{2}$ için $(1 + h \Lambda_0)/(1 - h \Lambda_0) \le 1 + 4 h \Lambda_0$ ve $1/(1 - h \Lambda_0) \le 2$ olduğundan şu eşitsizlik elde edilir:
$$ a_{n + 1} \le (1 + h \Lambda) a_n + 2 c_2 \max_m \lvert \tau_m \rvert , \qquad \Lambda = 4 \Lambda_0 . $$
Ayrık Gronwall lemması @eq:osm-gronwall, $t_n \le T$ için şunu verir:
$$ \lvert e_n \rvert \le \frac{a_n}{c_1} \le \frac{c_2}{c_1} e^{\Lambda (T - t_0)} \max_{j < k} \lvert e_j \rvert + \frac{2 c_2}{c_1 \Lambda} \big( e^{\Lambda (T - t_0)} - 1 \big) \max_m \frac{\lvert \tau_m \rvert}{h} . $$ {#eq:lmm-global-bound}
Birinci terim, başlangıç değerleri hakkındaki varsayım gereğince 0'a yakınsar. @prop:lmm-consistency gereğince $\lvert \tau_m \rvert / h \le c \, \omega(kh) \to 0$ olur. Demek ki yöntem yakınsar. $\square$

## Yakınsama mertebesi

@eq:lmm-global-bound sınırı yakınsamadan fazlasını verir. Yerel hatalar $O(h^{p + 1})$ ise bunların $(T - t_0)/h$ adım üzerindeki toplamı $O(h^{p})$ olur.

::: theorem thm:lmm-order-convergence (Yakınsama mertebesi) {lean="none: the proof is long: it needs the bounded powers of the companion matrix and a discrete Gronwall bound"}
@eq:lmm-method yöntemi sıfır kararlı ve $p \ge 1$ mertebesinden olsun, $y$ çözümü $C^{p + 1}[t_0, T]$ içinde olsun ve başlangıç değerleri $\max_{j < k} \lvert y(t_j) - y_j \rvert \le C_0 h^{p}$ koşulunu sağlasın. O zaman öyle $C$ ve $h_0 > 0$ vardır ki
$$ \max_{t_n \le T} \lvert y(t_n) - y_n \rvert \le C h^{p} \qquad (0 < h \le h_0) . $$
:::

::: proof
$y(t_n + jh)$ ifadesini $p$. mertebeye, $y'(t_n + jh)$ ifadesini $p - 1$. mertebeye kadar, Taylor teoreminin kalanıyla açın. $C_0 = \dots = C_p = 0$ olduğundan kalanlardan önceki bütün terimler sadeleşir ve $\lvert \tau_m \rvert \le C' h^{p + 1}$ olur; burada $C'$, $\max \lvert y^{(p + 1)} \rvert$ değerinin bir katıdır. Bunu ve $\max_j \lvert e_j \rvert \le C_0 h^{p}$ eşitsizliğini @eq:lmm-global-bound içine koyun.
:::

Demek ki $p$ mertebeli sıfır kararlı bir yöntemin global hatası, tek adımlı yöntemlerde olduğu gibi $O(h^{p})$'dir (@thm:osm-convergence) ve @fig:lmm-adams-errors içindeki resimde ölçülen eğimler açıklanmış olur. $c_2/c_1$ çarpanı $S$'nin koşul sayısıdır. $A$'nın kuvvetleri, @fig:lmm-companion-powers içindeki resimde görülen BDF6'da olduğu gibi büyükse bu çarpan büyüktür ve o zaman başlangıç hataları ve yerel hatalar oturmadan önce büyüyebilir.

::: pitfall pit:lmm-start-errors
Teorem, $O(h^{p})$ başlangıç hataları ister. $p$ mertebeli bir yöntem daha düşük doğrulukta değerlerle başlatılırsa yakınsar, ama yalnızca başlangıcın mertebesiyle yakınsar. @fig:lmm-adams-errors içindeki resimde başlangıç değerleri, aynı adım uzunluğuyla klasik Runge-Kutta yönteminden gelir ve bu, $p \le 4$ için yeterince doğrudur.
:::

::: check chk:lmm-equivalence
1. Sıfır kararlılığın gerekliliğinin ispatında başlangıç değerleri olarak neden $x_n$ değil de $\sqrt{h} \, x_n$ kullanılıyor?
2. Yeterliliğin ispatında sıfır kararlılık nerede, tutarlılık nerede kullanılıyor?
3. Mertebesi 3 olan sıfır kararlı bir yöntemin $h = 0.02$ ile global hatası $8 \cdot 10^{-6}$'dır. $h = 0.01$ ile hatayı kestirin.
:::
