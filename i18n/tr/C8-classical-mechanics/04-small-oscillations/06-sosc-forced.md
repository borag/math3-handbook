---
title: "Zorlanmış salınımlar"
source: content/C8-classical-mechanics/04-small-oscillations/06-sosc-forced.md
source_hash: "fb1e3ea7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Normal koordinatlarda her mod, periyodik bir kuvvete tek bir yay gibi yanıt verir.

## Tek kuvvet, çok osilatör

Doğrusallaştırılmış sisteme $\Omega > 0$ frekansıyla bir kuvvet etki etsin; sabit bir $f$ sütunu, kuvvetin her koordinata ne kadar güçlü etki ettiğini söyler. Sürtünme en basit biçimde, $\gamma \ge 0$ olmak üzere $-\gamma T_0q'$ olarak etki etsin. Denklem şudur:
$$ T_0q'' + \gamma T_0q' + U_0q = \cos(\Omega t)\,f . $$ {#eq:sosc-forced}
$q = \sum_k y_ks_k$ koyun ve $s_k$ ile çarpın. @eq:sosc-orthogonal gereğince denklem ayrılır:
$$ y_k'' + \gamma y_k' + \lambda_ky_k = f_k\cos\Omega t , \qquad f_k = s_k \cdot f . $$ {#eq:sosc-forced-modes}
$k$ modunun durgun olduğu bir noktaya etki eden bir kuvvet için $f_k = 0$'dır ve kuvvet bu modu uyarmaz.

