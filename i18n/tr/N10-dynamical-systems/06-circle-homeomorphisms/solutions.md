---
title: Çözümler
source: content/N10-dynamical-systems/06-circle-homeomorphisms/solutions.md
source_hash: "c4271afc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:rotn-homeomorphisms
1. Yalnızca ikincisi. $x + \frac12 \sin 2\pi x$ ifadesinin türevi $1 + \pi \cos 2\pi x$ olur ve bu, $x = \frac12$ noktasında $1 - \pi < 0$ değerini alır, bu yüzden dönüşüm artan değildir. $x + \frac{1}{2\pi} \cos 2\pi x$ ifadesinin türevi $1 - \sin 2\pi x \ge 0$ olur ve sıfırları yalnızca $\frac14 + k$ noktalarındadır, bu yüzden dönüşüm artandır ve $1$ kadar ötelemeyle değişmelidir. $2x$ dönüşümünün derecesi $2$'dir.
2. $F(2) = F(0) + 2 = 2.3$ ve $F(1) = F(0) + 1 = 1.3$ olduğundan $F^{-1}(1.3) = 1$.
3. $F_{\omega, 1}(0) = \omega$ olduğundan ancak ve ancak $\omega$ bir tam sayıysa $f_{\omega, 1}(0) = 0$ olur.
:::

::: answer chk:rotn-rotation-number
1. $F^n(x) - x = 3.25 n$ olduğundan $\rho(F) = 3.25$ olur ve çember dönüşümünün dönme sayısı $\frac14$'tür.
2. @eq:rotn-error ve $x = 0$ ile $|41.7 - 100 \rho(F)| < 1$ olur, yani $0.407 < \rho(F) < 0.427$.
3. $(F^k)^n(x) - x = F^{kn}(x) - x$ olduğundan $\big( (F^k)^n(x) - x \big)/n = k \cdot \big( F^{kn}(x) - x \big)/(kn)$ olur ve bu ifade $k \rho(F)$'ye yakınsar.
:::

::: answer chk:rotn-rational
1. @thm:rotn-rational gereğince en sade biçimde $p/6$ olur, yani $1$ modülünde $\frac16$ ya da $\frac56$.
2. Hayır. Bir sabit nokta $\rho = 0 = 0/1$ verir ve o zaman her periyodik noktanın asal periyodu $1$'dir.
3. $x_j$ noktası, dönme için $3j/7 \bmod 1$ değerinin bulunduğu yerdedir. $0$'ı izleyen nokta $\frac17$'dir ve $3j \equiv 1 \pmod 7$ denkleminden $j = 5$ bulunur. Yani $x_0$'ı $x_5$ izler.
:::

::: answer chk:rotn-irrational
1. Hayır. $\sqrt2 - 1$ sayısı irrasyonel bir sayıdır ve @thm:rotn-rational gereğince böyle bir dönüşümün periyodik noktası yoktur.
2. $h \circ f = R_\rho \circ h$ olacak biçimde bir eşleniklik $h$, $x$'in yörüngesini $h(x)$'in yörüngesinin üzerine gönderir ve bu yörünge @thm:orb-irrational-rotation gereğince yoğundur. $h^{-1}$ homeomorfizması yoğun bir kümeyi yoğun bir kümenin üzerine gönderir.
3. @thm:rotn-poincare gereğince $\omega(x) = \Omega$ olur. Bu küme, $I_n$ yayları çıkarılınca kalan Cantor kümesidir. $x$ noktasının kendisi bu kümede değildir.
:::

::: answer chk:rotn-denjoy
1. $F'(x) = 1 + \frac12 \cos 2\pi x$ ifadesi $x = 0$ noktasında $\frac32$ değerinden $x = \frac12$ noktasında $\frac12$ değerine düşer ve tekrar $\frac32$ değerine çıkar. Böylece $\log F'$ ifadesi $\log 3$ kadar düşer ve $\log 3$ kadar çıkar, yani $V = 2 \log 3 = 2.197$.
2. Bu örneğin bir gezgin aralığı vardır, bu yüzden teorem gereğince $\log f'$ sınırlı değişimli olamaz. Özellikle $C^1$ sürümü bile $C^2$ değildir. Afin sürüm, $I_n$ yaylarının uçlarında türevlenebilir bile değildir.
3. Hayır. Bu bir homeomorfizmadır ama $F_{\omega, 1}'(\frac12) = 0$ olduğundan tersi $f(\frac12)$ noktasında türevlenemez.
:::

