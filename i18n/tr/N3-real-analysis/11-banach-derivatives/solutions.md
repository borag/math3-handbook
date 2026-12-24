---
title: Çözümler
source: content/N3-real-analysis/11-banach-derivatives/solutions.md
source_hash: "78097674"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:bder-frechet
1. Açın: $\lVert a + h \rVert^2 - \lVert a \rVert^2 - 2 a \cdot h = \lVert h \rVert^2$, bu da $o(\lVert h \rVert)$'dir. $h \mapsto 2 a \cdot h$ dönüşümü doğrusaldır, bu yüzden $Df(a)$ odur.
2. $\delta$ dönüşümü doğrusaldır ve $|\delta(f)| \le \lVert f \rVert_\infty$ olduğu için sınırlıdır. @ex:bder-linear-bilinear örneğinin 2. maddesi gereğince her $f$ için $D\delta(f) = \delta$ olur.
3. $A = I$ ile @eq:bder-inverse-derivative gereğince türev $H \mapsto -H$ dönüşümüdür. $(I + H)^{-1} = I - H + H^2 - \cdots$ Neumann serisinin doğrusal terimi aynıdır ve serinin geri kalanının normu en çok $\lVert H \rVert^2 / (1 - \lVert H \rVert)$ kadardır.
:::

::: answer chk:bder-examples
1. $(f + h)^3 = f^3 + 3 f^2 h + 3 f h^2 + h^3$ açılımını yazın. Buradan $DF(f) h = 3 \int_0^1 f^2 h$ olur ve kalan en çok $(3 \lVert f \rVert_\infty + \lVert h \rVert_\infty) \lVert h \rVert_\infty^2$ kadardır.
2. $g = \exp$ ile @prop:bder-superposition gereğince $DN(0) h = e^0 h = h$ olur. Yani $DN(0)$, $C[0, 1]$ uzayının birim dönüşümüdür.
3. $q(\gamma, \eta) = \frac12 \int_0^1 \gamma' \cdot \eta' \, dt$ olsun. Bu çift doğrusaldır ve $|q(\gamma, \eta)| \le \frac12 \lVert \gamma' \rVert_\infty \lVert \eta' \rVert_\infty \le \frac12 \lVert \gamma \rVert_{C^1} \lVert \eta \rVert_{C^1}$ olur. @eq:bder-bilinear ve zincir kuralına göre $DE(\gamma) h = q(h, \gamma) + q(\gamma, h) = \int_0^1 \gamma' \cdot h'$ bulunur.
:::

::: answer chk:bder-gateaux
1. $t \ne 0$ için $f(tu, tw)/t = u w^2 / (u^2 + w^2)$ olur, bu yüzden $\partial_v f(0) = u w^2 / (u^2 + w^2)$ bulunur. Bu doğrusal değildir: $(1, 0)$ ve $(0, 1)$ yönleri $0$ verir ama toplamları olan $(1, 1)$ yönü $\frac12$ verir.
2. $v \ne 0$ için $\lVert t v \rVert / t = (|t|/t) \lVert v \rVert$ oranı $t > 0$ için $\lVert v \rVert$, $t < 0$ için $-\lVert v \rVert$ değerini alır. Bu yüzden limit yoktur ve norm, $0$ noktasında $v \ne 0$ olan hiçbir yönde yönlü türeve sahip değildir.
3. Oran $\big( (f(0) + t h(0))^2 - f(0)^2 \big)/t = 2 f(0) h(0) + t h(0)^2$ olur, bu yüzden $\partial_h \delta(f) = 2 f(0) h(0)$ bulunur.
:::

::: answer chk:bder-rules
1. $\mathbb{R}^n$ üzerinde $b(x, y) = x \cdot y$ olsun. @cor:bder-product-rule gereğince $\gamma \cdot \gamma$ fonksiyonunun türevi $2 \gamma \cdot \gamma'$ olur. Fonksiyon $1$ sabitidir, bu yüzden türevi $0$'dır.
2. Çarpım kuralını iki kez uygulayınca $Df(A) H = H A^2 + A H A + A^2 H$ bulunur.
3. $0$'dan $x$'e giden doğru parçası dışbükey olan yuvarın içinde kalır. @thm:bder-mean-value gereğince $\lVert f(x) - f(0) \rVert \le 2 \lVert x \rVert < 2$ olur.
:::

