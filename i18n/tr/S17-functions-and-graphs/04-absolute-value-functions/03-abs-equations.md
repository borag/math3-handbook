---
title: "Mutlak değerli denklemler ve eşitsizlikler"
source: content/S17-functions-and-graphs/04-absolute-value-functions/03-abs-equations.md
source_hash: "d6a3c0a3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Mutlak değerli bir denklemin içinde, mutlak değer işareti olmayan birkaç denklem gizlidir. Bu kısımda onları iki yolla buluyoruz: bir uzaklık resmiyle ve durumlara ayırarak. Her yolun işe yaradığı yerler vardır; durumlara ayırınca sonunda kontrol gerekir.

## Bir mutlak değer ve bir sayı

En basit denklemler ve eşitsizlikler $|u|$ ile bir $c$ sayısını karşılaştırır. Burada $u$, $2x - 5$ gibi herhangi bir ifadenin yerine geçer.

::: proposition prop:abs-basic (Bir mutlak değer)
$u$ bir gerçek sayı olsun ve $c > 0$ olsun.

1. $|u| = c$ eşitliği, ancak ve ancak $u = c$ ya da $u = -c$ ise sağlanır.
2. $|u| < c$ eşitsizliği, ancak ve ancak $-c < u < c$ ise sağlanır.
3. $|u| > c$ eşitsizliği, ancak ve ancak $u < -c$ ya da $u > c$ ise sağlanır.

Ayrıca $|u| = 0$ eşitliği ancak ve ancak $u = 0$ ise sağlanır ve $c < 0$ olduğunda $|u| = c$ denkleminin çözümü yoktur.
:::

::: proof
@prop:abs-cases sonucunu kullanırız. $u \ge 0$ ise $|u| = u$ olur. Sol taraftaki ifadeler $u = c$, $u < c$ ve $u > c$ olur. $-c < 0 \le u$ olduğundan bunlar, $u \ge 0$ için sağ taraftaki koşullara denktir. $u < 0$ ise $|u| = -u$ olur. Önermeler $-u = c$, $-u < c$ ve $-u > c$ olur, yani @prop:ine-moves gereğince $u = -c$, $u > -c$ ve $u < -c$ olur. Bunlar, $u < 0 < c$ olduğundan, $u < 0$ için sağ taraflarla uyuşur. Son iki iddia $|u| \ge 0$ olmasından ve @prop:opp-abs-rules sonucundan çıkar.
:::

Resim, 0'a uzaklıktır. $|u| < 2$ olan sayılar, 0'a uzaklığı 2 birimden az olan sayılardır, yani $(-2, 2)$ aralığı. $|u| > 2$ olan sayılar $[-2, 2]$ kapalı aralığının dışında kalır. $<$ ve $>$ yerine $\le$ ve $\ge$ yazılırsa uç noktalar da kümeye katılır.

::: example ex:abs-solve-eq (Bir denklem)
$|2x - 5| = 3$ denklemini çözün.

@prop:abs-basic gereğince $2x - 5 = 3$ ya da $2x - 5 = -3$ olur. Buradan $x = 4$ ya da $x = 1$ bulunur. Kontrol: $|8 - 5| = 3$ ve $|2 - 5| = 3$.

Uzaklıkla: @prop:abs-product gereğince $|2x - 5| = 2\left|x - \frac52\right|$ olur. Denklem, $x$'in $\frac52$'ye $\frac32$ birim uzakta olduğunu söyler. Bu da aynı iki sayıyı verir.
:::

::: example ex:abs-solve-ineq (İki eşitsizlik)
(a) $|x - 1| < 2$ eşitsizliğini çözün. 1'e uzaklığı 2 birimden az olan $x$ sayıları $(-1, 3)$ açık aralığını oluşturur. @prop:abs-basic ile: $-2 < x - 1 < 2$, yani $-1 < x < 3$.

(b) $|3 - 2x| \ge 5$ eşitsizliğini çözün. @prop:abs-basic sonucunu $\ge$ için uygularsak $3 - 2x \le -5$ ya da $3 - 2x \ge 5$ olur. Birincisi $-2x \le -8$ verir, yani $x \ge 4$. İkincisi $-2x \ge 2$ verir, yani $x \le -1$. Çözüm kümesi, $x \le -1$ ya da $x \ge 4$ olan bütün $x$ sayılarıdır. Deneme: $x = 0$ için $|3| = 3 < 5$ olur; cevabın söylediği gibi 0 bir çözüm değildir.
:::

## İki mutlak değer

::: proposition prop:abs-equal (Eşit iki mutlak değer)
Her $u$ ve $v$ gerçek sayısı için $|u| = |v|$ eşitliği, ancak ve ancak $u = v$ ya da $u = -v$ ise sağlanır.
:::

::: proof
İki taraf da pozitif ya da 0'dır. @thm:abs-triangle ispatının son adımındaki gibi, $|u| = |v|$ eşitliği ancak ve ancak $|u|^2 = |v|^2$, yani $u^2 = v^2$ ise sağlanır. Bu, $(u - v)(u + v) = 0$ demektir, dolayısıyla $u = v$ ya da $u = -v$ olur.
:::

::: example ex:abs-midpoint (Tam ortadaki nokta)
$|x - 1| = |x + 3|$ denklemini çözün.

