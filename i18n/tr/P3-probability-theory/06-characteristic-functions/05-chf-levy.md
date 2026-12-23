---
title: Lévy süreklilik teoremi
source: content/P3-probability-theory/06-characteristic-functions/05-chf-levy.md
source_hash: "a983962b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$X_n$'nin dağılımı $N(0, n)$ normal dağılımı olsun. @prop:chf-basic gereğince karakteristik fonksiyonu $\varphi_n(t) = e^{-nt^2/2}$ olur. Go programı bazı değerleri listeler:

| $n$ | $\varphi_n(0.1)$ | $\varphi_n(0.3)$ | $\varphi_n(1)$ |
| --- | --- | --- | --- |
| $1$ | $0.9950$ | $0.9560$ | $0.6065$ |
| $10$ | $0.9512$ | $0.6376$ | $0.0067$ |
| $100$ | $0.6065$ | $0.0111$ | $0.0000$ |

$t \ne 0$ olan her sabit $t$ için $\varphi_n(t) \to 0$ olur, oysa her $n$ için $\varphi_n(0) = 1$ değerini korur. Yani karakteristik fonksiyonlar her noktada yakınsar. Ancak $g(0) = 1$ ve $t \ne 0$ için $g(t) = 0$ olan $g$ limiti $0$ noktasında sürekli değildir. @prop:chf-basic önermesinin 3. maddesi gereğince $g$ bir karakteristik fonksiyon değildir. Gerçekten de $N(0, n)$ dağılımlarının zayıf yakınsak bir alt dizisi yoktur (@prop:wconv-escape): kütlenin yarısı $+\infty$'a, yarısı $-\infty$'a kaçar. @fig:chf-not-continuous, $n$'nin üç değeri için $\varphi_n$ fonksiyonlarını ve dağılımların yoğunluklarını çizer.

::: figure fig:chf-not-continuous {fig=p3-chf-not-continuous width=1.0 panels=2}
(a) $N(0, n)$ dağılımının $e^{-nt^2/2}$ karakteristik fonksiyonları ($n = 1$, $10$ ve $100$ için). $t = 0$ noktasında $1$'e (nokta), başka yerlerde $0$'a (kesikli çizgi) yakınsarlar. (b) Aynı dağılımların yoğunlukları. Kütle kaçtıkça düzleşirler.
:::

Bu kısım, kütlenin kaçışının ters gidebilecek tek şey olduğunu gösterir. Çok uzağa kaçan kütle $e^{itX_n}$ ifadesini hızlı döndürür, bu yüzden $\varphi_n$ değeri $0$ yakınında çabuk düşer. Limit $0$ noktasında sürekliyse hiçbir kütle kaçmaz.

## Karakteristik fonksiyondan kuyruklar

::: proposition prop:chf-tail-bound (Kuyruk sınırı)
$X$ rastgele değişkeninin karakteristik fonksiyonu $\varphi$ olsun ve $u > 0$ alalım. Bu durumda $\frac{1}{u} \int_{-u}^{u} \big(1 - \varphi(t)\big) \, dt$ gerçek bir sayıdır ve şu eşitsizlik geçerlidir:
$$ \mathbb{P}\big(\lvert X \rvert > 2/u\big) \le \frac{1}{u} \int_{-u}^{u} \big(1 - \varphi(t)\big) \, dt = 2 \, \mathbb{E}\Big[ 1 - \frac{\sin uX}{uX} \Big] , $$
burada $X = 0$ iken $\frac{\sin uX}{uX}$ değeri $1$'dir.
:::

