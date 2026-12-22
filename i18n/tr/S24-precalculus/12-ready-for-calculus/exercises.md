---
title: Alıştırmalar
source: content/S24-precalculus/12-ready-for-calculus/exercises.md
source_hash: "ea98b2f7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:rfc-sketch-xex {level=1}
$y = x e^{-x}$ eğrisini parçalarından yola çıkarak çizin ve $x = -1, 0, 0.5, 1, 2, 3, 5$ için bir tablo yapın.
:::

::: exercise exr:rfc-sketch-rational {level=2}
$y = \frac{x}{x^2 + 1}$ eğrisini çizin. Fonksiyonun tek fonksiyon olduğunu, iki uçta da 0'a yakınsadığını ve $|y| \le \frac12$ olduğunu, eşitliğin yalnızca $x = \pm 1$ için sağlandığını gösterin.
:::

::: exercise exr:rfc-domain-hunt {level=2}
@sec:nfo-domain-hunt kısmında $f(x) = \frac{\ln(4 - x^2)}{x - 1}$ fonksiyonunun tanım kümesi bulunmuştu. Çizimi tamamlayın: sıfırları ve $f$'nin işaretini bulun, ayrıca $x = -2$, $x = 1$ ve $x = 2$ yakınında ne olduğunu söyleyin.
:::

::: exercise exr:rfc-ellipse-hyperbola {level=1}
$\frac{x^2}{9} - \frac{y^2}{4} = 1$ eğrisini parçalarından yola çıkarak çizin, $x = 3, 4, 5, 6$ için bir tablo yapın ve sonucu @fig:rfc-ellipse içindeki resimle karşılaştırın.
:::

::: exercise exr:rfc-bisect-cubic {level=1}
$x^3 = x + 1$ denkleminin $[1, 2]$ aralığında bir çözümü olduğunu gösterin ve ikiye bölme yönteminin beş adımını uygulayın.
:::

::: exercise exr:rfc-steps {level=1}
$[0, 4]$ aralığında ikiye bölme yönteminin kaç adımı, orta noktanın bir sıfıra $10^{-4}$ kadar yakın olmasını garanti eder? $10^{-8}$ kadar yakın olmasını kaç adım garanti eder?
:::

::: exercise exr:rfc-count-roots {level=2}
$e^x = 3x$ denkleminin kaç çözümü vardır? Çözümleri içeren, uzunluğu $0.1$ olan aralıklar bulun.
:::

::: exercise exr:rfc-iterate {level=2}
$x e^x = 1$ denklemi $x = e^{-x}$ biçiminde yazılabilir. $x_0 = 0.5$ ile başlayarak $x_{n+1} = e^{-x_n}$ işlemini altı adım yineleyin. Terimler $0.567$'ye bir taraftan mı yaklaşır, iki taraftan mı? Bir örümcek ağı çizerek açıklayın.
:::

::: exercise exr:rfc-secant-3x {level=1}
$h = \pm 0.1$ ve $h = \pm 0.01$ için $\frac{3^h - 1}{h}$ kesen eğimlerini hesaplayın. $y = 3^x$ eğrisinin 0'daki eğimi hangi iki sayı arasındadır?
:::

::: exercise exr:rfc-secant-sym {level=2}
$\frac{2^h - 2^{-h}}{2h}$ simetrik eğiminin $s(h)$ ile $s(-h)$'nin ortalaması olduğunu gösterin. Bunu $h = 0.1$ için hesaplayın. Bu değer neden $\ln 2$'ye ikisinden de daha yakındır?
:::

::: exercise exr:rfc-area-x2 {level=2}
$1^2 + 2^2 + \cdots + n^2 = \frac{n(n + 1)(2n + 1)}{6}$ eşitliğini kullanarak $[0, 1]$ üzerinde $y = x^2$ eğrisinin altındaki alan için $R_n$ sağ toplamını ve bunun limitini bulun. Sonra, kesen eğimlerini kullanarak $A(x) = \frac{x^3}{3}$ alan fonksiyonunun eğiminin $x^2$ olduğunu kontrol edin.
:::

