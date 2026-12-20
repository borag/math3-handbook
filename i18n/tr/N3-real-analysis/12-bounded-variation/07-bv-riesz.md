---
title: Riesz temsil teoremi
source: content/N3-real-analysis/12-bounded-variation/07-bv-riesz.md
source_hash: "4a5e6677"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@eq:bv-functional gereğince her $\alpha \in BV[a, b]$, $C[a, b]$ üzerinde $\lVert \Lambda_\alpha \rVert \le V_a^b(\alpha)$ olan sınırlı bir doğrusal fonksiyonel $\Lambda_\alpha(f) = \int_a^b f \, d\alpha$ verir. Frigyes Riesz 1909'da başka sınırlı doğrusal fonksiyonel olmadığını ispatladı [@riesz1909]. Bu kısım onun teoremini ispatlar. Doğrusal fonksiyonel, $C[a, b]$'den $\mathbb{R}$'ye giden bir doğrusal dönüşümdür; sınırlılığı @def:nsp-bounded-operator anlamındadır.

## İki örnek

$c \in (a, b)$ noktasındaki değerlendirme $\Lambda(f) = f(c)$ doğrusaldır ve $|f(c)| \le \lVert f \rVert_\infty$ olur. $\alpha = \mathbb{1}_{[c, b]}$ basamak integratörünün $c$ noktasında $1$ büyüklüğünde tek bir sıçraması vardır, bu yüzden @prop:bv-step-integrator gereğince $\int_a^b f \, d\alpha = f(c)$ bulunur. Sürekli bir $g$ ağırlığına göre integral alan $\Lambda(f) = \int_a^b f g \, dx$ fonksiyoneli, @prop:bv-smooth-integrator gereğince $\alpha(t) = \int_a^t g \, dx$ integratöründen gelir. Her iki durumda da $\alpha$'yı $\Lambda$'dan bulabiliriz: $\alpha(t)$ değeri, $\Lambda$'nın $[a, t]$ aralığının gösterge fonksiyonu üzerindeki değeridir. Bu gösterge fonksiyonu sürekli değildir, bu yüzden aşağıdaki ispat ona sürekli fonksiyonlarla yukarıdan yaklaşır.

## Pozitif fonksiyoneller

Her $f \ge 0$ için $\Lambda(f) \ge 0$ ise $C[a, b]$ üzerindeki doğrusal bir $\Lambda$ fonksiyoneline [pozitif fonksiyonel]{.idx} denir. O zaman $f \le g$ iken $\Lambda(f) \le \Lambda(g)$ olur. $-\lVert f \rVert_\infty \le f \le \lVert f \rVert_\infty$ olduğundan $|\Lambda(f)| \le \Lambda(1) \lVert f \rVert_\infty$ elde ederiz. Böylece $\Lambda$ sınırlıdır ve $\lVert \Lambda \rVert = \Lambda(1)$ olur.

