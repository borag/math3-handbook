---
title: Pozitiflik ve maksimum ilkesi
source: content/N4-ordinary-differential-equations/07-boundary-value/04-bvp-maximum.md
source_hash: "8c489975"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@fig:bvp-green içindeki çadır biçimli grafikler pozitiftir: çubuğun herhangi bir yerine eklenen ısı, her yerdeki sıcaklığı yükseltir. Bu kısım, bu tür önermeleri bir denklem sınıfı için, çözüm formülü kullanmadan, maksimumlar üzerine kurulu bir akıl yürütmeyle ispatlar.

## Maksimum ilkesi

$C^2$ sınıfından bir fonksiyonun bir iç maksimum noktasında birinci türev $0$'dır ve ikinci türev en çok $0$'dır. Bu yüzden $(a, b)$ üzerinde $y'' > 0$ olan bir fonksiyonun iç maksimumu yoktur ve en büyük değerini $a$ ya da $b$ noktasında alır. Teorem $y'' + p y' \ge 0$ koşuluna izin verir ve eşitlik de kabul edilir.

::: theorem thm:bvp-maximum (Güçlü maksimum ilkesi)
$p$, $[a, b]$ üzerinde sürekli olsun ve $y$, $[a, b]$ üzerinde $C^2$ sınıfından olsun ve şu koşulu sağlasın:
$$ y'' + p(t) \, y' \ge 0 \qquad \text{aralık: } (a, b) . $$ {#eq:bvp-subsolution}
$y$, $[a, b]$ üzerindeki en büyük değeri olan $M$'yi $c \in (a, b)$ noktasında alıyorsa $[a, b]$ üzerinde $y = M$ olur.
:::

