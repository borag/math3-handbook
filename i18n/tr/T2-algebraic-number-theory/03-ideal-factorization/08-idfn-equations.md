---
title: "İki denklem"
source: content/T2-algebraic-number-theory/03-ideal-factorization/08-idfn-equations.md
source_hash: "ed2b2d86"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@sec:idfn-opening kısmındaki denklemlere geri dönüyoruz. İspatın biçimi artık doğrudur: idealleri çarpanlarına ayırın, orada bir küpkök alın ve onun sınıfını sorun.

::: proposition prop:idfn-two-equations (İki denklem) {lean="none: the two Diophantine equations need the class groups of the quadratic fields for -5 and -26, which Mathlib does not compute"}
1. $y^2 + 5 = x^3$ denkleminin tam sayılarda çözümü yoktur.
2. $y^2 + 26 = x^3$ olan $x, y$ tam sayılarını alalım. O zaman $\mathbb{Z}[\sqrt{-26}]$'nın normu $x$ olan bir $\mathfrak{a}$ ideali için $(y + \sqrt{-26}) = \mathfrak{a}^3$ olur ve $\mathfrak{a}$, $(1)$, $\mathfrak{q}$ ya da $\mathfrak{q}'$'nün sınıfındadır. $\mathfrak{a}$'nın esas olduğu çözümler $(35, 207)$ ve $(35, -207)$'dir. $(3, 1)$ ve $(3, -1)$ için $\mathfrak{a}$ ideali $\mathfrak{q}$ ve $\mathfrak{q}'$'dür.
:::

::: proof
$d = 5$ ya da $d = 26$ olsun, $R = \mathbb{Z}[\sqrt{-d}]$ olsun ve $y^2 + d = x^3$ olsun. $\delta = y + \sqrt{-d}$ ve $\delta' = y - \sqrt{-d}$ koyun, dolayısıyla $\delta\delta' = x^3$ olur.

