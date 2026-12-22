---
title: "Çözümler"
source: content/N9-partial-differential-equations/03-laplace-equation/solutions.md
source_hash: "2965a226"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:plp-opening
1. Her $c$ için: Laplasyen $2 - 2 = 0$'dır; $xy$ ve $z$ hiçbir şey eklemez.
2. Fonksiyon, $A + B = 1$ ve $\frac{A}{2} + B = 0$ olmak üzere $\frac{A}{r} + B$'dir. Demek ki $A = 2$, $B = -1$'dir ve $r = \frac32$'deki değer $\frac43 - 1 = \frac13$'tür.
3. Birincisi, $R = -I$ ile @prop:plp-rotation gereğince harmoniktir. İkincisinin Laplasyeni $2|\nabla u|^2$'dir. Yalnızca her yerde $\nabla u = 0$ ise, dolayısıyla yalnızca sabit $u$ için harmoniktir.
:::

::: answer chk:plp-mean-values
1. Simetri gereğince $x_1^2, \dots, x_n^2$'nin ortalamaları eşittir ve toplamları $r^2$'dir. Demek ki her biri $\frac{r^2}{n}$'dir. $x_2$'nin ortalaması $0$'dır, dolayısıyla $3x_1^2 - x_2$'nin ortalaması $\frac{3r^2}{n}$'dir.
2. Hayır. Yuvar, $u$'nun tanımlı olmayabileceği $0$ noktasını içerir. $u = \log |x|$ için böyle bir çember üzerindeki ortalama $\log r$'dir ve $\log r > \log |x|$'tir. Gerçekten de $s = |x|/r < 1$ ve $e$ bir birim vektör olsun. Simetri gereğince $\log|x + r\xi| - \log r$'nin birim çember üzerindeki ortalaması, $\log |e + s\xi|$'nin ortalamasıdır. $y \mapsto \log |e + y|$ fonksiyonu $|y| < 1$ için harmoniktir, dolayısıyla bu ortalama $\log |e| = 0$'dır.
3. @eq:plp-mollified içinde $\psi_\varepsilon(s)$ çarpanı $x$ çevresindeki her küre üzerinde sabittir. Demek ki küre üzerindeki integralin dışına çıkar ve $u$'nun ortalaması kalır.
:::

::: answer chk:plp-maximum
1. Hayır. O zaman $1$, $\bar U$ üzerindeki maksimum olurdu, ona $U$'da ulaşılırdı ve $u$, $U$ ve $\bar U$ üzerinde sabit olurdu. Ama hem $0$ hem $1$ birer sınır değeridir.
2. @cor:plp-uniqueness gereğince en çok $0.01$.
3. $F = 1$, $R = 1$ ve $n = 3$ ile @eq:plp-bound gereğince $|u(x)| \le \frac16 (1 - |x - c|^2) \le \frac16$'dır.
:::

::: answer chk:plp-hopf
1. Negatiftir. $-u$ için güçlü maksimum ilkesi yuvarın içinde $u > u(z)$ verir. Demek ki Hopf lemması $-u$'ya uygulanır ve $\partial_\nu(-u)(z) > 0$ verir.
2. Veriler $n\omega_n = \int h \, dS = -\int f \, dx = -f \omega_n$ eşitliğini sağlamalıdır, dolayısıyla $f = -n$'dir. O zaman $u = \frac12 |x|^2$ bir çözümdür, çünkü $\Delta u = n$'dir ve küre üzerinde $\partial_\nu u = |x| = 1$'dir.
3. Merkezin yakınında $\Delta v < 0$'dır, dolayısıyla maksimum ilkesi orada $u + \eta v$'ye uygulanamaz. Halka ayrıca, üzerinde $u$'nun $u(z)$'den belirli bir $m$ miktarı kadar aşağıda olduğu bir iç küre verir.
:::

::: answer chk:plp-derivatives
1. Her $r < 1$ için $|\nabla u(0)| \le \frac{4}{\pi r}$'dir. Demek ki $|\nabla u(0)| \le \frac4\pi \approx 1.27$'dir. $u = x_1$ için değer $1$'dir.
2. Evet. $5 + \sqrt{|x|} \le 6(1 + |x|)$ olduğundan @cor:plp-liouville sonucunun 2. maddesi $u$'nun afin olduğunu gösterir. Sabit olmayan bir afin fonksiyon, bir doğru boyunca $|x|$ gibi büyür; bu, $\sqrt{|x|}$'ten daha hızlıdır.
3. @prop:plp-analytic önermesinden sonraki açıklama gereğince $0$'dır: $\mathbb{R}^2$ bağlantılıdır.
:::

