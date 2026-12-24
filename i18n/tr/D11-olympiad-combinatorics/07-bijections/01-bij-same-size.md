---
title: Aynı büyüklükte iki küme
source: content/D11-olympiad-combinatorics/07-bijections/01-bij-same-size.md
source_hash: "2a64b2ac"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

D1 Bölüm 1'deki eşleme yoluyla ispat, $f \colon A \to B$ gibi birebir ve örten bir fonksiyonla iki sonlu $A$ ve $B$ kümesinin aynı büyüklükte olduğunu gösterir (@prop:cnt-same-size). Uygulamada iki fonksiyon veririz: $f \colon A \to B$ ve $g \colon B \to A$. Sonra $g(f(a)) = a$ ve $f(g(b)) = b$ eşitliklerini kontrol ederiz. Bu durumda her fonksiyon ötekinin tersidir ve ikisi de birebir eşlemedir. Bu kontrol, $f$'nin birebir ve örten olduğunu doğrudan ispatlamaktan çoğu zaman daha kolaydır. Bu bölümün alışkanlığı da budur: her birebir eşleme kendi tersiyle birlikte gelir.

## Bileşimler

Bir $n$ pozitif tam sayısının bir bileşimi, toplamı $a_1 + \dots + a_k = n$ olan pozitif tam sayılardan oluşan $(a_1, \dots, a_k)$ dizisidir. Sıra önemlidir, bu yüzden $1 + 2$ ve $2 + 1$, 3'ün iki farklı bileşimidir. 3'ün bileşimleri $3$, $2 + 1$, $1 + 2$ ve $1 + 1 + 1$'dir.

::: example ex:bij-compositions (Noktalar arasındaki çubuklar)
Bir sıraya $n$ nokta yazın. Komşu noktalar arasında $n - 1$ boşluk vardır. $(a_1, \dots, a_k)$ bileşimi, ilk $a_1$ noktadan sonra bir çubuk, sonraki $a_2$ noktadan sonra bir çubuk koyar ve böyle sürer. Son parçadan sonra çubuk konmaz. Böylece $k - 1$ boşluktan oluşan bir küme elde edilir: $a_1$, $a_1 + a_2$, ..., $a_1 + \dots + a_{k-1}$ yerlerindeki boşluklar. Tersine, bir boşluk kümesi sırayı bloklara böler ve blokların soldan sağa büyüklükleri bir bileşim oluşturur. İki fonksiyon birbirinin tersidir. Dolayısıyla $n$'nin $k$ parçalı bileşimlerinin sayısı $\binom{n-1}{k-1}$'dir ve $n$'nin bileşimlerinin sayısı $2^{n-1}$'dir, yani boşlukların alt kümelerinin sayısıdır. $n = 3$ için iki boşluğun dört alt kümesi, yukarıdaki dört bileşimi verir.
:::

Aynı resim, $k - 1$ çubukla, $n - k$ noktayla ve parçalar boş olabildiğinde, D1 Bölüm 2'deki yıldızlar ve çubuklar yöntemini verir (@thm:stars-and-bars). Parçaları kısıtlanmış bileşimler, @exr:bij-ones-twos içindeki Fibonacci sayıları gibi başka sayımlara götürür.

## $k$'ye 1 fonksiyonlar

Birebir eşleme, 1'e 1 olan bir fonksiyondur. Bir $f \colon A \to B$ fonksiyonu, $B$'nin her elemanının tam $k$ ters görüntüsü varsa, yani $f(a) = b$ olan tam $k$ tane $a$ elemanı varsa, $k$'ye 1'dir. O zaman $\lvert A \rvert = k \lvert B \rvert$ olur. Bu, D1 Bölüm 2'deki bölme kuralıdır (@prop:sel-division-rule). Burada $A$'nın sınıfları $f$'nin değerine göre verilir. Bir olimpiyat probleminde zor olan kısım fonksiyondur ve ters görüntülerin sayımı çoğu zaman küçük, ayrı bir problemdir.

IMO 2008'deki lambalar temiz bir örnektir. 1'den $2n$'ye numaralanmış $2n$ lamba vardır ve başlangıçta hepsi kapalıdır. Her adımda bir lambanın durumunu değiştiririz: kapalıdan açığa ya da açıktan kapalıya. $k \ge n$ olsun ve $k - n$ çift olsun. $N$, 1'den $n$'ye kadar olan lambalar açık, $n + 1$'den $2n$'ye kadar olan lambalar kapalı bitecek biçimdeki $k$ adımlık dizilerin sayısı olsun. $M$, bu dizilerden $n + 1$'den $2n$'ye kadar olan lambalardan hiçbirinin hiç açılmadığı dizilerin sayısı olsun. Bir dizi, @fig:bij-lamps içindeki gibi, adım adım durumu değiştirilen lambaların listesidir.

