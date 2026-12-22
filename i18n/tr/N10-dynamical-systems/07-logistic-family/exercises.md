---
title: Alıştırmalar
source: content/N10-dynamical-systems/07-logistic-family/exercises.md
source_hash: "9ca4732a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:logi-fixed-multipliers {level=1}
1. $f_\mu$ dönüşümünün $p_\mu$ sabit noktası hangi $\mu$ için süperkararlıdır ve çarpanı hangi $\mu$ için $-\frac12$'dir?
2. $(f_\mu^2(x) - x)/(f_\mu(x) - x) = \mu^2 x^2 - \mu (\mu + 1) x + (\mu + 1)$ olduğunu gösterin ve buradan $f_3^2(x) - x = -x (3x - 2)^3$ sonucunu çıkarın.
3. $1 < \mu < 3$ olsun ve $x$, $p_\mu$'ye yakın olsun. $x$'in yörüngesinin $p_\mu$'ye $\mu < 2$ için tek taraftan, $\mu > 2$ için ise dönüşümlü olarak iki taraftan yaklaştığını gösterin.
:::

::: exercise exr:logi-seven-halves {level=1}
$\mu = \frac72$ olsun.

1. $\{ \frac37, \frac67 \}$ kümesinin $f_\mu$ için bir $2$-çevrimi olduğunu kontrol edin ve bunu @prop:logi-two-cycle önermesindeki formülle karşılaştırın.
2. Çevrimin çarpanının $-\frac54$ olduğunu gösterin ve $p_\mu$'nün çarpanını bulun. İkisinden hangisi çeker?
3. @sec:logi-period-doubling kısmındaki tabloyu kullanarak $f_\mu$ dönüşümünün çeken çevriminin periyodunu bulun.
:::

::: exercise exr:logi-order {level=1}
1. Sharkovskii düzeninin ilk sekiz sayısını ve son beş sayısını yazın.
2. Asal periyodu $6$ olan bir noktası bulunan sürekli bir aralık dönüşümünün hangi asal periyotlara sahip olması gerekir? Asal periyodu $9$ olan nokta için? Asal periyodu $16$ olan nokta için?
3. $f$ bir aralığın sürekli bir dönüşümü olsun. $f$ dönüşümünün periyodu $2$'nin kuvveti olmayan bir çevrimi varsa, sonsuz sayıda periyodun çevrimlerine sahip olduğunu gösterin. Bütün periyotları $2$'nin kuvvetleriyse, bunların ya bir $a$ için $1, 2, \ldots, 2^a$ ya da $2$'nin bütün kuvvetleri olduğunu gösterin.
:::

::: exercise exr:logi-euler {level=1}
$r, K > 0$ olmak üzere $y' = r y (1 - y/K)$ olsun ve $h > 0$ bir adım olsun.

1. $y_{n+1} = y_n + h r y_n (1 - y_n/K)$ Euler adımını yazın ve $\mu = 1 + hr$ olmak üzere $x_n = hr \, y_n/(\mu K)$ değerinin @eq:logi-euler denklemini sağladığını gösterin.
2. $0 < x_0 < 1$ olan her $y_0$ için hangi $h$ değerlerinde bütün $n$ için $0 \le x_n \le 1$ olur? Daha büyük $h$ için bazı $y_0$ değerlerine ne olur?
3. $r = K = 1$ ve $h = 2.2$ olsun. Euler şemasının uzun vadede hangi değerler arasında salındığını bulun.
:::

::: exercise exr:logi-superstable-two {level=2}
1. $f_\mu^2(\frac12) = \frac12$ eşitliğinin ancak ve ancak $\mu^3 - 4\mu^2 + 8 = 0$ ise sağlandığını gösterin ve bunu $(\mu - 2)(\mu^2 - 2\mu - 4)$ biçiminde çarpanlarına ayırın.
2. $s_1 = 1 + \sqrt5$ değerinin, $\frac12$ noktasının asal periyodunun $2$ olduğu $(2, 4]$ içindeki tek parametre olduğunu çıkarın ve $\mu_1 < s_1 < \mu_2$ olduğunu kontrol edin.
3. $\{ \frac12, \frac{1 + \sqrt5}{4} \}$ $2$-çevriminin @prop:logi-two-cycle ile uyuştuğunu ve $5 - (\mu - 1)^2$ çarpanının $s_1$ noktasında sıfır olduğunu kontrol edin.
:::

