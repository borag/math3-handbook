---
title: Alıştırmalar
source: content/C9-cryptography/10-learning-with-errors/exercises.md
source_hash: "0e379a9b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:latw-two-bases {level=1}
$(23, 14)$, $(37, 23)$ satırlarının ve $(4, 1)$, $(1, 3)$ satırlarının, $L = \{(x, y) \in \mathbb{Z}^2 : y \equiv 3x \pmod{11}\}$ örnek kafesinin iki tabanı olduğunu gösterin. @prop:latw-bases önermesindeki gibi, ikinci tabanı birinciye götüren, $\det U = \pm 1$ olan $U$ tam sayı matrisini bulun.
:::

::: exercise exr:latw-dual {level=1}
$B$'nin satırları $(1, 3)$ ve $(3, -2)$ olsun.

1. $D = (B^{-1})^{\mathsf T}$'yi hesaplayın ve satırlarının $\frac{1}{11}\{(u, v) \in \mathbb{Z}^2 : u + 3v \equiv 0 \pmod{11}\}$'de olduğunu kontrol edin.
2. $B$'nin iki satırını dik açıyla döndürün ve $11$'e bölün. $L^*$'ın bir tabanını elde ettiğinizi gösterin.
3. @sec:latw-opening kısmındaki genel olguyu ispatlayın: $\mathbb{R}^2$'deki bir $L$ kafesi için, dik açıyla döndürülüp $\det L$'ye bölünen $L$ kafesi $L^*$'dır.
:::

::: exercise exr:latw-regev-decrypt {level=1}
@ex:latw-regev-small içindeki anahtarı alın: $q = 29$, $n = 2$ ve $s = (5, 11)$ sırrı. $(u, v) = ((23, 21), 12)$ ve $(u, v) = ((25, 27), 17)$ şifreli metinlerini çözün. Her biri, iki bileşeni $1$ olan bir $x$ vektöründen yapılmıştır. $u$'dan ve $A$'nın sütunlarından $x$'i bulun ve her durumda $E$ toplam hatasını bulun.
:::

::: exercise exr:latw-no-errors {level=1}
$q = 11$ ve $n = 2$ olsun. Hatasız iki örnek, $b = 7$ ile $a = (5, 1)$ ve $b = 3$ ile $a = (2, 8)$'dir.

1. $11$ modülünde Gauss yok etmesiyle $s$ sırrını bulun.
2. Şimdi değerler, $\{-1, 0, 1\}$ içindeki hatalarla, $b = 6$ ve $b = 4$'tür. Aynı yok etmeyi yapın. Cevabı sizin $s$'nizden ne kadar uzaktır ve $1$ büyüklüğünde bir hata cevabı neden bu kadar uzağa taşır?
:::

::: exercise exr:latw-shortest {level=2}
@cor:latw-shortest sonucunu ispatlayın. Minkowski teoremini bir küpe uygulayın ve teoremdeki kesin eşitsizlikle nasıl başa çıktığınızı açıklayın.
:::

::: exercise exr:latw-regev-correct {level=2}
@prop:latw-regev-correct önermesini ispatlayın. Önce $c \equiv E + \mu \frac{q-1}{2} \pmod q$ olduğunu gösterin. Sonra $\mu = 0$ ve $\mu = 1$ durumlarını, $\mu = 1$ durumunda ayrıca $E$'nin işaretlerini ayrı ayrı ele alın. @sec:latw-regev kısmındaki $q = 521$ ile $E = -130$ durumunun neden yanlış çözüldüğünü açıklayın.
:::

