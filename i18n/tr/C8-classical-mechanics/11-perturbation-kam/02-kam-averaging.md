---
title: "Ortalama alma"
source: content/C8-classical-mechanics/11-perturbation-kam/02-kam-averaging.md
source_hash: "33a59e2c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Yavaş bir değişken, hızlı bir salınımı yalnızca ortalaması aracılığıyla hisseder. Bu kısım bu cümleyi kesinleştirir, bir hata sınırı verir ve sarsılan bir sarkacın neden baş aşağı durabildiğini bununla açıklar.

## Teorem

$f$'nin $t$'ye göre periyodu $2\pi$ olmak üzere $x' = \varepsilon f(x, t)$ denklemini ele alın. Bir periyotta $x$ yaklaşık $\varepsilon$ kadar hareket eder. Demek ki $f$ bütün bir periyot boyunca neredeyse aynı $x$'i görür ve yalnızca ortalamanın önemli olmasını bekleyebiliriz:
$$ \bar f(x) = \frac1{2\pi}\int_0^{2\pi}f(x, t)\,dt . $$ {#eq:kam-mean}

::: theorem thm:kam-averaging (Ortalama alma)
$D \subseteq \mathbb{R}^m$ açık olsun ve $f \colon D \times \mathbb{R} \to \mathbb{R}^m$, $C^1$ sınıfından, $t$'ye göre periyodu $2\pi$ olan ve $B, L > 0$ sabitleri için $\lvert f\rvert \le B$ ve $\lVert\partial f/\partial x\rVert \le L$ sağlayan bir fonksiyon olsun. $Y$, $[0, T]$ üzerinde $Y' = \bar f(Y)$, $Y(0) = x_0$'ı çözsün ve $D$, bütün $Y(\tau)$ noktaları etrafındaki $\rho > 0$ yarıçaplı kapalı yuvarları içersin. Şunu koyun:
$$ C = 2\pi B(1 + LT)e^{LT} . $$ {#eq:kam-averaging-constant}
O zaman $0 < \varepsilon < \rho/C$ için $x' = \varepsilon f(x, t)$, $x(0) = x_0$'ın çözümü $[0, T/\varepsilon]$ üzerinde vardır ve
$$ \lvert x(t) - Y(\varepsilon t)\rvert \le C\varepsilon \qquad \text{şu aralık için: } 0 \le t \le \frac T\varepsilon . $$ {#eq:kam-averaging-bound}
:::

::: lean thm:kam-averaging
:::

Bunu @exr:kam-averaging alıştırmasında ispatlarsınız. Asıl nokta kısadır. $y(t) = Y(\varepsilon t)$ ve $g = f - \bar f$ olsun. $g$'nin ortalaması $0$ olduğundan $G(x, t) = \int_0^tg(x, s)\,ds$ integrali $t$'ye göre periyodiktir. Demek ki süre uzun olduğu hâlde sınırlı kalır. $y(s)$ noktası en çok $\varepsilon B$ hızıyla hareket eder ve bu, sınırlı ikinci bir terim ekler. Dolayısıyla $\varepsilon\int_0^tg(y(s), s)\,ds$'nin büyüklüğü $\varepsilon$'dur ve gerisini Gronwall eşitsizliği yapar. $x$'in $T/\varepsilon$ anından önce $D$'den çıkmadığını da göstermek gerekir.

Teorem, $1/\varepsilon$ mertebesindeki süreleri denetler, daha uzun süreleri denetlemez. Sabit, $T$ ile $Te^{LT}$ gibi büyür.

::: example ex:kam-averaging (Dalgacıklı bir sönüm)
$x' = -\varepsilon x(1 + 2\cos t)$ ve $x(0) = 1$ olsun. Ortalaması alınmış denklem $Y' = -Y$'dir. İkisinin de formülü vardır:
$$ x(t) = e^{-\varepsilon(t + 2\sin t)} , \qquad Y(\varepsilon t) = e^{-\varepsilon t} . $$ {#eq:kam-ripples}
Fark en çok $e^{2\varepsilon} - 1$'dir ve bu, $0 < \varepsilon \le 0.1$ için $3\varepsilon$'dan küçüktür. Burada sınır bütün $t \ge 0$ için geçerlidir, ama bu şanstır: iki çözüm de $0$'a gider. @fig:kam-averaging iki eğriyi ve farkın $\varepsilon$'a bölümünü gösteriyor.
:::

::: figure fig:kam-averaging {fig=c8-kam-averaging width=0.95}
$x' = -\varepsilon x(1 + 2\cos t)$ denklemi. (a) $\varepsilon = 0.1$ için, $30$ anına kadar, çözüm (vurgulu) ve ortalaması $e^{-\varepsilon t}$ (kesikli). (b) $\varepsilon = 0.1$ ve $\varepsilon = 0.02$ (açık renkli) için, $\varepsilon t$'ye karşı, farkın $\varepsilon$'a bölümü. İki eğri de $-3$ ile $3$ arasında kalır. Program bunu kontrol eder.
:::

::: example ex:kam-van-der-pol (van der Pol'ün limit çevrimi)
$x'' + x = \varepsilon(1 - x^2)x'$ olsun. $\varepsilon = 0$ için çözümler, sabit $r$ ve $\theta$ ile $x = r\cos(t + \theta)$, $x' = -r\sin(t + \theta)$'dır. $\varepsilon > 0$ için aynı formülleri değişken $r$ ve $\theta$ ile kullanırız. $r^2 = x^2 + x'^2$'den $rr' = \varepsilon(1 - x^2)x'^2$ elde ederiz, dolayısıyla $\beta = t + \theta$ ile
$$ r' = \varepsilon r\sin^2\beta\,(1 - r^2\cos^2\beta) , \qquad \theta' = \varepsilon\sin\beta\cos\beta\,(1 - r^2\cos^2\beta) . $$ {#eq:kam-van-der-pol}
$t$ üzerinden ortalamalar $\frac r2\bigl( 1 - \frac{r^2}4 \bigr)$ ve $0$'dır. Ortalaması alınmış yarıçap $R' = \frac R2\bigl( 1 - \frac{R^2}4 \bigr)$'ü çözer, dolayısıyla
$$ R(\tau)^2 = \frac4{1 + (4/R(0)^2 - 1)e^{-\tau}} . $$ {#eq:kam-van-der-pol-radius}
$R(0) > 0$ olan her çözüm $R = 2$'ye yakınsar. Demek ki, başlangıç ne olursa olsun, $T/\varepsilon$ anına kadar osilatör, genliği $2$'ye giden bir harekete $C\varepsilon$ yakınlıkta kalır. @thm:kam-averaging, $r$'nin sınırlı ve $0$'dan uzak kaldığı bir $D$ bölgesiyle uygulanır.
:::

## Birkaç hızlı açı

@eq:kam-equations içinde hızlı değişkenler açılardır ve bunlardan $n$ tane vardır. Zaman üzerinden ortalamanın yerine tor üzerinden ortalama konur.

::: definition def:kam-averaging-principle (Ortalama alma ilkesi)
$T^n \times D$ üzerinde $\varphi' = \nu(I) + \varepsilon f(\varphi, I)$, $I' = \varepsilon g(\varphi, I)$'yı ele alın. İkinci denklemin yerine, $1/\varepsilon$ mertebesindeki sürelere kadar, aşağıdaki denklemi koyma kuralına **ortalama alma ilkesi** (averaging principle) denir:
$$ J' = \varepsilon\,\bar g(J) , \qquad \bar g(J) = \frac1{(2\pi)^n}\int_{[0, 2\pi]^n}g(\varphi, J)\,d\varphi_1 \cdots d\varphi_n . $$ {#eq:kam-torus-mean}
:::

::: lean def:kam-averaging-principle
:::

Bu bir ilkedir, bir teorem değildir. Rezonanssız bir $\nu$ için @prop:larn-weyl onu akla yatkın kılar: zaman ortalamaları tor üzerinden ortalamalardır. $n = 1$ ve $\nu(I) \ge \nu_0 > 0$ için bir teoremdir. Açı yeni zaman olarak alınabilir ve o zaman @thm:kam-averaging, $dI/d\varphi$'deki $\varepsilon^2$ büyüklüğünde terimler farkıyla uygulanır. $n \ge 2$ için yanlış olabilir.

::: example ex:kam-averaging-fails (Bir rezonans)
$n = 2$, $\nu = (1, 1)$ olsun ve bir yavaş değişken için $I' = \varepsilon(1 + \cos(\varphi_1 - \varphi_2))$ olsun. Tor üzerinden ortalama $1$'dir, dolayısıyla ilke $J' = \varepsilon$ verir. Ama $\varphi_1 - \varphi_2$ sabittir. $0$ ise $I' = 2\varepsilon$, $\pi$ ise $I' = 0$'dır. $1/\varepsilon$ anında hatanın büyüklüğü $1$'dir.
:::

Bir Hamilton sistemi için $g = -\partial H_1/\partial\varphi$'dir. $H_1$ her açıda periyodik olduğundan bunun tor üzerinden ortalaması $0$'dır. Demek ki ilke, etkilerin $1/\varepsilon$ anına kadar sonlu bir miktar değişmediğini söyler. O zaman @eq:kam-trivial sınırı gereğinden çok büyüktür. İstisnalar rezonanslardır ve bunlara @sec:kam-resonances kısmında döneriz.

## Sarsılan sarkaç

Bölüm 4'te, askı noktası yeterince hızlı aşağı yukarı hareket ederse bir sarkacın dik durabildiğini gördük. O ispat küçük açılar içindi ve bir izin hesabıydı. Ortalama alma nedeni verir ve bütün açılar için geçerlidir.

$\phi$, dik konumdan ölçülen açı ve askı noktasının yüksekliği $d\cos\Omega t$ olsun. @eq:sosc-pivot gereğince
$$ \phi'' = \frac{g - d\,\Omega^2\cos\Omega t}\ell\sin\phi . $$ {#eq:kam-kapitza}
Askı noktasının en büyük hızı $a = d\,\Omega$'yı sabit tutarız ve $\Omega$'yı büyütürüz. O zaman $d = a/\Omega$ genliği küçüktür. $\Omega^2$'li terim küçük değildir, ama bir türevdir. Bu yüzden $\phi'$ yerine
$$ w = \phi' + \frac a\ell\sin\Omega t\sin\phi $$ {#eq:kam-kapitza-w}
kullanırız. $s = \Omega t$ zamanında büyük terim kaybolur:
$$ \frac{d\phi}{ds} = \frac1\Omega\Bigl( w - \frac a\ell\sin s\sin\phi \Bigr) , \qquad \frac{dw}{ds} = \frac1\Omega\Bigl( \frac g\ell\sin\phi + \frac a\ell\sin s\cos\phi\,\bigl( w - \frac a\ell\sin s\sin\phi \bigr) \Bigr) . $$ {#eq:kam-kapitza-system}
Bu, $\varepsilon = 1/\Omega$ ile @thm:kam-averaging teoreminin biçimindedir.

::: proposition prop:kam-kapitza (Ortalaması alınmış potansiyel)
$g, \ell, a > 0$'ı, $T > 0$'ı ve $\phi(0)$ ile $\phi'(0)$ değerlerini sabit tutun. $\psi$,
$$ \psi'' = -V'(\psi) , \qquad V(\psi) = \frac g\ell\cos\psi + \frac{a^2}{4\ell^2}\sin^2\psi , $$ {#eq:kam-kapitza-potential}
denklemini $\psi(0) = \phi(0)$ ve $\psi'(0) = \phi'(0)$ ile çözsün.

1. $C$ ve $\Omega_0$ vardır, öyle ki $0 \le t \le T$ ve $\Omega \ge \Omega_0$ için $\lvert\phi(t) - \psi(t)\rvert \le C/\Omega$'dır.
2. $d^2\Omega^2 > 2g\ell$ ise $V$'nin $\psi = 0$'da kesin bir yerel minimumu vardır ve en yakın maksimumlar $\cos\psi = 2g\ell/(d^2\Omega^2)$'dedir.
3. $d^2\Omega^2 \le 2g\ell$ ise $V$'nin $\psi = 0$'da kesin bir yerel maksimumu vardır.
:::

::: lean prop:kam-kapitza
:::

Bunu @exr:kam-kapitza alıştırmasında ispatlarsınız. Koşul, @prop:sosc-kapitza önermesininkidir. Yeni terimin bir anlamı vardır. $\phi'$'nün hızlı kısmı $-\frac a\ell\sin\Omega t\sin\phi$'dir ve karesinin yarısının ortalaması $\frac{a^2}{4\ell^2}\sin^2\phi$'dir. Demek ki ortalaması alınmış potansiyel, ikisi de $m\ell^2$'ye bölünmek üzere, potansiyel enerji artı hızlı hareketin ortalama kinetik enerjisidir. Bu enerji $\phi = 0$'da $0$'dır, yatay bir sarkaç için ise büyüktür. Sarkacı düşey doğruya doğru iter.

@fig:kam-kapitza, potansiyeli $a^2 = 2g\ell$ eşiğinin iki yanında gösteriyor.

::: figure fig:kam-kapitza {fig=c8-kam-kapitza width=0.95}
$g/\ell = \ell = 1$ için ortalaması alınmış sarkaç. (a) $V$ potansiyeli. $a = 1$ (açık renkli) için dik konum $\psi = 0$ bir maksimumdur, $a = 2$ için ise $\pm60^\circ$'deki maksimumlar arasında bir minimumdur. (b) $a = 2$, $\Omega = 20$ ve $\phi(0) = 0.5$ için $\phi$ açısı (vurgulu) ve ortalaması $\psi$ (kesikli).
:::

::: example ex:kam-kapitza (Baş aşağı bir sarkaç)
$g/\ell = \ell = 1$ ve $a = 2$ olsun. O zaman $V = \cos\psi + \sin^2\psi$'dir. Maksimumlar $\cos\psi = \frac12$'de, yani $\pm60^\circ$'dedir ve orada $V = 1.25$'tir; buna karşılık $V(0) = 1$'dir. Sarkaç $\phi(0) = 0.5$ ile durgun hâlden başlasın. Runge-Kutta yöntemiyle yapılan bir hesaba göre, $0 \le t \le 10$ için $\phi$ ile $\psi$ arasındaki en büyük fark şudur:

| $\Omega$ | 20 | 40 | 80 | 160 |
| --- | --- | --- | --- | --- |
| $d$ | 0.1 | 0.05 | 0.025 | 0.0125 |
| $\max\lvert\phi - \psi\rvert$ | 0.124 | 0.064 | 0.033 | 0.016 |

1\. iddianın söylediği gibi, $\Omega$ iki katına çıktığında yarıya iner. @fig:kam-kapitza bu hesapların ilkini gösteriyor.
:::

Önerme, sabit bir $T$ süresi için bir ifadedir. Dik konumun bütün zamanlar için kararlı olduğunu söylemez. Bütün zamanlar için bir kararlılık ispatı, @thm:kam-twist teoremindekiler gibi değişmez eğriler gerektirir.

::: check chk:kam-averaging
1. $x' = \varepsilon x^2\cos^2t$'nin ortalamasını alın ve ortalaması alınmış denklemi $x(0) = 1$ için çözün. @thm:kam-averaging teoremini hangi $T$'ler için kullanabilirsiniz?
2. İspat, $f$'nin bir periyodu olduğunu nerede kullanır? Ortalama değeri olmayan sınırlı bir $f$ ile $x' = \varepsilon f(t)$'yi ele alın.
3. Uzunluğu $\ell = 0.2$ m olan bir çubuğun askı noktası için $d\,\Omega = 3$ m/s'dir. Çubuk düşeyden ne kadar eğilebilir ve yine de düşeye doğru ortalaması alınmış bir kuvvet hisseder? $g = 9.81$ m/s$^2$ alın.
:::