::: answer chk:plp-harnack
1. $\frac{\rho}{R} = \frac13$ ile @eq:plp-harnack-r3 sınırları $\frac{2/3}{16/9} = \frac38$ ve $\frac{4/3}{4/9} = 3$'tür. Demek ki $\frac34 \le u(x) \le 6$'dır.
2. Dizi, $x_1 < 0$ olan yerde artan değildir. $u_k \le u_{k+1}$ eşitsizliği $U$'nun tamamında sağlanmalıdır.
3. $(-1, 1)$ üzerinde bir $u \ge 0$ afin fonksiyonu, $|b| \le a$ olmak üzere $a + bx$'tir. $\frac{a + |b|/2}{a - |b|/2}$ oranı $|b| = a$ için en büyüktür ve o zaman $3$'tür. Demek ki $C = 3$'tür.
:::

::: answer chk:plp-weyl
1. Evet. $x_1$'i rasyonel olan noktaların kümesi sıfır ölçülüdür, dolayısıyla integraller $x_2$'nin integralleridir ve $x_2$ harmoniktir. Demek ki $v = x_2$'dir.
2. $\varphi \in C_c^\infty(U)$, $K$ kompakt kümesinin dışında sıfır olsun. O zaman $\int_U u_k \, \Delta\varphi \, dx = 0$'dır ve $\big| \int_U (u - u_k) \Delta\varphi \, dx \big| \le \max |\Delta\varphi| \int_K |u - u_k| \, dx \to 0$ olur. Demek ki @eq:plp-weyl $u$ için geçerlidir ve @thm:plp-weyl iddiayı verir.
3. $u$ fonksiyonu $U$ üzerinde integrallenebilir olmayabilir; yalnızca kompakt alt kümeler üzerinde integrallenebilirdir. Ayrıca $\partial U$'ya yakın $x$ için $B(x, \varepsilon)$ yuvarı $U$'nun dışına taşar ve o zaman $\psi$, $C_c^\infty(U)$'da değildir.
:::

::: answer chk:plp-subharmonic
1. Laplasyen $2 + 2a$'dır. @prop:plp-subharmonic-rules gereğince fonksiyon ancak ve ancak $a \ge -1$ ise alt harmoniktir.
2. Hayır. $\max(x_1, 0)$ fonksiyonu $\mathbb{R}^n$ üzerinde alt harmoniktir ve bir yarı uzay üzerinde $0$'dır.
3. Küre üzerindeki değerler $1$'dir, dolayısıyla $h = 1$'dir. Yükseltme yuvar üzerinde $1$, dışarıda $|x|^2$'dir.
:::

::: answer chk:plp-discrete
1. Dört bilinmeyen vardır. Simetri gereğince üstteki ikisinin değeri aynı bir $a$, alttaki ikisinin değeri aynı bir $b$'dir. O zaman $4a = 1 + a + b$ ve $4b = a + b$'dir. Demek ki $a = 3b$ ve $9b = 1 + b$'dir. Bu, $b = \frac18$ ve $a = \frac38$ verir.
2. $N^2 \ge \frac{\pi^4}{48} \cdot 10^6$ olması gerekir, dolayısıyla $N \ge 1425$'tir. Tabloya göre oradaki fonksiyon için gerçek hata daha küçüktür.
3. @eq:plp-energy-step gereğince $J$'yi değiştirmez. Çözüm, $J$'nin biricik minimum noktasıdır, dolayısıyla başka bir başlangıcın $J$'si daha büyüktür. Değerler çözüme yakınsayamaz, çünkü $J$ süreklidir. Başka değerlere de yakınsayamazlar. Bir limitte bütün $2d$ değişimleri $0$ olurdu, dolayısıyla bütün denklemler sağlanırdı ve limit çözüm olurdu.
:::

