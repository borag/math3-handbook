---
title: "Gizli ikinci dereceden denklemler"
source: content/S18-exponentials-and-logarithms/09-exponential-equations/03-xeq-quadratic.md
source_hash: "06adf213"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$4^x - 6 \cdot 2^x + 8 = 0$ denkleminde tabanları farklı iki kuvvet ve bir sabit var. Denklemi $b^s = b^t$ biçiminde yazamayız ve bir toplamda logaritma almak işe yaramaz. Ama $4^x = \left(2^2\right)^x = \left(2^x\right)^2$ olur. Yani denklem, $2^x$ sayısına göre ikinci dereceden bir denklemdir.

## $u = b^x$ değişken değiştirmesi

::: example ex:xeq-four-two
$4^x - 6 \cdot 2^x + 8 = 0$ denklemini çözün.

$u = 2^x$ alın. O zaman $4^x = u^2$ olur ve denklem şuna dönüşür:
$$ u^2 - 6u + 8 = 0, \qquad (u - 2)(u - 4) = 0. $$
Sıfır çarpım özelliğine göre $u = 2$ ya da $u = 4$ olur. Şimdi $x$'e dönün. $2^x = 2$ denkleminden $x = 1$, $2^x = 4$ denkleminden $x = 2$ bulunur. Kontrol edin: $4 - 12 + 8 = 0$ ve $16 - 24 + 8 = 0$. @fig:xeq-two-steps iki adımı gösteriyor.
:::

::: figure fig:xeq-two-steps {fig=s18-xeq-two-steps width=0.95}
@ex:xeq-four-two örneğinin iki adımı. (a) $y = u^2 - 6u + 8$ parabolü $u$ ekseniyle $u = 2$ ve $u = 4$ noktalarında kesişir. (b) $u = 2^x$ eğrisi, $u = 2$ ve $u = 4$ doğrularıyla $x = 1$ ve $x = 2$ noktalarında kesişir.
:::

Yöntemin iki adımı vardır ve ikinci adım kolayca unutulur. İkinci dereceden denklem $x$'in değil, $u$'nun değerlerini verir. $u$'nun her değeri yeni bir üstel denklem olan $b^x = u$ denklemini verir.

::: proposition prop:xeq-substitution (Çözümleri saymak)
$b > 0$ ve $b \ne 1$ olsun. $A \ne 0$, $B$ ve $C$ birer sayı olsun. Şu denklemi ele alın:
$$ A \cdot b^{2x} + B \cdot b^x + C = 0 $$
Bu denklemin çözümleri, $b^x = u$ olan $x$ sayılarıdır. Burada $u$, $A u^2 + B u + C = 0$ denkleminin pozitif bir köküdür. Her pozitif kök tek bir $x$ çözümü verir. $u \le 0$ olan bir kök hiç çözüm vermez.
:::

::: proof
$b^{2x} = \left(b^x\right)^2$ olduğundan, bir $x$ sayısı denklemi ancak ve ancak $u = b^x$ sayısı $A u^2 + B u + C = 0$ denkleminin kökü olduğunda sağlar. $b^x$ değerleri pozitiftir, bu yüzden $u \le 0$ olan bir kök hiçbir zaman $b^x$ biçiminde olamaz. $u > 0$ olan bir kök için, @thm:expf-range gereğince $b^x = u$ olan tek bir $x$ vardır. İki farklı kök iki farklı $x$ sayısı verir, çünkü $x \mapsto b^x$ bir fonksiyondur.
:::

Demek ki denklemin en çok iki çözümü vardır: ikinci dereceden denklemin birbirinden farklı kaç pozitif kökü varsa o kadar. Aynı fikir, S15'teki $ax^4 + bx^2 + c = 0$ biçimindeki denklemleri $u = x^2$ ile çözmüştü (@def:qf-biquadratic). Orada $u$'nun negatif köklerini eledik, çünkü bir kare hiçbir zaman negatif olmaz. Burada onları eliyoruz, çünkü $b^x$ kuvveti hiçbir zaman negatif ya da sıfır olmaz.

::: example ex:xeq-reject
$9^x - 3^x - 6 = 0$ denklemini çözün.

$u = 3^x$ ile denklem $u^2 - u - 6 = (u - 3)(u + 2) = 0$ olur, yani $u = 3$ ya da $u = -2$. $u = -2$ kökü $3^x = -2$ verir ve bunun çözümü yoktur. $u = 3$ kökü $x = 1$ verir. Yani tek çözüm $x = 1$'dir. @fig:xeq-reject ikinci kökün neden kaybolduğunu gösteriyor.
:::

