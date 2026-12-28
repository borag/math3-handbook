---
title: "Tanım kümesini kısıtlamak"
source: content/S17-functions-and-graphs/06-inverse/04-finv-restrict.md
source_hash: "4802c7cf"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$x \mapsto x^2$ kare fonksiyonu birebir değildir, bu yüzden tersi yoktur. Ama grafiğinin sağ yarısı yatay doğru testini geçer. Yalnızca $x \ge 0$ girdilerini tutarsak yeni fonksiyonun tersi vardır ve bu ters fonksiyon kareköktür. Bu kısımda tanım kümelerini bu biçimde keseriz.

## Kısıtlamalar

::: definition def:finv-restriction (Kısıtlama)
$f$ bir fonksiyon, $D$ de tanım kümesinin bir alt kümesi olsun. $f$'nin $D$'ye kısıtlaması, tanım kümesi $D$ olan ve kuralı $f$ ile aynı olan fonksiyondur.
:::

**Kısıtlama**lar kuralı korur ve tanım kümesini küçültür. Bir kısıtlamanın grafiği, $f$ grafiğinin $D$ üzerindeki parçasıdır. Birebir bir fonksiyonun kısıtlaması birebirdir. Birebir olmayan bir fonksiyonun birebir kısıtlamaları olabilir ve bu kısıtlamaların tersleri vardır.

::: example ex:finv-square-root (Ters olarak karekök)
$s$, $x \mapsto x^2$ fonksiyonunun $[0, \infty)$ kümesine kısıtlaması olsun. @prop:finv-square-increasing gereğince $s$ artandır, bu yüzden @prop:finv-monotone gereğince birebirdir. Görüntü kümesi $[0, \infty)$'dur, çünkü her $y \ge 0$ için $y = s(\sqrt y)$ olur. $y \ge 0$ için $s^{-1}(y)$ sayısı, $x^2 = y$ olan $x \ge 0$ sayısıdır. Bu, $\sqrt y$ tanımıdır. Yani $s^{-1}(x) = \sqrt x$ olur ve tanım kümesi $[0, \infty)$'dur.

$x \mapsto x^2$ fonksiyonunun $(-\infty, 0]$ kümesine kısıtlaması da birebirdir. Tersi, $y \ge 0$ sayısını $x^2 = y$ olan $x \le 0$ sayısına, yani $-\sqrt y$'ye götürür. @fig:finv-restrict iki kısıtlamayı ve iki tersi gösteriyor.
:::

::: figure fig:finv-restrict {fig=s17-finv-restrict width=1}
(a) $y = x^2$ parabolünün sağ yarısı (düz çizgi) ve yansıması $y = \sqrt x$ (kesikli çizgi). (b) Parabolün sol yarısı (düz çizgi) ve yansıması $y = -\sqrt x$ (kesikli çizgi). Simetri doğrusu $y = x$ noktalı çizilmiştir.
:::

@prop:finv-cancel içindeki iki sadeleştirme kuralı, $s$ kısıtlaması için şöyle okunur: $x \ge 0$ için $\sqrt{x^2} = x$ ve $x \ge 0$ için $(\sqrt x)^2 = x$. Birinci kural kısıtlamayı gerektirir. $x < 0$ için @prop:surd-sqrt-square, $\sqrt{x^2} = |x| = -x$ verir. Bu, Bölüm 5'teki tuzağın yeniden karşımıza çıkmasıdır: karekök alma, kare almanın ters işlemidir, ama yalnızca $[0, \infty)$ üzerinde.

## İkinci dereceden fonksiyonlar

İkinci dereceden bir fonksiyonun grafiği bir paraboldür ve tepe noktasından geçen simetri ekseni onu iki eş parçaya ayırır. Her yarı yatay doğru testini geçer. Tepe noktası biçiminde her yarının tersini bulmak kolaydır.

::: proposition prop:finv-quadratic (Bir parabolün yarısının tersi)
$a > 0$ olsun ve $f(x) = a(x - p)^2 + q$ fonksiyonunun tanım kümesi $[p, \infty)$ olsun. O zaman $f$ artandır, görüntü kümesi $[q, \infty)$'dur ve
$$ f^{-1}(x) = p + \sqrt{\frac{x - q}{a}}, \qquad x \ge q. $$
:::

::: proof
$p \le x_1 < x_2$ olsun. O zaman $0 \le x_1 - p < x_2 - p$ olur. @prop:finv-square-increasing gereğince $(x_1 - p)^2 < (x_2 - p)^2$ olur. $a > 0$ ile çarpın ve $q$ ekleyin: $f(x_1) < f(x_2)$. Yani $f$ artandır.

