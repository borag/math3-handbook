---
title: Cebirin temel teoremi
source: content/S23-vectors-and-complex-numbers/11-every-polynomial/02-fundamental-theorem.md
source_hash: "0fc29895"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$x^2 + 1$ gerçek polinomunun gerçek kökü yoktur. Karmaşık sayılar, ona bir kök vermek için yapıldı: $i$ sayısı. Yeni bir soru doğar. $z^2 = i$ ya da $z^5 + z + 1 = 0$ için yine yeni bir tür sayıya ihtiyacımız var mı? Bölüm 10, $z^n = w$ denkleminin $\mathbb{C}$ içinde her zaman çözümü olduğunu gösterdi. Cevap bütün polinomlar için aynıdır.

::: theorem thm:fta-fundamental (Cebirin temel teoremi)
Karmaşık katsayılı, derecesi $n \ge 1$ olan her polinomun en az bir karmaşık kökü vardır.
:::

Bu ifadeye **cebirin temel teoremi** denir. Kısım 3, bu teoremin neden doğru olduğunu çemberlerin ve görüntülerinin bir resmiyle açıklar. Bu açıklama sürekli fonksiyonlarla ilgili iki temel bilgiyi kullanır ve sonraki ciltler bunları ispatlar. Gauss 1816'da tam bir ispat yayımladı (notlara bakın).

::: lean thm:fta-fundamental
:::

Teorem tek bir kök verir. Sonra çarpan teoremi bütün kökleri verir.