::: figure fig:xeq-reject {fig=s18-xeq-reject width=0.6}
$u = 3^x$ eğrisi $u = 3$ doğrusuyla $x = 1$ noktasında bir kez kesişir. $u = -2$ doğrusuyla hiç kesişmez, çünkü $3^x$'in her değeri pozitiftir.
:::

::: pitfall pit:xeq-stop-at-u ($u$'da durmak)
Eren, $4^x - 6 \cdot 2^x + 8 = 0$ denklemini çözüyor ve “çözümler 2 ile 4” yazıyor. Bunlar $x$'in değil, $u = 2^x$'in değerleridir. $x = 4$ değerini denklemde yerine koyun: $256 - 96 + 8 = 168$, yani 0 değil. İşi her zaman $2^x = 2$ ve $2^x = 4$ denklemleriyle bitirin.
:::

## Gizli biçimler

Kuvvetler $b^x$ ve onun karesiyle yazılabildiği sürece değişken değiştirme işe yarar. $b^{2x}$, $b^{x + k} = b^k \cdot b^x$ ve $b^{-x} = \frac{1}{b^x}$ biçimlerini arayın.

::: example ex:xeq-shifted
$2^{2x + 1} - 5 \cdot 2^x + 2 = 0$ denklemini çözün.

$2^{2x + 1} = 2 \cdot \left(2^x\right)^2$ olduğundan, $u = 2^x$ değişken değiştirmesi $2u^2 - 5u + 2 = (2u - 1)(u - 2) = 0$ verir. Yani $u = \frac{1}{2}$ ya da $u = 2$ olur, buradan $x = -1$ ya da $x = 1$ bulunur.
:::

::: example ex:xeq-reciprocal
$e^x + e^{-x} = 4$ denklemini çözün.

$u = e^x$ ile $e^{-x} = \frac{1}{u}$ olur. $u + \frac{1}{u} = 4$ denklemini $u > 0$ ile çarpın: $u^2 - 4u + 1 = 0$. Kök formülü $u = 2 + \sqrt{3}$ ya da $u = 2 - \sqrt{3}$ verir. $\sqrt{3} < 2$ olduğundan ikisi de pozitiftir. Yani iki çözüm vardır: $x = \ln\left(2 + \sqrt{3}\right) \approx 1.317$ ve $x = \ln\left(2 - \sqrt{3}\right) \approx -1.317$.

İki çözüm toplama işlemine göre birbirinin tersidir: biri $1.317\ldots$, öbürü $-1.317\ldots$'dir, çünkü $\left(2 + \sqrt{3}\right)\left(2 - \sqrt{3}\right) = 1$. Bu bir rastlantı değildir: $x$ yerine $-x$ yazıldığında sol taraf değişmez. @fig:xeq-symmetric eğriyi gösteriyor.
:::

::: figure fig:xeq-symmetric {fig=s18-xeq-symmetric width=0.65}
$y = e^x + e^{-x}$ eğrisi $y$ eksenine göre simetriktir ve en alçak noktası $(0, 2)$'dir. $y = 4$ doğrusu onunla $x \approx -1.317$ ve $x \approx 1.317$ noktalarında kesişir.
:::

İkinci dereceden denklemin diskriminantı bize daha fazlasını söyler. $e^x + e^{-x} = k$ için $u^2 - ku + 1 = 0$ elde ederiz ve diskriminant $k^2 - 4$ olur. $-2 < k < 2$ için diskriminant negatiftir, bu yüzden gerçek kök $u$ yoktur. $k \le -2$ için gerçek kökler vardır, ama çarpımları $1$, toplamları $k$ olduğundan ikisi de negatiftir; oysa $u = e^x$ hiçbir zaman negatif değildir. Demek ki $k < 2$ için çözüm yoktur. Bu, @fig:xeq-symmetric içindeki resimde görüldüğü gibi, her $x$ için $e^x + e^{-x} \ge 2$ olduğunu ispatlar.

::: check chk:xeq-quadratic
1. $4^x - 3 \cdot 2^x + 2 = 0$ denklemini çözün.
2. $25^x + 5^x - 2 = 0$ denklemini çözün.
3. $3^x + 3^{2 - x} = 10$ denklemini çözün.
4. $k$ sayısının hangi değerleri için $4^x - 2^x = k$ denkleminin tek bir çözümü vardır?
:::
