---
title: Alıştırmalar
source: content/A5-galois-theory/01-field-extensions/exercises.md
source_hash: "3b26cbe4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:fext-sqrt5-i {level=1}
$[\mathbb{Q}(\sqrt 5, i) : \mathbb{Q}]$ değerini ve $\mathbb{Q}(\sqrt 5, i)$ cisminin $\mathbb{Q}$ üzerindeki bir tabanını bulun. Derecesi 2 olan üç ara cisim yazın.
:::

::: exercise exr:fext-minpoly-1-sqrt3 {level=1}
$1 + \sqrt 3$ ve $(1 + \sqrt 3)/2$ elemanlarının $\mathbb{Q}$ üzerindeki minimal polinomlarını bulun. $1 + \sqrt 3$ elemanının $\mathbb{Q}(\sqrt 3)$ üzerindeki minimal polinomu nedir?
:::

::: exercise exr:fext-inverse-2-sqrt3 {level=1}
$1/(2 + \sqrt 3)$ ve $1/(1 - 2\sqrt 3)$ sayılarını, $a$ ve $b$ rasyonel olmak üzere $a + b\sqrt 3$ biçiminde yazın. İki cevabı da @ex:fext-norms içindeki normla kontrol edin.
:::

::: exercise exr:fext-sqrt6-sqrt3 {level=1}
$\sqrt 2 \notin \mathbb{Q}(\sqrt 6)$ ve $\sqrt 2 \notin \mathbb{Q}(\sqrt 3)$ olduğunu gösterin. Buradan, @fig:fext-sqrt2-sqrt3-lattice içindeki $\mathbb{Q}(\sqrt 2)$, $\mathbb{Q}(\sqrt 3)$ ve $\mathbb{Q}(\sqrt 6)$ cisimlerinin birbirinden farklı olduğunu çıkarın.
:::

::: exercise exr:fext-pi-ring {level=1}
Lindemann'ın ispatladığı gibi $\pi$, $\mathbb{Q}$ üzerinde aşkın olsun. $1/\pi$ sayısının, $f \in \mathbb{Q}[x]$ olmak üzere $f(\pi)$ biçiminde olmadığını gösterin. Buradan $\mathbb{Q}[\pi] \neq \mathbb{Q}(\pi)$ olduğunu çıkarın.
:::

::: exercise exr:fext-sqrt23-minpoly {level=2}
$x^4 - 10x^2 + 1$ polinomunun $\sqrt 2 + \sqrt 3$ elemanının $\mathbb{Q}$ üzerindeki minimal polinomu olduğunu iki yolla gösterin.

1. @prop:fext-sqrt2-sqrt3 ile @thm:fext-degree-minpoly sonuçlarını kullanın.
2. Polinomun rasyonel kökü olmadığını ve rasyonel katsayılı, ikinci dereceden iki polinomun çarpımı olmadığını doğrudan gösterin. (İpucu: Gauss lemması gereğince ikinci derece polinomlar $\mathbb{Z}[x]$ içinden alınabilir.)

Sonra polinomun $\mathbb{Q}(\sqrt 2)$ üzerinde çarpanlarına ayrıldığını gösterin ve çarpanları yazın.
:::

::: exercise exr:fext-sqrt2-sqrt3-not-iso {level=2}
$\mathbb{Q}(\sqrt 2) \to \mathbb{Q}(\sqrt 3)$ yönünde bir halka homomorfizması olmadığını gösterin. (İpucu: $\sqrt 2$ nereye gidebilir?) Demek ki iki cisim, ikisinin de $\mathbb{Q}$ üzerindeki derecesi 2 olduğu hâlde izomorf değildir.
:::

::: exercise exr:fext-cbrt2-sqrt2 {level=2}
$[\mathbb{Q}(\sqrt[3]{2}, \sqrt 2) : \mathbb{Q}] = 6$ olduğunu ve $\mathbb{Q}(\sqrt[3]{2}, \sqrt 2) = \mathbb{Q}(\sqrt[6]{2})$ olduğunu gösterin. $\sqrt[6]{2}$ elemanının minimal polinomu nedir?
:::

