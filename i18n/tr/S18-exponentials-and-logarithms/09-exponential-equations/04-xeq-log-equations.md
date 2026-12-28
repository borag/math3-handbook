---
title: "Logaritmik denklemler"
source: content/S18-exponentials-and-logarithms/09-exponential-equations/04-xeq-log-equations.md
source_hash: "28456dba"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Üstel bir denklemde bilinmeyen bir üstedir. Bu kısımda bilinmeyen bir logaritmanın içindedir. Bu tür denklemler, aynı soruların ters yönde okunmasından çıkar, örneğin “Hangi ses şiddetinde ses düzeyi 70 desibel olur?”

::: definition def:xeq-log-equation
Bilinmeyen $x$'in bir logaritmanın argümanında ya da tabanında bulunduğu denkleme **logaritmik denklem** denir. Örnekler: $\log_2 (x + 1) = 5$ ve $\log_x 16 = 2$.
:::

## Tek logaritma: kuvvete dönün

Logaritmanın tanımı temel adımı verir. $b > 0$ ve $b \ne 1$ ise her $c$ sayısı için şu eşdeğerlik geçerlidir:
$$ \log_b y = c \iff y = b^c. $$
Sağ taraf kendiliğinden pozitiftir, bu yüzden $y > 0$ koşulunu zaten içerir.

::: example ex:xeq-one-log
$\log_2 (x + 1) = 5$ denklemini çözün.

Denklem $x + 1 = 2^5 = 32$ denklemine denktir, yani $x = 31$. Kontrol edin: $\log_2 32 = 5$.
:::

::: example ex:xeq-unknown-base
$\log_x 16 = 2$ denklemini çözün.

Bir taban pozitif olmalı ve 1'den farklı olmalıdır, bu yüzden $x > 0$ ve $x \ne 1$ gerekir. Denklem $x^2 = 16$ demektir, yani $x = 4$ ya da $x = -4$. Yalnızca $x = 4$ geçerli bir tabandır. Çözüm $x = 4$'tür.
:::

## Önce tanım kümesi

İki ya da daha çok logaritma olduğunda, onları @thm:logl-product teoremindeki gibi tek logaritmada birleştirmek için logaritmanın özelliklerini kullanırız. Ama bu özellikler yalnızca pozitif sayılar için geçerlidir. Birleştirilmiş denklemin tanım kümesi ilk denklemin tanım kümesinden geniş olabilir. O zaman birleştirilmiş denklemin, ilk denklemde olmayan çözümleri olabilir. Bunlar yanlış köklerdir, S15'te bir denklemin iki tarafının karesini aldığımızda karşılaştığımız gibi (@prop:zp-squaring).

::: example ex:xeq-false-root
$\log_2 x + \log_2 (x - 2) = 3$ denklemini çözün.

Tanım kümesi: logaritmalar için $x > 0$ ve $x - 2 > 0$ gerekir, yani $x > 2$.

Bu tanım kümesinde çarpım özelliği $\log_2 \left(x(x - 2)\right) = 3$ verir, yani $x(x - 2) = 8$, başka bir deyişle $x^2 - 2x - 8 = (x - 4)(x + 2) = 0$. Kökler $x = 4$ ve $x = -2$'dir.

Tanım kümesiyle karşılaştırın: $4 > 2$ ama $-2$ tanım kümesinde değil. Demek ki tek çözüm $x = 4$'tür. Kontrol edin: $\log_2 4 + \log_2 2 = 2 + 1 = 3$.
:::

$x = -2$ nereden geliyor? Birleştirilmiş $\log_2 \left(x(x - 2)\right) = 3$ denklemini sağlar, çünkü $(-2)(-4) = 8$. Birleştirilmiş ifade $x < 0$ ve $x > 2$ için tanımlıdır, ama ilk toplam yalnızca $x > 2$ için tanımlıdır. @fig:xeq-domains iki grafiği gösteriyor.

::: figure fig:xeq-domains {fig=s18-xeq-domains width=0.85}
$y = \log_2 \left(x(x - 2)\right)$ grafiğinin $x < 0$ ve $x > 2$ üzerinde iki kolu vardır. $y = \log_2 x + \log_2 (x - 2)$ grafiği yalnızca sağ koldur. $y = 3$ doğrusu sağ kolla $x = 4$'te, sol kolla ise yanlış kök olan $x = -2$'de kesişir.
:::

