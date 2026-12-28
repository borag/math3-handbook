---
title: "Bir fonksiyonu parçalarına ayırmak"
source: content/S17-functions-and-graphs/05-composite-functions/04-fcomp-split.md
source_hash: "47f05656"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şimdiye kadar verilen iki makineden bir bileşke fonksiyon kurduk. Çoğu zaman iş tersine işler. Bir formül görürüz ve içinde bir dizi basit makine tanırız. Bu bakış, grafik çizmeye, görüntü kümesini bulmaya ve denklemleri çözmeye yardım eder.

## İç ve dış fonksiyonlar

Bir formülü parçalarına ayırmak için şunu sorun: hesap makinesi en son neyi hesaplardı? Bu işlem dış fonksiyondur, etki ettiği ifade de iç fonksiyondur.

::: example ex:fcomp-split (Makineleri bulun)
(a) $F(x) = (2x + 1)^5$ için son adım beşinci kuvvettir. Demek ki $F = g \circ f$ olur ve $f(x) = 2x + 1$, $g(u) = u^5$ alınır.

(b) $G(x) = \sqrt{x^2 + 9}$ için son adım kök almaktır. Demek ki $G = g \circ f$ olur ve $f(x) = x^2 + 9$, $g(u) = \sqrt u$ alınır.

(c) $H(x) = \frac{1}{(x - 3)^2}$ için üç adım vardır: 3 çıkarmak, karesini almak ve çarpmaya göre tersini almak. Demek ki $H = k \circ g \circ f$ olur ve $f(x) = x - 3$, $g(u) = u^2$, $k(v) = \frac1v$ alınır. İki makine de kullanabiliriz: $f(x) = x - 3$ ve $q(u) = \frac{1}{u^2}$.
:::

Ayrılış tek türlü değildir. (c) maddesi, bir fonksiyonun iki ayrılışını gösteriyor. Bir de işe yaramayan $F = F \circ \mathrm{id}$ ayrılışı vardır. İyi bir ayrılış, iyi tanıdığımız makineleri kullanır.

Bölüm 2'nin birleşik hareketleri, bir ayrılış olarak kısaca anlatılabilir. $f$ bir fonksiyon, $a \ne 0$, $b \ne 0$, $h$ ve $k$ da birer sayı olsun.

::: proposition prop:fcomp-combined (Birleşik hareketler tek bir dizi olarak)
$B(x) = b(x - h)$ ve $A(u) = au + k$ olsun. O hâlde $b(x - h)$ değeri $f$'nin tanım kümesinde olan her $x$ için $a f\big(b(x - h)\big) + k = (A \circ f \circ B)(x)$ olur.
:::

::: proof
@thm:fcomp-assoc ve @def:fcomp-composition gereği $(A \circ f \circ B)(x) = A\Big(f\big(B(x)\big)\Big) = A\Big(f\big(b(x - h)\big)\Big) = a f\big(b(x - h)\big) + k$ olur. $A$ ve $B$ her gerçek girdiyi aldığından, $A \circ f \circ B$ fonksiyonunun tanım kümesi tam olarak $B(x)$ değeri $f$'nin tanım kümesinde olan $x$'lerden oluşur.
:::

Demek ki @thm:tr-combined içindeki her fonksiyon, asıl $f$ fonksiyonunun öncesine bir doğrusal makine, sonrasına bir doğrusal makine eklenmiş hâlidir. $f$'den önce gelen $B$ makinesi grafiği yatay yönde öteler ve uzatır, $b < 0$ ise yansıtır da. $f$'den sonra gelen $A$ makinesi grafiği düşey yönde öteler ve uzatır, $a < 0$ ise yansıtır da.

## Denklemleri yerine koyarak çözmek

$g(f(x)) = c$ biçimindeki bir denklem iki kolay adıma ayrılır. Önce $g(u) = c$ dış denklemini $u$ için çözün. Sonra bulunan her $u$ çözümü için $f(x) = u$ iç denklemlerini çözün.

::: proposition prop:fcomp-solve (Önce dışı, sonra içi çözün)
$u_1, u_2, \dots, u_m$ sayıları $g(u) = c$ denkleminin bütün çözümleri olsun. $f$'nin tanım kümesindeki bir $x$ sayısı, $g(f(x)) = c$ denklemini ancak ve ancak bir $i$ için $f(x) = u_i$ ise sağlar.
:::