::: corollary cor:fta-linear-factors (Birinci dereceden çarpanlar)
$p$, karmaşık katsayılı, derecesi $n \ge 1$ ve baş katsayısı $a_n$ olan bir polinom olsun. O zaman, hepsi farklı olmak zorunda olmayan öyle $z_1, z_2, \dots, z_n$ karmaşık sayıları vardır ki şu eşitlik sağlanır:
$$ p(z) = a_n\,(z - z_1)(z - z_2) \cdots (z - z_n). $$ {#eq:fta-linear-factors}
$p$'nin kökleri $z_1, \dots, z_n$ sayılarıdır, başka sayı yoktur.
:::

::: proof
$n$ üzerinde tümevarım kullanırız. $n = 1$ için $a_1 z + a_0 = a_1\left(z - \left(-\frac{a_0}{a_1}\right)\right)$. $n \ge 2$ olsun. @thm:fta-fundamental gereğince $p$'nin bir $z_1$ kökü vardır ve @thm:fta-factor gereğince $p(z) = (z - z_1)\,q(z)$ olur. Burada $q$'nun derecesi $n - 1$, baş katsayısı $a_n$'dir. Tümevarım hipotezine göre $q(z) = a_n(z - z_2) \cdots (z - z_n)$. Son iddia için @eq:fta-linear-factors içine $z = c$ koyun. Çarpım, ancak ve ancak bir $c - z_j$ çarpanı $0$ ise $0$ olur.
:::

::: lean cor:fta-linear-factors
:::

Bir sayı $z_1, \dots, z_n$ listesinde birden fazla kez görünebilir. Örneğin $z^3 - 3z + 2 = (z - 1)^2(z + 2)$. $c$ sayısının listede kaç kez göründüğüne $c$ kökünün [katlılık]{.idx} derecesi denir. Burada $1$ kökünün katlılığı $2$, $-2$ kökünün katlılığı $1$'dir. Her kökü katlılığı kadar sayarsak, derecesi $n$ olan bir polinomun tam $n$ kökü vardır.

::: example ex:fta-z4-minus-1
$z^4 - 1$ polinomunun kökleri, dördüncü dereceden birim kökler olan $1, i, -1, -i$ sayılarıdır. Bu yüzden şu eşitlik geçerlidir:
$$ z^4 - 1 = (z - 1)(z - i)(z + 1)(z + i). $$
Aynı biçimde her $n \ge 1$ için $z^n - 1 = (z - 1)(z - \omega)(z - \omega^2) \cdots (z - \omega^{n - 1})$ olur.
:::

Çarpanlar $p(z)$'nin modülünü de gösterir. @eq:fta-linear-factors eşitliğinin iki tarafının modülünü alın:
$$ |p(z)| = |a_n|\,|z - z_1|\,|z - z_2| \cdots |z - z_n|. $$ {#eq:fta-distances}
Her $|z - z_j|$, $z$'den $z_j$ köküne olan uzaklıktır. Yani $|p(z)|$, $z$'den köklere olan uzaklıkların çarpımının $|a_n|$ katıdır (@fig:fta-product). Bu değer yalnızca köklerde $0$'dır ve bir kökün yakınında küçüktür.

::: figure fig:fta-product {fig=s23-fta-product width=0.5}
$p(z) = z^3 - z + 1$ ve $z = 1 + i$ için, üç köke olan uzaklıkların $d_1 d_2 d_3$ çarpımı $|p(1 + i)| = |-2 + i| = \sqrt{5}$ olur.
:::

## Gerçek katsayılı polinomlar

Gerçek katsayılı bir polinom aynı zamanda karmaşık katsayılı bir polinomdur, bu yüzden katlılıklarıyla sayılınca $n$ karmaşık kökü vardır. Bu köklerde bir simetri vardır.

::: theorem thm:fta-conjugate-roots (Eşlenik kökler)
$p$, gerçek katsayılı bir polinom olsun. $c$, $p$'nin bir kökü ise $\overline{c}$ da $p$'nin bir köküdür.
:::

::: proof
Bir toplamın eşleniği eşleniklerin toplamıdır ve bir çarpımın eşleniği eşleniklerin çarpımıdır (Bölüm 6). Gerçek bir $a$ sayısı için $\overline{a} = a$ olur. Bu yüzden şu eşitlik geçerlidir:
$$ \overline{p(c)} = \overline{a_n}\,\overline{c}^{\,n} + \dots + \overline{a_1}\,\overline{c} + \overline{a_0} = a_n\,\overline{c}^{\,n} + \dots + a_1\,\overline{c} + a_0 = p(\overline{c}). $$
$p(c) = 0$ ise $p(\overline{c}) = \overline{0} = 0$ olur.
:::

::: lean thm:fta-conjugate-roots
:::

Böylece gerçek bir polinomun kökleri gerçek eksene göre simetriktir. @fig:fta-conjugate içindeki (a) resmi, $z^5 + z + 1$ polinomunun beş kökünü gösteriyor. Bunlardan ikisi, üçüncü dereceden birim kökler olan $\omega$ ve $\overline{\omega}$ sayılarıdır, çünkü $z^5 + z + 1 = (z^2 + z + 1)(z^3 - z^2 + 1)$.

::: figure fig:fta-conjugate {fig=s23-fta-conjugate width=0.8}
(a) $z^5 + z + 1$ polinomunun kökleri eşlenik çiftler ve bir gerçek kök oluşturur. (b) $z^3 - i$ polinomunun kökleri $-i$ ve $\pm\frac{\sqrt{3}}{2} + \frac{1}{2}\,i$ sayılarıdır. $-i$ kökünün eşleniği olan $i$ bir kök değildir.
:::

::: pitfall pit:fta-real-coefficients (Katsayılar gerçek olmalıdır)
@thm:fta-conjugate-roots gerçek katsayılar ister. $z - i$ polinomunun kökü $i$'dir ama $-i$ değildir. @fig:fta-conjugate içindeki (b) resmi $z^3 - i$ polinomunu gösteriyor: $-i$ kökü vardır ama eşleniği yoktur. Eşlenik kökleri kullanmadan önce bütün katsayıların gerçek olduğunu kontrol edin.
:::

$c$ ve $\overline{c}$ eşlenik kök çifti için iki çarpanın çarpımı gerçek katsayılıdır:
$$ (z - c)(z - \overline{c}) = z^2 - (c + \overline{c})\,z + c\,\overline{c} = z^2 - 2\operatorname{Re} c \; z + |c|^2. $$ {#eq:fta-real-quadratic}
Bu, yalnızca gerçek sayılarla bir çarpanlara ayırma verir.

::: corollary cor:fta-real-factors (Gerçek çarpanlar)
Gerçek katsayılı, derecesi $n \ge 1$ olan her polinom, bir gerçek sayı ile gerçek $x - r$ çarpanlarının ve $b^2 - 4d < 0$ olan gerçek $x^2 + bx + d$ çarpanlarının çarpımıdır.
:::

::: proof
$n$ üzerinde tümevarım kullanırız. $p$'nin gerçek bir $r$ kökü varsa $p(x) = (x - r)\,q(x)$ olur. @thm:fta-factor teoreminin ispatındaki bölme yalnızca $p$'nin katsayılarını ve $r$ sayısını kullanır, bu yüzden $q$'nun katsayıları gerçektir. Gerçek kökü yoksa @thm:fta-fundamental gereğince $p$'nin gerçek olmayan bir $c$ kökü vardır ve $\overline{c} \ne c$ de bir köktür. @thm:fta-factor iki kez uygulanırsa $p(x) = (x - c)(x - \overline{c})\,q(x)$ olur ve ilk iki çarpanın çarpımı, @eq:fta-real-quadratic eşitliğindeki gerçek $s(x)$ ikinci dereceden polinomudur. Bunun gerçek kökü yoktur, bu yüzden $b^2 - 4d < 0$. Şimdi $q$'nun katsayıları da gerçektir. Gerçekten, $\overline{q}$ katsayıları $q$'nun katsayılarının eşlenikleri olan polinom olsun. O zaman $s\,\overline{q} = \overline{p} = p = s\,q$ olur, yani $s\,(q - \overline{q})$ sıfır polinomudur. $q - \overline{q}$ sıfır polinomu olmasaydı çarpımın baş katsayısı $0$ olmazdı. Yani $q = \overline{q}$. Tümevarım hipotezini $q$'ya uygulayın.
:::

::: lean cor:fta-real-factors
:::

::: example ex:fta-leibniz
$x^4 + 1$ polinomunu gerçek çarpanlara ayırın.

$z^4 = -1$ denkleminin kökleri $\frac{\sqrt{2}}{2} \pm \frac{\sqrt{2}}{2}\,i$ ve $-\frac{\sqrt{2}}{2} \pm \frac{\sqrt{2}}{2}\,i$ sayılarıdır. İlk çift için $2\operatorname{Re} c = \sqrt{2}$ ve $|c|^2 = 1$. İkinci çift için $2\operatorname{Re} c = -\sqrt{2}$ ve $|c|^2 = 1$. @eq:fta-real-quadratic gereğince şu eşitlik geçerlidir:
$$ x^4 + 1 = \left(x^2 - \sqrt{2}\,x + 1\right)\left(x^2 + \sqrt{2}\,x + 1\right). $$
Kontrol edin: çarpım $(x^2 + 1)^2 - 2x^2 = x^4 + 1$ olur. @fig:fta-real-factors içindeki resim iki çifti gösteriyor.
:::

::: figure fig:fta-real-factors {fig=s23-fta-real-factors width=0.55}
$x^4 + 1$ polinomunun dört kökü. Her eşlenik çift, gerçek bir ikinci dereceden çarpan verir.
:::

İkinci dereceden çarpanların derecesi çifttir. Bu yüzden derecesi tek sayı olan gerçek bir polinomun bir $x - r$ çarpanı olmak zorundadır.

::: corollary cor:fta-odd-degree (Derece tek sayıysa)
Gerçek katsayılı, derecesi tek sayı olan her polinomun en az bir gerçek kökü vardır.
:::

::: proof
@cor:fta-real-factors sonucunda $p$'nin derecesi, $x - r$ çarpanlarının sayısı ile ikinci dereceden çarpanların sayısının iki katının toplamıdır. Derece tek sayı ise $x - r$ çarpanlarının sayısı tek sayıdır, yani en az $1$'dir ve $r$ gerçek bir köktür.
:::

::: lean cor:fta-odd-degree
:::

Gerçek grafik de bunu gösterir: derece tek sayı ve $a_n > 0$ ise $p(x)$, büyük negatif $x$ değerlerinde negatif, büyük pozitif $x$ değerlerinde pozitiftir, bu yüzden grafik $x$ eksenini keser. @fig:fta-opening içindeki (a) resmi bir örnektir. Çift sayı olan dereceler için böyle bir kural yoktur: $x^4 + 1$ polinomunun gerçek kökü yoktur.

::: check chk:fta-fundamental
1. Gerçek katsayılı bir polinomun kökleri $3$ ve $2 - i$ sayılarıdır. Bir kök daha söyleyin.
2. $z^2 + 2z + 5$ polinomunu birinci dereceden çarpanlara, $x^3 - 8$ polinomunu gerçek çarpanlara ayırın.
3. Gerçek katsayılı, derecesi $3$ olan bir polinomun, her biri katlılığı $1$ olan tam iki gerçek kökü olabilir mi? Açıklayın.
:::