::: proposition prop:xeq-log-method (Logaritmik denklemler için yöntem)
$x$'e bağlı ifadelerin logaritmalarını içeren bir denklemi çözmek için:

1. Tanım kümesini bulun: her argüman pozitif, her taban pozitif ve 1'den farklı olmalıdır.
2. Tanım kümesinde logaritmaları birleştirmek için özellikleri kullanın, sonra $\log_b y = c \iff y = b^c$ eşdeğerliğini kullanın.
3. Yeni denklemi çözün.
4. Yalnızca tanım kümesindeki kökleri tutun. Çözümler bunlardır.
:::

::: proof
Tanım kümesinde ilk denklemdeki bütün argümanlar pozitiftir. Bu yüzden ayrı ayrı yazılmış logaritmaları özelliklerle birleştirebiliriz ve $\log_b y = c \iff y = b^c$ eşdeğerliğini kullanabiliriz. Demek ki tanım kümesindeki $x$ için 2 ve 3. adımlardaki denklemler ilk denkleme denktir. Tanım kümesinin dışındaki bir kök çözüm değildir, çünkü ilk denklem orada tanımlı değildir.
:::

4. adımdaki kontrol çözümün bir parçasıdır, fazladan bir iş değildir. Onu atlarsak cevap yanlış olabilir.

::: example ex:xeq-natural-log
$\ln (x + 1) - \ln x = 1$ denklemini çözün.

Tanım kümesi: $x + 1 > 0$ ve $x > 0$, yani $x > 0$. Bölüm özelliği $\ln \frac{x + 1}{x} = 1$ verir, yani $\frac{x + 1}{x} = e$. O zaman $x + 1 = ex$ olur ve $x = \frac{1}{e - 1} \approx 0.582$. Bu sayı pozitiftir, yani çözümdür.
:::

::: example ex:xeq-equal-logs
$\log (2x + 3) = \log (x^2)$ denklemini çözün.

Tanım kümesi: $2x + 3 > 0$ ve $x^2 > 0$, yani $x > -\frac{3}{2}$ ve $x \ne 0$. Logaritma birebir olduğu için $2x + 3 = x^2$ olur, yani $x^2 - 2x - 3 = (x - 3)(x + 1) = 0$. Hem $x = 3$ hem $x = -1$ tanım kümesindedir, bu yüzden ikisi de çözümdür. $x = -1$'i kontrol edin: iki tarafta da $\log 1 = 0$.
:::

@ex:xeq-equal-logs negatif bir kökün her zaman yanlış olmadığını gösterir. Ölçüt kökün işareti değil, tanım kümesidir. Bu örnekte $\log (x^2)$ yerine $2 \log x$ yazmayın: $2 \log x$ yalnızca $x > 0$ için tanımlıdır, bu yüzden $x = -1$ çözümü kaybolur. Her $x \ne 0$ için $\log (x^2) = 2 \log |x|$ olur.

## $\log x$ cinsinden ikinci dereceden denklem

@sec:xeq-quadratic kısmındaki değişken değiştirme, logaritmalarla da işe yarar. Burada $u$'nun her gerçek değerine izin verilir, çünkü $\log x$ her gerçek değeri alır.

::: example ex:xeq-log-quadratic
$\left(\log x\right)^2 - 3 \log x + 2 = 0$ denklemini çözün.

Tanım kümesi: $x > 0$. $u = \log x$ yazın: $u^2 - 3u + 2 = (u - 1)(u - 2) = 0$. Yani $\log x = 1$ ya da $\log x = 2$ olur. Buradan $x = 10$ ya da $x = 100$ bulunur.
:::

::: pitfall pit:xeq-log-power (Bir logaritmanın karesi)
Ken, $\left(\log x\right)^2$ ifadesini $\log \left(x^2\right) = 2 \log x$ diye okuyor. Bunlar farklıdır. $x = 1000$ için $\left(\log 1000\right)^2 = 3^2 = 9$ ama $\log \left(1000^2\right) = 2 \cdot 3 = 6$. Kare, $x$'in üzerinde değil, logaritmanın üzerindedir.
:::

::: check chk:xeq-log-equations
1. $\log_3 (2x - 1) = 2$ denklemini çözün.
2. $\log_6 x + \log_6 (x + 5) = 2$ denklemini çözün.
3. $\ln x + \ln (x - 3) = \ln 10$ denklemini çözün.
4. $\left(\log_2 x\right)^2 = \log_2 x + 6$ denklemini çözün.
:::
