---
title: "Cebirsel tam sayılar"
source: content/A8-representations-of-finite-groups/07-burnside-paqb/02-bpq-integers.md
source_hash: "608eff6e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$i$, $\sqrt 2$ ve $\omega = e^{2\pi i/3}$ sayıları tam sayı değildir, ama her biri tam sayı katsayılı ve baş katsayısı $1$ olan bir polinomun köküdür: $x^2 + 1$, $x^2 - 2$ ve $x^2 + x + 1$. $\frac12$ sayısı $2x - 1$'in köküdür, ama böyle hiçbir polinomun kökü değildir. Bu kısım, birinci türden sayıların bir halka oluşturduğunu, bu halkanın her karakter değerini içerdiğini ve halkanın rasyonel elemanlarının tam sayılar olduğunu gösterir.

## Tanım ve örnekler

::: definition def:bpq-algebraic-integer (Cebirsel tam sayı)
$\alpha$ bir karmaşık sayı olsun. $n \ge 1$ ve $a_0, \dots, a_{n-1} \in \mathbb{Z}$ olmak üzere monik bir $f = x^n + a_{n-1}x^{n-1} + \dots + a_0$ polinomu için $f(\alpha) = 0$ ise $\alpha$'ya **cebirsel tam sayı** (algebraic integer) denir.
:::

::: lean def:bpq-algebraic-integer
:::

Her $m$ tam sayısı bir cebirsel tam sayıdır, $x - m$'nin köküdür. $\varepsilon^n = 1$ olan her $\varepsilon$ birim kökü bir cebirsel tam sayıdır, $x^n - 1$'in köküdür. $\varphi = \frac{1 + \sqrt 5}{2}$ altın oranı bir cebirsel tam sayıdır, $x^2 - x - 1$'in köküdür. Her cebirsel tam sayı bir [[algebraic-number|cebirsel sayıdır]], ama her cebirsel sayının cebirsel tam sayı olduğu doğru değildir.

$\alpha \in \mathbb{C}$ için $\mathbb{Z}[\alpha]$, $f \in \mathbb{Z}[x]$ olmak üzere $f(\alpha)$ sayılarının kümesi olsun. Bu, $\mathbb{C}$'nin $\alpha$'yı içeren en küçük alt halkasıdır. $\omega^2 = -1 - \omega$ olduğundan $\omega$'nın her kuvveti, $a, b \in \mathbb{Z}$ olmak üzere $a + b\omega$ biçimindedir. Demek ki $\mathbb{Z}[\omega]$ bu sayıların kümesidir, yani düzlemde bir kafestir (@fig:bpq-lattice). İki kafes noktasının çarpımı yine bir kafes noktasıdır. Örneğin
$$ (2 + \omega)(1 - \omega) = 2 - \omega - \omega^2 = 3 . $$

::: figure fig:bpq-lattice {fig=a8-bpq-lattice width=0.8}
$\omega = e^{2\pi i/3}$ olmak üzere $\mathbb{Z}[\omega]$ halkası, $a, b \in \mathbb{Z}$ için $a + b\omega$ noktalarının kafesi olarak. $2 + \omega$ ile $1 - \omega$ noktalarının çarpımı $3$'tür. Bir $\mathbb{Z}$-modülü olarak halkanın tabanı $1, \omega$'dır.
:::

## Modüllerle bir test

$\mathbb{Z}[\omega]$ kafesi, bir $\mathbb{Z}$-modülü olarak $1$ ve $\omega$ sayıları tarafından üretilir. Cebirsel tam sayılar için test, işte bu sonlu üretilmedir. $\frac12$ için bu bozulur, çünkü $2^{-k}$ kuvvetlerinin paydaları büyür.

::: proposition prop:bpq-module-criterion (Modül testi)
$\alpha \in \mathbb{C}$ için aşağıdakiler denktir.

1. $\alpha$ bir cebirsel tam sayıdır.
2. $\mathbb{Z}[\alpha]$ sonlu üreteçli bir $\mathbb{Z}$-modülüdür.
3. $\mathbb{C}$'nin, $1 \in M$ ve $\alpha M \subseteq M$ olan sonlu üreteçli bir $M$ $\mathbb{Z}$-alt modülü vardır.
:::

