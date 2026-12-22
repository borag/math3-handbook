---
title: Kutuplar ve meromorf fonksiyonlar
source: content/N5-complex-analysis/05-laurent/04-laur-poles.md
source_hash: "2130d61e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir kutupta esas kısım, $1/(z - a)$ cinsinden bir polinomdur. Bu polinomun derecesi, fonksiyonun noktanın yakınında ne kadar hızlı büyüdüğünü ölçer.

## Kutbun mertebesi

::: definition def:laur-order (Kutbun mertebesi)
$f$ fonksiyonunun $a$ noktasında bir kutbu olsun. @eq:laur-punctured içinde $c_{-m} \ne 0$ olacak şekildeki en büyük $m \ge 1$ sayısına $f$ fonksiyonunun $a$ noktasındaki **kutbun mertebesi** (order of a pole) denir. Mertebesi $1$ olan kutba **basit kutup** (simple pole) denir. Mertebesi $2$ olan kutba çift katlı kutup denir.
:::

::: lean def:laur-order
:::

::: theorem thm:laur-pole-order (Kutuplar ve mertebeleri)
$a$ noktası, $D'(a, r)$ üzerinde holomorf olan $f$ fonksiyonunun bir yalıtılmış tekil noktası olsun ve $m \ge 1$ olsun.

1. $a$ noktası, ancak ve ancak $D(a, r)$ üzerinde holomorf ve $g(a) \ne 0$ olan bir $g$ fonksiyonu için $D'(a, r)$ üzerinde $f(z) = g(z)/(z - a)^m$ ise mertebesi $m$ olan bir kutuptur.
2. $a$ noktası, ancak ve ancak $z \to a$ iken $|f(z)| \to \infty$ ise bir kutuptur.
:::

::: proof
1. $a$ noktası mertebesi $m$ olan bir kutup ise $f(z) = \sum_{n \ge -m} c_n (z - a)^n$ olur. $g(z) = \sum_{n \ge -m} c_n (z - a)^{n + m}$ alın. Bu, $D(a, r)$ üzerinde yakınsayan ve $g(a) = c_{-m} \ne 0$ olan bir kuvvet serisidir. Tersine, $b_0 = g(a) \neq 0$ olmak üzere $g(z) = \sum_{k \ge 0} b_k (z - a)^k$ Taylor serisi, $f$ fonksiyonunun $\sum_k b_k (z - a)^{k - m}$ Laurent serisini verir. Bu serinin en küçük kuvveti $(z - a)^{-m}$'dir.

2. $a$ noktası mertebesi $m$ olan bir kutup ise, madde 1 ve süreklilik sayesinde $D(a, s)$ üzerinde $|g(z)| \ge |g(a)|/2$ olacak şekilde bir $s > 0$ vardır. O zaman $|f(z)| \ge \frac{|g(a)|}{2 |z - a|^m} \to \infty$ olur. Tersine, $|f(z)| \to \infty$ olsun. O zaman bir $D'(a, s)$ üzerinde $|f| \ge 1$ olur, dolayısıyla $h = 1/f$ orada holomorftur ve $|h| \le 1$ sağlar. @thm:laur-riemann-removable gereğince $h$, $D(a, s)$ üzerine genişler. $h(z) \to 0$ olduğundan $h(a) = 0$ olur. $h$ fonksiyonunun başka sıfırı yoktur, bu yüzden özdeş olarak $0$ değildir. @prop:cif-factor gereğince $h(z) = (z - a)^m k(z)$ yazılır. Burada $m \ge 1$ olup $k$, $D(a, s)$ üzerinde holomorftur ve $k(a) \ne 0$ sağlar. $h$ fonksiyonu $D'(a, s)$ üzerinde sıfır almadığından $k$ da almaz, bu yüzden $1/k$ fonksiyonu $D(a, s)$ üzerinde holomorftur. O zaman $f = (1/k)/(z - a)^m$ olur ve madde 1, $a$ noktasının mertebesi $m$ olan bir kutup olduğunu gösterir.
:::