::: answer chk:rotn-staircase
1. $F(x) - x = \omega + \frac{1}{4\pi} \sin 2\pi x$ yer değiştirmesi $[\omega - \frac{1}{4\pi}, \omega + \frac{1}{4\pi}]$ aralığındaki bütün değerleri alır. Dolayısıyla ancak ve ancak bu aralık bir tam sayı içeriyorsa, yani $\omega$ ile bir tam sayı arasındaki uzaklık en çok $1/4\pi = 0.0796$ ise $f$'nin bir sabit noktası vardır: $\omega \in [0, 0.0796] \cup [0.9204, 1)$.
2. $K = 0$ için $\rho(\omega) = \omega$ kesin artandır, bu yüzden hiçbir aralıkta sabit değildir.
3. $F_{\omega + 1, 1} = F_{\omega, 1} + 1$ olduğundan $\rho(\omega + 1) = \rho(\omega) + 1$ olur. $\frac32$ değeri $[1.4630, 1.5370]$ aralığında alınır.
:::

::: answer chk:rotn-link-t1
1. $a_1 = 1$, $a_2 = 2$, $a_3 = 1$, $a_4 = 2$, $a_5 = 1$ kısmi bölümleri $q_1 = 1$, $q_2 = 3$, $q_3 = 4$, $q_4 = 11$ ve $q_5 = 15$ değerlerini verir. Böylece ilk beş en yakın dönüş zamanı $1, 3, 4, 11, 15$ olur ve $\| q\rho \|$ değerleri $0.268$, $0.196$, $0.072$, $0.053$ ve $0.019$'dur.
2. $(x_0 + t, y_0 + 2t/5)$ yörüngesi başlangıcına ilk kez $t = 5$ anında döner. Yani $x$ yönünde $5$ kez, $y$ yönünde iki kez dolanır.
3. Bir: üç yayın hepsinin uzunluğu $\frac13$'tür.
:::

## Alıştırmalar

::: solution exr:rotn-rotation-of-rotation
1. $F'(x) = 1 + 8\pi\varepsilon \cos 8\pi x \ge 1 - 8\pi\varepsilon \ge 0$ olur ve $[0, 1]$ aralığında en çok sonlu sayıda sıfırı vardır, bu yüzden $F$ artandır ve $F(x + 1) = F(x) + 1$. @lem:rotn-lift gereğince $F$ bir çember homeomorfizmasının yükseltmesidir. $\sin(8\pi x + 2\pi) = \sin 8\pi x$ olduğundan $F(x + \frac14) = x + \frac12 + \varepsilon \sin 8\pi x = F(x) + \frac14$ olur.
2. $F(0) = \frac14$ ve birinci maddeden $F(\frac14) = \frac12$, $F(\frac12) = \frac34$ ve $F(\frac34) = 1$ bulunur. Böylece $F^4(0) = 1$, $F^{4n}(0) = n$ ve $\rho(F) = \frac14$ olur.
3. $G(x) = F(x) - \frac14 = x + \varepsilon \sin 8\pi x$ olsun. Birinci maddeden $F$, $G$'nin ardından $\frac14$ kadar öteleme uygulanmış hâlidir ve bu öteleme $G$ ile değişmelidir, bu yüzden $F^4(x) = G^4(x) + 1$ olur. $G$ dönüşümü $0$ ve $\frac18$ noktalarını sabit tutar, artandır ve $(0, \frac18)$ aralığında $G(x) > x$ sağlar. Dolayısıyla bu aralığı kendi içine gönderir ve $G^4(\frac{1}{16}) > \frac{1}{16}$ olur. Buradan $F^4(\frac{1}{16}) \ne \frac{1}{16} + 1$ bulunur ve @thm:rotn-rational gereğince bu nokta periyodik değildir. $R_{1/4}$ için her nokta periyodiktir ve bir eşleniklik periyodik noktaları periyodik noktalara gönderir (@thm:orb-conjugacy-keeps), bu yüzden $f$, $R_{1/4}$ ile eşlenik değildir.
:::