::: exercise exr:fext-norm-cubic {level=2}
$\theta = \sqrt[3]{2}$ olsun. $\beta = a + b\theta + c\theta^2$ ile çarpmanın $1, \theta, \theta^2$ tabanındaki matrisini yazın ve şunu gösterin:
$$ N(\beta) = a^3 + 2b^3 + 4c^3 - 6abc , \qquad \operatorname{Tr}(\beta) = 3a . $$
Formülü kullanarak $N(1 + \theta) = 3$ ve $N(1 + \theta + \theta^2) = 1$ olduğunu kontrol edin. İkinci değeri @eq:fext-cbrt-inverse ve @prop:fext-norm-multiplicative sonuçlarıyla açıklayın.
:::

::: exercise exr:fext-norm-conjugates {level=2}
1. $x^4 - 10x^2 + 1 = \prod (x - (\pm\sqrt 2 \pm \sqrt 3))$ olduğunu gösterin. Çarpım, dört işaret seçimi üzerinden alınır.
2. $K \subseteq \mathbb{C}$ olmak üzere $L = K(\alpha)$ genişlemesinin $K$ üzerindeki derecesi $n$ olsun ve $\alpha_1, \dots, \alpha_n$, $m_\alpha$ polinomunun katlılıklarıyla sayılmış karmaşık kökleri olsun. $N(\alpha) = \alpha_1 \cdots \alpha_n$ ve $\operatorname{Tr}(\alpha) = \alpha_1 + \dots + \alpha_n$ olduğunu gösterin.
3. Buradan, $1 + \sqrt 2 + \sqrt 3$ elemanının $\mathbb{Q}(\sqrt 2, \sqrt 3)$ cisminden $\mathbb{Q}$'ya normunun $1 \pm \sqrt 2 \pm \sqrt 3$ biçimindeki dört sayının çarpımı olduğunu ve bu çarpımın $-8$ olduğunu çıkarın.
:::

::: exercise exr:fext-sqrt2-cbrt3-minpoly {level=2 compute=true}
$\gamma = \sqrt 2 + \sqrt[3]{3}$ olsun. $\gamma^0, \dots, \gamma^6$ kuvvetlerini, $\mathbb{Q}(\sqrt 2, \sqrt[3]{3})$ cisminin $\sqrt 2^{\,i}\sqrt[3]{3}^{\,j}$ ($0 \le i \le 1$, $0 \le j \le 2$) tabanında elle ya da `examples/A5/numfield` paketiyle yazın. Doğrusal bağımlılığı çözün ve şunu kontrol edin:
$$ m_\gamma = x^6 - 6x^4 - 6x^3 + 12x^2 - 36x + 1 . $$
Sonra $N(\gamma)$ ve $\operatorname{Tr}(\gamma)$ değerlerini $m_\gamma$ üzerinden hesaplayın ve `Norm` ile `Trace` ile kontrol edin.
:::

::: exercise exr:fext-lean-tower {level=2 lean=true}
Mathlib'de bir $L/K$ cisim genişlemesi, `Algebra K L` örneği olan bir cisim ikilisidir ve $[L : K]$ derecesi `Module.finrank K L` ile yazılır. $F \subseteq K \subseteq L$ kulesi, `IsScalarTower F K L` ile birlikte bu tür üç örnektir ve kule yasası `Module.finrank_mul_finrank` teoremidir. İspatı tamamlayın.

```lean
example (F K L : Type*) [Field F] [Field K] [Field L] [Algebra F K] [Algebra K L] [Algebra F L]
    [IsScalarTower F K L] (h1 : Module.finrank F K = 2) (h2 : Module.finrank K L = 3) :
    Module.finrank F L = 6 := by
  sorry
```

Bu ifade, bölümdeki hangi örneği kapsar?
:::