::: answer chk:plp-c1-link
1. $\omega_{\mathrm{opt}} = 1.9391$ ve $\rho = 0.9391$'dir. Tarama sayısı yaklaşık $\log 10 / (-\log 0.9391) = 37$'dir.
2. $|\Delta_h E| \le \tau$ iken $AE = -h^2 \Delta_h E$'dir. Demek ki $|E| \le \frac{\tau}{8}$, $A^{-1}$'in maksimum normunun en çok $\frac{1}{8h^2} = \frac{N^2}{8}$ olduğunu söyler.
:::

## Alıştırmalar

::: solution exr:plp-which
1. $6x - 6x = 0$: harmonik.
2. $4e^{2x} \sin y - e^{2x} \sin y = 3e^{2x} \sin y$: harmonik değil.
3. $2 + 2 - 4 = 0$: harmonik.
4. Harmonik: bu, $n = 4$ ile $|x|^{2 - n}$'dir. @eq:plp-radial-laplacian gereğince Laplasyen $6r^{-4} + \frac3r (-2r^{-3}) = 0$'dır.
5. $2r^{-3} + \frac1r (-r^{-2}) = r^{-3}$: harmonik değil.
:::

::: solution exr:plp-constant
Laplasyen $2 + 2 + 2a$'dır. $a = -2$ için $0$'dır. Fonksiyon ancak ve ancak $4 + 2a \ge 0$ ise, yani $a \ge -2$ için alt harmoniktir.
:::

::: solution exr:plp-mean
Simetri gereğince $x^2$, $y^2$ ve $z^2$'nin ortalamaları eşittir ve toplamları $1$'dir. $y$'nin ortalaması $0$'dır. Demek ki ortalama $\frac13$'tür.

İkinci kürenin bir noktası, $|\xi| = 1$ olmak üzere $(1 + 2\xi_1, 2 + 2\xi_2, 2\xi_3)$'tür. Fonksiyon orada $1 + 4\xi_1 + 4\xi_1^2 + 6 + 6\xi_2$'dir. Ortalaması $1 + \frac43 + 6 = \frac{25}{3}$'tür. Merkezdeki değer $7$'dir. $x^2$ fonksiyonu harmonik değildir, dolayısıyla iki sayı farklıdır.
:::

::: solution exr:plp-max-disc
Fonksiyon harmoniktir, dolayısıyla maksimum ve minimum çember üzerindedir. Orada $x^2 - y^2 = \cos 2\theta$'dır. $1$ maksimumuna $(\pm 1, 0)$'da, $-1$ minimumuna $(0, \pm 1)$'de ulaşılır. Fonksiyon sabit değildir ve disk bağlantılıdır, dolayısıyla içeride başka nokta yoktur.
:::

::: solution exr:plp-radial
1. $x \ne 0$ için $\frac{\partial r}{\partial x_j} = \frac{x_j}{r}$'dir, dolayısıyla $u_{x_j} = \varphi'(r) \frac{x_j}{r}$'dir. O zaman şu geçerlidir:
$$ u_{x_j x_j} = \varphi''(r) \frac{x_j^2}{r^2} + \varphi'(r) \Big( \frac1r - \frac{x_j^2}{r^3} \Big) . $$
$j$ üzerinden toplayın. $\sum x_j^2 = r^2$ olduğundan toplam $\varphi'' + \varphi' \big( \frac{n}{r} - \frac1r \big)$'dir.
2. $\frac{d}{dr} \big( r^{n-1} \varphi' \big) = r^{n-1} \big( \varphi'' + \frac{n-1}{r} \varphi' \big)$'dir. Demek ki $u$, ancak ve ancak $r^{n-1} \varphi'(r)$, $(a, b)$ üzerinde bir $c$ sabitiyse, yani $\varphi'(r) = c r^{1-n}$ ise harmoniktir. $n = 2$ için bu $\varphi = c \log r + B$'dir. $n \ge 3$ için $\varphi = \frac{c}{2 - n} r^{2-n} + B$'dir. $A = c$ ve $A = \frac{c}{2-n}$ ile @eq:plp-radial elde ederiz.
:::

::: solution exr:plp-square-harmonic
$\Delta(u^2) = 2|\nabla u|^2 + 2u \Delta u = 2|\nabla u|^2$'dir. Demek ki $U$ üzerinde $\nabla u = 0$'dır ve $u$, bağlantılı $U$ kümesi üzerinde sabittir. $U$ bağlantılı değilse $u$ her bileşen üzerinde sabittir ve sabitler farklı olabilir: o zaman $u$ ve $u^2$'nin ikisi de harmoniktir.
:::

