---
title: "Kök çiftleri"
source: content/A9-lie-algebras/07-root-systems/03-rsys-pairs.md
source_hash: "8cc3bf48"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Tam sayı olma aksiyomu zayıf görünür. İki kök için ise yalnızca yedi açı bırakır.

## Yedi açı

$\alpha, \beta \in \Phi$ ve aralarındaki açı $\theta$ olsun. Açının tanımından $(\alpha, \beta)^2 = (\alpha, \alpha)(\beta, \beta)\cos^2\theta$'dır. Demek ki
$$ \langle\alpha, \beta\rangle\langle\beta, \alpha\rangle = \frac{4(\alpha, \beta)^2}{(\alpha, \alpha)(\beta, \beta)} = 4\cos^2\theta . $$ {#eq:rsys-four-cos}

::: proposition prop:rsys-pairs (İki kökün açıları ve uzunlukları)
$\alpha$ ve $\beta$, bir kök sisteminin $\beta \neq \pm\alpha$ ve $(\alpha, \alpha) \leq (\beta, \beta)$ olan kökleri olsun. O zaman $\langle\alpha, \beta\rangle\langle\beta, \alpha\rangle \in \{0, 1, 2, 3\}$'tür ve çift, tablonun bir satırındadır.

| $\langle\alpha, \beta\rangle$ | $\langle\beta, \alpha\rangle$ | $\theta$ açısı | $(\beta, \beta)/(\alpha, \alpha)$ |
| --- | --- | --- | --- |
| $0$ | $0$ | $90^\circ$ | belirlenmez |
| $1$ | $1$ | $60^\circ$ | $1$ |
| $-1$ | $-1$ | $120^\circ$ | $1$ |
| $1$ | $2$ | $45^\circ$ | $2$ |
| $-1$ | $-2$ | $135^\circ$ | $2$ |
| $1$ | $3$ | $30^\circ$ | $3$ |
| $-1$ | $-3$ | $150^\circ$ | $3$ |
:::

::: proof
(R4) gereğince @eq:rsys-four-cos eşitliğindeki her iki çarpan da tam sayıdır. (R2) gereğince kökler orantılı değildir, dolayısıyla $\cos^2\theta < 1$'dir. Demek ki çarpım, $0$'dan $3$'e kadar bir tam sayıdır.

Önce $(\alpha, \beta) = 0$ olduğunu varsayın. O zaman her iki tam sayı $0$'dır ve $\theta = 90^\circ$'dir. Tam sayılar uzunluklar hakkında hiçbir şey söylemez.

Şimdi $(\alpha, \beta) \neq 0$ olduğunu varsayın. O zaman iki tam sayı $0$ değildir ve ikisinin de işareti $(\alpha, \beta)$'nın işaretidir. Oranları şudur:
$$ \frac{\langle\beta, \alpha\rangle}{\langle\alpha, \beta\rangle} = \frac{(\beta, \beta)}{(\alpha, \alpha)} \geq 1 . $$ {#eq:rsys-length-ratio}
Demek ki $\langle\alpha, \beta\rangle$, mutlak değeri daha küçük olan çarpandır. Çarpım $p \in \{1, 2, 3\}$'tür. Bu sayıların pozitif tam sayılara biricik ayrılışı $1 \cdot p$'dir. Demek ki aynı işaretle $\langle\alpha, \beta\rangle = \pm1$ ve $\langle\beta, \alpha\rangle = \pm p$'dir ve oran $p$'dir. $\cos\theta = \pm\tfrac12\sqrt p$'den $+$ işareti için $60^\circ$, $45^\circ$, $30^\circ$, $-$ işareti için $120^\circ$, $135^\circ$, $150^\circ$ açılarını elde ederiz.
:::

::: lean prop:rsys-pairs
:::

@fig:rsys-angles yedi satırı çizer. Ortogonal kökler için uzunlukların her oranına ayrıca bakmak gerekir. $A_1 \times A_1$'de oran herhangi bir pozitif sayı olabilir. $B_2$'de birbirine ortogonal iki kökün uzunlukları eşittir. Şimdi $\mathfrak{so}_7$'nin, $\mathbb{R}^3$'teki $\pm\varepsilon_i$ ve $\pm\varepsilon_i \pm \varepsilon_j$ köklerinden oluşan kök sistemini alın (Kısım 7.9'da adı $B_3$'tür). Orada $\varepsilon_1$ ve $\varepsilon_2 + \varepsilon_3$ kökleri, uzunluklarının oranı $\sqrt2$ olmak üzere, ortogonaldir.

::: figure fig:rsys-angles {fig=a9-rsys-angles width=1}
$\alpha$, $\beta$'dan uzun olmamak üzere, iki kökün yedi konumu. Her çiftin altında açı ve $\beta$'nın uzunluğunun $\alpha$'nın uzunluğuna oranı yazılıdır. Dik açı için oran belirlenmez.
:::

## Toplamlar ve farklar

::: corollary cor:rsys-difference (Köklerin farkları ve toplamları)
$\alpha, \beta \in \Phi$ ve $\beta \neq \pm\alpha$ olsun.

1. $(\alpha, \beta) > 0$ ise $\alpha - \beta \in \Phi$'dir.
2. $(\alpha, \beta) < 0$ ise $\alpha + \beta \in \Phi$'dir.
:::

::: proof
1. $\langle\alpha, \beta\rangle$ ve $\langle\beta, \alpha\rangle$ pozitif tam sayılarının çarpımı en çok $3$'tür, dolayısıyla biri $1$'dir. $\langle\alpha, \beta\rangle = 1$ ise (R3) gereğince $s_\beta(\alpha) = \alpha - \beta$ bir köktür. $\langle\beta, \alpha\rangle = 1$ ise $s_\alpha(\beta) = \beta - \alpha$ bir köktür, negatifi de öyledir.

2. 1\. maddeyi $\alpha$ ve $-\beta$'ya uygulayın.
:::

::: lean cor:rsys-difference
:::

1\. maddenin karşıtı yanlıştır. $B_2$'de $\varepsilon_1$ ve $\varepsilon_2$ kökleri ortogonaldir ve hem $\varepsilon_1 - \varepsilon_2$ hem $\varepsilon_1 + \varepsilon_2$ köktür.

Bölüm 6'da $\mathfrak{sl}_2$'nin temsilleri, kök dizilerinde boşluk olmadığını gösterdi. Şimdi bunu aksiyomlardan elde ederiz.

::: proposition prop:rsys-strings (Bir kök sisteminde kök dizileri)
$\alpha, \beta \in \Phi$ ve $\beta \neq \pm\alpha$ olsun. $\beta + i\alpha \in \Phi$ olan $i$ tam sayıları, $r - q = \langle\beta, \alpha\rangle$ olan bazı $r, q \geq 0$ tam sayıları için, $-r \leq i \leq q$ olanlardır. Dizide $r + q + 1 \leq 4$ kök vardır.
:::

::: proof
Hiçbir $\beta + i\alpha$ vektörü $\alpha$'nın bir katı değildir. $q$ ve $-r$, $\beta + i\alpha \in \Phi$ olan en büyük ve en küçük $i$ olsun. $\Phi$ sonlu olduğundan bunlar vardır ve $\beta$ bir kök olduğundan $-r \leq 0 \leq q$'dur. Aralarındaki bir sayının eksik olduğunu varsayın. O zaman $\beta + a\alpha$ ve $\beta + b\alpha$, $\Phi$'de olacak, $\beta + (a + 1)\alpha$ ve $\beta + (b - 1)\alpha$ ise $\Phi$'de olmayacak biçimde $a < b$ tam sayıları vardır. @cor:rsys-difference gereğince $(\beta + a\alpha, \alpha) \geq 0$ ve $(\beta + b\alpha, \alpha) \leq 0$'dır. Ama $(\beta + b\alpha, \alpha) - (\beta + a\alpha, \alpha) = (b - a)(\alpha, \alpha) > 0$'dır; bu bir çelişkidir.

$s_\alpha$ yansıması $\beta + i\alpha$'yı $\beta - (\langle\beta, \alpha\rangle + i)\alpha$'ya gönderir. Diziyi kendisine götürür ve sırayı ters çevirir, dolayısıyla $i = q$ ucunu $i = -r$ ucuna gönderir. Bu, $\langle\beta, \alpha\rangle + q = r$ verir. Uzunluk için $\gamma = \beta - r\alpha$ dizinin ilk kökü olsun. $\gamma$'nın dizisi aynı kümedir ve $\gamma$'da başlar, dolayısıyla $\langle\gamma, \alpha\rangle = 0 - (r + q)$'dur. @prop:rsys-pairs gereğince bu tam sayı en az $-3$'tür.
:::

::: lean prop:rsys-strings
:::

$3$ değeri $G_2$'de ortaya çıkar ve @fig:rtsp-g2-strings dört köklü bir dizi gösterir.

::: example ex:rsys-strings-only (Kökleri tam sayılardan okuma)
$\alpha$ ve $\beta$, $\langle\alpha, \beta\rangle = -1$ ve $\langle\beta, \alpha\rangle = -2$ olan kökler olsun. Tablo $\theta = 135^\circ$ verir ve $\beta$'nın uzunluğu $\alpha$'nınkinin $\sqrt2$ katıdır. $\beta$'nın $\alpha$ boyunca dizisinde $r - q = -2$ ve $r + q \leq 3$'tür. Demek ki $(r, q)$, $(0, 2)$'dir, çünkü $r = 1$ için $q = 3$ gerekirdi. Demek ki $\beta + \alpha$ ve $\beta + 2\alpha$ köktür, $\beta - \alpha$ değildir.
:::

::: check chk:rsys-pairs
1. İki kök için $\langle\alpha, \beta\rangle = 1$ ve $\langle\beta, \alpha\rangle = 3$'tür. $\pm\alpha$ ve $\pm\beta$'dan başka dört kök bulun.
2. Bir kök sistemi, uzunluklarının oranı $\sqrt5$ ve açısı $90^\circ$'den farklı olan iki kök içerebilir mi?
3. $\alpha$ ve $\beta$, $\alpha + \beta \in \Phi$ ve $\alpha - \beta \notin \Phi$ olan kökler olsun. $(\alpha, \beta)$'nın işareti nedir?
:::
