---
title: Alıştırmalar
source: content/C1-numerical-analysis/01-floating-point/exercises.md
source_hash: "bb563a9d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:flp-single {level=1}
IEEE tek duyarlık için $\beta = 2$, $p = 24$, $e_{\min} = -126$ ve $e_{\max} = 127$ değerleri geçerlidir.

1. $\varepsilon_{\mathrm{mach}}$ ve $u$ değerlerini, en büyük sayıyı, en küçük normal sayıyı ve en küçük alt normal sayıyı 2'nin kuvvetleri olarak ve ondalık olarak bulun.
2. Bu biçim işaret, üs ve $d_0$'dan sonraki basamaklar için kaç bit ister?
3. Bu biçimdeki bir sayı yaklaşık kaç doğru ondalık basamağı korur?
:::

::: exercise exr:flp-count {level=1}
1. @ex:flp-toy içindeki $F(2, 3, -1, 2)$ sisteminin sayılarını, negatif sayılarla ve $0$ ile birlikte sayın.
2. $F(\beta, p, e_{\min}, e_{\max})$ sisteminin $(e_{\max} - e_{\min} + 1)(\beta - 1) \beta^{p - 1}$ pozitif normal sayısı ve $\beta^{p - 1} - 1$ pozitif alt normal sayısı olduğunu gösterin.
3. Çift duyarlığın sayılarını sayın. 64 bitin $2^{64}$ örüntüsüyle karşılaştırın ve farkı açıklayın.
:::

::: exercise exr:flp-tenth {level=1}
1. $0.1$ sayısının ikili açılımını bulun. Hangi basamak bloğu tekrar eder?
2. Onu 53 anlamlı ikili basamağa yuvarlayın ve $\operatorname{fl}(0.1) = (1.1001\,1001 \ldots 1001\,1010)_2 \cdot 2^{-4}$ olduğunu gösterin. Go'da bu sayı `0x1.999999999999ap-4` diye yazılır.
3. $\operatorname{fl}(0.1)$, $0.1$'den büyük mü, küçük mü? Bağıl hatası $5.55 \cdot 10^{-17}$'dir. Bunu $u$ birimiyle ifade edin.
:::

::: exercise exr:flp-exact {level=1}
1. Çift duyarlıkta şu sonuçlardan hangileri kesin gerçek sayıya eşittir: $\operatorname{fl}(2^{60} + 1)$, $\operatorname{fl}(3/2)$, $\operatorname{fl}(0.75 - 0.5)$, $\operatorname{fl}(1/3)$ ve $\operatorname{fl}(2^{-1074}/2)$? Her biri için bir gerekçe verin.
2. Çift duyarlıklı $x \ne y$ sayıları için $\operatorname{fl}(x - y) \ne 0$ olduğunu gösterin. Biçimdeki her sayının $2^{-1074}$'ün bir tam sayı katı olduğunu kullanın.
3. Alt normal sonuçları $0$'a çeken bir işlemci, 2. maddedeki ifadeyi bozar. Büyüklüğü $2^{-1022}$'nin altında olan bir $x - y$ veren $x \ne y$ sayıları bulun.
:::

::: exercise exr:flp-delta-sharp {level=2}
@thm:flp-rounding teoreminin daha keskin biçimini ispatlayın: $\operatorname{fl}(x) = x(1 + \delta)$ ve $\lvert \delta \rvert \le u/(1 + u)$. $\beta^{e} \le \lvert x \rvert < \beta^{e}(1 + u)$ ve $\lvert x \rvert \ge \beta^{e}(1 + u)$ durumlarını ayrı ele alın ve $x = 1 + u$ değerinin sınıra ulaştığını gösterin.
:::

::: exercise exr:flp-product {level=2}
1. $x_1, \dots, x_n$, $F$'nin sayıları olsun ve $\hat{P}$, bunların çarpımının standart model altında herhangi bir sırayla hesaplanmış değeri olsun. Taşma olmadığını ve hiçbir sonucun normal aralığın altına düşmediğini varsayın. $\hat{P} = x_1 \cdots x_n (1 + \theta)$ ve $\lvert \theta \rvert \le \gamma_{n - 1}$ olduğunu gösterin.
2. Hesaplanan $x_1 x_2 / (x_3 x_4)$ için aynı türden bir sınır verin.
3. @thm:flp-recursive-sum ile karşılaştırın. Bir çarpımın bağıl hatası neden her veri için küçüktür, bir toplamınki neden değildir?
:::

