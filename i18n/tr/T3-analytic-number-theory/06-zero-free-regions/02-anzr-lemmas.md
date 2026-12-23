---
title: "Holomorf fonksiyonlar üzerine iki lemma"
source: content/T3-analytic-number-theory/06-zero-free-regions/02-anzr-lemmas.md
source_hash: "8b875dc2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\sigma = 1$ yakınında $\zeta(s)$ hakkında bildiğimiz, $|\zeta(s)|$ için bir sınırdır. Sıfırlar ise $\frac{\zeta'}{\zeta}$'da görünür. Birinciden ikinciye giden yol, bir logaritmanın gerçek kısmı olan $\log|\zeta(s)|$'den geçer. Bu yüzden önce bir gerçek kısmın bütün fonksiyon hakkında ne bildiğini soruyoruz.

## Gerçek kısım fonksiyonu sınırlar

$f(z) = \frac{2z}{1 + z}$ fonksiyonu $|z| < 1$ diskini $\operatorname{Re} w < 1$ yarı düzleminin üzerine gönderir. Gerçek kısmı $1$'den küçüktür, ama $f(-0.9) = -18$'dir. Demek ki $\operatorname{Re} f$ için bir üst sınır, diskin tamamı üzerinde bir sınır vermez. Daha küçük $|z| \le \frac12$ diski üzerinde ise verir: orada $|f(z)| \le 2$'dir ve eşitlik $z = -\frac12$'de geçerlidir. $f(0) = 0$ olan bir fonksiyon için en kötü örnek budur. Bunu her disk için söyleyen lemmaya **Borel-Carathéodory lemması** (Borel-Carathéodory lemma) denir.

::: lemma lem:anzr-borel-caratheodory (Borel ve Carathéodory)
$0 < r < R$ olsun. $f$, $|z - a| \le R$ diskini içeren bir açık küme üzerinde holomorf olsun ve $|z - a| = R$ çemberi üzerinde $\operatorname{Re} f(z) \le A$ olsun.

1. $f(a) = 0$ ise $|z - a| \le r$ için
$$ |f(z)| \le \frac{2r A}{R - r} , \qquad |f'(z)| \le \frac{2R A}{(R - r)^2} . $$ {#eq:anzr-borel-caratheodory}
2. $f(a)$'nın değeri ne olursa olsun, $|z - a| \le r$ için $|f(z)| \le \frac{2r A}{R - r} + \frac{R + r}{R - r} |f(a)|$'dır.
:::

::: proof
$a = 0$ alabiliriz. Madde 1 için $f(z) = \sum_{n \ge 1} c_n z^n$ olsun. @thm:cif-analytic gereğince bu seri $|z| \le R$ için düzgün yakınsar. Çember üzerinde $\operatorname{Re} f(R e^{i\theta})$, $c_n R^n e^{in\theta}$ terimleri ile bu terimlerin eşleniklerinin toplamının yarısıdır. Terim terim integral alın: $\operatorname{Re} f(R e^{i\theta})$'nın $[0, 2\pi]$ üzerindeki integrali $0$'dır, $\operatorname{Re} f(R e^{i\theta}) \, e^{-in\theta}$'nın integrali de $n \ge 1$ için $\pi c_n R^n$'dir. İkincisinde $\operatorname{Re} f$ yerine $\operatorname{Re} f - A$ koyabiliriz. $A - \operatorname{Re} f$ fonksiyonu negatif değildir, dolayısıyla
$$ \pi |c_n| R^n \le \int_0^{2\pi} \big( A - \operatorname{Re} f(R e^{i\theta}) \big) \, d\theta = 2\pi A . $$
Buradan $n \ge 1$ için $|c_n| \le \frac{2A}{R^n}$ bulunur. $x = \frac rR$ ile bu şunu verir:
$$ |f(z)| \le 2A \sum_{n \ge 1} x^n = \frac{2A x}{1 - x} , \qquad |f'(z)| \le \frac{2A}{R} \sum_{n \ge 1} n x^{n - 1} = \frac{2A}{R (1 - x)^2} , $$
bunlar da istenen iki sınırdır. Madde 2 için 1. maddeyi, gerçek kısmı en çok $A + |f(0)|$ olan $f - f(0)$'a uygulayın (@exr:anzr-borel-shift).
:::

