---
title: Alıştırmalar
source: content/T1-elementary-number-theory/09-diophantine/exercises.md
source_hash: "1391e313"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:dio-factor {level=1}
$x^2 - y^2 = 45$ denkleminin pozitif tam sayılardaki bütün çözümlerini bulun. Sonra $xy = 2x + 3y$ denkleminin pozitif tam sayılardaki bütün çözümlerini bulun.
:::

::: exercise exr:dio-leg {level=1}
Bir dik kenarı 12 olan bütün Pisagor üçlülerini bulun. Sonra bir dik kenarı 15 olan bütün ilkel üçlüleri bulun.
:::

::: exercise exr:dio-4n3 {level=1}
$x^2 + y^2 = 4n + 3$ denkleminin tam sayılarda çözümü olmadığını gösterin. Sonra $x^2 + y^2 + z^2 = 8n + 7$ denkleminin tam sayılarda çözümü olmadığını gösterin.
:::

::: exercise exr:dio-cubes-mod-9 {level=1}
$x^3 + y^3 + z^3 = 9n \pm 4$ denkleminin tam sayılarda çözümü olmadığını gösterin.
:::

::: exercise exr:dio-hyp-leg {level=2}
$b$ çift olmak üzere, $c - b = 1$ olan bütün ilkel $(a, b, c)$ üçlülerini bulun. Sonra $c - a = 2$ olan bütün Pisagor üçlülerini bulun ve bunlardan hangilerinin ilkel olduğuna karar verin.
:::

::: exercise exr:dio-sum-cube {level=2}
$x^2 + y^2 = z^3$ denkleminin $\gcd(x, y) = 1$ koşuluyla pozitif tam sayılarda sonsuz sayıda çözümü olduğunu gösterin. İpucu: $(a + bi)^3$ ifadesini açın.
:::

::: exercise exr:dio-ellipse-points {level=2}
$x^2 + 3y^2 = 1$ elipsinin bütün rasyonel noktalarını @prop:dio-conic-line önermesindeki yöntemle bulun. $t = 1$ hangi noktaya karşılık gelir?
:::

::: exercise exr:dio-congruent {level=2}
@fig:dio-right-triangle içindeki üçgenlerin belirtilen hipotenüslere ve alanlara sahip olduğunu kontrol edin. $n$ ile $nk^2$ sayılarının ikisinin de kongrüent sayı olduğunu ya da ikisinin de olmadığını gösterin. Sonra 1, 4 ve 9'un neden kongrüent sayı olmadığını açıklayın.
:::

::: exercise exr:dio-legendre-apply {level=2}
@thm:dio-legendre teoremini kullanarak $x^2 + y^2 = 13z^2$, $x^2 + y^2 = 7z^2$ ve $x^2 + 2y^2 = 11z^2$ denklemlerinden hangilerinin sıfırdan farklı bir çözümü olduğuna karar verin. Çözümü olanlar için bir çözüm bulun.
:::

::: exercise exr:dio-rational-slope {level=2}
$(-1, 0)$ noktasından geçen doğruları kullanarak $x^2 - 2y^2 = 1$ denkleminin bütün rasyonel noktalarını bulun. $q^2 - 2p^2 = \pm 1$ olmak üzere $t = p/q$ için bir tam sayı noktası elde edildiğini gösterin ve $t = 2/3$ ile $t = 5/7$ için noktaları bulun.
:::

::: exercise exr:dio-three-z {level=3}
$x^2 + y^2 = 3z^2$ denkleminin $(0, 0, 0)$ dışında tam sayılarda çözümü olmadığını, @thm:dio-legendre teoremini kullanmadan, sonsuz iniş ile ispatlayın.
:::

::: exercise exr:dio-cube-plus-one {level=3}
$\mathbb{Z}[i]$ halkasındaki tek türlü çarpanlara ayırmayı (@sec:sqs-gaussian) kullanarak $y^2 = x^3 - 1$ denkleminin tek tam sayı çözümünün $(1, 0)$ olduğunu gösterin. Bu, Lebesgue'in teoreminin $m = 3$ durumudur.
:::

::: exercise exr:dio-berggren {level=3}
$(a, b, c)$, $a$'sı tek sayı olan ve $(3, 4, 5)$ dışında bir ilkel üçlü olsun. $a' = a + 2b - 2c$, $b' = 2a + b - 2c$ ve $c' = 3c - 2a - 2b$ alın.

1. $A(a, b, c) = B(a, -b, c)$ ve $C(a, b, c) = B(-a, b, c)$ olduğunu ve $B(a', b', c') = (a, b, c)$ olduğunu gösterin.
2. $a'^2 + b'^2 = c'^2$ ve $0 < c' < c$ olduğunu gösterin.
3. $a'$ değerinin tek sayı olduğunu, $b' \neq 0$ olduğunu ve $a'$ ile $b'$ sayılarının ikisinin birden negatif olmadığını gösterin.
4. $a$'sı tek sayı olan her ilkel üçlünün ağaçta tam olarak bir kez göründüğü sonucuna varın.
:::

::: exercise exr:dio-sqrt-minus-two {level=3}
$\mathbb{Z}[\sqrt{-2}]$ halkasında $N(\rho) \leq \frac34 N(\beta)$ olacak biçimde kalanlı bölmeyi ispatlayın. Sonra $\mathbb{Z}[\sqrt{-2}]$ halkasında Öklid lemmasını ve tek türlü çarpanlara ayırmayı ispatlayın. Ayrıca aralarında asal iki elemanın çarpımı bir küp ise her birinin işaret farkıyla bir küp olduğunu ispatlayın.
:::

::: exercise exr:dio-catalan {level=4 source=mihailescu2004}
Catalan sanısını Mihăilescu'nun ispatladığı biçimde ifade edin. Üslerden birinin 2 olduğu durumun @sec:dio-cubic kısmındaki denklemlere benzer denklemlere nasıl indirgendiğini açıklayın ve Mihăilescu'nun ispatının ana aracını anlatın.
:::

::: exercise exr:dio-wiles {level=4 source=wiles1995}
Wiles'ın yarı kararlı eliptik eğriler üzerine makalesinin ana teoremini ifade edin. Bu teoremin Frey eğrisi aracılığıyla Fermat'nın son teoremini nasıl gerektirdiğini ve Taylor ile Wiles'ın makalesinin neyi sağladığını açıklayın.
:::

::: exercise exr:dio-mordell-table {level=2 compute=true}
`Search` kullanarak $0 < |k| \leq 50$ ve $|x| \leq 10^4$ için $y^2 = x^3 + k$ denkleminin tam sayı noktalarını listeleyin. Kaç $k$ için liste boştur? Hangi $k$ en çok noktaya sahiptir ve hangisi $x$ değeri en büyük olan noktaya sahiptir?
:::
