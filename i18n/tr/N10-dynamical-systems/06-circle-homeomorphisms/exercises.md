---
title: Alıştırmalar
source: content/N10-dynamical-systems/06-circle-homeomorphisms/exercises.md
source_hash: "04ab97bc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:rotn-rotation-of-rotation {level=1}
$0 < \varepsilon \le 1/(8\pi)$ ve $F(x) = x + \frac14 + \varepsilon \sin 8\pi x$ olsun.

1. $F$'nin bir çember homeomorfizması $f$'nin yükseltmesi olduğunu ve $F(x + \frac14) = F(x) + \frac14$ olduğunu gösterin.
2. $0$'ın yörüngesini hesaplayın ve $\rho(F) = \frac14$ olduğunu gösterin.
3. $\frac{1}{16}$ noktasının $f$'nin periyodik noktası olmadığını gösterin. Buradan, iki dönüşümün dönme sayısı aynı olsa da $f$'nin $R_{1/4}$ dönmesine eşlenik olmadığını çıkarın.
:::

::: exercise exr:rotn-sine-lift {level=1}
$F(x) = x + 0.1 \sin 2\pi x$ olsun.

1. $F$'nin bir çember homeomorfizması $f$'nin yükseltmesi olduğunu gösterin ve $f$'nin $[0, 1)$ içindeki sabit noktalarını bulun.
2. Sabit noktalarda $F'$ değerini hesaplayın ve hangi sabit noktanın çektiğine, hangisinin ittiğine karar verin.
3. $\rho(F)$'yi bulun ve @prop:rotn-rational-limit ile uyumlu olarak her $x$ için $\omega(x)$'i betimleyin.
:::

::: exercise exr:rotn-fixed-point {level=1}
$F$, bir çember homeomorfizmasının yükseltmesi olsun.