::: exercise exr:logi-schwarzian-examples {level=2}
1. $S f_\mu(x) = -6/(1 - 2x)^2$ olduğunu gösterin.
2. $f(x) = x^3 - 3x$ için $S f$ değerini hesaplayın ve $f'(x) \ne 0$ olan her yerde negatif olduğunu gösterin.
3. $ad - bc \ne 0$ olmak üzere $f(x) = (ax + b)/(cx + d)$ Möbius dönüşümünün $S f = 0$ olduğunu gösterin.
4. $f$, türevinin yalnızca gerçek kökleri olan ve derecesi en az $2$ olan bir polinom olsun. @eq:logi-schwarzian-n kullanarak $f' \ne 0$ olan her yerde $S f < 0$ olduğunu gösterin.
5. $f(x) = x^3 + x$ için $S f(0) > 0$ olduğunu gösterin. 4. maddenin hangi varsayımı bozuluyor?
:::

::: exercise exr:logi-period-three-hand {level=2}
$f \colon [0, 1] \to [0, 1]$ dönüşümü $[0, \frac12]$ ve $[\frac12, 1]$ üzerinde doğrusal olsun ve $f(0) = \frac12$, $f(\frac12) = 1$, $f(1) = 0$ olsun.

1. $0, \frac12, 1$ üçlüsünün bir $3$-çevrimi olduğunu kontrol edin ve $f$ dönüşümünün sabit noktasını bulun.
2. $\{ \frac13, \frac56 \}$ kümesinin bir $2$-çevrimi olduğunu gösterin.
3. $I = [0, \frac12]$ ve $J = [\frac12, 1]$ olsun. @prop:logi-covering önermesindeki örtme çizgesini çizin ve $I \to J \to J \to J \to I$ döngüsünü kullanarak doğrusal denklemleri çözerek asal periyodu $4$ olan bir çevrim bulun.
4. $f$ dönüşümünün hangi asal periyotları vardır?
:::

::: exercise exr:logi-newton-superstable {level=2}
$G(\mu) = f_\mu^2(\frac12) - \frac12$ olsun.

1. $G(\mu) = \mu^2 (4 - \mu)/16 - \frac12$ olduğunu ve @eq:logi-parameter-derivative denkleminin $G'(\mu) = \mu (8 - 3\mu)/16$ verdiğini gösterin.
2. $\mu = 3.2$ noktasından başlayarak Newton yönteminin bir adımını atın ve sonucu $s_1 = 1 + \sqrt5$ ile karşılaştırın.
3. $G'$ nerede sıfır olur? O noktaya yakın bir başlangıçtan çıkan Newton yönteminin neden $s_1$ değerini bulmadığını açıklayın.
:::

::: exercise exr:logi-doubling-operator {level=2}
$D$, @eq:logi-doubling ile tanımlanan operatör olsun.

1. $[0, 1]$ aralığının üç üçte biri üzerinde $D(\mathrm{id})$ ifadesini yazın. Sabit noktasını bulun ve $[0, \frac13]$ içindeki her noktanın asal periyodunun $2$ olduğunu gösterin.
2. $g$ dönüşümünün, ölçek değişikliğinden sonra @exr:logi-period-five alıştırmasındaki dönüşümün yaptığı gibi, $5$'in kuyruğunun asal periyotlarına sahip olduğunu varsayın. $3$, $6$, $10$, $12$ ve $20$ sayılarından hangileri $D g$ dönüşümünün asal periyotlarıdır?
3. @prop:logi-tails ispatından doğrudan, $D g$ dönüşümünün tek bir sabit noktası olduğunu ve tek sayı olan başka bir asal periyodu olmadığını gösterin.
:::

