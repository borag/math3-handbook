---
title: "Tam kapanış"
source: content/A7-commutative-algebra/05-integral-extensions/03-intx-closure.md
source_hash: "6efede4c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@prop:intx-tower gereğince $B$'nin tam elemanları bir halka oluşturur. Bu halka bölümün ana nesnesidir.

::: definition def:intx-closure (Tam kapanış)
$A \subseteq B$ olsun. $B$'nin $A$ üzerinde tam olan elemanlarının alt halkasına $A$'nın $B$ içindeki **tam kapanış**ı (integral closure) denir. $A$ halkası, $B$ içindeki tam kapanışı $A$'nın kendisi olduğunda $B$ içinde tam kapalıdır. Kesirler cismi $K$ olan bir $A$ tamlık bölgesi için $A$'nın tam kapanışı, $K$ içindeki $\overline{A}$ tam kapanışı demektir.
:::

::: lean def:intx-closure
:::

::: definition def:intx-normal (Tam kapalı bölge)
Bir $A$ tamlık bölgesine, kesirler cismi içinde tam kapalı olduğunda, yani $\overline{A} = A$ olduğunda **tam kapalı bölge** (integrally closed domain) denir. Başka bir adı normal bölgedir.
:::

::: lean def:intx-normal
:::

$A$'nın $B$ içindeki $C$ tam kapanışı $B$ içinde tam kapalıdır. Gerçekten $B$'nin $C$ üzerinde tam olan bir elemanı, @prop:intx-tower önermesinin 4. maddesi gereğince $A$ üzerinde tamdır, dolayısıyla $C$'nin içindedir. Bir $K$ sayı cismi için $\mathbb{Z}$'nin $K$ içindeki tam kapanışı, Dedekind'in seçtiği, $K$'nin tam sayılarının halkasıdır (@sec:intx-opening) ve $\mathcal{O}_K$ ile yazılır.

## Tek türlü çarpanlama bölgeleri

::: proposition prop:intx-ufd-normal (Bir tek türlü çarpanlama bölgesi tam kapalıdır)
Her tek türlü çarpanlama bölgesi tam kapalı bir bölgedir.
:::

::: proof
$A$, kesirler cismi $K$ olan bir tek türlü çarpanlama bölgesi olsun. $x \in K$, bir @eq:intx-integral-equation denklemiyle $A$ üzerinde tam olsun. $a, b \in A$, $b \neq 0$ ve ikisini de bölen hiçbir asal eleman bulunmamak üzere $x = a/b$ yazın. Denklemi $b^n$ ile çarpmak şunu verir:
$$ a^n = -b\,(a_1 a^{n-1} + a_2 a^{n-2} b + \dots + a_n b^{n-1}) . $$
$b$ tersinir değilse bir $p$ asal elemanı $b$'yi, dolayısıyla $a^n$'yi, dolayısıyla $a$'yı böler. Bu, $a$ ve $b$'nin seçimiyle çelişir. Demek ki $b$ tersinirdir ve $x \in A$ olur.
:::

::: lean prop:intx-ufd-normal
:::

Demek ki $\mathbb{Z}$, $k[x_1, \dots, x_n]$ ve $\mathbb{Z}[i]$ tam kapalıdır. Özel olarak $\mathbb{Z}$ üzerinde tam olan bir rasyonel sayı bir tam sayıdır ve $\tfrac12$ tam değildir. $k[x^2, x^3]$ halkası tam kapalı değildir, çünkü $x = x^3/x^2$ kesirler cisminin içindedir ve $T^2 - x^2$'nin bir köküdür (@exr:intx-cusp).

Tam kapalı bir bölge üzerinde, tam bir elemanın minimal polinomunun katsayıları bölgenin içindedir. Bu, bütün açık hesapların aracıdır.

::: lemma lem:intx-minpoly (Tam elemanların minimal polinomları)
$A$, kesirler cismi $K$ olan tam kapalı bir bölge, $L$, $K$'yi içeren bir cisim ve $b \in L$, $A$ üzerinde tam olsun. O zaman $b$, $K$ üzerinde cebirseldir ve $K$ üzerindeki $m_b$ minimal polinomu $A[x]$'in içindedir.
:::