1. $\min_x (F(x) - x) \le \rho(F) \le \max_x (F(x) - x)$ olduğunu gösterin.
2. Her $x$ için $F(x) > x$ ise $\rho(F) > 0$ olduğunu gösterin. (İpucu: $F(x) - x$ fonksiyonunun periyodu $1$'dir.)
3. 2\. maddeden ve ara değer teoreminden (@thm:intermediate-value) $\rho(F) = 0$ ise $F$'nin bir sabit noktası olduğunu çıkarın. Bu, @thm:rotn-rational teoreminin $p/q = 0/1$ durumudur.
:::

::: exercise exr:rotn-arnold-half {level=2}
$F_{\omega, K}$, $0 \le K \le 1$ için @eq:rotn-arnold ile verilen Arnold ailesi olsun.

1. $F_{1/2, K}(0) = \frac12$ ve $F_{1/2, K}(\frac12) = 1$ olduğunu gösterin ve $\rho(F_{1/2, K}) = \frac12$ olduğunu çıkarın.
2. $S(x) = -x$ olsun. $S \circ F_{\omega, K} \circ S = F_{-\omega, K}$ olduğunu gösterin ve $\rho(F_{-\omega, K}) = -\rho(F_{\omega, K})$ ile $\rho(F_{1 - \omega, K}) = 1 - \rho(F_{\omega, K})$ olduğunu çıkarın.
3. $T_{1/2}$ dilinin $\omega = \frac12$ doğrusuna göre simetrik olduğunu ve $T_{2/3}$ dilinin $T_{1/3}$ dilinin ayna görüntüsü olduğunu çıkarın.
:::

::: exercise exr:rotn-rotations-conjugate {level=2}
1. $S(x) = -x$ olsun. $S \circ R_\alpha \circ S^{-1} = R_{-\alpha}$ olduğunu gösterin.
2. $h$, derecesi $-1$ olan bir çember homeomorfizması, $f$ de bir çember homeomorfizması olsun. $h \circ f \circ h^{-1}$'in dönme sayısı $-\rho(f)$ olan bir çember homeomorfizması olduğunu gösterin. (İpucu: $h = (h \circ S) \circ S$ yazın.)
3. $R_\alpha$ ve $R_\beta$ dönmelerinin ancak ve ancak $\beta \equiv \alpha$ ya da $\beta \equiv -\alpha \pmod 1$ ise çemberin bir homeomorfizmasıyla eşlenik olduğunu çıkarın.
:::

::: exercise exr:rotn-tongue-half {level=2}
$k = K/2\pi$ ve $\omega = \frac12 + \delta$ olsun, $F = F_{\omega, K}$ da @eq:rotn-arnold ile verilen Arnold dönüşümü olsun.

1. $a = 2\pi x$ ile $F^2(x) - x - 1 = 2\delta + k \sin a - k \sin(a + 2\pi\delta + 2\pi k \sin a)$ olduğunu gösterin.
2. $\delta$ ve $k$ cinsinden ikinci mertebeye kadar seriye açın ve üçüncü mertebeden terimler farkıyla $F^2(x) - x - 1 = 2\delta - 2\pi k \delta \cos a - \pi k^2 \sin 2a$ olduğunu gösterin.
3. @eq:rotn-locked ifadesinden, $\frac12$ basamağının genişliğinin $K$'nin üçüncü mertebeden terimleri farkıyla $K^2/4\pi$ olduğunu çıkarın. Bunu, @alg:rotn-tongue ile $K = \frac12$ için bulunan $0.0195$ genişliğiyle karşılaştırın.
:::

::: exercise exr:rotn-composition {level=2}
$F$ ve $G$, çember homeomorfizmalarının yükseltmeleri olsun.

1. $F \circ G = G \circ F$ olsun. $\rho(F \circ G) = \rho(F) + \rho(G)$ olduğunu gösterin. (İpucu: $(F \circ G)^n = F^n \circ G^n$ ve @eq:rotn-error ifadesini iki kez kullanın.)
2. $F(x) = x + 0.15 (1 - \cos 2\pi x)$ ve $G(x) = x + 0.15 (1 + \cos 2\pi x)$ olsun. İkisinin de dönme sayısı $0$ olan çember homeomorfizmalarının yükseltmesi olduğunu ve $\rho(F \circ G) > 0$ olduğunu gösterin.
3. 2\. maddedeki $F$ ve $G$ değişmeli midir?
:::

::: exercise exr:rotn-pruefer-zeros {level=2}
$p > 0$ olsun, $Q$ periyodu $T > 0$ olan sürekli bir fonksiyon olsun ve $F$, @sec:rotn-homeomorphisms kısmındaki $(p y')' + Q y = 0$ denkleminin Prüfer dönüşümü olsun.

1. $N(t)$, $y \ne 0$ çözümünün $(0, t]$ içindeki sıfırlarının sayısı olsun. $n \to \infty$ için $N(nT)/n \to \rho(F)$ olduğunu ve limitin bütün çözümler için aynı olduğunu gösterin.
2. $p = 1$ ve $Q = c^2$ pozitif bir sabit iken $\sin(ct)$'nin sıfırlarından $\rho(F)$'yi bulun.
3. $Q \le 0$ iken $\rho(F) = 0$ olduğunu gösterin. (İpucu: $(p y')' = -Q y$ ifadesinden $y \ne 0$ çözümünün en çok bir sıfırı olduğunu gösterin.)
:::

::: exercise exr:rotn-three-gaps {level=2}
$\rho = \sqrt2 - 1 = [0; 2, 2, 2, \ldots]$ olsun, yakınsayanların paydaları $1, 2, 5, 12, \ldots$ olsun.

1. $\| \rho \|$, $\| 2\rho \|$ ve $\| 5\rho \|$ değerlerini dört basamağa kadar hesaplayın.
2. $2 \le N \le 7$ için, $j\rho \bmod 1$, $0 \le j < N$ noktalarının kestiği yayların uzunluklarını sıralayın. @prop:rotn-three-distance önermesini kontrol edin ve en kısa uzunluğun $q_k < N$ olan en büyük $q_k$ için $\| q\rho \|$ olduğunu kontrol edin.
3. $0.2426 = \| \rho \| - \| 2\rho \|$ ve $\| 5\rho \| = \| \rho \| - 2 \| 2\rho \|$ olduğunu gösterin. İkinci özdeşliği $q_2 = 2q_1 + q_0$ indirgeme bağıntısı ve @prop:rotn-closest-returns önermesindeki $q_k \rho - p_k$ işaretleriyle açıklayın.
:::

::: exercise exr:rotn-inverse {level=2}
$f$, yükseltmesi $F$ olan bir çember homeomorfizması olsun.

1. $F^{-1}$'in $f^{-1}$'in yükseltmesi olduğunu ve $\rho(F^{-1}) = -\rho(F)$ olduğunu gösterin.
2. Her $k \ge 1$ için $\rho(F^{-k}) = -k \rho(F)$ olduğunu ve çember üzerinde $\rho(f^{-1}) = -\rho(f)$ olduğunu gösterin.
3. $f$ ile $f^{-1}$'in aynı periyodik noktalara sahip olduğunu gösterin ve bunun @thm:rotn-rational ile uyumlu olduğunu kontrol edin.
:::

::: exercise exr:rotn-staircase-compute {level=2 compute=true}
`rotation` paketinin `Tongue` fonksiyonunu kullanın (@alg:rotn-tongue).

1. $(0, 1)$ aralığındaki $q \le 8$ olan her $p/q$ kesri için $K = 1$ iken $p/q$ basamağının genişliğini hesaplayın ve $[0, 1]$ içinde kalan $0$ ve $1$ basamaklarını ekleyin, her birinin genişliği $K/2\pi$'dir. $q \le 5$ olan basamaklar $[0, 1]$'in hangi kesrini doldurur, $q \le 8$ olanlar hangi kesrini doldurur?
2. Aynısını $K = \frac12$ için tekrarlayın.
3. $q$ büyüdükçe iki toplamı, @sec:rotn-staircase kısmında anılan Świątek ve Arnold sonuçlarıyla karşılaştırın.
:::

::: exercise exr:rotn-lean {level=2 lean=true}
Mathlib, derecesi $1$ olan bir çember dönüşümünün yükseltmesini `CircleDeg1Lift` tipiyle, öteleme sayısını `CircleDeg1Lift.translationNumber` ile, $\alpha$ kadar ötelemeyi de `CircleDeg1Lift.translate (Multiplicative.ofAdd α)` ile gösterir. $\alpha$ kadar ötelemenin öteleme sayısının $\alpha$ olduğunu ve $n$-inci kuvvetinin öteleme sayısının $n\alpha$ olduğunu Lean'de ispatlayın. Ayrıca onun tersinir bir yükseltmeyle eşleniğinin öteleme sayısının $\alpha$ olduğunu ispatlayın.
:::

::: exercise exr:rotn-semiconjugate-rho {level=3}
$F$ ve $G$, çember homeomorfizmalarının yükseltmeleri olsun ve $H \colon \mathbb{R} \to \mathbb{R}$, $H(x + 1) = H(x) + 1$ ve $H \circ F = G \circ H$ koşullarını sağlayan sürekli ve azalmayan bir fonksiyon olsun.

1. Her $x$ için $|H(x) - x - H(0)| < 1$ olduğunu gösterin.
2. $\rho(F) = \rho(G)$ olduğunu gösterin. Bu, @prop:rotn-denjoy-example ispatının, yalnızca monoton bir dönüşüm için @prop:rotn-conjugacy önermesini kullanan adımıdır.
3. $H$ sürekli ve $H(x + 1) = H(x) + 1$ ise ama monoton değilse sonuç doğru mudur?
:::

::: exercise exr:rotn-rational-alternate {level=3}
$f$, $\rho(f) = p/q$ (en sade biçimde) olan $C^1$ bir çember difeomorfizması olsun. $f$'nin sonlu sayıda periyodik noktası olsun ve bunların her birinde $(f^q)'(x) \ne 1$ olsun.

1. $(f^q)'$ türevinin bir periyodik yörüngenin bütün noktalarında aynı değeri aldığını gösterin.
2. $\rho(F) = p/q$ olan yükseltme $F$ için $g(x) = F^q(x) - x - p$ olsun. $g$'nin $[0, 1)$ içindeki sıfırlarının periyodik noktalar olduğunu ve $g'$ türevinin işaretinin bir sıfırdan sonrakine geçerken değiştiğini gösterin.
3. $f$'nin çeken ve iten periyodik yörüngelerinin çember üzerinde sırayla art arda geldiğini ve her türden eşit sayıda olduğunu çıkarın. Bunu @fig:rotn-periodic içindeki resimde kontrol edin.
:::

::: exercise exr:rotn-order {level=3}
@prop:rotn-order önermesinin rasyonel durumunu ispatlayın. $\rho(F) = p/q$ (en sade biçimde) olsun ve $F^q(x) = x + p$ olsun.

1. Her $n$ için $F^{n + q}(x) = F^n(x) + p$ olduğunu gösterin. Böylece her $F^n(x) + m$ noktası, $0 \le j < q$ olan bir $F^j(x) + m'$ noktasına eşittir.
2. $y = F^{j}(x)$, $0 < k < q$ ve $m \in \mathbb{Z}$ olsun. $F^k(y) \ne y + m$ olduğunu gösterin. $F^k(y) < y + m$ ise $F^{qk}(y) < y + qm$ olduğunu gösterin ve $kp < qm$ olduğunu çıkarın. Aynı biçimde $F^k(y) > y + m$ ise $kp > qm$ olduğunu gösterin.
3. @eq:rotn-order ifadesini $<$ yerine $\le$ ile çıkarın. $x_j = \pi(F^j(x))$, $0 \le j < q$ noktalarının çember üzerinde $jp/q \bmod 1$ noktalarının dairesel sırasıyla durduğunu çıkarın.
:::

::: exercise exr:rotn-poincare-limit {level=3}
$f$, dönme sayısı $\rho$ irrasyonel olan bir çember homeomorfizması olsun ve $h$, @thm:rotn-poincare teoremindeki yarı eşleniklik olsun. $E$, yay olan $h^{-1}(t)$ liflerinin içlerinin birleşimi olsun ve $\Omega$ onun tümleyeni olsun.

1. $f(E) = E$ olduğunu ve $E$'nin sayılabilir sayıda gezgin aralığın birleşimi olduğunu gösterin.
2. $x \in \mathbb{S}$ ve $y \in \Omega$ olsun. $y \in \omega(x)$ olduğunu gösterin. (İpucu: $h$, $y$ çevresindeki hiçbir açık $U$ yayı üzerinde sabit değildir, bu yüzden $h(U)$ bir açık yay içerir ve $h(x)$'in $R_\rho$ altındaki ileri yörüngesi yoğundur.)
3. $\omega(x) \subseteq \Omega$ olduğunu gösterin. Böylece her $x$ için $\omega(x) = \Omega$ olur.
4. $\Omega$'nın kapalı olduğunu, yalıtılmış noktası bulunmadığını ve ya bütün çember olduğunu ya da içinin boş olduğunu gösterin.
:::

::: exercise exr:rotn-denjoy-source {level=4 source=denjoy1932}
Denjoy'nın simit üzerindeki diferansiyel denklemlerle tanımlanan eğrilere dair makalesi [@denjoy1932] hem teoremini hem de örneğini içerir.

1. Denjoy'nın dönüş dönüşümünün gezgin aralığı olmadığını ispatladığı, türev üzerindeki koşulu bulun. Bunu @thm:rotn-denjoy hipoteziyle karşılaştırın.
2. Denjoy'nın gezgin aralığı olan bir $C^1$ örneği kurduğu yeri bulun. Araya eklenen yayların uzunluklarını nasıl seçiyor ve türevi nasıl sürekli yapıyor?
3. Denjoy, çember dönüşümüyle değil, simit üzerindeki akışla çalışır. İntegral eğrileri hakkındaki ifadelerinden birini, dönüş dönüşümünün yörüngeleri hakkında bir ifadeye çevirin.
:::

::: exercise exr:rotn-arnold-source {level=4 source=arnold1961}
Arnold'un küçük paydalar ve çemberin kendi üzerine dönüşümleri hakkındaki makalesi [@arnold1961], $x \mapsto x + \omega + \varepsilon \sin 2\pi x$ ailesini ve bir dönmeye analitik eşleniklik konusunu inceler.

1. Parametre düzleminde dönme sayısının rasyonel olduğu bölgelerin çizimini bulun. Arnold bunların $\varepsilon = 0$ yakınındaki biçimi hakkında ne söylüyor?
2. Bir dönmeye yakın analitik bir dönüşümün ona analitik olarak eşlenik olduğunu ispatladığı, dönme sayısı üzerindeki koşulu bulun. Bunu @sec:rotn-link-t1 kısmındaki sürekli kesirlerle ilişkilendirin.
3. Arnold ayrıca küçük $\varepsilon$ için “çoğu” $\omega$'nın irrasyonel dönme sayısı verdiğini ispatlar. “Çoğu” hangi anlamdadır?
:::
