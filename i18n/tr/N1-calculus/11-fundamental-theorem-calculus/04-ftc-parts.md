---
title: Kısmi integrasyon
source: content/N1-calculus/11-fundamental-theorem-calculus/04-ftc-parts.md
source_hash: "706ec07a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Türev için her kural, ikinci biçim aracılığıyla integral için de bir kural verir. Çarpım kuralı kısmi integrasyonu verir.

::: theorem thm:integration-by-parts (Kısmi integrasyon)
$f$ ve $g$, $[a, b]$ üzerinde türevlenebilir olsun ve $f'$ ile $g'$ de $[a, b]$ üzerinde integrallenebilir olsun. O zaman
$$ \int_a^b f(x) \, g'(x) \, dx = \big[ f g \big]_a^b - \int_a^b f'(x) \, g(x) \, dx . $$ {#eq:ftc-parts}
:::

::: proof
Çarpım kuralı (@thm:derivative-rules), $[a, b]$ aralığının her noktasında $(fg)' = f'g + fg'$ verir. Uç noktalarda aynı ispat tek yönlü türevler için de geçerlidir. $f$ ve $g$ süreklidir (@thm:differentiable-continuous), bu yüzden integrallenebilirdir. İntegrallenebilir fonksiyonların çarpımı integrallenebilirdir (@exr:ri-product), dolayısıyla $f'g$ ve $fg'$ integrallenebilirdir ve doğrusallık gereğince toplamları $(fg)'$ de integrallenebilirdir. İkinci biçimi (@thm:ftc-second) $fg$ için uygularsak
$$ \int_a^b f'g + \int_a^b fg' = [fg]_a^b , $$
elde ederiz. Bu, @eq:ftc-parts eşitliğidir. $f'$ ve $g'$ sürekli ise çarpımlar da süreklidir ve @exr:ri-product alıştırmasına gerek kalmaz.
:::

::: lean thm:integration-by-parts
:::

## Resim

@fig:ftc-parts-area, kuralı artan fonksiyonlar için gösteriyor. $u = f(x)$ ve $v = g(x)$ yazın. $x$, $a$'dan $b$'ye giderken $(u, v)$ noktası bir eğri boyunca $(u(a), v(a))$ noktasından $(u(b), v(b))$ noktasına gider. $\int v \, du$ integrali eğrinin altındaki alandır, $\int u \, dv$ integrali ise eğrinin solundaki alandır. İki bölge ve köşedeki küçük dikdörtgen, büyük dikdörtgeni doldurur:
$$ \int v \, du + \int u \, dv = u(b) v(b) - u(a) v(a) . $$
@eq:ftc-parts eşitliğindeki gösterimle $\int v \, du = \int_a^b g f'$ ve $\int u \, dv = \int_a^b f g'$ olur.

::: figure fig:ftc-parts-area {fig=n1-parts-area width=0.7}
$u$, $0.6$'dan $2$'ye giderken $v = 0.4 + 0.5u^2$ eğrisi. Eğrinin altındaki alan $\int v \, du = 1393/750 \approx 1.8573$, solundaki alan ise $\int u \, dv = 1946/750 \approx 2.5947$'dir. Toplamları $4.452 = 2 \cdot 2.4 - 0.6 \cdot 0.58$'dir: büyük dikdörtgenden küçük dikdörtgen çıkarılmıştır.
:::

## Nasıl kullanılır

Kural, bir türevi bir çarpandan diğerine taşır. $f'$, $f$'den daha basitse ve öbür çarpanın bir $g$ ters türevini biliyorsanız işe yarar. Kuralda $g'$ çarpanını siz seçersiniz ve $g$'yi bir ters türev olarak bulursunuz.

::: example ex:ftc-parts-polynomial (Polinomların çarpımı)
$\int_0^1 x (1 - x)^4 \, dx$ integralini hesaplamak için $f(x) = x$ ve $g'(x) = (1 - x)^4$ alın; $g(x) = -(1 - x)^5/5$ olur. Zincir kuralıyla kontrol edin: $g'(x) = -\tfrac15 \cdot 5 (1 - x)^4 \cdot (-1) = (1 - x)^4$. O zaman
$$ \int_0^1 x (1 - x)^4 \, dx = \Big[ -\frac{x (1 - x)^5}{5} \Big]_0^1 + \frac15 \int_0^1 (1 - x)^5 \, dx = 0 + \frac15 \cdot \Big[ -\frac{(1 - x)^6}{6} \Big]_0^1 = \frac{1}{30} . $$
$(1 - x)^4$'ü açıp beş kuvvetin integralini alabilirsiniz, ama kural daha kısadır ve $(1 - x)^{40}$ için çok daha kısadır.
:::

::: example ex:ftc-parts-recursion (Bir özyineleme)
$n \ge 0$ için $I_n = \int_0^1 (1 - x^2)^n \, dx$ olsun. O zaman $I_0 = 1$. $n \ge 1$ için $f(x) = (1 - x^2)^n$ ve $g'(x) = 1$, $g(x) = x$ alın. O zaman $f'(x) = -2n x (1 - x^2)^{n-1}$ olur ve sınır terimi $[x (1 - x^2)^n]_0^1 = 0$'dır. Yani
$$ I_n = 2n \int_0^1 x^2 (1 - x^2)^{n-1} \, dx = 2n \int_0^1 \big( 1 - (1 - x^2) \big) (1 - x^2)^{n-1} \, dx = 2n (I_{n-1} - I_n) . $$
Böylece $(2n + 1) I_n = 2n \, I_{n-1}$ olur ve
$$ I_1 = \tfrac23 , \qquad I_2 = \tfrac45 \cdot \tfrac23 = \tfrac{8}{15} , \qquad I_3 = \tfrac67 \cdot \tfrac{8}{15} = \tfrac{16}{35} . $$
@exr:ftc-wallis-integrals genel formülü bulur ve Bölüm 12 aynı özyinelemeyi Wallis çarpımı için kullanır.
:::

İkinci örnek sık görülen bir örüntüyü gösterir. Kural, başladığınız integrali geri verir ve siz de denklemi bu integral için çözersiniz. Bölüm 12 bu örüntüyü $\exp(x) \sin(x)$ integrali için kullanır.

::: example ex:ftc-parts-sine (Sinüslü bir çarpım)
$\sin' = \cos$ ve $\cos' = -\sin$ olan Bölüm 16'daki $\sin$ ve $\cos$ fonksiyonlarıyla $f(x) = x$ ve $g'(x) = \sin x$, $g(x) = -\cos x$ alın. O zaman
$$ \int_0^\pi x \sin x \, dx = \big[ -x \cos x \big]_0^\pi + \int_0^\pi \cos x \, dx = \pi + [\sin x]_0^\pi = \pi . $$
:::

::: pitfall pit:ftc-parts-wrong-choice
Kural hangi çarpanın $f$, hangisinin $g'$ olduğunu belirlemez. @ex:ftc-parts-polynomial örneğinde diğer seçim, yani $f(x) = (1 - x)^4$ ve $g'(x) = x$, sağ tarafta $x^2 (1 - x)^3$ integralini verir ve bu, soldaki integralden daha zordur. Yeni integral daha zorsa geri dönün ve rolleri değiştirin.
:::

::: check chk:ftc-parts
1. $\int_0^1 x (1 - x)^3 \, dx$ integralini kısmi integrasyonla hesaplayın.
2. @ex:ftc-parts-recursion örneğindeki özyinelemeyi kullanarak $I_4$'ü bulun.
3. $f$ ve $g$, @thm:integration-by-parts teoreminde olduğu gibi olsun ve $f(a) = f(b) = 0$ olsun. $\int_a^b f g' = -\int_a^b f' g$ olduğunu gösterin.
:::