@prop:abs-equal gereğince $x - 1 = x + 3$ ya da $x - 1 = -(x + 3)$ olur. Birincisi $-1 = 3$ verir ve bu her $x$ için yanlıştır. İkincisi $2x = -2$ verir, yani $x = -1$. Uzaklıklarla: $x$, 1'e ne kadar uzaksa $-3$'e de o kadar uzaktır, yani $x$ orta nokta olan $\frac{1 + (-3)}{2} = -1$ sayısıdır.
:::

## Durumlar ve kontrol

Öbür taraf bir sayı olmadığında sayı doğrusunu durumlara böleriz. Her durumda mutlak değer işaretini @prop:abs-cases ile kaldırırız. Bir durumun çözümü, yalnızca o durumun aralığında yer alıyorsa sayılır.

::: example ex:abs-cases-eq (Bir V ve bir doğru)
$|x - 2| = 2x - 1$ denklemini çözün.

$x \ge 2$ durumu: denklem $x - 2 = 2x - 1$ olur, yani $x = -1$. Ama $-1$, bu durumun aralığı olan $x \ge 2$ içinde değildir. Onu reddederiz.

$x < 2$ durumu: denklem $2 - x = 2x - 1$ olur, yani $x = 1$. Bu, $x < 2$ aralığı içindedir.

Demek ki tek çözüm $x = 1$'dir. Kontrol: $|1 - 2| = 1$ ve $2 \cdot 1 - 1 = 1$. @fig:abs-meet çözümün neden bir tane olduğunu gösterir: $y = 2x - 1$ doğrusu, $y = |x - 2|$ grafiğinin V'siyle bir kez kesişir. Reddedilen $-1$ sayısı, doğrunun V'nin sağ yarısının noktalı uzantısıyla kesiştiği yerdir.
:::

::: figure fig:abs-meet {fig=s17-abs-meet width=0.65}
$y = |x - 2|$ grafiğinin V'si (düz çizgi), $y = 2x - 1$ doğrusu (kesikli çizgi) ve ortak noktaları $(1, 1)$. Noktalı $y = x - 2$ doğrusu kesikli doğruyla $(-1, -3)$ noktasında kesişir. Bu nokta V üzerinde değildir.
:::

## Mutlak değerlerin toplamları

İki mutlak değer olduğunda sayı doğrusu, mutlak değerlerin içindeki iki ifadenin köklerinde üç parçaya ayrılır. Bu köklere kırılma noktaları diyoruz. Ders kitaplarında bunlara kritik nokta da denir.

::: example ex:abs-sum-eq (İki uzaklığın toplamı)
$|x - 1| + |x + 2| = 5$ denklemini çözün.

Kırılma noktaları 1 ve $-2$'dir. Her parçada mutlak değer işaretlerini @prop:abs-cases ile kaldırırız.

$x \ge 1$ için: $(x - 1) + (x + 2) = 2x + 1$. $2x + 1 = 5$ denklemi $x = 2$ verir ve bu değer aralığın içindedir.

$-2 \le x < 1$ için: $(1 - x) + (x + 2) = 3$. $3 = 5$ denkleminin çözümü yoktur.

$x < -2$ için: $(1 - x) + (-x - 2) = -2x - 1$. $-2x - 1 = 5$ denklemi $x = -3$ verir ve bu değer aralığın içindedir.

Demek ki $x = 2$ ya da $x = -3$. Uzaklık resmi de aynı sonucu verir. Sol taraf, $x$'ten 1'e ve $-2$'ye olan uzaklıkların toplamıdır. $x$, $-2$ ile 1 arasındayken bu toplam, doğru parçasının uzunluğu olan 3'tür. Dışarıda ise doğru parçasından uzaklaşılan her 1 birimlik adımda toplam 2 artar. @fig:abs-sum, tabanı düz olan grafiği gösteriyor.
:::

::: figure fig:abs-sum {fig=s17-abs-sum width=0.65}
$y = |x - 1| + |x + 2|$ grafiği: eğim $x < -2$ için $-2$, $[-2, 1]$ üzerinde 0 ve $x > 1$ için 2'dir. $y = 5$ doğrusu grafikle $x = -3$ ve $x = 2$ noktalarında kesişir.
:::

::: pitfall pit:abs-forget-check (Yanlış durumun çözümünü tutmak)
@ex:abs-cases-eq içinde $x \ge 2$ durumu $x = -1$ verir. Durumun cebiri doğrudur ama $-1$ durumun koşulunu sağlamaz ve $|-1 - 2| = 3 \ne -3$ olur. Her durum bir ikilidir: bir denklem ve bir aralık. Bir çözümü yalnızca ikisini de sağlıyorsa tutun.
:::

::: check chk:abs-equations
1. $|3x + 1| = 8$ ve $|3x + 1| = -8$ denklemlerini çözün.
2. $|2x - 3| \le 7$ ve $|x + 4| > 1$ eşitsizliklerini çözün. Cevapları aralık olarak yazın.
3. $|2x - 1| = |x + 5|$ denklemini çözün.
4. $|x + 1| = 3x - 5$ denklemini durumlarla çözün ve cevabınızı kontrol edin.
:::
