---
title: "Her üçgeni çözmek"
source: content/S19-trigonometry/04-sine-cosine-laws/04-law-solving.md
source_hash: "f63d43e2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir üçgeni çözmek, bildiğimiz elemanlardan üçgenin üç kenarını ve üç açısını bulmaktır. Bölüm 1 dik üçgenleri çözdü. Şimdi her üçgeni çözebiliriz. S16'daki eşlik kuralları hangi üç elemanın bir üçgeni belirlediğini söyler, iki teorem de öbür elemanları hesaplar.

## Dört durum

| Bilinen elemanlar | S16'daki kural | İlk adım | Sonra |
| --- | --- | --- | --- |
| üç kenar (KKK) | @thm:cgr-sss | bir açı için kosinüs teoremi | ikinci bir açı için kosinüs teoremi |
| iki kenar ve aralarındaki açı (KAK) | @def:cgr-axiom-sas | üçüncü kenar için kosinüs teoremi | ikinci bir açı için kosinüs teoremi |
| iki açı ve bir kenar (AKA ya da AAK) | @thm:cgr-asa, @thm:pll-aas | üçüncü açı için iç açılar toplamı | iki kenar için sinüs teoremi |
| iki kenar ve birinin karşısındaki açı (KKA) | yok | ikinci bir açı için sinüs teoremi | sıfır, bir ya da iki üçgen |

Her durumda üçüncü açı, $A + B + C = 180^\circ$ olan iç açılar toplamından bulunur. Mümkün olduğunda yuvarlanmış sonuçları değil, verilen sayıları kullanın. Böylece hatalar adım adım büyümez.

Sinüs teoremi bir açıyı sinüsüyle verir ve @pit:law-one-sine burada geçerlidir: açı dar ya da geniş olabilir. Kosinüs teoremi bir açıyı kosinüsüyle verir ve bu, açıyı belirler (@prop:law-cosine-fixes). Bu yüzden KKK ve KAK durumlarında açılar için kosinüs teoremini kullanın. Orada sinüs teoremini kullanırsanız, onu yalnızca en uzun olmayan bir kenarın karşısındaki açı için kullanın. Böyle bir açı dardır, çünkü bir üçgenin dar olmayan en çok bir açısı vardır (@cor:pll-one-obtuse) ve bu açı en uzun kenarın karşısındadır (@thm:iso-larger-side).

::: example ex:law-sas (İki kenar ve aralarındaki açı)
$b = 8$, $c = 5$ ve $A = 110^\circ$ olan üçgeni çözün.

Kosinüs teoremine göre $a^2 = 64 + 25 - 80 \cos 110^\circ \approx 89 + 27.36 = 116.36$, yani $a \approx 10.79$. $c = 5$ kenarı en uzun değildir, bu yüzden $C$ dardır ve sinüs teoremi $\sin C = \frac{5 \sin 110^\circ}{10.79} \approx 0.4355$ verir, yani $C \approx 25.82^\circ$. Sonra $B \approx 180^\circ - 110^\circ - 25.82^\circ = 44.18^\circ$ bulunur.
:::

## İki kenar ve birinin karşısındaki açı

KKA diye bir eşlik kuralı yoktur ve nedeni @fig:law-ssa içinde görülür. $A$ açısı ile $b = CA$ ve $a = CB$ kenarları verilsin. $A$ açısını çizin ve bir kenarı üzerinde $A$'dan $b$ uzaklıkta $C$ noktasını işaretleyin. $B$ noktası açının öbür kenarı üzerindedir ve $C$'ye $a$ uzaklıktadır. Yani $B$, merkezi $C$ ve yarıçapı $a$ olan çember üzerindedir. Bu çember açının kenarını iki noktada ya da tek bir noktada kesebilir, ya da hiç kesmeyebilir.

::: figure fig:law-ssa {fig=s19-law-ssa width=0.9}
$A = 30^\circ$ açısı, $b = CA = 10$ ve $a = 6$. $C$'den inen yükseklik 5'tir. Merkezi $C$, yarıçapı 6 olan çember açının öbür kenarını $B_1$ ve $B_2$ noktalarında keser, yani bu elemanlara sahip iki üçgen vardır.
:::

::: proposition prop:law-ssa (Belirsiz durum)
$A$ açısı ile $a$ ve $b$ kenarları verilsin ve $h = b \sin A$ olsun.

1. $A$ dar ise: $a < h$ olduğunda üçgen yoktur, $a = h$ olduğunda bir dik üçgen vardır, $h < a < b$ olduğunda iki üçgen vardır, $a \ge b$ olduğunda bir üçgen vardır.
2. $A$ dik ya da geniş ise: $a > b$ olduğunda bir üçgen vardır, $a \le b$ olduğunda yoktur.
:::