Cauchy'nin @eq:cif-estimates kestirimi, çember üzerinde $|f|$'yi gerektirir. Burada gerçek kısım için bir üst sınır yeterlidir, çünkü onun ortalama değeri $0$'dır. Schwarz lemması ikinci bir ispat verir (@exr:anzr-borel-equality). Sınıra ulaşan bir fonksiyon @fig:anzr-borel içinde gösterilmiştir.

::: figure fig:anzr-borel {fig=t3-anzr-borel width=0.95}
$f(z) = \frac{2z}{1 + z}$ fonksiyonu. Solda: birim diskte yarıçapı $\frac14$ (düz çizgi), $\frac12$ (kesikli) ve $0.7$ (noktalı) olan çemberler. Sağda: onların $\operatorname{Re} w < 1$ yarı düzlemindeki görüntüleri. Noktalar $z = -\frac12$ ve $f(-\frac12) = -2$'dir; orada $\frac{2r}{1 - r}$ sınırına ulaşılır.
:::

Ana teoremler yalnızca $f'$ için olan sınırı kullanır, @exr:anzr-entire ise 2. maddeyi kullanır.

## Yakın sıfırlar

$f$'nin bir $\rho$ sıfırının yakınında $\frac{f'}{f}$ neye benzer? $\zeta$ ve $\gamma_1 = 14.1347\ldots$ ile ilk sıfırı $\rho_1 = \frac12 + i\gamma_1$ için program, $s = \sigma + i\gamma_1$ noktalarında şu sayıları verir.