::: exercise exr:latw-ajtai-hash {level=2}
@prop:latw-ajtai-hash önermesini ispatlayın. @ex:latw-sis içindeki gibi $A = (1, 2, 4, 7)$ ve $q = 11$ için, $f_A(x) = f_A(x')$ olan ve örneğin iki ikilisinden başka olan, farklı iki $x, x' \in \{0, 1\}^4$ girdisi bulun.
:::

::: exercise exr:latw-transference {level=2}
$\mathbb{R}^n$'deki tam ranklı her $L$ kafesi için $\lambda_1(L)\, \lambda_1(L^*) \le n$ olduğunu ispatlayın. Örnek kafes için iki tarafı hesaplayın.
:::

::: exercise exr:latw-primal {level=2}
@prop:latw-primal önermesini ispatlayın. (a) için $q\mathbb{Z}^m \subseteq \Lambda_q(A)$ olduğunu kullanın ve sınıfları sayın.
:::

::: exercise exr:latw-regev-numbers {level=2}
1. $\{-1, 0, 1\}$ içindeki hatalarla $n = 4$, $q = 97$ ve $m = 20$ olsun. Regev şemasının şifreyi her zaman doğru çözdüğünü ve @eq:latw-leftover sınırının hiçbir şey söylemediğini gösterin.
2. $n = 4$ ve $q = 97$ ile, @eq:latw-leftover sınırının en çok $2^{-20}$ olduğu en küçük $m$'yi bulun. $\{-1, 0, 1\}$ içindeki hatalar için hiçbir $m$'nin hem bu sınırı hem de @prop:latw-regev-correct güvencesini vermediğini gösterin.
3. @thm:latw-regev-worst-case teoreminin (b) maddesini $n = 256$ ve $q = 65\,537$ asalıyla alın. $\alpha$'yı, $\alpha q$'yu ve $0$'a yakın $c$ için en küçük $m$'yi hesaplayın. Toplam hatanın $\alpha q \sqrt m$ genişliğini $q/4$ ile karşılaştırın ve (a) maddesinin $\alpha q > 2\sqrt n$ koşulunu kontrol edin.
:::

::: exercise exr:latw-quadratic-form {level=3}
Örnek kafes $(1, 3)$ noktasını içerir ve $2 \cdot 1^2 + 3^2 = 11$'dir.

1. Örnek kafesteki her $(x, y)$ için $2x^2 + y^2$'nin $11$'in bir katı olduğunu gösterin.
2. Minkowski teoremini $2x^2 + y^2 < 22$ elipsine uygulayarak, bazı $x$ ve $y$ tam sayıları için $11 = 2x^2 + y^2$ olduğunu gösterin.
3. $p$, tek sayı olan ve $-2$'nin $p$ modülünde bir kare olduğu bir asal olsun. Bazı $x$ ve $y$ tam sayıları için $p = 2x^2 + y^2$ olduğunu ispatlayın.
:::

::: exercise exr:latw-babai {level=3}
@alg:latw-babai algoritmasının tabanı, LLL-indirgenmiş bir tabanın @eq:latw-lll-decay gereğince yaptığı gibi, her $i$ için $\lvert b_{i+1}^* \rvert^2 \ge \frac12 \lvert b_i^* \rvert^2$ koşulunu sağlasın. $w$ çıktısının $\lvert t - w \rvert \le 2^{n/2} \operatorname{dist}(t, L)$ eşitsizliğini sağladığını ispatlayın. $w$'nin ve en yakın bir $v$ noktasının katsayılarını karşılaştırın ve farklı oldukları en büyük indise bakın.
:::

::: exercise exr:latw-normal-form {level=3}
@prop:latw-normal-form önermesini ispatlayın. Sonra kısa sırlı $(A', b')$ örneği için bir çözücünün, baştaki $s$ sırrını nasıl geri verdiğini ve değişikliğin kaç örneğe mal olduğunu gösterin.
:::

::: exercise exr:latw-subset-sum {level=3}
$q > 2^{n^2}$ olan bir $q$ asalı alın, $s \in \{0, 1\}^n$ olsun ve LWE'nin hatasız bir örneği, düzgün dağılımlı $a \in \mathbb{Z}_q^n$ ve $b = \langle s, a \rangle \bmod q$ olsun. $K$ büyük bir tam sayı olsun ve $L \subset \mathbb{Z}^{n+2}$'nin taban satırları $i = 1, \ldots, n$ için $(e_i, 0, K a_i)$ ile $(0, 1, K b)$ ve $(0, 0, K q)$ olsun.

1. $(s, -1, 0) \in L$ olduğunu ve uzunluğunun en çok $\sqrt{n + 1}$ olduğunu gösterin.
2. $0 < \max_i \lvert y_i \rvert < q$ olan her sabit $y \in \mathbb{Z}^n$ için, $a$ üzerinden, $\langle y, a \rangle \equiv 0 \pmod q$ olma olasılığının $1/q$ olduğunu gösterin.
3. $R = 2^{(n+1)/2} \sqrt{n+1}$ olsun. En çok $(2R + 1)^{n+1}/q$ olasılıklı bir durum dışında, $L$'nin uzunluğu en çok $R$ ve son bileşeni $0$ olan her vektörünün $(s, -1, 0)$'ın bir tam sayı katı olduğunu gösterin.
4. Büyük $n$ ve $K > R$ için @alg:latw-lll algoritmasının çoğu $a$ için $s$'yi bulduğu sonucuna varın.
:::

::: exercise exr:latw-many-bits {level=3}
$S \in \mathbb{Z}_q^{\ell \times n}$ sırlardan oluşan bir matris olsun ve açık anahtar, $B = SA + E \bmod q$ olmak üzere $(A, B)$ olsun; burada $E \in \mathbb{Z}^{\ell \times m}$'nin elemanları $\chi$'den gelir. $\mu \in \{0, 1\}^\ell$'yi şifrelemek için $x \in \{0, 1\}^m$ çekin ve $u = A x^{\mathsf T}$ ile $v = B x^{\mathsf T} + \mu^{\mathsf T} \frac{q-1}{2}$ gönderin.

1. Şifre çözmeyi yazın ve $E$'nin her satırı @prop:latw-regev-correct koşulunu sağladığında $\mu$'yü döndürdüğünü ispatlayın.
2. $\mu_0 \ne \mu_1$ olan iki mesajı sabit tutun. Bunlar için, karar LWE'nin $B$'nin her satırına ve her mesaja bir tane düşen $2\ell$ algoritmasıyla ve $\lvert Y \rvert = q^{n + \ell}$ için artık özet terimiyle, @thm:latw-regev-secure içindekine benzer bir sınır ispatlayın.
3. $n = 4$, $q = 521$ ve $\ell = 4$ olsun. Artık özet teriminin en çok $2^{-20}$ olduğu en küçük $m$'yi bulun ve $\{-1, 0, 1\}$ içindeki hatalarla şemanın şifreyi yine her zaman doğru çözdüğünü kontrol edin.
4. Anahtarın ve bir şifreli metnin uzunluğunu @def:latw-regev şemasının $\ell$ kopyasıyla karşılaştırın.
:::

::: exercise exr:latw-search-decision {level=3}
1. @thm:latw-search-decision teoreminde $n = 4$, $q = 97$, $m = 20$, $\varepsilon = 0.1$ ve $\delta = 0.01$ olsun. $N$'yi, $\mathcal{D}$'nin çalıştırma sayısını ve örnek sayısını hesaplayın.
2. İspat, her grupta sırra yeni, düzgün dağılımlı bir $t$ ekler. $t$ olmadan ispatın başarısız olduğu bir ayırt edici verin.
3. $q = 16$ olsun. İspatın hangi adımı, hangi $g$ tahminleri için başarısız olur?
:::

::: exercise exr:latw-ajtai {level=4 source=ajtai1996}
@thm:latw-ajtai teoreminden sonra gelen planı doldurun. $L$'nin tabanı $B$ olsun ve $S$, $L$'nin hepsinin uzunluğu en çok $\ell$ olan $n$ bağımsız vektörünün bir kümesi olsun. $D_{L, s}$'den $v_1, \ldots, v_m$ çekin ve $a_i = v_i B^{-1} \bmod q$, $A$'nın sütunları olsun.

1. $A$ için SIS'in bir $z$ çözümünün, $\lvert w \rvert \le \beta \sqrt m \max_i \lvert v_i \rvert / q$ olmak üzere, $L$'nin $w = \frac1q \sum_i z_i v_i$ vektörünü verdiğini gösterin.
2. $s \ge q\, \eta_\varepsilon(L)$ olduğunda $A$'nın düzgün dağılıma uzaklığının en çok $m \varepsilon/(1 - \varepsilon)$ olduğunu gösterin.
3. $S$'nin her $s \ge \ell \sqrt{\ln n}$ için $D_{L, s}$'den örneklemeye izin verdiğini ve ihmal edilebilir olasılıklı bir durum dışında örneklerin uzunluğunun en çok $s \sqrt n$ olduğunu verilmiş kabul edin. Hangi $q$ için $\lvert w \rvert \le \ell/2$ olur?
4. Adımların neden ancak $\ell$ en çok $\beta \cdot \mathrm{poly}(n)\, \lambda_n(L)$ olduğunda durduğunu, @eq:latw-smoothing-upper eşitsizliğini kullanarak açıklayın. Yeni $w$ vektörlerinin $\mathbb{R}^n$'yi germesi için daha ne ispatlanmalıdır?
:::

::: exercise exr:latw-peikert {level=4 source=peikert2009}
Bu alıştırma, @sec:latw-worst-case kısmındaki testi ayrıntılarıyla işler. $M$, $\mathbb{R}^n$'de tam ranklı bir kafes olsun ve $\mathcal{O}$, $M$ üzerinde $\mathrm{BDD}_d$'yi çözsün.

1. $P$, $M$'nin bir tabanının hücresi olsun. $\mathcal{O}'(x) = \mathcal{O}(x \bmod P) + (x - x \bmod P)$'nin de $\mathrm{BDD}_d$'yi çözdüğünü ve her $u \in M$ için $\mathcal{O}'(x + u) = \mathcal{O}'(x) + u$ olduğunu gösterin.
2. Test, $0$ merkezli ve $d$ yarıçaplı yuvardan düzgün dağılımla $z$ çeker ve $\mathcal{O}'(z) = 0$ ise kabul eder. $\lambda_1(M) > 2d$ olduğunda testin her zaman kabul ettiğini gösterin.
3. $u \in M$ sıfırdan farklı olsun. $d$ yarıçaplı, $0$ ve $-u$ merkezli yuvarlar üzerindeki düzgün dağılımların toplam varyasyon uzaklığının en çok $n \lvert u \rvert/(2d)$ olduğunu gösterin. $d - \lvert u \rvert/2$ yarıçaplı ve $-u/2$ merkezli yuvarı kullanın.
4. Testin en çok $\frac12 + \frac{n \lvert u \rvert}{4d}$ olasılıkla kabul ettiğini gösterin. Testin $\lambda_1(M) \le d/n$'yi $\lambda_1(M) > 2d$'den ayırt ettiği sonucuna varın.
5. Testin, $L = M^*$ için @prop:latw-bdd-lwe ile birleştirildiğinde neden yaklaşık $2^{n/2}$ büyüklüğünde bir $q$ modülü gerektirdiğini sözle açıklayın.
:::

::: exercise exr:latw-nonce-compute {level=2 compute=true}
@alg:latw-nonce-attack algoritmasını programlayın ya da bölümün Go paketini kullanın. @ex:latw-nonce içindeki eğriyi kullanın.

1. Nonce'lar $K = 256$'nın altındayken, $4$'ten $10$'a kadar her $m$ için $200$ deneme yapın ve oranlarınızı @ex:latw-nonce içindeki tabloyla karşılaştırın.
2. $K = 128$ (bilinen üç bit) ve $K = 512$ (bilinen bir bit) ile yineleyin. En az $\%95$ başarı oranı için her durum kaç imza gerektirir?
3. Sayılarınızı yanlış kısa vektörlerin sayısı olan $1020\, (K/1021)^m$ ile karşılaştırın ve $K = 512$ için sonucu açıklayın.
:::

::: exercise exr:latw-lean {level=2 lean=true}
Düzlemde, alanı $44 = 4 \det L$'den büyük olan dışbükey ve simetrik bir kümenin örnek kafesin sıfırdan farklı bir noktasını içerdiğini Lean'de ispatlayın. Örnek kafesi, alanları $11$'e bölen $(x, y) \mapsto (x, (y - 3x)/11)$ doğrusal dönüşümüyle $\mathbb{Z}^2$ üzerine gönderin ve Minkowski teoreminin Mathlib'deki biçimini, `exists_ne_zero_mem_lattice_of_measure_mul_two_pow_lt_measure`'ı kullanın.

```lean
import Mathlib.MeasureTheory.Group.GeometryOfNumbers
import Mathlib.MeasureTheory.Measure.Lebesgue.EqHaar
import Mathlib.Algebra.Module.ZLattice.Basic

open MeasureTheory in
example (C : Set (Fin 2 → ℝ))
    (hsym : ∀ x ∈ C, -x ∈ C) (hconv : Convex ℝ C)
    (hvol : 44 < volume C) :
    ∃ p : Fin 2 → ℤ, p ≠ 0 ∧ (11 : ℤ) ∣ p 1 - 3 * p 0 ∧
      (fun i => (p i : ℝ)) ∈ C := by
  sorry
```
:::