::: solution exr:rotn-sine-lift
1. $F'(x) = 1 + 0.2\pi \cos 2\pi x \ge 1 - 0.2\pi > 0$ ve $F(x + 1) = F(x) + 1$ olduğundan $F$ bir çember homeomorfizmasının yükseltmesidir. $[0, 1)$ aralığındaki sabit noktalar $\sin 2\pi x = 0$ denkleminin çözümleridir: $0$ ve $\frac12$.
2. $F'(0) = 1 + 0.2\pi = 1.628$ olduğundan $0$ iter, $F'(\frac12) = 1 - 0.2\pi = 0.372$ olduğundan $\frac12$ çeker.
3. Bir sabit nokta $\rho(F) = 0$ verir. $(0, \frac12)$ aralığında $F(x) > x$ olur ve $F$ bu aralığı kendi içine gönderir, bu yüzden böyle her $x$ için yörünge bir sabit noktaya artarak yakınsar ve bu nokta $\frac12$'dir. $(\frac12, 1)$ aralığında yörüngeler $\frac12$'ye azalarak yakınsar. Yani $x \ne 0$ için $\omega(x) = \{ \frac12 \}$ ve $\omega(0) = \{ 0 \}$ olur. İkisi de, @prop:rotn-rational-limit önermesinin söylediği gibi, periyodik yörüngelerdir.
:::

::: solution exr:rotn-fixed-point
1. $x_i = F^i(x)$ yazalım. O zaman $F^n(x) - x = \sum_{i < n} (F(x_i) - x_i)$ toplamı $n \min (F(y) - y)$ ile $n \max (F(y) - y)$ arasında kalır. $n$'ye bölün ve $n \to \infty$ yapın.
2. $F(x) - x$ fonksiyonu sürekli ve $1$ periyotludur, bu yüzden $[0, 1]$ üzerinde minimumunu $c$ olarak alır ve $c > 0$'dır. Birinci maddeden $\rho(F) \ge c > 0$ bulunur.
3. $\rho(F) = 0$ ise ikinci maddeden her $x$ için $F(x) > x$ olamaz ve aynı gerekçeyle her $x$ için $F(x) < x$ de olamaz. Yani $F(x) - x$ iki işareti de alır ve @thm:intermediate-value gereğince bir yerde sıfır olur.
:::

::: solution exr:rotn-arnold-half
1. $k = K/2\pi$ ile $F_{1/2, K}(0) = \frac12 + k \sin 0 = \frac12$ ve $F_{1/2, K}(\frac12) = 1 + k \sin \pi = 1$ olur. Böylece $F^2(0) = 1$, $F^{2n}(0) = n$ ve $\rho = \frac12$.
2. $S(F_{\omega, K}(S(x))) = -(-x + \omega - k \sin 2\pi x) = x - \omega + k \sin 2\pi x = F_{-\omega, K}(x)$ olur. Dolayısıyla $F_{-\omega, K}^n = S \circ F_{\omega, K}^n \circ S$ ve $F_{-\omega, K}^n(x) - x = -\big( F_{\omega, K}^n(-x) - (-x) \big)$ bulunur. $n$'ye bölün: $\rho(F_{-\omega, K}) = -\rho(F_{\omega, K})$. $F_{1 - \omega, K} = F_{-\omega, K} + 1$ olduğundan @thm:rotn-rotation-number, $\rho(F_{1 - \omega, K}) = 1 - \rho(F_{\omega, K})$ sonucunu verir.
3. İkinci maddeden, ancak ve ancak $\rho(F_{\omega, K}) = \frac12$ ise $\rho(F_{1 - \omega, K}) = \frac12$ olur ve ancak ve ancak $\rho(F_{\omega, K}) = \frac13$ ise $\rho(F_{1 - \omega, K}) = \frac23$ olur. Dolayısıyla $(\omega, K) \mapsto (1 - \omega, K)$ dönüşümü $T_{1/2}$ dilini kendi üzerine ve $T_{1/3}$ dilini $T_{2/3}$ üzerine gönderir.
:::

::: solution exr:rotn-rotations-conjugate
1. $S(R_\alpha(S^{-1}(x))) = -(-x + \alpha) = x - \alpha$.
2. $g = h \circ S$ dönüşümünün derecesi $(-1)(-1) = 1$ olduğundan bu bir çember homeomorfizmasıdır ve $S^2 = \mathrm{id}$ olduğundan $h = g \circ S$ yazılır. O zaman $h \circ f \circ h^{-1} = g \circ (S \circ f \circ S) \circ g^{-1}$ olur. $S \circ f \circ S$ dönüşümünün yükseltmesi $x \mapsto -F(-x)$ dönüşümüdür, bu artandır ve derecesi $1$'dir, ayrıca @exr:rotn-arnold-half alıştırmasındaki gibi öteleme sayısı $-\rho(F)$'dir. @prop:rotn-conjugacy gereğince $\rho(h \circ f \circ h^{-1}) = \rho(S \circ f \circ S) = -\rho(f)$ olur.
3. Bir çember homeomorfizmasının derecesi $\pm 1$'dir. $h \circ R_\alpha \circ h^{-1} = R_\beta$ ise derece $1$ olduğunda @prop:rotn-conjugacy gereğince $\beta \equiv \alpha$, derece $-1$ olduğunda ikinci maddeden $\beta \equiv -\alpha$ olur. Tersine, birim dönüşüm ve $S$ eşlenikliklerini verir.
:::

