---
title: Alıştırmalar
source: content/S23-vectors-and-complex-numbers/10-roots-of-unity/exercises.md
source_hash: "f0fa0b9e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:uni-list {level=1}
Birim kökleri $a + bi$ biçiminde yazın ve her kümeyi düzlemde çizin.

(a) Altıncı dereceden birim kökler. (b) Sekizinci dereceden birim kökler. (c) $a \ge 0$ ve $b \ge 0$ olan on ikinci dereceden birim kökler.
:::

::: exercise exr:uni-powers {level=1}
$n = 7$ ve $\omega = \cos\frac{2\pi}{7} + i\sin\frac{2\pi}{7}$ olsun. Her sayıyı $0 \le k \le 6$ olacak şekilde $\omega^k$ biçiminde yazın.

(a) $\omega^{15}$ (b) $\omega^{-3}$ (c) $\omega^{50}$ (d) $\overline{\omega^5}$ (e) $\omega^4\,\omega^6$
:::

::: exercise exr:uni-cube-roots {level=1}
Her sayının bütün küpköklerini bulun. (a) ve (b) için kökleri $a + bi$ biçiminde, (c) için kökleri kutupsal biçimde verin.

(a) $27$ (b) $-i$ (c) $1 + i$
:::

::: exercise exr:uni-square-roots {level=1}
@ex:uni-square-root örneğindeki yöntemle karekökleri $a + bi$ biçiminde bulun.

(a) $-3 - 4i$ (b) $8 - 6i$ (c) $2i$
:::

::: exercise exr:uni-is-root {level=1}
Bu sayılardan hangileri birim köktür? Birim kök olan her sayı için $z^n = 1$ olacak şekilde en küçük $n \ge 1$ değerini verin.

(a) $-1$ (b) $i$ (c) $\frac{1 + i}{\sqrt{2}}$ (d) $1 + i$ (e) $\frac{-1 + \sqrt{3}\,i}{2}$ (f) $\frac{1 + i}{2}$
:::

::: exercise exr:uni-quadratic {level=2}
Denklemleri çözün ve her birinin bir çözümünü yerine koyarak kontrol edin.

(a) $z^2 - (3 + i)\,z + (2 + 2i) = 0$ (b) $z^2 + iz + 2 = 0$
:::

::: exercise exr:uni-z6 {level=2}
$z^6 + 7z^3 - 8 = 0$ denklemini çözün. Altı çözümün hepsini $a + bi$ biçiminde verin. (Önce $u = z^3$ alın.)
:::

::: exercise exr:uni-sum-cos7 {level=2}
$\cos\frac{2\pi}{7} + \cos\frac{4\pi}{7} + \cos\frac{6\pi}{7} = -\frac{1}{2}$ olduğunu ispatlayın.
:::

::: exercise exr:uni-power-sums {level=2}
$\omega = \cos 60^\circ + i\sin 60^\circ$ olsun. Gerekçeleriyle hesaplayın:

(a) $1 + \omega^2 + \omega^4$ (b) $\omega + \omega^3 + \omega^5$ (c) $\sum_{k = 0}^{5} \omega^{3k}$ (d) $(1 + \omega)(1 + \omega^5)$
:::

::: exercise exr:uni-primitive-list {level=2}
$n = 6$, $n = 8$ ve $n = 10$ için, $0 \le k \le n - 1$ olan ve $\omega^k$ sayısını ilkel bir $n$. dereceden birim kök yapan $k$ sayılarını sıralayın. Her durumda kaç ilkel kök vardır? İlkel altıncı dereceden birim kökleri $a + bi$ biçiminde yazın.
:::

::: exercise exr:uni-hexagon {level=2}
Düzgün bir altıgenin merkezi $2 + i$, bir köşesi $4 + i$'dir. Diğer beş köşesini $a + bi$ biçiminde, tam değerlerle bulun.
:::

::: exercise exr:uni-third-vertex {level=2}
$a = 1 + i$ ve $b = 4 + 2i$ olsun. $a$, $b$, $c$ noktalarının bir eşkenar üçgenin köşeleri olduğu iki $c$ noktasını bulun.
:::

::: exercise exr:uni-z4-real {level=2}
(a) $z^4 = -4$ denklemini çözün.

