---
title: Baskın tekil denklem
source: content/N24-integral-equations/08-riemann-hilbert/05-rhpr-dominant.md
source_hash: "abe05f6d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 7, $\Gamma$ üzerinde $a\varphi + bS\varphi + K\varphi = f$ denklemini inceler (@eq:siec-equation); burada $S$ tekil Cauchy operatörüdür ve $K$'nin tekilliği daha zayıftır. $K$'siz kısım *baskın denklemdir*:
$$ a(t) \, \varphi(t) + b(t) \, (S\varphi)(t) = f(t) \qquad (t \in \Gamma) . $$ {#eq:rhpr-dominant}
$a$ ve $b$ sabitse onu $S^2 = I$ çözer. Değişken katsayılar $S$ ile değişmeli değildir. Ama denklem bir Riemann-Hilbert problemidir ve bu, bütün çözümleri verir.

## Denklemden sıçrama problemine

$0 < \alpha < 1$ ve $a, b, f \in C^\alpha(\Gamma)$ olsun ve şu geçerli olsun:
$$ a(t)^2 \ne b(t)^2 \quad \text{her nokta için: } t \in \Gamma . $$ {#eq:rhpr-elliptic}
$\varphi \in C^\alpha(\Gamma)$ arıyoruz. $\Phi = C\varphi$ Cauchy integrali $\varphi = \Phi^+ - \Phi^-$ ve $S\varphi = \Phi^+ + \Phi^-$'yi sağlar. Demek ki @eq:rhpr-dominant, $(a + b) \, \Phi^+ - (a - b) \, \Phi^- = f$ der, yani
$$ \Phi^+ = G \, \Phi^- + \frac{f}{a + b} , \qquad G = \frac{a - b}{a + b} , \qquad \Phi(\infty) = 0 . $$ {#eq:rhpr-from-equation}
@eq:rhpr-elliptic gereğince $G$ fonksiyonu tanımlıdır, sıfırı yoktur ve $G \in C^\alpha(\Gamma)$'dır.

Tersine, $\Phi$, @eq:rhpr-from-equation probleminin $\Phi(\infty) = 0$ olan bir çözümü olsun. @thm:rhpr-nonhomogeneous içindeki madde 1 gereğince $\Phi^+$ ve $\Phi^-$, $C^\alpha(\Gamma)$'dadır, dolayısıyla $\varphi = \Phi^+ - \Phi^-$ de öyledir. $\Phi$ ve $C\varphi$ fonksiyonlarının sıçraması aynıdır, $\varphi$'dir ve $\infty$'da limitleri 0'dır. @thm:plem-boundary-values içindeki madde 4'ün tekliği gereğince $\Phi = C\varphi$'dir. Bu yüzden $\Phi^+ + \Phi^- = S\varphi$'dir ve $\varphi$, @eq:rhpr-dominant denklemini çözer. Demek ki $\varphi \mapsto C\varphi$, denklemin $\varphi \in C^\alpha(\Gamma)$ çözümlerinden sıçrama probleminin $\Phi(\infty) = 0$ olan $\Phi$ çözümlerinin üzerine birebir bir dönüşümdür (@fig:rhpr-dominant).

::: figure fig:rhpr-dominant {fig=n24-rhpr-dominant width=0.95}
Tekil denklemden sıçrama problemine giden yol ve dönüşü. Cauchy integrali $\varphi$'den $\Phi$'ye götürür. $X$ kanonik çözümü sıçrama problemini çözer. Limitlerin farkı $\varphi$'ye geri götürür.
:::

## Kapalı biçimde çözüm

$\kappa = \operatorname{wind} \frac{a - b}{a + b}$ olsun ve $X$, $0 \in D$ iken, $G = \frac{a - b}{a + b}$ için kanonik çözüm olsun. $\Gamma$ üzerinde bir fonksiyonu şöyle tanımlarız:
$$ Z(t) = \big( a(t) + b(t) \big) X^+(t) = \big( a(t) - b(t) \big) X^-(t) . $$ {#eq:rhpr-z}
$X^+ = GX^-$ olduğundan iki formül aynı fonksiyonu verir. $Z$ fonksiyonu $C^\alpha(\Gamma)$'dadır ve sıfırı yoktur.

::: theorem thm:rhpr-dominant (Baskın denklem) {lean="none: rests on the operator S, which is not in Mathlib"}
$0 < \alpha < 1$ olsun, $a, b \in C^\alpha(\Gamma)$, @eq:rhpr-elliptic koşulunu sağlasın ve $\kappa = \operatorname{wind} \frac{a - b}{a + b}$ olsun. $A = aI + bS$'yi $C^\alpha(\Gamma)$ Banach uzayı üzerinde bir operatör olarak ele alın.

1. $\kappa \ge 0$ ise her $f \in C^\alpha(\Gamma)$ için $A\varphi = f$'nin bir çözümü vardır ve $\dim \ker A = \kappa$'dır.
2. $\kappa < 0$ ise $\ker A = \{0\}$'dır ve $A\varphi = f$'nin ancak ve ancak aşağıdaki koşullar sağlanıyorsa bir çözümü vardır:
$$ \int_\Gamma \frac{f(\tau)}{Z(\tau)} \, \tau^m \, d\tau = 0 \qquad (m = 0, 1, \ldots, -\kappa - 1) . $$ {#eq:rhpr-dominant-conditions}
Bu $-\kappa$ koşul bağımsızdır.
3. $A$, $C^\alpha(\Gamma)$ üzerinde bir Fredholm operatörüdür ve operatörün indeksi $\operatorname{ind} A = \kappa$'dır.
4. Çözümler varsa şu fonksiyonlardır:
$$ \varphi = \frac{1}{a^2 - b^2} \left( a f - b Z \, S \Big( \frac fZ \Big) + b Z Q \right) , $$ {#eq:rhpr-closed}
burada $Q$, $\kappa \ge 1$ ise $\deg Q \le \kappa - 1$ olan bir polinomdur, $\kappa \le 0$ ise $Q = 0$'dır.
:::

::: proof
$\varphi$ çözümleri, @eq:rhpr-from-equation probleminin $\Phi(\infty) = 0$ olan $\Phi$ çözümlerine karşılık gelir. Oradaki sağ taraf $g = \frac{f}{a + b}$'dir, dolayısıyla $\frac{g}{X^+} = \frac fZ$'dir. Şimdi @thm:rhpr-nonhomogeneous içindeki madde 4, madde 1 ve 2'deki sabitlerin ve koşulların sayılarını verir. O teoremin 5. maddesi gereğince koşullar bağımsızdır, çünkü herhangi bir $g \in C^\alpha(\Gamma)$ ile $f = (a + b)g$ alabiliriz.

*Madde 3.* @thm:plem-privalov gereğince $S$, $C^\alpha(\Gamma)$ üzerinde sınırlıdır ve $a$ ve $b$ ile çarpma da sınırlıdır. $A$'nın çekirdeğinin (sıfır uzayının) boyutu $\max(\kappa, 0)$'dır. $\kappa \ge 0$ için görüntü bütün uzaydır. $\kappa < 0$ için görüntü, bağımsız $-\kappa$ doğrusal fonksiyonelin ortak sıfır uzayıdır, dolayısıyla koboyutu $-\kappa$'dır. İki durumda da $\dim \ker A - \dim \operatorname{coker} A = \kappa$'dır.

*Madde 4.* @thm:rhpr-nonhomogeneous gereğince, $\Psi = C \big( \frac fZ \big)$ ve $\deg P \le \kappa - 1$ ile, $\Phi = X(\Psi + P)$'dir; $\kappa \le 0$ için bu $P = 0$ demektir. Burada $\Psi^\pm = \pm \frac{f}{2Z} + \frac12 S \big( \frac fZ \big)$'dir. Demek ki
$$ \varphi = X^+(\Psi^+ + P) - X^-(\Psi^- + P) = \frac{X^+ + X^-}{2} \cdot \frac fZ + (X^+ - X^-) \left( \frac12 S \Big( \frac fZ \Big) + P \right) . $$
@eq:rhpr-z gereğince $X^+ = \frac{Z}{a + b}$ ve $X^- = \frac{Z}{a - b}$'dir. Buradan $X^+ + X^- = \frac{2aZ}{a^2 - b^2}$ ve $X^+ - X^- = -\frac{2bZ}{a^2 - b^2}$'dir. $Q = -2P$ ile bu, @eq:rhpr-closed formülüdür.
:::

Sabit $a$ ve $b$ için $\kappa = 0$'dır ve $Z$ sabittir. Demek ki, $S^2 = I$'nın doğrudan verdiği gibi, $\varphi = \frac{af - bSf}{a^2 - b^2}$'dir.

::: example ex:rhpr-dominant (İndeksi 1 olan bir denklem)
$\Gamma$ birim çember olsun ve şu denkleme bakalım:
$$ (1 + t) \, \varphi(t) + (1 - t) \, (S\varphi)(t) = f(t) . $$ {#eq:rhpr-example-equation}
Burada $a + b = 2$ ve $a - b = 2t$'dir, dolayısıyla $G(t) = t$ ve $\kappa = 1$'dir. Kanonik çözüm içeride $X = 1$, dışarıda $X = \frac1z$'dir ve $Z = 2$'dir. Demek ki bir $c$ sabitiyle $\Phi = X \, \big( \frac12 Cf + c \big)$'dir. $f = P_+f + P_-f$ ile, $P_+ f$'de $n \ge 0$ olan $t^n$ kuvvetleri, $P_- f$'de ötekiler olmak üzere,
$$ \Phi^+ = \tfrac12 P_+ f + c , \qquad \Phi^- = \tfrac1t \big( {-\tfrac12} P_- f + c \big) , \qquad \varphi = \tfrac12 \Big( P_+ f + \frac{P_- f}{t} \Big) + c \Big( 1 - \frac1t \Big) . $$ {#eq:rhpr-example-solution}
Her $f$ için, bir serbest sabiti olan bir çözüm vardır. $1 - \frac1t$ fonksiyonu homojen denklemi çözer: $S \big( 1 - \frac1t \big) = 1 + \frac1t$ ve $(1 + t)(1 - \frac1t) + (1 - t)(1 + \frac1t) = 0$'dır.

$f(t) = t + \frac1t$ için çözümler $\varphi(t) = \frac12 \big( t + \frac{1}{t^2} \big) + c \big( 1 - \frac1t \big)$'dir. @ex:siec-solvability aynı çözümleri Fourier katsayılarından bulur.
:::

@eq:rhpr-closed kapalı biçimi aynı zamanda bir sayısal yöntemdir. Çember üzerinde, $S$'nin $\frac fZ$'ye uygulanmasıyla çıkan fonksiyon $\frac fZ$'nin Fourier katsayılarından elde edilir, çünkü $S$, $n \ge 0$ olan katsayıları korur ve ötekilerin işaretini değiştirir.

::: algorithm alg:rhpr-dominant (Çember üzerinde baskın denklem)
Girdi: `a`, `b`, `f` fonksiyonları, $Q$ polinomunun `p` katsayıları ve noktaların, 2'nin bir kuvveti olan $n$ sayısı. Çıktı: $\varphi$'nin $n$ noktadaki değerleri ve indeks. Bu, `examples/N24/rhp` paketinin `Dominant` fonksiyonudur.

```go file=examples/N24/rhp/rhp.go region=dominant
G := func(t complex128) complex128 { return (a(t) - b(t)) / (a(t) + b(t)) }
x := NewCanonical(G, n)
z := func(t complex128) complex128 { return (a(t) + b(t)) * x.Inside(t) }
c := Fourier(Sample(func(t complex128) complex128 { return f(t) / z(t) }, n))
phi := Sample(func(t complex128) complex128 {
    var q complex128
    for k := len(p) - 1; k >= 0; k-- {
        q = q*t + p[k]
    }
    s := Plus(c, t) + Minus(c, t) // S(f/Z)
    return (a(t)*f(t) - b(t)*z(t)*s + b(t)*z(t)*q) / (a(t)*a(t) - b(t)*b(t))
}, n)
return phi, x.Kappa
```
:::

Onu $a(t) = e^t + t^2$, $b(t) = e^t - t^2$ ve $f(t) = \frac{1}{3/2 + \operatorname{Re} t}$ ile test ediyoruz. Burada $G(t) = t^2 e^{-t}$'dir, dolayısıyla $\kappa = 2$'dir ve iki serbest sabit vardır. $Q = 0$ için ve $Q(t) = 1 - 2t$ için, $n = 128$ ile bulunan $\varphi$ değerlerini denkleme koyarız. @alg:plem-singular içindeki kuadratür kuralı, Fourier katsayıları olmadan, $S\varphi$'yi bu değerlerden hesaplar. İki durumda da denklemin en büyük hatası $10^{-13}$'ten küçüktür.

## İndeks adını taşıyan üç sayı

Bu kitapta üç tam sayıya indeks (eğriler için indis) denir ve bunlar burada buluşur.

- Bir *eğrinin* bir nokta çevresindeki *indisi*, N5'in $n(\Gamma, z)$ sayısıdır (@def:cint-index). Periyodu $2\pi$ olan bir eğri için 0 çevresinde bu, dolanım sayısıdır.
- @def:rhpr-index tanımındaki $\kappa = \operatorname{wind} G$ *katsayının indeksi*. Pürüzsüz bir $G$ için bu, kapalı $G \circ \gamma$ eğrisinin 0 çevresindeki indisidir.
- [[fredholm-index|Fredholm operatörünün indeksi]]: $\operatorname{ind} A = \dim \ker A - \dim \operatorname{coker} A$ (@def:fred-index).

@thm:rhpr-dominant, $A = aI + bS$ için ikinci ve üçüncü sayının eşit olduğunu söyler. İlk ikisi bir eğriyle tanımlanır, üçüncüsü çözümleri sayar. Demek ki bir denklemin çözümlerini, $G(\Gamma)$'nın bir resmine bakarak sayabiliriz.

İşaret, $G$'nin yerine bağlıdır. Sol tarafta operatör $aI + bS = (a + b)P_+ + (a - b)P_-$'dir ve $G = \frac{a - b}{a + b}$ ile
$$ aI + bS = (a + b) \, (P_+ + G P_-) . $$ {#eq:rhpr-factor-operator}
Demek ki $G$, $P_-$'ye aittir ve operatörün indeksi $+\operatorname{wind} G$'dir. $cP_+ + P_- = c \, (P_+ + \frac1c P_-)$ içindeki gibi katsayı $P_+$'nın yanındaysa operatörün indeksi $-\operatorname{wind} c$'dir. Bölüm 11'de $c$ katsayısı bu yerdedir ve oradaki indeksin eksi işareti vardır.

Teorem, Hölder sürekli çözümleri sayar. @thm:siec-solvability çözümleri $L^2(\Gamma)$'da arar ve $K$ operatörünü ekler. $K = 0$ ve Hölder sürekli veriler için iki uzay aynı çözümleri verir, çünkü o zaman $L^2(\Gamma)$'daki her çözüm Hölder süreklidir (@prop:siec-regularity). $K$ operatörü çekirdeğin boyutunu ve koşulların sayısını değiştirebilir, ama farklarını değiştiremez (@thm:siec-fredholm).

::: check chk:rhpr-dominant
1. Birim çember üzerinde $a(t) = t^2 + 1$ ve $b(t) = t^2 - 1$ için $\kappa$'yı bulun. $f$ kaç koşul sağlamalıdır?
2. Merkezi 0 ve yarıçapı $\frac12$ olan çember üzerinde $t\varphi + S\varphi = f$'yi ele alın. Her $f$ için bir çözüm var mıdır ve tek midir?
3. $\Gamma$'nın bir noktasında $a = b$ olmasına neden izin yoktur?
:::
