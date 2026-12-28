---
title: Alıştırmalar
source: content/C4-optimization/05-linear-programming/exercises.md
source_hash: "62bdaf80"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:lpsx-standard-form {level=1}
“$2x_1 - x_2 + x_3$ ifadesini maksimize edin; kısıtlar: $x_1 + x_2 \ge 1$, $x_1 - x_3 \le 4$, $x_2 + x_3 = 3$, $x_1 \ge 0$, $x_3 \ge 0$, $x_2$ serbest” problemini @eq:lpsx-standard standart biçiminde yazın. $A$, $b$ ve $c$'yi verin ve hangi değişkenlerin aylak, artık ya da bölünmüş değişken olduğunu söyleyin.
:::

::: exercise exr:lpsx-basic-solutions {level=1}
@eq:lpsx-diet-standard diyet problemi için, olurlu olmayan altı tabanın temel çözümlerini hesaplayın. Bunların her biri, @fig:lpsx-opening içindeki $x_1 = 0$, $x_2 = 0$ ve $s_i = 0$ beş doğrusundan ikisinin kesiştiği bir noktadır. İki doğruyu adlandırın ve noktanın hangi gereksinimleri karşılamadığını söyleyin.
:::

::: exercise exr:lpsx-dual-max {level=1}
“$x_1 + x_2$ ifadesini maksimize edin; kısıtlar: $x_1 + 2x_2 \le 4$, $3x_1 + x_2 \le 6$, $x \ge 0$” probleminin dualini @sec:lpsx-duality içindeki tabloyla yazın. Primal problemi çizerek çözün, dual çözümü tamamlayıcı gevşeklikle bulun ve iki değerin aynı olduğunu kontrol edin.
:::

::: exercise exr:lpsx-transport-small {level=2}
Arzları $10$ ve $15$ olan iki fabrika, talepleri $12$ ve $13$ olan iki pazara birim maliyetleri $c_{11} = 2$, $c_{12} = 4$, $c_{21} = 3$ ve $c_{22} = 1$ ile hizmet veriyor. Olurlu planların tek parametreli bir doğru parçası oluşturduğunu gösterin ve en ucuz planı bulun. Sonra @prop:lpsx-transport-dual gereğince onun optimal olduğunu kanıtlayan $w$ ve $v$ fiyatlarını bulun.
:::

::: exercise exr:lpsx-phase-one-example {level=2}
“$x_1 + 2x_2 + x_3$ ifadesini minimize edin; kısıtlar: $x_1 + x_2 + x_3 = 4$, $x_1 - x_2 + 2x_3 = 1$, $x \ge 0$” problemini Dantzig kuralıyla iki aşamalı yöntemle çözün. Birinci aşamanın noktalarını ve değerlerini, ikinci aşamanın optimal noktasını verin.
:::

::: exercise exr:lpsx-rps {level=2}
Taş, kâğıt, makas oyununun bir çeşidinde, makası yenen taş $1$ yerine $2$ kazanıyor. $P$ matrisini yazın ve değerin hâlâ $0$ olduğunu gösterin. Satır oyuncusunun optimal stratejisini bulun ve @eq:lpsx-minimax ile kontrol edin.
:::

::: exercise exr:lpsx-complementary-check {level=2}
“$5x_1 + 4x_2 + 6x_3$ ifadesini minimize edin; kısıtlar: $x_1 + x_2 + 2x_3 \ge 4$, $2x_1 + x_2 + x_3 \ge 5$, $x \ge 0$” için biri $x = (2, 0, 1)$ noktasının optimal olduğunu iddia ediyor. Tamamlayıcı gevşekliği kullanarak olabilecek tek dual çözüm $y$'yi bulun, onun dual olurlu olduğunu kontrol edin ve sonucu söyleyin.
:::

::: exercise exr:lpsx-beale-pivots {level=2}
@eq:lpsx-beale Beale örneğinde Dantzig kuralının ilk üç pivotunu uygulayın. Her pivottan sonra indirgenmiş maliyetlerin satırını verin ve noktanın $(0, 0, 1, 0, 0, 0, 0)$ olarak kaldığını kontrol edin. Dördüncü tabanda Dantzig kuralı ve Bland kuralı hangi değişkenleri tabana alır?
:::

