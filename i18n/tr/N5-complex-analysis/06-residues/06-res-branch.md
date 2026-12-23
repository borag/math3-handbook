---
title: Dal kesimleri
source: content/N5-complex-analysis/06-residues/06-res-branch.md
source_hash: "42fd60bd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$a$ tam sayı olmadığında $\int_0^\infty \frac{x^{a-1}}{1 + x} \, dx$ gibi integraller, yalnızca kesilmiş düzlemde holomorf olan $z^{a-1}$ kuvvetine götürür. İntegral kesimin üzerinde yaşar ve kuvvetin kesimin iki kenarındaki değerlerinden biri, öbürünün sabit bir katıdır.

## Kesilmiş düzlemde kuvvetler

$\log$, logaritmanın $\mathbb{C} \setminus [0, \infty)$ üzerinde $0 < \arg z < 2\pi$ olan dalı olsun (@def:cps-branch-log). Böylece $\log z = \ln |z| + i \arg z$ olur. Aynı küme üzerinde $z^{a-1} = e^{(a-1) \log z}$ olsun (@def:cps-power). $x > 0$ için kesimin iki yanından limitler şunlardır:
$$ \lim_{y \to 0^+} (x + iy)^{a-1} = x^{a-1} , \qquad \lim_{y \to 0^-} (x + iy)^{a-1} = x^{a-1} e^{2\pi i (a - 1)} = x^{a-1} e^{2\pi i a} , $$ {#eq:res-two-edges}
çünkü yukarıdan yaklaşırken $\arg z \to 0$, aşağıdan yaklaşırken $\arg z \to 2\pi$ olur.

Şu kapalı yola **anahtar deliği konturu** (keyhole contour) denir: kesimin üst kenarı boyunca $\varepsilon$'dan $R$'ye gider, $C(0, R)$ çevresinde saat yönünün tersine bir kez döner, alt kenar boyunca $R$'den $\varepsilon$'a geri gelir ve $C(0, \varepsilon)$ çevresinde saat yönünde bir kez döner. @fig:res-keyhole, kenarlar arasında $2\delta$ genişliğinde küçük bir aralıkla bu konturu gösterir. $\delta > 0$ için bu, kesilmiş düzlemde kapalı bir eğridir. Kuvvet, her kenara kendi tarafından sürekli olarak uzanır. Bu yüzden $\delta \to 0$ iken iki kenar boyunca alınan integraller, @eq:res-two-edges içindeki iki limitle $[\varepsilon, R]$ üzerindeki integrallere yakınsar. Eğrinin, kesim dışında $\varepsilon < |z| < R$ koşulunu sağlayan her noktaya göre indisi $1$'dir.

::: figure fig:res-keyhole {fig=n5-res-keyhole width=0.5}
$\varepsilon = 0.35$, $R = 2$ ve $[0, \infty)$ kesimi çevresinde $2\delta = 0.16$ genişliğinde bir aralıkla anahtar deliği konturu ve $\frac{z^{a-1}}{1 + z}$ fonksiyonunun $-1$ kutbu. Üst kenarda $z^{a-1}$, $x^{a-1}$'e yakındır. Alt kenarda ise $x^{a-1} e^{2\pi i a}$'ya yakındır.
:::

::: proposition prop:res-keyhole (Bir beta integrali) {lean="none: needs a change of variables in an improper integral from the beta function of Mathlib; the proof is long"}
$0 < a < 1$ için
$$ \int_0^\infty \frac{x^{a-1}}{1 + x} \, dx = \frac{\pi}{\sin \pi a} . $$ {#eq:res-keyhole}
:::

::: proof
İntegral yakınsar, çünkü integrand $0$'da $x^{a-1}$ gibi, $\infty$'da $x^{a-2}$ gibi davranır. $f(z) = \frac{z^{a-1}}{1 + z}$ ve $0 < \varepsilon < 1 < R$ olsun. Tek kutup $-1 = e^{i\pi}$ noktasıdır. @prop:res-simple-pole gereğince rezidüsü $e^{i\pi(a-1)} = -e^{i\pi a}$ olur. Rezidü teoremi ve $\delta \to 0$ limiti şunu verir:
$$ \big( 1 - e^{2\pi i a} \big) \int_\varepsilon^R \frac{x^{a-1}}{1 + x} \, dx + \oint_{C(0, R)} f \, dz - \oint_{C(0, \varepsilon)} f \, dz = -2\pi i \, e^{i\pi a} . $$
$C(0, R)$ üzerinde $|f| \le \frac{R^{a-1}}{R - 1}$ olur. Bu yüzden integral en çok $\frac{2\pi R^a}{R - 1}$ kadardır ve $a < 1$ olduğundan bu sınır $0$'a yakınsar. $C(0, \varepsilon)$ üzerinde $|f| \le \frac{\varepsilon^{a-1}}{1 - \varepsilon}$ olur. Bu yüzden integral en çok $\frac{2\pi \varepsilon^a}{1 - \varepsilon}$ kadardır ve $a > 0$ olduğundan bu sınır da $0$'a yakınsar. Dolayısıyla
$$ \int_0^\infty \frac{x^{a-1}}{1 + x} \, dx = \frac{-2\pi i \, e^{i\pi a}}{1 - e^{2\pi i a}} = \frac{-2\pi i}{e^{-i\pi a} - e^{i\pi a}} = \frac{-2\pi i}{-2i \sin \pi a} = \frac{\pi}{\sin \pi a} . $$
:::

$a = \frac12$ için değer $\pi$'dir. Bunu $x = t^2$ değişken değiştirmesiyle doğrularız: $\int_0^\infty \frac{2 \, dt}{1 + t^2} = \pi$. Aynı integral, N1'deki [[gamma-function|gama fonksiyonu]] (@def:gamma-function) için $\Gamma(a) \Gamma(1 - a)$ değerine eşittir. Bu da Bölüm 12'deki $\Gamma(a) \Gamma(1 - a) = \frac{\pi}{\sin \pi a}$ yansıma formülünü verir. @exr:res-gamma-reflection bunu ispatlar.

Aynı yöntem, $[0, \infty)$ üzerinde kutbu olmayan rasyonel bir $R$ ile $\int_0^\infty x^{a-1} R(x) \, dx$ integrali için, integral yakınsadığında çalışır. Cevap, $z^{a-1} R(z)$ fonksiyonunun rezidülerinin toplamının $\frac{2\pi i}{1 - e^{2\pi i a}}$ katıdır (@exr:res-prove-keyhole).

## Logaritmalar

İntegrandda bir logaritma bulunması farklı bir sıçrama verir ve onunla birlikte çoğu zaman ikinci bir bilinmeyen integral ortaya çıkar. O zaman tek bir kontur iki integral verir.

::: example ex:res-log-integral ($\ln x/(1 + x^2)$ integrali)
$I = \int_0^\infty \frac{\ln x}{1 + x^2} \, dx$ integralini hesaplayalım. $\log$, $\mathbb{C}$'den negatif sanal eksen çıkarılarak elde edilen kümede $-\frac{\pi}{2} < \arg z < \frac{3\pi}{2}$ olan dal olsun. $x > 0$ için $\log x = \ln x$ ve $\log(-x) = \ln x + i\pi$ olur. $f(z) = \frac{\log z}{1 + z^2}$ fonksiyonunun, @fig:res-indented içindeki girintili kontur boyunca integralini alın. İçerideki tek kutup $i$ noktasıdır ve rezidüsü $\frac{\log i}{2i} = \frac{i\pi/2}{2i} = \frac{\pi}{4}$ olur. İki doğru parçası birlikte şunu verir:
$$ \int_\varepsilon^R \frac{\ln x}{1 + x^2} \, dx + \int_\varepsilon^R \frac{\ln x + i\pi}{1 + x^2} \, dx = \int_\varepsilon^R \frac{2\ln x + i\pi}{1 + x^2} \, dx . $$
$S_R$ üzerinde $|f| \le \frac{\ln R + 3\pi/2}{R^2 - 1}$ olur ve uzunluğu $\pi R$ olan yay, $0$'a yakınsayan bir terim verir. Küçük yarım çember üzerinde $|f| \le \frac{|\ln \varepsilon| + 3\pi/2}{1 - \varepsilon^2}$ olur ve $\pi \varepsilon$ uzunluğu bu terimin de $0$'a yakınsamasını sağlar. Böylece
$$ \int_0^\infty \frac{2 \ln x + i\pi}{1 + x^2} \, dx = 2\pi i \cdot \frac{\pi}{4} = \frac{i\pi^2}{2} . $$
Gerçek kısımlar $2I = 0$ verir. Sanal kısımlar $\pi \int_0^\infty \frac{dx}{1 + x^2} = \frac{\pi^2}{2}$ verir. Bu, ikinci integralin bilinen $\frac{\pi}{2}$ değeridir.
:::

$I = 0$ değeri, $I$'yı $-I$'ya götüren $x \mapsto \frac1x$ değişken değiştirmesinden de çıkar. Kontur yöntemi, böyle bir simetrinin bulunmadığı durumlara da uzanır. @exr:res-mitrinovic içindeki $\int_0^\infty \frac{\ln x}{(x + 1)(x + 2)} \, dx$ buna bir örnektir.

::: check chk:res-branch
1. @eq:res-two-edges içindeki dalı kullanarak $i^{1/2}$ değerini ve $z^{1/2}$ fonksiyonunun kesimin altından $4$ noktasındaki limitini hesaplayın.
2. @prop:res-keyhole için neden $0 < a < 1$ gerekir?
3. $a = \frac13$ için @eq:res-keyhole değerini verin.
:::
