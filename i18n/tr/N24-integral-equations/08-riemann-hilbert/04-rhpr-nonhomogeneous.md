---
title: Homojen olmayan problem
source: content/N24-integral-equations/08-riemann-hilbert/04-rhpr-nonhomogeneous.md
source_hash: "12f21f4c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi $g$ sağ tarafı 0 değildir. $\Phi^+ = G\Phi^- + g$ denklemini $X^+ = GX^-$'ye böleriz:
$$ \frac{\Phi^+}{X^+} - \frac{\Phi^-}{X^-} = \frac{g}{X^+} . $$ {#eq:rhpr-divide}
Bu, $\frac{\Phi}{X}$ fonksiyonu için Bölüm 6'nın sıçrama problemidir. Bir çözüm, $\frac{g}{X^+}$'nın Cauchy integralidir. $X$, $\infty$'da büyüyorsa $X$ ile çarpım orada fazla büyük olabilir. $g$ üzerindeki koşullar buradan gelir.

$0 \in D$, $0 < \alpha < 1$ olsun, $G \in C^\alpha(\Gamma)$'nın sıfırı olmasın ve $g \in C^\alpha(\Gamma)$ olsun. $X$ kanonik çözüm olsun. $\frac{1}{X^+}$ fonksiyonu $C^\alpha(\Gamma)$'dadır, dolayısıyla
$$ \Psi(z) = \frac{1}{2\pi i} \int_\Gamma \frac{g(\tau)}{X^+(\tau)} \, \frac{d\tau}{\tau - z} , \qquad \mu_m = \int_\Gamma \frac{g(\tau) \, \tau^m}{X^+(\tau)} \, d\tau \quad (m \ge 0) $$ {#eq:rhpr-moments}
yoğunluğu Hölder sürekli olan bir Cauchy integrali ve onun *momentleridir*. Momentler, $\Psi$'nin $\infty$'daki serisinde görünür. $|z| > \max_{\tau \in \Gamma} |\tau|$ ise $\frac{1}{\tau - z} = -\sum_{m \ge 0} \frac{\tau^m}{z^{m+1}}$'dir ve seri $\tau$'ya göre düzgün yakınsar. Demek ki
$$ \Psi(z) = -\frac{1}{2\pi i} \sum_{m=0}^\infty \frac{\mu_m}{z^{m+1}} . $$ {#eq:rhpr-moment-series}

::: theorem thm:rhpr-nonhomogeneous (Homojen olmayan problem) {lean="none: rests on thm:rhpr-canonical and on the jump formulas, which are not in Mathlib"}
$G$, $g$, $X$ ve $\Psi$ yukarıdaki gibi ve $\kappa = \operatorname{wind} G$ olsun.

1. $\Phi^+ = G\Phi^- + g$'nin çözümleri şu fonksiyonlardır:
$$ \Phi = X \, (\Psi + P) \qquad \text{burada bir polinom: } P . $$ {#eq:rhpr-general}
Bunların $\Phi^+$ ve $\Phi^-$ limitleri $C^\alpha(\Gamma)$'dadır.
2. $\kappa \ge -1$ olsun. Her $g$ için $\infty$'da sınırlı olan bir çözüm vardır. Bunların hepsini, $\deg P \le \kappa$ ile, @eq:rhpr-general verir; burada $\deg P \le -1$, $P = 0$ demektir. Demek ki $\kappa + 1$ serbest sabit vardır ve $\kappa = -1$ için tam olarak bir çözüm vardır.
3. $\kappa \le -2$ olsun. $\infty$'da sınırlı olan bir çözüm, ancak ve ancak $m = 0, 1, \ldots, -\kappa - 2$ için $\mu_m = 0$ ise vardır. Bunlar $-\kappa - 1$ koşuldur. O zaman tek çözüm $\Phi = X\Psi$'dir.
4. $\Phi(\infty) = 0$ olan çözümler için $\kappa + 1$'in yerini $\kappa$ sayısı alır. $\kappa \ge 0$ ise her $g$ için bir çözüm vardır ve $\deg P \le \kappa - 1$'dir. $\kappa \le -1$ ise ancak ve ancak $m = 0, \ldots, -\kappa - 1$ için $\mu_m = 0$ ise bir çözüm vardır. Bunlar $-\kappa$ koşuldur ve $\Phi = X\Psi$ tek çözümdür.
5. Koşullar bağımsızdır: verilen $\nu_0, \ldots, \nu_r$ sayıları için, $m = 0, \ldots, r$ iken $\mu_m = \nu_m$ olan bir $g \in C^\alpha(\Gamma)$ vardır.
:::

İspatın planı dört adımdır:

1. $X\Psi$'nin problemi çözdüğünü kontrol ederiz.
2. İki çözümün farkı homojen problemi çözer, dolayısıyla @thm:rhpr-homogeneous sonlu dereceli bütün çözümleri verir.
3. $\Psi + P$'deki $z$ kuvvetlerini $X$'in $\infty$'daki büyümesiyle karşılaştırırız. Hangi çözümlerin sınırlı olduğunu bu belirler.
4. Bağımsızlık için $g$'yi, $X^+$ ile $\tau$'nun negatif kuvvetlerinin çarpımı olarak seçeriz.

::: proof
*Adım 1.* $\frac{g}{X^+}$ yoğunluğu $C^\alpha(\Gamma)$'dadır. Demek ki @thm:plem-sokhotski-plemelj gereğince $\Psi^+ - \Psi^- = \frac{g}{X^+}$'dır ve
$$ (X\Psi)^+ = X^+ \Psi^- + g = G X^- \Psi^- + g = G \, (X\Psi)^- + g . $$
@thm:plem-privalov gereğince $\Psi$'nin limitleri $C^\alpha(\Gamma)$'dadır, dolayısıyla $X\Psi$'ninkiler de öyledir. $\Psi$, $\infty$'da 0'a yakınsadığından $X\Psi$ orada sonlu derecelidir.

*Adım 2.* $\Phi$ bir çözümse $\Phi - X\Psi$ homojen problemi çözer. @thm:rhpr-homogeneous gereğince bu fark $XP$'dir. Tersine, her $X\Psi + XP$ bir çözümdür. Bu, madde 1'dir.

*Adım 3.* $z^\kappa X(z) \to 1$ olduğundan $\Phi = X(\Psi + P)$ fonksiyonu, ancak ve ancak $z^{-\kappa} (\Psi(z) + P(z))$ orada sınırlıysa $\infty$'da sınırlıdır. $\Psi + P$'nin $\infty$'daki açılımında $P$'nin pozitif kuvvetleri ve sabiti ile @eq:rhpr-moment-series serisinin negatif kuvvetleri vardır. $z^{-\kappa}$ ile çarpım, ancak ve ancak $\Psi + P$'de $j > \kappa$ olan hiçbir $z^j$ kuvveti yoksa sınırlıdır.

- $\kappa \ge -1$ için bu $\deg P \le \kappa$ demektir ve $\kappa = -1$ için $P = 0$ demektir. $\Psi$ üzerinde bir koşul yoktur.
- $\kappa \le -2$ için bu, $P = 0$ olması ve $z^{-1}, z^{-2}, \ldots, z^{\kappa + 1}$ kuvvetlerinin $\Psi$'de görünmemesi demektir. $z^{-m-1}$ kuvvetinin katsayısı $-\frac{\mu_m}{2\pi i}$'dir, dolayısıyla $0 \le m \le -\kappa - 2$ için $\mu_m = 0$'dır.

Bu, madde 2 ve 3'ü ispatlar. $\Phi(\infty) = 0$ için $z^{-\kappa}$ ile çarpım 0'a yakınsamalıdır, dolayısıyla $z^\kappa$ kuvvetine de izin yoktur. $\kappa \ge 0$ için bu $\deg P \le \kappa - 1$'dir. $\kappa \le -1$ için $P = 0$'ı ve $m = -\kappa - 1$'li ek koşulu verir. Bu, madde 4'tür.

*Adım 4.* $g(\tau) = \frac{X^+(\tau)}{2\pi i} \sum_{j=0}^r \nu_j \tau^{-j-1}$ olsun. Bu fonksiyon $C^\alpha(\Gamma)$'dadır. $0 \in D$ olduğundan $\int_\Gamma \tau^{m - j - 1} \, d\tau$ integrali $j = m$ için $2\pi i$, öteki $j$'ler için 0'dır. Demek ki $\mu_m = \nu_m$'dir.
:::

Tablo sayıları bir araya getiriyor. Her satırda ve her sütunda serbest sabitlerin sayısı eksi koşulların sayısı aynı ifadedir: $\kappa + 1$ ya da $\kappa$ (@fig:rhpr-count).

| | $\Phi$, $\infty$'da sınırlı: sabitler | $g$ üzerindeki koşullar | $\Phi(\infty) = 0$: sabitler | $g$ üzerindeki koşullar |
| --- | --- | --- | --- | --- |
| $\kappa \ge 0$ | $\kappa + 1$ | 0 | $\kappa$ | 0 |
| $\kappa = -1$ | 0 | 0 | 0 | 1 |
| $\kappa \le -2$ | 0 | $-\kappa - 1$ | 0 | $-\kappa$ |

::: figure fig:rhpr-count {fig=n24-rhpr-count width=0.95}
$-4$'ten 4'e kadar indeksler için serbest sabitlerin sayısı (yukarıya doğru) ve $g$ üzerindeki koşulların sayısı (aşağıya doğru). Solda: $\infty$'da sınırlı olan çözümler. $\kappa = -1$ için tam olarak bir çözüm vardır ve koşul yoktur. Sağda: $\Phi(\infty) = 0$ olan çözümler. Burada bu, $\kappa = 0$ için olur.
:::

::: example ex:rhpr-nonhomogeneous (İki sağ taraf)
$\Gamma$ birim çember olsun.

*Serbest çözümü olan bir problem.* $G(t) = \frac{2t - 1}{t + 3}$ ve $g(t) = \frac1t$ olsun. @eq:rhpr-rational gereğince $X^+(t) = \frac{2}{t + 3}$'tür, dolayısıyla $\frac{g}{X^+} = \frac{t + 3}{2t} = \frac12 + \frac{3}{2t}$'dir. Sabit içeriye, $\frac{3}{2t}$ dışarıya aittir. Demek ki içeride $\Psi = \frac12$ ve dışarıda $\Psi(z) = -\frac{3}{2z}$'dir. $\infty$'da sınırlı olan çözümler şunlardır:
$$ \Phi(z) = \frac{1 + 2c_0 + 2c_1 z}{z + 3} \quad \text{içeride} , \qquad \Phi(z) = \frac{1}{z - \frac12} \Big( c_0 + c_1 z - \frac{3}{2z} \Big) \quad \text{dışarıda} . $$
Kontrol için $c_0 = c_1 = 0$ alın. O zaman $G\Phi^- + g = -\frac{2t - 1}{t + 3} \cdot \frac{3}{t (2t - 1)} + \frac1t = \frac{1}{t + 3} = \Phi^+$'dır.

*Koşulları olan bir problem.* $G(t) = t^{-3}$ olsun. O zaman $\kappa = -3$, içeride $X = 1$ ve dışarıda $X = z^3$'tür. $\infty$'da sınırlı olan bir çözüm, ancak ve ancak $\int_\Gamma g \, d\tau = 0$ ve $\int_\Gamma g \, \tau \, d\tau = 0$ ise vardır. Bunlar, Fourier katsayıları üzerindeki iki $g_{-1} = g_{-2} = 0$ koşuludur. Sağlanıyorlarsa içeride $\Phi(z) = \sum_{n \ge 0} g_n z^n$ ve dışarıda $\Phi(z) = -\sum_{n \le -3} g_n z^{n + 3}$'tür.
:::

Çember üzerinde momentler Fourier katsayılarıdır: $\frac{g}{X^+} = \sum_k d_k t^k$ ise $\mu_m = 2\pi i \, d_{-m-1}$'dir. `examples/N24/rhp` paketinin `Moments` fonksiyonu onları hesaplar ve böylece bir program, bir problemin çözülebilir olup olmadığına karar verebilir. Kayan noktalı sayılarla momentler neredeyse hiçbir zaman tam olarak 0 değildir. Bu yüzden bir program onları küçük bir sınırla karşılaştırır. Bu sınırın altındaysalar program $X(\Psi + P)$'yi hesaplar. Bu fonksiyon, problemi $g$'ye yakın bir sağ taraf için çözer.

::: pitfall pit:rhpr-plus-one (Bir sabit fazla ya da eksik)
$\kappa = -1$ için $\infty$'da sınırlı olan bir çözüm her zaman vardır, ama $\Phi(\infty) = 0$ olan bir çözüm için bir koşul gerekir. İki kitap $\kappa + 1$ ve $\kappa$ sayılarını veriyorsa farklı sınıflar kullanıyorlardır. Sonraki kısmın tekil denklemleri $\Phi(\infty) = 0$ gerektirir.
:::

::: check chk:rhpr-nonhomogeneous
1. $\kappa = -4$ olsun. Sınırlı bir çözüm için $g$ kaç koşul sağlamalıdır ve $\Phi(\infty) = 0$ olan bir çözüm için kaç koşul sağlamalıdır?
2. Birim çember üzerinde $G(t) = \frac1t$ ve $g(t) = t + \frac1t$ olsun. $\infty$'da sınırlı olan çözümü bulun. $\Phi(\infty) = 0$ mıdır?
3. $\kappa \ge 0$ ve $z_0 \in D$ olsun. $\Phi^+ = G\Phi^- + g$'nin $\infty$'da sınırlı ve $\Phi(z_0) = 0$ olan bir çözümü var mıdır?
:::
