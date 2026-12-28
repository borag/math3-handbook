---
title: "Bir polinomun grafiğini kabaca çizmek"
source: content/S17-functions-and-graphs/10-polynomial-graphs/04-pgr-sketch.md
source_hash: "27fd3227"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şimdi ilk üç kısmın bilgilerini bir araya getiriyoruz. Kabaca bir çizim, kesin bir çizim değildir. Doğru kökleri, her kökteki doğru davranışı, doğru işaretleri ve doğru uçları gösterir. Birkaç değer de hesaplanırsa çizim fonksiyonu doğru yansıtır.

## Altı adımda bir yöntem

Bir $p$ polinomunun grafiğini kabaca çizmek için:

1. $p$ polinomunu elinizden geldiğince çarpanlarına ayırın: ortak çarpanları, çarpan teoremini ve rasyonel kök teoremini (@thm:rrt-rational-root) kullanın.
2. Gerçek kökleri katlılıklarıyla birlikte yazın.
3. $y$-kesenini, yani $p(0)$ değerini hesaplayın.
4. Uç davranışı baş terimden bulun (@thm:pgr-ends).
5. Bir işaret tablosu yapın (@thm:pgr-sign-between).
6. Birkaç değer daha hesaplayın, örneğin kökler arasındaki her aralıkta bir tane. Sonra noktalardan geçen düzgün bir eğri çizin. Eğri işaretlerle uyumlu olsun, katlılığı tek olan köklerde ekseni kessin, katlılığı çift olan köklerde eksene değip geri dönsün.

Bir polinomun grafiğinde sıçrama ve köşe yoktur. Sol uçtan sağ uca giden tek bir düzgün eğridir. Bu bilgiler N1'den gelir. Bunları çizim için kullanırız, ama ispatladığımız bütün ifadeler cebirden gelir.

::: example ex:pgr-sketch-cubic (İki katlı kökü olan üçüncü dereceden bir polinom)
$p(x) = x^3 - 3x + 2$ polinomunun grafiğini kabaca çizin.

1. Rasyonel kök adayları $\pm 1$ ve $\pm 2$'dir. Burada $p(1) = 0$. Horner yöntemi $p(x) = (x - 1)(x^2 + x - 2) = (x - 1)^2 (x + 2)$ verir.
2. Kökler: iki katlı 1 ve basit $-2$.
3. $p(0) = 2$.
4. Baş terim $x^3$: solda aşağı, sağda yukarı.
5. İşaretler: $(1, \infty)$ aralığında $+$, $(-2, 1)$ aralığında $+$, $(-\infty, -2)$ aralığında $-$.
6. $p(-1) = -1 + 3 + 2 = 4$, $p(2) = 4$ ve $p(-3) = -16$.

Grafik sol alttan yükselir, $-2$'de ekseni keser, bir tepeye çıkar, 1'de eksene değecek kadar iner ve yeniden yükselir. @fig:pgr-cubic bunu gösteriyor.
:::

::: figure fig:pgr-cubic {fig=s17-pgr-cubic width=0.6}
$y = x^3 - 3x + 2 = (x - 1)^2 (x + 2)$ fonksiyonunun grafiği. $x$ eksenini $-2$'de keser, 1'de ona değer ve $(-1, 4)$ noktasında bir tepesi vardır. Noktalı $y = 4$ doğrusu grafiğe $(-1, 4)$ noktasında değer ve onunla $(2, 4)$ noktasında yeniden kesişir.
:::

## İki katlı köklerden tepeler ve çukurlar

@ex:pgr-sketch-cubic içindeki üçüncü dereceden polinomun tepesi tam olarak nerede? $-1$ noktasındaki değer 4'tür. $y = 4$ yatay doğrusuna bakın:
$$ p(x) - 4 = x^3 - 3x - 2 = (x + 1)^2 (x - 2). $$
$-1$ sayısı, $p(x) - 4$ polinomunun iki katlı köküdür. $x < 2$ için $x - 2$ çarpanı negatiftir ve $(x + 1)^2 \ge 0$ olduğundan $p(x) - 4 \le 0$ olur. Yani bütün $x < 2$ için $p(x) \le 4$ olur ve eşitlik yalnızca $x = -1$ noktasında sağlanır. $(-1, 4)$ noktası, grafiğin $x = 2$'nin solundaki en yüksek noktasıdır. $y = 4$ doğrusu, @fig:pgr-cubic içinde olduğu gibi, grafiğe orada değer. Ders kitaplarında tepedeki değere yerel maksimum, çukurdaki değere yerel minimum denir.