::: proof
Açının ilk kenarı, $A$ orijinde olmak üzere, $A$'dan pozitif $x$ ekseni boyunca giden ışın olsun. O zaman $C = (b \cos A, b \sin A) = (p, h)$ olur ve $p = b \cos A$'dır, tıpkı @thm:law-cosines teoreminin ispatındaki gibi. $B = (x, 0)$ noktası için $(x - p)^2 + h^2 = a^2$ olduğunda $CB = a$ olur. Üçgen, $x > 0$ olduğunda vardır, çünkü $B$ ışın üzerinde olmalı ve $A$'dan farklı olmalıdır.

$a < h$ ise denklemin çözümü yoktur. $a = h$ ise tek çözümü $x = p$ vardır ve $B$'deki açı diktir. $a > h$ ise $k = \sqrt{a^2 - h^2}$ olmak üzere $x = p \pm k$ biçiminde iki çözümü vardır. Büyük olan, $p + k > 0$ olduğunda pozitiftir, küçük olan ise $p - k > 0$ olduğunda pozitiftir.

$A$ dar olsun; o zaman $p > 0$ olur. Ayrıca $a > h$ olsun. O zaman $p + k > 0$ olur, yani en az bir üçgen vardır. Ayrıca $p - k > 0$, $k < p$ demektir, yani $a^2 - h^2 < p^2$, ya da $a^2 < p^2 + h^2 = b^2$. Demek ki ikinci çözüm, ancak ve ancak $a < b$ ise ikinci bir üçgen verir.

$A$ dik ya da geniş olsun, yani $p \le 0$ olsun. O zaman $p - k < 0$ olur ve $p + k > 0$, $k > -p \ge 0$ demektir, yani $a^2 - h^2 > p^2$, ya da $a > b$.
:::

KKA için **belirsiz durum** adı bu iki üçgenden gelir. İki üçgenin olduğu durumda $B_1$ ve $B_2$'deki açılar bütünlerdir: $CB_1B_2$ üçgeni ikizkenardır, bu yüzden taban açıları eşittir ve $AB_1C$ açısı bunlardan birinin bütünleridir. Bu, Kısım 1'deki, sinüsü aynı olan açı çiftidir.

::: example ex:law-two (İki üçgen)
$A = 30^\circ$, $b = 10$ ve $a = 6$ olan üçgeni çözün (@fig:law-ssa).

Burada $h = 10 \sin 30^\circ = 5$ ve $5 < 6 < 10$ olduğundan iki üçgen vardır. Sinüs teoremine göre $\sin B = \frac{10 \sin 30^\circ}{6} = \frac56$ olur. Yani $B \approx 56.44^\circ$ ya da $B \approx 123.56^\circ$.

İlk üçgende $C \approx 180^\circ - 30^\circ - 56.44^\circ = 93.56^\circ$ ve $c = \frac{6 \sin 93.56^\circ}{\sin 30^\circ} \approx 11.98$ olur. İkincisinde $C \approx 26.44^\circ$ ve $c \approx 5.34$ olur.
:::

::: example ex:law-one (Yalnızca bir üçgen)
$A = 30^\circ$, $b = 10$ ve $a = 12$ olan üçgeni çözün.

Burada $a \ge b$ olduğundan bir üçgen vardır. Sinüs teoremi $\sin B = \frac{10 \cdot \frac12}{12} = \frac{5}{12}$ verir, yani $B \approx 24.62^\circ$ ya da $B \approx 155.38^\circ$. İkinci değer olanaksızdır, çünkü $30^\circ + 155.38^\circ > 180^\circ$ olur. Demek ki $B \approx 24.62^\circ$, $C \approx 125.38^\circ$ ve $c = \frac{12 \sin 125.38^\circ}{\sin 30^\circ} \approx 19.57$ olur.
:::

::: pitfall pit:law-ssa-calculator (Hesap makinesi tek bir açı gösterir)
KKA durumunda hesap makinesi yalnızca dar $B$ açısını verir. Geniş $180^\circ - B$ açısını da her zaman deneyin: $A + (180^\circ - B) < 180^\circ$ ise, yani dar $B$ açısı $A$'dan büyükse ikinci bir üçgen verir. $\sin B = 1$ ise iki açı da $90^\circ$'dir ve tek üçgen vardır. $\sin B > 1$ ise hiç üçgen yoktur.
:::

::: check chk:law-solving
1. $A = 50^\circ$, $b = 10$ ve $a = 8$ olan kaç üçgen vardır? $a = 7$ olursa kaç üçgen vardır?
2. $a = 7$, $b = 8$ ve $c = 9$ olan üçgeni çözün.
3. $A = 120^\circ$, $a = 14$ ve $b = 10$ olan üçgeni çözün.
:::
