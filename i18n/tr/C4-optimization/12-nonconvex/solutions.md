---
title: "Çözümler"
source: content/C4-optimization/12-nonconvex/solutions.md
source_hash: "3322867e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:ncvx-stationary
Burada $f'(x) = 1/(1 + x^2)$ ve $f''(x) = -2x/(1 + x^2)^2$'dir. $2x/(1 + x^2)^2$'nin türevi $2(1 - 3x^2)/(1 + x^2)^3$'tür, dolayısıyla $\lvert f'' \rvert$ en büyük değerini $x = \pm 1/\sqrt3$ noktalarında alır ve bu değer $(2/\sqrt3)(\frac34)^2 = 3\sqrt3/8 \approx 0.650$'dir. Demek ki $L = 3\sqrt3/8$ ve $t = 1 < 2/L \approx 3.08$'dir. Adımlar $x_{k+1} = x_k - 1/(1 + x_k^2) < x_k$'dir, dolayısıyla yinelemeler azalır: $0$, $-1$, $-1.5$, $-1.808$, $-2.042$ ve bu böyle sürer. Azalan ve alttan sınırlı bir dizi yakınsar ve @prop:ncvx-limit-points gereğince limiti bir kritik nokta olurdu. Kritik nokta yoktur, dolayısıyla $x_k \to -\infty$ olur ve yığılma noktası yoktur. $f(x_0) - f_{\inf} = \pi/2$ ve $t(1 - Lt/2) = 1 - 3\sqrt3/16 \approx 0.675$ ile @eq:ncvx-gd-stationary, $\min_{j < k} f'(x_j)^2 \le 2.33/k$ verir, dolayısıyla yinelemelerden biri için $\lvert f'(x_j) \rvert \le 1.53/\sqrt{k}$ olur. Yinelemeler uzaklaşıp giderken gradyan gerçekten küçülür.
:::

::: answer chk:ncvx-pl
Minimum noktaları, $f = 0$ olan $x_1 + x_2 = 2$ doğrusunun noktalarıdır. Hesse matrisinin satırları $(1, 1)$ ve $(1, 1)$, özdeğerleri $2$ ve $0$'dır ve $f$, $(1, -1)$ yönü boyunca sabittir, dolayısıyla $f$ kuvvetli dışbükey değildir. Burada $A = (1 \;\; 1)$ ve $b = 2$ ile $f(x) = \frac12 \lVert Ax - b \rVert^2$'dir. Tek tekil değer $\sigma_1 = \sqrt2$'dir, dolayısıyla @prop:ncvx-least-squares-pl gereğince $L = \mu = 2$ olur. $(3, 0)$'daki gradyan $(x_1 + x_2 - 2)(1, 1) = (1, 1)$'dir ve $\frac12$ adımı, doğrunun üzerindeki $x_1 = (2.5, -0.5)$ noktasını verir. Doğrunun $(3, 0)$'a en yakın noktası $(3, 0) - \frac{3 + 0 - 2}{2} (1, 1) = (2.5, -0.5)$'tir, yani aynı noktadır. $1 - \mu/L$ çarpanı $0$'dır, dolayısıyla bir adım minimuma ulaşır.
:::

