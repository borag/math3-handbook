---
title: Çözümler
source: content/A5-galois-theory/04-separability-normality/solutions.md
source_hash: "5299665d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:sepn-derivative
1. $\mathbb{F}_7$ üzerinde: $7x^6 + 9x^2 + 1 = 2x^2 + 1$. $\mathbb{F}_3$ üzerinde $3x^3$ terimi 0'dır, bu yüzden polinom $x^7 + x$ olur ve türevi $7x^6 + 1 = x^6 + 1$'dir.
2. $f = x^3 - 3x - 2$ ve $f' = 3x^2 - 3$. Bölme $f = \frac{x}{3}f' - 2x - 2$ verir ve $-2x - 2$, $f'$'yi böler. Böylece $\gcd(f, f') = x + 1$ olur ve $-1$ katlı bir köktür. Gerçekten $f = (x + 1)^2(x - 2)$.
3. Türev $2x = 0$'dır. Yani $f'(1) = 0$ ve teoremin 1. maddesi, $(x + 1)^2$ ifadesinin gösterdiği gibi 1'in katlı bir kök olduğunu söyler.
:::

::: answer chk:sepn-separable
1. $x^4 + 1$ ve $4x^3$ polinomlarının en büyük ortak böleni 1'dir, çünkü $4x^3$'ün tek kökü 0'dır ve 0, $x^4 + 1$'in kökü değildir. Yani $x^4 + 1$ ayrılabilirdir. Sonra, $x^4 + x^2 + 1 = (x^2 + x + 1)(x^2 - x + 1)$ indirgenemez değildir. Yine de ayrılabilirdir: kökleri ilkel üçüncü ve altıncı dereceden birim köklerdir, yani dört farklı sayıdır.
2. $(x^3 - t)' = 3x^2 = 0$ ve $(x^6 - t)' = 6x^5 = 0$, oysa $(x^3 - x - t)' = -1$.
3. Burada $\beta = t$, $K$ içindedir ve $x^p - t^p = (x - t)^p$ indirgenemez değildir. Akıl yürütmenin son adımında, yani $t$'nin bir $p$. kuvvet olmadığı yerde, $t$'ye ihtiyaç duyulur.
:::

::: answer chk:sepn-perfect
1. Hayır. $u = t^2$ yazın; o zaman $\mathbb{F}_2(t^2) = \mathbb{F}_2(u)$ olur ve @ex:sepn-xp-t örneğindeki derece argümanı gereğince $u$ bu cismin içinde bir kare değildir. Yani $x^2 - u = x^2 + t^2$, $\mathbb{F}_2(t^2)$ üzerinde indirgenemezdir ve türevi 0'dır.
2. $x^{p^n} - x$ polinomunun türevi $p^nx^{p^n - 1} - 1 = -1$'dir ve $\mathbb{F}_2$ üzerinde $x^4 + x + 1$ polinomunun türevi $4x^3 + 1 = 1$'dir. Türevi sıfırdan farklı bir sabit olan bir polinom ile türevi aralarında asaldır, bu yüzden ikisi de ayrılabilirdir.
3. $m_{\alpha, \mathbb{Q}} = x^3 - 2$ ve $m_{\alpha, E} = x - \sqrt[3]{2}$. İkincisi, @prop:sepn-tower önermesinin ispatındaki gibi, $E[x]$ içinde birincisini böler.
:::

::: answer chk:sepn-normal
1. İkisi için de evet. $\mathbb{Q}(\sqrt[4]{2}, i)$, $x^4 - 2$ polinomunun $\mathbb{Q}(i)$ üzerindeki parçalanma cismidir, çünkü kökleri $\pm\sqrt[4]{2}$, $\pm i\sqrt[4]{2}$ onu $\mathbb{Q}(i)$ üzerinde üretir. Ayrıca $\mathbb{Q}(i)/\mathbb{Q}$ genişlemesinin derecesi 2'dir.
2. Evet. $\omega$ ve $\omega^2 = \bar\omega$, $x^2 + x + 1$ polinomunun kökleridir, bu yüzden $\mathbb{Q}(\omega)$ onun parçalanma cismidir.
3. $\mathbb{Q}(\sqrt 2 + \sqrt 3) = \mathbb{Q}(\sqrt 2, \sqrt 3)$ zaten normaldir, bu yüzden kendi normal kapanışıdır.
:::

::: answer chk:sepn-embeddings
1. Dört gömme vardır; indirgenemez $x^4 - 2$ polinomunun her kökü, yani $\pm\sqrt[4]{2}$, $\pm i\sqrt[4]{2}$, için bir tane. Yalnızca gerçek kökler $\mathbb{Q}(\sqrt[4]{2})$ içinde olduğundan iki otomorfizma vardır: birim dönüşüm ve $\sqrt[4]{2} \mapsto -\sqrt[4]{2}$.
2. $L/\mathbb{Q}$ ayrılabilir olduğundan $[L : K]_s = 4 = [L : K]$. Dört gömme, $\sqrt 2$ ve $\sqrt 3$'ün işaretlerini değiştirir.
3. Evet. Bir otomorfizma $\beta$'yı $x^p - t = (x - \beta)^p$ polinomunun bir köküne, yani $\beta$'ya gönderir.
:::

::: answer chk:sepn-primitive
1. Yalnızca $c = 0$. Kötü değerler $0$ ve $-\sqrt 2/\sqrt 5$'tir ve ikincisi irrasyoneldir.
2. $\gamma^2 = 5 + 2\sqrt 6$ ve $\gamma^3 = (5 + 2\sqrt 6)(\sqrt 2 + \sqrt 3) = 5\sqrt 2 + 5\sqrt 3 + 4\sqrt 3 + 6\sqrt 2 = 11\sqrt 2 + 9\sqrt 3$. Yani $\gamma^3 - 9\gamma = 2\sqrt 2$ ve $\sqrt 2 = \frac12(\gamma^3 - 9\gamma)$.
3. $(s + t)^2 = s^2 + t^2 \in K$ ve $s + t \notin K$: aksi hâlde $t \in K(s)$ olur ve $L = K(s)$ en çok 2 dereceli olurdu, oysa derecesi 4'tür. Yani minimal polinom $x^2 + s^2 + t^2$'dir ve bu, karakteristik 2'de $(x + s + t)^2$ ifadesine eşittir.
:::

## Alıştırmalar

::: solution exr:sepn-multiple-roots
$f' = 4x^3 - 6x^2 + 2 = 2(x - 1)^2(2x + 1)$. En büyük ortak bölen $(x - 1)^2$'dir, çünkü $f(-\frac12) = \frac{1}{16} + \frac14 - 1 - 1 \neq 0$. Yani tek katlı kök 1'dir ve @thm:sepn-multiple-root teoreminin 4. maddesi gereğince katlılığı 3'tür. Bölme ile $f = (x - 1)^3(x + 1)$ bulunur. $-1$ kökü basittir.
:::

::: solution exr:sepn-f3-cubic
$f' = 3x^2 + 1 = 1$, bu yüzden $f$ ayrılabilirdir. $f(1) = 3 = 0$ olduğundan $f$'nin kökü 1'dir ve $f$ indirgenemez değildir. Bölme $f = (x - 1)(x^2 + x + 2)$ verir. İkinci dereceden polinomun $\mathbb{F}_3$ içinde kökü yoktur: 0, 1, 2 noktalarındaki değerleri 2, 1, 2'dir. Yani indirgenemez çarpanlara ayrılış $(x - 1)(x^2 + x + 2)$'dir.
:::

::: solution exr:sepn-sqrt23-normal
$L = \mathbb{Q}(\sqrt 2, \sqrt 3)$, $(x^2 - 2)(x^2 - 3)$ polinomunun parçalanma cismidir, bu yüzden @thm:sepn-normal-splitting gereğince normaldir ve @thm:sepn-char-zero gereğince ayrılabilirdir. $\mathbb{C}$ içine bir gömme $\sqrt 2$'yi $\pm\sqrt 2$'ye, $\sqrt 3$'ü $\pm\sqrt 3$'e gönderir. $[L : \mathbb{Q}] = 4$ olduğundan @thm:sepn-embeddings gereğince dört seçimin hepsi gerçekleşir. Dört görüntü de $L$'dir, bu yüzden @prop:sepn-aut-equality önermesinin öngördüğü gibi $\lvert\operatorname{Aut}(L/\mathbb{Q})\rvert = 4 = [L : \mathbb{Q}]$.
:::

::: solution exr:sepn-derivatives
$\mathbb{F}_5$ üzerinde $(x^{10} + x^5 + 1)' = 10x^9 + 5x^4 = 0$. Yani $\gcd(f, f') = f$ ve $f$ ayrılabilir değildir; hatta $f = (x^2 + x + 1)^5$. $\mathbb{F}_3$ üzerinde $(x^6 + x^3 + x)' = 6x^5 + 3x^2 + 1 = 1$, bu yüzden polinom ayrılabilirdir. $\mathbb{F}_2$ üzerinde $(x^4 + x^2)' = 4x^3 + 2x = 0$ ve $x^4 + x^2 = x^2(x + 1)^2$ ayrılabilir değildir.
:::

