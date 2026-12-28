---
title: Taylor serisi
source: content/N1-calculus/15-power-series/04-ps-taylor-series.md
source_hash: "7651d358"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@eq:ps-coefficient gereğince, toplamın merkezdeki türevleri bir kuvvet serisini belirler. Bunu tersine çevirin: pürüzsüz bir $f$ ile başlayın ve katsayıları $f^{(n)}(a)/n!$ olan seriyi oluşturun. Bu serinin kısmi toplamları, Bölüm 9'daki Taylor polinomlarıdır (@def:taylor-polynomial). Seri yakınsak mı ve toplamı $f$ midir?

::: definition def:taylor-series (Taylor serisi)
$f$ fonksiyonunun, $a$ noktasını içeren bir açık aralıkta her mertebeden türevi olsun. $f$ fonksiyonunun $a$ noktasındaki **Taylor serisi** (Taylor series), şu kuvvet serisidir:
$$ \sum_{n=0}^\infty \frac{f^{(n)}(a)}{n!} (x - a)^n . $$
Serinin $n$. dereceden kısmi toplamı, $f$ fonksiyonunun $a$ noktasındaki $T_n(x)$ Taylor polinomudur.
:::

::: lean def:taylor-series
:::

::: definition def:analytic-at (Analitik fonksiyon)
Bir $\delta > 0$ ve şu eşitliği sağlayan $c_n$ katsayıları varsa $f$ fonksiyonuna $a$ noktasında **analitik** (analytic) denir:
$$ f(x) = \sum_{n=0}^\infty c_n (x - a)^n \qquad\text{şu koşulu sağlayan her } x \text{ için: } |x - a| < \delta . $$
$f$ fonksiyonu bir $I$ açık aralığının her noktasında analitikse $I$ üzerinde analitiktir.
:::

::: lean def:analytic-at
:::

$f$ fonksiyonu $a$ noktasında analitikse, merkezi $a$ noktasına kaydırılmış hâliyle @cor:ps-smooth gereğince tanımdaki seri, $f$ fonksiyonunun $a$ noktasındaki Taylor serisidir. Yani $f$ fonksiyonu $a$ noktasında ancak ve ancak $a$ noktasındaki Taylor serisi $a$ çevresindeki bir aralıkta $f$'ye yakınsıyorsa analitiktir.

::: example ex:ps-taylor-examples (Analitik fonksiyonlar)
1. Bir polinom her noktada analitiktir: $a$ noktasındaki Taylor serisi sonlu sayıda terimden sonra biter ve toplamı polinomun kendisidir (bütün kuvvet serileri için ispat @exr:ps-recenter ile verilmiştir).
2. $a = 1$ noktasında $f(x) = 1/x$. Burada $f^{(n)}(x) = (-1)^n n!/x^{n+1}$ olur, yani $f^{(n)}(1)/n! = (-1)^n$ ve Taylor serisi $\sum (-1)^n (x - 1)^n$ serisidir. Bu seri $1 - x$ cinsinden geometriktir ve $|x - 1| < 1$ için toplamı $1/(1 + (x - 1)) = 1/x$ olur. Demek ki $f$ fonksiyonu 1 noktasında analitiktir ve seri ancak ve ancak $x \in (0, 2)$ ise yakınsar. Bu aralık, $f$ fonksiyonunun tanımsız olduğu 0 noktasına kadar uzanır.
:::

Sonraki teorem, ikinci soruyu kalan için bir sınırla yanıtlar.

::: theorem thm:taylor-series-converges (Bir Taylor serisinin yakınsaklığı)
$f$ fonksiyonunun $I = (a - r, a + r)$ aralığında her mertebeden türevi olsun ve şu eşitsizliği sağlayan $M$ ile $K$ sabitleri var olsun:
$$ |f^{(n)}(x)| \le M K^n \qquad\text{şu değerlerin her biri için: } n \ge 0 \text{ ve } x \in I . $$
O zaman $f$ fonksiyonunun $a$ noktasındaki Taylor serisi, her $x \in I$ için $f(x)$ değerine yakınsar.
:::

::: proof
$x \in I$ olsun. Lagrange kalanlı Taylor teoremi (@thm:taylor-lagrange) gereğince $a$ ile $x$ arasında, dolayısıyla $I$ içinde bir $\xi$ vardır ve şu eşitlik geçerlidir:
$$ f(x) - T_n(x) = \frac{f^{(n+1)}(\xi)}{(n + 1)!} (x - a)^{n+1} . $$
Böylece $b = K|x - a|$ için $|f(x) - T_n(x)| \le M \, b^{n+1}/(n + 1)!$ elde ederiz. Her $b \ge 0$ için $\sum b^n/n!$ serisi @thm:ratio-test ile yakınsar, çünkü $b/(n + 1)$ oranı 0'a yakınsar ($b = 0$ için ispatlanacak bir şey yoktur). Terimleri @prop:ser-terms-to-zero ile 0'a yakınsar, dolayısıyla $T_n(x) \to f(x)$ olur.
:::

::: lean thm:taylor-series-converges
:::

