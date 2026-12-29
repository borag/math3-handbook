---
title: Biriciklik
source: content/N23-special-functions-asymptotics-approximation/10-laplace-transform/02-lopc-uniqueness.md
source_hash: "2b0a251b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir aritmetik dizideki sıfırlar

0 olmayan holomorf bir fonksiyonun sonsuz sayıda sıfırı olabilir, ama fonksiyonun bölgesinde bunların yığılma noktası yoktur. Bir dönüşüm çok daha güçlü bir kurala uymak zorundadır. Bir $\ell > 0$ adımıyla $s_0 + \ell$, $s_0 + 2\ell$, $s_0 + 3\ell$ ve sonraki noktalarda sıfır olursa her yerde 0'dır ve fonksiyonu hemen hemen her yerde 0'dır. @fig:lopc-lerch noktaları gösteriyor.

::: figure fig:lopc-lerch {fig=n23-lopc-lerch width=0.95}
Solda: $s_0$ noktası ve $n = 1, \dots, 6$ için $s_0 + n\ell$ noktalarıyla $s$ düzlemi. Dönüşüm boyalı yarı düzlemde yakınsar. Sağda: $x = e^{-\ell t}$ değişken değiştirmesi $t \ge 0$ yarı doğrusunu $(0, 1]$ aralığına götürür; $t = \infty$, $x = 0$'dadır. $e^{-n\ell t}$ fonksiyonu $x^n$ kuvveti olur, burada $n = 1, 2, 3, 6$ için.
:::

::: theorem thm:lopc-lerch (Lerch) {lean="none: Mathlib has no uniqueness theorem for Laplace transforms of locally integrable functions"}
$f$, $[0, \infty)$ üzerinde yerel integrallenebilir olsun, dönüşümü $F$, $s_0 \in \mathbb{C}$'de yakınsasın ve $\ell > 0$ olsun.
$$ F(s_0 + n\ell) = 0 \qquad \text{şunlar için: } n = 1, 2, 3, \dots , $$
ise hemen hemen her $t \ge 0$ için $f(t) = 0$'dır.
:::

Fikir yalnızca bir değişken değiştirmesidir. $x = e^{-\ell t}$ ile $F(s_0 + n\ell)$ değerleri $[0, 1]$ üzerindeki bir fonksiyonun momentleri olur. $f$ yalnızca yerel integrallenebilirse bu fonksiyon kötü olabilir. Bu yüzden önce sürekli olan ve sonsuzda limiti bulunan $\Phi$ integraline geçeriz.

::: proof
@eq:lopc-phi içindeki gibi $\Phi(t) = \int_0^t e^{-s_0 u} f(u) \, du$ olsun. $[0, \infty)$ üzerinde süreklidir ve $t \to \infty$ iken $\Phi(t) \to F(s_0)$'dır. $s - s_0 = n\ell$ ile @eq:lopc-by-parts gereğince
$$ 0 = F(s_0 + n\ell) = n\ell \int_0^\infty e^{-n\ell t} \, \Phi(t) \, dt \qquad (n \ge 1) . $$
$x = e^{-\ell t}$ değişken değiştirmesini yaparız, dolayısıyla $dx = -\ell x \, dt$'dir, ve şunları koyarız:
$$ g(x) = \Phi\Big( {-\frac{\ln x}{\ell}} \Big) \quad (0 < x \le 1) , \qquad g(0) = F(s_0) . $$
O zaman $g$, 0'da da olmak üzere, $[0, 1]$ üzerinde süreklidir ve
$$ \int_0^1 x^{n-1} g(x) \, dx = 0 \qquad (n = 1, 2, 3, \dots) . $$
Demek ki $g$'nin bütün momentleri 0'dır. Kuvvetler gerçektir, dolayısıyla bu, $g$'nin gerçek kısmı ve sanal kısmı için geçerlidir. @prop:sw-moments gereğince ikisi de 0'dır. Demek ki her $t \ge 0$ için $\Phi(t) = 0$'dır.

Lebesgue teoremi (@thm:ldiff-ftc) gereğince hemen hemen her $t$ için $\Phi'(t) = e^{-s_0 t} f(t)$'dir. $\Phi = 0$ ve $e^{-s_0 t} \ne 0$ olduğundan hemen hemen her $t$ için $f(t) = 0$ elde ederiz.
:::