::: exercise exr:lpsx-unique-dual {level=2}
$B$, temel olurlu çözümü dejenere olmayan, @eq:lpsx-standard problemi için optimal bir taban olsun. $y = A_B^{-\mathsf T} c_B$ vektörünün dualin tek optimal çözümü olduğunu gösterin. Optimal tabanı dejenere olan ve iki dual çözümü bulunan bir örnek verin.
:::

::: exercise exr:lpsx-dominance {level=2}
Bir matris oyununda, her $i$ için $P_{ik} \ge P_{ij}$ ise $k$ sütunu $j$ sütununa baskındır. Sütun oyuncusunun $k$ sütununu oyunun değerini değiştirmeden silebileceğini gösterin. Bunu kullanarak satırları $(1, 3, 0)$ ve $(0, 2, 2)$ olan oyunu çözün.
:::

::: exercise exr:lpsx-support {level=3}
Bu alıştırma @thm:lpsx-fundamental teoreminin 2. maddesini Minkowski-Weyl teoremini kullanmadan ispatlar. $x \in P$ olsun ve $x_j > 0$ olan $A_j$ sütunları doğrusal bağımlı olsun.

1. $Az = 0$ ve $x_j = 0$ olan her $j$ için $z_j = 0$ koşullarını sağlayan bir $z \ne 0$ bulunduğunu gösterin.
2. $\langle c, z \rangle \ne 0$ olduğunu varsayın. Belirli bir işaretteki küçük $t$ değerleri için $x + tz$ noktasının $x$'ten daha düşük maliyetli olduğunu gösterin. Buradan, $p^* = -\infty$ olduğunu ya da daha az pozitif elemanlı ve daha düşük maliyetli bir $P$ noktası bulunduğunu çıkarın.
3. $\langle c, z \rangle = 0$ olduğunu varsayın. Aynı maliyetli ve daha az pozitif elemanlı bir $P$ noktası bulun.
4. $p^*$ sonlu ise her $x \in P$ için $\langle c, x' \rangle \le \langle c, x \rangle$ olan bir temel olurlu çözüm $x'$ bulunduğunu çıkarın. @thm:lpsx-fundamental teoreminin 2. maddesini çıkarın.
:::

::: exercise exr:lpsx-farkas-from-duality {level=3}
“$\langle 0, x \rangle$ ifadesini minimize edin; kısıtlar: $Ax = b$, $x \ge 0$” problemine uygulanan @prop:lpsx-four-cases önermesinden Farkas lemmasını (@thm:cvxs-farkas) çıkarın. Bunun neden yalnızca simpleks yöntemini kullanan, ayırma ve limit içermeyen bir Farkas lemması ispatı verdiğini açıklayın.
:::

::: exercise exr:lpsx-bland-reverse {level=3}
Bland kuralını, her iki yerde de en büyük indisi seçecek biçimde değiştirin. Tabana giren değişken, $\bar c_s < 0$ olanlar arasında en büyük indisli olandır. Oran testinde beraberlik olursa, tabandan çıkan değişken en büyük indisli temel değişkendir. Bu kuralla simpleks yönteminin asla döngüye girmediğini ispatlayın.
:::

::: exercise exr:lpsx-kantorovich {level=4 source=kantorovich1939}
L. Kantorovich'in ilk örneği, makinelerin işinin bir ürünün iki parçası arasında nasıl paylaştırılacağını sorar. $i$ makinesi bir günde ilk parçadan $a_i$ birim ya da ikinci parçadan $b_i$ birim yapar. Günün $t_i$ kesrini ilk parçaya harcar. Ürün her parçadan bir birim ister ve fabrika tam ürün sayısı $z$'yi maksimize eder.

