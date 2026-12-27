---
title: Bir noktadan geçen doğrular
source: content/S14-linear-functions/05-parallel-perpendicular/03-ppl-through.md
source_hash: "da80b13e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir çiftçinin düz bir kanalı ve kanalın yanında bir evi var. Evden kanala en kısa hendeği kazmak istiyor. S12, bir noktadan bir doğruya en kısa yolun dikme olduğunu söyler. Bu yüzden evinden geçen ve kanala dik olan doğruya, bir de bu doğrunun kanalla kesiştiği noktaya ihtiyacı var. Bu kısımda verilen bir noktadan geçen ve verilen bir doğruya paralel ya da dik olan doğruların denklemlerini yazıyoruz. Sonra bunları bir doğruya en kısa yolu ve bir doğru parçasının orta dikmesini bulmak için kullanıyoruz.

## Bir noktadan geçen dikme

Kısım 1'de bir noktadan geçen paraleli bulduk. Eğimini bildiğimiz sürece dikmeyi yazmak da aynı derecede kolaydır.

::: proposition prop:ppl-perp-through (Bir noktadan geçen dikme)
$L$, $y = mx + b$ doğrusu olsun ve $P = (x_1, y_1)$ herhangi bir nokta olsun.

1. $m \neq 0$ ise $P$'den geçen ve $L$'ye dik olan doğru $y - y_1 = -\tfrac{1}{m}(x - x_1)$ doğrusudur.
2. $m = 0$ ise, yani $L$ yatay ise, $P$'den geçen ve $L$'ye dik olan doğru $x = x_1$ düşey doğrusudur.
:::

::: proof
1. $K$, $y - y_1 = -\tfrac{1}{m}(x - x_1)$ doğrusu olsun. Bu doğru $P$'den geçer ve Bölüm 4'e göre eğimi $-\tfrac{1}{m}$'dir. $m \times (-\tfrac{1}{m}) = -1$ olduğundan $K$ doğrusu, @thm:ppl-perp gereği $L$'ye diktir. S12'ye göre $P$'den geçen ve $L$'ye dik olan yalnızca bir doğru vardır, o da $K$'dir.

2. $L$ yataydır ve $x = x_1$ düşey doğrusu $P$'den geçer. İki eksenin dik olması gibi, bir yatay doğru ile bir düşey doğru diktir. Yine $P$'den geçen yalnızca bir dikme vardır.
:::

@fig:ppl-through, $y = 2x - 1$ doğrusunu, $P = (7, 3)$ noktasını ve $P$'den geçen iki doğruyu gösteriyor: paralel olanı ve dik olanı.

::: figure fig:ppl-through {fig=s14-ppl-through width=0.6}
$y = 2x - 1$ doğrusu ve $P = (7, 3)$ noktası. $P$'den geçen kesikli doğru ona paraleldir: $y = 2x - 11$. $P$'den geçen öbür doğru ona diktir ve onu $(3, 5)$ noktasında keser. Bu nokta, doğrunun $P$'ye en yakın noktasıdır.
:::

::: example ex:ppl-shortest (Bir doğruya en kısa yol)
Kanal $y = 2x - 1$ doğrusudur ve ev $P = (7, 3)$ noktasındadır. Birim 10 m'dir. Kanalın eve en yakın noktasını ve hendeğin uzunluğunu bulun.

Adım 1. Kanalın eğimi 2'dir. Hendeğin eğimi, bunun çarpmaya göre tersinin ters işaretlisi olan $-\tfrac{1}{2}$'dir.

Adım 2. Hendek $y - 3 = -\tfrac{1}{2}(x - 7)$ doğrusu üzerindedir, yani $y = -\tfrac{1}{2}x + \tfrac{13}{2}$.

Adım 3. Hendek kanalı $2x - 1 = -\tfrac{1}{2}x + \tfrac{13}{2}$ olduğu yerde keser. İki tarafa $\tfrac{1}{2}x + 1$ ekleyin: $\tfrac{5}{2}x = \tfrac{15}{2}$, yani $x = 3$. O zaman $y = 2 \times 3 - 1 = 5$. En yakın nokta $(3, 5)$'tir.

Adım 4. $(7, 3)$'ten $(3, 5)$'e yatay değişim $-4$, düşey değişim 2'dir. S12'deki koordinat düzleminde uzaklık formülüne göre uzunluk $\sqrt{4^{2} + 2^{2}} = \sqrt{20}$ birimdir. Her birim 10 m olduğundan bu, $\sqrt{20} \times 10 = \sqrt{2000}$ m eder. $44^{2} = 1936$ ve $45^{2} = 2025$ olduğundan bu uzunluk 44 m ile 45 m arasındadır.
:::

$P$'den geçen paralel daha kolaydır: eğimi aynı olan 2'dir, yani $y - 3 = 2(x - 7)$, bu da $y = 2x - 11$ demektir.

::: example ex:ppl-vertical-case (Örnek olmayan bir durum)
$(3, -2)$ noktasından geçen ve $x = 5$ doğrusuna dik olan doğruyu bulun. “Eğimin çarpmaya göre tersinin ters işaretlisini alın” kuralı burada uygulanmaz, çünkü $x = 5$ düşey doğrusunun eğimi tanımsızdır. Düşey bir doğruya dik olan doğru yataydır. Bu yüzden cevap $y = -2$'dir. @prop:ppl-perp-through içindeki formül, eğimi 0 olmayan bir doğru ister.
:::