$t \in [a, b]$ ve $n \ge 1$ için şu fonksiyonu tanımlayalım:
$$ h_{t, n}(x) = \min\big(1, \max(0, 1 - n (x - t))\big) , \qquad x \in [a, b] . $$ {#eq:bv-riesz-ramp}
Bu fonksiyon $[a, t]$ üzerinde $1$'dir, $x \ge t + 1/n$ için $0$'dır ve arada doğrusaldır. $n$'ye göre azalır, $t$'ye göre artar ve $n \to \infty$ iken $[a, t]$ aralığının gösterge fonksiyonuna yakınsar.

::: proposition prop:bv-riesz-positive (Pozitif fonksiyoneller)
$\Lambda$, $C[a, b]$ üzerinde pozitif bir doğrusal fonksiyonel olsun. $\alpha(a) = 0$, $\alpha(b) = \Lambda(1)$ olsun ve $\alpha$ arada şöyle tanımlansın:
$$ \alpha(t) = \lim_{n \to \infty} \Lambda(h_{t, n}) , \qquad a < t < b . $$
O zaman $\alpha$ artandır, $V_a^b(\alpha) = \Lambda(1) = \lVert \Lambda \rVert$ olur ve her $f \in C[a, b]$ için $\Lambda(f) = \int_a^b f \, d\alpha$ sağlanır.
:::

::: proof
$\Lambda(h_{t, n})$ sayıları $n$'ye göre azalır ve $[0, \Lambda(1)]$ içinde kalır, bu yüzden limit vardır ve $[0, \Lambda(1)]$ içindedir. $s < t$ için $h_{s, n} \le h_{t, n}$ olduğundan $\alpha(s) \le \alpha(t)$ olur. $\alpha(a) = 0$ ve $\alpha(b) = \Lambda(1)$ ile birlikte $\alpha$ fonksiyonu $[a, b]$ üzerinde artandır ve $V_a^b(\alpha) = \alpha(b) - \alpha(a) = \Lambda(1)$ olur.

$f \in C[a, b]$ olsun ve $\omega(\delta) = \sup \{ |f(x) - f(y)| : |x - y| \le \delta \}$ diyelim. @thm:mcont-heine-cantor gereğince $\delta \to 0$ iken $\omega(\delta) \to 0$ olur. $[a, b]$ aralığının inceliği $\delta$ olan bir $P = \{x_0, \dots, x_m\}$ bölüntüsünü ve $t_i \in [x_{i-1}, x_i]$ etiketlerini alalım. $1/n \le \delta$ olacak şekilde bir $n$ sabitleyelim ve $H_0 = 0$, $H_m = 1$, $0 < i < m$ için $H_i = h_{x_i, n}$ koyalım. $i = 1, \dots, m$ için $\varphi_i = H_i - H_{i-1}$ fonksiyonları süreklidir ve negatif değildir, toplamları $H_m - H_0 = 1$ olur. $i > 1$ için $H_i$ ve $H_{i-1}$ ikisi de $[a, x_{i-1}]$ üzerinde $1$'dir. $i < m$ için ikisi de $[x_i + 1/n, b]$ üzerinde $0$'dır. Yani $x$, $[x_{i-1}, x_i + 1/n]$ dışındaysa $\varphi_i(x) = 0$ olur ve bu aralığın her noktasının $t_i$'ye uzaklığı en çok $2 \delta$'dır. Böylece $\varphi_i(x) > 0$ olan yerde $|f(x) - f(t_i)| \le \omega(2 \delta)$ olur ve şu eşitsizlik geçerlidir:
$$ \Big| f - \sum_{i = 1}^{m} f(t_i) \varphi_i \Big| = \Big| \sum_{i = 1}^{m} \big( f - f(t_i) \big) \varphi_i \Big| \le \omega(2 \delta) \sum_{i = 1}^{m} \varphi_i = \omega(2 \delta) . $$
Bu sınırın iki yanındaki fonksiyonlara pozitif $\Lambda$ fonksiyonelini uygulayalım:
$$ \Big| \Lambda(f) - \sum_{i = 1}^{m} f(t_i) \big( \Lambda(H_i) - \Lambda(H_{i-1}) \big) \Big| \le \omega(2 \delta) \Lambda(1) . $$
Şimdi $P$ ve etiketler sabitken $n \to \infty$ olsun. O zaman $0 < i < m$ için $\Lambda(H_i) \to \alpha(x_i)$ olur; ayrıca $\Lambda(H_0) = 0 = \alpha(a)$ ve $\Lambda(H_m) = \Lambda(1) = \alpha(b)$ olur. Dolayısıyla $|\Lambda(f) - S(f, \alpha, P, t)| \le \omega(2 \delta) \Lambda(1)$ elde edilir. $\int_a^b f \, d\alpha$ integrali @thm:bv-rs-exists gereğince vardır ve $\delta \to 0$ iken toplamlar ona yakınsar. Sınır $0$'a yakınsar, bu yüzden $\Lambda(f) = \int_a^b f \, d\alpha$ olur.
:::

$c \in (a, b)$ noktasındaki değerlendirme için önerme $\alpha(t) = \lim_n h_{t, n}(c)$ verir. Bu, $t \ge c$ için $1$, $t < c$ için $0$'dır. Yani ilk örnekteki $\mathbb{1}_{[c, b]}$ integratörü bulunur.

## Genel durum

Sınırlı bir fonksiyonel pozitif olmak zorunda değildir. @thm:bv-jordan sınırlı değişimli bir fonksiyonu nasıl ayırıyorsa, Riesz teoremi de sınırlı bir fonksiyoneli iki pozitif fonksiyonelin farkına ayırır.

::: theorem thm:bv-riesz (Riesz temsil teoremi)
$\Lambda$, $C[a, b]$ üzerinde sınırlı bir doğrusal fonksiyonel olsun. O zaman $V_a^b(\alpha) = \lVert \Lambda \rVert$ olan ve şu eşitliği sağlayan bir $\alpha \in BV[a, b]$ vardır:
$$ \Lambda(f) = \int_a^b f \, d\alpha \qquad \text{şu fonksiyonların her biri için: } f \in C[a, b] . $$ {#eq:bv-riesz}
:::

::: proof
$f \ge 0$ için $\Lambda^+(f) = \sup \{ \Lambda(g) : g \in C[a, b], \ 0 \le g \le f \}$ olsun. $g = 0$ seçimi ve $\Lambda(g) \le \lVert \Lambda \rVert \lVert f \rVert_\infty$ sınırı $0 \le \Lambda^+(f) \le \lVert \Lambda \rVert \lVert f \rVert_\infty$ verir ve $\Lambda^+(f) \ge \Lambda(f)$ olur. Ayrıca $c \ge 0$ için $\Lambda^+(c f) = c \Lambda^+(f)$ olur.

$f_1, f_2 \ge 0$ için $\Lambda^+(f_1 + f_2) = \Lambda^+(f_1) + \Lambda^+(f_2)$ olduğunu gösterelim. $0 \le g_1 \le f_1$ ve $0 \le g_2 \le f_2$ ise $0 \le g_1 + g_2 \le f_1 + f_2$ olur ve bu, $\ge$ eşitsizliğini verir. $\le$ eşitsizliği için $0 \le g \le f_1 + f_2$ alalım ve $g_1 = \min(g, f_1)$, $g_2 = g - g_1$ koyalım. İkisi de süreklidir, $0 \le g_1 \le f_1$ ve $0 \le g_2 \le f_2$ olur. Böylece $\Lambda(g) = \Lambda(g_1) + \Lambda(g_2) \le \Lambda^+(f_1) + \Lambda^+(f_2)$ elde edilir.

Genel bir $f \in C[a, b]$ için $f + c \ge 0$ olacak şekilde bir $c$ sabiti seçelim ve $\Lambda^+(f) = \Lambda^+(f + c) - c \Lambda^+(1)$ koyalım. Toplamsallık, bunun $c$'ye bağlı olmadığını ve $\Lambda^+$'nın doğrusal bir fonksiyonel olduğunu gösterir. Bu fonksiyonel pozitiftir. $\Lambda^- = \Lambda^+ - \Lambda$ de pozitiftir, çünkü $f \ge 0$ için $\Lambda^+(f) \ge \Lambda(f)$ olur.

@prop:bv-riesz-positive gereğince $\Lambda^+$ ve $\Lambda^-$'yi temsil eden artan $\alpha^+$ ve $\alpha^-$ fonksiyonları vardır. O zaman $\alpha = \alpha^+ - \alpha^-$, integralin integratöre göre doğrusallığı sayesinde @eq:bv-riesz eşitliğini sağlar. Değişimi en çok $\Lambda^+(1) + \Lambda^-(1) = 2 \Lambda^+(1) - \Lambda(1)$ kadardır. $0 \le g \le 1$ için $\lVert 2 g - 1 \rVert_\infty \le 1$ olduğundan şu eşitlik ve eşitsizlik geçerlidir:
$$ 2 \Lambda^+(1) - \Lambda(1) = \sup_{0 \le g \le 1} \Lambda(2 g - 1) \le \lVert \Lambda \rVert . $$
Yani $V_a^b(\alpha) \le \lVert \Lambda \rVert$ olur. Ters eşitsizlik @prop:bv-rs-bound içindeki 1. maddedir.
:::

$C[a, b]$ üzerindeki sınırlı doğrusal fonksiyoneller, @def:nsp-operator-norm normuyla bir normlu uzay oluşturur. Bu uzay, $C[a, b]$'nin [dual uzay]{.idx}ıdır. Teorem, $\alpha$ içindeki serbest seçimleri sabitlediğimizde bu uzayı $BV[a, b]$ ile ve değişimin verdiği normla özdeşleştirir. İntegral, $\alpha$'ya eklenen bir sabiti görmez ve $\alpha$'nın bir iç sıçrama noktasındaki değerini de görmez. @exr:bv-riesz, $\alpha(a) = 0$ ve $(a, b)$ üzerinde sağdan süreklilik istersek $\alpha$'nın tek olduğunu gösterir.

::: check chk:bv-riesz
1. $C[0, 2]$ üzerindeki $\Lambda(f) = f(0) - 2 f(1) + \int_0^2 f \, dx$ fonksiyoneli için bir integratör bulun ve $\lVert \Lambda \rVert$ değerini hesaplayın.
2. $\Lambda(f) = f(a)$ olsun. @prop:bv-riesz-positive ile $\alpha$'yı hesaplayın.
3. $\Lambda(f) = f'(0)$ fonksiyonelinin $[-1, 1]$ üzerindeki sürekli türevlenebilir fonksiyonlarda doğrusal olduğunu, ama maksimum normuna göre sınırlı olmadığını gösterin.
:::