::: solution exr:rotn-tongue-half
1. $F(x) = x + \frac12 + \delta + k \sin a$ olduğundan $2\pi F(x) = a + \pi + 2\pi\delta + 2\pi k \sin a$ ve $\sin 2\pi F(x) = -\sin(a + 2\pi\delta + 2\pi k \sin a)$ olur. Sonra $F^2(x) - x - 1 = (F(x) - x - \frac12) + (\delta + k \sin 2\pi F(x)) - \frac12$ eşitliği formülü verir.
2. $e = 2\pi\delta + 2\pi k \sin a$ olsun. O zaman $\sin(a + e) = \sin a + e \cos a + O(e^2)$ olur ve $k \cdot O(e^2)$ üçüncü mertebedendir. Böylece üçüncü mertebeye kadar $F^2(x) - x - 1 = 2\delta - k e \cos a = 2\delta - 2\pi k\delta \cos a - \pi k^2 \sin 2a$ bulunur.
3. $\omega$ basamak üzerindeyse ikinci maddedeki ifade $0$ değerini alır, bu yüzden $2|\delta| \le 2\pi k |\delta| + \pi k^2 + O(k^3)$ ve $\delta = O(k^2)$ olur. O zaman $2\pi k\delta \cos a = O(k^3)$ ve $a$ üzerinden maksimum ile minimum, $O(k^3)$ farkıyla $2\delta \pm \pi k^2$ olur. @eq:rotn-locked gereğince basamak $|\delta| \le \frac12 \pi k^2 + O(k^3)$ koşuluyla verilir ve genişliği $\pi k^2 = K^2/4\pi$'dir. $K = \frac12$ için bu $0.0199$ eder ve hesaplanan $0.0195$ değerine yakındır.
:::

::: solution exr:rotn-composition
1. $F$ ve $G$ değişmeli olduğu için $(F \circ G)^n = F^n \circ G^n$ olur. $y = G^n(0)$ olsun. O zaman $(F \circ G)^n(0) = (F^n(y) - y) + G^n(0)$ ve @eq:rotn-error gereğince iki terim sırasıyla $n\rho(F)$ ve $n\rho(G)$ değerlerinden $1$'den az uzaktadır. $n$'ye bölün.
2. $F'(x) = 1 + 0.3\pi \sin 2\pi x \ge 1 - 0.3\pi > 0$ olur ve aynı biçimde $G' > 0$ bulunur. İkisi de $1$ kadar ötelemeyle değişmelidir. $F$ dönüşümü $0$'ı, $G$ dönüşümü $\frac12$'yi sabit tutar, bu yüzden ikisinin de dönme sayısı $0$'dır. Şimdi her $y$ için $F(y) \ge y$ ve $G(y) \ge y$ olduğundan $F(G(x)) \ge G(x) \ge x$ olur. Eşitlik için $G(x) = x$ gerekir, yani $x \in \frac12 + \mathbb{Z}$, ve $F(G(x)) = G(x)$ gerekir, yani $G(x) \in \mathbb{Z}$; ikisi birden olamaz. Böylece her $x$ için $F(G(x)) > x$ olur ve @exr:rotn-fixed-point alıştırması gereğince $\rho(F \circ G) > 0$ bulunur.
3. Hayır. Değişmeli olsalardı birinci madde $\rho(F \circ G) = 0$ verirdi.
:::