$y \ge q$ olsun. $y = a(x - p)^2 + q$ denklemini $x \ge p$ için çözeriz. Denklem $(x - p)^2 = \frac{y - q}{a}$ verir ve sağ taraf en az 0'dır. $x - p \ge 0$ olduğundan $x - p = \sqrt{\frac{y - q}{a}}$ elde ederiz. Bu, $x \ge p$ olan tek çözümdür. Yani her $y \ge q$ değeri, $f$'nin yalnızca bir kez aldığı bir değerdir. $y < q$ için çözüm yoktur, çünkü $a(x - p)^2 \ge 0$ olur. Yani görüntü kümesi $[q, \infty)$'dur ve $f^{-1}(y) = p + \sqrt{\frac{y - q}{a}}$ olur.
:::

::: example ex:finv-quadratic (Bir parabolün iki yarısı)
$f(x) = x^2 - 4x + 1$ olsun. $[2, \infty)$ ve $(-\infty, 2]$ kümelerine kısıtlamalarının terslerini bulun.

Tam kareye tamamlayın: $f(x) = (x - 2)^2 - 3$ ve tepe noktası $(2, -3)$'tür. $a = 1$, $p = 2$ ve $q = -3$ ile @prop:finv-quadratic gereğince $[2, \infty)$ kümesine kısıtlamanın tersi, $x \ge -3$ için $2 + \sqrt{x + 3}$'tür.

$(-\infty, 2]$ üzerinde $(x - 2)^2 = y + 3$ denklemini $x - 2 \le 0$ için çözeriz. Bu, $x - 2 = -\sqrt{y + 3}$ verir. Yani $(-\infty, 2]$ kümesine kısıtlamanın tersi, $x \ge -3$ için $2 - \sqrt{x + 3}$'tür. @fig:finv-quad iki yarıyı tersleriyle gösteriyor. Kontrol edin: $f(5) = 6$ ve $2 + \sqrt{6 + 3} = 5$; $f(-1) = 6$ ve $2 - \sqrt{9} = -1$.
:::

::: figure fig:finv-quad {fig=s17-finv-quad width=1}
(a) $y = (x - 2)^2 - 3$ eğrisinin sağ yarısı (düz çizgi) ve tersi $y = 2 + \sqrt{x + 3}$ (kesikli çizgi). (b) Sol yarı (düz çizgi) ve tersi $y = 2 - \sqrt{x + 3}$ (kesikli çizgi). $(2, -3)$ tepe noktası $(-3, 2)$ noktasına gider.
:::

Kısıtlamayı biz seçeriz ama bazı seçimler doğaldır. Kare fonksiyonunda $x \ge 0$ kısmını alırız; böylece ters fonksiyon, bildiğimiz karekök olur. İkinci dereceden bir fonksiyon için tepe noktasının bir yanını tutarız. Tepe noktasının bir yanındaki daha küçük herhangi bir aralık da işe yarar ama hiçbir kazanç olmadan daha küçük bir tanım kümesi verir.

## Günlük hayatta kısıtlamalar

Modeller çoğu zaman anlamla ilgili bir nedenle tanım kümesini kısıtlar. Bir top 45 m yükseklikten düşüyor. $t$ saniye sonra yüksekliği yaklaşık $h(t) = 45 - 5t^2$ metredir. Formül her gerçek $t$ için anlamlıdır ama model yalnızca top düşerken, yani $0 \le t \le 3$ için geçerlidir. $[0, 3]$ üzerinde $h$ azalandır, bu yüzden birebirdir. Tersi, topun $h$ yüksekliğinde olduğu anı verir: $5t^2 = 45 - h$ ve $t \ge 0$ eşitliklerinden $0 \le h \le 45$ için $t = \sqrt{\frac{45 - h}{5}}$ buluruz. Örneğin top 25 m yüksekliğini $\sqrt 4 = 2$ saniye sonra geçer.

::: pitfall pit:finv-forget-restriction (Kısıtlamayı unutmayın)
$2 + \sqrt{x + 3}$ formülü, @ex:finv-quadratic içindeki parabolün sağ yarısına aittir. Bunun $\mathbb{R}$'nin tamamında $x^2 - 4x + 1$ fonksiyonunun tersi olduğunu söylemek yanlıştır: bu fonksiyonun tersi yoktur. Kısıtlamanın tanım kümesini her zaman belirtin ve cevabı bu küme üzerinde kontrol edin. Örneğin $2 + \sqrt{f(0) + 3} = 2 + 2 = 4$ olur, 0 değil, çünkü 0, $[2, \infty)$ içinde değildir.
:::

::: check chk:finv-restrict
1. $f(x) = (x + 1)^2$ fonksiyonunun $[-1, \infty)$ kümesine kısıtlamasının tersini tanım kümesiyle birlikte bulun.
2. $f(x) = x^2 + 6x + 5$ fonksiyonunun $(-\infty, -3]$ kümesine kısıtlamasının tersini bulun.
3. $|x|$ fonksiyonu hangi aralığa kısıtlanırsa tersi $[0, \infty)$ üzerinde $x \mapsto -x$ olur?
:::
