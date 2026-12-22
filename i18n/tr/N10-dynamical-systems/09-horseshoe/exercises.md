---
title: Alıştırmalar
source: content/N10-dynamical-systems/09-horseshoe/exercises.md
source_hash: "d8653a06"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:hors-itinerary {level=1}
$p = (0.1, 0.8)$ olsun ve $f$, @def:hors-horseshoe ile verilen at nalı dönüşümü olsun.

1. $f(p)$, $f^2(p)$, $f^3(p)$ ve $f^{-1}(p)$ noktalarını hesaplayın ve $f^{-1}(p)$ noktasının $S$ içinde bir ters görüntüsü olmadığını gösterin.
2. @fig:hors-opening içindeki dört kutudan hangisi $p$ noktasını içerir? $f^k(p)$ noktasının ziyaret ettiği şeritlerin $s_{-1}$, $s_0$, $s_1$, $s_2$ ve $s_3$ sembollerini verin.
3. $p$ noktasının ileri yörüngesinin sonsuza kadar $S$ içinde kaldığını ve $f^k(p)$ noktasının $(\frac{3}{10}, \frac{9}{10})$ noktasından geçen $2$ periyotlu yörüngeye yaklaştığını gösterin.
:::

::: exercise exr:hors-henon-inverse {level=1}
1. @eq:hors-henon eşitliğindeki $H^{-1}$ dönüşümünün, $H$ dönüşümünün tersi olduğunu her iki yönde bileşke alarak kontrol edin.
2. $L(x, y) = (ax, ay/b)$ ve @eq:hors-henon-f eşitliğindeki $F$ için $L \circ H = F \circ L$ olduğunu ve $L \circ H^{-1} = F^{-1} \circ L$ olduğunu kontrol edin.
3. $a = 1.4$ ve $b = 0.3$ için $H(0, 0)$, $H^2(0, 0)$ ve $H^{-1}(0, 0)$ noktalarını hesaplayın.
:::

::: exercise exr:hors-henon-fixed {level=1}
1. $H$ dönüşümünün sabit noktalarının, $a x^2 + (1 - b) x - 1 = 0$ koşulunu sağlayan $(x, bx)$ noktaları olduğunu ve $a \ne 0$ için bu noktaların ancak ve ancak $4a \ge -(1 - b)^2$ ise var olduğunu gösterin.
2. Bu noktaları $a = 1.4$ ve $b = 0.3$ için hesaplayın ve @ex:hgr-henon ile karşılaştırın.
3. $F$ dönüşümünün sabit noktalarının, $u^2 + (1 - b) u - a = 0$ koşulunu sağlayan $(u, u)$ noktaları olduğunu gösterin ve bunları $a = 5$ ve $b = 0.3$ için hesaplayın.
:::

::: exercise exr:hors-period-two {level=2}
1. At nalı üzerinde $f^2(p) = p$ koşulunu sağlayan noktaları ve kodlarını bulun.
2. Kaç noktada $f^4(p) = p$ olur, bunların kaçının asal periyodu $4$'tür ve bunlar kaç yörünge oluşturur?
3. Kodu $0001$ bloğunu tekrarlayan noktayı @ex:hors-period-three içindeki yöntemle bulun.
:::

::: exercise exr:hors-linear-dimension {level=2}
At nalını $4$ katına uzatacak ve beşte birine büzecek biçimde değiştirin: $V_0 = [0, \frac14] \times [0, 1]$, $V_1 = [\frac34, 1] \times [0, 1]$ olsun ve $f(x, y)$, $V_0$ üzerinde $(4x, \frac15 y)$, $V_1$ üzerinde $(4 - 4x, 1 - \frac15 y)$ olsun.

1. $\Lambda = C' \times C''$ olduğunu gösterin. Burada $C'$, dıştaki dörtte birleri tutarak oluşturulan Cantor kümesi, $C''$ ise dıştaki beşte birleri tutarak oluşturulan Cantor kümesidir.
2. Kendisinin $r$ ile ölçeklenmiş $2$ kopyasından oluşan bir Cantor kümesinin benzerlik boyutu $\log 2 / \log(1/r)$ değeridir. Bunu $C'$ ve $C''$ için ve toplamları için hesaplayın.
3. $f$ dönüşümünün $\Lambda$ üzerinde hâlâ iki yönlü kaydırmaya eşlenik olduğunu gösterin.
:::

::: exercise exr:hors-cat-cones {level=2}
$A$ kedi dönüşümünün matrisi olsun ve $F_k$ Fibonacci sayıları olsun: $F_0 = 0$, $F_1 = 1$.