::: solution exr:plp-ball-source
$g = 0$, $F = 1$, $c = 0$, $R = 1$ ile @prop:plp-bound önermesinin 2. maddesi $u \le \frac{1 - |x|^2}{2n}$ verir. $0$ ve $u$ ile 1. madde $u \ge 0$ verir. $v = \frac{1 - |x|^2}{2n}$ fonksiyonunun kendisi bir çözümdür: $-\Delta v = \frac{2n}{2n} = 1$ ve küre üzerinde $v = 0$'dır. Teklik gereğince $u = v$'dir ve üst sınıra her yerde ulaşılır.
:::

::: solution exr:plp-gradient-subharmonic
Türevler için $u_i$ ve $u_{ij}$ yazın. Her $u_i$, @cor:plp-smooth gereğince harmoniktir, dolayısıyla $\Delta(u_i^2) = 2|\nabla u_i|^2$'dir. $i$ üzerinden toplam şunu verir:
$$ \Delta |\nabla u|^2 = 2 \sum_{i,j} u_{ij}^2 \ge 0 . $$
@prop:plp-subharmonic-rules gereğince $|\nabla u|^2$ alt harmoniktir. Bağlantılı $U$ kümesinin bir noktasında maksimumu varsa sabittir. O zaman bütün $u_{ij}$'ler $0$'dır, bütün $u_i$'ler sabittir ve $u$ afindir. Demek ki başka $u$'lar için $|\nabla u|$ fonksiyonunun $U$'da maksimumu yoktur. Kaynağı olmayan bir alanın en büyük şiddeti sınırdadır.
:::

::: solution exr:plp-positive
$x, y \in \mathbb{R}^n$ ve $d = |x - y|$ olsun. $R > 0$ için $B(x, R) \subseteq B(y, R + d)$'dir. $u > 0$ olduğundan iki yuvar üzerindeki ortalama değer özelliği şunu verir:
$$ u(x) \le \frac{1}{\omega_n R^n} \int_{B(y, R + d)} u \, d\xi = \Big( \frac{R + d}{R} \Big)^n u(y) . $$
$R \to \infty$ olsun. O zaman $u(x) \le u(y)$'dir. Noktalar rollerini birbiriyle değiştirebilir, dolayısıyla $u(x) = u(y)$'dir.

$u \le M$ ise $M + 1 - u$ harmonik ve pozitiftir, dolayısıyla sabittir.
:::

::: solution exr:plp-gradient
1. $B = B(x, r)$ olsun. $e \cdot \nabla u = \operatorname{div}(ue)$ fonksiyonu @cor:plp-smooth gereğince harmoniktir. Ortalama değer özelliği ve $F = ue$ ile @eq:plp-divergence gereğince şu geçerlidir:
$$ e \cdot \nabla u(x) = \frac{1}{\omega_n r^n} \int_B \operatorname{div}(ue) \, dy = \frac{1}{\omega_n r^n} \int_{\partial B} u \, (e \cdot \nu) \, dS . $$
Burada $|e \cdot \nu| \le 1$'dir ve $\partial B$'nin alanı $n \omega_n r^{n-1}$'dir. Demek ki $|e \cdot \nabla u(x)| \le \frac{n}{r} \max_{\partial B} |u|$'dur. $\nabla u(x) \ne 0$ ise $e = \nabla u(x)/|\nabla u(x)|$ alın.
2. Aynı formül, $\mu$, $|e \cdot \nu|$'nün küre üzerindeki ortalaması olmak üzere $|e \cdot \nabla u(x)| \le \frac{n}{r} \max_{\partial B} |u| \cdot \mu$ verir. $n = 3$ için, @ex:plp-shell örneğindeki gibi $t = e \cdot \nu$ ile, $\mu = \frac12 \int_{-1}^1 |t| \, dt = \frac12$'dir. Sınır $\frac{3}{2r} \max_{\partial B} |u|$'dur.
:::