::: proof
$x \ne 0$ gerçek sayısı için @lem:chf-complex-exp gereğince şu eşitlik geçerlidir:
$$ \frac{1}{u} \int_{-u}^{u} \big(1 - e^{itx}\big) \, dt = 2 - \frac{e^{iux} - e^{-iux}}{iux} = 2 - \frac{2 \sin ux}{ux} , $$
$x = 0$ için de iki taraf $0$'dır. $1 - e^{itx}$ integrandı $[-u, u] \times \mathbb{R}$ üzerinde $2$ ile sınırlıdır, bu yüzden Fubini teoremi (@thm:fub-fubini) eşitliği verir. $\lvert \sin y \rvert \le \lvert y \rvert$ olduğundan $1 - \frac{\sin y}{y}$ fonksiyonu en az $0$'dır. $\lvert y \rvert > 2$ için en az $1 - \frac{1}{\lvert y \rvert} > \frac12$ olur. Dolayısıyla şu elde edilir:
$$ 2 \, \mathbb{E}\Big[ 1 - \frac{\sin uX}{uX} \Big] \ge 2 \cdot \tfrac12 \, \mathbb{P}(\lvert uX \rvert > 2) = \mathbb{P}(\lvert X \rvert > 2/u) . $$
:::

Sınır kabadır ama yalnızca $\varphi$ fonksiyonunun $[-u, u]$ üzerindeki değerlerine ihtiyaç duyar. Standart Cauchy dağılımı için $\frac{1}{u} \int_{-u}^{u} (1 - e^{-\lvert t \rvert}) \, dt = 2 - 2(1 - e^{-u})/u$ olur ve kesin kuyruk $\mathbb{P}(\lvert X \rvert > 2/u) = 1 - \frac{2}{\pi} \arctan(2/u)$ değerindedir. Go programı sınırı Simpson kuralıyla kontrol eder:

| $u$ | $0.1$ | $0.5$ | $1$ | $2$ |
| --- | --- | --- | --- | --- |
| Cauchy kuyruğu | $0.0318$ | $0.1560$ | $0.2952$ | $0.5000$ |
| Cauchy sınırı | $0.0967$ | $0.4261$ | $0.7358$ | $1.1353$ |
| normal kuyruk | $0.0000$ | $0.0001$ | $0.0455$ | $0.3173$ |
| normal sınır | $0.0033$ | $0.0803$ | $0.2888$ | $0.8037$ |

Küçük $u$ için sınır, Cauchy kuyruğunun yaklaşık üç katıdır. Normal dağılımın kuyrukları sınırın gösterdiğinden çok daha hızlı düşer. Ancak sınır yine de $u \to 0$ iken $0$'a yakınsar ve bir sonraki ispat için gereken tek şey budur. @fig:chf-tail-bound, sınırı veren alanı gösterir ve Cauchy kuyruğunu sınırıyla karşılaştırır.

::: figure fig:chf-tail-bound {fig=p3-chf-tail-bound width=1.0 panels=2}
(a) Standart Cauchy dağılımı için $1 - e^{-\lvert t \rvert}$ fonksiyonu. $[-1, 1]$ üzerindeki alan gölgelidir. $u = 1$ ile bölününce alan $2/e = 0.7358$ olur. (b) $0 < u \le 2$ için Cauchy kuyruğu $\mathbb{P}(\lvert X \rvert > 2/u)$ (düz çizgi) ve sınırı (kesikli çizgi).
:::

## Süreklilik teoremi

::: theorem thm:chf-levy-continuity (Lévy süreklilik teoremi)
$\mu_n$, karakteristik fonksiyonları $\varphi_n$ olan, $\mathbb{R}$ üzerindeki dağılımlar olsun.

1. $\mu_n \Rightarrow \mu$ ise her gerçek $t$ için $\varphi_n(t) \to \varphi_\mu(t)$ olur.
2. Her gerçek $t$ için $\varphi_n(t)$ bir $g(t)$ limitine yakınsıyorsa ve $g$ fonksiyonu $0$ noktasında sürekliyse, $g$ bir $\mu$ dağılımının karakteristik fonksiyonudur ve $\mu_n \Rightarrow \mu$ olur.
:::