::: proposition prop:sosc-forced (Periyodik bir kuvvete yanıt)
1. $\gamma = 0$ olsun ve $f_k \ne 0$ olan her $k$ için $\Omega^2 \ne \lambda_k$ olsun. O zaman
$$ q(t) = \cos(\Omega t)\sum_{f_k \ne 0}\frac{f_k}{\lambda_k - \Omega^2}\,s_k $$ {#eq:sosc-response}
@eq:sosc-forced denkleminin, periyodu kuvvetinkiyle aynı olan bir çözümüdür.
2. $\gamma = 0$ olsun ve $f_k \ne 0$ olan bir $k$ için $\Omega^2 = \lambda_k$ olsun. O zaman @eq:sosc-forced denkleminin her çözümü sınırsızdır ve hiçbiri periyodik değildir.
3. $\gamma > 0$ olsun ve $U_0$ pozitif tanımlı olsun. O zaman periyodu $2\pi/\Omega$ olan tek bir çözüm vardır ve $t \to \infty$ iken her çözüm ona yaklaşır. Bu çözümde $y_k$, genliği şu olan bir salınımdır:
$$ \frac{\lvert f_k\rvert}{\sqrt{(\nu_k^2 - \Omega^2)^2 + \gamma^2\Omega^2}} . $$ {#eq:sosc-amplitude}
$f_k \ne 0$ ve $\gamma^2 < 2\nu_k^2$ ise bu genlik $\Omega = \sqrt{\nu_k^2 - \gamma^2/2}$'de en büyüktür.
:::

::: proof
1. $f_k \ne 0$ için $y_k = f_k\cos(\Omega t)/(\lambda_k - \Omega^2)$ fonksiyonu @eq:sosc-forced-modes denklemini çözer, $f_k = 0$ için ise $y_k = 0$ çözer.

2. @prop:lsys-resonance gereğince, bu $k$ için denklemin bir çözümü $f_kt\sin(\Omega t)/(2\Omega)$'dır. Öbür her çözümün ondan farkı $A\cos(\Omega t - \delta)$'dır ve bu sınırlıdır. Demek ki her çözüm için $y_k$ sınırsızdır, $q$ da öyle. Sürekli periyodik bir fonksiyon ise sınırlıdır.

3. Her $k$ için @eq:sosc-forced-modes denkleminin, genliği @eq:sosc-amplitude olan periyodik bir çözümü vardır; bu genlik, @eq:lsys-amplitude formülünün $\lvert f_k\rvert$ katıdır. İki çözümün farkı, $y'' + \gamma y' + \nu_k^2y = 0$ denkleminin bir çözümüdür. $\gamma > 0$ ve $\nu_k^2 > 0$ olduğundan karakteristik köklerinin gerçek kısımları negatiftir, dolayısıyla fark $0$'a yakınsar. $0$'a yakınsayan periyodik bir fonksiyon $0$'dır, dolayısıyla yalnız bir periyodik çözüm vardır. Maksimumun yeri @prop:lsys-resonance önermesinin bir parçasıdır.
:::

::: lean prop:sosc-forced
:::

Rezonansta, sürtünme yokken çözüm $t$ gibi büyür. Gerçek bir sistemde sürtünme ya da doğrusal olmayan terimler büyümeyi durdurur.

## İki kütle

::: example ex:sosc-resonance (İki kütleden birine etki eden bir kuvvet)
@eq:sosc-chain zincirini $n = 2$ ve $k/m = 1$ ile alın ve $\cos\Omega t$ kuvveti birinci kütleye etki etsin. Modlar için $s_1 = \frac{1}{\sqrt2}(1, 1)$ ile $\lambda_1 = 1$ ve $s_2 = \frac{1}{\sqrt2}(1, -1)$ ile $\lambda_2 = 3$'tür. Demek ki $f_1 = f_2 = \frac{1}{\sqrt2}$'dir ve @eq:sosc-response şunu verir:
$$ q_1 = \frac{2 - \Omega^2}{(1 - \Omega^2)(3 - \Omega^2)}\cos\Omega t , \qquad q_2 = \frac{1}{(1 - \Omega^2)(3 - \Omega^2)}\cos\Omega t . $$ {#eq:sosc-two-masses}
$\Omega$, $1$'e ya da $\sqrt3$'e yaklaştıkça genlikler sınırsız büyür. Sürtünme varken iki tepe sonludur (@fig:sosc-resonance). $\Omega = \sqrt2$ için birinci kütle, yani ittiğimiz kütle, yerinde durur. İkinci kütle $-\cos\sqrt2t$ olarak hareket eder ve aralarındaki yay her an kuvveti götürür. $\sqrt2$ sayısı, birinci kütle sabitlendiğinde ikinci kütlenin frekansıdır. @prop:sosc-interlace gereğince $1$ ile $\sqrt3$ arasındadır.
:::

::: figure fig:sosc-resonance {fig=c8-sosc-resonance width=0.85}
@ex:sosc-resonance örneğindeki birinci kütlenin genliği, kuvvetin $\Omega$ frekansına karşı; sürtünmesiz ve $\gamma = 0.1$ ile. Kesikli çizgiler $1$ ve $\sqrt3$ normal frekanslarını işaretler. Sürtünme yokken genlik bunların yakınında sınırsızdır ve $\Omega = \sqrt2$'de $0$'dır.
:::

::: pitfall pit:sosc-resonance (Rezonansta periyodik yanıt yoktur)
@eq:sosc-response formülünün paydasında $\Omega^2 = \lambda_k$'de bir sıfır vardır. Bu, genliği sonsuz olan periyodik bir hareket demek değildir, çünkü hiç periyodik çözüm yoktur. $t\sin(\Omega t)/(2\Omega)$ hareketi durgun hâlden başlar, her an sonludur ve $t$ ile büyür.
:::

::: check chk:sosc-forced
1. @ex:sosc-resonance örneğindeki kuvvet her iki kütleye de eşit etki ediyor: $f = (1, 1)$. Hangi $\Omega$ frekanslarında rezonans vardır?
2. @ex:sosc-co2 örneğindeki molekül, sürtünme olmadan, doğru boyunca bir $\cos(\Omega t)\,(1, 0, 0)$ kuvvetinin etkisindedir. Sıfır mod ne yapar?
3. $y'' + 0.1y' + y = \cos\Omega t$ için $\Omega = 1$'deki genliği bulun ve $0$'a yakın $\Omega$ için olanla karşılaştırın.
:::
