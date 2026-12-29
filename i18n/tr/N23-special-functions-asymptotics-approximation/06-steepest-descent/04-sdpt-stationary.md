---
title: Durağan faz
source: content/N23-special-functions-asymptotics-approximation/06-steepest-descent/04-sdpt-stationary.md
source_hash: "54e47cf9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Durağan nokta yok

$\varphi$ gerçek olsun ve büyük bir $x > 0$ için $\int_a^b g \, e^{ix\varphi} \, dt$'yi ele alalım. $\varphi(t) = t$ için Riemann-Lebesgue lemması (@thm:ftr-riemann-lebesgue) integralin 0'a yakınsadığını söyler. Ne kadar hızlı? $\varphi'$'nün sıfırı yoksa bunu kısmi integrasyon yanıtlar ve yalnızca uç noktalar önemlidir.

::: proposition prop:sdpt-endpoints (Durağan nokta yok) {lean="none: Mathlib has integration by parts, not this expansion"}
1. $a < b$ gerçek olsun, $[a, b]$ üzerinde $\varphi$ gerçek ve pürüzsüz, $g$ karmaşık ve pürüzsüz olsun ve $[a, b]$ üzerinde $\varphi' \ne 0$ olsun. $g_0 = g$ ve $g_{k+1} = - \big( \frac{g_k}{\varphi'} \big)'$ koyun. O zaman her $N \ge 1$ ve her $x > 0$ için
$$ \int_a^b g \, e^{ix\varphi} \, dt = \sum_{k=0}^{N-1} \frac{1}{(ix)^{k+1}} \Big[ \frac{g_k}{\varphi'} \, e^{ix\varphi} \Big]_a^b + \frac{1}{(ix)^N} \int_a^b g_N \, e^{ix\varphi} \, dt . $$ {#eq:sdpt-endpoints}
2. $\varphi$, $\mathbb{R}$ üzerinde gerçek ve pürüzsüz olsun, $g$ pürüzsüz ve kompakt destekli olsun ve $g$'nin desteği üzerinde $\varphi' \ne 0$ olsun. O zaman her $N$ için, $x \to \infty$ iken $\int g \, e^{ix\varphi} \, dt = O(x^{-N})$'dir.
:::

::: proof
1. $e^{ix\varphi} = \frac{1}{ix\varphi'} \big( e^{ix\varphi} \big)'$ olduğundan kısmi integrasyon şunu verir:
$$ \int_a^b g_k \, e^{ix\varphi} \, dt = \frac{1}{ix} \Big[ \frac{g_k}{\varphi'} \, e^{ix\varphi} \Big]_a^b + \frac{1}{ix} \int_a^b g_{k+1} \, e^{ix\varphi} \, dt . $$
Bunu sırayla $k = 0, 1, \dots, N - 1$ için kullanırız.
2. $g$'nin desteği dışında 0 alınan $\frac{g}{\varphi'}$ fonksiyonu, $\mathbb{R}$ üzerinde pürüzsüz ve kompakt desteklidir. Demek ki her $g_k$ pürüzsüz ve kompakt desteklidir. Aynı kısmi integrasyonun uçlarda terimi yoktur ve integral $(ix)^{-N} \int g_N \, e^{ix\varphi} \, dt$'dir.
:::

@eq:sdpt-endpoints içindeki kalan en çok $x^{-N} \int_a^b |g_N| \, dt$'dir. Demek ki toplam, katsayıları $x$ ile salınan, $\frac1x$'in kuvvetlerine göre bir açılımdır. Örneğin $\int_0^1 e^{ixt} \, dt = \frac{e^{ix} - 1}{ix}$'in başka terimi yoktur.

## Bir durağan nokta

$\varphi'(c) = 0$ olan bir $c$ noktası, $\varphi$ fazının bir durağan noktasıdır. Yakınında $e^{ix\varphi}$ dalgası, @fig:sdpt-fresnel içinde görüldüğü gibi, uzunluğu $\frac{1}{\sqrt x}$ mertebesinde olan bir aralıkta salınmaz. Demek ki $\frac{1}{\sqrt x}$ mertebesinde, uç noktaların terimlerinden büyük bir terim bekleriz.

::: figure fig:sdpt-fresnel {fig=n23-sdpt-fresnel width=0.95}
Solda: $[0, 1]$ üzerinde $\cos(100 t^2)$. Sağda: $u$'nun fonksiyonu olarak $\int_0^u \cos(100 t^2) \, dt$ integrali. Değerini ilk yay üzerinde alır, sonra kesikli $\frac12 \sqrt{\frac{\pi}{200}} = 0.0627$ düzeyinin çevresinde salınır.
:::

$\pm \frac{y^2}2$ fazıyla başlıyoruz.

::: lemma lem:sdpt-quadratic (İkinci dereceden bir faz) {lean="none: Mathlib has the transform of the Gaussian for complex parameters but no expansion of this kind"}
$h \colon \mathbb{R} \to \mathbb{C}$ pürüzsüz ve kompakt destekli olsun ve $\sigma = 1$ ya da $\sigma = -1$ olsun. O zaman her $N \ge 1$ ve $x > 0$ için
$$ \int_{-\infty}^\infty h(y) \, e^{i\sigma x y^2/2} \, dy = e^{i\sigma\pi/4} \sqrt{\frac{2\pi}{x}} \; \Big( \sum_{k=0}^{N-1} \frac{1}{k!} \Big( \frac{i\sigma}{2x} \Big)^k h^{(2k)}(0) + R_N \Big) , $$ {#eq:sdpt-quadratic}
Burada $\hat h(\xi) = \int h(y) \, e^{-2\pi i y \xi} \, dy$ Fourier dönüşümüyle $|R_N| \le \frac{1}{N!} \big( \frac{2\pi^2}{x} \big)^N \int_{-\infty}^{\infty} \xi^{2N} |\hat h(\xi)| \, d\xi$'dir.
:::

$e^{ixy^2/2}$'nin $\mathbb{R}$ üzerindeki integrali mutlak yakınsamaz. Bu yüzden $s > 0$ ile $e^{-sy^2/2}$ için bir formül ispatlar ve sonunda $s = -i\sigma x$'e geçeriz.

::: proof
*$\operatorname{Re} s > 0$ için bir formül.* $s > 0$ olsun. $\delta = \frac{s}{2\pi}$ ile @thm:ftr-gaussian gereğince $e^{-sy^2/2}$ fonksiyonunun Fourier dönüşümü $\sqrt{\frac{2\pi}{s}} \, e^{-2\pi^2 \xi^2/s}$ çift fonksiyonudur. $h$, $\xi \mapsto \hat h(-\xi)$'nin dönüşümü olduğundan (@thm:ftr-inversion), @thm:ftr-multiplication çarpım formülü şunu verir:
$$ \int_{-\infty}^\infty h(y) \, e^{-sy^2/2} \, dy = \sqrt{\frac{2\pi}{s}} \int_{-\infty}^\infty \hat h(\xi) \, e^{-2\pi^2 \xi^2/s} \, d\xi . $$ {#eq:sdpt-quadratic-s}
$\operatorname{Re} s > 0$ için $\operatorname{Re} \frac1s > 0$ da geçerlidir ve integrandların modülleri en çok $|h|$ ve $|\hat h|$'dir. İki fonksiyon da integrallenebilirdir, çünkü $h$ ve $\hat h$ Schwartz fonksiyonlarıdır (@thm:ftr-schwartz-invariant). İki yarı doğru üzerinde kullanılan @lem:gmfn-parameter gereğince iki taraf da $\operatorname{Re} s > 0$ için, esas kökle, holomorftur. [[identity-theorem]] gereğince orada eşittirler.

*Limit.* İki sınır $\operatorname{Re} s \ge 0$, $s \ne 0$ için de geçerlidir. Baskın yakınsaklık gereğince @eq:sdpt-quadratic-s eşitliğinin iki tarafı da bu küme üzerinde süreklidir, dolayısıyla $s = -i\sigma x$'te eşittirler. Orada $\frac1s = \frac{i\sigma}{x}$ ve $\sqrt{\frac{2\pi}s} = e^{i\sigma\pi/4} \sqrt{\frac{2\pi}{x}}$'tir.

*Açılım.* Gerçek $v$ için $\big| e^{iv} - \sum_{k<N} \frac{(iv)^k}{k!} \big| \le \frac{|v|^N}{N!}$'dir. Bunu, $\hat h$'li integralin altında $v = -\frac{2\pi^2 \sigma \xi^2}x$ ile kullanırız. Hata en çok $R_N$ için verilen sınırdır. @thm:ftr-inversion ve integral işareti altında türev alma gereğince $h^{(2k)}(0) = \int (2\pi i \xi)^{2k} \, \hat h(\xi) \, d\xi = (-4\pi^2)^k \int \xi^{2k} \hat h(\xi) \, d\xi$'dir. Demek ki $k$ numaralı terim şudur:
$$ \frac{1}{k!} \Big( \frac{-2\pi^2 i \sigma}{x} \Big)^k \int \xi^{2k} \, \hat h(\xi) \, d\xi = \frac{1}{k!} \Big( \frac{i\sigma}{2x} \Big)^k h^{(2k)}(0) . $$
:::

Genel bir faz, yeni bir değişkende ikinci dereceden olur. Sonuç **durağan faz açılımı**dır (stationary phase expansion).

::: theorem thm:sdpt-stationary (Durağan faz) {lean="none: rests on lem:sdpt-quadratic"}
$\varphi \colon \mathbb{R} \to \mathbb{R}$ pürüzsüz olsun ve $g \colon \mathbb{R} \to \mathbb{C}$ pürüzsüz ve kompakt destekli olsun. $c$, $\varphi'$'nün $g$'nin desteğindeki tek sıfırı olsun. $\varphi''(c) \ne 0$ olsun ve $\sigma = \pm 1$, $\varphi''(c)$'nin işareti olsun. O zaman öyle $a_k$ sayıları vardır ki $x \to +\infty$ iken
$$ \int_{-\infty}^\infty g(t) \, e^{ix\varphi(t)} \, dt \sim e^{ix\varphi(c) + i\sigma\pi/4} \sqrt{\frac{2\pi}{x \, |\varphi''(c)|}} \; \sum_{k=0}^\infty a_k x^{-k} , \qquad a_0 = g(c) , \quad a_1 = iA . $$ {#eq:sdpt-stationary}
Burada $A$, @eq:sdpt-correction içindeki sayıdır.
:::

::: proof
*Yeni değişken.* Kalanı integral olan Taylor formülü gereğince
$$ \varphi(t) - \varphi(c) = \frac{\sigma}{2} (t - c)^2 \, \psi(t) , \qquad \psi(t) = 2\sigma \int_0^1 (1 - s) \, \varphi'' \big( c + s(t - c) \big) \, ds . $$
$\psi$ fonksiyonu pürüzsüzdür ve $\psi(c) = |\varphi''(c)| > 0$'dır. Demek ki $y(t) = (t - c) \sqrt{\psi(t)}$, $c$ yakınında pürüzsüzdür, $\varphi = \varphi(c) + \frac{\sigma y^2}2$ ve $y'(c) = \sqrt{|\varphi''(c)|} > 0$'dır. $J$, içinde $c$ iç nokta olan, üzerinde $y$ tanımlı ve $y' > 0$ olan kompakt bir aralık olsun.

*İki parça.* $\chi$, $0 \le \chi \le 1$ olan, $c$ yakınında 1, $J$'nin içinin kompakt bir alt kümesinin dışında 0 olan pürüzsüz bir fonksiyon olsun (@exr:tay-bump). O zaman $g = \chi g + (1 - \chi) g$'dir. $(1 - \chi) g$'nin desteği üzerinde $\varphi'$ fonksiyonunun sıfırı yoktur. Demek ki @prop:sdpt-endpoints önermesinin 2. maddesi gereğince integralin bu parçası her $N$ için $O(x^{-N})$'dir. Öteki parçada $y = y(t)$ koyar ve şöyle tanımlarız:
$$ h(y) = \frac{\chi(t) g(t)}{y'(t)} , \qquad \text{ve } h(y) = 0 \text{ şunlar için: } y \notin y(J) , $$ {#eq:sdpt-h}
O zaman $h$ fonksiyonu pürüzsüz ve kompakt desteklidir (@thm:inverse-function, @rem:inv-ck) ve
$$ \int \chi g \, e^{ix\varphi} \, dt = e^{ix\varphi(c)} \int_{-\infty}^\infty h(y) \, e^{i\sigma x y^2/2} \, dy . $$
@lem:sdpt-quadratic, $a_k = \sqrt{|\varphi''(c)|} \, \frac{1}{k!} \big( \frac{i\sigma}2 \big)^k h^{(2k)}(0)$ ile açılımı verir. $h(0) = g(c)/\sqrt{|\varphi''(c)|}$ olduğundan $a_0 = g(c)$ elde ederiz.

*$a_1$ sayısı.* $A' = \frac12 \sqrt{|\varphi''(c)|} \, h''(0)$ ile $a_1 = i\sigma A'$'dür. $\sigma = 1$ olsun. $J$ üzerinde $\varphi$ fonksiyonu $c$'de en küçüktür ve gerçek bir integralde aynı değişken değiştirmesi şunu verir:
$$ \int_J \chi g \, e^{-x\varphi} \, dt = e^{-x\varphi(c)} \int_{-\infty}^\infty h(y) \, e^{-xy^2/2} \, dy = e^{-x\varphi(c)} \sqrt{\frac{2\pi}{x}} \Big( h(0) + \frac{h''(0)}{2x} + O \Big( \frac1{x^2} \Big) \Big) , $$
Bu, $\frac{y^2}2$ fonksiyonu için @cor:sdpt-interior gereğincedir. Aynı sonucu sol taraf için de kullanırız. Bir açılımın katsayıları tektir (@prop:asxp-unique), dolayısıyla $A' = A$'dır. $\sigma = -1$ ise $-\varphi$'nin $y$'si ve $h$'si aynıdır. Demek ki $A' = A(-\varphi) = -A(\varphi)$'dir ve yine $a_1 = i\sigma A' = iA$'dır.
:::

Formül, biçimsel bir kuralla uyuşur: @eq:sdpt-interior içinde $x$ yerine $-ix$ koyun. O zaman $\frac Ax$, $\frac{iA}{x}$ olur ve $(-i\varphi_2)^{-1/2}$, $e^{i\sigma\pi/4} |\varphi_2|^{-1/2}$ olur. Terim sayısı pürüzsüzlüğe bağlıdır. Parantezde $O(x^{-N})$ hatası için $g$'nin $2N + 2$, $\varphi$'nin $2N + 5$ sürekli türevinin olması yeterlidir. $\varphi'$'nün $g$'nin desteğinde birkaç basit sıfırı varsa, $g$'yi her birinde bir sıfır olan parçalara ayırırız ve terimler toplanır.

## Bir uç noktada durağan nokta

::: corollary cor:sdpt-half (Bir durağan noktanın yarısı) {lean="none: rests on the Fresnel integrals, which are not in Mathlib"}
$[c, b]$ üzerinde $\varphi$ gerçek ve pürüzsüz, $g$ karmaşık ve pürüzsüz olsun. $\varphi'(c) = 0$, işareti $\sigma$ olmak üzere $\varphi''(c) \ne 0$ ve $(c, b]$ üzerinde $\varphi' \ne 0$ olsun. O zaman $x \to +\infty$ iken
$$ \int_c^b g \, e^{ix\varphi} \, dt = \frac12 \, e^{ix\varphi(c) + i\sigma\pi/4} \sqrt{\frac{2\pi}{x \, |\varphi''(c)|}} \; g(c) + O \Big( \frac1x \Big) . $$ {#eq:sdpt-half}
Aynısı, $b < c$ ile $\int_b^c$ için de, $[b, c)$ üzerinde $\varphi' \ne 0$ ise geçerlidir.
:::

::: proof
$t \mapsto 2c - t$ değişken değiştirmesi ikinci durumu birinciye çevirir. $c$ yakınında $t > c$ için $\varphi'(t)$'nin işareti $\sigma$'dır, dolayısıyla $(c, b]$ üzerinde $\sigma\varphi' > 0$'dır. Demek ki son ispattaki $\psi$ fonksiyonu $[c, b]$ üzerinde pozitiftir ve $y = (t - c) \sqrt{\psi(t)} = \sqrt{2\sigma(\varphi - \varphi(c))}$ fonksiyonu $[c, b]$ üzerinde pürüzsüzdür; $y'(c) > 0$ ve $(c, b]$ üzerinde $y' = \frac{\sigma\varphi'}{y} > 0$'dır. $[0, Y]$ üzerinde $Y = y(b)$ ve $h(y) = \frac{g(t)}{y'(t)}$ olsun. O zaman pürüzsüz bir $k$ fonksiyonuyla $h(y) = h(0) + y \, k(y)$'dir ve
$$ \int_c^b g \, e^{ix(\varphi - \varphi(c))} \, dt = h(0) \int_0^Y e^{i\sigma x y^2/2} \, dy + \int_0^Y k(y) \, y \, e^{i\sigma x y^2/2} \, dy . $$
$y \, e^{i\sigma xy^2/2} = \frac{1}{i\sigma x} \big( e^{i\sigma xy^2/2} \big)'$ olduğundan son integral en çok $\frac1x \big( |k(0)| + |k(Y)| + \int_0^Y |k'| \, dy \big)$'dir. Birincide $\infty$'a gideriz. Kısmi integrasyon şunu verir:
$$ \Big| \int_Y^\infty e^{i\sigma xy^2/2} \, dy \Big| = \Big| \Big[ \frac{e^{i\sigma x y^2/2}}{i\sigma xy} \Big]_Y^\infty + \int_Y^\infty \frac{e^{i\sigma x y^2/2}}{i\sigma xy^2} \, dy \Big| \le \frac{2}{xY} . $$
Fresnel integralleri (@prop:res-fresnel) ve $y = r \sqrt{2/x}$ değişken değiştirmesi gereğince $\int_0^\infty e^{i\sigma xy^2/2} \, dy = \frac12 \sqrt{\frac{2\pi}{x}} \, e^{i\sigma\pi/4}$'tür. $h(0) = g(c)/\sqrt{|\varphi''(c)|}$ ile bu, @eq:sdpt-half eşitliğidir.
:::

::: example ex:sdpt-fresnel (Bir Fresnel integrali)
$\int_0^1 \cos(100 t^2) \, dt$ için $x = 100$, $\varphi(t) = t^2$ ve $g = 1$, sonra da gerçek kısmı alırız. @cor:sdpt-half, $\frac12 \sqrt{\frac{2\pi}{200}} \cos\frac\pi4 = 0.0626657$ verir. İntegral $0.0601125$'tir. Hata $\frac1x$ mertebesindedir ve 1 uç noktasından gelir. Burada $\int_0^1 = \int_0^\infty - \int_1^\infty$'dur ve bir kısmi integrasyon şunu verir:
$$ -\int_1^\infty e^{ixt^2} \, dt = \frac{e^{ix}}{2ix} + O \Big( \frac{1}{x^2} \Big) \qquad \text{gerçek kısmı: } \frac{\sin x}{2x} + O \Big( \frac{1}{x^2} \Big) . $$
$x = 100$ için eklenen terim $\frac{\sin 100}{200} = -0.0025318$'dir ve toplam $0.0601339$'dur.
:::

::: pitfall pit:sdpt-order (Uç noktalar bir düzeltmeden büyük olabilir)
@thm:sdpt-stationary içindeki düzeltmelerin bağıl büyüklüğü $\frac1x$'tir. Bunun için uç noktaların yakınında sıfır olan bir $g$ fonksiyonu gerekir. $g$'nin uçlarda 0 olmadığı bir aralıkta uç noktalar, bağıl büyüklüğü $\frac{1}{\sqrt x}$ olan terimler verir. Bunlar $\frac{iA}x$ düzeltmesinden büyüktür. Bu yüzden önce @eq:sdpt-endpoints terimlerini ekleyin.
:::

::: check chk:sdpt-stationary
1. $\int_0^1 e^{ixt} \, dt$'nin mertebesi nedir ve $\int_{-1}^1 e^{ixt^2} \, dt$'nin mertebesi nedir?
2. $g$ pürüzsüzse ve desteği $(-1, 1)$ içindeyse $\int_{-\infty}^\infty g(t) \, e^{ix \cos t} \, dt$'nin baş terimini bulun.
3. @lem:sdpt-quadratic lemmasının ispatı $h$'nin pürüzsüz olduğunu nerede kullanır?
:::