(b) $(z - (1 + i))(z - (1 - i))$ ve $(z + 1 - i)(z + 1 + i)$ çarpımlarını yapın. İki sonucun çarpımının $z^4 + 4$ olduğunu gösterin. Demek ki $z^4 + 4$, gerçek katsayılı iki ikinci dereceden çarpanın çarpımıdır.
:::

::: exercise exr:uni-cos-sum-alpha {level=3}
$n \ge 2$ olsun ve $\alpha$ bir gerçek sayı olsun. Şunu ispatlayın:
$$ \sum_{k = 0}^{n - 1} \cos\left(\alpha + \frac{2\pi k}{n}\right) = 0 \quad\text{ve}\quad \sum_{k = 0}^{n - 1} \sin\left(\alpha + \frac{2\pi k}{n}\right) = 0. $$
:::

::: exercise exr:uni-golden {level=3}
(a) Beşinci dereceden birim köklerin oluşturduğu düzgün beşgende, $1$ noktasından $\omega^2$ noktasına giden köşegenin uzunluğu $|1 - \omega^2|$'dir. Köşegenin kenara oranının $\frac{1 + \sqrt{5}}{2}$ olduğunu ispatlayın.

(b) Buradan $\cos 36^\circ = \frac{1 + \sqrt{5}}{4}$ olduğunu çıkarın.
:::

::: exercise exr:uni-order-divides {level=3}
$\zeta$ bir $n$. dereceden birim kök olsun ve $d$, $\zeta^d = 1$ olacak şekilde en küçük $d \ge 1$ doğal sayısı olsun. $d$'nin $n$'yi böldüğünü ve $\zeta$'nın ilkel $d$. dereceden birim kök olduğunu ispatlayın. @fig:unity-primitive içindeki on ikinci dereceden birim kökler için $12 = 1 + 1 + 2 + 2 + 2 + 4$ sayımını kontrol edin.
:::

::: exercise exr:uni-circle-triangle {level=3}
$a$, $b$, $c$ birim çember üzerinde olsun ve $a + b + c = 0$ olsun. $abc$ üçgeninin eşkenar olduğunu ispatlayın.
:::

::: exercise exr:uni-sum-squares {level=3}
$n \ge 2$ olsun ve $z$ birim çemberin bir noktası olsun. $z$ noktasının $1, \omega, \dots, \omega^{n - 1}$ köşelerine uzaklıklarının karelerinin toplamının $2n$ olduğunu ispatlayın. Cevap $z$'ye bağlı değildir.
:::

::: exercise exr:uni-binomial {level=4 source=andreescu2005}
$n \ge 1$ olsun. Şunu ispatlayın:
$$ \binom{n}{0} + \binom{n}{3} + \binom{n}{6} + \dots = \frac{1}{3}\left(2^n + 2\cos\frac{n\pi}{3}\right), $$
burada soldaki toplam, $k$ sayısı 3'ün katı olan $\binom{n}{k}$ binom katsayıları üzerinden alınır.
:::

::: exercise exr:uni-napoleon {level=4 source=coxeter1967}
Bir üçgenin her kenarının dışına bir eşkenar üçgen çizin. Bu üç eşkenar üçgenin merkezlerinin bir eşkenar üçgenin köşeleri olduğunu ispatlayın.
:::

## Konuşalım

1. Bir arkadaşınız $i = \sqrt{-1}$ yazıyor, sonra $\sqrt{-1}\,\sqrt{-1} = \sqrt{1} = 1$ yazıyor. Hatayı @pit:uni-root-sign yardımıyla bulun ve negatif sayıların karekökünü yazmak için ortak bir yol belirleyin.
2. $n$. dereceden birim köklerin neden düzgün bir çokgenin köşeleri olduğunu bir arkadaşınıza açıklayın. $\omega$ ile yapılan dönmeyi kullanın, sinüs ve kosinüs formüllerini kullanmayın.
3. Gerçek $x^n = 1$ denkleminin bir ya da iki çözümü vardır, karmaşık $z^n = 1$ denkleminin ise $n$ çözümü vardır. $y = x^n - 1$ grafiği diğer çözümleri neden göstermez ve onları hangi resim gösterir?
4. Proje: on ikinci dereceden birim kökleri bir çember üzerinde işaretleyin. 1'den 6'ya kadar her $m$ için $1$ noktasından başlayın ve her noktayı $m$ adım ilerideki noktaya bağlayın. Hangi $m$ değerleri için tek bir kapalı yol on iki noktanın hepsinden geçer? @prop:uni-primitive ile karşılaştırın.
