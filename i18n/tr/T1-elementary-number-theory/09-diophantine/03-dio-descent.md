---
title: Sonsuz iniş
source: content/T1-elementary-number-theory/09-diophantine/03-dio-descent.md
source_hash: "232c0039"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Fermat en sevdiği yönteme **sonsuz iniş** (infinite descent) adını verdi. Bir denklemin pozitif tam sayılarda çözümü olmadığını göstermek için, her çözümün, kendisine bağlı pozitif tam sayı daha küçük olan başka bir çözüm verdiği gösterilir. O zaman çözümler, @fig:dio-descent içindeki resimde olduğu gibi, giderek küçülen pozitif tam sayılardan oluşan sonu gelmeyen bir zincir oluştururdu; böyle bir zincir yoktur.

::: figure fig:dio-descent {fig=t1-dio-descent width=0.7}
Bir resimde iniş. $z_0$ içeren bir çözüm, $z_1 < z_0$ olan bir çözüm verir; o da $z_2 < z_1$ olan bir çözüm verir ve böyle sürer. Adımlar $z = 1$ değerinin altına inemez, bu yüzden ilk çözüm var olamaz.
:::

::: proposition prop:dio-descent (İniş ilkesi)
$S$, bir denklemin çözümlerinden oluşan bir küme olsun ve $h$, $S$ içindeki her çözüme bir pozitif tam sayı atasın. Her $s \in S$ çözümü için $h(s') < h(s)$ olacak şekilde bir $s' \in S$ çözümü varsa, $S$ boştur.
:::

::: proof
$S$ boş olmasaydı, $h(s)$ değerlerinin kümesi [[well-ordering-principle|iyi sıralama ilkesi]] gereğince bir en küçük elemana sahip olurdu; buna $h(s_0)$ deyin. $s_0'$ çözümünün değeri daha küçük olurdu. Bu bir çelişkidir.
:::

::: lean prop:dio-descent
:::

İlk örnek: $\sqrt 2$ irrasyoneldir. $\sqrt 2 = p/q$ olsun; burada $p$ ve $q$ pozitif tam sayılardır. $1 < \sqrt 2 < 2$ olduğundan $q < p < 2q$ elde ederiz. Kısa bir hesap şunu verir:
$$
\sqrt 2 = \frac{2q - p}{p - q} ,
$$
ve $0 < p - q < q$ olur. Yani her gösterimin, paydası daha küçük başka bir gösterimi vardır ve @prop:dio-descent önermesi işi bitirir.

## $x^4 + y^4 = z^2$ denklemi

::: theorem thm:dio-fermat-four (Fermat)
$x^4 + y^4 = z^2$ denkleminin pozitif tam sayılarda çözümü yoktur.
:::

::: proof
$(x, y, z)$ pozitif tam sayılarda bir çözüm olsun. Daha küçük $z$ içeren bir çözüm kurarız ve @prop:dio-descent önermesi ispatı tamamlar.

Bir $p$ asalı hem $x$'i hem $y$'yi bölüyorsa $p^4$, $z^2$'yi böler. O zaman $p^2$, $z$'yi böler ve $(x/p, y/p, z/p^2)$, daha küçük $z$ içeren bir çözümdür. Bu yüzden $\gcd(x, y) = 1$ kabul edebiliriz. O zaman $(x^2, y^2, z)$ ilkel bir Pisagor üçlüsüdür. Gerekirse $x$ ile $y$'nin yerini değiştirerek $y$'yi çift alabiliriz ve @thm:dio-pythagorean gereğince
$$
x^2 = m^2 - n^2, \qquad y^2 = 2mn, \qquad z = m^2 + n^2
$$
olur; burada $m > n > 0$ aralarında asaldır ve zıt paritelidir. $m$ çift, $n$ tek sayı olsaydı $x^2 = m^2 - n^2 \equiv -1 \pmod 4$ olurdu ve bu imkânsızdır. Demek ki $m$ tek, $n$ çifttir.

Şimdi $\gcd(m, n) = 1$ olmak üzere $x^2 + n^2 = m^2$ olur, yani $(x, n, m)$ ilkel bir üçlüdür ve $n$ çifttir. Yine @thm:dio-pythagorean gereğince $n = 2rs$ ve $m = r^2 + s^2$ olur; burada $r > s > 0$ aralarında asaldır. O zaman
$$
y^2 = 2mn = 4 rs (r^2 + s^2) .
$$
$r$, $s$ ve $r^2 + s^2$ çarpanları ikişer ikişer aralarında asaldır ve çarpımları $(y/2)^2$ karesidir. Bu yüzden her biri bir karedir: $r = u^2$, $s = v^2$ ve $r^2 + s^2 = w^2$; burada $u, v, w$ pozitif tam sayılardır. Bu, $u^4 + v^4 = w^2$ verir; yani yeni bir çözümdür. Büyüklüğü $w \leq w^2 = m \leq m^2 < m^2 + n^2 = z$ olur.
:::

::: lean thm:dio-fermat-four
:::

$x^4 + y^4 = z^4 = (z^2)^2$ eşitliği $x^4 + y^4 = Z^2$ denkleminin bir çözümü olacağından, Fermat'nın son teoreminin $n = 4$ durumunu elde ederiz (@sec:dio-flt).

::: proposition prop:dio-flt4 (Fermat'nın son teoremi, $n = 4$ için)
$x^4 + y^4 = z^4$ denkleminin pozitif tam sayılarda çözümü yoktur. $4$, $n$'yi böldüğü her durumda aynısı $x^n + y^n = z^n$ için de geçerlidir.
:::

::: proof
İlk iddia, $Z = z^2$ alınarak @thm:dio-fermat-four teoreminden çıkar. $n = 4k$ ise $x^n + y^n = z^n$ denkleminin bir çözümü, ilk denklemin $(x^k, y^k, z^k)$ çözümünü verir.
:::

::: lean prop:dio-flt4
:::

## Fermat'nın dik üçgen teoremi

Bir $n$ pozitif tam sayısı, üç kenarı da rasyonel olan bir dik üçgenin alanıysa **kongrüent sayı**dır (congruent number). $3, 4, 5$ üçgeni 6'nın kongrüent olduğunu gösterir. Bir üçgeni $1/k$ ile ölçeklemek alanı $k^2$'ye böler, bu yüzden $n$ ve $nk^2$ birlikte kongrüenttir. @fig:dio-right-triangle içindeki resim, 5 ve 7'nin de kongrüent olduğunu daha az belirgin üçgenlerle gösterir.

::: figure fig:dio-right-triangle {fig=t1-dio-right-triangle width=0.95}
Kenarları rasyonel olan ve alanları 6, 5 ve 7 olan dik üçgenler, aynı ölçekte çizilmiş. İkincinin dik kenarları $3/2$ ve $20/3$, üçüncününkiler $24/5$ ve $35/12$'dir.
:::

1 kongrüent bir sayı mıdır? Fermat, Diofantos'un kitabının kendi nüshasına düştüğü bir notta bunun doğru olmadığını ispatladı. Bu, onun bize bıraktığı, iniş yöntemiyle yapılmış tek tam ispattır [@weil1984]. İspat, @thm:dio-fermat-four için bir tamamlayıcıya ihtiyaç duyar.

::: lemma lem:dio-four-minus
$x^4 - y^4 = z^2$ denkleminin pozitif tam sayılarda çözümü yoktur.
:::

::: proof
$(x, y, z)$ pozitif tam sayılarda bir çözüm olsun. Daha önceki gibi $\gcd(x, y) = 1$ kabul edebiliriz; o zaman $(z, y^2, x^2)$ ilkel bir üçlüdür: $z^2 + (y^2)^2 = (x^2)^2$. Daha küçük $x$ içeren bir çözüm buluruz.

$y$ tek sayıysa, @thm:dio-pythagorean gereğince bir $m > n > 0$ için $y^2 = m^2 - n^2$ ve $x^2 = m^2 + n^2$ olur. Çarparsak $m^4 - n^4 = (xy)^2$ elde ederiz. Bu, $m < x$ olan bir çözümdür.

$y$ çiftse, $y^2 = 2mn$ ve $x^2 = m^2 + n^2$ olur; burada $m$ ve $n$ aralarında asaldır ve zıt paritelidir. $2mn$ bir kare olduğundan, $m$ ve $n$ sayılarından tek sayı olanı bir $P^2$ karesidir, çift sayı olanı ise bir karenin iki katıdır. Şimdi $(m, n, x)$ ilkel bir üçlüdür, bu yüzden uzunluğu çift olan dik kenarı $2pq$, uzunluğu tek sayı olan dik kenarı $p^2 - q^2$ olur; burada $p$ ve $q$ aralarında asaldır. Çift dik kenar bir karenin iki katı olduğundan $pq$ bir karedir ve $p = P_1^2$, $q = Q_1^2$ olur. Uzunluğu tek sayı olan dik kenar $P^2 = P_1^4 - Q_1^4$ verir. Bu, $P_1 \leq p < p^2 + q^2 = x$ olan bir çözümdür.
:::

::: theorem thm:dio-right-triangle (Fermat'nın dik üçgen teoremi)
Kenarları rasyonel olan hiçbir dik üçgenin alanı bir rasyonel sayının karesine eşit olamaz. Özellikle hiçbir kare sayı kongrüent değildir.
:::

::: proof
Kenarları rasyonel olan bir dik üçgenin alanı, $r$ rasyonel olmak üzere $r^2$ olsun. Kenarları bir ortak paydayla çarpmak, sonra en büyük ortak bölenlerine bölmek alanı bir rasyonel kareyle çarpar. Bu yüzden kenarların, $ab/2$ bir kare olan ilkel bir $(a, b, c)$ üçlüsü oluşturduğunu kabul edebiliriz. @thm:dio-pythagorean gereğince
$$
\frac{ab}{2} = mn(m - n)(m + n) .
$$
Dört çarpan ikişer ikişer aralarında asaldır: $m$ ve $n$ zıt paritelidir ve aralarında asaldır, bu yüzden $m \pm n$ tek sayılardır; $m + n$ ile $m - n$'nin bir ortak böleni $2m$'yi ve $2n$'yi böler. Çarpımları bir kare olduğundan her biri bir karedir: $m = X^2$, $n = Y^2$ ve $m^2 - n^2 = (m + n)(m - n) = W^2$. O zaman pozitif tam sayılarla $X^4 - Y^4 = W^2$ olur ve @lem:dio-four-minus lemması bunu dışlar.
:::

Hangi tam sayıların kongrüent olduğuna karar vermek zor bir problemdir. Bu, $y^2 = x^3 - n^2 x$ eğrisinin rasyonel noktalarına bağlıdır ve T4'ün bir konusudur.

::: check chk:dio-descent
1. $p/q = \sqrt 2$ için $\sqrt 2 = (2q - p)/(p - q)$ özdeşliğini kontrol edin.
2. Dik kenarları $24/5$ ve $35/12$ olan üçgenin hipotenüsünün $337/60$, alanının 7 olduğunu kontrol edin.
3. @prop:dio-flt4 Fermat'nın son teoremini neden $n = 4$ ve $n$'nin tek sayı olan bir asal olduğu üslere indirger?
:::