::: answer chk:ncvx-saddles
Gradyan $(2x, 3y^2)$, Hesse matrisi $\operatorname{diag}(2, 6y)$'dir. $0$'da gradyan sıfırdır ve $\operatorname{diag}(2, 0)$ Hesse matrisi pozitif yarı tanımlıdır, dolayısıyla $0$ ikinci mertebeden durağandır. $y < 0$ için $f(0, y) = y^3 < 0$ olduğundan yerel minimum noktası değildir. Şerit üzerinde Hesse matrisinin özdeğerleri $[-1, 2]$ içindedir, dolayısıyla $L = 2$ ve $t = \frac14 < 1/L$'dir. Bir adım $(x, y)$'yi $(\frac12 x, y - \frac34 y^2)$'ye götürür. $0 < y \le \frac16$ için $y^+ = y(1 - \frac34 y)$, $(0, y)$ içindedir, dolayısıyla $y_k$ tek sabit nokta olan $0$'a azalır ve yinelemeler $0$'a yakınsar. Demek ki $0 \le y_0 \le \frac16$ olan her başlangıç $0$'a yakınsar; bu, pozitif alanlı bir kümedir. ($y_0 < 0$ olan bir başlangıç için $y^+ < y$'dir ve yinelemeler şeritten aşağı doğru çıkar.) Sağlanmayan varsayım $\lambda_{\min}(\nabla^2 f(0)) < 0$'dır. En küçük özdeğer $0$'dır, dolayısıyla $0$ bir kesin eyer noktası değildir ve @thm:ncvx-saddle-measure-zero uygulanamaz.
:::

::: answer chk:ncvx-escape
Dönüşüm $g(x, y) = (x - \frac18 x, y - \frac18 (y^3 - y))$'dir ve $Dg = I - \frac18 \nabla^2 f = \operatorname{diag}(\frac78, 1 - \frac18 (3y^2 - 1))$ olur. Eyer noktasında $Dg = \operatorname{diag}(\frac78, \frac98)$'dir ve bir özdeğeri $1$'den büyüktür. $(0, 1)$'de $Dg = \operatorname{diag}(\frac78, \frac34)$'tür ve iki özdeğeri de $(0, 1)$ içindedir, dolayısıyla minimum noktası çeker. $(1, 0.1)$'den Newton yöntemi bir adımdan sonra $x = 0$ ve $y^+ = 2y^3/(3y^2 - 1)$ verir: önce $y_1 = 0.002/(-0.97) = -0.0020618557$, sonra $y_2 = 1.7531 \times 10^{-8}$. Yinelemeler, her adımda hatanın küpü alınarak, eyer noktasına koşar. Değiştirilmiş yöntem $y^+ = y + (y - y^3)/(1 - 3y^2)$ adımını atar: önce $y_1 = 0.1 + 0.099/0.97 = 0.2020618557$, sonra $y_2 = 0.4229268106$. Eyer noktasından $(0, 1)$ minimum noktasına doğru uzaklaşır.
:::

::: answer chk:ncvx-hard
Birinci matris her $x$ için $x^{\mathsf T} D x = (x_1 - x_2)^2 \ge 0$ verir, dolayısıyla pozitif yarı tanımlıdır ve kopozitiftir. İkincisi $x_1^2 - 6x_1x_2 + x_2^2$ verir; bu, $x = (1, 1)$'de $-4$'tür, dolayısıyla kopozitif değildir. Piyavskii algoritması için $f(0) = f(1) = \frac12$'dir ve iki değerlendirmeden sonraki testere dişi $\ell_2(x) = \max(\frac12 - 2x, \frac12 - 2(1 - x))$'tir. @eq:ncvx-sawtooth-min gereğince en alçak noktası $x = \frac12$'dir ve orada $\ell_2 = \frac12 - 1 = -\frac12$'dir. Üçüncü nokta, $f = 0$ olan $\frac12$'dir. Şimdi @eq:ncvx-sawtooth-min gereğince iki aralığın da en küçük değeri $\frac14 - \frac12 = -\frac14$'tür ve $0 - (-\frac14)$ farkı her küçük $\varepsilon$ için $\varepsilon$'dan büyüktür. Yöntem, minimum noktasını bulmuş olduğu hâlde sürer: $f$'nin eğiminin iki katı olan $L = 2$ ile koniler grafiğin altında kalır.
:::

::: answer chk:ncvx-benign
$3$, $2$ ve $1$ özdeğerleri farklıdır, dolayısıyla @thm:ncvx-rayleigh-landscape gereğince kritik noktalar $R = 3$, $2$ ve $1$ ile $\pm e_1$, $\pm e_2$ ve $\pm e_3$'tür. $\cos \theta \, e_2 + \sin \theta \, e_1$ büyük çemberi boyunca $R = 2 + \sin^2 \theta$'dır ve $0$'daki ikinci türevi $2$'dir. $e_3$'e doğru $R = 2 - \sin^2 \theta$'dır ve ikinci türevi $-2$'dir. Demek ki $e_2$ bir eyer noktasıdır: $R$, $e_1$'e doğru yükselir, $e_3$'e doğru alçalır. Kuvvet yönteminin bir adımı $Ax_0 = (3, 2, 1)/\sqrt3$ ve normalleştirmeden sonra $x_1 = (3, 2, 1)/\sqrt{14}$ verir. $e_2$ ve $e_1$ boyunca olan kısımların oranı $1$'den $\frac23$'e gider: çarpan $\lambda_2/\lambda_1 = \frac23$'tür.
:::

## Alıştırmalar

::: solution exr:ncvx-quartic-critical
Burada $f'(x) = 4x^3 - 4x = 4x(x^2 - 1)$'dir, sıfırları $0$ ve $\pm 1$'dir ve $f''(x) = 12x^2 - 4$'tür. $0$'da $f = 0$ ve $f'' = -4$'tür, yani bir yerel maksimum vardır. $\pm 1$'de $f = -1$ ve $f'' = 8$'dir. $f(x) = (x^2 - 1)^2 - 1 \ge -1$ olduğundan $\pm 1$ noktaları global minimum noktalarıdır. $g$ için $g'(x) = 12x^3 - 12x^2 = 12x^2(x - 1)$'dir, sıfırları $0$ ve $1$'dir ve $g''(x) = 36x^2 - 24x$'tir. $1$'de $g = -1$ ve $g'' = 12$'dir. $g'$, $x \ne 0$ olan $x < 1$ için negatif, $x > 1$ için pozitiftir, dolayısıyla $g$, $(-\infty, 1]$ üzerinde azalır, $[1, \infty)$ üzerinde artar ve $1$ global minimum noktasıdır. $0$'da $g'' = 0$'dır ve $g$, $0$'dan geçerken azalır: $g(x) = x^3(3x - 4)$, küçük $x < 0$ için pozitif, küçük $x > 0$ için negatiftir. Demek ki $0$, ne minimum ne maksimum olan ikinci mertebeden bir durağan noktadır.
:::

::: solution exr:ncvx-saddle-critical
1. $(x, y^3 - y)$ gradyanı $(0, 0)$ ve $(0, \pm 1)$'de sıfırdır. $\operatorname{diag}(1, 3y^2 - 1)$ Hesse matrisi orijinde $\operatorname{diag}(1, -1)$, $(0, \pm 1)$'de $\operatorname{diag}(1, 2)$'dir. $f = \frac12 x^2 + \frac14 (y^2 - 1)^2 - \frac14$ olduğundan $f \ge -\frac14$'tür ve eşitlik $(0, \pm 1)$'de geçerlidir.
2. Hesse matrisi, $3y^2 - 1 < 0$ olan yerde, yani $\lvert y \rvert < 1/\sqrt3$ şeridinde pozitif yarı tanımlı değildir.
3. $(0, 1)$ ile $(0, -1)$'in orta noktası, $f = 0$ olan orijindir. Dışbükey bir $f$ için $f(0) \le \frac12 (-\frac14) + \frac12 (-\frac14) = -\frac14$ olurdu. Demek ki $f$ dışbükey değildir ve iki noktadan oluşan minimum noktaları kümesi de dışbükey değildir.
:::

::: solution exr:ncvx-pl-not-convex
1. $f''(x) = 2 + 6 \cos 2x < 0$ olması, ancak ve ancak $\cos 2x < -\frac13$ ise geçerlidir. $\alpha = \arccos(-\frac13) \approx 1.9106$ ile bu, $2\pi$'nin katları farkıyla $2x \in (\alpha, 2\pi - \alpha)$ demektir. Dolayısıyla $f'' < 0$ koşulu, her $\pi/2 + k\pi$ noktasının çevresinde bir tane olmak üzere, $(0.9553 + k\pi, 2.1863 + k\pi)$, $k \in \mathbb{Z}$, aralıklarında sağlanır.
2. $x \ne 0$ için $f(x) \ge x^2 > 0 = f(0)$'dır.
3. $\nabla f(x) = 0$ ise PL eşitsizliği $0 \ge \mu (f(x) - f_{\inf})$ verir, dolayısıyla $f(x) = f_{\inf}$ olur. $x^4 - 2x^2$ fonksiyonunun $0$ değerli $0$ kritik noktası vardır, infimumu ise $-1$'dir. Demek ki PL eşitsizliğini hiçbir $\mu > 0$ için sağlamaz.
:::

::: solution exr:ncvx-strongly-convex-pl
$x$'i sabitleyin ve $g = \nabla f(x)$ alın. @eq:cvxf-strong-lower eşitsizliğinin sağ tarafı olan $q(y) = f(x) + \langle g, y - x \rangle + \frac{\mu}{2} \lVert y - x \rVert^2$'nin gradyanı $g + \mu (y - x)$'tir ve $y = x - g/\mu$'de sıfırdır. Orada $q = f(x) - \lVert g \rVert^2/\mu + \lVert g \rVert^2/(2\mu) = f(x) - \lVert g \rVert^2/(2\mu)$'dür. Dolayısıyla her $y$ için $f(y) \ge q(y) \ge f(x) - \lVert g \rVert^2/(2\mu)$ olur ve $y$ üzerinden infimum $f_{\inf} \ge f(x) - \lVert g \rVert^2/(2\mu)$ verir; bu @eq:ncvx-pl eşitsizliğidir. $\mu$ üzerindeki sınır için @eq:cvxf-sufficient-decrease, $f_{\inf} \le f(x - \nabla f(x)/L) \le f(x) - \lVert \nabla f(x) \rVert^2/(2L)$ verir. PL eşitsizliğiyle
$$ \frac{1}{2L} \lVert \nabla f(x) \rVert^2 \le f(x) - f_{\inf} \le \frac{1}{2\mu} \lVert \nabla f(x) \rVert^2 . $$
Sabit olmayan bir fonksiyonun $\nabla f(x) \ne 0$ olan bir noktası vardır ve orada $\mu \le L$'dir. Kuvvetli dışbükey olmayan iki örnek: dışbükey olmayan $x^2 + 3 \sin^2 x$ (@prop:ncvx-pl-example) ve minimum noktaları doğrusu boyunca düz olan $\frac12 (x_1 + x_2 - 2)^2$ (@prop:ncvx-least-squares-pl).
:::

::: solution exr:ncvx-pl-example
$\lvert \sin x \rvert \le \lvert x \rvert$ olduğundan $f(x) \le x^2 + 3x^2 = 4x^2$'dir. $f'(x) = 2x + 3 \sin 2x$ türevi tek fonksiyondur, bu yüzden $x \ge 0$ olsun.

1. $0 \le x \le \pi/2$ için $\sin 2x \ge 0$'dır, dolayısıyla $f'(x) \ge 2x \ge x/2$ olur.
2. $\pi/2 \le x \le 2$ için $u = 2x - \pi \in [0, 4 - \pi]$ alın. O zaman $\sin 2x = -\sin u \ge -u$'dur, dolayısıyla $f'(x) \ge 2x - 3(2x - \pi) = 3\pi - 4x$ olur. $3\pi - 4x \ge x/2$ eşitsizliği de $x \le 2\pi/3 \approx 2.094$ için, dolayısıyla bütün aralıkta geçerlidir.
3. $x \ge 2$ için, $\frac32 x \ge 3$ olduğundan $f'(x) \ge 2x - 3 \ge x/2$'dir.

Dolayısıyla $\frac12 f'(x)^2 \ge \frac12 (x/2)^2 = x^2/8 \ge f(x)/32$ ve $f_{\inf} = f(0) = 0$'dır. Bu, $\mu = \frac{1}{32}$ ile PL eşitsizliğidir.
:::

::: solution exr:ncvx-rayleigh-critical
1. $R$'nin bir $d$ teğet vektörü boyunca türevi $\langle 2Ax, d \rangle$'dir ve $x$'teki teğet vektörler $\langle d, x \rangle = 0$ olan bütün $d$'lerdir. Türev bunların hepsi için ancak ve ancak $2Ax$, $x^\perp$ düzlemine dik ise, yani bir $\lambda$ sayısı için $Ax = \lambda x$ ise sıfırdır. O zaman $R(x) = x^{\mathsf T} A x = \lambda x^{\mathsf T} x = \lambda$ olur. $h(x) = x^{\mathsf T} x - 1 = 0$ kısıtının gradyanı $2x \ne 0$'dır, dolayısıyla @thm:kkt-licq bir minimum noktasında uygulanabilir ve bir $\nu$ çarpanı için $2Ax + \nu \cdot 2x = 0$ verir. Bu, $\lambda = -\nu$ ile aynı koşuldur. Metindeki koşul yalnızca minimum noktalarını değil, her kritik noktayı kapsar.
2. $R = 2\cos^2 \theta + 2 \sin \theta \cos \theta + 2 \sin^2 \theta = 2 + \sin 2\theta$'dır. $2\cos 2\theta$ türevi $\theta = \pi/4 + k\pi/2$'de sıfırdır. $\theta = \pi/4$ ve $5\pi/4$'te, yani $\pm (1, 1)/\sqrt2$'de, $R = 3$'tür ve bunlar maksimumlardır. $\theta = 3\pi/4$ ve $7\pi/4$'te, yani $\pm (1, -1)/\sqrt2$'de, $R = 1$'dir ve bunlar minimumlardır. Bunlar birim özvektörlerdir: $A(1, 1) = 3(1, 1)$ ve $A(1, -1) = (1, -1)$. İki değişkende bir eyer noktasına yer yoktur.
:::

::: solution exr:ncvx-factorization
1. $\nabla f = 2(uv - 1)(v, u)$'dur. $uv = 1$ olduğunda ya da $u = v = 0$ olduğunda sıfırdır. Hiperbolün noktalarında $f = 0$'dır ve bunlar global minimum noktalarıdır. Orijinde $f = 1$'dir, küçük $s \ne 0$ için ise $f(s, s) = (s^2 - 1)^2 < 1$'dir, dolayısıyla orijin yerel minimum noktası değildir. Demek ki her yerel minimum noktası globaldir.
2. İkinci türevler $f_{uu} = 2v^2$, $f_{vv} = 2u^2$ ve $f_{uv} = 4uv - 2$'dir. $uv = 1$ üzerinde Hesse matrisinin satırları $(2v^2, 2)$ ve $(2, 2u^2)$'dir; bu, rankı $1$ olan $2 (v, u)(v, u)^{\mathsf T}$ matrisidir. Tekildir, çünkü $f$ hiperbol boyunca sabittir: $(u e^s, v e^{-s})$ eğrisinin teğeti $(u, -v)$'dir ve Hesse matrisi onu $2(v, u)(vu - uv) = 0$'a götürür. Orijinde Hesse matrisinin satırları, metindeki gibi, $(0, -2)$ ve $(-2, 0)$'dır.
3. $(s, -s)$'de $uv - 1 = -(s^2 + 1)$ ve $\nabla f = 2(s^2 + 1)(s, -s)$'dir. Dolayısıyla adım, yine doğrunun üzerinde olan $(s, -s)(1 - 2t(1 + s^2))$ noktasını, $s^+ = s (1 - 2t(1 + s^2))$ ile verir. $0 < t < 1/(1 + s_0^2)$ ise çarpan $s_0$'da $(-1, 1)$ içindedir. O zaman $\lvert s_1 \rvert \le \lvert s_0 \rvert$ olur, koşul $s_1$'de yeniden sağlanır ve çarpanın mutlak değeri en çok $c = \max(\lvert 1 - 2t(1 + s_0^2) \rvert, \lvert 1 - 2t \rvert) < 1$ kalır. Dolayısıyla $s_k \to 0$ geometrik olarak gerçekleşir. $s_0 \ne 0$ ve $t = 1/(1 + s_0^2)$ ise çarpan $-1$'dir ve yinelemeler $(s_0, -s_0)$ ile $(-s_0, s_0)$ arasında gidip gelir. $s_0 \ne 0$ ve $t > 1/(1 + s_0^2)$ ise çarpan $-1$'in altındadır, $\lvert s \rvert$ büyür, çarpan $0$'dan daha da uzaklaşır ve yinelemeler ıraksar. $s_0 = 0$ ise yinelemeler her $t$ için orijinde kalır.
4. $(cu)(v/c) = uv$'dir. $r = 1$ ile $G$ matrisi $c$ sayısıdır ve $V G^{-\mathsf T} = v/c$'dir.
:::

::: solution exr:ncvx-piyavskii-hand
1. $f(0) = 0.3$ ve $f(1) = 0.7$'dir. @eq:ncvx-sawtooth-min gereğince $[0, 1]$ aralığının en alçak noktası $0.5 + (0.3 - 0.7)/2 = 0.3$, değeri $0.5 - 0.5 = 0$'dır. En iyi değer olan $0.3$, $0$'ın $\varepsilon$'dan daha fazla üstündedir, dolayısıyla yöntem $f(0.3) = 0$'ı hesaplar. Şimdi $[0, 0.3]$ ve $[0.3, 1]$ aralıklarının değerleri $0.15 - 0.15 = 0$ ve $0.35 - 0.35 = 0$'dır. En iyi değer $0$'dır, dolayısıyla yöntem üç değerlendirmeden sonra, minimum noktasını kesin olarak bulmuş hâlde durur (`TestPiyavskiiAbs`). $L$, $f$'nin eğimine eşit olduğunda koniler grafiğe oturur.
2. $L = 2$ ile ilk aralık, $0.5 - 1 = -0.5$ düzeyinde $0.5 + (0.3 - 0.7)/4 = 0.4$ noktasını verir ve $f(0.4) = 0.1$'dir. $[0, 0.4]$ ve $[0.4, 1]$ aralıklarının değerleri $0.2 - 0.4 = -0.2$ ve $0.4 - 0.6 = -0.2$'dir. Soldaki, $f(0.25) = 0.05$ olan $0.2 + (0.3 - 0.1)/4 = 0.25$ noktasını verir. $0$, $1$, $0.4$ ve $0.25$'teki dört değerlendirmeden sonra en iyi değer $0.25$'teki $0.05$'tir. $[0, 0.25]$ ve $[0.25, 0.4]$ aralıklarının değerleri $0.175 - 0.25 = -0.075$ ve $0.075 - 0.15 = -0.075$'tir, $[0.4, 1]$ aralığınınki ise hâlâ $-0.2$'dir. Demek ki testere dişinin en küçük değeri $-0.2$'dir ve sonraki nokta $0.7 + (0.1 - 0.7)/4 = 0.55$'tir.
:::

::: solution exr:ncvx-branch-bound-hand
Kökün gevşetmesinin köşeleri $(0, 0)$, $(3, 0)$, $(\frac94, \frac94)$ ve $(0, \frac92)$, bunların değerleri $0$, $9$, $\frac{45}{4}$ ve $9$'dur. Dolayısıyla çözümü $\frac{45}{4}$ değerli $(\frac94, \frac94)$'tür ve yöntem $x_1$ üzerinde dallanır. Ağacın yedi düğümü vardır:

1. $x_1 \le 2$: $11$ değerli $(2, \frac52)$ çözümü; $x_2$ üzerinde dallanın.
2. $x_1 \le 2$, $x_2 \le 2$: $10$ değerli $(2, 2)$ tam sayı noktası, dolayısıyla $v^* = 10$.
3. $x_1 \le 2$, $x_2 \ge 3$: $\frac{21}{2} > 10$ değerli $(\frac32, 3)$ çözümü; $x_1$ üzerinde dallanın.
4. $x_1 \le 1$, $x_2 \ge 3$: $10 \le v^*$ değerli $(1, \frac72)$ çözümü; sınırla elenir.
5. $x_1 \ge 2$, $x_1 \le 2$, $x_2 \ge 3$: o zaman $2x_1 + 2x_2 \ge 10 > 9$ olur, olurlu değildir.
6. $x_1 \ge 3$: tek olurlu nokta $9 \le v^*$ değerli $(3, 0)$'dır; sınırla elenir.

$2x_1 + 2x_2 = 9$ ayrıtı üzerinde amaç fonksiyonu $9 + x_1$'dir ve bu, 3 ve 4 numaralı düğümlerin çözümlerini açıklar. Optimum, $10$ değerli $(2, 2)$'dir. Burada kökün yuvarlanmış çözümü olan $(2, 2)$, @eq:ncvx-integer-program içindekinin tersine, optimumdur, ama bunu yalnızca ağaç ispatlar. `BranchBound` fonksiyonu aynı yedi düğümü verir.
:::

::: solution exr:ncvx-gd-stationary-proof
$0 < t < 2/L$ için pozitif olan $c = t(1 - Lt/2)$ sayısını alın. $x_j$'de @eq:gdes-one-step gereğince $f(x_{j+1}) \le f(x_j) - c \lVert \nabla f(x_j) \rVert^2$ olur. Bunları $j = 0, \dots, k - 1$ için toplayın. Değerler teleskopik olarak sadeleşir:
$$ c \sum_{j < k} \lVert \nabla f(x_j) \rVert^2 \le f(x_0) - f(x_k) \le f(x_0) - f_{\inf} . $$
$k$ terimin minimumu en çok ortalamalarıdır ve bu @eq:ncvx-gd-stationary eşitsizliğini verir. $t = 1/L$ için $c = 1/(2L)$'dir. Her $j < k$ için $\lVert \nabla f(x_j) \rVert > \varepsilon$ ise toplam $k \varepsilon^2$'yi aşar, dolayısıyla $k < 2L(f(x_0) - f_{\inf})/\varepsilon^2$ olur. $k$ için bu sınırdan büyük en küçük tam sayıyı alın. O zaman bir $j < k$, dolayısıyla bir $j \le 2L(f(x_0) - f_{\inf})/\varepsilon^2$ için $\lVert \nabla f(x_j) \rVert \le \varepsilon$'dur. $\sum_j \lVert \nabla f(x_j) \rVert^2$ serisinin kısmi toplamları her $k$ için $(f(x_0) - f_{\inf})/c$ ile sınırlıdır, dolayısıyla seri yakınsar ve terimleri $0$'a gider.
:::

::: solution exr:ncvx-pl-linear-proof
$\Delta_k = f(x_k) - f_{\inf}$ olsun. @eq:cvxf-sufficient-decrease ve PL eşitsizliği gereğince
$$ \Delta_{k+1} \le \Delta_k - \frac{1}{2L} \lVert \nabla f(x_k) \rVert^2 \le \Delta_k - \frac{\mu}{L} \Delta_k . $$
@exr:ncvx-strongly-convex-pl gereğince $\mu \le L$'dir, dolayısıyla $1 - \mu/L = q^2 \in [0, 1)$ ve $\Delta_k \le q^{2k} \Delta_0$ olur. Bu @eq:ncvx-pl-linear eşitsizliğidir. Sonra $f_{\inf} \le f(x_{k+1}) \le f(x_k) - \lVert \nabla f(x_k) \rVert^2/(2L)$, $\lVert \nabla f(x_k) \rVert^2 \le 2L \Delta_k$ verir. Dolayısıyla adımın uzunluğu şunu sağlar:
$$ \lVert x_{k+1} - x_k \rVert = \frac{\lVert \nabla f(x_k) \rVert}{L} \le \sqrt{\frac{2 \Delta_k}{L}} \le \sqrt{\frac{2 \Delta_0}{L}} \, q^k . $$
$m > k$ için üçgen eşitsizliği, $C = \sqrt{2\Delta_0/L}/(1 - q)$ ile $\lVert x_m - x_k \rVert \le \sqrt{2\Delta_0/L} \sum_{j \ge k} q^j = C q^k$ verir. Dolayısıyla $(x_k)$, limiti $\bar x$ olan bir Cauchy dizisidir. $f$ sürekli olduğundan $f(\bar x) = \lim f(x_k) = f_{\inf}$ olur, dolayısıyla $\bar x$ global bir minimum noktasıdır. $m \to \infty$ alın: $\lVert x_k - \bar x \rVert \le C q^k$.
:::

::: solution exr:ncvx-rayleigh-landscape-proof
1. @exr:ncvx-rayleigh-critical gereğince kritik noktalar birim özvektörlerdir. Özdeğerler farklıdır, dolayısıyla her özuzay, küreyi $\pm v_i$'de kesen bir $\mathbb{R} v_i$ doğrusudur. Bu, $2n$ nokta verir.
2. @thm:rayleigh gereğince küre üzerinde $\lambda_n \le R(x) \le \lambda_1$'dir ve eşitlik $v_n$ ve $v_1$'de geçerlidir. $R(-x) = R(x)$ olduğundan $-v_1$ ve $-v_n$ de sınırlara ulaşır. Başka hiçbir nokta onlara ulaşmaz: bir maksimum noktası kritiktir, dolayısıyla bir $\pm v_i$'dir ve $i > 1$ için $R = \lambda_i < \lambda_1$'dir.
3. $u$, $v_i$'ye dik bir birim vektör olsun. O zaman $\lVert \gamma(\theta) \rVert^2 = \cos^2 \theta + \sin^2 \theta = 1$'dir, dolayısıyla $\gamma$ küre üzerindedir ve $\gamma(0) = v_i$'dir. $v_i^{\mathsf T} A u = (A v_i)^{\mathsf T} u = \lambda_i v_i^{\mathsf T} u = 0$ olduğundan çapraz terim sıfırdır ve $R(\gamma(\theta)) = \lambda_i + (u^{\mathsf T} A u - \lambda_i) \sin^2 \theta$ olur. $\sin^2 \theta$'nın $0$'daki ikinci türevi $2$'dir. $u = v_1$ ve $i > 1$ ile, küçük $\theta \ne 0$ için $R(\gamma(\theta)) = \lambda_i + (\lambda_1 - \lambda_i) \sin^2 \theta > R(v_i)$'dir. Dolayısıyla $v_i$ yerel maksimum noktası değildir ve $-v_i$ ile $-v_1$'den geçen çemberle aynısı $-v_i$ için de geçerlidir.

Son iddia için, $\pm v_1$ global, dolayısıyla yerel maksimum noktalarıdır ve madde 3, $i > 1$ durumunu dışlar. $u = v_n$ ve $i < n$ ile, küçük $\theta \ne 0$ için $R(\gamma(\theta)) = \lambda_i - (\lambda_i - \lambda_n) \sin^2 \theta < R(v_i)$'dir. Dolayısıyla $i < n$ için $\pm v_i$ yerel minimum noktası değildir, $\pm v_n$ ise global minimum noktalarıdır.
:::

::: solution exr:ncvx-piyavskii-count-proof
Önce @eq:ncvx-sawtooth-min formülünü gösterelim. $x_i < x_{i+1}$, değerleri $f_i$ ve $f_{i+1}$ olan komşular olsun. Bir $x_j < x_i$ noktası ve $x \ge x_i$ için Lipschitz koşulu $f_j \le f_i + L(x_i - x_j)$ verir, dolayısıyla $f_j - L(x - x_j) \le f_i - L(x - x_i)$ olur. Sağdaki noktalar için de durum aynıdır, dolayısıyla $\ell_k$, aralık üzerinde $x_i$ ve $x_{i+1}$ konilerinin büyüğüdür. $x_i$'nin azalan konisi ile $x_{i+1}$'in artan konisi, $f_i - L(x - x_i) = f_{i+1} - L(x_{i+1} - x)$ olduğu yerde kesişir; bu, @eq:ncvx-sawtooth-min içindeki noktadır. $\lvert f_i - f_{i+1} \rvert \le L(x_{i+1} - x_i)$ olduğundan aralığın içindedir. Dolayısıyla $\ell_k$'nin en küçük değeri, aralıkların değerlerinin en küçüğüdür ve her koni $f$'nin altında kaldığından en çok $\min f$'dir.

1. Yöntem $[x_i, x_{i+1}]$ aralığını $\ell$ düzeyindeki $x$ noktasında bölsün. Durmamıştır, dolayısıyla $\ell < f_{\mathrm{best}} - \varepsilon \le f_i - \varepsilon$'dur. $x$'te $x_i$ konisinin değeri $\ell$'dir, dolayısıyla $L(x - x_i) = f_i - \ell > \varepsilon$ ve aynı biçimde $L(x_{i+1} - x) > \varepsilon$ olur. Tümevarımla, her yeni noktadan sonra bütün komşular arasındaki uzaklık $\varepsilon/L$'den büyüktür. Yöntem $m \ge 3$ nokta kullanıyorsa $m - 1$ aralık $(m - 1) \varepsilon/L < b - a$ verir, dolayısıyla $m < L(b - a)/\varepsilon + 1$ olur. $m = 2$ ise sınır, $\varepsilon < L(b - a)$ olduğundan geçerlidir. Noktaların sayısı sonludur, dolayısıyla yöntem durur ve o zaman $f_{\mathrm{best}} - \varepsilon \le \ell \le \min f \le f_{\mathrm{best}}$ olur.
2. Yöntemi $f = 0$ üzerinde çalıştırın ve $z_1 < \dots < z_m$ onun noktaları olsun. $z_{i+1} - z_i > 2\varepsilon/L$ varsayın. $c = (z_i + z_{i+1})/2$, $h = (z_{i+1} - z_i)/2 > \varepsilon/L$ ve şu fonksiyonu alın:
$$ g(x) = \min \big( 0, L \lvert x - c \rvert - Lh \big) . $$
$L \lvert x - c \rvert - Lh$ fonksiyonu L-Lipschitz'dir ve onunla $0$'ın minimumu da L-Lipschitz'dir. $(z_i, z_{i+1})$ dışında, dolayısıyla her $z_j$'de sıfırdır. Yöntem noktalarını görülen değerlerden seçer, dolayısıyla $g$ üzerinde aynı noktaları kullanır, aynı sıfırları görür ve $0$ döndürür. Ama $\min g = -Lh < -\varepsilon$'dur. Demek ki bütün iç aralıklar en çok $2\varepsilon/L$'dir. Uç aralık için, $z_1 - a > \varepsilon/L$ olsaydı $\min(0, L(x - z_1))$ fonksiyonu her $z_j$'de sıfır olurdu ve minimumu $-L(z_1 - a) < -\varepsilon$ olurdu; dolayısıyla $z_1 - a \le \varepsilon/L$ ve aynı biçimde $b - z_m \le \varepsilon/L$'dir. Toplayınca $b - a \le 2\varepsilon/L + (m - 1) \cdot 2\varepsilon/L = 2m\varepsilon/L$ olur.
:::

::: solution exr:ncvx-lojasiewicz
1. Bir $q$ polinomu ve $q(0) = a \ne 0$ ile $p(x) = x^m q(x)$ yazın. O zaman $p'(x) = x^{m-1}(m q(x) + x q'(x))$ olur. Küçük bir $\delta$ ile, $\lvert x \rvert \le \delta$ için $\lvert q(x) \rvert \le 2\lvert a \rvert$ ve $\lvert m q(x) + x q'(x) \rvert \ge m \lvert a \rvert/2$'dir. $\theta = 1 - 1/m$ ile
$$ \lvert p(x) \rvert^\theta \le (2 \lvert a \rvert)^\theta \lvert x \rvert^{m-1} \le (2\lvert a \rvert)^\theta \frac{2}{m \lvert a \rvert} \lvert p'(x) \rvert . $$
$m \ge 2$ olduğundan $\theta \in [\frac12, 1)$'dir. Katlılığı daha yüksek bir sıfır, $1$'e daha yakın bir üs gerektirir.
2. $x \ne 0$ için $f'(x) = 2x^{-3} e^{-1/x^2}$'dir. Dolayısıyla
$$ \frac{\lvert f(x) \rvert^\theta}{\lvert f'(x) \rvert} = \frac{\lvert x \rvert^3}{2} e^{(1 - \theta)/x^2} , $$
ve bu, her $\theta < 1$ için $x \to 0$ iken $\infty$'a gider. Hiçbir $C$ sabiti $0$'ın hiçbir komşuluğunda işe yaramaz. Fonksiyon $0$'da her kuvvetten daha düzdür ve analitik bir fonksiyon böyle olamaz.
3. Adım, $s = 4t x^2$ ile $x^+ = x(1 - s)$'dir. $8t x_0^2 \le 1$ ise $s \le \frac12$'dir ve yinelemeler pozitif kalıp azalır, dolayısıyla bu her adımda geçerlidir. $[0, \frac12]$ üzerinde $1 + 2s \le (1 - s)^{-2} \le 1 + 6s$'dir: sol taraf dışbükey bir fonksiyonun $0$'daki teğet doğrusudur, sağ taraf ise $0$'dan $\frac12$'ye kiriştir. $x^{-2}$ ile çarpın: $x^{-2} + 8t \le (x^+)^{-2} \le x^{-2} + 24t$. Dolayısıyla $x_0^{-2} + 8tk \le x_k^{-2} \le x_0^{-2} + 24tk$ olur ve $x_k$, $k^{-1/2}$ mertebesindedir. $x_k^4$ değerleri $k^{-2}$ gibi, her geometrik hızdan daha yavaş düşer. PL eşitsizliğinin $\theta = \frac12$ üssü doğrusal hızı verir. Bir $\theta \in (\frac12, 1)$ üssü için değerlerin $k^{-1/(2\theta - 1)}$ gibi düştüğü gösterilebilir; bu, $\theta = \frac34$ için $k^{-2}$'dir.
:::

::: solution exr:ncvx-murty-kabadi
1. $x \ne 0$ olan $x \ge 0$ ve $s = x_1 + \dots + x_n > 0$ olsun. O zaman $x/s$ simplekstedir ve $x^{\mathsf T} D x = s^2 (x/s)^{\mathsf T} D (x/s)$'nin işareti aynıdır. $x = 0$'da form $0$'dır. Simpleks kompakttır, dolayısıyla en küçük değer vardır ve $D$ ancak ve ancak bu değer en az $0$ ise kopozitiftir.
2. $(1, 0)$ ve $(0, 1)$ vektörleri $a \ge 0$ ve $c \ge 0$ verir. $b \ge 0$ ise $a x_1^2 + 2b x_1 x_2 + c x_2^2$'nin her terimi $x \ge 0$ için negatif değildir. $-\sqrt{ac} \le b < 0$ ise form $(\sqrt a \, x_1 - \sqrt c \, x_2)^2 + 2(b + \sqrt{ac}) x_1 x_2 \ge 0$'dır. Tersine, $b < -\sqrt{ac}$ olsun. $a, c > 0$ ise $x = (\sqrt c, \sqrt a)$ noktası $2\sqrt{ac}(\sqrt{ac} + b) < 0$ verir. $a = 0$ ise $(s, 1)$ noktası büyük $s$ için $2bs + c < 0$ verir ve $c = 0$ durumu da böyledir.
3. Form süreklidir. $x \ge 0$ ile $x^{\mathsf T} D x < 0$ ise, $x$'e yeterince yakın her $y \ge 0$ için $y^{\mathsf T} D y < 0$'dır ve böyle $y$'lerden en az birinin elemanları rasyoneldir. Rasyonel bir $y$ için $y^{\mathsf T} D y$ sayısı rasyonel aritmetikle, $D$'nin ve $y$'nin büyüklüklerine göre polinom bir sürede, kesin olarak hesaplanır. Demek ki tek bir vektör $D$'nin kopozitif olmadığını ispatlar. Murty ve Kabadi, böyle bir vektörün var olup olmadığına karar vermenin NP-zor olduğunu gösterir. Alt küme toplamının bir örneğinden, ancak ve ancak örneğin bir çözümü varsa kopozitif olmayan bir tam sayı matrisi kurarlar. Sertifikayı kontrol etmek kolay, bulmak zordur.
:::

::: solution exr:ncvx-random-starts-compute
$t = \frac14$ ile $504$ başlangıç $(0, 1)$'de, $496$ başlangıç $(0, -1)$'de biter ve hiçbiri taraf değiştirmez. $t = \frac12$ ile $518$'i $(0, 1)$'de, $482$'si $(0, -1)$'de biter ve $122$'si taraf değiştirir (`TestRandomStartsSteps`). Eyer noktasına $\frac12$ uzaklığın içindeki yinelemelerin sayısı $t = \frac14$ için ortalama $0.70$, en çok $27$; $t = \frac12$ için $0.88$ ve $19$'dur. Eyer noktasının yakınında bir adım $y$'yi yaklaşık $1 + t$ ile çarpar, dolayısıyla daha uzun bir adım ondan daha erken ayrılır. Birinci koordinat $1 - t$ ile çarpılır, ikincisi ise $\varphi(y) = y(1 + t - t y^2)$'yi izler. $t = \frac14$ için $\varphi(y) = y(5 - y^2)/4$'tür; bu, $\lvert y \rvert < \sqrt5$ için $y$ ile aynı işaretlidir ve $\varphi(2) = \frac12$'dir. Dolayısıyla $y$'nin işareti hiç değişmez. $t = \frac12$ için $\varphi(y) = y(3 - y^2)/2$'dir; bu, $\varphi(2) = -1$ ile $(\sqrt3, 2]$'yi $[-1, 0)$ üzerine götürür. Dolayısıyla taraf değiştirenler tam olarak $\lvert y_0 \rvert > \sqrt3$ olan başlangıçlardır; beklenen payları $(2 - \sqrt3)/2 \approx 0.134$, örneklemdeki payları $0.122$'dir. Karede Hesse matrisinin $11$'e kadar çıkan $3y^2 - 1$ özdeğeri vardır, dolayısıyla $L = 11$'dir ve iki adım da $1/L$'yi aşar. @thm:ncvx-saddle-measure-zero teoreminin varsayımı sağlanmaz ama sonucu burada geçerlidir. $t = \frac12$ için eyer noktasına ulaşan başlangıçlar $y = 0$ ve $y = \pm\sqrt3$ doğrularıdır; bu yine sıfır ölçülü bir kümedir. $t < 1/L$ koşulu yeterlidir, gerekli değildir. Ayrıca $t = \frac12$ için $\varphi'(1) = 0$'dır, dolayısıyla minimum noktasındaki yakınsama kareseldir.
:::

::: solution exr:ncvx-piyavskii-compute
$L = 65$ ile yöntem $483$ değerlendirme, $L = 130$ ile $963$ değerlendirme kullanır (`TestPiyavskiiDoubleL`). @prop:ncvx-piyavskii-count önermesinin $L(b - a)/\varepsilon + 1$ sınırı $650\,001$ ve $1\,300\,001$'dir, yani bin kattan daha fazla büyüktür. @eq:ncvx-sawtooth-min gereğince uzunluğu $h$ olan bir aralığın üzerindeki diş, uçlarındaki değerlerin yaklaşık $Lh/2$ altındadır. Yöntem bir aralığı bölmeyi ancak bu derinlik en çok yaklaşık $\varepsilon$ ile $f$'nin en iyi değeri aşan miktarının toplamı kadar olduğunda bırakır. İki kat büyük sabitle, alçak minimumların yakınındaki her aralık yarısı kadar uzun olmalıdır, dolayısıyla sayı neredeyse iki katına çıkar. Daha büyük bir sabit yine geçerlidir ve yanıt yine sertifikalıdır, ama $f$ üzerindeki sınır daha az keskindir ve yöntem bunun bedelini değerlendirmelerle öder.
:::

::: solution exr:ncvx-lean-cubic
$x^3$'ün $0$'daki türevi $3 \cdot 0^2 = 0$'dır ve `simp` bunu ispatlar. İkinci kısım için $0$'ın yerel minimum noktası olduğunu varsayın. `Metric.eventually_nhds_iff`, $\lvert y \rvert < \varepsilon$ olan her $y$ için $0^3 \le y^3$ olacak biçimde bir $\varepsilon > 0$ verir. $y = -\varepsilon/2$ noktası için $y^3 = -(\varepsilon/2)^3 < 0$'dır ve `linarith` çelişkiyi bulur.

```lean
import Mathlib

theorem ncvx_cube_critical :
    deriv (fun x : ℝ => x ^ 3) 0 = 0 ∧ ¬ IsLocalMin (fun x : ℝ => x ^ 3) 0 := by
  refine ⟨by simp, ?_⟩
  intro h
  obtain ⟨ε, hε, hball⟩ := Metric.eventually_nhds_iff.mp h
  have hy : dist (-(ε / 2)) (0 : ℝ) < ε := by
    rw [Real.dist_eq, sub_zero, abs_neg, abs_of_pos (half_pos hε)]
    linarith
  have h1 : (0 : ℝ) ^ 3 ≤ (-(ε / 2)) ^ 3 := hball hy
  have h2 : (-(ε / 2)) ^ 3 = -((ε / 2) ^ 3) := by ring
  have h3 : 0 < (ε / 2) ^ 3 := pow_pos (half_pos hε) 3
  rw [h2] at h1
  linarith
```
:::