::: solution exr:rotn-pruefer-zeros
1. @sec:rotn-homeomorphisms kısmında, $x = \theta(0)/\pi$ olmak üzere $|N(nT) - (F^n(x) - x)| \le 1$ olduğu gösterildi. $n$'ye bölün ve @thm:rotn-rotation-number teoremini kullanın. Limit $x$'e bağlı değildir, bu yüzden bütün çözümler için aynıdır.
2. Çözümler $y = A \sin(ct + \varphi)$ biçimindedir ve sıfırları arasındaki uzaklık $\pi/c$'dir. Böylece $N(nT) = ncT/\pi + O(1)$ ve $\rho(F) = cT/\pi$ olur.
3. $y$ çözümünün $t_1 < t_2$ sıfırları olsun ve gerekirse $y$ yerine $-y$ alarak $(t_1, t_2)$ üzerinde $y > 0$ olsun. O zaman $y'(t_1) > 0$ olur, çünkü $y'(t_1) = 0$ olsaydı $y \equiv 0$ olurdu. $(t_1, t_2)$ üzerinde $(p y')' = -Q y \ge 0$ olduğundan $p y'$ azalmaz ve pozitif kalır, dolayısıyla $y$, $[t_1, t_2]$ üzerinde artandır. Bu, $y(t_2) = 0$ ile çelişir. Yani her $t$ için $N(t) \le 1$ olur ve $\rho(F) = 0$ bulunur.
:::

::: solution exr:rotn-three-gaps
1. $\rho = 0.41421$ olduğundan $\| \rho \| = 0.4142$, $\| 2\rho \| = 1 - 0.8284 = 0.1716$ ve $\| 5\rho \| = 2.0711 - 2 = 0.0711$ bulunur.
2. Uzunluklar $N = 2$ için $\{ 0.4142, 0.5858 \}$, $N = 3$ için $\{ 0.1716, 0.4142 \}$, $N = 4$ için $\{ 0.1716, 0.2426, 0.4142 \}$, $N = 5$ için $\{ 0.1716, 0.2426 \}$, $N = 6$ için $\{ 0.0711, 0.1716, 0.2426 \}$ ve $N = 7$ için $\{ 0.0711, 0.1716 \}$ olur. En çok üç farklı uzunluk vardır ve $0.1716 + 0.2426 = 0.4142$ ile $0.0711 + 0.1716 = 0.2427$ eşitlikleri yuvarlama farkıyla @prop:rotn-three-distance ile uyuşur. En kısa uzunluk $N = 2$ için $\| \rho \|$, $3 \le N \le 5$ için $\| 2\rho \|$ ve $N = 6, 7$ için $\| 5\rho \|$'dur.
3. $\| \rho \| = \rho$ ve $\| 2\rho \| = 1 - 2\rho$ olduğundan $\| \rho \| - \| 2\rho \| = 3\rho - 1 = 0.2426$ ve $\| \rho \| - 2 \| 2\rho \| = 5\rho - 2 = \| 5\rho \|$ bulunur. Genel olarak $q_{k+1}\rho - p_{k+1} = a_{k+1} (q_k \rho - p_k) + (q_{k-1}\rho - p_{k-1})$ olur ve iki terimin işareti @prop:rotn-closest-returns gereğince zıttır. Böylece $\| q_{k+1}\rho \| = \| q_{k-1}\rho \| - a_{k+1} \| q_k \rho \|$ elde edilir; burada $k = 1$ ve $a_2 = 2$'dir.
:::

::: solution exr:rotn-inverse
1. $\pi \circ F = f \circ \pi$ eşitliğinden $\pi \circ F^{-1} = f^{-1} \circ \pi$ çıkar, yani $F^{-1}$, $f^{-1}$'in bir yükseltmesidir. $y = F^{-n}(x)$ olsun. O zaman $F^{-n}(x) - x = -(F^n(y) - y)$ olur ve bu, @eq:rotn-error gereğince $-n\rho(F)$ değerinden $1$'den az uzaktadır. $n$'ye bölün.
2. $F^{-k} = (F^k)^{-1}$ olduğundan birinci madde ve @sec:rotn-rotation-number kısmındaki üçüncü soruyla $\rho(F^{-k}) = -\rho(F^k) = -k\rho(F)$ bulunur. Çembere geçince $\rho(f^{-1}) = -\rho(f)$ olur.
3. Ancak ve ancak $x = f^{-n}(x)$ ise $f^n(x) = x$ olur. Bu, @thm:rotn-rational ile uyuşur, çünkü $p/q$ ve $-p/q$ aynı $q$ paydasına sahiptir.
:::

::: solution exr:rotn-staircase-compute
1. $K = 1$ için `Tongue` genişlikleri şöyle verir: $\frac12$ için $0.0740$, $\frac13$ ve $\frac23$ için $0.0306$, $\frac14$ ve $\frac34$ için $0.0159$, $\frac25$ ve $\frac35$ için $0.0102$. Toplam genişliği $1/\pi = 0.318$ olan $0$ ve $1$ basamaklarıyla birlikte, $q \le 5$ olan basamaklar $[0, 1]$ aralığının $0.524$ kadarını doldurur, $q \le 8$ olanlar $0.577$ kadarını doldurur.
2. $K = \frac12$ için $0$ ve $1$ basamaklarının toplam genişliği $1/2\pi = 0.159$, $\frac12$ basamağının genişliği $0.0195$ ve $\frac13$ basamağının genişliği $0.0042$'dir. $q \le 5$ olan basamaklar $0.191$ kadarını, $q \le 8$ olanlar $0.192$ kadarını doldurur.
3. $K = 1$ için toplam $q$ ile yavaş yavaş artar ve Świątek'in teoremi bunun $1$'e yakınsadığını söyler. $K = \frac12$ için yeni basamaklar neredeyse hiçbir şey eklemez ve toplam $1$'in çok altında kalır. Bu, $K < 1$ için irrasyonel dönme sayılarının pozitif uzunlukta bir küme doldurduğunu söyleyen Arnold sonucuyla uyuşur.
:::

::: solution exr:rotn-lean
Mathlib, $\alpha$ kadar ötelemenin öteleme sayısının $\alpha$ olduğunu (`translationNumber_translate`), bir kuvvetin öteleme sayısının, öteleme sayısının o kadar katı olduğunu (`translationNumber_pow`) ve tersinir bir elemanla eşleniğe geçmenin öteleme sayısını değiştirmediğini (`translationNumber_conj_eq`) ispatlar. Sonuncusu, yükseltmeler için @prop:rotn-conjugacy önermesidir. Üç teorem yeniden yazmayla çıkar. Dosya Mathlib ile kontrol edildi.

```lean
import Mathlib

open CircleDeg1Lift

/-- The lift `x ↦ x + α` of the rotation by `α` has the translation number `α`. -/
theorem tau_translate (α : ℝ) :
    translationNumber (↑(translate (Multiplicative.ofAdd α)) : CircleDeg1Lift) = α :=
  translationNumber_translate α

/-- Its `n`-th power, the lift `x ↦ x + nα`, has the translation number `nα`. -/
theorem tau_translate_pow (α : ℝ) (n : ℕ) :
    translationNumber ((↑(translate (Multiplicative.ofAdd α)) : CircleDeg1Lift) ^ n) = n * α := by
  rw [translationNumber_pow, translationNumber_translate]

/-- A conjugate `h ∘ (x ↦ x + α) ∘ h⁻¹` by an invertible lift still has the number `α`. -/
theorem tau_conj_translate (h : CircleDeg1Liftˣ) (α : ℝ) :
    translationNumber ((h : CircleDeg1Lift) * ↑(translate (Multiplicative.ofAdd α)) * ↑h⁻¹) = α := by
  rw [translationNumber_conj_eq, translationNumber_translate]
```
:::

::: solution exr:rotn-semiconjugate-rho
1. $0 \le x < 1$ için $H(0) \le H(x) \le H(1) = H(0) + 1$ olur, bu yüzden $H(x) - x - H(0)$ ifadesi $[-x, 1 - x]$ içinde kalır ve $x = 0$ için $0$ olur, dolayısıyla $(-1, 1)$ içindedir. $H(x) - x$ fonksiyonu $1$ periyotludur, bu yüzden sınır her $x$ için geçerlidir.
2. Tümevarımla $H \circ F^n = G^n \circ H$ olur. $y = H(0)$ olsun. O zaman $G^n(y) - y = H(F^n(0)) - H(0)$ olur ve bu, birinci maddeden $F^n(0)$ değerinden $1$'den az farklıdır. $n$'ye bölün: $\rho(G) = \rho(F)$.
3. Evet. İkinci madde yalnızca $H(x) - x$ ifadesinin sınırlı olmasını kullanır ve $H(x + 1) = H(x) + 1$ sağlayan sürekli bir $H$ için $H(x) - x$ sürekli ve periyodiktir, dolayısıyla sınırlıdır.
:::

::: solution exr:rotn-rational-alternate
1. $f^q(x) = x$ ise $f^q \circ f = f \circ f^q$ eşitliğine $x$ noktasında zincir kuralı uygulanınca $(f^q)'(f(x)) f'(x) = f'(x) (f^q)'(x)$ elde edilir ve $f'(x) \ne 0$'dır. Bu, @prop:orb-cycle-derivative önermesidir.
2. @thm:rotn-rational gereğince $\pi(x)$ noktası ancak ve ancak $F^q(x) = x + p$, yani $g(x) = 0$ ise periyodiktir. Bir sıfırda $g'(x) = (F^q)'(x) - 1 \ne 0$ olur, dolayısıyla sıfır basittir ve $g$ orada işaret değiştirir. Ardışık iki sıfır arasında $g$ tek işaretlidir, bu yüzden $g$ bir sıfırdan yukarı geçiyorsa bir sonrakinden aşağı geçer ve $g'$ türevinin işareti sırayla değişir.
3. $(f^q)' > 0$ olduğundan bir periyodik nokta, $0 < (f^q)' < 1$ yani $g' < 0$ ise çekendir, $g' > 0$ ise itendir. İkinci maddeden iki tür çember boyunca sırayla art arda gelir. $g$ fonksiyonu $1$ periyotlu olduğundan $[0, 1)$ aralığındaki sıfır sayısı çifttir ve yarısı bir türden, yarısı öbür türdendir. Birinci maddeden bir yörüngenin $q$ noktasının hepsi aynı türdendir, bu yüzden çeken yörünge sayısı iten yörünge sayısına eşittir. @fig:rotn-periodic içindeki resimde dolu beş nokta ile boş beş nokta sırayla art arda gelir.
:::

::: solution exr:rotn-order
1. $F^{n + q}(x) = F^n(F^q(x)) = F^n(x + p) = F^n(x) + p$ olur. Böylece $n = j + \ell q$ ve $0 \le j < q$ için $F^n(x) + m = F^j(x) + m + \ell p$ bulunur.
2. $F^q$ dönüşümü $F^j$ ile değişmeli olduğu için $F^q(y) = y + p$ de geçerlidir. $F^k(y) = y + m$ olsaydı $\pi(y)$ noktasının periyodu $k < q$ olurdu ve @thm:rotn-rational bunu dışlar. $F^k(y) < y + m$ olduğunu varsayalım. $F^k$ artan olduğundan ve tam sayı ötelemeleriyle değişmeli olduğundan $F^{2k}(y) < F^k(y) + m < y + 2m$ olur ve $q$ adımda $F^{qk}(y) < y + qm$ bulunur. Ama $F^{qk}(y) = y + kp$ olduğundan $kp < qm$ çıkar. $F^k(y) > y + m$ durumu, eşitsizlikler ters çevrilerek aynı biçimde görülür.
3. Birinci maddeden $0 \le j, j' < q$ olmak üzere $F^{j}(x) + m$ ile $F^{j'}(x) + m'$ noktalarını karşılaştırmak yeter. $j = j'$ ise iki taraf $m$ ile $m'$ değerlerini karşılaştırır. Aksi hâlde $y = F^{\min(j, j')}(x)$ ve $k = |j - j'|$ ile ikinci maddeyi uygulayın: bu, iki noktanın $jp/q + m$ ile $j'p/q + m'$ gibi sıralandığını ve hiçbir çiftin eşit olmadığını gösterir. Bu, $\le$ ile @eq:rotn-order sonucunu verir. $F^j(x) + m$ noktalarını uzunluğu $1$ olan bir aralıkta artan sırayla okumak, $x_j$ noktalarının, $jp/q \bmod 1$ noktalarınınkiyle aynı olan dairesel sırasını verir.
:::