::: lean thm:laur-pole-order
:::

Madde 2'nin ispatı, $f$ fonksiyonunun kutuplarının $1/f$ fonksiyonunun sıfırlarıyla nasıl eşleştiğini de gösterir.

::: proposition prop:laur-reciprocal (Çarpmaya göre tersin kutupları ve sıfırları)
$m \ge 1$ olsun. $f$ fonksiyonunun $a$ noktasında mertebesi $m$ olan bir kutbu varsa, $1/f$ fonksiyonunun $a$ noktasında kaldırılabilir bir tekil noktası vardır ve genişlemesinin orada mertebesi $m$ olan bir sıfırı vardır. $h$ fonksiyonu $a$ yakınında holomorfsa ve $a$ noktasında mertebesi $m$ olan bir sıfıra sahipse, $1/h$ fonksiyonunun $a$ noktasında mertebesi $m$ olan bir kutbu vardır.
:::

::: proof
@thm:laur-pole-order içindeki gibi $f = g/(z - a)^m$ ise, $a$ yakınında $1/f = (z - a)^m/g$ olur ve orada $g \ne 0$'dır. $(z - a)^m/g$ fonksiyonunun $a$ noktasındaki $m$'den küçük mertebeli türevleri sıfırdır ve $m$. mertebeden türevi $m!/g(a) \ne 0$'dır. İkinci önerme için @prop:cif-factor ile $h = (z - a)^m k$ yazın ve $g = 1/k$ alarak @thm:laur-pole-order teoremindeki madde 1'i uygulayın.
:::

::: lean prop:laur-reciprocal
:::

@fig:laur-pole iki mertebe için büyümeyi gösteriyor. mertebesi $m$ olan bir kutba giden bir ışın boyunca $|f(z)|$, $|c_{-m}|/|z - a|^m$ gibi davranır. Bu yüzden logaritmik ölçekte grafiği, eğimi $-m$ olan bir doğruya yakındır.

::: figure fig:laur-pole {fig=n5-laur-pole width=0.6}
$10^{-3} \le t \le 1$ için $\log_{10} t$ değerlerine karşı $\log_{10} |f(t e^{i\pi/4})|$ değerleri. $1/\sin z$ fonksiyonunun $0$ noktasında basit bir kutbu vardır ve eğimi $-1$ olan bir doğru verir. $1/(1 - \cos z)$ fonksiyonunun $0$ noktasında çift katlı bir kutbu vardır ve eğimi $-2$ olan, $\log_{10} 2 = 0.301$ kadar yukarı kaymış bir doğru verir.
:::

## Bölümlerin sıfırları ve kutupları