::: proof
$x$, $f$'nin tanım kümesinde olsun. $g(f(x)) = c$ ise $u = f(x)$ sayısı $g(u) = c$ denklemini sağlar, yani $u$ sayısı $u_i$'lerden biridir. Tersine, $f(x) = u_i$ ise $g(f(x)) = g(u_i) = c$ olur.
:::

S15, Bölüm 8'deki $ax^4 + bx^2 + c = 0$ biçimindeki denklemler (@def:qf-biquadratic) bu türdendir ve iç fonksiyonları $x^2$'dir.

::: example ex:fcomp-biquadratic (İkinci dereceden denkleme dönüşen bir denklem)
$x^4 - 5x^2 + 4 = 0$ denklemini çözün.

Burada sol taraf $g(f(x))$ biçimindedir, $f(x) = x^2$ ve $g(u) = u^2 - 5u + 4 = (u - 1)(u - 4)$ alınır. $g(u) = 0$ dış denkleminin çözümleri $u = 1$ ve $u = 4$'tür. $x^2 = 1$ ve $x^2 = 4$ iç denklemleri $x = \pm 1$ ve $x = \pm 2$ verir. Demek ki dört çözüm vardır: $-2$, $-1$, 1 ve 2.
:::

İç fonksiyon herhangi bir fonksiyon olabilir. Bir denklemde aynı ifade birkaç kez geçiyorsa, o ifade iç fonksiyon için iyi bir seçimdir.

::: example ex:fcomp-substitute (Tekrar eden bir ifade)
$(x^2 - 2x)^2 - 2(x^2 - 2x) - 3 = 0$ denklemini çözün.

$x^2 - 2x$ ifadesi iki kez geçiyor. $f(x) = x^2 - 2x$ ve $g(u) = u^2 - 2u - 3 = (u - 3)(u + 1)$ alın. Dış denklem $u = 3$ ya da $u = -1$ verir. @fig:fcomp-split iki adımı da gösteriyor.

$x^2 - 2x = 3$ iç denklemi $x^2 - 2x - 3 = 0$ verir, yani $(x - 3)(x + 1) = 0$. Demek ki $x = 3$ ya da $x = -1$ olur. $x^2 - 2x = -1$ iç denklemi $(x - 1)^2 = 0$ verir, yani $x = 1$ olur. Çözümler $-1$, 1 ve 3'tür. Denklemi açarsak dördüncü dereceden bir denklem elde ederiz. Ayırma bundan kurtarır.
:::

::: figure fig:fcomp-split {fig=s17-fcomp-split width=1}
(a) $g(u) = u^2 - 2u - 3$ dış fonksiyonunun kökleri $u = -1$ ve $u = 3$'tür. (b) $f(x) = x^2 - 2x$ iç fonksiyonunun grafiği $y = 3$ doğrusunu $x = -1$ ve $x = 3$ için keser, $y = -1$ doğrusuna ise $x = 1$ için teğettir.
:::

::: pitfall pit:fcomp-inner-range (Dış denklemin bir kökü erişilemez olabilir)
$x^4 + 3x^2 - 4 = 0$ denklemini çözün. $u = x^2$ alınca dış denklem $u^2 + 3u - 4 = (u + 4)(u - 1) = 0$ olur, yani $u = -4$ ya da $u = 1$. $x^2 = -4$ iç denkleminin gerçek çözümü yoktur, çünkü $x^2$ fonksiyonunun görüntü kümesi $[0, \infty)$ aralığıdır. Yalnızca $x^2 = 1$ çözüm verir: $x = \pm 1$. Dış denklemin bir kökü, ancak iç fonksiyonun görüntü kümesinde yer alıyorsa işe yarar.
:::

::: check chk:fcomp-split
1. $\sqrt{3x - 2}$, $(x^2 + 1)^3$ ve $\frac{2}{x + 5}$ ifadelerini $g \circ f$ biçiminde yazın.
2. $-2(x + 1)^2 + 3$ ifadesini, $f(x) = x^2$ ve doğrusal $A$ ile $B$ için $A \circ f \circ B$ biçiminde yazın.
3. $x^4 - 10x^2 + 9 = 0$ ve $x^4 + x^2 - 2 = 0$ denklemlerini çözün.
:::