::: lean exr:fext-lean-tower
:::

::: exercise exr:fext-simple-structure-direct {level=3}
@thm:fext-simple-structure içindeki maddelerin bir kısmını bölüm halkaları kullanmadan ispatlayın. $\alpha$, $K$ üzerinde cebirsel olsun, minimal polinomu $m$ olsun ve derecesi $n$ olsun. $K[\alpha]$, $f \in K[x]$ olmak üzere $f(\alpha)$ elemanlarının kümesi olsun.

1. $m$ ile bölmeyi kullanarak $1, \alpha, \dots, \alpha^{n-1}$ elemanlarının $K[\alpha]$ kümesini gerdiğini, $m$ polinomunun minimalliğini kullanarak da bağımsız olduklarını gösterin.
2. Genişletilmiş Öklid algoritmasını kullanarak $K[\alpha]$ içindeki her sıfırdan farklı elemanın $K[\alpha]$ içinde bir tersi olduğunu gösterin.
3. Buradan $K[\alpha] = K(\alpha)$ ve $[K(\alpha) : K] = n$ olduğunu çıkarın.
:::

::: exercise exr:fext-sum-module {level=3}
Bu alıştırma, cebirsel elemanların toplamının cebirsel olduğunun, Dedekind'in verdiği gibi ikinci bir ispatını verir. $\alpha$ ve $\beta$, $K$ üzerinde sırasıyla $d$ ve $e$ dereceli cebirsel elemanlar olsun. $V$, $0 \le i < d$ ve $0 \le j < e$ için $\alpha^i\beta^j$ biçimindeki $de$ çarpımın $K$ üzerinde gerdiği alt uzay olsun.

1. $\alpha V \subseteq V$ ve $\beta V \subseteq V$ olduğunu gösterin.
2. Buradan, $\gamma = \alpha + \beta$ ile çarpmanın $V$ üzerinde bir doğrusal dönüşüm olduğunu ve karakteristik polinomu $\chi$'nin derecesinin en çok $de$ olduğunu çıkarın.
3. Cayley-Hamilton teoremini ve $1 \in V$ olduğunu kullanarak $\chi(\gamma) = 0$ olduğunu gösterin.
4. Akıl yürütmeyi $\alpha = \sqrt 2$ ve $\beta = \sqrt 3$ için uygulayın ve $\chi$ polinomunu @exr:fext-sqrt23-minpoly ile karşılaştırın.
:::

::: exercise exr:fext-prime-degree {level=3}
$L/K$, derecesi bir $p$ asalı olan bir genişleme olsun.

1. Ara cisimlerin yalnızca $K$ ve $L$ olduğunu gösterin.
2. Her $\alpha \in L \setminus K$ için $L = K(\alpha)$ olduğunu gösterin.
3. $x^3 - 2$ polinomunun, $\mathbb{Q}$ üzerinde derecesi 2 olan hiçbir $E \subseteq \mathbb{C}$ cisminde kökü olmadığını gösterin.
:::

::: exercise exr:fext-norm-tower {level=3}
$K \subseteq E \subseteq L$ sonlu genişlemeler olsun, $r = [L : E]$ olsun ve $\beta \in E$ olsun.

1. $E$ cisminin $K$ üzerinde bir $e_1, \dots, e_s$ tabanını ve $L$ cisminin $E$ üzerinde bir $\ell_1, \dots, \ell_r$ tabanını alın. $e_i\ell_j$ çarpımlarından oluşan tabanda, $\beta$ ile çarpmanın $L$ üzerindeki matrisinin blok köşegen olduğunu ve $\beta$'nın $E$ üzerindeki matrisinin $r$ kopyasından oluştuğunu gösterin.
2. Buradan $N_{L/K}(\beta) = N_{E/K}(\beta)^r$ ve $\operatorname{Tr}_{L/K}(\beta) = r\operatorname{Tr}_{E/K}(\beta)$ olduğunu çıkarın.
3. @pit:fext-norm-depends içindeki üç değeri kontrol edin.
:::