Çoğu kutup, paydanın sıfırlarından doğar. $g$ ve $h$ fonksiyonları $a$ yakınında holomorf olsun, özdeş olarak $0$ olmasınlar ve $a$ noktasında sırasıyla $j \ge 0$ ve $k \ge 0$ mertebeden sıfırlara sahip olsunlar (mertebe $0$, sıfır yok demektir). @prop:cif-factor gereğince $g = (z - a)^j g_1$ ve $h = (z - a)^k h_1$ yazılır; burada $g_1(a) \ne 0$ ve $h_1(a) \ne 0$'dır. Böylece $a$ yakınında şu eşitlik geçerlidir:
$$ \frac{g(z)}{h(z)} = (z - a)^{j - k} \, \frac{g_1(z)}{h_1(z)} , $$ {#eq:laur-quotient}
Burada $g_1/h_1$ fonksiyonu $a$ yakınında holomorftur, $a$ noktasında da sıfırdan farklıdır. $j \ge k$ ise bölümün kaldırılabilir bir tekil noktası vardır ve orada mertebesi $j - k$ olan bir sıfırı vardır. $j < k$ ise mertebesi $k - j$ olan bir kutbu vardır.

::: example ex:laur-quotients (Formülden mertebeler)
1. $\sin z$ fonksiyonunun $k\pi$ noktalarında basit sıfırları vardır, çünkü türevi $\cos k\pi = \pm 1$, sıfır değildir. Bu yüzden $1/\sin z$ fonksiyonunun $k\pi$ noktalarında basit kutupları vardır ve başka tekil noktası yoktur.
2. $0$ noktasında $1 - \cos z = z^2/2 - z^4/24 + \cdots$ fonksiyonunun mertebesi $2$ olan bir sıfırı vardır, bu yüzden $(1 - \cos z)/z^5$ fonksiyonunun mertebesi $3$ olan bir kutbu vardır. Seri, esas kısmını $\frac{1}{2z^3} - \frac{1}{24 z}$ olarak verir.
3. $\sin z / z^3$ fonksiyonunun $0$ noktasında kutbunun mertebesi $3$ değil, $2$'dir, çünkü payın orada basit bir sıfırı vardır.
:::

$f$ fonksiyonunun $a$ noktasında basit bir kutbu varsa ve $f = g/h$ olup $g(a) \ne 0$ ve $h$ fonksiyonunun $a$ noktasında basit bir sıfırı varsa şu eşitlik geçerlidir:
$$ c_{-1} = \lim_{z \to a} (z - a) f(z) = \frac{g(a)}{h'(a)} . $$ {#eq:laur-simple-pole}
Bölüm 6 bu formülü pek çok kez kullanır.

## Meromorf fonksiyonlar

::: definition def:laur-meromorphic (Meromorf fonksiyon)
$U$ açık bir küme olsun. $U$ içinde yığılma noktası olmayan bir $P \subseteq U$ kümesi için $f$ fonksiyonu $U \setminus P$ üzerinde holomorfsa ve $P$ kümesinin her noktasında bir kutba sahipse, $f$ fonksiyonuna $U$ üzerinde **meromorf** (meromorphic) denir.
:::

::: lean def:laur-meromorphic
:::

$P$ kümesinin $U$ içinde yığılma noktası olmadığından $U \setminus P$ kümesi açıktır. Her holomorf fonksiyon, $P$ boş olmak üzere meromorftur. @eq:laur-quotient gereğince, $g$ ve $h$ fonksiyonları bir $U$ bölgesi üzerinde holomorfsa ve $h$ özdeş olarak $0$ değilse, kaldırılabilir tekil noktalarını çıkardıktan sonra $g/h$ fonksiyonu $U$ üzerinde meromorftur. Kutupları, $h$ fonksiyonunun sıfırları arasındadır ve bunların @prop:cif-zeros-isolated gereğince $U$ içinde yığılma noktası yoktur. Rasyonel fonksiyonlar, $\tan z = \sin z/\cos z$ ve $\cot z$, $\mathbb{C}$ üzerinde meromorftur. Meromorf fonksiyonların toplamları, çarpımları ve türevleri, kaldırılabilir tekil noktaları çıkardıktan sonra meromorftur.

::: pitfall pit:laur-meromorphic-limit (Kutuplar yığılmamalıdır)
$1/\sin(1/z)$ fonksiyonunun $1/(k\pi)$ noktalarında kutupları vardır ve bu noktalar $0$'a yakınsar. Fonksiyon $\mathbb{C} \setminus \{0\}$ üzerinde meromorftur ama $\mathbb{C}$ üzerinde değildir. $0$ noktası hiç de yalıtılmış bir tekil nokta değildir, bu yüzden üç türden hiçbiri ona uygulanmaz.
:::

::: check chk:laur-poles
1. $\frac{1}{z^2 \sin z}$ ve $\frac{e^z - 1}{z^4}$ fonksiyonlarının $0$ noktasındaki kutbunun mertebesini bulun.
2. @eq:laur-simple-pole ile $\frac{z}{z^4 - 1}$ fonksiyonunun $z = i$ noktasındaki $c_{-1}$ değerini bulun.
3. $\frac{1}{e^z - 1}$ fonksiyonunun kutupları nerededir ve mertebeleri kaçtır?
:::