::: figure fig:bij-lamps {fig=d11-bij-lamps}
Her yanda $n = 2$ lamba ve $k = 4$ adım için @prop:bij-lamps fonksiyonu: her adım için bir satır, her lamba için bir sütun ve durumu değiştirilen lambada bir nokta. Solda: $M$'nin saydığı türden $1, 1, 1, 2$ dizisi. Sağda: fonksiyonun ona gönderdiği, $N$'nin saydığı türden $2^{k-n} = 4$ dizi. Her biri, 1. lambanın üç değişiminden çift sayıda tanesini 3. lambaya taşır.
:::

::: proposition prop:bij-lamps (IMO 2008, Problem 5)
$N$ ve $M$ yukarıdaki gibi olsun. O zaman $N = 2^{k-n} M$ olur [@imo2008].
:::

::: proof
$M$'nin saydığı türden bir dizi yalnızca 1'den $n$'ye kadar olan lambaların durumunu değiştirir, çünkü $n + i$ lambasının durumunu değiştirmek onu açardı. $i$ lambası açık biter, bu yüzden tek sayıda değiştirilir. $f$, $N$'nin saydığı türden bir diziyi, her $n + i$ lambası değişiminin $i$ lambası değişimine dönüştüğü diziye göndersin.

Görüntü, $M$'nin saydığı türdendir. İlk dizide $i$ lambası tek sayıda, $n + i$ lambası çift sayıda değiştirilir, çünkü $i$ lambası açık, $n + i$ lambası kapalı biter. Görüntüde $i$ lambası, ikisinin toplamı kadar sık değiştirilir, yani tek sayıda, bu yüzden açık biter. Görüntüde $n + 1$'den $2n$'ye kadar olan lambaların durumu hiç değiştirilmez.

Şimdi $M$'nin saydığı türden bir $m$ dizisinin ters görüntülerini sayalım. $m$ içinde $i$ lambası $k_i$ kez değiştirilsin. Böylece her $k_i$ tek sayıdır ve $k_1 + \dots + k_n = k$ olur. Bir ters görüntü, her $i$ lambası için, $i$ lambasını değiştiren $k_i$ adımın bir $T_i$ kümesini seçer. Bu adımlarda ters görüntü onun yerine $n + i$ lambasının durumunu değiştirir. Sonuç, ancak ve ancak $n + i$ lambası çift sayıda değiştirilmişse, yani her $T_i$ çift büyüklükteyse doğru durumda biter. O zaman $i$ lambası $k_i - \lvert T_i \rvert$ kez, yani tek sayıda değiştirilir. @prop:cnt-even-odd gereğince $k_i \ge 1$ elemanlı bir kümenin çift büyüklükte $2^{k_i - 1}$ alt kümesi vardır. Böylece $m$'nin
$$ 2^{k_1 - 1} \cdot 2^{k_2 - 1} \cdots 2^{k_n - 1} = 2^{k - n} $$
ters görüntüsü vardır ve bu sayı $m$'ye bağlı değildir. Demek ki $f$, $2^{k-n}$'ye 1'dir ve $N = 2^{k-n} M$ olur.
:::

Oran, her $n$ ve $k$ için 2'nin bir kuvvetidir ama $M$'nin kendisi uzun bir alterne toplamdır; onu @exr:bij-lamps-count bulur. Bu tipiktir. Birçok elemanı aynı elemana gönderen bir fonksiyon, iki sayımdan hiçbiri kolay değilken bile bunların oranını bulabilir. Doğrudan bir yaklaşım, iki sayıyı da hesaplayıp bölmek zorunda kalırdı.

::: check chk:bij-same-size
1. 5'in 3 parçalı bileşimlerini listeleyin ve her birinin boşluk kümesini verin.
2. $n = 1$ ve $k = 3$ için lambalar probleminin $N = 4$ dizisini ve $M = 1$ dizisini listeleyin, sonra @prop:bij-lamps önermesini kontrol edin.
3. @fig:bij-lamps içinde dört ters görüntünün her birinde 2. lamba neden 4. adımda değiştirilmek zorundadır?
:::