1. $A^n$ matrisinin satırlarının $(F_{2n+1}, F_{2n})$ ve $(F_{2n}, F_{2n-1})$ olduğunu ve $C$ kadranı için $A^n C$ kümesinin kenarlarının eğimlerinin $S = (\sqrt5 - 1)/2$ değerine yakınsadığını gösterin.
2. $\lvert v_1 \rvert + \lvert v_2 \rvert$ normuyla, $\{ v_1, v_2 \ge 0 \}$ kadranındaki $v$ için $\lVert A v \rVert \ge 2 \lVert v \rVert$ olduğunu ve $A^{-1}$ dönüşümünün $\{ v_1 \ge 0 \ge v_2 \}$ kadranını kendi içine, $\lVert A^{-1} v \rVert \ge 2 \lVert v \rVert$ koşuluyla gönderdiğini gösterin.
3. 2\. maddenin, kedi dönüşümü için @prop:hors-cones gibi bir değişmez koni testini nasıl verdiğini açıklayın.
:::

::: exercise exr:hors-jacobian {level=2}
1. Her noktada $\det DH(x, y) = -b$ olduğunu ve $\det DF = -b$ olduğunu gösterin.
2. @fig:hors-henon-attractor içindeki Hénon dörtgeni $Q$'nun alanını ayakkabı bağı formülüyle ve $H^5(Q)$ kümesinin alanını hesaplayın.
3. Küçük bir karenin köşelerini izleyerek $H$ dönüşümünün $b > 0$ için yönlendirmeyi neden tersine çevirdiğini açıklayın.
:::

::: exercise exr:hors-henon-period-two {level=2}
1. $F$ dönüşümünün asal periyodu $2$ olan bir yörüngesinin ancak ve ancak $4a > 3(1 - b)^2$ ise var olduğunu ve bu durumda $u_0 + u_1 = 1 - b$ ve $u_0 u_1 = (1 - b)^2 - a$ olduğunu gösterin.
2. Yörüngeyi $a = 5$ ve $b = 0.3$ için hesaplayın ve Kısım 9.5 içindeki @alg:hors-periodic algoritmasının çıktısıyla karşılaştırın.
3. $H$ dönüşümünün $2$ periyotlu yörüngesini $a = 1.4$ ve $b = 0.3$ için hesaplayın ve periyodunun $2$ olduğunu kontrol edin.
:::

::: exercise exr:hors-henon-expansive {level=2}
1. $a$ değeri @eq:hors-threshold koşulunu sağlasın. $F$ dönüşümünün $\Lambda_F$ üzerinde, maksimum normunda her $c < 2m$ sabitiyle ekspansif olduğunu gösterin.
2. $2m$ değerini $a = 5$, $b = 0.3$ için ve $a = 10$, $b = 0.3$ için hesaplayın.
3. $2R$ değerinden büyük bir sabit neden mümkün değildir?
:::

::: exercise exr:hors-model {level=2}
Kısım 9.6 içindeki modeli $\kappa = 2$, $\delta = 0.2$ ve $N = 1$ ile alın.

1. En küçük $n$ değerini, sonra $M$, $D_0$, $D_1$, $F(D_0)$ ve $F(D_1)$ değerlerini bulun.
2. $F$ dönüşümünün $D_1$ içindeki sabit noktasını ve $f$ altındaki yörüngesini bulun. Periyodu nedir?
3. $F$ dönüşümünün, yörüngesi $D_0$ ve $D_1$ kümelerini ziyaret eden $2$ periyotlu noktasını bulun.
:::

::: exercise exr:hors-compute {level=2 compute=true}
`horseshoe` paketinin `Orbit`, `Periodic` ve `Boxes` fonksiyonlarını (@alg:hors-periodic, @alg:hors-henon) $a = 5$ ve $b = 0.3$ ile kullanın.

1. Kodları $0011$, $0111$ ve $0001$ olan yörüngeleri ve bunların artıklarını hesaplayın.
2. $n \le 12$ için $F^n(z) = z$ koşulunu sağlayan noktaları sayın ve $2^n$ ile karşılaştırın. Bunu $b = -0.3$ ve $n \le 4$ için tekrarlayın.
3. `Boxes` fonksiyonunu $0.01$ toleransıyla $n = 1, 2, 3$ için çalıştırın ve kutuları ve farklı kodları sayın. `Orbit` fonksiyonu $a = 4$ için ne bildirir?
:::