::: answer chk:bder-c1
1. $x \ne 0$ için $f'(x) = 2|x|$ olur ve $0$ noktasında $f(h)/h = |h|$ oranı $0$'a yakınsar. Bu yüzden $f' = 2|x|$ süreklidir ve $f$ fonksiyonu $C^1$'dir. @prop:bder-c1-strict gereğince $0$ noktasındaki kesin türev $f'(0) = 0$'dır.
2. $(DF(f) - DF(g)) h = 2 \int_0^1 (f - g) h$ olur ve mutlak değeri en çok $2 \lVert f - g \rVert_1 \lVert h \rVert_\infty$ kadardır. Ters eşitsizlik için $h_n = \max(-1, \min(1, n(f - g)))$ alın. O zaman $\lVert h_n \rVert_\infty \le 1$ ve $|(f - g) h_n - |f - g|| \le 1/n$ olur, bu yüzden $2 \int (f - g) h_n \to 2 \lVert f - g \rVert_1$ elde edilir.
3. $A = 0$ ile @eq:bder-strict gereğince her $\varepsilon > 0$ için öyle bir $\delta > 0$ vardır ki $x, x' \in B(a, \delta)$, $x \ne x'$ olduğunda $\lVert f(x) - f(x') \rVert \le \varepsilon \lVert x - x' \rVert$ olur.
:::

::: answer chk:bder-inverse
1. @eq:bder-inverse-derivative-g gereğince $g'(2) = 1/f'(g(2)) = 1/f'(1) = \frac14$ olur.
2. $a \ne 0$ için $2a$ türevi tersinirdir ve yerel ters, $a > 0$ için $\sqrt{y}$, $a < 0$ için $-\sqrt{y}$ olur. $0$ noktasında yerel ters yoktur, çünkü $f(x) = f(-x)$ olduğundan $f$, $0$'ı içeren hiçbir açık aralıkta birebir değildir.
3. $F(0) = 0$ olduğundan yerel ters $G$ için $G(0) = 0$ ve $DG(0) = DF(0)^{-1}$ olur. Yani $DG(0) c = \int_0^x c(s) \, ds$ olur.
:::

::: answer chk:bder-implicit
1. Her $x$ için $y \mapsto y^3 + y$ dönüşümü artandır ve $\mathbb{R}$ üzerine örtendir, bu yüzden tek bir $y = g(x)$ vardır. $D_2 F = 3 y^2 + 1 > 0$ olduğundan, her noktada @thm:bder-implicit-function gereğince $g$ fonksiyonu $C^1$'dir ve $g'(x) = 1/(3 g(x)^2 + 1)$ olur. Böylece $g'(0) = 1$ bulunur.
2. Burada $D_2 F(0, 0) = 2y = 0$ olur ve bu tersinir değildir. Çözüm kümesi $x \ge 0$ için $y = \pm x^{3/2}$'dir. Her $x > 0$ için iki noktası vardır, bu yüzden $(0, 0)$ civarında $x$ ekseni üzerinde bir grafik değildir.
3. $x = 0.3473$ ile $3 x^2 - 3 = -2.638$ bulunur, bu yüzden $dx/dc = -1/(3x^2 - 3) = 0.379$ olur.
:::

::: answer chk:bder-newton
1. Burada $Df(A) S = AS + SA$ olur. $S$ adımı $AS + SA = C - A^2$ Sylvester denklemini çözer ve sonraki yineleme $A + S$ olur.
2. Burada $r = \min(\rho, \frac18)$ olur ve $0.1 < \frac18$ sağlanır. $2\beta L = 4$ ile $\lVert x_1 - p \rVert \le 0.04$, $\lVert x_2 - p \rVert \le 0.0064$ ve $\lVert x_3 - p \rVert \le 1.7 \cdot 10^{-4}$ bulunur.
3. $\lambda = 0$ için $F(u) = Tu$ dönüşümü doğrusaldır ve $DF(u) = T$ olur. Adım $T s = -T u$ denklemini çözer, yani $s = -u$ ve $u + s = 0$ olur.
:::

## Alıştırmalar

::: solution exr:bder-linear-bilinear-maps
1. $L$ dönüşümü doğrusaldır ve $|L(f)| \le \lVert f \rVert_\infty \int_0^1 x \, dx = \frac12 \lVert f \rVert_\infty$ olur. Yani $DL(f) = L$ ve kalan $0$'dır.
2. Açın: $Q(f + h) - Q(f) = f(0) h(1) + h(0) f(1) + h(0) h(1)$. Buradan $DQ(f) h = f(0) h(1) + h(0) f(1)$ olur ve $h(0) h(1)$ kalanı en çok $\lVert h \rVert_\infty^2$ kadardır.
3. $P$ dönüşümü çift doğrusaldır ve $|P(f, g)| \le \lVert f \rVert_\infty \lVert g \rVert_\infty$ olur. @eq:bder-bilinear gereğince $DP(f, g)(h, k) = \int_0^1 (h g + f k)$ olur ve $\int_0^1 h k$ kalanı en çok $\lVert (h, k) \rVert^2$ kadardır.
:::

::: solution exr:bder-cube-integral
1. $(f + h)^3 - f^3 - 3 f^2 h = 3 f h^2 + h^3$ eşitliğinden kalan en çok $(3 \lVert f \rVert_\infty + \lVert h \rVert_\infty) \lVert h \rVert_\infty^2$ kadardır. $h \mapsto 3 \int f^2 h$ dönüşümü doğrusaldır ve normu en çok $3 \lVert f \rVert_\infty^2$ kadardır.
2. $(DF(f) - DF(g)) h = 3 \int_0^1 (f^2 - g^2) h$ olur ve $|f^2 - g^2| = |f + g| \, |f - g| \le (\lVert f \rVert_\infty + \lVert g \rVert_\infty) \lVert f - g \rVert_\infty$ sağlanır.
3. Her $h$ için $\int_0^1 f^2 h = 0$ ise $h = f^2$ alınca $\int_0^1 f^4 = 0$ olur, yani $f = 0$ bulunur. Tersine $DF(0) = 0$ olur. Demek ki tek kritik nokta $f = 0$'dır.
:::

::: solution exr:bder-gateaux-examples
1. $w \ne 0$ için $f(tu, tw)/t = u^2 w / (t^2 u^4 + w^2) \to u^2 / w$ olur. $w = 0$ için $f(tu, 0) = 0$ olur. $v \mapsto \partial_v f(0)$ dönüşümü doğrusal değildir: $(1, 1)$ yönü $1$ verir ama $(1, 0)$ ve $(0, 1)$ yönleri $0$ verir. $x \ne 0$ iken $y = x^2$ parabolü üzerinde $f = x^4 / (2 x^4) = \frac12$ olur, bu yüzden $f$ fonksiyonu $0$ noktasında sürekli değildir.
2. $a = (1, 0)$ civarında, küçük $t$ için $|1 + t v_1| > |t v_2|$ ve $1 + t v_1 > 0$ olur, bu yüzden $f(a + t v) = 1 + t v_1$ ve oran $v_1$ olur. $v \mapsto v_1$ dönüşümü doğrusaldır ve sınırlıdır. $a = (1, 1)$ noktasında ve küçük $t$ için $f(a + tv) = \max(1 + t v_1, 1 + t v_2)$ olur. Bu, $t > 0$ için $1 + t \max(v_1, v_2)$, $t < 0$ için $1 + t \min(v_1, v_2)$ değerine eşittir. Bu yüzden $\partial_v f(1, 1)$ yalnızca $v_1 = v_2$ iken vardır ve $f$ fonksiyonunun $(1, 1)$ noktasında Gâteaux türevi yoktur.
:::

::: solution exr:bder-chain-examples
1. Dönüşüm, $F(f) = \int_0^1 f^2$ olmak üzere $\sin \circ F$ dönüşümüdür. Zincir kuralı ve @ex:bder-square-integral gereğince türevi $h \mapsto 2 \cos\big( \int_0^1 f^2 \big) \int_0^1 f h$ olur.
2. Dönüşüm, $f \mapsto \int_0^1 f$ doğrusal dönüşümünden sonra $s \mapsto s^2$ uygulamaktır. Türevi $h \mapsto 2 \big( \int_0^1 f \big) \big( \int_0^1 h \big)$ olur.
3. Dönüşüm, $N(f) = e^f$ dönüşümünden sonra integral almaktır. @prop:bder-superposition gereğince $DN(f) h = e^f h$ olur, bu yüzden türev $h \mapsto \int_0^1 e^{f(x)} h(x) \, dx$ olur.
:::

::: solution exr:bder-square-inverse
1. $(A + H)^2 - A^2 - (AH + HA) = H^2$ ve $\lVert H^2 \rVert \le \lVert H \rVert^2$ olur. Türev, $A$ ile değişmeli olan $H$ yönleri için $2AH$ olur. $A$ bütün operatörlerle değişmeli ise, örneğin $A = cI$ ise, bütün $H$ için $2AH$ olur.
2. Tümevarımla. $n = 1$ durumu $H \mapsto H$ olur. $n \ge 2$ için $A^n = A \cdot A^{n-1}$ yazın ve bileşke için çarpım kuralını kullanın: türev $H A^{n-1} + A \sum_{k = 0}^{n - 2} A^k H A^{n - 2 - k}$ olur ve bu, iddia edilen toplamdır.
3. $\operatorname{inv}$ türevlenebilir ise, $A \operatorname{inv}(A) = I$ eşitliğine çarpım kuralını uygulamak $H A^{-1} + A \, D\operatorname{inv}(A) H = 0$ verir, yani $D\operatorname{inv}(A) H = -A^{-1} H A^{-1}$ olur. Hesap türevin var olduğunu varsayar. Tek adayı bulur ama varlığı için @prop:bder-inverse-operators önermesindeki kalan sınırı gerekir.
:::

::: solution exr:bder-gateaux-discontinuous
1. Orijinden geçen bir doğru $x = 0$ ya da $y = mx$ doğrusudur. $x = 0$ doğrusu parabolle yalnızca orijinde kesişir. $y = m x$ doğrusu onunla $x^2 = m x$ olan yerde, yani $x = 0$ ve $x = m$ noktalarında kesişir.
2. $v \ne 0$ olsun. Madde 1 gereğince $f(t v) = 1$ olan $t v$ noktaları için en çok bir $t_1 \ne 0$ değeri vardır. $0 < |t| < |t_1|$ için $f(tv) = 0$ olur, bu yüzden $f(tv)/t \to 0$ bulunur. Sıfır dönüşümü doğrusaldır ve sınırlıdır.
3. $(1/n, 1/n^2)$ noktaları orijine yakınsar ve orada $f = 1$ olur, oysa $f(0) = 0$'dır.
:::

::: solution exr:bder-mean-value-bound
1. $c = \cos(x + y)$ ve $s = \sin(x - y)$ olsun. O zaman $Df(x, y) h = \frac12 \big( c (h_1 + h_2), \, -s (h_1 - h_2) \big)$ olur ve
$$ |Df(x, y) h|^2 = \tfrac14 \big( c^2 (h_1 + h_2)^2 + s^2 (h_1 - h_2)^2 \big) \le \tfrac14 \big( (h_1 + h_2)^2 + (h_1 - h_2)^2 \big) = \tfrac12 |h|^2 . $$
Bu yüzden $\lVert Df \rVert \le 1/\sqrt2$ olur. Düzlem dışbükeydir, bu yüzden @thm:bder-mean-value gereğince $|f(p) - f(q)| \le |p - q|/\sqrt2$ bulunur.
2. $f(1) - f(0) = (1, 1)$ ve $f'(\xi) = (2\xi, 3\xi^2)$ olur. Birinci koordinat $\xi = \frac12$ olmasını zorlar ve o zaman $3\xi^2 = \frac34 \ne 1$ olur. Eşitsizlik yine de sağlanır: $|(1, 1)| = \sqrt2 \le \max_{[0, 1]} |f'| = \sqrt{13}$.
3. $T = I$ ile @eq:bder-mean-value gereğince $\lVert f(x) - f(x') - (x - x') \rVert \le \frac12 \lVert x - x' \rVert$ olur. Üçgen eşitsizliği iki sınırı da verir.
:::

::: solution exr:bder-superposition-l1
1. $N$ dönüşümü $0$ noktasında türevlenebilir ise @prop:bder-frechet-gateaux gereğince $DN(0) h = \partial_h N(0)$ olur. $|\sin s - s| \le |s|^3/6$ olduğundan $\lVert \sin(th)/t - h \rVert_1 \le t^2 \lVert h \rVert_\infty^3 / 6 \to 0$ bulunur. Bu yüzden $\partial_h N(0) = h$ olur.
2. Çadırın tabanı $2/n$, yüksekliği $\pi$ olduğundan $\lVert h_n \rVert_1 = \pi/n$ olur. $s \ge 0$ için $s \ge \sin s$ olduğundan $|\sin h_n - h_n|$ integrandı $h_n - \sin h_n$ olur. Çadırın her yarısında $s = h_n(x)$ yerine koyun, $|dx| = ds/(n\pi)$ olur:
$$ \lVert \sin \circ h_n - h_n \rVert_1 = \frac{2}{n\pi} \int_0^\pi (s - \sin s) \, ds = \frac{2}{n\pi} \Big( \frac{\pi^2}{2} - 2 \Big) = \frac{\pi^2 - 4}{n\pi} . $$
3. $N$ dönüşümünün $0$ noktasında $h_n$ yönündeki kalanı $\sin \circ h_n - h_n$ olur. $\lVert h_n \rVert_1$'e oranı her $n$ için $(\pi^2 - 4)/\pi^2 \approx 0.59$ olur, oysa $\lVert h_n \rVert_1 \to 0$ olur. Bu yüzden @eq:bder-frechet sağlanmaz.
:::

::: solution exr:bder-strict-needed
1. $|f(x) - x| \le 2 x^2$ olduğundan $(f(x) - f(0))/x \to 1$ olur.
2. $x \ne 0$ için $f'(x) = 1 + 4x \sin(1/x) - 2 \cos(1/x)$ olur. $x = 1/(2\pi n)$ noktasında bu $-1$, $x = 1/(2\pi n + \pi)$ noktasında $3$ olur. Bir aralıkta birebir ve türevlenebilir bir fonksiyon monotondur, bu yüzden türevinin işareti sabittir. $0$'ı içeren her açık aralık iki türden de noktalar içerir, bu yüzden $f$ orada birebir değildir.
3. $f$ fonksiyonunun $0$ noktasında kesin türevi $1$ olsaydı, $0$ civarında $|f(x) - f(x') - (x - x')| \le \frac12 |x - x'|$ olurdu, yani $|f(x) - f(x')| \ge \frac12 |x - x'|$ olurdu ve $f$ fonksiyonu $0$ civarında birebir olurdu. Bu, madde 2 ile çelişir. Bozulan varsayım $C^1$ olmaktır: $f'$, $0$ noktasında sürekli değildir, çünkü $0$'a istenildiği kadar yakın yerlerde $-1$ ve $3$ değerlerini alır.
:::

