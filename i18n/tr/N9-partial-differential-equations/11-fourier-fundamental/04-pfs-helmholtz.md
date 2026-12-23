---
title: "Laplace ve Helmholtz denklemleri"
source: content/N9-partial-differential-equations/11-fourier-fundamental/04-pfs-helmholtz.md
source_hash: "e67932b8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Sonsuza kadar akan ısı

Her birim zamanda bir birim ısı veren bir kaynak, ısı kaçabiliyorsa, durağan bir sıcaklığa götürür. Geçmişten gelen bütün darbelerin $K_{t-s}$ etkilerini toplarız.

::: proposition prop:pfs-laplace (Üç ya da daha çok boyutta Laplace operatörü) {lean="none: Mathlib has no fundamental solution of the Laplacian as a distribution and no time integral of the heat kernel"}
$n \ge 3$ olsun.

1. $x \ne 0$ için ısı çekirdeğinin zaman üzerinden integrali @def:pgn-phi tanımının $\Phi$ fonksiyonudur:
$$ \int_0^\infty K_t(x) \, dt = \frac{\Gamma(\frac n2 - 1)}{4\pi^{n/2}} \, |x|^{2-n} = \frac{1}{n(n - 2)\omega_n} \, |x|^{2-n} = \Phi(x) . $$ {#eq:pfs-laplace}
2. $\mathbb{R}^n$ üzerinde, distribüsyonlar anlamında $-\Delta\Phi = \delta$'dır.
:::

1\. madde için $s = \frac{|x|^2}{4t}$ koyun. O zaman $dt = -\frac{|x|^2}{4s^2} \, ds$ ve $\int_0^\infty K_t(x) \, dt = \frac{|x|^{2-n}}{4\pi^{n/2}} \int_0^\infty s^{n/2 - 2} e^{-s} \, ds$ olur. Son integral $\Gamma(\frac n2 - 1)$'dir ve $s = 0$'da ancak ve ancak $n > 2$ ise yakınsar. Sabitin ikinci biçimi $n\omega_n = 2\pi^{n/2}/\Gamma(\frac n2)$ ve $\Gamma(\frac n2) = (\frac n2 - 1)\Gamma(\frac n2 - 1)$ eşitliklerinden çıkar. 2. madde için $-\Delta K_t = -\partial_t K_t$ olduğuna dikkat edin. Demek ki $t$ üzerinden integral, $t = 0$'daki değer olan $\delta$ eksi $\infty$'daki değer olan $0$'dır. @exr:pfs-laplace-proof bunu kesinleştirir. N8, $n = 3$ için 1. maddeyi içerir (@eq:fpde-heat-newton); @thm:pgn-newtonian ise 2. maddeyi içerir. @fig:pfs-laplace içindeki resim potansiyelin nasıl dolduğunu gösteriyor.

::: figure fig:pfs-laplace {fig=n9-pfs-laplace width=0.8}
$\mathbb{R}^3$'te $T = \frac1{16}, \frac14, 1, 4$ için $\int_0^T K_t(x) \, dt$ integralleri, $r = |x|$'e göre, ve bunların $\Phi = \frac{1}{4\pi r}$ limiti (kalın). Her $T$ sayısı kendi eğrisinin altındadır. $r = 1$'de limit $\frac{1}{4\pi} = 0.0796$'dır. $T = 4$'e kadar integral orada $0.0576$'ya ulaşır, çünkü ısı yavaş ayrılır.
:::

$\mathbb{R}^2$'de çekirdek yalnızca $\frac{1}{4\pi t}$ gibi düşer ve integral ıraksar. Farklar yakınsar: $x \ne 0$ ve bir $e$ birim vektörü için $\int_0^\infty \big( K_t(x) - K_t(e) \big) \, dt = -\frac{1}{2\pi} \log|x| = \Phi(x)$ elde ederiz.

## Bir tek frekanslı titreşimler

Bir hoparlör bir tek ton çalıyor. $\mathbb{R}^3$'te dalga denkleminin, $k > 0$ ile, $U(x, t) = u(x) e^{-ikt}$ biçimindeki çözümlerini arayın. O zaman $U_{tt} = -k^2 U$'dur, dolayısıyla kaynağın olmadığı yerde $-\Delta u - k^2 u = 0$ olur.

::: definition def:pfs-helmholtz (Helmholtz denklemi ve ışıma koşulu)
$k > 0$ olsun. $\mathbb{R}^3$'ün bir açık kümesi üzerindeki
$$ -\Delta u - k^2 u = f $$ {#eq:pfs-helmholtz}
denklemine, dalga sayısı $k$ olan **Helmholtz denklemi** (Helmholtz equation) denir. $u$ bir yuvarın dışında $C^1$ sınıfından ve $r = |x|$ olsun. **Sommerfeld ışıma koşulu** (Sommerfeld's radiation condition) şudur:
$$ r \Big( \frac{\partial u}{\partial r}(x) - ik \, u(x) \Big) \to 0 \qquad \text{şu durumda: } r \to \infty , \text{ şu yöne göre düzgün olarak: } \frac{x}{r} . $$ {#eq:pfs-sommerfeld}
:::

::: lean def:pfs-helmholtz
:::

$4\pi^2|\xi|^2 - k^2$ sembolü bir küre üzerinde sıfırdır. Ters işaretin, yani $a > 0$ ile $-\Delta u + a^2 u = \delta$'nın sıfırı yoktu ve N8 biricik ılımlı çözüm olan $\frac{e^{-a|x|}}{4\pi|x|}$'i buldu (@prop:tdis-helmholtz). $a = \mp ik$ koyarsak iki aday elde ederiz:
$$ E_k(x) = \frac{e^{ik|x|}}{4\pi|x|} , \qquad \overline{E_k}(x) = \frac{e^{-ik|x|}}{4\pi|x|} . $$ {#eq:pfs-outgoing}
$e^{-ikt}$ çarpanıyla birincisi $\frac{e^{ik(|x| - t)}}{4\pi|x|}$'dir. Tepeleri $0$'dan $1$ hızıyla uzaklaşır (@fig:pfs-helmholtz). İkincisi $e^{-ik(|x| + t)}$ verir; bunun tepeleri merkeze doğru hareket eder. Bir hoparlör dışarıya dalga gönderir. $E_k$ için $\partial_r E_k - ikE_k = -\frac1r E_k$'dir, büyüklüğü $\frac{1}{r^2}$'dir. $\overline{E_k}$ için aynı ifade yaklaşık $-2ik\overline{E_k}$'dir, büyüklüğü $\frac1r$'dir. @eq:pfs-sommerfeld koşulu birincisini tutar, ikincisini reddeder.

::: figure fig:pfs-helmholtz {fig=n9-pfs-helmholtz width=0.95}
$k = 2\pi$ için dışa giden dalga; demek ki dalga boyu $1$'dir. (a) $0$, $\frac18$ ve $\frac14$ zamanlarında $r \operatorname{Re} \big( E_k e^{-ikt} \big) = \frac{1}{4\pi} \cos k(r - t)$ değerleri: tepeler dışarı doğru hareket eder. (b) $u = E_k$ ve $u = \overline{E_k}$ için $r|\partial_r u - iku|$ değerleri. Birincisi $\frac{1}{4\pi r}$'dir ve $0$'a yakınsar. İkincisi $\frac{2k}{4\pi} = 1$'e yakınsar.
:::

::: proposition prop:pfs-helmholtz (Dışa giden çözüm) {lean="none: Mathlib has no fundamental solution of the Helmholtz operator and no Green identity on balls for the radiation condition"}
$k > 0$ olsun.

1. $\mathbb{R}^3$ üzerinde $-\Delta E_k - k^2 E_k = \delta$'dır.
2. $f \in C_c^\infty(\mathbb{R}^3)$ olsun. O zaman $u = E_k * f$, $\mathbb{R}^3$ üzerinde @eq:pfs-helmholtz Helmholtz denklemini çözer ve @eq:pfs-sommerfeld Sommerfeld koşulunu sağlar.
3. $\mathbb{R}^3$ üzerinde $C^2$ sınıfından olan, @eq:pfs-helmholtz denklemini çözen ve @eq:pfs-sommerfeld koşulunu sağlayan, bu $u$'dan başka fonksiyon yoktur. $R \to \infty$ iken $\int_{|x| = R} |\partial_r u - iku|^2 \, dS \to 0$ olduğunu varsaymak yeter.
:::

::: proof
*Madde 1.* Dalga çekirdeğini kullanırız. $\varphi \in C_c^\infty(\mathbb{R}^3)$, $|x| \ge R$ için $0$ olsun ve $\chi \in C_c^\infty(\mathbb{R})$, $[-1, R + 1]$ üzerinde $1$ olsun. $\Box W = \delta$'yı $\varphi(x) e^{ikt} \chi(t)$ ile test edin. $W$'nin desteği üzerinde $|x| = t$'dir. Ayrıca $\varphi(x) \ne 0$ olan yerde zaman $[0, R]$'dedir ve orada $\chi = 1$'dir. Demek ki şu elde edilir:
$$ \varphi(0) = \int_0^\infty \frac{1}{4\pi t} \int_{|x| = t} \big( -k^2\varphi - \Delta\varphi \big) e^{ikt} \, dS \, dt = \int_{\mathbb{R}^3} \frac{e^{ik|x|}}{4\pi|x|} \big( -\Delta\varphi - k^2\varphi \big) \, dx . $$

*Madde 2.* Denklem @prop:lcvx-solve önermesidir. $B(0, \rho)$'nun dışında $f = 0$ olsun; $|x| \ge 2\rho$, $|y| \le \rho$ ve $z = x - y$ olsun. $x' = \frac{x}{|x|}$ ve $z' = \frac{z}{|z|}$ birim vektörleriyle şunu elde ederiz:
$$ (\partial_r - ik) E_k(x - y) = E_k(z) \Big( ik \, (x' \cdot z' - 1) - \frac{x' \cdot z'}{|z|} \Big) . $$
Burada $|z| \ge \frac{|x|}{2}$'dir. Ayrıca $|x' - z'| \le \frac{2|y|}{|x|}$ ve $1 - x' \cdot z' = \frac12|x' - z'|^2 \le \frac{2\rho^2}{|x|^2}$'dir. Demek ki ifade, yalnızca $k$ ve $\rho$'ya bağlı bir $C$ ile, en çok $\frac{C}{|x|^2}$'dir. $f(y)$ ile çarpar ve integral alırız; türev integralin altına girer.

*Madde 3.* $w$ iki çözümün farkı olsun; demek ki $\mathbb{R}^3$ üzerinde $\Delta w = -k^2 w$'dir. @eq:pfs-sommerfeld gereğince ya da daha zayıf olan varsayım gereğince $J(R) = \int_{|x| = R} |\partial_r w - ikw|^2 \, dS \to 0$ olur.

$B(0, R)$ üzerinde $\bar w \nabla w$ alanı için diverjans teoremi şunu verir:
$$ \int_{|x| = R} \bar w \, \partial_r w \, dS = \int_{B(0, R)} \big( |\nabla w|^2 - k^2|w|^2 \big) \, dx . $$
Bu gerçektir. $|a - ikb|^2 = |a|^2 + k^2|b|^2 - 2k \operatorname{Im}(a\bar b)$ olduğundan $J(R) = \int_{|x| = R} (|\partial_r w|^2 + k^2|w|^2) \, dS$ buluruz. Demek ki $I(R) = \int_{|x| = R} |w|^2 \, dS$ en çok $J(R)/k^2$'dir ve $0$'a yakınsar.

$x_0$'ı sabit tutun ve $M(r)$, $M(0) = w(x_0)$ ile, $w$'nin $\partial B(x_0, r)$ küresi üzerindeki ortalaması olsun. @lem:plp-mean-derivative gereğince $4\pi r^2 M'(r) = \int_{B(x_0, r)} \Delta w \, dx = -k^2 \int_0^r 4\pi s^2 M(s) \, ds$'dir. Demek ki $(r^2 M')' = -k^2 r^2 M$, yani $r > 0$ için $(rM)'' = -k^2 (rM)$'dir. $r \to 0$ iken $rM \to 0$ ve $(rM)' \to w(x_0)$ olur. Buradan $rM(r) = w(x_0) \frac{\sin kr}{k}$ çıkar. Cauchy-Schwarz eşitsizliği gereğince $4\pi r^2|M(r)|^2 \le \int_{\partial B(x_0, r)} |w|^2 \, dS$'dir. $\int \sin^2 kr \, dr = \frac{\pi}{2k}$ olan $R \le r \le R + \frac\pi k$ üzerinden integral alırız:
$$ \frac{4\pi}{k^2} \cdot \frac{\pi}{2k} \, |w(x_0)|^2 \le \int_{R \le |x - x_0| \le R + \pi/k} |w|^2 \, dx \le \int_{R - |x_0|}^{R + \pi/k + |x_0|} I(r) \, dr . $$
Son aralığın uzunluğu $R$'ye bağlı değildir ve $I(r) \to 0$'dır. $R \to \infty$ olsun. Demek ki $w(x_0) = 0$'dır.
:::

Sonsuzdaki büyüklük karar vermez. $\frac{\sin k|x|}{|x|}$ fonksiyonu kaynaksız denklemi çözer ve $0$'a yakınsar. İçe gelen bir dalga ile dışa giden bir dalganın toplamıdır.

::: check chk:pfs-helmholtz
1. Şu cümledeki hata hangisidir: “@eq:pfs-laplace gereğince $\Delta\Phi = \delta$'dır”?
2. $\frac{\cos k|x|}{4\pi|x|}$, $\mathbb{R}^3$ üzerinde hangi denklemi çözer? Dışa giden midir?
3. Madde 3'ün ispatı $-\Delta u = 0$ için, yani $k = 0$ için nerede başarısız olur? Bu durumda hangi $u$'lar koşulu sağlar?
:::