::: solution exr:rotn-poincare-limit
1. @thm:rotn-poincare gereğince $f$, $h^{-1}(t)$ lifini $h^{-1}(t + \rho)$ üzerine gönderir, yani yay liflerini yay liflerine ve $E$'yi $E$ üzerine gönderir. Bir yay lifinin içi $J$, @thm:rotn-poincare teoreminin ispatından sonra gösterildiği gibi gezgin bir aralıktır. Bu açık yaylar ikişer ikişer ayrıktır ve her biri bir rasyonel nokta içerir, bu yüzden sayılabilir sayıdadır.
2. $U$, $y$ çevresinde açık bir yay olsun. $y \in \Omega$ olduğundan $U$ hiçbir lifin içinde kalmaz, dolayısıyla $h$ dönüşümü $U$ üzerinde sabit değildir ve $h$ sürekli, yükseltmesi azalmayan bir dönüşüm olduğundan $h(U)$ açık bir $V$ yayı içerir. $h(x)$'in $R_\rho$ altındaki yörüngesi yoğundur, bu yüzden $h(f^n(x)) = h(x) + n\rho$ noktası sonsuz sayıda $n \ge 0$ için $V$ içinde kalır. $h(z)$ değeri, $U$'nun uçlarındaki $h$ değerleri arasında kalan $V$ açık yayında bulunan her $z$ noktası, yükseltmenin monotonluğu gereğince $U$ içindedir. Yani sonsuz sayıda $n$ için $f^n(x) \in U$ olur ve $y \in \omega(x)$.
3. $z \in E$ ve $z$, bir yay lifinin içi $J$ içinde olsun. $n < m$ için $f^n(x) \in J$ ve $f^m(x) \in J$ olsaydı $f^{m - n}(J)$ ile $J$ kesişirdi ki bu yanlıştır. Yani $x$'in yörüngesi $z$'nin $J$ komşuluğuna en çok bir kez girer ve $z \notin \omega(x)$. İkinci maddeyle birlikte $\omega(x) = \Omega$ olur.
4. $E$ açık olduğundan $\Omega$ kapalıdır. $y \in \Omega$ olsun. O zaman ikinci maddeden $y \in \omega(y)$ olur ve $f(E) = E$ olduğundan $f^n(y)$ noktaları $\Omega$ içindedir, periyodik nokta olmadığından da $y$'den farklıdır. Yani $y$, $\Omega$'nın diğer noktalarının limitidir. $E$ boşsa $\Omega$ çemberin kendisidir. Değilse $J \subseteq E$ gezgin bir aralık ve $x \in J$ olsun, ve $\Omega$'nın açık bir $U$ yayı içerdiğini varsayalım. İkinci maddeden bir $n$ için $f^n(x) \in U$ olur ama $f^n(x) \in f^n(J) \subseteq E$ ve $E$, $\Omega$ ile ayrıktır. Yani $\Omega$'nın içi boştur.
:::

