---
title: "Uzaklık olarak mutlak değer"
source: content/S17-functions-and-graphs/04-absolute-value-functions/01-abs-distance.md
source_hash: "787bdc6c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

S10'da $|a|$ mutlak değeri, $a$ sayısının sayı doğrusu üzerinde 0'a olan uzaklığıdır (@def:opp-absolute-value). Yani $|-5| = 5$ ve $|5| = 5$. Bu kısımda bu resmi bir formüle dönüştürüyoruz ve bölümün geri kalanında kullanılacak kuralları ispatlıyoruz.

## İki durumda formül

S10'daki kurallar (@prop:opp-abs-rules) formülü zaten içerir. Pozitif ya da 0 olan bir sayının 0'a uzaklığı, sayının kendisine eşittir. Negatif bir $a$ sayısı ise 0'ın $-a$ birim solunda yer alır.

::: proposition prop:abs-cases (İki durumda mutlak değer)
Her $a$ gerçek sayısı için
$$|a| = \begin{cases} a & \text{eğer } a \ge 0, \\ -a & \text{eğer } a < 0. \end{cases}$$
:::

İkinci satır çoğu zaman şaşırtır: negatif $a$ için $|a| = -a$. $-a$ içindeki “eksi” işareti sonucu negatif yapmaz. $a = -7$ için formül $-a = -(-7) = 7$ verir.

::: example ex:abs-cases-use (Mutlak değer işaretini kaldırma)
$|x - 4|$ ifadesini mutlak değer işareti olmadan yazın.

İçerideki sayı $x - 4$'tür. $x \ge 4$ olduğunda pozitif ya da 0, $x < 4$ olduğunda negatiftir. Böylece
$$|x - 4| = \begin{cases} x - 4 & \text{eğer } x \ge 4, \\ 4 - x & \text{eğer } x < 4. \end{cases}$$
$x = 1$ için ikinci satır $4 - 1 = 3$ verir ve gerçekten $|1 - 4| = |-3| = 3$ olur.
:::

## İki sayı arasındaki uzaklık

$a$'dan $b$'ye sayı doğrusu üzerindeki uzaklık, aralarındaki doğru parçasının uzunluğudur. Büyük sayıdan küçük sayının çıkarılmasıyla bulunur.

::: proposition prop:abs-distance (Sayı doğrusunda uzaklık)
Her $a$ ve $b$ gerçek sayısı için sayı doğrusunda $a$ ile $b$ arasındaki uzaklık $|a - b|$'dir. Ayrıca $|a - b| = |b - a|$.
:::

::: proof
$a \ge b$ ise uzaklık $a - b$'dir. Bu sayı pozitif ya da 0'dır, bu yüzden @prop:abs-cases gereği $|a - b|$'ye eşittir. $a < b$ ise uzaklık $b - a$'dır. Bu durumda $a - b$ negatiftir, bu yüzden @prop:abs-cases gereği $|a - b| = -(a - b) = b - a$ olur. Her iki durumda da uzaklık $|a - b|$'dir. $a$'dan $b$'ye uzaklık, $b$'den $a$'ya uzaklıkla aynıdır, bu yüzden $|a - b| = |b - a|$.
:::

@fig:abs-distance iki örnek gösteriyor. $-2$ ile 3 arasındaki uzaklık $|-2 - 3| = |-5| = 5$'tir. $-4$ ile $-1$ arasındaki uzaklık $|-4 - (-1)| = |-3| = 3$'tür.

::: figure fig:abs-distance {fig=s17-abs-distance width=0.8}
(a) $-2$ ile 3 arasındaki uzaklık $|-2 - 3| = 5$'tir. (b) $-4$ ile $-1$ arasındaki uzaklık $|-4 - (-1)| = 3$'tür.
:::

Bu okuma, birçok cümleyi formüle dönüştürür. “$x$ sayısının 5'e uzaklığı 2 birimden azdır” cümlesi $|x - 5| < 2$ olur. “$x$ sayısı $-1$'e 3 birim uzaklıktadır” cümlesi $|x - (-1)| = 3$, yani $|x + 1| = 3$ olur. Mutlak değerin içindeki işaret, noktanın işaretinin tersidir: $|x + 1|$, $x$'ten $-1$'e olan uzaklıktır.

::: example ex:abs-distance-read (Mutlak değeri bir uzaklık olarak okuma)
$|x + 1| = 3$ olan bütün $x$ sayılarını bulun.

Denklem, $x$'in $-1$'e 3 birim uzaklıkta olduğunu söyler. Sayı doğrusunda $-1$'in 3 birim sağına ve 3 birim soluna gideriz. Yani $x = 2$ ya da $x = -4$. Kontrol: $|2 + 1| = 3$ ve $|-4 + 1| = |-3| = 3$.
:::

## Çarpımlar ve bölümler

Bir çarpımın mutlak değeri, mutlak değerlerin çarpımıdır. İspat, S15'teki bir karenin karekökünü kullanır: her $a$ için $\sqrt{a^2} = |a|$ (@prop:surd-sqrt-square).

::: proposition prop:abs-product (Çarpımlar ve bölümler)
Her $a$ ve $b$ gerçek sayısı için $|ab| = |a| \cdot |b|$. $b \ne 0$ ise $\left|\frac ab\right| = \frac{|a|}{|b|}$.
:::

::: proof
@prop:surd-sqrt-square gereği $|ab| = \sqrt{(ab)^2} = \sqrt{a^2 b^2}$. Pozitif ya da 0 olan iki sayının çarpımının karekökü, kareköklerin çarpımıdır, bu yüzden $\sqrt{a^2 b^2} = \sqrt{a^2} \cdot \sqrt{b^2} = |a| \cdot |b|$.