::: example ex:ps-exp-sin-cos (Üstel fonksiyon, sinüs ve kosinüs)
Bölüm 16'daki fonksiyonlarla: $\exp$ fonksiyonunun bütün türevleri $\exp$ fonksiyonudur ve $(-r, r)$ üzerinde en çok $e^r$ olurlar, yani $M = e^r$ ve $K = 1$ işe yarar. $\sin$ ve $\cos$ fonksiyonlarının türevleri $\pm \sin$ ve $\pm \cos$ fonksiyonlarıdır ve her aralıkta $M = 1$ ve $K = 1$ ile sınırlıdır. Böylece her gerçek $x$ için şu eşitlikler geçerlidir:
$$ e^x = \sum_{n=0}^\infty \frac{x^n}{n!} , \qquad \sin x = \sum_{n=0}^\infty \frac{(-1)^n x^{2n+1}}{(2n + 1)!} , \qquad \cos x = \sum_{n=0}^\infty \frac{(-1)^n x^{2n}}{(2n)!} . $$
Bölüm 16 ters yoldan gider ve bu üç fonksiyonu bu serilerle tanımlar.
:::

Bu varsayım gerekli değildir: $1/(1 - x)$ fonksiyonunun $n!/(1 - x)^{n+1}$ türevlerinin 0 yakınında $M K^n$ biçiminde bir sınırı yoktur, ama fonksiyon orada analitiktir. Sonraki örnek, Taylor serisi her yerde yakınsayan ama fonksiyona yakınsamayan pürüzsüz bir fonksiyondur.

::: example ex:ps-flat (Analitik olmayan pürüzsüz bir fonksiyon)
$x \ne 0$ için $g(x) = e^{-1/x^2}$ ve $g(0) = 0$ olsun. Bölüm 9, son kısmında, $g$ fonksiyonunun $\mathbb{R}$ üzerinde her mertebeden türevi olduğunu ve tüm $n$ için $g^{(n)}(0) = 0$ olduğunu ispatlar. Yani $g$ fonksiyonunun 0 noktasındaki Taylor serisi sıfır serisidir. Bu seri her $x$ için yakınsar ve toplamı 0'dır, ama $x \ne 0$ için $g(x) > 0$ olur. Taylor serisi $g$ fonksiyonuna yalnızca 0 noktasında eşittir ve $g$ fonksiyonu 0 noktasında analitik değildir. @fig:ps-analytic-smooth, $g$ ile $\exp$ fonksiyonunu karşılaştırır.
:::

::: figure fig:ps-analytic-smooth {fig=n1-analytic-vs-smooth width=1}
Analitik olan ve yalnızca pürüzsüz olan fonksiyon. (a) $e^x$ ve onun 0 noktasındaki $T_1$, $T_2$ ve $T_4$ Taylor polinomları; bu polinomlar fonksiyona bütün aralıkta yaklaşır. (b) $g(x) = e^{-1/x^2}$ ve onun 0 noktasındaki Taylor polinomları; bunların hepsi eksen üzerinde sıfır polinomudur. $g$ fonksiyonunun grafiği 0 noktasında o kadar düzdür ki hiçbir Taylor polinomu onu göremez.
:::

::: example ex:ps-taylor-no-derivatives (Türev almadan bir Taylor serisi)
$f(x) = 1/(1 + x^2)$ fonksiyonunun $a = 0$ noktasındaki Taylor serisini ve yarıçapını, türev hesaplamadan bulun.

$-x^2$ ile @prop:ser-geometric gereğince $|x| < 1$ için $f(x) = \sum_{n=0}^\infty (-1)^n x^{2n}$ olur. Bu, 0 yakınında toplamı $f$ olan bir kuvvet serisidir, dolayısıyla @cor:ps-uniqueness gereğince $f$ fonksiyonunun 0 noktasındaki Taylor serisidir. Katsayılar türevleri verir: $f^{(2n)}(0) = (-1)^n (2n)!$ ve $f^{(2n+1)}(0) = 0$. $x = 1$ noktasında terimler $\pm 1$ olur, yani yarıçap tam olarak 1'dir; oysa $f$ fonksiyonu bütün $\mathbb{R}$ üzerinde pürüzsüzdür. Notlar bu yarıçapı açıklar.
:::

::: pitfall pit:ps-taylor-converges
“Taylor serisi yakınsar” ile “Taylor serisi $f$ fonksiyonuna yakınsar” farklı önermelerdir. @ex:ps-flat içindeki $g$'nin serisi her yerde yakınsar, ama yanlış fonksiyona. Toplamın $f$ olduğunu ispatlamak için, @thm:taylor-series-converges içindeki gibi $f - T_n$ kalanını sınırlayın ya da $f$ için başka bir yolla bir kuvvet serisi bulup @cor:ps-uniqueness sonucunu kullanın.
:::

::: check chk:ps-taylor-series
1. $f(x) = 1/(2 - x)$ fonksiyonunun $a = 0$ noktasındaki Taylor serisini ve yarıçapını bulun.
2. $x^3$ fonksiyonunun $a = 1$ noktasındaki Taylor serisini bulun.
3. $f$ fonksiyonu $\mathbb{R}$ üzerinde pürüzsüz olsun, tüm $n$ ve $x$ için $|f^{(n)}(x)| \le 2^n$ olsun ve tüm $n$ için $f^{(n)}(0) = 0$ olsun. $f$ nedir?
:::
