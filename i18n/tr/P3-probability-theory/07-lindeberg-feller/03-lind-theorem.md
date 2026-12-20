---
title: Lindeberg-Feller teoremi
source: content/P3-probability-theory/07-lindeberg-feller/03-lind-theorem.md
source_hash: "55af79eb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölümün ana teoremi şudur: **Lindeberg-Feller teoremi** (Lindeberg-Feller theorem). Teoremin 1. maddesi Lindeberg'e [@lindeberg1922], 2. maddesi Feller'e [@feller1936] aittir. Teorem, her varyans payının $0$'a yakınsamasını isteyen Feller koşulu altında, merkezî limit teoreminin gerektirdiği koşulun tam da Lindeberg koşulu olduğunu söyler.

::: theorem thm:lind-lindeberg-feller (Lindeberg-Feller teoremi)
$(X_{n,k})$, satır toplamları $S_n$ olan bir üçgensel dizi olsun ve $Z$ standart normal olsun.

1. Dizi Lindeberg koşulunu sağlıyorsa $S_n \Rightarrow Z$ olur.
2. $\max_k \sigma_{n,k}^2 \to 0$ ve $S_n \Rightarrow Z$ ise dizi Lindeberg koşulunu sağlar.
:::

::: proof
$\varphi_{n,k}$, $X_{n,k}$'nin karakteristik fonksiyonu olsun. @prop:chf-sum gereğince $S_n$'nin karakteristik fonksiyonu $\prod_k \varphi_{n,k}$'dir. $t \in \mathbb{R}$ seçin ve sabitleyin.