::: solution exr:rotn-denjoy-source
1. Denjoy, dönüş dönüşümünün türevinin sınırlı değişimli ve $0$'dan uzakta olduğunu varsayar. Bu, @thm:rotn-denjoy teoreminin hipotezidir, çünkü o zaman $\log f'$ de sınırlı değişimlidir [@denjoy1932]. Bir $C^2$ dönüşümü bunu sağlar, türevi Lipschitz olan bir $C^1$ dönüşümü de sağlar.
2. @prop:rotn-denjoy-example önermesindeki gibi bir dönmenin bir yörüngesini şişirir. $\ell_n$ uzunluklarını, toplamları $1$'den küçük ve $\ell_{n+1}/\ell_n$ oranları $1$'e yakınsayacak biçimde seçer; örneğin $1/(n^2 + 1)$'in katları. Eklenen her yay üzerinde, türevi iki ucunda $1$ olan ve içeride uzunlukların oranına yakın olan bir dönüşüm alır. O zaman türev, Cantor kümesinin noktalarında süreklidir.
3. Olağandışı durumda Denjoy, bütün integral eğrilerinin tek bir kapalı kümeye yığıldığını ve bu kümenin kesit eğrisiyle iç noktası olmayan mükemmel bir kümede kesiştiğini söyler. Dönüş dönüşümü için bu, @exr:rotn-poincare-limit alıştırmasındaki gibi her $x$ için $\omega(x)$ kümesinin aynı $\Omega$ Cantor kümesi olduğunu söyler.
:::

::: solution exr:rotn-arnold-source
1. Arnold'un çizimi, rasyonel dönme sayılı bölgeleri, $\varepsilon = 0$ ekseni üzerindeki $\omega = p/q$ noktalarından başlayan ve $\varepsilon$ büyüdükçe genişleyen diller olarak gösterir [@arnold1961]. $\varepsilon = 0$ yakınında $p/q$ dilinin genişliği $\varepsilon^q$ mertebesindedir; @exr:rotn-tongue-half alıştırmasında $q = 2$ için bulunduğu gibi.
2. Koşul Diofant türündendir: tüm kesirler için $|\rho - p/q| \ge c/q^{2 + \tau}$ olur ve $c, \tau > 0$ sabittir. @sec:rotn-link-t1 kısmının diliyle, $\rho$'nun kısmi bölümleri çok hızlı büyümemelidir, çünkü @thm:cfr-error gereğince $|\rho - p_k/q_k|$ yaklaşık $1/(a_{k+1} q_k^2)$'dir.
3. Ölçü anlamında: küçük $\varepsilon$ için, irrasyonel dönme sayısına sahip $\omega \in [0, 1]$ kümesinin uzunluğu $\varepsilon \to 0$ iken $1$'e yakınsar.
:::