::: exercise exr:rfc-area-ex {level=3}
$[0, 1]$ üzerinde $y = e^x$ eğrisinin altındaki alan için $n$ şeritli sol toplamın $\frac{e - 1}{n\left(e^{1/n} - 1\right)}$ olduğunu gösterin. Bunun $e - 1$'e yakınsadığını göstermek için @thm:rfc-five teoremini kullanın.
:::

::: exercise exr:rfc-approx-mental {level=1}
Doğrusal yaklaşımla tahmin edin ve sonucu hesap makinesiyle karşılaştırın: $\sqrt{4.2}$, $\sqrt{8.9}$, $1.003^{10}$, $e^{-0.02}$, $\ln 0.97$, $\sin 0.05$.
:::

::: exercise exr:rfc-cube-root {level=2}
$1 + \frac{x}{3}$ ifadesinin küpünü alarak, 0 yakınında $(1 + x)^{1/3} \approx 1 + \frac{x}{3}$ olduğunu gösterin. Bunu kullanarak $\sqrt[3]{28}$ ve $\sqrt[3]{1.06}$ değerlerini tahmin edin.
:::

::: exercise exr:rfc-tangent-at-4 {level=2}
$\sqrt{x}$ fonksiyonunun $x = 4$ noktasındaki doğrusal yaklaşımını bulun. $h \ge 0$ olmak üzere $x = 4 + h$ noktasında hatanın en çok $\frac{h^2}{64}$ olduğunu gösterin ve bunu kullanarak $\sqrt{4.41}$ değerini tahmin edin.
:::

::: exercise exr:rfc-rule-70 {level=3}
Para yılda $\%r$ büyüyor. 70 kuralı, paranın yaklaşık $\frac{70}{r}$ yılda ikiye katlandığını söyler. Gerçek ikiye katlanma süresi $n = \frac{\ln 2}{\ln(1 + r/100)}$ değerinin $\frac{69.3}{r} \le n \le \frac{69.3}{r} + 0.7$ eşitsizliğini sağladığını göstermek için @thm:rfc-five teoreminin 5. kısmını kullanın. Bunu $r = 2, 5, 10$ için kontrol edin.
:::

::: exercise exr:rfc-hump-general {level=3}
$k \ge 1$ bir doğal sayı olsun. $x^k e^{-x}$ fonksiyonunun $[0, k]$ üzerinde arttığını, $[k, \infty)$ üzerinde azaldığını ve böylece $x \ge 0$ için en büyük değerinin $\frac{k^k}{e^k}$ olduğunu gösterin. $k = 1, 2, 3$ için eğrileri aynı eksen takımında çizin.
:::

::: exercise exr:rfc-log-area {level=4}
$[1, 2]$ aralığını $1, q, q^2, \ldots, q^n = 2$ noktalarında, $q = 2^{1/n}$ olacak biçimde $n$ şeride bölün. $y = \frac1x$ eğrisinin altında, sağ yüksekliklerle çizilen dikdörtgenlerin toplam alanının $n\left(1 - 2^{-1/n}\right) = s(-\tfrac1n)$ olduğunu, sol yüksekliklerle çizilenlerin toplam alanının ise $s(\tfrac1n)$ olduğunu gösterin. 1'den 2'ye kadar $\frac1x$ eğrisinin altındaki alanın $\ln 2$ olduğu sonucuna varın.
:::

## Konuşalım

1. Bir grafik programı $x^2 e^{-x}$ eğrisini bir saniyede çizer. Elle yapılan çizim, ekranın vermediği neyi verir?
2. İkiye bölme yöntemi hiçbir zaman başarısız olmaz, yineleme ise bazen başarısız olur. Öyleyse neden yineleme kullanılır?
3. Mühendisler $10^\circ$'nin altında $\sin\theta \approx \theta$ yazar. Bu hata küçük müdür?

Proje: $x > 0$ için $y = x^x = e^{x\ln x}$ eğrisi. Eğriyi çizin ve en alçak noktasını bir tabloyla bulun (nokta $x = \frac1e$'dedir, değeri $0.6922$'dir). $x^x = 2$ denklemini ikiye bölme yöntemiyle çözün, $[0, 1]$ üzerindeki alanı dikdörtgenlerle tahmin edin (alan $0.78343$'tür) ve $x = 1$ noktasındaki eğimi tahmin edin.