## Bir doğru parçasının orta noktası

Bir doğru parçasının orta dikmesini bulmak için onun orta noktasına ihtiyacımız var.

::: proposition prop:ppl-midpoint (Orta nokta)
$A = (x_1, y_1)$ ve $B = (x_2, y_2)$ iki nokta olsun.
$$M = \left(\frac{x_1 + x_2}{2}, \frac{y_1 + y_2}{2}\right)$$
noktası $AB$ doğru parçası üzerindedir ve $A$'ya olan uzaklığı $B$'ye olan uzaklığına eşittir.
:::

::: proof
$A$'dan $M$'ye yatay değişim $\frac{x_1 + x_2}{2} - x_1 = \frac{x_2 - x_1}{2}$, düşey değişim $\frac{y_2 - y_1}{2}$'dir. $M$'den $B$'ye yatay değişim $x_2 - \frac{x_1 + x_2}{2} = \frac{x_2 - x_1}{2}$, düşey değişim $\frac{y_2 - y_1}{2}$'dir, yani aynıdır. Böylece $A$'dan $B$'ye gidiş, $A$'dan $M$'ye gidişin iki kez yapılmasıdır. Dolayısıyla $M$, $AB$ doğru parçası üzerinde, $A$ ile $B$ arasındadır.

Gidişin yatay ya da düşey bir parçası yoksa $AM$ ve $MB$, yatay ya da düşey bir doğru parçasının iki yarısıdır ve uzunlukları eşittir. Aksi hâlde $AM$ ve $MB$, iki dik kenarı aynı olan iki dik üçgenin hipotenüsleridir. Bu dik kenarlar $\left|\frac{x_2 - x_1}{2}\right|$ ve $\left|\frac{y_2 - y_1}{2}\right|$'dir. S12'ye göre bu üçgenler eştir, yani $AM = MB$.
:::

Orta noktanın birinci koordinatı birinci koordinatların, ikinci koordinatı da ikinci koordinatların aritmetik ortalamasıdır. Örneğin $(1, 2)$ ve $(5, 4)$ noktalarının orta noktası $\left(\frac{1 + 5}{2}, \frac{2 + 4}{2}\right) = (3, 3)$'tür.

## Orta dikme

S12'den hatırlayın: bir doğru parçasının orta dikmesi, orta noktasından geçen ve ona dik olan doğrudur. Bu doğrunun her noktasının doğru parçasının bir ucuna uzaklığı, öbür ucuna uzaklığına eşittir.

::: example ex:ppl-bisector (Bir orta dikme)
$A = (1, 2)$ noktasından $B = (5, 4)$ noktasına çizilen doğru parçasının orta dikmesini bulun. @fig:ppl-bisector bunu gösteriyor.

Adım 1. Orta nokta $M = (3, 3)$'tür.

Adım 2. $AB$'nin eğimi $\frac{4 - 2}{5 - 1} = \tfrac{1}{2}$'dir, bu yüzden dik doğrunun eğimi $-2$'dir.

Adım 3. $M$'den geçen ve eğimi $-2$ olan doğru $y - 3 = -2(x - 3)$'tür, yani $y = -2x + 9$.

Adım 4. Doğrunun bir noktasıyla, örneğin $C = (4, 1)$ ile kontrol edin. S12'deki uzaklık formülüyle $CA^{2} = 3^{2} + 1^{2} = 10$ ve $CB^{2} = 1^{2} + 3^{2} = 10$. Demek ki $C$, $A$'ya ne kadar uzaksa $B$'ye de o kadar uzaktır.
:::

::: figure fig:ppl-bisector {fig=s14-ppl-bisector width=0.55}
$A = (1, 2)$ noktasından $B = (5, 4)$ noktasına çizilen doğru parçası, orta noktası $M = (3, 3)$ ve orta dikmesi $y = -2x + 9$. Orta dikmenin $C = (4, 1)$ noktası $A$'ya ne kadar uzaksa $B$'ye de o kadar uzaktır.
:::

::: pitfall pit:ppl-old-intercept (Eski $y$-keseni)
Hoa, $(2, 5)$ noktasından geçen ve $y = 2x + 3$ doğrusuna dik olan doğruyu istiyor. $y = -\tfrac{1}{2}x + 3$ yazıyor. Eğimi doğru buldu ama eski doğrunun $y$-keseni olan 3'ü korudu. Onun doğrusu $(2, 5)$'ten geçmez, çünkü $-\tfrac{1}{2} \times 2 + 3 = 2$ eder. Yeni doğrunun kendi $y$-keseni vardır. Bunu verilen noktadan nokta-eğim biçimiyle bulun: $y - 5 = -\tfrac{1}{2}(x - 2)$, yani $y = -\tfrac{1}{2}x + 6$.
:::

::: check chk:ppl-through
1. $(2, -1)$ noktasından geçen ve $y = -4x + 3$ doğrusuna dik olan doğrunun denklemini yazın.
2. $(-3, 4)$ noktasından geçen ve $2x - y = 7$ doğrusuna paralel olan doğrunun denklemini ve aynı noktadan geçen, ona dik olan doğrunun denklemini yazın.
3. $(-2, 5)$ ve $(6, -1)$ noktalarının orta noktasını bulun.
4. $(0, 0)$ noktasından $(4, 2)$ noktasına çizilen doğru parçasının orta dikmesini bulun.
:::