| $\sigma$ | $0.51$ | $0.6$ | $0.75$ | $1$ |
|---|---|---|---|---|
| $\frac{\zeta'}{\zeta}(s)$ | $99.595 - 0.082i$ | $9.601 - 0.079i$ | $3.609 - 0.074i$ | $1.624 - 0.066i$ |
| $\frac{1}{s - \rho_1}$ | $100$ | $10$ | $4$ | $2$ |

$\frac{1}{s - \rho_1}$ terimi büyük parçayı açıklar, kalan ise sınırlı kalır. Sonraki lemma bunu, sınırı bilinen her holomorf fonksiyon için ispatlar.

::: lemma lem:anzr-local (Yerel formül)
$R > 0$ olsun ve $f$, $|s - s_0| \le R$ diskini içeren bir açık küme üzerinde holomorf olsun. $f(s_0) \neq 0$ olsun ve şu geçerli olsun:
$$ \Big| \frac{f(s)}{f(s_0)} \Big| \le e^M \qquad (|s - s_0| \le R) . $$ {#eq:anzr-local-bound}
$\rho$, $f$'nin $|\rho - s_0| \le \frac R2$ olan sıfırlarını dolaşsın; her biri katlılığı kadar tekrarlansın. O zaman $|s - s_0| \le \frac R4$ için, $s$ bir sıfır değilse,
$$ \Big| \frac{f'}{f}(s) - \sum_\rho \frac{1}{s - \rho} \Big| \le \frac{16 M}{R} . $$ {#eq:anzr-local}
:::

::: proof
*Sıfırlara bölün.* Sonlu sayıda $\rho$ vardır, çünkü $f$, $s_0$ yakınında $0$ değildir (@thm:cif-identity). Şunu koyun:
$$ g(s) = \frac{f(s)}{f(s_0)} \prod_\rho \frac{s_0 - \rho}{s - \rho} . $$
Kaldırılabilir tekillikler doldurulduktan sonra $g$, $f$'nin holomorf olduğu yerde holomorftur, $g(s_0) = 1$'dir ve $g$'nin $|s - s_0| \le \frac R2$ olan hiçbir sıfırı yoktur.

*Sınır korunur.* $|s - s_0| = R$ çemberi üzerinde $|s - \rho| \ge R - \frac R2 \ge |s_0 - \rho|$'dur. Demek ki her çarpanın mutlak değeri en çok $1$'dir ve bu çember üzerinde $|g| \le e^M$'dir. @cor:cif-maximum-boundary gereğince diskin tamamı üzerinde $|g| \le e^M$'dir. $f$'nin yarıçapı $R$ olan çember üzerindeki sıfırları zarar vermez, çünkü yalnızca $|\rho - s_0| \le \frac R2$ olan sıfırlara böleriz.

*Logaritmayı alın.* $g$'nin büyük diskteki sıfırlarının sayısı sonludur ve bunların $s_0$'a uzaklığı $\frac R2$'den büyüktür. Demek ki yarıçapı $\frac R2$'den biraz büyük olan, $s_0$ merkezli bir açık diskte $g$'nin sıfırı yoktur. Orada $h$ holomorf ve $h(s_0) = 0$ olmak üzere $g = e^h$'dir (@cor:cint-log-simply-connected). Ayrıca $\operatorname{Re} h = \log|g| \le M$'dir.

*Birinci lemmayı kullanın.* $\frac R4 < \frac R2$ yarıçaplarıyla $h$ için @lem:anzr-borel-caratheodory lemmasının 1. maddesi, $|s - s_0| \le \frac R4$ için $|h'(s)| \le 2 \cdot \frac R2 \cdot M \cdot (\frac R4)^{-2} = \frac{16M}{R}$ verir. Son olarak $h' = \frac{g'}{g} = \frac{f'}{f} - \sum_\rho \frac{1}{s - \rho}$'dur.
:::

::: example ex:anzr-local (Yalnızca bir sıfırı olan bir fonksiyon)
$f(z) = (1 - 4z) e^z$, $s_0 = 0$ ve $R = 1$ olsun. Birim disk üzerinde $|f| \le 5e$'dir, dolayısıyla $M = 1 + \log 5 = 2.609\ldots$'dur. $\frac14$ sıfırı, sayılacak kadar yakındır ve $\frac{f'}{f}(z) = \frac{1}{z - 1/4} + 1$'dir. @eq:anzr-local içindeki gerçek fark $1$'dir ve lemma $16M = 41.8$'e izin verir.
:::

Üç yarıçap @fig:anzr-local içinde gösterilmiştir. $\zeta(s)$ ve $L(s, \chi)$ için her zaman şunları alırız:
$$ s_0 = \tfrac{17}{16} + it , \qquad R = \tfrac12 . $$ {#eq:anzr-center}
O zaman büyük disk $\frac{9}{16} \le \sigma \le \frac{25}{16}$ şeridindedir ve formül $\sigma + it$'de $\frac{15}{16} \le \sigma \le \frac{19}{16}$ için geçerlidir. Hata en çok $32M$'dir.

::: figure fig:anzr-local {fig=t3-anzr-local width=0.6}
$R = \frac12$ ile, @lem:anzr-local lemmasındaki $s_0 = \frac{17}{16} + it$ merkezli üç çember. Fonksiyon düz çizgili çemberin içinde sınırlıdır, kesikli çemberin içindeki sıfırlar toplamdadır ve formül noktalı çemberin içinde geçerlidir. Beş sıfır (çarpılar) uydurmadır.
:::

## Her seferinde bir sıfır

$s = \sigma + it$, toplamdaki bütün $\rho = \beta + i\gamma$ sıfırlarının sağında olsun. O zaman her terimin gerçek kısmı pozitiftir:
$$ \operatorname{Re} \frac{1}{s - \rho} = \frac{\sigma - \beta}{(\sigma - \beta)^2 + (t - \gamma)^2} > 0 . $$ {#eq:anzr-positive}
Demek ki istemediğimiz her sıfırı atabiliriz: $\rho$ sıfırlarının her $S$ kümesi için
$$ - \operatorname{Re} \frac{f'}{f}(s) \le \frac{16M}{R} - \sum_{\rho \in S} \operatorname{Re} \frac{1}{s - \rho} $$ {#eq:anzr-one-sided}
geçerlidir. Kaç sıfır olduğunu bilmemiz gerekmez.

::: check chk:anzr-lemmas
1. $f(0) = 0$ ve $|z| = 1$ üzerinde $\operatorname{Re} f \le 1$ olsun. $|z| \le \frac13$ için $|f|$ ne kadar büyük olabilir?
2. @lem:anzr-local lemmasının ispatı, çarpımdaki sıfırların $|\rho - s_0| \le \frac R2$ koşulunu sağladığını nerede kullanır?
3. $-\operatorname{Re} \frac{f'}{f}(s)$ için neden @eq:anzr-one-sided gibi bir alt sınır yoktur?
:::