Önce $(\delta)$ ile $(\delta')$'nün aralarında asal olduğunu gösteriyoruz. İkisini de bölen bir $\mathfrak{p}$ asalı $x$'i ve $\delta - \delta' = 2\sqrt{-d}$'yi içerir. Demek ki $\mathfrak{p}$ içindeki $p$ asal sayısı $x$'i ve $\operatorname{N}(2\sqrt{-d}) = 4d$'yi böler. $p = 2$ olsun. O zaman $8 \mid x^3$, dolayısıyla $y^2 \equiv -d \pmod 4$ olur. Ama $-5 \equiv 3$ ve $-26 \equiv 2 \pmod 4$ kare değildir. $p$ tek sayı olsun. O zaman $p = 5$ ya da $p = 13$'tür ve $p$, $y^2 = x^3 - d$'yi böler, dolayısıyla $p^2$, $x^3 - y^2 = d$'yi böler. Bu yanlıştır.

@prop:idfn-product-power gereğince $R$'nin bir $\mathfrak{a}$ ideali için $(\delta) = \mathfrak{a}^3$ olur. Normu $(\operatorname{N}\mathfrak{a})^3 = \operatorname{N}(\delta) = x^3$'ü sağlar, dolayısıyla $\operatorname{N}\mathfrak{a} = x$ olur. $\mathfrak{a}$'nın sınıfı $[\mathfrak{a}]^3 = 1$'i sağlar.

$\mathfrak{a} = (\varepsilon)$'un esas olduğunu varsayalım. O zaman $\delta = \pm\varepsilon^3$ olur, çünkü $R$'nin birimleri yalnızca $\pm 1$'dir (@ex:nfld-quadratic-units). $-1 = (-1)^3$ olduğundan $\varepsilon = a + b\sqrt{-d}$'yi $\delta = \varepsilon^3$ olacak biçimde seçebiliriz. $\sqrt{-d}$'nin katsayıları şunu verir:
$$ b\,(3a^2 - db^2) = 1 , $$ {#eq:idfn-coefficient}
dolayısıyla $b = \pm 1$ ve, aynı işaretle, $3a^2 = d \pm 1$ olur.

1. $d = 5$ için sınıf grubunun mertebesi $2$'dir (A7, @prop:dede-class-z-sqrt-5). @lem:idfn-power-principal gereğince $\mathfrak{a}$ esastır. Ama $3a^2 = 6$ ve $3a^2 = 4$'ün tam sayı çözümü yoktur. Demek ki hiçbir $(x, y)$ çözümü yoktur.
2. $d = 26$ için @prop:idfn-class-26 gereğince $\mathfrak{a}$'nın sınıfı $1$, $[\mathfrak{q}]$ ya da $[\mathfrak{q}']$'dür. $\mathfrak{a}$ esas ise $b = 1$ ile $3a^2 = 27$ ya da olanaksız olan $3a^2 = 25$ olur. Demek ki $a = \pm 3$, $x = a^2 + 26 = 35$ ve $y = a^3 - 78a = \mp 207$ olur. Tersine, her iki çift de denklemi çözer ve $\mathfrak{a}$, $(\pm 3 + \sqrt{-26})$ esas idealidir. Son iddia, $\mathfrak{q}^3 = (1 + \sqrt{-26})$ ve, $-1$ birimi farkıyla, onun eşleniğidir.
:::

$(3, 1)$ çözümü eksikti, çünkü $\mathfrak{q}$ ideali başka bir sınıftadır. $-5$ için böyle bir sınıf yoktur, çünkü mertebesi $2$ olan bir grubun mertebesi $3$ olan elemanı yoktur.

## Yöntemin durduğu yer

$\mathfrak{a} \sim \mathfrak{q}$ ya da $\mathfrak{a} \sim \mathfrak{q}'$ olan başka çözümler var mıdır? Eşlenik alma $y$'yi $-y$'ye dönüştürür ve iki sınıfın yerini değiştirir. Bu yüzden $\mathfrak{a} \sim \mathfrak{q}$ olsun. @lem:idfn-conjugate gereğince $\mathfrak{a}\mathfrak{q}'$ esastır; bir üreteci $\gamma$ olsun. $\gamma$ sayısı $\mathfrak{q}' = \mathbb{Z}3 + \mathbb{Z}\beta'$ içindedir, dolayısıyla $s, t$ tam sayıları ile $\gamma = 3s + t\beta'$ olur.
$$ (\gamma)^3 = \mathfrak{a}^3\mathfrak{q}'^3 = (y + \sqrt{-26})(\beta') $$
eşitliğinden, gerekirse $\gamma$'nın işaretini değiştirdikten sonra, $\gamma^3 = (y + \sqrt{-26})\beta'$ elde ederiz. $\gamma^3$'ü açıyor ve $\beta'$'ne bölüyoruz:
$$ \frac{\gamma^3}{\beta'} = (s^3 + 27s^2t + 9st^2 - 25t^3) + (s^3 - 9st^2 - 2t^3)\sqrt{-26} . $$
Demek ki bu sınıftaki çözümler, $x = \operatorname{N}(\gamma)/3 = 3s^2 + 2st + 9t^2$ ile, şu denklemin tam sayı çözümlerine karşılık gelir:
$$ s^3 - 9st^2 - 2t^3 = 1 , $$ {#eq:idfn-thue}
$(s, t) = (1, 0)$ çifti $(x, y) = (3, 1)$'i verir.

@eq:idfn-thue, kübik bir cisimde bir denklemdir. $x^3 - 9x - 2$ polinomunun, sabit teriminin $\pm 1, \pm 2$ bölenleri arasında kökü yoktur, dolayısıyla indirgenemezdir. $\theta$, @eq:idfn-theta içindeki gibi, bir kök olsun. $\mathbb{Q}(\theta)$'nın üç $\sigma$ gömmesi üzerinden $s - t\sigma(\theta)$'ların çarpımı $s^3 - 9st^2 - 2t^3$'tür. Demek ki @eq:idfn-thue, $s - t\theta$ biçimindeki, normu $1$ olan birimleri sorar. Bölüm 7 böyle bir cismin bütün birimlerini betimler, ama bunlardan sonsuz sayıda vardır ve $\theta^2$ terimi olmayanları bulmak bu kitabın ötesinde yöntemler gerektirir.

::: remark rem:idfn-all-solutions (Tam cevap)
$y^2 + 26 = x^3$ denkleminin $(3, \pm 1)$ ve $(35, \pm 207)$ dışında tam sayı çözümü yoktur. Bunu ispatsız ifade ediyoruz. Gebel, Pethő ve Zimmer, $0 < \lvert k \rvert \leq 10\,000$ olan her $k$ için $y^2 = x^3 + k$'nin bütün tam sayı çözümlerini eliptik eğriler teorisiyle buldular [@gebelpethozimmer1998].
:::

Bu, Bölüm 1'in sorusunu kapatır. Oradaki ilk ispat, idealinin üreteci olan kareleri buldu; ötekini sınıf grubu açıklar. @exr:idfn-minus-13 alıştırmasında aynı ispat $y^2 + 13 = x^3$'ü tümüyle çözer, çünkü sınıf grubunun mertebesi $2$'dir. Bölüm 6 bu türden bütün $y^2 + d = x^3$ denklemlerini aynı anda ele alır.

::: check chk:idfn-equations
1. @prop:idfn-two-equations önermesinin ispatı, $y^2 + d$'nin bir kare değil de bir küp olmasını nerede kullanır?
2. Aralarında asal olma adımı $d = 7$ için neden bozulur? $y^2 + 7 = x^3$ denkleminin $(2, 1)$ çözümü vardır.
3. $(x, y) = (35, 207)$ olsun. $\varepsilon^3 = 207 + \sqrt{-26}$ olan $\varepsilon$'u bulun ve normunu kontrol edin.
:::