::: proof
Bir $c \in (a, b)$ için $y(c) = M$ olsun ve bir $d$ için $y(d) < M$ olsun. $d > c$ durumunu ele alırız. $d < c$ durumu aynıdır; yalnızca $a$ ile $b$'nin rolleri değişir ve aşağıda $\gamma$ yerine $-\gamma$ alınır. $\gamma > \max_{[a, b]} |p|$ seçin ve $z$ fonksiyonunu şöyle tanımlayın:
$$ z(t) = e^{\gamma (t - c)} - 1 . $$
O zaman $t < c$ için $z(t) < 0$ ve $z(c) = 0$ olur; ayrıca şu eşitsizlik geçerlidir:
$$ z'' + p z' = \gamma \, (\gamma + p) \, e^{\gamma (t - c)} > 0 . $$
$w = y + \varepsilon z$ fonksiyonunda $w(d) < M$ olacak kadar küçük bir $\varepsilon > 0$ seçin. $[a, d]$ üzerinde $w(a) = y(a) + \varepsilon z(a) < M$ olur, çünkü $y(a) \le M$ ve $z(a) < 0$'dır; ayrıca $w(c) = M$'dir. Bu yüzden $w$'nin $[a, d]$ üzerindeki en büyük değeri en az $M$'dir ve bu değer bir $t_1 \in (a, d)$ noktasında alınır. Orada $w'(t_1) = 0$ ve $w''(t_1) \le 0$'dır. Ama $t_1$ noktasında şu eşitsizlik geçerlidir:
$$ w'' + p w' = (y'' + p y') + \varepsilon (z'' + p z') > 0 , $$
Öte yandan orada $w'' + p w' = w''(t_1) \le 0$'dır. Bu çelişki, her $d$ için $y(d) = M$ olduğunu gösterir.
:::

Bu teoreme **güçlü maksimum ilkesi** (strong maximum principle) denir. Bir küçüklük koşulu gerektirmez: $p$ herhangi bir sürekli fonksiyon olabilir. Teorem $-y$'ye uygulanırsa, $y'' + p y' \le 0$ eşitsizliğini sağlayan bir çözümün, sabit değilse, iç minimumu olmadığını söyler. Bir $q y$ terimi, $q \le 0$ olmak koşuluyla eklenebilir. $q \le 0$ için $y'' + p y' + q y \ge 0$ olsun ve $y$ bir iç noktada pozitif bir en büyük değer alsın. Bu noktanın çevresinde $y > 0$ olan aralıkta $y'' + p y' \ge -q y \ge 0$ olur. Teorem $y$'yi orada, sonra da bütün $[a, b]$ üzerinde sabit yapar. $q > 0$ için önerme bozulur: $y = \sin t$, $[0, \pi]$ üzerinde $y'' + y = 0$ denklemini çözer ve maksimumu olan $1$'i $\frac{\pi}{2}$'de alır (@exr:bvp-maximum-q).

## Green fonksiyonunun işareti

Teoremi, fiziksel biçimi $-y'' + q y = g$ ($q \ge 0$) olan Dirichlet problemi için kullanırız. Bu, yan yüzeylerinden ısı kaybeden çubuğun durumudur.

::: proposition prop:bvp-green-sign (Karşılaştırma ve Green fonksiyonunun işareti)
$q \ge 0$ ve $g$, $[a, b]$ üzerinde sürekli olsun.

1. $v$ ve $w$, $C^2$ sınıfından olsun ve $(a, b)$ üzerinde $-v'' + q v \le -w'' + q w$, $v(a) \le w(a)$ ve $v(b) \le w(b)$ olsun. O zaman $[a, b]$ üzerinde $v \le w$ olur.
2. $-y'' + q y = g$, $y(a) = y(b) = 0$ problemi her $g$ için tek bir çözüme sahiptir ve Green fonksiyonu $[a, b]^2$ üzerinde $G \ge 0$ koşulunu sağlar.
3. $g \ge 0$ ise $y$ çözümü $y \ge 0$ koşulunu sağlar.
:::

::: proof
Madde 1 için $e = v - w$ olsun. O zaman $-e'' + q e \le 0$ olur ve $a$ ile $b$ noktalarında $e \le 0$'dır. $e$'nin bir $c$ noktasında pozitif bir en büyük değeri olduğunu varsayın. O zaman $c$ bir iç noktadır. $(\alpha, \beta)$, $c$ çevresinde $e > 0$ olan en büyük açık aralık olsun. Uçlarında $e = 0$'dır: $(a, b)$ içindeki bir uç süreklilikten dolayı $e$'nin sıfırıdır; $a$ ya da $b$ noktasında ise $e \le 0$ ve süreklilikten $e \ge 0$ olur. $(\alpha, \beta)$ üzerinde $e'' \ge q e \ge 0$ olur. Böylece $[\alpha, \beta]$ üzerinde $p = 0$ alan @thm:bvp-maximum, $e$'yi orada sabit yapar ve bu sabit $e(c) > 0$'dır. Bu, $e(\alpha) = 0$ ile çelişir.

$y$ homojen problemi çözüyorsa, Madde 1, $(v, w) = (y, 0)$ ve $(v, w) = (0, y)$ için $y = 0$ verir. Bu yüzden @thm:bvp-alternative tek bir çözüm verir ve @thm:bvp-green Green fonksiyonunu verir. $g \ge 0$ ise Madde 1, $(v, w) = (0, y)$ için $y \ge 0$ verir; bu Madde 3'tür. Karenin bir noktasında $G(t_0, s_0) < 0$ olduğunu varsayın. O zaman süreklilikten, $s_0$ çevresindeki bir $J$ aralığında $s$ için $G(t_0, s) < 0$ olur. $g \ge 0$, $J$ içindeki daha küçük bir aralıkta pozitif ve $J$ dışında $0$ olan sürekli bir fonksiyon olsun. O zaman $y(t_0) = \int_J G(t_0, s) g(s) \, ds < 0$ olur ve bu Madde 3 ile çelişir. Demek ki $G \ge 0$'dır.
:::

$-v'' + q v \le g$ olan ve iki uçta $v \le 0$ olan bir $v$ fonksiyonu alt çözümdür. $-w'' + q w \ge g$ olan ve uçlarda $w \ge 0$ olan bir $w$ fonksiyonu üst çözümdür. Önermenin 1. maddesi, $y$ çözümü için $v \le y \le w$ verir. Hiçbir şey çözmeden $y$ için sınırlar elde edilir.

::: example ex:bvp-sub-super (Çubuk için sınırlar)
$[0, 1]$ üzerinde $u(0) = u(1) = 0$ olan $-u'' = 1$ için $v = 0.09 \sin \pi t$ fonksiyonunda $-v'' = 0.09 \pi^2 \sin \pi t \le 0.89 < 1$ olur ve uçlarda $v = 0$'dır. Yani $v$ bir alt çözümdür. $w = 0.6 \big( t (1 - t) + 0.1 \big)$ fonksiyonunda $-w'' = 1.2 \ge 1$ olur ve uçlarda $w = 0.06 \ge 0$'dır. Yani $w$ bir üst çözümdür. Dolayısıyla şu eşitsizlik geçerlidir:
$$ 0.09 \sin \pi t \le u(t) \le 0.6 \big( t(1 - t) + 0.1 \big) , $$
@fig:bvp-maximum içindeki resim bunu $u = \frac12 t (1 - t)$ ile doğrular.
:::

::: figure fig:bvp-maximum {fig=n4-bvp-maximum width=1.0}
$[0, 1]$ üzerinde $u(0) = u(1) = 0$ olan $-u'' = 1$ için $v = 0.09 \sin \pi t$ alt çözümü (kesikli çizgi) ve $w = 0.6 (t(1 - t) + 0.1)$ üst çözümü (noktalı çizgi). $u = \frac12 t(1 - t)$ çözümü (sürekli çizgi), @prop:bvp-green-sign önermesinin öngördüğü gibi bu ikisinin arasında kalır.
:::

Basit biçimli bir üst çözüm, daha sonra iki kez kullanacağımız bir sınır verir. $q \ge 0$ olsun, $y(a) = y(b) = 0$ olan $-y'' + q y = g$ denklemi verilsin ve $|g| \le K$ olsun. $w = \frac{K}{2} (t - a)(b - t)$ fonksiyonunda $-w'' = K$ ve $q w \ge 0$ olur. Bu yüzden $-w'' + q w \ge \pm g$ olur ve uçlarda $w = 0$'dır. Önerme, $y$'ye ve $-y$'ye uygulanınca şunu verir:
$$ |y(t)| \le \frac{K}{2} (t - a)(b - t) \le \frac{K (b - a)^2}{8} . $$ {#eq:bvp-max-bound}
Aynı akıl yürütme bir ızgara üzerinde, @sec:bvp-numerics kısmında sonlu farklar için hata sınırını verecektir.

::: check chk:bvp-maximum
1. $(-1, 1)$ üzerinde $y'' \ge 0$ olan ve bir iç minimumu bulunan bir $y$ fonksiyonu verin. Bu neden @thm:bvp-maximum ile çelişmez?
2. $[0, 1]$ üzerinde $y(0) = y(1) = 0$ olan $-y'' + e^t y = 1$ probleminin çözümünün $0 \le y \le \frac18$ koşulunu sağladığını gösterin.
3. @thm:bvp-maximum ispatının neresinde $\gamma > \max |p|$ koşulu kullanılır?
:::