::: exercise exr:flp-sterbenz-fails {level=2}
1. @ex:flp-toy içindeki $F(2, 3, -1, 2)$ sisteminde, farkı sistemde olmayan iki sayı $x > y > 0$ bulun. Bunların $y/2 \le x \le 2y$ koşulunu sağlamadığını kontrol edin.
2. @lem:flp-sterbenz lemmasındaki koşulun $y/2 \le x \le 3y$ olacak biçimde gevşetilemeyeceğini gösterin: $F(2, 3, -1, 2)$ içinde $2y < x \le 3y$ olan ve farkı sistemde bulunmayan sayılar bulun.
3. @lem:flp-sterbenz ispatının her $\beta$ tabanında işlediğini kontrol edin. Sonra $p = 3$ olan ondalık sistemde, farkı üçten fazla basamak gerektiren $x > 2y > 0$ sayıları bulun.
:::

::: exercise exr:flp-rewrite {level=2}
Her ifadeyi, verilen $x$ için sadeleşme olmayacak biçimde yeniden yazın ve formülünüzü Go'da bir $x$ değerinde kontrol edin.

1. Büyük $x$ için $\dfrac{1}{x + 1} - \dfrac{1}{x}$.
2. Küçük $x$ için $\sqrt{x^2 + 1} - 1$.
3. Küçük $x$ ve sabit bir $a$ için $\sin(a + x) - \sin a$.
:::

::: exercise exr:flp-condition-examples {level=2}
1. $f(x) = \log x$ için $\kappa_f(x)$ değerini bulun. Nerede büyüktür?
2. $f(x) = x^{n}$ için $\kappa_f(x)$ değerini bulun. Neden $x$'e bağlı değildir?
3. $f(x) = x_1 + \dots + x_n$ toplamı için verideki değişimi $\varepsilon = \max_i \lvert \Delta x_i \rvert / \lvert x_i \rvert$ ile ölçün. Koşul sayısının $\sum_i \lvert x_i \rvert / \lvert \sum_i x_i \rvert$ olduğunu ve @ex:flp-backward-sum ile @thm:flp-forward-backward sonuçlarının @eq:flp-sum-forward eşitsizliğini geri verdiğini gösterin.
:::

::: exercise exr:flp-backward-subtraction {level=2}
1. $F$'nin iki sayısının hesaplanan farkı $\operatorname{fl}(x - y)$ değerinin, $x(1 + \delta)$ ile $y(1 + \delta)$ sayılarının kesin farkı olduğunu gösterin. Böylece her iki veri de değişebildiğinde geri hatası en çok $u$'dur.
2. Şimdi yalnızca $x$ değişsin. $x$'in, $\operatorname{fl}(x - y)$ değerini kesin yapan bağıl değişimini bulun ve bunun $u$'dan çok daha büyük olabileceğini bir örnekle gösterin.
3. Bu, @eq:flp-backward-error içindeki normun seçimi hakkında ne söylüyor?
:::

::: exercise exr:flp-float32-sum {level=2 compute=true}
`examples/C1/floating` içindeki `SumRecursive`, `SumPairwise` ve `SumKahan` fonksiyonlarını `float32` sürümlerine kopyalayın. $[0, 1]$ aralığından düzgün olarak $n = 10^{8}$ sayı çekin, bunları `float32` olarak saklayın ve üç yöntemle `float32` içinde, `SumKahan` ile de `float64` içinde toplayın.

1. `float64` telafili toplamı kesin değer sayın ve her `float32` sonucunun bağıl hatasını yazdırın.
2. `float32` içindeki özyinelemeli toplam $2^{24} \approx 1.7 \cdot 10^{7}$ civarında büyümeyi durdurur. Bunu $\operatorname{ulp}$ ile açıklayın.
3. Üç hatayı @thm:flp-recursive-sum, @prop:flp-pairwise ve @thm:flp-kahan sınırlarıyla ve @fig:flp-summation ile karşılaştırın.
:::

::: exercise exr:flp-dekker {level=3}
Bu alıştırma, @thm:flp-kahan teoreminin arkasındaki iddianın ana durumunu ispatlar. $s \ge y \ge 0$ sayıları $\beta = 2$ tabanlı bir sistemin sayıları olsun ve $t = \operatorname{fl}(s + y)$ olsun.