::: exercise exr:fext-quadratic {level=3}
$K$, $1 + 1 \neq 0$ olan bir cisim olsun ve $L/K$, derecesi 2 olan bir genişleme olsun.

1. Bir $\alpha$ için $L = K(\alpha)$ ve $\alpha^2 = d \in K$ olduğunu gösterin. Burada $d$, $K$ içinde bir kare değildir. (İpucu: $\beta \notin K$ olan bir $\beta$ için $m_\beta$ polinomunda tam kareye tamamlayın.)
2. Kare olmayan $d$ ve $d'$ için $K(\sqrt d) = K(\sqrt{d'})$ eşitliğinin, ancak ve ancak $d/d'$ sayısı $K$ içinde bir kare ise geçerli olduğunu gösterin.
3. $\mathbb{F}_2$ üzerinde, $\alpha^2 + \alpha + 1 = 0$ olmak üzere $\mathbb{F}_4 = \mathbb{F}_2(\alpha)$ cisminin $\mathbb{F}_2(\sqrt d)$ biçiminde olmadığını gösterin.
:::

::: exercise exr:fext-kronecker {level=4 source=kronecker1887}
Kronecker, indirgenemez bir $m$ polinomunun köküyle, bu kök $K[x]/(m)$ içinde $x$'in sınıfıymış gibi hesap yaptı ve kökün hangi karmaşık sayı olduğunu hiç seçmedi. $L_0 = \mathbb{Q}[x]/(x^3 - 2)$ olsun ve $t$, $x$'in sınıfı olsun.

1. $t \mapsto \sqrt[3]{2}$, $t \mapsto \omega\sqrt[3]{2}$ ve $t \mapsto \omega^2\sqrt[3]{2}$ atamalarının $L_0 \to \mathbb{C}$ yönünde üç birebir homomorfizma tanımladığını ve başka böyle bir homomorfizma olmadığını gösterin.
2. Buradan, $\mathbb{Q}(\omega^k\sqrt[3]{2})$ biçimindeki üç cismin, yalnızca biri $\mathbb{R}$ içinde olduğu hâlde, izomorf olduğunu çıkarın.
3. $x^2 + x + 1$ polinomunun $L_0$ içinde kökü olmadığını yalnızca dereceleri kullanarak gösterin. Kronecker'in, $x^3 - 2$ polinomunun bütün köklerini içeren bir cisme ulaşma yolu, $x^2 + x + 1$ polinomunun bir kökünü $L_0$ cismine aynı biçimde eklemektir. Sonucun $\mathbb{Q}$ üzerinde derecesinin 6 olduğunu gösterin.
:::

::: exercise exr:fext-steinitz {level=4 source=steinitz1910}
Steinitz, sonlu bir genişlemenin ancak ve ancak yalnızca sonlu sayıda ara cismi varsa basit olduğunu ispatladı. Bu alıştırma, sonsuz bir $K$ cismi için bir yönü ispatlar.

1. $L = K(\alpha, \beta)$ cisminin yalnızca sonlu sayıda ara cismi olsun. $c \in K$ için $K(\alpha + c\beta)$ cisimlerini ele alın. aynı cismi veren, $c \neq c'$ olan iki farklı değer bulunduğunu gösterin ve buradan $\beta$ ile $\alpha$ elemanlarının bu cisimde olduğunu çıkarın. Böylece $L = K(\alpha + c\beta)$ olur.
2. Buradan, tümevarımla, $L/K$ yalnızca sonlu sayıda ara cismi olan sonlu bir genişleme olduğunda $L = K(\theta)$ olduğunu çıkarın.
3. $\mathbb{Q}(\sqrt[3]{2}, \omega) = \mathbb{Q}(\sqrt[3]{2} + c\,\omega)$ eşitliğini sağlayan bir $c \in \mathbb{Q}$ bulun ve `MinPoly` ile kontrol edin.
:::