Bölüm için $q = \frac ab$ olsun. O zaman $a = qb$ olur ve ilk kısım gereği $|a| = |q| \cdot |b|$ elde ederiz. $b \ne 0$ olduğundan $|b| \ne 0$ da olur ve $|q| = \frac{|a|}{|b|}$ bulunur.
:::

İki özel durum sık karşımıza çıkar. $b = -1$ ile $|-a| = |a|$ elde ederiz, bu S10'daki kuraldır. $a = b$ ile $|a^2| = |a|^2$ elde ederiz ve $a^2 \ge 0$ olduğundan bu $a^2 = |a|^2$ demektir.

::: example ex:abs-factor-out (Bir çarpanı mutlak değerin dışına çıkarma)
@prop:abs-product gereği $|2x - 6| = |2(x - 3)| = 2|x - 3|$ ve $|-3x| = 3|x|$. Ayrıca $|5 - x| = |-(x - 5)| = |x - 5|$. $x$'ten 5'e uzaklık, 5'ten $x$'e uzaklıkla aynıdır.
:::

## Üçgen eşitsizliği

Toplamlarda eşitlik her zaman sağlanmaz. $a = 3$ ve $b = -5$ alın. O zaman $|a + b| = |-2| = 2$ olur ama $|a| + |b| = 8$'dir. Mutlak değerlerin toplamı burada daha büyüktür. Hiçbir zaman daha küçük olmaz.

::: theorem thm:abs-triangle (Üçgen eşitsizliği)
Her $a$ ve $b$ gerçek sayısı için $|a + b| \le |a| + |b|$. Eşitlik ancak ve ancak $ab \ge 0$ ise, yani $a$ ile $b$ zıt işaretli değilse sağlanır.
:::

::: proof
İki taraf da pozitif ya da 0'dır, bu yüzden karelerini karşılaştırırız. @prop:abs-product gereği $|a|^2 = a^2$, $|b|^2 = b^2$ ve $|a| \cdot |b| = |ab|$. Böylece
$$(|a| + |b|)^2 - |a + b|^2 = a^2 + 2|ab| + b^2 - (a^2 + 2ab + b^2) = 2(|ab| - ab).$$
@prop:abs-cases gereği $ab \ge 0$ olduğunda $|ab| - ab = 0$, $ab < 0$ olduğunda $|ab| - ab = -2ab > 0$ olur. Yani karelerin farkı pozitif ya da 0'dır ve ancak ve ancak $ab \ge 0$ ise 0'dır.

Geriye karelerden sayıların kendisine geçmek kalıyor. $u = |a + b|$ ve $v = |a| + |b|$ olsun, ikisi de pozitif ya da 0. $u > v$ ise $u^2 > v^2$ olur, çünkü $u^2 - v^2 = (u - v)(u + v)$ ve iki çarpan da pozitiftir. $u^2 \le v^2$ olduğunu gösterdik, bu yüzden $u \le v$. Aynı şekilde $u^2 = v^2$ ise $u = v$ olur, $u = v$ ise $u^2 = v^2$ olur. Yani eşitlik ancak ve ancak $ab \ge 0$ ise sağlanır.
:::

Adı geometriden gelir. Bir üçgende bir kenar, öteki iki kenarın toplamından hiçbir zaman uzun değildir. Sayı doğrusunda 0'dan $a$'ya, oradan da $a + b$'ye giden yolun uzunluğu $|a| + |b|$'dir. Bu yol $a + b$'de biter ve $a + b$, 0'a $|a + b|$ uzaklıktadır. Yol geri döndüğünde daha uzun olur ve bu, $a$ ile $b$ zıt işaretli olduğunda gerçekleşir.

::: example ex:abs-triangle-use (Üçgen eşitsizliğiyle bir sınır)
$|x| \le 2$ olsun. $|x^2 - 3x + 1|$ için bir üst sınır bulun.

@thm:abs-triangle iki kez ve @prop:abs-product kullanılarak şu bulunur:
$$|x^2 - 3x + 1| \le |x^2| + |3x| + 1 = |x|^2 + 3|x| + 1 \le 4 + 6 + 1 = 11.$$
11 sınırına $x = -2$ için ulaşılır: $4 + 6 + 1 = 11$. Orada üç terim de pozitiftir.
:::

::: pitfall pit:abs-minus-x (Mutlak değer eksi işaretlerini silmez)
Sık yapılan bir hata “$|-x| = x$” ya da “$|a - b| = a + b$” yazmaktır. Mutlak değer işareti her eksiyi artıya çevirmez. Kural $|-x| = |x|$'tir ve $|-x| = x$ yalnızca $x \ge 0$ için geçerlidir. $x = -3$ için $|-x| = 3$'tür, $-3$ değil. Aynı şekilde $|a - b|$ bir uzaklıktır ve $|a + b| = |a| + |b|$ yalnızca $a$ ile $b$ zıt işaretli olmadığında geçerlidir.
:::

::: check chk:abs-distance
1. $|2x + 5|$ ifadesini iki durumda mutlak değer işareti olmadan yazın.
2. $-3.5$ ile 2 arasındaki uzaklığı ve $-7$ ile $-12$ arasındaki uzaklığı bulun.
3. “$t$ sayısı $-2$'ye en fazla 4 birim uzaklıktadır” cümlesini mutlak değerlerle yazın.
4. $|a + b| < |a| + |b|$ olan $a$ ve $b$ sayıları bulun; ayrıca $|a + b| = |a| + |b|$ ve $a \ne b$ olan $a$ ve $b$ sayıları bulun.
:::