::: solution exr:plp-polynomial
$|\alpha| = m = k + 1$, $x \in \mathbb{R}^n$ ve $r > 0$ olsun. $\bar B(x, r)$ üzerinde $|u| \le C(1 + |x| + r)^k$'dir. @eq:plp-derivative-bound gereğince şu geçerlidir:
$$ |D^\alpha u(x)| \le \Big( \frac{nm}{r} \Big)^{k+1} C (1 + |x| + r)^k . $$
$r \to \infty$ iken sağ taraf $0$'a yakınsar. Demek ki $k + 1$ mertebeli bütün türevler $\mathbb{R}^n$ üzerinde $0$'dır. $0$'daki Taylor formülünün (@thm:taylor-higher-order-rn teoreminin 1. maddesi) kalanı $0$'dır, dolayısıyla $u$, derecesi en çok $k$ olan kendi Taylor polinomudur.
:::

::: solution exr:plp-removable
1. $0 < |x| < \rho$ için $w = u - h$ olsun. İki fonksiyon da sınırlıdır, dolayısıyla $|w| \le K$'dir; $w$ ayrıca $|x| = \rho$'ya kadar süreklidir ve orada değeri $0$'dır. $n = 2$ için $G(x) = \log \frac{\rho}{|x|}$, $n \ge 3$ için $G(x) = |x|^{2-n} - \rho^{2-n}$ olsun. @prop:plp-radial gereğince $G$ harmoniktir. $0 < |x| < \rho$ için pozitiftir, $|x| = \rho$ için $0$'dır ve $x \to 0$ iken $G \to \infty$ olur.
   $\varepsilon > 0$ olsun. Küçük $\delta > 0$ için $|x| = \delta$ küresi üzerinde $\varepsilon G \ge K$'dir. Demek ki $\delta < |x| < \rho$ halkasının iki sınır küresinde de $\pm w - \varepsilon G \le 0$'dır. Maksimum ilkesi gereğince halkada $|w| \le \varepsilon G$'dir. $\delta$ istediğimiz kadar küçük olabildiğinden bu, $0 < |x| < \rho$ için geçerlidir. $\varepsilon \to 0$ olsun. O zaman $w = 0$'dır, dolayısıyla $0 < |x| < \rho$ için $u = h$'dir. $h$ fonksiyonu $0$'da da harmoniktir ve $u$'yu genişletir.
2. Sınır yalnızca küçük küre üzerinde $\varepsilon G \ge |w|$ için kullanılır. $n \ge 3$ için $x \to 0$ iken $|x|^{n-2} u(x) \to 0$ olması yeterlidir. $|x|^{2-n}$ fonksiyonu, bu limitten daha azının istenemeyeceğini gösterir.
:::

::: solution exr:plp-exterior
1. @prop:plp-radial gereğince $n = 2$ için $\log |x|$, $n \ge 3$ için $1 - |x|^{2-n}$ alın. $u = 0$ ile birlikte bu, sınır değerleri aynı olan iki çözüm verir.
2. $w$, iki çözümün farkı olsun. $E$ üzerinde harmoniktir, $|x| = 1$ için $0$'dır ve sonsuzda $0$'a yakınsar. $\varepsilon > 0$ olsun ve $|x| \ge S$ için $|w| \le \varepsilon$ olan bir $S$ alın. $1 < |x| < S$ üzerinde maksimum ilkesi gereğince orada $|w| \le \varepsilon$'dur. Demek ki her $\varepsilon$ için $E$ üzerinde $|w| \le \varepsilon$'dur ve $w = 0$'dır.
3. $w$, iki sınırlı çözümün farkı ve $|w| \le K$ olsun; $\varepsilon > 0$ olsun. $\varepsilon \log S \ge K$ olan $S > 1$ için, $|x| = 1$ ve $|x| = S$ iken $\pm w \le \varepsilon \log |x|$'tir. Demek ki bu, $1 < |x| < S$ için geçerlidir. $S$ istediğimiz kadar büyük olabildiğinden $E$ üzerinde $|w| \le \varepsilon \log |x|$'tir. $\varepsilon \to 0$ olsun.
:::