::: solution exr:bder-newton-compute
`newtonbvp` programı aşağıdaki değerleri verir; aynı ızgarayı kullanan başka bir program aynı basamakları verir.

1. Adımlar $0.1395$, $1.045 \cdot 10^{-3}$, $6.02 \cdot 10^{-8}$ ve yaklaşık $10^{-16}$'dır. $\lVert s_{k+1} \rVert / \lVert s_k \rVert^2$ oranları $0.054$ ve $0.055$'tir. Sonraki oran anlamsızdır, çünkü adım yuvarlama düzeyindedir.
2. $u(\tfrac12)$ değerleri $n = 49$ için $0.1405449$, $n = 99$ için $0.1405406$ ve $n = 199$ için $0.1405396$'dır. Izgara noktalarındaki en büyük hatalar $5.69 \cdot 10^{-6}$, $1.42 \cdot 10^{-6}$ ve $3.56 \cdot 10^{-7}$'dir. $h$ yarıya inince hata $4$'e bölünür, yani hata $h^2$ mertebesindedir.
3. $n = 99$ ızgarasında üst çözümün $u(\tfrac12)$ değeri $\lambda = 1$ için $4.0914$, $\lambda = 2$ için $2.8954$ ve $\lambda = 3$ için $1.9751$'dir. $\lambda = 1$ için $c \le 10$ olan $c x(1 - x)$ başlangıçları alt çözüme, $12 \le c \le 26$ olanlar üst çözüme götürür. Daha büyük $c$ için yöntem bazen başarısız olur, örneğin $c = 28$ için. $\lambda = 3$ için geçiş $c = 4$ ile $c = 6$ arasında olur. $\lambda$ büyüdükçe iki çözüm birbirine yaklaşır ve üst çözüme götüren başlangıçlar aşağı kayar.
4. $\lambda = 4$ için yinelemeler yerleşmez ve bazıları büyür. $u = 0$ başlangıcından yöntem $\lambda = 3.513$ için yakınsar ve $u(\tfrac12) = 1.164$ olur, $\lambda = 3.514$ için başarısız olur. İki çözüm, $DF$ dönüşümünün tersinir olmadığı $\lambda = 3.5138$ civarında birleşir. Diferansiyel denklem için bu değer, $\frac{\theta}{4} \tanh \frac{\theta}{4} = 1$ denkleminin çözümünün $\lambda = \theta^2 / (2 \cosh^2(\theta/4))$ ifadesine konmasıyla bulunur ve $\lambda = 3.5138$ verir.
:::