1. $s \le t \le 2s$ olduğunu gösterin ve @lem:flp-sterbenz ile $\operatorname{fl}(t - s) = t - s$ sonucuna varın.
2. $(t - s) - y$ değerinin $F$ içinde olduğunu, dolayısıyla @alg:flp-kahan algoritmasının 5. satırının kesin olduğunu gösterin.
3. Negatif olmayan terimler için, her kısmi toplam en az bir sonraki terim kadar büyük olduğu sürece, @thm:flp-kahan ispatının hiçbir varsayım gerektirmediği sonucuna varın.
:::

::: exercise exr:flp-running-bound {level=3}
@eq:flp-running türetimini hiçbir terimi atmadan yeniden yapın. $\mu$ kesin olarak hesaplandığında
$$ \lvert \hat{q}_0 - p(x) \rvert \le \frac{u}{1 - u} \Bigl( 2 \sum_{i = 0}^{n} \lvert \hat{q}_i \rvert \lvert x \rvert^{i} - \lvert \hat{q}_0 \rvert - \lvert \hat{q}_n \rvert \lvert x \rvert^{n} \Bigr) $$
olduğunu gösterin. Sonra hesaplanan değerin $0$, gerçek değerin $2^{-54}$ olduğu $x = 1 + 2^{-27}$ noktasında $p(x) = x^2 - 2x + 1$ için sınırı elle hesaplayın.
:::

::: exercise exr:flp-root-condition {level=3}
$r$, bir $p$ polinomunun basit kökü olsun ve $p_t(x) = p(x) + t x^{k}$ olsun.

1. Yeterince küçük her $\lvert t \rvert$ için $p_t$ polinomunun $r$ çevresindeki sabit bir aralıkta tek bir $r(t)$ kökü olduğunu ve $r(t)$'nin $t = 0$ noktasında türevlenebilir olup $r'(0) = -r^{k}/p'(r)$ olduğunu gösterin.
2. @eq:flp-root-shift sonucuna ve $r$ kökünün $a_k \ne 0$ katsayısının fonksiyonu olarak bağıl koşul sayısının $\lvert a_k r^{k - 1}/p'(r) \rvert$ olduğuna varın.
3. Katlılığı 2 olan bir $r$ kökü için, bir $t$ değişiminin kökü yaklaşık $\sqrt{\lvert t \rvert}$ kadar kaydırabileceğini gösterin.
:::

::: exercise exr:flp-kahan-full {level=4 source=kahan1965}
@thm:flp-kahan teoremini, @alg:flp-kahan algoritmasının 5. satırı hakkında hiçbir varsayım yapmadan eksiksiz ispatlayın ve $O(nu^2)$ terimindeki sabiti bulun. Sonra Kahan'ın yöntemi veren tek sayfalık notunu ve [@goldberg1991, Teorem 8] ispatını okuyun.
:::

::: exercise exr:flp-wilkinson-roots {level=4 source=wilkinson1959}
Wilkinson'ın @eq:flp-wilkinson polinomunun her kökünün $a_{19}$'a göre bağıl koşul sayısını hesaplamak için @eq:flp-root-shift denklemini kullanın. $2^{-23}$'lük bir değişim altında 10'dan 19'a kadar olan köklerin neden karmaşık olduğunu, 8'e kadar olan köklerin ise neden gerçek kaldığını açıklayın ve Wilkinson'ın anlatımıyla karşılaştırın.
:::

## Konuşalım

- Bir programda `0.1 + 0.2 == 0.3` ifadesinin neden yanlış olduğunu ve yazdırılan `0.1` değerinin saklanan sayının kesin olduğu anlamına neden gelmediğini bir arkadaşınıza açıklayın.
- Bir program yanlış cevap veriyor. Sorunun problemin kötü koşullu olmasından mı, algoritmanın kararsız olmasından mı kaynaklandığına, @fig:flp-error-model ve bu bölümün örnekleriyle nasıl karar vereceğinizi tartışın.
- Her zaman doğru olan yavaş bir toplama yöntemini kullanmak mı daha iyidir, yoksa çoğu veri için doğru olan hızlı bir yöntemi mi? @sec:flp-sums içindeki maliyetler ve sınırlarla tartışın.
- Küçük proje: $(x - 2)^9$ ifadesini açılmış biçimde, 2'ye yakın birçok noktada, Horner algoritması ve yürüyen hata sınırıyla hesaplayan bir Go programı yazın. @fig:flp-horner gibi bir grafik çizin ve hesaplanan değerin işaretine nerede güvenilebileceğini gösterin.
