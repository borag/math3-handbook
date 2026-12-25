---
title: Sonuçlar
source: content/T8-diophantine-approximation/05-gelfond-schneider/07-dgsc-consequences.md
source_hash: "db3733b1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\log2/\log3$ bir aşkın sayı mıdır? Bu, iki bilinmeyen sayı hakkında bir soru gibi görünür. Ama bölüm bir üstür: $3^{\log2/\log3} = 2$. Üs cebirsel ve irrasyonel olsaydı, $2$ değeri aşkın olurdu.

::: corollary cor:dgsc-quotient (Logaritmaların bölümleri) {lean="none: it rests on the theorem of this chapter"}
$\lambda_1$ ve $\lambda_2$, $e^{\lambda_1}$ ve $e^{\lambda_2}$ cebirsel olacak şekilde karmaşık sayılar olsun ve $\lambda_2 \neq 0$ olsun. O zaman $\lambda_1/\lambda_2$ rasyoneldir ya da aşkındır.
:::

::: proof
$\beta = \lambda_1/\lambda_2$ olsun ve bu sayının cebirsel ve irrasyonel olduğunu varsayalım. @prop:dgsc-logarithms gereğince $e^{\beta\lambda_2} = e^{\lambda_1}$ sayısı aşkındır. Bu, varsayımla çelişir.
:::

::: example ex:dgsc-log-quotients (Tam sayıların logaritmaları)
$\log2/\log3 = 0.63092\ldots$ sayısı irrasyoneldir. Pozitif tam sayılarla $p/q$ olsaydı $2^q = 3^p$ olurdu ve bu, çarpanlara ayırmanın biricikliğine aykırıdır. Bu akıl yürütme elemanterdir, ama daha yüksek dereceli cebirsel sayılar hakkında hiçbir şey söylemez. @cor:dgsc-quotient gereğince bu sayı aşkındır. Aynı şekilde $\log_{10}2 = 0.30102\ldots$ aşkındır. $\log8/\log4 = \frac32$ bölümü rasyoneldir.

Şimdi $\lambda_1 = \log2$ ve $\lambda_2 = i\pi$ alalım. Bölüm gerçek değildir, bu yüzden rasyonel değildir ve aşkındır. Demek ki $\log2/\pi$ de aşkındır.
:::

::: example ex:dgsc-x-to-x (Aşkın çözümü olan bir denklem)
$x^x$ fonksiyonu $x \geq 1$ için artar ve $x^x = 2$ denkleminin orada tek bir çözümü vardır: $x = 1.55961\ldots$ Bunun en sade biçimde bir $p/q$ kesri olduğunu varsayalım. O zaman $p^p = 2^qq^p$ olur, bu yüzden $q$'nun her asal çarpanı $p$'yi böler. Dolayısıyla $q = 1$ ve $p^p = 2$ olur, bu ise olanaksızdır. $x$ cebirsel ve irrasyonel olsaydı, $x^x$ aşkın olurdu. Demek ki $x$ aşkındır.
:::

## Açılar

::: corollary cor:dgsc-triangle (Bir üçgenin açıları) {lean="none: it rests on the theorem of this chapter"}
Bir üçgenin üç kenarının uzunlukları cebirsel olsun. Üçgenin radyan cinsinden her $\theta$ açısı için $\theta/\pi$ rasyoneldir ya da aşkındır.
:::

::: proof
$u$ ve $v$ bu açının kenarları, $w$ de karşı kenar olsun. Kosinüs teoremi gereğince $\cos\theta = (u^2 + v^2 - w^2)/(2uv)$ olur. Bu sayı cebirseldir. Buna göre $\sin\theta$ cebirseldir, çünkü $\sin^2\theta = 1 - \cos^2\theta$. Dolayısıyla $e^{i\theta} = \cos\theta + i\sin\theta$ cebirseldir. Şimdi @cor:dgsc-quotient sonucunu $\lambda_1 = i\theta$ ve $\lambda_2 = i\pi$ için uygulayalım.
:::

Kenarları $3$, $4$, $5$ olan üçgende en küçük açı için $\theta/\pi = 0.20483\ldots$ olur. Kenarları tam sayı olan üçgenlerde yalnızca $60$, $90$ ve $120$ derecelik açılar $\pi$'nin rasyonel katlarıdır (@exr:dgsc-integer-triangle). Demek ki burada $\theta/\pi$ aşkındır. Başka bir deyişle, bu açının derece cinsinden değeri bir aşkın sayıdır.

::: pitfall pit:dgsc-products (Yalnızca bölümler)
Teorem $\log2 \cdot \log3$ ya da $2^{\log3}$ hakkında hiçbir şey söylemez. Birinci sayıda iki logaritma bir bölüm oluşturmaz. İkincisinde $\log3$ üssü aşkındır. Teorem $2^{\sqrt2} + 2^{\sqrt3}$ gibi toplamlar hakkında da hiçbir şey söylemez, çünkü iki aşkın sayının toplamı cebirsel olabilir.
:::

Peki ya üç logaritma? $\log2$, $\log3$ ve $\log5$ sayılarının, hepsi birden sıfır olmayan cebirsel $\beta_i$ sayılarıyla $\beta_1\log2 + \beta_2\log3 + \beta_3\log5 = 0$ eşitliğini sağladığını varsayalım. İki logaritma için soruyu @cor:dgsc-quotient yanıtlar. Daha fazla logaritma için bu bölümün yöntemi yeterli değildir ve Baker'ın teoremi Bölüm 6'dadır.

::: check chk:dgsc-consequences
1. $\log_49$ aşkın mıdır? $\log_927$ aşkın mıdır?
2. $e^{\pi\sqrt3}$ sayısının aşkın olduğunu gösterin.
3. Bir üçgenin kenarları $1$, $1$, $\sqrt2$'dir. @cor:dgsc-triangle içindeki hangi durum ortaya çıkar?
:::