::: proof
$f \in A[x]$ monik ve $f(b) = 0$ olsun. Demek ki $b$, $K$ üzerinde cebirseldir ve A5, @def:fext-minimal-polynomial gereğince $m_b$, $K[x]$ içinde $f$'yi böler. $m_b$'nin $L$ üzerindeki bir $M$ parçalanma cisminde $m_b = (x - b_1) \cdots (x - b_r)$ yazın. Her $b_j$, $f$'nin bir köküdür, dolayısıyla $A$ üzerinde tamdır. $m_b$'nin katsayıları, işaret farkıyla, $b_1, \dots, b_r$'nin temel simetrik polinomlarıdır. @prop:intx-tower önermesinin 3. maddesi gereğince $A$ üzerinde tamdırlar. $K$'nin içindedirler, dolayısıyla $A$'nın içindedirler.
:::

::: lean lem:intx-minpoly
:::

## Kuadratik cisimler

$d \neq 0, 1$ karesiz bir tam sayı olsun. $\mathbb{Q}(\sqrt d)$'nin her elemanı, $r$ ve $s$ rasyonel olmak üzere $x = r + s\sqrt d$'dir. Eşleniği $\bar x = r - s\sqrt d$'dir, izi ve normu ise şunlardır:
$$ t = x + \bar x = 2r , \qquad n = x\bar x = r^2 - ds^2 . $$ {#eq:intx-trace-norm}
Demek ki $x$, $X^2 - tX + n$'nin bir köküdür. $s \neq 0$ için bu, onun $\mathbb{Q}$ üzerindeki minimal polinomudur. @prop:intx-quadratic ispatının sonuna kadar $n$ bir derece değil, bu normdur.

::: proposition prop:intx-quadratic (Kuadratik cisimlerin tam sayıları)
$d \neq 0, 1$ karesiz olsun. $\mathbb{Z}$'nin $\mathbb{Q}(\sqrt d)$ içindeki tam kapanışı şudur:
$$ \mathcal{O} = \begin{cases} \mathbb{Z}[\sqrt d] & \text{eğer } d \equiv 2, 3 \pmod 4, \\ \mathbb{Z}\bigl[\tfrac{1 + \sqrt d}{2}\bigr] & \text{eğer } d \equiv 1 \pmod 4. \end{cases} $$ {#eq:intx-quadratic}
:::

::: proof
$d$ karesiz olduğundan $d \equiv 0 \pmod 4$ durumu ortaya çıkmaz. $d \equiv 1 \pmod 4$ için $(1 + \sqrt d)/2$ sayısında $t = 1$ ve $n = (1 - d)/4$'tür, dolayısıyla bu sayı tam sayı katsayılı monik $X^2 - X + (1 - d)/4$ polinomunun bir köküdür. $\sqrt d$ sayısı $X^2 - d$'nin bir köküdür. Demek ki @prop:intx-tower önermesinin 3. maddesi gereğince @eq:intx-quadratic eşitliğinin sağındaki halka tamdır.

Tersine, $x = r + s\sqrt d$, $\mathbb{Z}$ üzerinde tam olsun. $s = 0$ ise $x$, $\mathbb{Z}$ üzerinde tam olan bir rasyonel sayıdır, dolayısıyla @prop:intx-ufd-normal gereğince $x \in \mathbb{Z}$ olur. $s \neq 0$ ise @lem:intx-minpoly $t, n \in \mathbb{Z}$ verir. $w = 2s$ koyun; böylece $4n = t^2 - dw^2$ ve $dw^2 \in \mathbb{Z}$ olur. $w = u/v$'yi $v > 0$ olmak üzere en sade biçimde yazın. O zaman $v^2$, $du^2$'yi böler, dolayısıyla $v^2$, $d$'yi böler ve $d$ karesiz olduğundan $v = 1$ olur. Demek ki $t, w \in \mathbb{Z}$ ve
$$ t^2 \equiv d w^2 \pmod 4 . $$
Kareler $4$ modülünde $0$ ya da $1$'dir. $d \equiv 2, 3 \pmod 4$ ve $w$ tek sayı ise $t^2 \equiv d$ olanaksızdır. Demek ki $w$ çift sayıdır, o zaman $t$ çift sayıdır ve $x = t/2 + (w/2)\sqrt d \in \mathbb{Z}[\sqrt d]$ olur. $d \equiv 1 \pmod 4$ ise $t^2 \equiv w^2$, dolayısıyla $t \equiv w \pmod 2$ olur ve
$$ x = \frac{t + w\sqrt d}{2} = \frac{t - w}{2} + w \cdot \frac{1 + \sqrt d}{2} \in \mathbb{Z}\Bigl[\frac{1 + \sqrt d}{2}\Bigr] . $$
:::

::: lean prop:intx-quadratic
:::

$d = -1$ ve $d = -5$ için tam sayılar halkası $\mathbb{Z}[i]$ ve $\mathbb{Z}[\sqrt{-5}]$'tir. $d = -3$ için @sec:intx-opening kısmındaki gibi $\mathbb{Z}[\omega]$'dır ve $d = 5$ için $\mathbb{Z}[(1 + \sqrt 5)/2]$'dir, dolayısıyla $\mathbb{Z}[\sqrt 5]$ tam kapalı değildir (@fig:intx-quadratic).

::: figure fig:intx-quadratic {fig=a7-intx-quadratic width=0.95}
$\mathbb{Q}(\sqrt{-1})$, $\mathbb{Q}(\sqrt{-3})$, $\mathbb{Q}(\sqrt{-5})$ ve $\mathbb{Q}(\sqrt 2)$'nin tam sayılar halkaları. İlk üçü karmaşık düzlemde çizilmiştir. $\mathbb{Q}(\sqrt 2)$ için $a + b\sqrt 2$ noktası $(a, b)$'de çizilmiştir. $d = -3$ için içi boş noktalar $\mathbb{Z}[\sqrt{-3}]$'ün dışındaki tam sayılardır.
:::

İspat bir teste dönüşür: $x$ ancak ve ancak izi ve normu tam sayılar ise tamdır. $s = 0$ için de test işler, çünkü o zaman $t = 2x$ ve $n = x^2$ olur ve $x^2 \in \mathbb{Z}$ olan rasyonel bir $x$ bir tam sayıdır.

::: algorithm alg:intx-quadratic ($(a + b\sqrt d)/c$, $\mathbb{Z}$ üzerinde tam mıdır?)
Girdi: $c > 0$ ve $d$ bir kare olmamak üzere $a, b, c, d$ tam sayıları. Çıktı: $x = (a + b\sqrt d)/c$'nin $t$ izi ve $n$ normu ve $x$'in $\mathbb{Z}$ üzerinde tam olup olmadığı.

```go file=examples/A7/integral/integral.go region=quadratic
t = Trace(x) // the sum of x and its conjugate
n = Norm(x)  // the product of x and its conjugate
// x is a root of the monic X^2 - tX + n, and x is integral exactly when t and n are integers
return t, n, t.IsInt() && n.IsInt()
```
:::

`examples/A7/integral` içindeki testler $\omega$ için $t = n = 1$, $\sqrt{-3}/2$ için $\tfrac34$ normunu ve $(1 + \sqrt{-5})/2$ için $\tfrac32$ normunu bulur. Ayrıca testi, $d$'nin on beş değeri için, $c \le 6$ ve $\lvert a \rvert, \lvert b \rvert \le 12$ olan her $(a + b\sqrt d)/c$ üzerinde çalıştırır ve yanıtı @eq:intx-quadratic ile karşılaştırırlar.

## Tam kapanış yereldir

::: proposition prop:intx-normal-local (Tam kapanış ve yerelleştirme)
1. $A \subseteq B$, $C$, $A$'nın $B$ içindeki tam kapanışı ve $S \subseteq A$ çarpımsal bir küme olsun. O zaman $S^{-1}C$, $S^{-1}A$'nın $S^{-1}B$ içindeki tam kapanışıdır.
2. Bir $A$ tamlık bölgesi için aşağıdakiler denktir: $A$ tam kapalıdır; her $\mathfrak{p}$ asalı için $A_{\mathfrak{p}}$ tam kapalıdır; her $\mathfrak{m}$ maksimal ideali için $A_{\mathfrak{m}}$ tam kapalıdır.
:::

::: proof
1. Yerelleştirme birebir dönüşümleri birebir bırakır (A6, @prop:injf-localization-exact), dolayısıyla $S^{-1}A \subseteq S^{-1}C \subseteq S^{-1}B$ olur. $c \in C$, @eq:intx-integral-equation eşitliğini sağlasın ve $s \in S$ olsun. $s^n$'ye bölmek
$$ \Bigl(\frac cs\Bigr)^n + \frac{a_1}{s}\Bigl(\frac cs\Bigr)^{n-1} + \dots + \frac{a_n}{s^n} = 0 , $$
verir, dolayısıyla $c/s$, $S^{-1}A$ üzerinde tamdır. Tersine, $b/s \in S^{-1}B$, katsayılarının paydaları $s_1, \dots, s_n$ olan bir denklemle $S^{-1}A$ üzerinde tam olsun. Onu $t = s_1 \cdots s_n$ olmak üzere $(st)^n$ ile çarpın. Bu, $\alpha_i \in A$ olmak üzere $S^{-1}B$ içinde $(tb)^n + \alpha_1 (tb)^{n-1} + \dots + \alpha_n = 0$ verir. Demek ki @eq:lclz-equivalence gereğince bir $u \in S$, sol tarafı $B$ içinde sıfırlar. $u^{n-1}$ ile çarpmak, $utb$'nin $X^n + u\alpha_1 X^{n-1} + \dots + u^n \alpha_n$'nin bir kökü olduğunu gösterir. Demek ki $utb \in C$ ve $b/s = utb/(uts) \in S^{-1}C$ olur.
2. $K$, $A$'nın kesirler cismi ve $C$, $A$'nın $K$ içindeki tam kapanışı olsun. Bir $\mathfrak{p}$ asalı ve $S = A \setminus \mathfrak{p}$ için $S^{-1}K = K$ olur, dolayısıyla 1. madde gereğince $A_{\mathfrak{p}}$'nin tam kapanışı $C_{\mathfrak{p}}$'dir. $C = A$ ise her $\mathfrak{p}$ için $C_{\mathfrak{p}} = A_{\mathfrak{p}}$ olur. İkinci koşul üçüncüyü gerektirir. Her $\mathfrak{m}$ maksimal ideali için $C_{\mathfrak{m}} = A_{\mathfrak{m}}$ ise $C/A$ $A$-modülü için $(C/A)_{\mathfrak{m}} = C_{\mathfrak{m}}/A_{\mathfrak{m}} = 0$ olur, dolayısıyla @prop:lclz-exact-local gereğince $C/A = 0$ olur.
:::

::: lean prop:intx-normal-local
:::

Demek ki Bölüm 2'nin duyurduğu gibi, tamlık bölgeleri arasında tam kapalı olmak yerel bir özelliktir (@def:lclz-local-property). Halka baştan bir tamlık bölgesi olmalıdır: $k \times k$'nin yerel halkaları cisimdir, ama $k \times k$ bir tamlık bölgesi değildir. Bölüm 10 bunu, tam sayılar halkaları hakkındaki soruları yerel halkalara indirgemek için kullanır.

::: check chk:intx-closure
1. $(3 + \sqrt{-7})/2$, $\mathbb{Z}$ üzerinde tam mıdır? Ya $(1 + \sqrt{-7})/4$?
2. $\mathbb{Z}[\sqrt 3]$, $\mathbb{Z}[\sqrt{13}]$ ve $\mathbb{Z}[\sqrt{-6}]$'dan hangileri tam kapalıdır?
3. $\mathbb{Z}_{(2)}[\sqrt{-3}]$'ün tam kapalı olmadığını, $\mathbb{Z}_{(3)}[\sqrt{-3}]$'ün ise tam kapalı olduğunu gösterin. @prop:intx-normal-local önermesinin 1. maddesini kullanın.
:::
