---
title: "Riemann problemi ve uzun zamanlar"
source: content/N9-partial-differential-equations/10-conservation-laws/07-pcs-riemann.md
source_hash: "b07bcfa9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@eq:pcs-law probleminin, $u_-$ ve $u_+$ gibi iki sayı ile verilen
$$ g(x) = u_- \ \text{ şunun için: } x < 0 , \qquad g(x) = u_+ \ \text{ şunun için: } x > 0 $$ {#eq:pcs-riemann-data}
verileriyle ele alınan hâline **Riemann problemi** (Riemann problem) denir. Veriler her ölçekte aynı görünür, dolayısıyla çözüm yalnızca $\frac xt$'ye bağlıdır. Bu problem, daha uzun çözümlerin ve @sec:pcs-godunov içindeki sayısal yöntemin yapı taşıdır.

::: theorem thm:pcs-riemann (Riemann problemi) {lean="none: needs the entropy solution theory with jumps and fans, which Mathlib does not have"}
$f \in C^1(\mathbb{R})$ kesin dışbükey olsun. @eq:pcs-riemann-data verileriyle entropi çözümü şudur:

1. $u_- = u_+$ ise, sabit;
2. $u_- > u_+$ ise, $s = \frac{f(u_+) - f(u_-)}{u_+ - u_-}$ hızıyla, $x < st$ için $u = u_-$ ve $x > st$ için $u = u_+$ olan şok;
3. $u_- < u_+$ ise, @prop:pcs-fan önermesinin yelpazesi.

$f$ kesin içbükeyse şok $u_- < u_+$ durumuna, yelpaze $u_- > u_+$ durumuna aittir.
:::

::: proof
@cor:pcs-unique gereğince en çok bir entropi çözümü vardır. Demek ki yalnızca bu fonksiyonların entropi çözümü olduğunu kontrol ederiz. Her durumda, bir $C$ sabitiyle, $|x| \ge Ct$ için $u = g$'dir, dolayısıyla $|u(x, t) - g(x)|$'in integrali en çok $2C|u_+ - u_-|t$'dir ve veriler alınır. 1. madde açıktır.

Madde 2. $u_- > u_+$ için @eq:pcs-chord kiriş koşulu sağlanır, çünkü dışbükey bir fonksiyonun grafiği kirişlerinin altında kalır. $\sigma(t) = st$ ve $D = \mathbb{R} \times (0, \infty)$ ile @prop:pcs-entropy-jump, @eq:pcs-entropy eşitsizliğini verir.

Madde 3. $u = \varphi(\frac xt)$ yelpaze ve $k$ bir sayı olsun. O zaman $\max(\varphi, k)$, $\max(u_-, k)$ ve $\max(u_+, k)$ değerleri için @prop:pcs-fan önermesinin fonksiyonudur ya da bir sabittir. Aynısı $\min(\varphi, k)$ için de doğrudur. Demek ki $\max(u, k)$ da $\min(u, k)$ da $t > 0$ için integral denklemini sağlar. @eq:pcs-max-min gereğince iki denklemin farkı, eşitlikle birlikte, @eq:pcs-entropy olur.

$f$ kesin içbükeyse $v(x, t) = -u(x, t)$ ve $F(v) = -f(-v)$ olsun. O zaman $F$ kesin dışbükeydir ve $u$'nun $f$ için bir entropi çözümü olması ancak ve ancak $v$'nin $F$ için bir entropi çözümü olmasıyla mümkündür: $u$ ve $k$ için olan eşitsizlik, $v$ ve $-k$ için olandır. İki değerin sırası tersine döner.
:::

## Buluşan şoklar

Riemann problemlerinden daha uzun çözümleri elle kurabiliriz. İki dalganın buluştuğu yerde yeniden başlarız.

::: example ex:pcs-merge (Birleşen iki şok)
Burgers denklemi için $x < 0$ iken $g = 2$, $0 < x < 1$ iken $g = 1$ ve $x > 1$ iken $g = 0$ olsun. Birinci şokun hızı $\frac{2 + 1}{2} = \frac32$, ikincininki $\frac{1 + 0}{2} = \frac12$'dir. $\frac32 t = 1 + \frac12 t$ olduğunda, yani $t = 1$ ve $x = \frac32$'de buluşurlar. O andan sonra veriler, solda $2$ ve sağda $0$ olan bir Riemann probleminin verileridir. Demek ki hızı $1$ olan bir tek $x = \frac32 + (t - 1) = t + \frac12$ şoku vardır (@fig:pcs-merge). Bütün sıçramalar aşağı doğrudur, dolayısıyla @prop:pcs-entropy-jump $(\frac32, 1)$ noktasından uzakta uygulanır ve bir tek noktanın zararı yoktur (@sec:pcs-integral).

$x < \frac12$ için $2$ ve $x > \frac12$ için $0$ verileri, $1$ zamanından itibaren aynı çözümü verir. Ortadaki durum iz bırakmadan kaybolmuştur.
:::

::: figure fig:pcs-merge {fig=n9-pcs-merge width=0.7}
@ex:pcs-merge örneğinin çözümü, $(x, t)$ düzleminde, üç bölgedeki değerleriyle ve ince karakteristiklerle. Şoklar (kalın) $(\frac32, 1)$ noktasında birleşir.
:::

::: example ex:pcs-box (Bir yelpazeyle buluşan bir şok)
Burgers denklemi için $[0, 1]$ üzerinde $g = 1$ ve başka yerlerde $g = 0$ olsun. $x = 0$'da veriler yükselir ve $x = 0$ ile $x = t$ arasında bir $u = \frac xt$ yelpazesi başlar. $x = 1$'de veriler alçalır ve $\frac12$ hızıyla bir şok başlar. Yelpazenin $x = t$ ön kenarı, $x = 1 + \frac t2$ şokuyla $t = 2$ ve $x = 2$'de buluşur.

Bu zamandan sonra şokun solundaki değer $\frac{\sigma}{t}$, sağındaki değer $0$'dır. Demek ki şok şunu izler:
$$ \sigma'(t) = \frac{\sigma(t)}{2t} , \qquad \sigma(2) = 2 , \qquad \text{bu da şunu verir: } \sigma(t) = \sqrt{2t} . $$ {#eq:pcs-box-shock}
Çözüm $0 < x < \sqrt{2t}$ için $\frac xt$, başka yerlerde $0$'dır (@fig:pcs-box). Miktar aynı kalır: $\int_0^{\sqrt{2t}} \frac xt \, dx = 1$. En büyük değer $\sqrt{2/t}$'dir.
:::

::: figure fig:pcs-box {fig=n9-pcs-box width=0.75}
$[0, 1]$ üzerinde $1$ verileri için çözüm. Yelpaze boyalıdır. Şok (kalın) $x = 1$'de $\frac12$ hızıyla başlar, yelpazenin kenarıyla $(2, 2)$'de buluşur ve ondan sonra $x = \sqrt{2t}$'yi izler.
:::

::: example ex:pcs-sine-shock (Kırıldıktan sonra sinüs dalgası)
$g(x) = \sin x$ ile $u_t + uu_x = 0$ olsun. @ex:pfo-breaking-sine gereğince çözüm $t = 1$'e kadar pürüzsüzdür ve $x = \pi$'de kırılır. $t > 1$ olsun. $u(2\pi - x, t) = -u(x, t)$ simetrisi nedeniyle, $x = \pi$'de duran, solunda $w$ ve sağında $-w$ değerleri olan bir şok ararız. Hızı, olması gerektiği gibi, $\frac{w - w}{2} = 0$'dır.

$\xi = \pi - z$'den çıkan karakteristik $\sin z$ değerini taşır ve $t$ anında $x = \pi$'ye şu durumda varır:
$$ z = t \sin z . $$ {#eq:pcs-sine-shock}
$t > 1$ için bunun $(0, \pi)$'de tek bir $z$ çözümü vardır, çünkü $\frac{z}{\sin z}$, $1$'den $\infty$'a artar. $\xi \mapsto \xi + t\sin \xi$ dönüşümü, $|\xi| \le \pi - z$'den $|x| \le \pi$'ye bir birebir örten dönüşümdür: $1 + t\cos \xi$ türevi en az $1 - t\cos z = 1 - z\cot z > 0$'dır. Demek ki $u$ şokların arasında pürüzsüzdür ve $2\pi$ periyotludur. Sıçrama aşağı doğrudur ve yüksekliği $2w = 2\sin z = \frac{2z}{t}$'dir. $t = \frac\pi2$ için $z = \frac\pi2$ ve en büyük yükseklik olan $2$'yi elde ederiz. $t = 2$ için $z = 1.8955$ ve $w = 0.9477$ elde ederiz. Büyük $t$ için $z$, $\pi$'ye yakındır ve yükseklik $\frac{2\pi}{t}$ gibi düşer.
:::

## Uzun zamanlar

@ex:pcs-box içinde yükseklik $\frac{1}{\sqrt t}$ gibi düşer. Bu genel bir olgudur.

::: proposition prop:pcs-decay (Azalma) {lean="none: needs the Lax-Oleinik formula, which Mathlib does not have"}
$f \in C^2(\mathbb{R})$, $f'' \ge \theta > 0$ ile verilsin, $g$ sınırlı ve integrallenebilir olsun ve $u$, @eq:pcs-lax-oleinik çözümü olsun. O zaman bütün $t > 0$ ve $x \notin N_t$ için şu geçerlidir:
$$ |u(x, t)| \le \Big( \frac{2}{\theta t} \int_{-\infty}^\infty |g(y)| \, dy \Big)^{1/2} . $$ {#eq:pcs-decay}
:::

İspatın düşüncesi: $u(x, t) = w > 0$ ise, @eq:pcs-one-sided gereğince $u$, $x$'in hemen solunda küçük olamaz. Oradaki değerler en az, yüksekliği $w$ ve tabanı $\theta tw$ olan bir üçgen oluşturur. Bunun $\frac12 \theta tw^2$ alanı en çok $\int |u(y, t)| \, dy \le \int |g| \, dy$'dir. @exr:pcs-decay-proof ayrıntıları sorar. $[0, 1]$ üzerinde $1$ verileri için sınır $\sqrt{2/t}$'dir, dolayısıyla sabit iyileştirilemez.

Kompakt destekli veriler için, Burgers denkleminin çözümü uzun bir zaman sonra iki şok arasında yaklaşık olarak $\frac xt$, dışarıda $0$'dır. Grafik N harfine benzer ve fonksiyona [N dalgası]{.idx} denir. @fig:pcs-n-wave içindeki resim bir örnek gösteriyor; @exr:pcs-lax1957 alıştırmasında bunu ispatlayacaksınız. Verilerden yalnızca iki sayı hayatta kalır.

::: figure fig:pcs-n-wave {fig=n9-pcs-n-wave width=0.9}
$(-1, 0)$ üzerinde $g = -1$, $(0, 1)$ üzerinde $g = 2$ ve başka yerlerde $g = 0$ ile $u_t + uu_x = 0$'ın çözümü, $t = 0$, $2$ ve $8$ zamanlarında. $t = 2$'den itibaren $-\sqrt{2t} < x < 2\sqrt t$ için $u = \frac xt$, dışarıda $u = 0$'dır. İki üçgenin alanları $1$ ve $2$ olarak kalır.
:::

::: check chk:pcs-riemann
1. $f(u) = u^4$ için Riemann problemini $u_- = 1$, $u_+ = 0$ ile ve $u_- = 0$, $u_+ = 1$ ile çözün.
2. @ex:pcs-box içindeki çözümün en büyük değeri hangi zamanda $\frac12$'ye eşittir?
3. $[0, 1]$ üzerinde $g = 1$ verileri için, $t = 8$ anında verilerden geriye ne kalır: değerler hangi $y$ noktalarından gelir?
:::
