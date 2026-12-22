---
title: Alıştırmalar
source: content/T1-elementary-number-theory/08-pell/exercises.md
source_hash: "05ceea78"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:pell-small {level=1}
$d = 2, 3, 5, 6, 7$ için $x^2 - d y^2 = 1$ denkleminin esas çözümünü $y = 1, 2, 3, \dots$ değerlerini deneyerek bulun. Sonra her cevabı $\sqrt d$ sayısının periyoduyla ve @thm:pell-from-cf ile karşılaştırarak kontrol edin.
:::

::: exercise exr:pell-next {level=1}
$d = 2$ ve $d = 5$ için esas çözümleri kullanarak her denklemin sonraki üç pozitif çözümünü bulun.
:::

::: exercise exr:pell-identity {level=1}
@prop:pell-composition önermesindeki özdeşliği çarpımları açarak doğrulayın. Sonra $d = 5$ için $(9, 4)$ çözümünü kendisiyle bileştirin ve $x^2 - 5y^2 = -1$ denkleminin $(2, 1)$ çözümünü kendisiyle bileştirin.
:::

::: exercise exr:pell-13-29 {level=2}
$\sqrt{13} = [3; \overline{1, 1, 1, 1, 6}]$ ve $\sqrt{29} = [5; \overline{2, 1, 1, 2, 10}]$ açılımlarını kullanarak her iki $d$ değeri için $x^2 - d y^2 = -1$ ve $x^2 - d y^2 = 1$ denklemlerinin en küçük pozitif çözümlerini bulun. İkincisinin birincinin karesi olduğunu kontrol edin.
:::

::: exercise exr:pell-near-isosceles {level=2}
Dik kenarları ardışık $a$ ve $a + 1$ tam sayıları olan, kenarları tam sayı olan bütün dik üçgenleri bulun. Hipotenüs $c$ için $(2a + 1)^2 - 2c^2 = -1$ olduğunu gösterin ve ilk dört üçgeni yazın.
:::

::: exercise exr:pell-recurrence-3 {level=2}
$x^2 - 3y^2 = 1$ denkleminin pozitif çözümlerinin $x_{n+1} = 4x_n - x_{n-1}$ ve $y_{n+1} = 4y_n - y_{n-1}$ bağıntılarını sağladığını gösterin. Sonra $y_n$ sayısının ancak ve ancak $n$ çift ise çift olduğunu gösterin.
:::

::: exercise exr:pell-no-negative {level=2}
$d = 3, 6, 7, 11, 12, 21, 34$ için $x^2 - d y^2 = -1$ denkleminin çözümü olmadığını gösterin. Hangilerinde bir denklik yeterlidir, hangilerinde periyoda ihtiyacınız olur?
:::

::: exercise exr:pell-brahmagupta-two {level=2}
Brahmagupta'nın kuralı. $a^2 - d b^2 = -2$ olsun. $x = a^2 + 1$ ve $y = ab$ değerlerinin $x^2 - d y^2 = 1$ denklemini sağladığını gösterin. $a^2 - d b^2 = 2$ için kuralı söyleyin ve ispatlayın. Kuralı $9^2 - 83 \cdot 1^2 = -2$ ile ve $d = 67$ için chakravala yönteminin $(221, 27, -2)$ üçlüsüyle kullanın.
:::

::: exercise exr:pell-classes-3 {level=2}
$x^2 - 3y^2 = -2$ denkleminin her çözümünün bir $n$ tam sayısı için $\pm(1 + \sqrt 3)(2 + \sqrt 3)^n$ olduğunu gösterin. $x^2 - 3y^2 = 6$ denkleminin kaç sınıfı vardır?
:::

::: exercise exr:pell-prime-negative {level=3}
$p \equiv 1 \pmod 4$ bir asal sayı olsun ve $(x_1, y_1)$, $x^2 - p y^2 = 1$ denkleminin esas çözümü olsun. $x_1$ değerinin tek sayı olduğunu gösterin. $(x_1 - 1)(x_1 + 1) = p y_1^2$ çarpımını çarpanlarına ayırın ve işaretin seçimlerinden biri için, $s$ ve $t$ pozitif tam sayılarıyla $x_1 \pm 1 = 2s^2$ ve $x_1 \mp 1 = 2p t^2$ olduğunu gösterin. Seçimlerden birini $(x_1, y_1)$ çözümünün minimalliğiyle eleyin ve diğerinden $s^2 - p t^2 = -1$ sonucunu çıkarın.
:::

::: exercise exr:pell-chakravala-start {level=3}
Chakravala yönteminin ilk üçlüsünün $|k| < \sqrt d$ koşulunu sağladığını gösterin. Sonra @prop:pell-chakravala önermesindeki adımın $\gcd(b', k') = 1$ sonucunu da verdiğini, böylece bir sonraki adımın atılabileceğini gösterin.
:::

::: exercise exr:pell-square-triangular {level=3}
$u_0 = 0$, $u_1 = 1$, $u_2 = 36$ olmak üzere $u_n$, $n$'inci kare üçgensel sayı olsun. $u_{n+1} = 34u_n - u_{n-1} + 2$ olduğunu ispatlayın. @ex:pell-triangular ve @prop:pell-recurrence sonuçlarını kullanın.
:::

::: exercise exr:pell-group {level=3}
$x^2 - d y^2 = -1$ denkleminin $\eta > 1$ olan çözümlerinin en küçüğü $\eta$ olsun. $x^2 - d y^2 = \pm 1$ denkleminin çözümlerinin $n \in \mathbb{Z}$ için $\pm\eta^n$ sayıları ve yalnızca bunlar olduğunu, $x^2 - d y^2 = -1$ eşitliğinin ise ancak ve ancak $n$ tek sayı ise sağlandığını ispatlayın.
:::

::: exercise exr:pell-cattle {level=4 source=lenstra2002}
Lenstra'nın sığır problemi anlatımını izleyin. Yedi doğrusal koşulu çözün ve $4657$ sayısının $m$'yi bölmesi gerektiğini gösterin. @sec:pell-cattle kısmındaki $h^2 - D t^2 = 1$ denklemini türetin. Sığır probleminin en küçük çözümünün bu denklemin esas çözümünden neden geldiğini açıklayın. Sonra $D_0 = 4\,729\,494$ için esas çözüm $u$ olmak üzere $u^n$ çözümünde $n$'nin neden 2329'un katı olması gerektiğini açıklayın.
:::

::: exercise exr:pell-williams {level=4 source=williams1965}
Williams, German ve Zarnke'nin sığır problemini 1965'te nasıl çözdüğünü okuyun ve yöntemlerini @sec:pell-cattle kısmında anlatılan Amthor yöntemiyle karşılaştırın. $\sqrt D$ sayısının sürekli kesrini 203 254 terimlik tam periyodu boyunca yürütmek neden kötü bir plandır? 206 545 ondalık basamaklı bir tam sayının kaç tane 36 bitlik kelimeye ihtiyaç duyduğunu tahmin edin.
:::

::: exercise exr:pell-table {level=2 compute=true}
Go dilindeki `Fundamental` fonksiyonunu kullanarak tam kare olmayan her $d \leq 1000$ için esas çözümü hesaplayın. Hangi $d$ en büyük $x_1$ değerini verir ve bu değer kaç basamaklıdır? $d \leq 1000$ olan kaç $d$ için $\sqrt d$ sayısının periyodunun uzunluğu tek sayıdır? Süreyi `Chakravala` ile karşılaştırın.
:::