::: exercise exr:logi-kneading-word {level=2}
1. $\mu = s_2 = 3.4985617$ için $k = 1, \ldots, 4$ değerlerinde $f_\mu^k(\frac12)$ değerlerini hesaplayın ve yoğurma dizisini okuyun.
2. $\mu$, $s_1$'in biraz altında ve biraz üstünde olduğunda yoğurma dizileri nelerdir?
3. @eq:logi-doubling-word kuralındaki $W_n$ kelimesinin $2^n - 1$ harfi olduğunu ve $x$ harfinin $n$ tek sayıyken $L$, çift sayıyken $R$ olduğunu gösterin.
:::

::: exercise exr:logi-tent-periods {level=2}
$T(x) = 1 - |1 - 2x|$ çadır dönüşümü ve $f_4$, $\mu = 4$ için lojistik dönüşüm olsun.

1. $T^n$ dönüşümünün $[j 2^{-n}, (j + 1) 2^{-n}]$ aralıklarının her birinde eğimi $\pm 2^n$ olan doğrusal bir fonksiyon olduğunu ve her birini $[0, 1]$ üzerine gönderdiğini gösterin. Buradan $T^n$ dönüşümünün, dolayısıyla $f_4^n$ dönüşümünün tam $2^n$ tane sabit noktası olduğunu çıkarın.
2. $T$ dönüşümünün iki $3$-çevrimini bulun ve bunları @prop:orb-tent-logistic önermesindeki eşleniklikle $f_4$ dönüşümüne taşıyın.
3. @cor:logi-one-cycle ile uyumlu olarak, $f_4$ dönüşümünün her çevriminin ittiğini gösterin.
:::

::: exercise exr:logi-feigenbaum-compute {level=2 compute=true}
`logistic` paketinin `Superstable`, `Deltas` ve `Newton` fonksiyonlarını kullanın (@alg:logi-superstable).

1. $n \le 15$ için $s_n$ değerlerini hesaplayın. Newton yöntemi toleransını nerede karşılayamaz hâle gelir ve neden? Oranlar $\delta$ değerinin kaç basamağını verir?
2. $d_n = f_{s_n}^{2^{n-1}}(\frac12) - \frac12$ değerlerini ve $n \le 11$ için $d_n/d_{n+1}$ oranlarını hesaplayın ve bunları $-\alpha$ ile karşılaştırın.
3. Kodu, kritik noktası $\frac12$ olan $g_\mu(x) = \mu \sin(\pi x)$ ailesi için değiştirin; başlangıç $s_0 = \frac12$ ve türev $x_{k+1}' = \sin(\pi x_k) + \mu \pi \cos(\pi x_k) \, x_k'$ olsun. $0.78$ civarında $s_1$ değerini bulun, farkların oranlarını hesaplayın ve bunları $\delta$ ile karşılaştırın.
:::

::: exercise exr:logi-lean {level=2 lean=true}
Lean'de rasyonel sayılar üzerinde $\mu = \frac72$ için lojistik dönüşümü tanımlayın: `def logi (x : ℚ) : ℚ := 7 / 2 * x * (1 - x)`. $\frac37$ noktasının minimal periyodunun $2$ olduğunu, yani `Function.minimalPeriod logi (3 / 7) = 2` olduğunu ispatlayın. İki değeri `norm_num` ile hesaplayın ve `Function.minimalPeriod_eq_prime` ile bitirin.
:::

::: exercise exr:logi-two-cycle-global {level=3}
$3 < \mu \le 1 + \sqrt5$ olsun ve $q_1 < q_2$, @prop:logi-two-cycle önermesindeki $2$-çevrimi olsun.