Bu, **Lerch teoremi** (Lerch's theorem) olarak bilinir. $s_0$'daki yakınsaklık $g$'ye 0'daki değerini verir ve gerisini momentler yapar. Momentler sürekli bir fonksiyonu, polinomlarla yaklaşım üzerine olan Weierstrass teoremi gereğince belirler.

::: corollary cor:lopc-unique (Bir dönüşüm fonksiyonunu belirler) {lean="none: Mathlib has no uniqueness theorem for Laplace transforms of locally integrable functions"}
$f$ ve $g$, $[0, \infty)$ üzerinde yerel integrallenebilir olsun. İki dönüşümün de gerçek $s > a$ için yakınsadığı ve orada eşit olduğu gerçek bir $a$ bulunduğunu varsayalım. O zaman hemen hemen her yerde $f = g$'dir. Ayrıca $f$ ve $g$, $[0, \infty)$'un her noktasında sağdan sürekliyse her $t \ge 0$ için $f(t) = g(t)$'dir.
:::

::: proof
$f - g$'nin dönüşümü $s > a$ için yakınsar ve 0'dır. @thm:lopc-lerch teoremini $s_0 = a + 1$ ve $\ell = 1$ ile uygularız. Demek ki ölçüsü 0 olan bir $N$ kümesinin dışında $f = g$'dir. Her $(t, t + \varepsilon)$ aralığı $N$'nin dışında noktalar içerir, dolayısıyla sağdan süreklilik her $t \ge 0$ için $f(t) = g(t)$ verir.
:::

Bu, N4'teki boşluğu kapatır. O cilt, bütün büyük $s$'ler için dönüşümleri aynı olan üstel mertebeli iki sürekli fonksiyonun eşit olduğunu söyler ve bunu ispatsız ifade eder. Sonuç daha güçlüdür: fonksiyonların bir üstel fonksiyonla sınırlı olması gerekmez ve dönüşümlerin, $a + 1$'de yakınsaklıkla birlikte, $a + 1, a + 2, a + 3, \dots$ noktalarında uyuşması yeter. Demek ki yöntemin son hamlesi, tabloya bakmak, güvenlidir.

## İntegraller için bir yöntem

Biriciklik integral de hesaplar. Bir integral bir $t$ parametresine bağlıysa $t$'ye göre dönüşümünü alırız. Sonuç tabloda varsa integrali biliriz.

::: example ex:lopc-cosine-integral (Parametreli bir integral)
Şöyle olsun:
$$ f(t) = \int_0^\infty \frac{\cos tx}{1 + x^2} \, dx \qquad (t \ge 0) . $$
Baskın yakınsaklık (@thm:mct-dominated) gereğince $f$ süreklidir ve $|f(t)| \le \frac\pi2$'dir. $s > 0$ olsun. $\frac{e^{-st} \cos tx}{1 + x^2}$ fonksiyonu $t, x > 0$ çeyrek düzleminde integrallenebilirdir, dolayısıyla integrasyon sırasını değiştirebiliriz (@thm:fub-fubini). $\mathcal{L}\{\cos xt\} = \frac{s}{s^2 + x^2}$ ile bu şunu verir:
$$ F(s) = \int_0^\infty \frac{s}{(s^2 + x^2)(1 + x^2)} \, dx . $$
$s \ne 1$ için $x^2$'ye göre basit kesirler şunu verir:
$$ F(s) = \frac{s}{s^2 - 1} \int_0^\infty \Big( \frac{1}{1 + x^2} - \frac{1}{s^2 + x^2} \Big) dx = \frac{s}{s^2 - 1} \cdot \frac\pi2 \Big( 1 - \frac1s \Big) = \frac\pi2 \cdot \frac{1}{s + 1} . $$
Bu, bütün $s > 1$'ler için $\frac\pi2 e^{-t}$'nin dönüşümüdür. İki fonksiyon da süreklidir. @cor:lopc-unique gereğince her $t \ge 0$ için $f(t) = \frac\pi2 e^{-t}$'dir.
:::

## Teorem neleri dışlar

Teorem, $s$'nin bazı fonksiyonlarının dönüşüm olmadığını söyler. $\sin \pi s$ fonksiyonu $1, 2, 3, \dots$'te 0'dır, dolayısıyla $G$ bir $\operatorname{Re} s > a$ yarı düzleminde holomorfsa ve özdeş olarak 0 değilse hiçbir $G(s) \sin \pi s$ çarpımı bir dönüşüm değildir. $e^{-s^2}$ fonksiyonunun sıfırı yoktur, ama o da, başka bir nedenle, bir dönüşüm değildir. @eq:lopc-by-parts gereğince bir dönüşüm, yarı düzleminin içindeki her $\operatorname{Re} s = c$ doğrusu üzerinde $O(|s|)$'dir. $e^{-s^2}$'nin $s = c + iy$'deki modülü $e^{y^2 - c^2}$'dir ve çok daha hızlı büyür.

::: pitfall pit:lopc-vertical-zeros (Adımın yönü önemlidir)
$[0, 1]$ üzerinde $f = 1$ ve $(1, \infty)$ üzerinde $f = 0$ olan fonksiyonun dönüşümü $F(s) = \frac{1 - e^{-s}}{s}$'dir. $n = 1, 2, 3, \dots$ için $2\pi i n$'de sıfır olur ve $f \ne 0$'dır. Bu bir çelişki değildir, çünkü $2\pi i$ adımı pozitif bir sayı değildir. Sanal bir adım için $x = e^{-\ell t}$ değişken değiştirmesi yarı doğruyu bir çemberin çevresine sarar.
:::

::: check chk:lopc-uniqueness
1. $f$ ve $g$'nin dönüşümleri $s = 1$'de yakınsıyor ve her $n \ge 2$ çift tam sayısı için $F(n) = G(n)$'dir. Hemen hemen her yerde $f = g$ midir?
2. Her gerçek $s > 0$ için $F(s) = \frac{\sin \pi s}{s^2 + 1}$ olan yerel integrallenebilir bir $f$ var mıdır?
3. İspat, dönüşümün yalnızca $s_0 + \ell, s_0 + 2\ell, \dots$'de değil, $s_0$'da da yakınsadığını nerede kullanır?
:::