1. Problemi $z$ ve $t$ cinsinden bir doğrusal program olarak yazın ve dualini yazın. Dualin, $\lambda + \mu = 1$ olan $\lambda, \mu \ge 0$ üzerinde $\sum_i \max(a_i \lambda, b_i \mu)$ ifadesini minimize ettiğini gösterin.
2. $a = (4, 3, 1)$ ve $b = (2, 3, 2)$ olan üç makine için problemi çözün. $a_i / b_i$ oranı büyük olan makinelerin ilk parçayı yaptığını gösterin. Oranlar farklıysa, gününü paylaşan en çok bir makine olduğunu gösterin.
3. Kantorovich $\lambda$ ve $\mu$'ye çözücü çarpanlar dedi. Bunları örnek için bulun ve iki parçanın fiyatları olarak açıklayın.
:::

::: exercise exr:lpsx-hitchcock {level=4 source=hitchcock1941}
F. Hitchcock ulaştırma problemini 1941'de ortaya koydu ve onun için bir yöntem verdi. $p$ fabrika ve $q$ pazar içeren @eq:lpsx-transport problemini ve onun çizgesini, yani her güzergâh için bir $ij$ ayrıtı olan tam iki parçalı çizgeyi ele alın.

1. Denklemlerin matrisinin rankının $p + q - 1$ olduğunu gösterin.
2. Bir denklemi silin. $p + q - 1$ güzergâhtan oluşan bir kümenin ancak ve ancak ayrıtları çizgenin bir kapsayan ağacını oluşturuyorsa taban olduğunu gösterin.
3. Arzlar ve talepler tam sayı ise her temel çözümün bir tam sayı vektörü olduğunu çıkarın.
:::

::: exercise exr:lpsx-random-pivots {level=2 compute=true}
$m$ satırlı ve $m$ sütunlu rastgele “$\langle c, x \rangle$ ifadesini maksimize edin; kısıtlar: $Ax \le b$, $x \ge 0$” problemlerini, simpleks yöntemiyle, kesin rasyonel aritmetikte, Bland kuralı ve Dantzig kuralıyla çözün. $A$'nın elemanlarını $1$ ile $9$ arasından, $b$'nin elemanlarını $10$ ile $99$ arasından, $c$'nin elemanlarını $1$ ile $9$ arasından alın. $m = 20$ için $20$ problemde pivot sayısını sayın ve $m = 5, 10, \dots, 40$ için ortalama sayıyı $m$'ye karşı çizin. Sonucu @fig:lpsx-pivots ve $\binom{2m}{m}$ ile karşılaştırın.
:::

::: exercise exr:lpsx-klee-minty-compute {level=2 compute=true}
@eq:lpsx-klee-minty problemini $n = 3, \dots, 10$ için kurun ve $x = 0$ noktasından Dantzig kuralıyla ve Bland kuralıyla çözün. Dantzig kuralının $2^n - 1$ pivot yaptığını kontrol edin, $n = 3$ için yol boyunca değerleri yazdırın ve Bland kuralının sayılarını @fig:lpsx-klee-minty ile karşılaştırın.
:::

::: exercise exr:lpsx-lean-weak {level=2 lean=true}
Doğrusal programlar için zayıf dualite, Lean'de. Burada `A.mulVec x`, $Ax$'tir ve `u ⬝ᵥ v`, $\langle u, v \rangle$'dir. `dotProduct_comm`, `Matrix.dotProduct_mulVec`, `Matrix.mulVec_transpose` ve `Finset.sum_le_sum` lemmaları yardımcı olur. Önermeyi ispatlayın.

```lean
import Mathlib

theorem lp_weak_duality {m n : ℕ} (A : Matrix (Fin m) (Fin n) ℝ) (b : Fin m → ℝ)
    (c x : Fin n → ℝ) (y : Fin m → ℝ) (hx : 0 ≤ x) (hAx : A.mulVec x = b)
    (hy : ∀ j, (A.transpose.mulVec y) j ≤ c j) :
    b ⬝ᵥ y ≤ c ⬝ᵥ x := by
  sorry
```
:::

::: lean exr:lpsx-lean-weak
:::