::: proof
(1), (2)'yi gerektirir. $a_i$'ler tam sayı olmak üzere $\alpha^n = -(a_{n-1}\alpha^{n-1} + \dots + a_0)$ olsun. O zaman $k \ge n$ olan her $\alpha^k$ kuvveti, daha düşük kuvvetlerin tam sayı katsayılı bir bileşimidir. $k$ üzerinde tümevarımla her $\alpha^k$, $1, \alpha, \dots, \alpha^{n-1}$'in $\mathbb{Z}$ üzerinde gerdiği modüldedir; dolayısıyla $\mathbb{Z}[\alpha]$ da oradadır.

(2), (3)'ü gerektirir. $M = \mathbb{Z}[\alpha]$ alın.

(3), (2)'yi gerektirir. $m_1, \dots, m_r$, $M$'yi üretsin ve $\pi: \mathbb{Z}^r \to M$, $(c_i)$'yi $\sum_i c_im_i$'ye göndersin. $1 \in M$ ve $\alpha M \subseteq M$ olduğundan $\alpha$'nın her kuvveti $M$'dedir, dolayısıyla $\mathbb{Z}[\alpha] \subseteq M$ olur. $N = \pi^{-1}(\mathbb{Z}[\alpha])$ ters görüntüsü $\mathbb{Z}^r$'nin bir alt modülüdür. $\mathbb{Z}$ bir esas ideal bölgesi olduğundan $N$, A4, @thm:snf-submodule-free gereğince serbesttir ve rankı sonludur. $N$'nin bir tabanının görüntüleri $\pi(N) = \mathbb{Z}[\alpha]$'yı üretir.

(2), (1)'i gerektirir. $f_i \in \mathbb{Z}[x]$ olmak üzere $f_1(\alpha), \dots, f_s(\alpha)$, $\mathbb{Z}[\alpha]$'yı üretsin ve $K$, her $f_i$'nin derecesinden büyük olsun. O zaman $c_i$ tam sayılarıyla $\alpha^K = \sum_i c_if_i(\alpha)$ olur. Demek ki $\alpha$, $x^K - \sum_i c_if_i$'nin köküdür; bu polinom moniktir ve katsayıları tam sayıdır.
:::

::: lean prop:bpq-module-criterion
:::

## Toplamlar ve çarpımlar

::: theorem thm:bpq-ring (Cebirsel tam sayılar bir halka oluşturur)
$\alpha$ ve $\beta$ cebirsel tam sayılar ise $\alpha + \beta$, $\alpha\beta$ ve $-\alpha$ da cebirsel tam sayılardır. Demek ki cebirsel tam sayılar $\mathbb{C}$'nin bir alt halkasını oluşturur.
:::

::: proof
$\alpha$ ve $\beta$, $\mathbb{Z}[x]$'in dereceleri $n$ ve $m$ olan monik polinomlarının kökleri olsun. $M$, $0 \le i < n$ ve $0 \le j < m$ olmak üzere $nm$ tane $\alpha^i\beta^j$ sayısının $\mathbb{Z}$ üzerinde gerdiği modül olsun. O zaman $1 \in M$ olur. @prop:bpq-module-criterion önermesinin ispatındaki gibi $\alpha^n$, $1, \dots, \alpha^{n-1}$'in tam sayı katsayılı bir bileşimidir, dolayısıyla $\alpha M \subseteq M$ olur. Aynı şekilde $\beta M \subseteq M$ olur. Demek ki $(\alpha + \beta)M \subseteq M$ ve $\alpha\beta M \subseteq M$'dir ve @prop:bpq-module-criterion önermesinin 3. maddesi $\alpha + \beta$'ya ve $\alpha\beta$'ya uygulanır. Son olarak $\alpha$, $f$'nin bir kökü ise $-\alpha$, $(-1)^nf(-x)$'in bir köküdür.
:::

::: lean thm:bpq-ring
:::

İspat bir polinom vermez. $\sqrt 2 + \sqrt 3$ için iki kez kare almak $(x^2 - 5)^2 = 24$ verir, dolayısıyla bu sayı $x^4 - 10x^2 + 1$'in bir köküdür.

## Rasyonel cebirsel tam sayılar

::: proposition prop:bpq-rational (Rasyonel cebirsel tam sayılar)
$\alpha$ bir cebirsel tam sayı olsun.