1. $f_\mu$ dönüşümünün $I = [\frac12, \frac{\mu}{4}]$ aralığını kendi içine gönderdiğini ve $f_\mu^2$ dönüşümünün $I$ üzerinde arttığını gösterin.
2. $\frac12 \le q_1 < p_\mu < q_2 \le \frac{\mu}{4}$ olduğunu ve $f_\mu^2$ dönüşümünün $I$ içinde başka sabit noktası olmadığını gösterin.
3. $I$ içinde $p_\mu$ dışındaki her noktanın $f_\mu^2$ altındaki yörüngesinin $q_1$ noktasına ya da $q_2$ noktasına yakınsadığını gösterin.
4. $p_\mu$ noktasına düşmeyen her $x \in (0, 1)$ için yörüngenin $2$-çevrimine yakınsadığını çıkarın.
:::

::: exercise exr:logi-period-five {level=3}
$f \colon [1, 5] \to [1, 5]$ dönüşümü her $[i, i + 1]$ aralığında doğrusal olsun ve $f(1) = 3$, $f(2) = 5$, $f(3) = 4$, $f(4) = 2$, $f(5) = 1$ olsun.

1. $1, 3, 4, 2, 5$ dizisinin bir $5$-çevrimi olduğunu kontrol edin.
2. $I_i = [i, i + 1]$ olsun. Dört aralığın örtme çizgesini bulun.
3. Çizgede $I_3 \to I_3 \to I_3$ dışında uzunluğu $3$ olan bir döngü bulunmadığını ve yörüngesi $I_3$ içinde kalan tek noktanın $\frac{10}{3}$ sabit noktası olduğunu gösterin.
4. $f$ dönüşümünün asal periyodu $3$ olan bir noktası olmadığını çıkarın. Bu, $5$'in $3$'ü gerektirmediğini neden gösterir?
:::

::: exercise exr:logi-convex {level=3}
$f$, bir aralıkta üç sürekli türevi olan ve $f' \ne 0$ olan bir fonksiyon olsun ve $u = |f'|^{-1/2}$ olsun.

1. $S f = -2 u''/u$ olduğunu gösterin. Yani ancak ve ancak $u'' > 0$ ise $S f < 0$ olur.
2. @lem:logi-minimum sonucunu yeniden çıkarın: $S f < 0$ ise $|f'|$ fonksiyonunun pozitif bir yerel minimumu yoktur.
3. Lojistik dönüşüm ve bir Möbius dönüşümü için $u$ fonksiyonunu bulun ve 1. maddeyi @exr:logi-schwarzian-examples ile kontrol edin.
:::

::: exercise exr:logi-sharkovskii-full {level=4 source=sharkovskii1964}
Sharkovskii'nin makalesi [@sharkovskii1964], @thm:logi-sharkovskii teoremini eksiksiz ispatlar.

1. Asal periyodu $n \ge 2$ olan bir çevrimin asal periyodu $2$ olan bir çevrimi gerektirdiğini gösteren argümanı bulun. Bunu @prop:logi-covering önermesindeki örtme bağıntısıyla yazın ve verdiği noktanın sabit olmadığına dikkat edin.
2. Ana hatlardaki tek sayı durumunu tamamlayın: örtme çizgesinin iddia ettiği döngüleri içerdiğini ve her döngünün belirtilen asal periyotlu bir nokta verdiğini gösterin.
3. Genel durumdaki tümevarımı $b = a$ ve $m' > m$ için yapın.
:::

::: exercise exr:logi-li-yorke-chaos {level=4 source=li1975}
Li ve Yorke'un makalesini [@li1975] okuyun.

1. Ana teoremlerinin varsayımını bulun: $f^3(a) \le a < f(a) < f^2(a)$ koşulunu ya da ters eşitsizlikleri sağlayan bir $a$ noktası. Bir $3$-çevriminin böyle bir nokta verdiğini ve böyle bir noktanın periyodik olmayabileceğini gösterin.
2. Aralıklarla ilgili lemmalarını bulun ve bunu @prop:logi-covering ile karşılaştırın.
3. Karışık kümeyi nasıl kurduklarını izleyin. Hangi aralık dizilerini kullanıyorlar ve kümenin iki noktası @def:logi-scrambled tanımının her iki koşulunu neden sağlar?
4. @thm:logi-li-yorke teoreminin son koşulunun, kümenin hiçbir noktasının bir çevrime yakınsamadığını gerektirdiğini gösterin.
:::