::: solution exr:bder-lean
`IsBoundedBilinearMap.hasFDerivAt` lemması türevi verir ve `IsBoundedBilinearMap.deriv_apply` lemması `h.deriv p q = b (p.1, q.2) + b (q.1, p.2)` olduğunu söyler. Bu, @eq:bder-bilinear eşitliğidir.

```lean
import Mathlib

theorem bilinear_hasFDerivAt {𝕜 E F G : Type*} [NontriviallyNormedField 𝕜]
    [NormedAddCommGroup E] [NormedSpace 𝕜 E] [NormedAddCommGroup F] [NormedSpace 𝕜 F]
    [NormedAddCommGroup G] [NormedSpace 𝕜 G] {b : E × F → G}
    (h : IsBoundedBilinearMap 𝕜 b) (p : E × F) :
    HasFDerivAt b (h.deriv p) p :=
  h.hasFDerivAt p

example (p : ℝ × ℝ) :
    HasFDerivAt (fun q : ℝ × ℝ => q.1 * q.2)
      ((isBoundedBilinearMap_mul (𝕜 := ℝ) (A := ℝ)).deriv p) p :=
  bilinear_hasFDerivAt isBoundedBilinearMap_mul p
```
:::

::: solution exr:bder-global-inverse
1. @thm:bder-inverse-function ispatının 2. adımındaki gibi, her $x$ için $\lVert D\varphi_y(x) \rVert = \lVert A^{-1}(A - Df(x)) \rVert \le \frac12$ olur. $X$ uzayı dışbükeydir, bu yüzden @thm:bder-mean-value gereğince $\varphi_y$, $\frac12$ sabitiyle bir büzülme dönüşümüdür.
2. $X$ uzayı tamdır, bu yüzden @thm:cmap-banach gereğince her $\varphi_y$ dönüşümünün tek bir sabit noktası vardır, yani $f(x) = y$ denkleminin tek bir çözümü vardır. Böylece $f$ birebir örtendir. İspatın 3. adımı her $x, x'$ için $\lVert x - x' \rVert \le 2\beta \lVert f(x) - f(x') \rVert$ verir, bu yüzden $g$ dönüşümü $2\beta$ sabitiyle Lipschitz'tir.
3. İspatın 5. ve 6. adımları her noktada uygulanır, çünkü @prop:bder-inverse-operators gereğince $Df(x)$ tersinirdir ve $\lVert Df(x)^{-1} \rVert \le 2\beta$ olur.
4. $f(x) = 2x + \sin x$ için $A = 2$ alın, bu durumda $\beta = \frac12$ ve $|f'(x) - 2| = |\cos x| \le 1 = 1/(2\beta)$ olur. Bu yüzden $f$, $\mathbb{R}$'nin birebir örten bir dönüşümüdür. $F(u) = u' + \frac14 \sin u$ için @ex:bder-riccati örneğindeki gibi $\beta \le 2$ olacak şekilde $A u = u'$ alın. @prop:bder-superposition gereğince $DF(u) h - A h = \frac14 \cos(u) h$ olur ve $\lVert \frac14 \cos(u) h \rVert_\infty \le \frac14 \lVert h \rVert_{C^1}$ sağlanır. Yani $\lVert DF(u) - A \rVert \le \frac14 \le 1/(2\beta)$ olur. Dolayısıyla $u' + \frac14 \sin u = c$, $u(0) = 0$ probleminin her $c \in C[0, 1]$ için tek bir çözümü vardır.
:::

::: solution exr:bder-inverse-from-implicit
$Y \times U$ açık kümesi üzerinde $F(y, x) = f(x) - y$ olsun. Bu dönüşüm $C^1$'dir, $F(f(a), a) = 0$ olur ve $D_2 F(f(a), a) = Df(a)$ tersinirdir. @thm:bder-implicit-function, $X$ ve $Y$'nin rolleri değiştirilerek uygulandığında, $f(a)$ noktasını içeren $V_0$ ve $(f(a), a)$ noktasını içeren $W_0$ açık kümelerini ve $g(f(a)) = a$ olan bir $g \colon V_0 \to X$ $C^1$ dönüşümünü verir. $(y, x) \in W_0$ için $f(x) = y$ eşitliği ancak ve ancak $y \in V_0$ ve $x = g(y)$ ise sağlanır.

$V_1 \times U_1 \subseteq W_0$ olacak şekilde $f(a)$ noktasını içeren $V_1$ ve $a$ noktasını içeren $U_1$ açık kümelerini seçin. $V_2 = V_1 \cap V_0 \cap g^{-1}(U_1)$ ve $U_2 = U_1 \cap f^{-1}(V_2)$ olsun. $f$ ve $g$ sürekli olduğundan ikisi de açıktır ve sırasıyla $f(a)$ ve $a$ noktalarını içerir. $y \in V_2$ için $(y, g(y))$ çifti $W_0$ içindedir, bu yüzden $f(g(y)) = y$ olur ve $g(y) \in U_2$ olur. $x \in U_2$ için $(f(x), x)$ çifti $W_0$ içindedir, bu yüzden $x = g(f(x))$ olur. Dolayısıyla $f$, $U_2$ kümesini $V_2$ kümesi üzerine birebir örten biçimde taşır ve tersi $g$'dir. Burada $D_1 F = -I$ ve $D_2 F = Df$ olduğundan @eq:bder-implicit-derivative gereğince $Dg(y) = Df(g(y))^{-1}$ bulunur.
:::

::: solution exr:bder-newton-schulz
1. @eq:bder-inverse-derivative gereğince $Df(B) S = -B^{-1} S B^{-1}$ olur. $Df(B) S = -f(B)$ denklemi $B^{-1} S B^{-1} = B^{-1} - A$ olarak yazılır, yani $S = B - BAB$ ve $N(B) = B + S = 2B - BAB$ olur.
2. $I - A(2 B_k - B_k A B_k) = I - 2 A B_k + (A B_k)^2 = (I - A B_k)^2$.
3. $q = \lVert I - A B_0 \rVert < 1$ olsun. Madde 2 gereğince $\lVert I - A B_k \rVert \le q^{2^k}$ olur. O zaman $B_k - A^{-1} = -A^{-1}(I - A B_k)$ ifadesinin normu en çok $\lVert A^{-1} \rVert q^{2^k} \to 0$ kadardır. Her adım yalnızca operatörlerin çarpımlarını ve toplamlarını kullanır, ters almaz.
:::

::: solution exr:bder-bratu-contraction
1. $v = e^u$ olsun, bu sürekli bir fonksiyondur. $Kv(x) = (1 - x) \int_0^x s v(s) \, ds + x \int_x^1 (1 - s) v(s) \, ds$ yazıp iki kez türev alarak görülebileceği gibi, $Kv$ fonksiyonu $C^2$'dir, $-(Kv)'' = v$ olur ve sınır değerleri sıfırdır.
2. $u \in E$ için $\lVert T u \rVert_\infty \le \frac18 \lVert e^u \rVert_\infty \le e^{0.15}/8 = 0.1452 \le 0.15$ olur. $u, v \in E$ için ortalama değer teoremi $|e^{u(x)} - e^{v(x)}| \le e^{0.15} |u(x) - v(x)|$ verir, bu yüzden $\lVert T u - T v \rVert_\infty \le \frac{e^{0.15}}{8} \lVert u - v \rVert_\infty$ olur.
3. $E$ kümesi Banach uzayı $C[0, 1]$ içinde kapalıdır, bu yüzden @thm:cmap-banach, $E$ içinde tek bir sabit nokta verir. $u(\tfrac12) = 0.1405$ olan ızgara çözümü bununla uyumludur ve kesin çözümün $u(\tfrac12) = 0.140539$ değeri vardır.
4. $G$ çekirdeği negatif değildir ve $u \ge 0$ için $e^u \ge 1$ olur. Bu yüzden $u = K(e^u) \ge K(1) = x(1 - x)/2$ bulunur.
:::

::: solution exr:bder-operator-exp
1. $\sum \lVert A^k \rVert / k! \le \sum \lVert A \rVert^k / k! = e^{\lVert A \rVert}$ olur ve $L(X)$ tamdır (@thm:nsp-bounded-continuous), bu yüzden seri @thm:nsp-absolute-series gereğince yakınsar.
2. $(A + H)^k$ kuvveti, her biri $A$ ya da $H$ olan $k$ çarpanlı $2^k$ çarpımın toplamıdır. $H$ içermeyen çarpımlar $A^k$ verir, bir tane $H$ içerenler $P_k(A) H$ verir, diğerlerinin normu ise $(a + t)^k$ içindeki karşılık gelen terimden büyük değildir. $1/k!$ ağırlıklarıyla $k$ üzerinden toplayınca normu en çok $e^{a + t} - e^a - t e^a$ olan bir kalan bulunur ve bu $o(t)$'dir. $\lVert P_k(A) \rVert \le k a^{k - 1}$ olduğundan $\sum P_k(A)/k!$ serisi $L(L(X))$ içinde yakınsar.
3. $j + m = k - 1$ olan her $A^j H A^m - B^j H B^m$ terimi, her birinde bir $A - B$ çarpanı bulunan $j + m$ terimlik teleskopik bir toplamdır, bu yüzden normu en çok $(k - 1) R^{k - 2} \lVert A - B \rVert \lVert H \rVert$ kadardır. Böyle $k$ terim vardır. Sonuçta $\lVert D\exp(A) - D\exp(B) \rVert \le \sum_k \frac{k(k - 1)}{k!} R^{k - 2} \lVert A - B \rVert = e^R \lVert A - B \rVert$ olur.
4. Madde 2 gereğince $D\exp(0) = P_1(0) = I$ olur ve bu tersinirdir. @thm:bder-inverse-function teoremini $0$ noktasında uygulayın.
5. $AH = HA$ ise $P_k(A) H = k A^{k - 1} H$ olur ve $\sum_{k \ge 1} k A^{k - 1} H / k! = \exp(A) H$ bulunur. $A = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$ ve $H = \begin{pmatrix} 0 & 0 \\ 1 & 0 \end{pmatrix}$ olsun. $A^2 = 0$ olduğundan yalnızca $P_1$, $P_2$ ve $P_3$ katkı verir ve $D\exp(A) H = H + \frac12 (AH + HA) + \frac16 AHA$ olur. Burada $AH + HA = I$ ve $AHA = A$ olduğundan
$$ D\exp(A) H = \begin{pmatrix} \frac12 & \frac16 \\ 1 & \frac12 \end{pmatrix} \ne \begin{pmatrix} 1 & 0 \\ 1 & 0 \end{pmatrix} = (I + A) H = \exp(A) H . $$
:::

::: solution exr:bder-lyusternik-graves
1. $Df$ dönüşümü $a$ noktasında sürekli olduğu için böyle bir $r$ vardır. $\lVert R \rVert > 0$ olduğuna dikkat edin.
2. Yinelemenin tanımına göre $Df(a)(x_{k+1} - x_k) = Df(a) R (y - f(x_k)) = y - f(x_k)$ olur. Bu yüzden
$$ y - f(x_{k+1}) = y - f(x_k) - (f(x_{k+1}) - f(x_k)) = -\big( f(x_{k+1}) - f(x_k) - Df(a)(x_{k+1} - x_k) \big) . $$
$x_k$ ve $x_{k+1}$ noktaları $\bar B(a, r)$ içindeyse, $T = Df(a)$ ile @eq:bder-mean-value gereğince $\lVert y - f(x_{k+1}) \rVert \le \frac{1}{2 \lVert R \rVert} \lVert x_{k+1} - x_k \rVert \le \frac12 \lVert y - f(x_k) \rVert$ olur.
3. $d = \lVert y - f(a) \rVert$ olsun. Tümevarımla $\lVert y - f(x_k) \rVert \le 2^{-k} d$ ve $\lVert x_{k+1} - x_k \rVert \le \lVert R \rVert 2^{-k} d$ olur. Bu yüzden $\lVert x_k - a \rVert \le 2 \lVert R \rVert d < r$ bulunur ve bütün $x_k$ terimleri yuvarın içinde kalır; tümevarım böylece doğrulanır. Dizi Cauchy dizisidir, limiti $x$, $\bar B(a, r)$ içindedir ve süreklilikten $f(x) = \lim f(x_k) = y$ olur.
4. $Df(0) h = -h_3$ olur ve sağ tersi $R s = (0, 0, -s)$ dönüşümüdür. Dolayısıyla $0$ merkezli her yuvarın görüntüsü $0$'ı içeren bir açık aralık içerir; $f(0, 0, -s) = s$ olması da bunu gösterir. Dönüşüm $0$ civarında birebir değildir: $f$, $x_3 = x_1^2 + x_2^2$ yüzeyinin tamamında $0$'dır.
:::

::: solution exr:bder-kantorovich
1. Burada $t < 1/\gamma$ için $q'(t) = \gamma t - 1 < 0$ olur, $q(0) = \eta \ge 0$ ve $t^* \le 1/\gamma$ sağlanır. $0 \le t_k \le t^*$ ve $t_k < 1/\gamma$ olsun. O zaman $q(t_k) \ge 0$ olur, bu yüzden $t_{k+1} \ge t_k$ bulunur. Dışbükeylikten $0 = q(t^*) \ge q(t_k) + q'(t_k)(t^* - t_k)$ olur ve $q'(t_k) < 0$ ile bölmek $t_{k+1} \le t^*$ verir. Böylece $(t_k)$ artandır ve $t^*$ ile sınırlıdır. Limiti $s$ süreklilikten $q(s) = 0$ sağlar ve $s \le t^*$ olduğundan $s = t^*$ bulunur. ($h = \frac12$ için $t_k < 1/\gamma$ sınırı, madde 4 gereğince $t_k < t^*$ olduğundan sağlanır.)
2. $k = 0$ için iki sınır da sağlanır, çünkü $\lVert x_1 - x_0 \rVert = \eta = t_1$ olur. Bunları $k$'ye kadar varsayın. O zaman $\lVert x_{k+1} - x_0 \rVert \le t_{k+1} < t^*$ ve $\lVert Df(x_{k+1}) - Df(x_0) \rVert \le L t_{k+1}$ olur, bu yüzden @prop:bder-inverse-operators gereğince $\lVert Df(x_{k+1})^{-1} \rVert \le \beta/(1 - \gamma t_{k+1})$ olur. $f(x_k) + Df(x_k)(x_{k+1} - x_k) = 0$ olduğundan daha güçlü ortalama değer sınırı $\lVert f(x_{k+1}) \rVert \le \frac12 L (t_{k+1} - t_k)^2$ verir. İkinci dereceden $q$ için aynı Taylor adımı kesindir: $q(t_{k+1}) = \frac12 \gamma (t_{k+1} - t_k)^2$. Böylece
$$ \lVert x_{k+2} - x_{k+1} \rVert \le \frac{\beta}{1 - \gamma t_{k+1}} \cdot \frac{L}{2} (t_{k+1} - t_k)^2 = \frac{q(t_{k+1})}{-q'(t_{k+1})} = t_{k+2} - t_{k+1} . $$
Daha güçlü ortalama değer sınırı için @lem:bder-mean-value-curve lemmasındaki akıl yürütmeyi, $\varphi(t) = f(x + t d) - t Df(x) d$ ve $\psi(t) = \frac12 L t^2 \lVert d \rVert^2$ olmak üzere, $s \le t$ için $\lVert \varphi(s) - \varphi(0) \rVert \le \psi(s) - \psi(0) + \varepsilon s + \varepsilon$ olan $t$ değerlerinin kümesine uygulayın.
3. $\lVert x_{k+1} - x_k \rVert \le t_{k+1} - t_k$ sınırı, $(t_k)$ yakınsadığı için $(x_k)$ dizisini bir Cauchy dizisi yapar. Limiti $p$ için $\lVert p - x_0 \rVert \le t^*$ olur ve $\lVert f(x_{k+1}) \rVert \le \frac12 L (t_{k+1} - t_k)^2 \to 0$ eşitsizliği $f(p) = 0$ verir.
4. $h = \frac12$ için $q(t) = \frac{\gamma}{2} (t - 1/\gamma)^2$ olur ve çift katlı kök $t^* = 1/\gamma$ olur. Bir kare için Newton adımı $t_{k+1} - t^* = \frac12 (t_k - t^*)$ verir, bu yüzden $t^* - t_k = 2^{-k} t^*$ olur.
:::
