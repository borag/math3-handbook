---
title: "Çift katlı bir noktanın unuttuğu"
source: content/G13-schemes/01-locally-ringed-spaces/01-lrs-opening.md
source_hash: "843a32e1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir parabolü kesen iki doğru

$k$ bir cisim ve $c \in k$ olsun. $y$ yerine $x^2$ yazabildiğimizden $y = x^2$ parabolünün fonksiyonlar halkası $k[x, y]/(y - x^2) \cong k[x]$'tir. $y = c$ doğrusu üzerindeki noktalar iki denklemi de sağlar, dolayısıyla onlar için doğal halka şudur:
$$ k[x, y]/(y - x^2, \ y - c) \cong k[x]/(x^2 - c) . $$ {#eq:lrs-parabola}
$x^2 - c$ ile bölme bir $a + bx$ kalanı bırakır. Demek ki $1$ ve $x$'in sınıfları bir tabandır ve boyut her $k$ ve her $c$ için $2$'dir.

::: example ex:lrs-parabola (Bir parabolle dört kesişim)
1. *$k$'de $1 + 1 \ne 0$ iken $y = 1$ doğrusu.* Burada $x^2 - 1 = (x - 1)(x + 1)$'dir ve iki çarpan farklıdır. Çin kalan teoremi (@thm:rcrt-crt) gereğince $p \mapsto (p(1), p(-1))$, $k \times k$'ye bir izomorfizma verir. İki nokta vardır ve bir fonksiyon bir değerler ikilisidir.
2. *$y = 0$ doğrusu.* Halka $k[x]/(x^2)$'dir. $x$'in sınıfı için $\varepsilon$ yazarız. O zaman $\varepsilon \ne 0$ ve $\varepsilon^2 = 0$'dır. Tek bir nokta vardır.
3. *$k$'de $1 + 1 = 0$ iken $y = 1$ doğrusu.* Şimdi $x^2 - 1 = (x - 1)^2$'dir ve $u = x - 1$ ile halka $k[u]/(u^2)$'dir. Bu doğru parabole teğettir; gerçekten de $2x$ türevi her noktada $0$'dır.
4. *$k = \mathbb{R}$ üzerinde $y = -1$ doğrusu.* Halka $\mathbb{R}[x]/(x^2 + 1) \cong \mathbb{C}$'dir. Bir resim, parabolle kesişmeyen bir doğru gösterir. Ama halka $0$ değildir ve boyutu yine $2$'dir.
:::

G7 yalnızca sıfırların kümesini tutar ve orada $k$ cebirsel kapalıdır. Birinci durumda iki nokta, ikinci ve üçüncü durumda tek bir nokta görür ve dördüncüyü bilmez. Halka her durumda $2$ sayısını tutar.

## Her yerde değeri sıfır olan bir fonksiyon

Bir $p$ polinomu parabol üzerinde bir fonksiyondur. Çift katlı noktaya kısıtlaması, $k[\varepsilon] = k[x]/(x^2)$'deki sınıfıdır ve $p$'nin $x$'in kuvvetlerine göre açılımı gereğince bu sınıf şudur:
$$ p(\varepsilon) = p(0) + p'(0) \, \varepsilon . $$ {#eq:lrs-derivative}
Demek ki çift katlı nokta, orijindeki değeri ve teğet doğru boyunca türevi hatırlar. $\{0\}$ kümesi yalnızca değeri hatırlar.

Bir fonksiyonun çift katlı nokta üzerindeki değerleri nelerdir? Bir noktada $k$'deki bir değer, fonksiyonun, $k$-cebirlerinin $k$'ye giden bir homomorfizması altındaki görüntüsüdür. $k[x]/(x^2 - 1)$ için bunlardan iki tane vardır: $x \mapsto 1$ ve $x \mapsto -1$. $k[\varepsilon]$ için yalnızca $a + b\varepsilon \mapsto a$ vardır, çünkü $\varepsilon$'un görüntüsünün karesi $0$'dır. Demek ki $\varepsilon$ fonksiyonunun biricik noktadaki değeri $0$'dır ve $\varepsilon \ne 0$'dır.

::: pitfall pit:lrs-values (Değerler bir fonksiyonu belirlemez)
G7'de bir regüler fonksiyon, bütün değerleri $0$ olduğunda $0$'dır. Bu kitapta bir fonksiyon bir halkanın bir elemanıdır ve bu geçersiz olabilir. İki fonksiyonun eşit olduğunu göstermek için değerlerini değil, filizlerini karşılaştırın.
:::

## Ne kurmamız gerekiyor

Çift katlı nokta, G7 anlamında bir fonksiyonlu uzay değildir (@def:vspc-space). Onun yerine üç şeye ihtiyacımız vardır.

- *Her açık küme için bir halka.* Halka demetlerini bir tabandan (@sec:lrs-basis) ve bir örtünün parçalarından (@sec:lrs-gluing) kurarız ve onları dönüşümler boyunca taşırız (@sec:lrs-images). Böyle bir demeti olan bir uzay bir halkalı uzaydır (@sec:lrs-ringed).
- *Değerler için bir yer.* Her sapın yalnız bir maksimal ideali olmasını isteriz (@sec:lrs-local). O zaman bir fonksiyonun her noktada, noktayla değişebilen bir cisimde bir değeri vardır (@sec:lrs-values).
- *Doğru dönüşümler.* Bir dönüşüm değerlere uymalıdır. Dönüşüm olmayan fonksiyonlar için bu ayrı bir koşuldur (@prop:lrs-vanish).

::: check chk:lrs-opening
1. $y = x^3$ eğrisini $y = 0$ doğrusuyla kesin. Halkanın $k$ üzerindeki boyutu nedir ve halka bir $p(x)$ polinomunun nesini hatırlar?
2. $k$'de $1 + 1 \ne 0$ olsun. $k[x]/(x^2 - 1)$'in hangi elemanının $x = 1$'deki değeri $1$, $x = -1$'deki değeri $0$'dır?
3. Parabolü $k = \mathbb{Q}$ üzerinde $y = 2$ doğrusuyla kesin. Hangi halkayı elde edersiniz ve bu halkanın, $\mathbb{Q}$-cebirlerinin $\mathbb{Q}$'ya giden kaç homomorfizması vardır?
:::