::: solution exr:plp-corner
1. $\Delta(xy) = 0$'dır. $Q$'da iki koordinat da pozitiftir, dolayısıyla $u < 0 = u(0)$'dır ve $\bar Q$ üzerinde $u \le 0$'dır. $(-y, -x)$ gradyanı orijinde $0$'dır.
2. $B(c, \rho) \subseteq Q$ olsun ve sınırında $0$ bulunsun. O zaman $|c| = \rho$'dur. Yuvar $x > 0$ içindedir, dolayısıyla $c_1 \ge \rho$'dur ve aynı biçimde $c_2 \ge \rho$'dur. O zaman $|c| \ge \sqrt2 \, \rho > \rho$'dur; bu bir çelişkidir. Demek ki @thm:plp-hopf $0$'da uygulanamaz.
3. $u = -r^{\pi/\alpha} \sin \frac{\pi\theta}{\alpha}$ olsun; bu, $z^{\pi/\alpha}$'nın sanal kısmının eksi işaretlisidir. $S$ üzerinde harmoniktir, orada negatiftir ve iki doğrusal kenar üzerinde $0$'dır. $\frac{\pi}{\alpha} > 1$ olduğundan $r \to 0$ iken $\frac{u}{r} \to 0$ olur. Demek ki $0$'daki türev her yönde $0$'dır. $\alpha = \frac\pi2$ için bu, $-2xy$'dir.
:::

::: solution exr:plp-harnack-1887
1. $r < S < R$ olsun. $S$ yarıçaplı diskte Poisson formülü şudur:
$$ u(re^{i\theta}) = \frac{1}{2\pi} \int_0^{2\pi} \frac{S^2 - r^2}{S^2 - 2Sr \cos(\theta - t) + r^2} \, u(Se^{it}) \, dt . $$
Payda $(S - r)^2$ ile $(S + r)^2$ arasındadır. Demek ki çekirdek $\frac{S - r}{S + r}$ ile $\frac{S + r}{S - r}$ arasındadır. $u \ge 0$ olduğundan ve $u(Se^{it})$'nin ortalaması $u(0)$ olduğundan sınırları $R$ yerine $S$ ile elde ederiz. $S \to R$ olsun.
2. $q = q(r)$ yazın. $M - u$ fonksiyonu en az $0$'dır ve $|z| \le r$ için $q(|z|) \le q$'dur. Demek ki $M - u(z) \ge \frac1q (M - u(0))$'dır. Aynı biçimde $u(z) - m \ge \frac1q (u(0) - m)$'dir. Dolayısıyla şunlar geçerlidir:
$$ \max_{|z| \le r} u \le M - \frac{M - u(0)}{q} , \qquad \min_{|z| \le r} u \ge m + \frac{u(0) - m}{q} . $$
Fark en çok $(M - m) \big( 1 - \frac1q \big)$'dur ve $1 - \frac{R - r}{R + r} = \frac{2r}{R + r}$'dir.
3. Madde 2 gereğince her $R > r$ için $\omega(r) \le \frac{2r}{R + r} \, \omega(R) \le 2r \, \frac{\omega(R)}{R}$'dir. $\frac{\omega(R)}{R}$ pozitif bir sayının üstünde kalmıyorsa, bazı büyük $R$'ler için istediğimiz kadar küçüktür. Demek ki her $r$ için $\omega(r) = 0$'dır ve $u$ sabittir. $\omega(R) = 2R$ olan $x$ fonksiyonu koşulun keskin olduğunu gösterir.
:::

::: solution exr:plp-hopf-1952
1. $w$'nin $x$'te bir yerel maksimumu olsun. O zaman $\nabla w(x) = 0$'dır ve ikinci türevlerin $H$ matrisi için her $e$ ile $e^{\mathsf T} H e \le 0$'dır. $e_1, \dots, e_n$, $(a_{ij}(x))$ matrisinin, özdeğerleri $\mu_k \ge \lambda > 0$ olan ortonormal özvektörleri olsun. O zaman $Lw(x) = \sum_{i,j} a_{ij} H_{ij} = \sum_k \mu_k \, e_k^{\mathsf T} H e_k \le 0$'dır.
2. $e^{-\alpha|x|^2}$'nin türevleri $-2\alpha x_i e^{-\alpha|x|^2}$ ve $(4\alpha^2 x_i x_j - 2\alpha \delta_{ij}) e^{-\alpha|x|^2}$'dir; burada $\delta_{ij}$, $i = j$ için $1$, değilse $0$'dır. Her $a_{ii}$ en çok $\Lambda$'dır. Demek ki $\frac R2 < |x| < R$ için şu geçerlidir:
$$ Lv \ge 2\alpha e^{-\alpha|x|^2} \big( 2\alpha\lambda|x|^2 - n\Lambda - \beta|x| \big) \ge 2\alpha e^{-\alpha|x|^2} \Big( \frac{\alpha\lambda R^2}{2} - n\Lambda - \beta R \Big) . $$
   Bu, $\alpha > \frac{2(n\Lambda + \beta R)}{\lambda R^2}$ için pozitiftir. @thm:plp-hopf teoreminin ispatında $w = u - u(z) + \eta v$ fonksiyonu için şimdi halkada $Lw > 0$'dır. Madde 1 gereğince halkada maksimumu yoktur, dolayısıyla kapalı halka üzerindeki maksimumu iki küreden birinin üzerindedir. Orada $w \le 0$'dır. İspatın gerisi değişmez.