::: proposition prop:pgr-level-touch (p eksi c'nin iki katlı kökü)
$c$ bir sayı olsun ve $a$, $p(x) - c$ polinomunun katlılığı çift sayı olan bir kökü olsun. O zaman $a$'nın yakınında $p$'nin grafiği $y = c$ doğrusunun bir yanında kalır ve ona $(a, c)$ noktasında değer. Katlılık tek sayı ise grafik $y = c$ doğrusunu $(a, c)$ noktasında keser.
:::

::: proof
@thm:pgr-cross-touch teoremini $p(x) - c$ polinomuna uygulayın. Bu polinomun değerleri, $p$'nin grafiği $y = c$ doğrusunun yukarısında olduğunda pozitif, altında olduğunda negatiftir.
:::

Demek ki bir tepede ya da çukurda $p(x) - c$ polinomunun katlılığı çift sayı olan bir kökü vardır. Burada $c$, tepedeki ya da çukurdaki değerdir. $c$'yi genel olarak bulmak için N1'deki türeve ihtiyacımız var. Ama grafikten $c$ için iyi bir tahmin çıkarsa, cebir yukarıdaki gibi bunu doğrulayabilir.

## Çift ve tek polinomlar

Simetri işi yarıya indirir. Çift polinomların grafiği $y$ eksenine göre, tek polinomların grafiği ise orijine göre simetriktir (@prop:eo-polynomial).

::: example ex:pgr-sketch-quartic (Çift bir dördüncü dereceden polinom)
$p(x) = x^4 - 5x^2 + 4$ polinomunun grafiğini kabaca çizin.

Polinom çifttir. $u = x^2$ alın: $u^2 - 5u + 4 = (u - 1)(u - 4)$. Böylece şunu elde ederiz:
$$ p(x) = (x^2 - 1)(x^2 - 4) = (x + 2)(x + 1)(x - 1)(x - 2). $$
$\pm 1$ ve $\pm 2$ olmak üzere dört basit kök vardır. $y$-keseni $p(0) = 4$'tür. Baş terim $x^4$ iki ucu da yukarı gönderir. Sağdan başlayarak işaretler: $(2, \infty)$ aralığında $+$, $(1, 2)$ aralığında $-$, $(-1, 1)$ aralığında $+$, $(-2, -1)$ aralığında $-$, $(-\infty, -2)$ aralığında $+$.

Çukurlar için $u$ cinsinden tam kareye tamamlayın: $p = \left(x^2 - \frac52\right)^2 - \frac94$. Böylece $p(x) \ge -\frac94$ olur ve eşitlik ancak ve ancak $x^2 = \frac52$, yani $x = \pm \sqrt{2.5} \approx \pm 1.58$ ise sağlanır. @fig:pgr-quartic içindeki grafik W biçimindedir.
:::

::: figure fig:pgr-quartic {fig=s17-pgr-quartic width=0.6}
$y = x^4 - 5x^2 + 4$ fonksiyonunun, $y$ eksenine göre simetrik grafiği. $x$ eksenini $\pm 1$'de ve $\pm 2$'de keser, $y$-keseni 4'tür. En alçak noktaları $x = \pm\sqrt{2.5}$'tedir; bu noktalarda $y = -\frac94$'tür.
:::

::: example ex:pgr-sketch-negative (Negatif bir baş katsayı)
$p(x) = -x^3 + 3x^2 - 4$ polinomunun grafiğini kabaca çizin.

Adaylar $\pm 1$, $\pm 2$ ve $\pm 4$'tür. Burada $p(-1) = 1 + 3 - 4 = 0$. $x + 1$'e bölmek $p(x) = (x + 1)(-x^2 + 4x - 4) = -(x + 1)(x - 2)^2$ verir. Kökler basit $-1$ ve iki katlı 2'dir. $y$-keseni $-4$'tür. Baş terim $-x^3$ şunu verir: solda yukarı, sağda aşağı. İşaretler: $(2, \infty)$ aralığında $-$, $(-1, 2)$ aralığında $-$, $(-\infty, -1)$ aralığında $+$. Grafik $-1$'de ekseni keser, eksenin altına iner, 2'de eksene aşağıdan değecek kadar yükselir ve yeniden iner. 2, $p(x) - 0$ polinomunun iki katlı kökü olduğundan, @prop:pgr-level-touch gereği $(2, 0)$ noktası bir tepedir.
:::

## Kaç dönüş var?

Bir yatay doğru, $n$ dereceli bir polinomun grafiğiyle en çok $n$ noktada kesişir (@cor:rft-horizontal). Bu, dalgalanmaları sınırlar. Üçüncü dereceden bir polinom W gibi görünemez: bir W, bazı yatay doğruları dört noktada keser. N1'de türev, $n$ dereceli bir polinomun grafiğinin en çok $n - 1$ dönüşü olduğunu gösterir. Kabaca bir çizim için, kesişme noktalarındaki bu sınır yanlış resimlerin çoğunu elemeye yeter.

::: pitfall pit:pgr-midpoint (Tepe tam ortada değildir)
Bir tepeyi ya da çukuru iki kökün tam ortasına koymak cazip gelir. $x^3 - 3x + 2$ için kökler $-2$ ve 1'dir ve ortadaki nokta $-0.5$'tir. Ama $p(-0.5) = 3.375$ iken tepe $p(-1) = 4$ değerindedir. Ortadaki noktayı değil, hesaplanmış değerleri ya da iki katlı kök yöntemini kullanın. İkinci dereceden bir polinomda, parabolün simetrisi yüzünden ortadaki nokta doğrudur. Daha yüksek derecelerde genellikle yanlıştır.
:::

::: check chk:pgr-sketch
1. $x^3 - x^2 - 4x + 4$ polinomunun grafiğini kabaca çizin. Önce çarpanlarına ayırın.
2. $x^2 (x - 3)$ polinomunun grafiğini kabaca çizin ve $(2, -4)$ noktasının, $x > 0$ için grafiğin en alçak noktası olduğunu gösterin. İpucu: $x^2 (x - 3) + 4$ polinomunu çarpanlarına ayırın.
3. Dördüncü dereceden bir polinomun grafiği neden hem $x$ eksenini tam üç noktada kesip hem de dördüncü bir kökte eksene değemez? Açıklayın.
:::