Madde 1. $n = 2$ ile @prop:chf-taylor-bound gereğince $\lvert e^{iy} - 1 - iy + y^2/2 \rvert \le \min(\lvert y \rvert^3/6, y^2)$ olur. $y = tX_{n,k}$ koyun ve beklenen değeri alın. $\mathbb{E} X_{n,k} = 0$ olduğundan
$$ \Big\lvert \varphi_{n,k}(t) - \Big(1 - \frac{t^2 \sigma_{n,k}^2}{2}\Big) \Big\rvert \le \mathbb{E} \min\Big( \frac{\lvert t \rvert^3 \lvert X_{n,k} \rvert^3}{6}, \ t^2 X_{n,k}^2 \Big) . $$
$\varepsilon > 0$ seçin ve sabitleyin. $\lvert X_{n,k} \rvert \le \varepsilon$ olayında, yani $\lvert X_{n,k} \rvert^3 \le \varepsilon X_{n,k}^2$ olduğu yerde, birinci sınırı; bu olayın tümleyeninde ikinci sınırı kullanın. $k$ üzerinden toplam en çok şudur:
$$ \frac{\lvert t \rvert^3 \varepsilon}{6} \sum_k \sigma_{n,k}^2 + t^2 L_n(\varepsilon) = \frac{\lvert t \rvert^3 \varepsilon}{6} + t^2 L_n(\varepsilon) . $$ {#eq:lind-sum-bound}
@prop:lind-lyapunov-implies önermesinin 2. maddesi gereğince $m_n = \max_k \sigma_{n,k}^2 \to 0$ olur. $x_k = t^2 \sigma_{n,k}^2 / 2$ olsun. Büyük $n$ için her $x_k$, $[0, 1]$ aralığındadır. Bu yüzden $1 - x_k$ ve $\varphi_{n,k}(t)$ sayıları birim dairenin içindedir. @lem:chf-power-gap ve @eq:lind-sum-bound ile
$$ \Big\lvert \prod_k \varphi_{n,k}(t) - \prod_k (1 - x_k) \Big\rvert \le \frac{\lvert t \rvert^3 \varepsilon}{6} + t^2 L_n(\varepsilon) . $$
Sonra $1 - x_k$ ile $e^{-x_k}$ sayılarını karşılaştırın. $x \ge 0$ için $0 \le e^{-x} - 1 + x \le x^2/2$ olur. @lem:chf-power-gap yeniden uygulanırsa
$$ \Big\lvert \prod_k (1 - x_k) - \prod_k e^{-x_k} \Big\rvert \le \sum_k \frac{x_k^2}{2} \le \frac{\max_k x_k}{2} \sum_k x_k = \frac{t^2 m_n}{4} \cdot \frac{t^2}{2} \to 0 . $$
Son çarpım $e^{-\sum_k x_k} = e^{-t^2/2}$'dir. Hepsini birleştirince her $\varepsilon > 0$ için $\limsup_n \lvert \varphi_{S_n}(t) - e^{-t^2/2} \rvert \le \lvert t \rvert^3 \varepsilon / 6$ olur. Dolayısıyla $\varphi_{S_n}(t) \to e^{-t^2/2}$ olur. @thm:chf-levy-continuity gereğince $S_n \Rightarrow Z$.

Madde 2. $z_k = \varphi_{n,k}(t) - 1$ olsun. $n = 1$ ile @prop:chf-taylor-bound ve $\mathbb{E} X_{n,k} = 0$ gereğince $\lvert z_k \rvert \le t^2 \sigma_{n,k}^2 / 2$ olur. Böylece $\max_k \lvert z_k \rvert \le t^2 m_n / 2 \to 0$ ve $\sum_k \lvert z_k \rvert \le t^2/2$ olur. $\operatorname{Re} z_k \le 0$ olduğundan $e^{z_k}$ sayıları birim dairenin içindedir. $\lvert z \rvert \le 1$ için $\lvert e^z - 1 - z \rvert \le \lvert z \rvert^2 \sum_{j \ge 2} 1/j! \le \lvert z \rvert^2$ olur. @lem:chf-power-gap gereğince büyük $n$ için
$$ \Big\lvert \prod_k \varphi_{n,k}(t) - e^{\sum_k z_k} \Big\rvert \le \sum_k \lvert z_k \rvert^2 \le \max_k \lvert z_k \rvert \cdot \frac{t^2}{2} \to 0 . $$
$S_n \Rightarrow Z$ olduğundan ve $\cos$ ile $\sin$ sınırlı ve sürekli olduğundan $\prod_k \varphi_{n,k}(t) \to e^{-t^2/2}$ olur. Dolayısıyla $e^{\sum_k z_k} \to e^{-t^2/2}$ olur ve mutlak değerlerden $\sum_k \operatorname{Re} z_k \to -t^2/2$ çıkar; yani
$$ \sum_k \mathbb{E}\big[ 1 - \cos(t X_{n,k}) \big] \to \frac{t^2}{2} . $$
Şimdi $\varepsilon > 0$ seçin ve her beklenen değeri $\lvert X_{n,k} \rvert \le \varepsilon$ olayı ve tümleyeni üzerinde ikiye ayırın. Bu olayda $1 - \cos y \le y^2/2$ eşitsizliği $(t^2/2) \mathbb{E}[X_{n,k}^2 \mathbf{1}\{\lvert X_{n,k} \rvert \le \varepsilon\}]$ sınırını verir ve bunların $k$ üzerinden toplamı $(t^2/2)(1 - L_n(\varepsilon))$'dir. Tümleyen olayda $1 - \cos y \le 2$ olur ve Chebyshev eşitsizliği gereğince $k$ üzerinden toplam en çok $2 \sum_k \sigma_{n,k}^2 / \varepsilon^2 = 2/\varepsilon^2$'dir. Böylece
$$ \frac{t^2}{2} - o(1) \le \frac{t^2}{2} \big(1 - L_n(\varepsilon)\big) + \frac{2}{\varepsilon^2} , \qquad \text{yani} \qquad \limsup_n L_n(\varepsilon) \le \frac{4}{t^2 \varepsilon^2} . $$
Bu her $t$ için geçerlidir, dolayısıyla $L_n(\varepsilon) \to 0$ olur.
:::

Teoremin 2. maddesi Feller koşuluna ihtiyaç duyar. Bu koşul olmadan büyük bir terimin kendisi tam olarak normal olabilir. O zaman toplam, Lindeberg koşuluyla hiçbir ilgisi olmayan bir nedenle normaldir. @sec:lind-examples kısmında böyle bir dizi verilmiştir. 1. maddenin ispatı yalnızca @eq:lind-sum-bound sınırını ve çarpımları kullanır. $\delta = 1$ için Lyapunov koşuluyla aynı adımlar, $t^2 m_n \le 4$ olduğunda $\lvert \varphi_{S_n}(t) - e^{-t^2/2} \rvert \le (\lvert t \rvert^3/6) \sum_k \mathbb{E} \lvert X_{n,k} \rvert^3 + t^4 m_n / 8$ açık sınırını verir. Bu koşul, her $1 - t^2 \sigma_{n,k}^2/2$ çarpanının mutlak değerini en çok $1$ yapar.

## Lindeberg'in değiştirme ispatı

Lindeberg karakteristik fonksiyonları kullanmadı. Terimleri, aynı varyanslara sahip normal değişkenlerle birer birer değiştirdi ve her adımdaki değişimi sınırladı. Çözümlü bir örnek adımları gösterir.

::: example ex:lind-replacement-steps (Birer birer değiştirilen yirmi işaret)
$X_1, \ldots, X_{20}$, $1/\sqrt{20}$ ile çarpılmış adil işaretler olsun. $Z_1, \ldots, Z_{20}$ bağımsız $N(0, 1/20)$ değişkenleri olsun. $H_j = Z_1 + \cdots + Z_j + X_{j+1} + \cdots + X_{20}$ olsun. Böylece $H_0 = S_{20}$ olur ve $H_{20}$ standart normaldir. $f(x) = \cos(tx)$ için bağımsızlık şunu verir:
$$ \mathbb{E} f(H_j) = e^{-t^2 j/40} \cos\Big(\frac{t}{\sqrt{20}}\Big)^{20 - j} . $$
$t = 2$ için bu değer $j = 0$'da $0.12613$'ten $j = 20$'de $e^{-2} = 0.13534$'e yükselir ve her adım onu en çok $0.00048$ değiştirir. @fig:lind-replacement içindeki resim, $t = 1, 2, 3$ için adımları gösterir.
:::

::: figure fig:lind-replacement {fig=p3-lind-replacement width=1.0 panels=3}
@ex:lind-replacement-steps örneğindeki $\mathbb{E} \cos(t H_j)$ beklenen değeri; normal olanlarla değiştirilen terim sayısı $j$'ye göre, (a) $t = 1$, (b) $t = 2$ ve (c) $t = 3$ için (noktalar). Her yol, işaretlerin toplamının değerinden ($j = 0$) normal değer $e^{-t^2/2}$'ye ($j = 20$, kesikli çizgiler) küçük adımlarla ilerler.
:::

::: theorem thm:lind-replacement (Lindeberg'in değiştirme sınırı)
$X_1, \ldots, X_m$ bağımsız olsun; ortalamaları $0$, varyansları $\sigma_k^2$ ve $\sum_k \sigma_k^2 = 1$ olsun. $S = X_1 + \cdots + X_m$ olsun. $f : \mathbb{R} \to \mathbb{R}$ sınırlı ve üç sınırlı sürekli türevi olan bir fonksiyon olsun ve $Z$ standart normal olsun. Her $\varepsilon > 0$ için
$$ \lvert \mathbb{E} f(S) - \mathbb{E} f(Z) \rvert \le \lVert f''' \rVert \Big( \frac{\varepsilon}{6} + 0.27 \max_k \sigma_k \Big) + \lVert f'' \rVert \sum_k \mathbb{E}\big[ X_k^2 \, \mathbf{1}\{\lvert X_k \rvert > \varepsilon\} \big] , $$
burada $\lVert g \rVert = \sup_x \lvert g(x) \rvert$ olarak tanımlıdır.
:::

::: proof
Bir çarpım uzayında, $X_k$'lerden bağımsız ve kendi aralarında bağımsız $Z_k \sim N(0, \sigma_k^2)$ değişkenlerini alın. @prop:chf-sum gereğince $Z_1 + \cdots + Z_m$ toplamının karakteristik fonksiyonu $\prod_k e^{-\sigma_k^2 t^2/2} = e^{-t^2/2}$'dir, dolayısıyla $Z$ ile aynı dağılıma sahiptir. Şunu tanımlayın:
$$ U_j = Z_1 + \cdots + Z_{j-1} + X_{j+1} + \cdots + X_m . $$
O zaman $U_1 + X_1 = S$, $U_j + Z_j = U_{j+1} + X_{j+1}$ ve $U_m + Z_m = Z_1 + \cdots + Z_m$ olur. Fark teleskopik bir toplamdır:
$$ \mathbb{E} f(S) - \mathbb{E} f(Z) = \sum_{j=1}^{m} \big( \mathbb{E} f(U_j + X_j) - \mathbb{E} f(U_j + Z_j) \big) . $$
Taylor teoremi gereğince $f(u + x) = f(u) + f'(u) x + f''(u) x^2/2 + R(u, x)$ olur ve burada
$$ \lvert R(u, x) \rvert \le \min\Big( \lVert f'' \rVert x^2, \ \frac{\lVert f''' \rVert \lvert x \rvert^3}{6} \Big) . $$
Birinci sınır kalanın $R = (f''(\xi) - f''(u)) x^2/2$ biçiminden, ikincisi $f'''$ içeren biçimden gelir. $U_j$ değişkeni $X_j$'den ve $Z_j$'den bağımsızdır; $X_j$ ile $Z_j$ aynı $0$ ortalamasına ve aynı varyansa sahiptir. @thm:expectation-product-independent gereğince $f'(U_j)$ ve $f''(U_j)$ içeren terimler farkta birbirini götürür ve
$$ \lvert \mathbb{E} f(U_j + X_j) - \mathbb{E} f(U_j + Z_j) \rvert \le \mathbb{E} \lvert R(U_j, X_j) \rvert + \mathbb{E} \lvert R(U_j, Z_j) \rvert . $$
$X_j$ için, $\lvert X_j \rvert \le \varepsilon$ olayında, yani $\lvert X_j \rvert^3 \le \varepsilon X_j^2$ olduğu yerde $f'''$ içeren sınırı; tümleyen olayda $f''$ içeren sınırı kullanın:
$$ \mathbb{E} \lvert R(U_j, X_j) \rvert \le \frac{\lVert f''' \rVert \varepsilon \sigma_j^2}{6} + \lVert f'' \rVert \mathbb{E}\big[ X_j^2 \, \mathbf{1}\{\lvert X_j \rvert > \varepsilon\} \big] . $$
$Z_j$ için $f'''$ içeren sınırı ve $\mathbb{E} \lvert Z_j \rvert^3 = \sigma_j^3 \cdot 4/\sqrt{2\pi}$ eşitliğini kullanın:
$$ \mathbb{E} \lvert R(U_j, Z_j) \rvert \le \frac{\lVert f''' \rVert}{6} \cdot \frac{4}{\sqrt{2\pi}} \, \sigma_j^3 \le 0.27 \lVert f''' \rVert \sigma_j^2 \max_k \sigma_k . $$
$j$ üzerinden toplayın ve $\sum_j \sigma_j^2 = 1$ eşitliğini kullanın.
:::

@ex:lind-replacement-steps örneğinde $t = 2$ için tek adımın sınırı $\lVert f''' \rVert (\mathbb{E} \lvert X_j \rvert^3 + \mathbb{E} \lvert Z_j \rvert^3)/6 = 8 \cdot (1 + 1.596) \cdot 20^{-3/2} / 6 = 0.0387$'dir. Gerçek adımlar $80$ kat daha küçüktür. Nedeni şudur: adil bir işaretin ve normal bir değişkenin üçüncü momentleri de aynıdır ($0$), bu yüzden her adımdaki değişim dördüncü mertebedendir.

::: corollary cor:lind-replacement-clt (1. maddenin değiştirme ispatı)
Bir üçgensel dizi Lindeberg koşulunu sağlıyorsa her $x$ için $\mathbb{P}(S_n \le x) \to \Phi(x)$ olur; dolayısıyla $S_n \Rightarrow Z$ olur.
:::

::: proof
$u \le 0$ için $g(u) = 1$, $u \ge 1$ için $g(u) = 0$ ve $0 \le u \le 1$ için $g(u) = 1 - 140 \int_0^u v^3 (1 - v)^3 \, dv$ olsun. Bu sabit, $g(1) = 0$ olmasını sağlar. $g'$, $g''$ ve $g'''$ fonksiyonları $0$ ve $1$'de sıfırdır, dolayısıyla $g$'nin üç sınırlı sürekli türevi vardır. $x$ ve $\delta > 0$ seçin ve sabitleyin, $f(y) = g((y - x)/\delta)$ olsun. O zaman $\mathbf{1}\{y \le x\} \le f(y) \le \mathbf{1}\{y \le x + \delta\}$, $\lVert f'' \rVert = \lVert g'' \rVert / \delta^2$ ve $\lVert f''' \rVert = \lVert g''' \rVert / \delta^3$ olur. @thm:lind-replacement gereğince
$$ \mathbb{P}(S_n \le x) \le \mathbb{E} f(S_n) \le \Phi(x + \delta) + \frac{\lVert g''' \rVert}{\delta^3} \Big( \frac{\varepsilon}{6} + 0.27 \sqrt{m_n} \Big) + \frac{\lVert g'' \rVert}{\delta^2} L_n(\varepsilon) . $$
Burada @prop:lind-lyapunov-implies gereğince $m_n \to 0$ ve $L_n(\varepsilon) \to 0$ olur. $\varepsilon$ keyfî olduğundan $\limsup_n \mathbb{P}(S_n \le x) \le \Phi(x + \delta)$ olur. $y \mapsto g((y - x + \delta)/\delta)$ fonksiyonu $\mathbf{1}\{y \le x - \delta\}$ ile $\mathbf{1}\{y \le x\}$ arasındadır ve aynı adımlar $\liminf_n \mathbb{P}(S_n \le x) \ge \Phi(x - \delta)$ sonucunu verir. $\delta \to 0$ alın ve @prop:wconv-cdf önermesini kullanın.
:::

Değiştirme ispatının ikinci bir kullanımı daha vardır. Üç sınırlı türevi olan her $f$ için $\mathbb{E} f(S)$ değerini doğrudan sınırlar. Küçük değişikliklerle, yalnızca toplamları için değil, birçok bağımsız değişkenin pürüzsüz fonksiyonları için de işler.

::: check chk:lind-theorem
1. @thm:lind-lindeberg-feller ispatının 1. maddesinde Lindeberg koşulu nerede, Feller koşulu nerede kullanılır?
2. @thm:lind-replacement teoreminde $S = Z$, yani tek bir standart normal terim olsun. Sınır ne söyler ve sol tarafın gerçek değeri nedir?
3. @cor:lind-replacement-clt sonucundaki $g$ fonksiyonunun $v^3 (1 - v)^3$ ifadesinde neden $3$ kuvvetine ihtiyaç duyduğunu ve $1$ kuvvetinin neden yetmeyeceğini açıklayın.
:::