3. $M$ maksimum ve $W = \{ x \in U : u(x) = M \}$ olsun. $W \ne U$ olduğunu varsayalım. $U$ bağlantılı olduğundan ve $W$, $U$ içinde kapalı ve boştan farklı olduğundan $W$ açık değildir. Demek ki çevresindeki her yuvarda $U \setminus W$'nin noktaları bulunan bir $y \in W$ vardır. $B(y, 2d) \subseteq U$ olan bir $d > 0$ ve $u(p) < M$ olan bir $p \in B(y, d)$ noktası alın. $p$'nin $W$'ye $\rho$ uzaklığı $0 < \rho \le |p - y| < d$ eşitsizliğini sağlar. $\bar B(p, d)$ yuvarı $U$ içindedir. Demek ki uzaklığa bir $z \in W$ noktasında ulaşılır ve $B(p, \rho)$ üzerinde $u < M$'dir.
   Madde 2 gereğince $u$'nun $z$'de $z - p$ yönündeki türevi pozitiftir. Ama $z$, $U$'nun, $u$'nun maksimumunu aldığı bir noktasıdır, dolayısıyla $\nabla u(z) = 0$'dır. Bu bir çelişkidir ve $W = U$'dur.
:::

::: solution exr:plp-best-factor
Paketin `BestFactor` fonksiyonu şu sayıları verir.

| $N$ | En iyi $\omega$ | Tarama | $\omega = 1$ için tarama | $\frac{2}{\omega} - 1$ | $\sin\frac{\pi}{N}$ |
| --- | --- | --- | --- | --- | --- |
| $8$ | $1.45$ | $33$ | $131$ | $0.379$ | $0.383$ |
| $16$ | $1.68$ | $67$ | $491$ | $0.190$ | $0.195$ |
| $32$ | $1.83$ | $135$ | $1820$ | $0.093$ | $0.098$ |

$N$ büyürken en iyi çarpan $2$'ye doğru gider. $N$ her iki katına çıktığında tarama sayısı en iyi çarpan için iki katına, $\omega = 1$ için ise yaklaşık $4$ katına çıkar. Son iki sütun birbirine yakındır; bu, $\omega = \frac{2}{1 + \sin(\pi/N)}$ olduğunu düşündürür. Bu, Young'ın formülüdür [@young1954]. En az tarama isteyen çarpan formülün verdiğinden biraz büyüktür, çünkü durdurma kuralı yalnızca sonlu sayıda taramayı görür.
:::

::: solution exr:plp-lean-add
Mathlib'de `HarmonicOnNhd f s`, `f`'nin `s`'nin her noktasında harmonik olduğunu söyler: orada iki kez sürekli türevlenebilirdir ve noktanın yakınında Laplasyeni $0$'dır. Bir açık küme için bu bizim tanımımızdır.

```lean
import Mathlib.Analysis.InnerProductSpace.Harmonic.Basic

open InnerProductSpace

theorem harmonic_sum {U : Set (EuclideanSpace ℝ (Fin 3))}
    {u v : EuclideanSpace ℝ (Fin 3) → ℝ}
    (hu : HarmonicOnNhd u U) (hv : HarmonicOnNhd v U) :
    HarmonicOnNhd (u + v) U :=
  hu.add hv
```

Kâğıt üzerinde ispat $\Delta(u + v) = \Delta u + \Delta v = 0$'dır.
:::