::: exercise exr:hors-lean {level=2 lean=true}
Lean'de Hénon dönüşümünü ve @eq:hors-henon eşitliğindeki dönüşümü, `a b : ℝ` parametreleriyle `ℝ × ℝ → ℝ × ℝ` fonksiyonları olarak tanımlayın. `b ≠ 0` için her birinin diğerinin hem sol hem sağ tersi olduğunu ispatlayın. Çifti `Prod.mk.injEq` ile ayırın ve her koordinatı `field_simp` ve `ring` ile bitirin.
:::

::: exercise exr:hors-two-branches {level=3}
$I = [c, d]$ olsun ve $I_0, I_1 \subset I$ ayrık kapalı aralıklar olsun. $g_i$, $I_i$ aralığını $I$ üzerine gönderen, eğiminin mutlak değeri en az $\kappa > 1$ olan afin dönüşümler olsun.

1. $g = g_0 \cup g_1$ altında yörüngeleri $I_0 \cup I_1$ içinde kalan $I$ noktalarının $K$ kümesinin kompakt olduğunu ve iç noktası olmadığını gösterin.
2. @lem:hors-tent-itinerary lemmasının benzerini ispatlayın: güzergâh, $K$ kümesinden $\Sigma_2$ üzerine bir homeomorfizmadır.
3. Bunun modelde @thm:hors-smale-birkhoff ispatını nasıl tamamladığını açıklayın.
:::

::: exercise exr:hors-cones {level=3}
@prop:hors-cones ispatını tamamlayın: (S) koşulundan $E^s_p \subset C^s$ kümesini oluşturun, bunun $Df(p) E^s_p = E^s_{f(p)}$ koşulunu sağlayan bir doğru olduğunu gösterin ve $v \in E^s_p$ için $\lVert Df^n(p) v \rVert \le \mu^{-n} \lVert v \rVert$ eşitsizliğini ispatlayın.
:::

::: exercise exr:hors-henon-bound {level=3}
$a$ değeri @eq:hors-threshold koşulunu sağlasın ve $u$ ile $u'$, $\Lambda_F$ içinde kodları $s$ ve $s'$ olan, $\lvert k \rvert \le n$ yerlerinde birbirine uyan yörüngeler olsun.

1. $e_k = \lvert u_k - u'_k \rvert$ değerinin her $k$ için $e_k \le 2R$ ve $\lvert k \rvert \le n$ için $e_k \le \theta \max(e_{k-1}, e_{k+1})$ koşullarını sağladığını gösterin.
2. $\lvert k \rvert \le n$ için $e_k \le 2R \theta^{n + 1 - \lvert k \rvert}$ eşitsizliğini ve $(u_0, u_{-1})$ ile $(u'_0, u'_{-1})$ noktaları arasındaki uzaklığın en çok $2R\theta^n$ olduğunu çıkarın.
3. 2\. maddeyi kullanarak @thm:hors-henon içindeki $h$ kodunun tersinin sürekli olduğunu doğrudan gösterin ve kodlarının $s_{-n}, \ldots, s_{n-1}$ sembolleri verilmiş olan $\Lambda_F$ noktaları kümesinin çapını sınırlayın.
:::

::: exercise exr:hors-hyperbolic-limit {level=3}
@prop:hors-cones önermesinin varsayımları altında, $v \ne 0$ olan her $v \in C^u$ için $Df^n(f^{-n}(p)) v$ vektöründen geçen doğruların, $n \to \infty$ iken geometrik bir hızla $E^u_p$ doğrusuna yakınsadığını gösterin. Bunu kullanarak, @thm:hors-hyperbolic teoreminin 2. maddesini kullanmadan $E^u_p$ doğrusunun $p$ noktasına sürekli olarak bağlı olduğunu gösterin.
:::

::: exercise exr:hors-smale-source {level=4 source=smale1965}
Smale'in, çok sayıda periyodik noktası olan difeomorfizmalar hakkındaki makalesini okuyun. Onun at nalını @def:hors-horseshoe ile karşılaştırın. Bir kaydırmaya eşlenikliği nasıl elde ediyor ve transversal bir homoklinik noktası olan bir difeomorfizmanın periyodik noktaları hakkında ne çıkarıyor?
:::

::: exercise exr:hors-henon-source {level=4 source=henon1976}
Hénon'un adını taşıyan dönüşüm hakkındaki makalesini okuyun. Onun dönüşümünü @eq:hors-henon ile, parametrelerini de @fig:hors-henon-attractor içindeki parametrelerle karşılaştırın. Kısa bir programla onun dörtgeninin kendi içine gönderildiğini kontrol edin ve çekiciyi büyüttüğünde ne gördüğünü anlatın.
:::