1. $m(\alpha) = 0$ olan en düşük dereceli monik $m \in \mathbb{Q}[x]$ polinomunun katsayıları tam sayıdır.
2. $\alpha$ rasyonel ise $\alpha \in \mathbb{Z}$ olur.
:::

::: proof
1. $f \in \mathbb{Z}[x]$ monik ve $f(\alpha) = 0$ olsun. O zaman $m$, $\mathbb{Q}[x]$'te $f$'yi böler; $h$ monik olmak üzere $f = mh$ diyelim. $cm$ ve $dh$, $\mathbb{Z}[x]$'te ve ilkel, yani katsayılarının ortak asal çarpanı yok olacak biçimde pozitif $c$ ve $d$ rasyonel sayılarını seçin. Gauss lemması (A4, @thm:pring-gauss-lemma) gereğince $cd\,f = (cm)(dh)$ ilkeldir. $cd = u/v$'yi en sade biçimde yazın. O zaman $v$, $uf$'nin her katsayısını böler ve $f$ monik olduğundan $u$'yu da böler. Demek ki $v = 1$'dir; $uf$ ilkel olduğundan da $u = 1$'dir. Şimdi $cd = 1$'dir ve $c$ ile $d$, $cm$ ile $dh$'nin baş katsayılarıdır, yani pozitif tam sayılardır. Demek ki $c = 1$ ve $m = cm \in \mathbb{Z}[x]$ olur.
2. Rasyonel $\alpha$ için $m = x - \alpha$'dır. 1. madde gereğince $\alpha \in \mathbb{Z}$ olur.
:::

::: lean prop:bpq-rational
:::

Demek ki tam sayı katsayılı monik bir polinomun kökü olan bir rasyonel sayı bir tam sayıdır ve $\frac12$ bir cebirsel tam sayı değildir.

## Karakter değerleri

::: proposition prop:bpq-character-values (Karakter değerleri cebirsel tam sayılardır)
$\chi$, $G$'nin bir karakteri olsun. Her $\chi(g)$ değeri bir cebirsel tam sayıdır. $\chi(g)$ rasyonel ise bir tam sayıdır.
:::

::: proof
@prop:chor-basic önermesinin 2. maddesi gereğince $\chi(g)$ birim köklerinin bir toplamıdır. Her birim kökü bir cebirsel tam sayıdır, @thm:bpq-ring gereğince toplam da öyledir. İkinci iddia, @prop:bpq-rational önermesinin 2. maddesidir.
:::

::: lean prop:bpq-character-values
:::

$A_5$'in derecesi $3$ olan bir karakterinin $\varphi$ değeri (@thm:ctab-a5), rasyonel olmayan bir cebirsel tam sayıdır. Derecesi $2$ olan bir karakter, mertebesi $5$ olan bir elemanda, iki beşinci birim kökü için $\varepsilon_1 + \varepsilon_2$ değerini alır. @fig:bpq-sums olanaklı $15$ değeri gösterir. Mutlak değerleri $2$, $\varphi$ ve $\varphi - 1$'dir.

::: figure fig:bpq-sums {fig=a8-bpq-sums width=0.7}
$0 \le a \le b \le 4$ ve $\zeta = e^{2\pi i/5}$ olmak üzere $15$ tane $\zeta^a + \zeta^b$ toplamı ve birim çember. Beş $2\zeta^a$ sayısı, yarıçapı $2$ olan çemberin üzerindedir. Beş $\zeta^a + \zeta^{a+1}$ toplamı, yarıçapı $\varphi \approx 1.618$ olan çemberin, beş $\zeta^a + \zeta^{a+2}$ toplamı ise yarıçapı $\varphi - 1 \approx 0.618$ olan çemberin üzerindedir. $15$'inin hepsi cebirsel tam sayıdır.
:::

::: check chk:bpq-integers
1. $\mathbb{Z}[x]$'te, bir kökü $\sqrt 2 + i$ olan monik bir polinom bulun.
2. $\frac{3 + \sqrt 5}{2}$ bir cebirsel tam sayı mıdır? $\frac{1 + \sqrt 3}{2}$ bir cebirsel tam sayı mıdır?
3. Bir $\chi(g)$ karakter değeri $2\chi(g) = 3$ eşitliğini sağlıyor. Bu neden olanaksızdır?
:::