Bu sonuca **Lévy süreklilik teoremi** (Lévy's continuity theorem) denir. Bütün sınırlı sürekli fonksiyonlar hakkında bir ifade olan zayıf yakınsamayı, $t$'nin tek bir fonksiyonunun yakınsamasına çevirir.

::: proof
1. Sabit bir $t$ için $x \mapsto \cos tx$ ve $x \mapsto \sin tx$ fonksiyonları sınırlı ve süreklidir. @def:wconv-weak gereğince integralleri yakınsar, dolayısıyla $\varphi_n(t) \to \varphi_\mu(t)$ olur.

2. Adım 1: sıkılık. $\varphi_n(0) = 1$ olduğundan $g(0) = 1$ olur. $\varepsilon > 0$ alalım. $g$ fonksiyonu $0$ noktasında sürekli olduğundan, $\lvert t \rvert \le u$ için $\lvert 1 - g(t) \rvert \le \varepsilon/4$ olacak şekilde bir $u > 0$ vardır. Bu durumda $\frac{1}{u} \big\lvert \int_{-u}^{u} (1 - g) \big\rvert \le \frac{\varepsilon}{2}$ olur. $[-u, u]$ üzerinde $\lvert 1 - \varphi_n \rvert \le 2$ ve her noktada $1 - \varphi_n \to 1 - g$ olur. Sınırlı yakınsaklık teoremi (@cor:mct-bounded) gereğince $\frac{1}{u} \int_{-u}^{u} (1 - \varphi_n) \to \frac{1}{u} \int_{-u}^{u} (1 - g)$ olur. Böylece öyle bir $N$ vardır ki $n \ge N$ için @prop:chf-tail-bound gereğince şu geçerlidir:
$$ \mu_n\big(\{ x : \lvert x \rvert > 2/u \}\big) \le \frac{1}{u} \int_{-u}^{u} (1 - \varphi_n) \le \varepsilon . $$
Sonlu sayıdaki $\mu_1, \ldots, \mu_{N-1}$ dağılımlarının her biri için $a \to \infty$ iken $\mu_n(\{ \lvert x \rvert > a \}) \to 0$ olur. Bu $n$ değerleri için de $\mu_n(\{ \lvert x \rvert > a \}) \le \varepsilon$ olacak kadar büyük bir $a \ge 2/u$ seçin. O zaman her $n$ için $\mu_n([-a, a]) \ge 1 - \varepsilon$ olur. $\varepsilon$ keyfî olduğundan dizi sıkıdır (@def:wconv-tight).

Adım 2: limit. @prop:wconv-tight-real gereğince bir $\mu_{n_k}$ alt dizisi bir $\mu$ dağılımına zayıf yakınsar. 1. madde gereğince $\varphi_{n_k}(t) \to \varphi_\mu(t)$ olur, yani $\varphi_\mu = g$ çıkar. Başka bir alt dizi bir $\nu$ dağılımına zayıf yakınsarsa, aynı biçimde $\varphi_\nu = g$ olur. @thm:chf-uniqueness gereğince $\nu = \mu$ olur. Böylece zayıf yakınsak her alt dizinin limiti $\mu$'dür ve @prop:wconv-tight-real önermesinin ikinci yarısı $\mu_n \Rightarrow \mu$ sonucunu verir.
:::

::: pitfall pit:chf-limit-not-cf (Karakteristik fonksiyonların limiti karakteristik fonksiyon olmak zorunda değildir)
$g$ için $0$ noktasındaki koşul atılamaz. Baştaki örnekte her noktada $\varphi_n \to g$ olur, ama $g$ fonksiyonu $0$ noktasında sürekli değildir ve bir karakteristik fonksiyon değildir, ayrıca $\mu_n$ zayıf yakınsamaz. Tek bir $0$ noktasında süreklilik yeterlidir: bu koşul sağlandığında ispat, $g$ fonksiyonunun bir karakteristik fonksiyon olduğunu ve dolayısıyla her yerde sürekli olduğunu gösterir.
:::

## İlk bir uygulama: büyük sayıların zayıf yasası

Bu bölümdeki ispatlar, modülü en çok $1$ olan karmaşık sayıların çarpımlarını karşılaştırır. İşi tek bir eşitsizlik yapar.

::: lemma lem:chf-power-gap (Birim diskteki sayıların çarpımları)
$a_1, \ldots, a_n$ ve $b_1, \ldots, b_n$ modülü en çok $1$ olan karmaşık sayılar olsun. Bu durumda şu eşitsizlik geçerlidir:
$$ \Big\lvert \prod_{k=1}^{n} a_k - \prod_{k=1}^{n} b_k \Big\rvert \le \sum_{k=1}^{n} \lvert a_k - b_k \rvert . $$
Özel olarak $\lvert a \rvert, \lvert b \rvert \le 1$ iken $\lvert a^n - b^n \rvert \le n \lvert a - b \rvert$ olur.
:::

::: proof
$n = 1$ için ispatlanacak bir şey yoktur. $A = \prod_{k < n} a_k$ ve $B = \prod_{k < n} b_k$ olsun. Bunların modülü en çok $1$'dir. Bu durumda şu eşitlik geçerlidir:
$$ A a_n - B b_n = a_n (A - B) + B (a_n - b_n) , $$
dolayısıyla $\lvert A a_n - B b_n \rvert \le \lvert A - B \rvert + \lvert a_n - b_n \rvert$ olur. $n$ üzerinden tümevarım kullanın.
:::

::: example ex:chf-wlln (Karakteristik fonksiyonlardan zayıf yasa)
$X_1, X_2, \ldots$ bağımsız ve aynı dağılımlı olsun, $\mathbb{E} \lvert X_1 \rvert < \infty$ ve $\mathbb{E} X_1 = m$ olsun. $\bar X_n = (X_1 + \cdots + X_n)/n$ diyelim. @prop:chf-basic ve @prop:chf-sum gereğince $\bar X_n$ rastgele değişkeninin karakteristik fonksiyonu $\varphi(t/n)^n$ olur. $t$ sabit olsun. $n = 1$ ile @thm:chf-moments gereğince $\varphi(s) = 1 + ims + o(s)$ olur ve @prop:chf-taylor-bound gereğince $e^{ims} = 1 + ims + O(s^2)$ olur. Böylece $\lvert \varphi(t/n) - e^{imt/n} \rvert = o(1/n)$ olur ve @lem:chf-power-gap şunu verir:
$$ \big\lvert \varphi(t/n)^n - e^{imt} \big\rvert \le n \, \big\lvert \varphi(t/n) - e^{imt/n} \big\rvert \to 0 . $$
$e^{imt}$ limiti $m$ noktasındaki nokta kütlesinin karakteristik fonksiyonudur ve süreklidir. @thm:chf-levy-continuity gereğince $\bar X_n \Rightarrow m$ olur. Bu, güçlü yasadan (@prop:slaw-iid-truncation) daha zayıftır ama ispat kesme gerektirmez. Bölümün açılış örneğindeki Cauchy dağılımı için her $n$ değerinde $\varphi(t/n)^n = e^{-\lvert t \rvert}$ olur ve ortalamalar bir değere yerleşmez.
:::

::: check chk:chf-levy
1. $X_n$ rastgele değişkeni $[-n, n]$ üzerinde düzgün olsun. Her $t$ için $\lim \varphi_n(t)$ değerini bulun. $X_n$ dağılımda yakınsar mı?
2. $X_n$, $1/n$ noktasındaki nokta kütlesi olsun. Her $t$ için $\varphi_n(t) \to 1$ olduğunu gösterin ve limit dağılımı adlandırın.
3. @thm:chf-levy-continuity ispatında, tek bir dağılım için $a \to \infty$ iken neden $\mu_n(\{ \lvert x \rvert > a \}) \to 0$ olur?
:::