::: solution exr:sepn-artin-schreier
$f' = px^{p-1} - 1 = -1$, bu yüzden $\gcd(f, f') = 1$ ve $f$ ayrılabilirdir. $f(\alpha) = 0$ ise @prop:idom-frobenius-hom gereğince şu eşitlik vardır:
$$ (\alpha + 1)^p - (\alpha + 1) - 1 = \alpha^p + 1 - \alpha - 1 - 1 = f(\alpha) = 0 . $$
Tümevarımla $k = 0, 1, \dots, p - 1$ için $\alpha + k$ bir köktür. Bu $p$ eleman farklıdır ve $f$'nin derecesi $p$'dir, bu yüzden bunlar bütün köklerdir.
:::

::: solution exr:sepn-primitive-i-fourth-root
$x^4 - 2$ Eisenstein ölçütüyle indirgenemezdir, bu yüzden $[\mathbb{Q}(\alpha) : \mathbb{Q}] = 4$. $\mathbb{Q}(\alpha) \subset \mathbb{R}$ olduğundan $i \notin \mathbb{Q}(\alpha)$ ve $[L : \mathbb{Q}(\alpha)] = 2$. Yani $[L : \mathbb{Q}] = 8$.

$L$, $x^4 - 2$ polinomunun parçalanma cismidir, bu yüzden @prop:sepn-aut-equality gereğince 8 otomorfizması vardır. Her biri $\alpha$'yı bir $i^a\alpha$'ya ve $i$'yi $\pm i$'ye gönderir. Böyle 8 ikili vardır, bu yüzden hepsi gerçekleşir. $\gamma = \alpha + i$ elemanının görüntüleri $i^a\alpha \pm i$ sekiz sayısıdır. $a \neq a'$ iken $i^a\alpha + \varepsilon i = i^{a'}\alpha + \varepsilon' i$ olsaydı $\alpha = (\varepsilon' - \varepsilon)i/(i^a - i^{a'}) \in \mathbb{Q}(i)$ olurdu; $\alpha$'nın derecesi 4 olduğundan bu yanlıştır. Yani $a = a'$ ve $\varepsilon = \varepsilon'$. Sekiz değer $m_\gamma$'nın farklı kökleridir, bu yüzden $[\mathbb{Q}(\gamma) : \mathbb{Q}] = 8$ ve $L = \mathbb{Q}(\gamma)$. Paket $m_\gamma = x^8 + 4x^6 + 2x^4 + 28x^2 + 1$ bulur.
:::

::: solution exr:sepn-degree-two
Normallik, @ex:sepn-normal-examples örneğinin 4. maddesidir. Karakteristik 2'den farklı olsun ve $m_\alpha = x^2 + bx + c$ olsun. Türevi $2x + b$ sıfır değildir, bu yüzden $m_\alpha$, @thm:sepn-char-zero gereğince ayrılabilirdir. O zaman $L = K(\alpha)$ içindeki her eleman, ayrılabilir bir elemanın ürettiği bir cisimde yer alır, bu yüzden @cor:sepn-separable-tower gereğince $L/K$ ayrılabilirdir. Tam kareye tamamlayınca $\delta = \alpha + \frac b2$ için $\delta^2 = \frac{b^2}{4} - c = d \in K$ olur ve $L = K(\delta) = K(\sqrt d)$. Karakteristik 2'de $K = \mathbb{F}_2(t)$ ve $\beta^2 = t$ olacak biçimde $L = K(\beta)$ alın. $p = 2$ ile @ex:sepn-xp-t gereğince $x^2 - t$ indirgenemezdir ve ayrılamazdır, bu yüzden $L/K$ genişlemesinin derecesi 2'dir ve ayrılabilir değildir.
:::

::: solution exr:sepn-normal-closure-fourth-root
$\alpha = \sqrt[4]{2}$ olsun. Minimal polinom $x^4 - 2$'dir, bu yüzden @def:sepn-normal-closure sonrasındaki kurulum $M = \mathbb{Q}(\alpha, i\alpha, -\alpha, -i\alpha) = \mathbb{Q}(\alpha, i)$ verir. @exr:sepn-primitive-i-fourth-root gereğince derecesi 8'dir. $\mathbb{Q}(\alpha)$ cisminin $M$ içine 4 tane K-gömmesi vardır; $x^4 - 2$ polinomunun her kökü için bir tane. $\mathbb{Q}(\alpha)$ cisminin 2 otomorfizması vardır; içinde yer alan $\pm\alpha$ kökleri için.
:::

::: solution exr:sepn-squarefree-compute
`TestExerciseSquareFree` testi iki cevabı da kontrol eder. $\mathbb{Q}$ üzerinde liste $x - 2$, $x + 1$, $x - 1$'dir:
$$ x^6 - 3x^5 + 6x^3 - 3x^2 - 3x + 2 = (x - 2)(x + 1)^2(x - 1)^3 . $$
$\mathbb{F}_3$ üzerinde polinomun türevi 0'dır, bu yüzden döngü hiçbir şey bulmaz ve $p$. kök $h = x^3 + x^2 + 2x + 2 = (x + 1)(x^2 - 1) = (x + 1)^2(x + 2)$ olur. O zaman
$$ x^9 + x^6 + 2x^3 + 2 = h^3 = (x + 1)^6(x + 2)^3 , $$
ve döndürülen değer $\{3 \mapsto x + 2,\ 6 \mapsto x + 1\}$'dir.
:::

::: solution exr:sepn-lean-separable
```lean
open Polynomial in
example : (X ^ 3 - C (2 : ℚ)).Separable := by
  exact Polynomial.separable_X_pow_sub_C (2 : ℚ) (by norm_num) (by norm_num)
```
İlk `norm_num` $(3 : \mathbb{Q}) \neq 0$ olduğunu, ikincisi $(2 : \mathbb{Q}) \neq 0$ olduğunu ispatlar. Karakteristik 3'te ilk olgu geçersizdir ve lemmanın sonucu da geçersizdir: orada $x^3 - 2 = (x + 1)^3$.
:::

::: solution exr:sepn-higher-multiplicity
$g(\alpha) \neq 0$ olacak biçimde $f = (x - \alpha)^mg$ yazın. @thm:sepn-multiple-root teoreminin ispatındaki gibi şu eşitlik vardır:
$$ f' = (x - \alpha)^{m-1}\bigl(mg + (x - \alpha)g'\bigr) . $$
Yani katlılık en az $m - 1$'dir. $p \nmid m$ ise ikinci çarpan $\alpha$'da $m\,g(\alpha) \neq 0$ olur ve katlılık tam olarak $m - 1$'dir. $p \mid m$ ise $mg = 0$ ve $f' = (x - \alpha)^mg'$ olur, bu yüzden katlılık en az $m$'dir. Bir örnek için $\mathbb{F}_p$ üzerinde $f = x^p + x^{2p+1}$ alın. 0 kökünün katlılığı $p$'dir ve $f' = (2p + 1)x^{2p} = x^{2p}$ polinomunun 0 kökü $2p > p$ katlılığına sahiptir.
:::

::: solution exr:sepn-normal-embeddings
$\alpha \in L$ olan her $m_\alpha$ minimal polinomunun $M$ içinde $\alpha$ kökü vardır, bu yüzden $M$ üzerinde parçalanır ve $M$, @sec:sepn-embeddings kısmındaki gibi bir cisimdir.

$L/K$ normal olsun ve $\sigma$ bir K-gömmesi olsun. $\alpha \in L$ için $\sigma(\alpha)$, $m_\alpha$'nın bir köküdür ve bu kökler $L$ içindedir. Yani $\sigma(L) \subseteq L$ ve ikisinin de derecesi $[L : K]$'dir, bu yüzden $\sigma(L) = L$.

Her $\sigma$ için $\sigma(L) = L$ olsun. $\alpha \in L$ alın ve $\beta \in M$, $m_\alpha$'nın bir kökü olsun. @thm:splf-extension gereğince $\alpha \mapsto \beta$ olan bir $K(\alpha) \to M$ K-gömmesi vardır. @thm:sepn-embeddings teoreminin ispatında her adımın en az bir genişlemesi olduğundan bu gömme bir $\sigma \colon L \to M$ gömmesine genişler. O zaman $\beta = \sigma(\alpha) \in \sigma(L) = L$. Yani $m_\alpha$, $L$ üzerinde parçalanır ve $L/K$ normaldir.
:::

::: solution exr:sepn-bad-c
$(a, b) \neq (a', b')$ iken $\omega^a\theta + c\omega^b = \omega^{a'}\theta + c\omega^{b'}$ olsun. $b = b'$ ise $a \neq a'$ olur ve $\theta(\omega^a - \omega^{a'}) = 0$ çıkar; bu imkânsızdır. Yani $b \neq b'$ ve $\omega^b - \omega^{b'} = \pm(\omega - \omega^2) = \pm i\sqrt 3$. O zaman
$$ c = \theta\,\frac{\omega^{a'} - \omega^a}{\omega^b - \omega^{b'}} . $$
$a = a'$ için bu $c = 0$ olur. $a \neq a'$ için pay $\pm(1 - \omega)$, $\pm(1 - \omega^2)$, $\pm(\omega - \omega^2)$ ifadelerinden biridir ve her birinin mutlak değeri $\sqrt 3$'tür. Bölümler altı tane altıncı dereceden birim köktür; örneğin $(1 - \omega)/(i\sqrt 3) = \omega^2$. Yani kötü değerler $c = 0$ ve $\zeta^6 = 1$ olmak üzere $c = \zeta\theta$ değerleridir, toplam yedi tane. $\zeta\theta$ rasyonel olsaydı $\theta \in \mathbb{Q}(\omega)$ olurdu; bu cismin derecesi 2'dir, oysa $\theta$'nın derecesi 3'tür. Yani rasyonel tek kötü değer $c = 0$'dır ve sıfırdan farklı her rasyonel $c$ için $\theta + c\omega$ elemanının altı eşleniği farklıdır. @ex:sepn-cbrt2-omega-primitive örneğindeki gibi, o zaman $\theta + c\omega$ bir ilkel elemandır.
:::

::: solution exr:sepn-infinitely-many
$K$ içinde $c \neq c'$ olsun ve $F = K(s + ct) = K(s + c't)$ varsayalım. O zaman $(c - c')t = (s + ct) - (s + c't) \in F$, bu yüzden $t \in F$ ve sonra $s \in F$. Yani $F = L$. Ama @prop:sepn-no-primitive önermesinin ispatı gereğince $[F : K] \leq p$, oysa $[L : K] = p^2$. Bu çelişki, $K(s + ct)$ cisimlerinin ikişer ikişer farklı olduğunu gösterir. $K$ cismi sonsuzdur, çünkü $\mathbb{F}_p[s^p]$ halkasını içerir, bu yüzden bunlardan sonsuz çoklukta vardır ve hepsi $K$ ile $L$ arasındadır.
:::

::: solution exr:sepn-perfect-extension
$\alpha \in L$ için $m_\alpha$, mükemmel $K$ cismi üzerinde indirgenemezdir, bu yüzden ayrılabilirdir ve $\alpha$ ayrılabilirdir.

$L/K$ sonlu olsun. Karakteristik 0'da $L$, @thm:sepn-perfect-fields gereğince mükemmeldir. Karakteristik $p$'de $L^p = \{a^p : a \in L\}$ olsun. Bu, $L$'nin bir alt cismidir, Frobenius dönüşümünün görüntüsüdür ve $K^p = K$ cismini içerir. Frobenius dönüşümü, $K$'yi $K^p = K$ üzerine gönderen bir $L \to L^p$ izomorfizmasıdır. Yani $L$'nin $K$ üzerindeki bir tabanı, $L^p$'nin $K$ üzerindeki bir tabanına gider ve $[L^p : K] = [L : K]$. $K \subseteq L^p \subseteq L$ olduğundan kule yasası $L^p = L$ verir. Yani $L$'nin Frobenius dönüşümü örtendir ve $L$, @thm:sepn-perfect-fields gereğince mükemmeldir.
:::

::: solution exr:sepn-steinitz
$L = K(\gamma)$ ise @exr:sepn-artin gereğince her ara cisim, $m_{\gamma, K}$ polinomunun $L[x]$ içindeki bir monik böleninin katsayılarıyla üretilir. Böyle bölenler sonlu çoklukta olduğundan ara cisimler de sonlu çoklukta olur.

$L/K$ genişlemesinin sonlu çoklukta ara cismi olsun. $K$ sonluysa $L$ de sonludur ve $L^\times$ devirlidir (@prop:fab-field-cyclic), bu yüzden $L$ basittir. $K$ sonsuz olsun. Sonlu bir genişleme $K(\alpha_1, \dots, \alpha_n)$ biçimindedir, bu yüzden tümevarımla $K(\alpha, \beta)$ cisminin basit olduğunu göstermek yeter. $c \in K$ için $K(\alpha + c\beta)$ cisimleri ara cisimlerdir ve sonlu çoklukta oldukları hâlde $K$ sonsuzdur. Yani bir $c \neq c'$ için $K(\alpha + c\beta) = K(\alpha + c'\beta) = F$ olur. O zaman $(c - c')\beta \in F$, bu yüzden $\beta \in F$ ve $\alpha \in F$. Böylece $K(\alpha, \beta) = F = K(\alpha + c\beta)$. Steinitz bunu [@steinitz1910] içinde ispatladı.
:::

::: solution exr:sepn-artin
$g$'nin katsayıları $E$ içindedir, bu yüzden $E_0 \subseteq E$. $g$ polinomu $E_0[x]$ içindedir, $\gamma$ kökünü taşır ve $E$ üzerinde indirgenemezdir, bu yüzden daha küçük $E_0$ cismi üzerinde de indirgenemezdir. Yani $g = m_{\gamma, E_0}$. $L = E_0(\gamma) = E(\gamma)$ olduğundan @thm:fext-degree-minpoly gereğince $[L : E_0] = \deg g = [L : E]$. Kule yasasına göre $[E : E_0] = 1$ ve $E = E_0$.

Böylece $E \mapsto m_{\gamma, E}$ dönüşümü ara cisimler üzerinde birebirdir, çünkü $E$ katsayılardan geri bulunur. Her $m_{\gamma, E}$, $E[x]$ içinde $m_{\gamma, K}$'yi böler, bu yüzden $m_{\gamma, K}$'nin $L[x]$ içindeki bir monik bölenidir. $m_{\gamma, K}$'nin bir parçalanma cismi üzerinde bunlar, doğrusal çarpanların bazılarının çarpımlarıdır ve sonlu çoklukta vardır. Artin [@artin1944], ilkel eleman teoremini ispatlamak için bu sayımı Steinitz'in ters yöndeki sonucuyla birlikte kullanır.
:::
