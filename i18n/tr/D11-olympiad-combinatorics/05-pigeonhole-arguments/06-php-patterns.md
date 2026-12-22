---
title: Monoton örüntüler
source: content/D11-olympiad-combinatorics/05-pigeonhole-arguments/06-php-patterns.md
source_hash: "7a482bcf"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

D1 Bölüm 4'teki Erdős-Szekeres teoremi, birbirinden farklı $rs + 1$ gerçek sayıdan oluşan her dizinin $r + 1$ uzunluğunda artan bir alt dizisi ya da $s + 1$ uzunluğunda azalan bir alt dizisi olduğunu söyler (@thm:erdos-szekeres). İspatı bir güvercin yuvası adımıydı. Her terime, o terimde biten en uzun artan alt dizinin uzunluğunu etiket olarak verin. Hiçbir etiket $r$'yi aşmıyorsa $rs + 1$ terim $r$ etiketi paylaşır ve bir etiketi $s + 1$ terim paylaşır. Aynı etikete sahip iki terim soldan sağa artamaz, çünkü o zaman sonraki terim daha büyük bir etiket alırdı. Demek ki bu $s + 1$ terim azalır.

Teorem, yeterince uzun her dizide bir düzen bulur. Bu kısımda teoremi kullanıyoruz, sonra düzenin eğimlerde olduğu, düzlemdeki noktalar için bir sürümünü ispatlıyoruz.

## Kullanımda diziler

::: example ex:php-points-chain (Bir nokta zinciri)
Düzlemde $n^2 + 1$ noktanın $x$-koordinatları birbirinden farklı, $y$-koordinatları da birbirinden farklı olsun. O zaman bunlardan $n + 1$ tanesi soldan sağa yükselen bir zincir ya da alçalan bir zincir oluşturur. Noktaları $x$'e göre sıralayın ve $y$-koordinatlarını bu sırayla okuyun. Bu, birbirinden farklı $n^2 + 1$ sayıdan oluşan bir dizidir ve @thm:erdos-szekeres teoremi $r = s = n$ ile $n + 1$ uzunluğunda artan ya da azalan bir alt dizi verir.
:::

Dizilerden noktalara geçerken yaptığımız adım, bir koordinata göre sıralayıp öbürünü okumaktı. Daha çok koordinat varsa teoremi, verdiği zincire yeniden uygulayın. @exr:php-chain-space bunu uzaydaki noktalar için yapar.

## Kaseler ve başlıklar

Hiçbir üç noktası bir doğru üzerinde olmayan ve hiçbir iki noktasının $x$-koordinatı aynı olmayan bir nokta kümesi genel konumdadır. Böyle noktalar $x$'e göre sıralandığında, komşu noktalar arasındaki her eğimin pozitif olduğu zincir yükselen bir zincirdir. Şimdi daha ince bir örüntü verelim. $x$'e göre sıralanmış $k$ noktalık bir $p_1, \dots, p_k$ listesinde $p_1 p_2, p_2 p_3, \dots, p_{k-1} p_k$ doğru parçalarının eğimleri artıyorsa bu listeye $k$-kase denir. Liste, $x^2$'nin grafiği gibi yukarı doğru bükülür. Eğimlerin azaldığı, yani aşağı doğru bükülen bir listeye $k$-başlık denir. İki nokta hem bir 2-kase hem de bir 2-başlık oluşturur.

::: theorem thm:php-cups-caps (Kaseler ve başlıklar)
$k, l \ge 2$ olsun ve $f(k, l) = \binom{k + l - 4}{k - 2} + 1$ olsun. O zaman genel konumdaki her $f(k, l)$ noktalık küme bir $k$-kase ya da bir $l$-başlık içerir [@erdos1935].
:::

$k = 2$ ya da $l = 2$ için $f(k, l)$ sayısı 2'dir ve iki nokta bir 2-kase ile bir 2-başlık oluşturur. Daha büyük $k$ ve $l$ için Pascal kuralı $f(k - 1, l) + f(k, l - 1) - 1 = f(k, l)$ verir, çünkü
$$ \binom{k + l - 5}{k - 3} + \binom{k + l - 5}{k - 2} = \binom{k + l - 4}{k - 2} . $$

::: proof
$k + l$ üzerinden tümevarım kullanırız ve $k = 2$ ya da $l = 2$ olan durumlar doğrudur. $k, l \ge 3$ olsun ve $S$, genel konumda, $k$-kase ve $l$-başlık içermeyen $f(k, l)$ noktalık bir küme olsun. $T$, $S$'nin, bir $(k - 1)$-kasenin son noktası olan noktalarının kümesi olsun.

$S \setminus T$ kümesi $(k - 1)$-kase içermez, çünkü böyle bir kasenin son noktası $T$'de olurdu. Bir $l$-başlık da içermez. Bu yüzden tümevarım varsayımı gereğince $\lvert S \setminus T \rvert < f(k - 1, l)$, yani $\lvert S \setminus T \rvert \le f(k - 1, l) - 1$ olur. O zaman
$$ \lvert T \rvert \ge f(k, l) - f(k - 1, l) + 1 = f(k, l - 1) . $$
Tümevarım varsayımı gereğince $T$ bir $k$-kase ya da bir $(l - 1)$-başlık içerir. Bir $k$-kase olamaz, bu yüzden $T$, $x$'e göre sıralanmış bir $(l - 1)$-başlık $q_1, q_2, \dots, q_{l-1}$ içerir.

$q_1$ noktası $T$'dedir, yani bir $(k - 1)$-kasenin, $p_1, \dots, p_{k-2}, q_1$ kasesinin son noktasıdır. $p_{k-2} q_1$ doğru parçasının eğimi $a$ ile $q_1 q_2$ doğru parçasının eğimi $b$'yi karşılaştırın. Hiçbir üç nokta bir doğru üzerinde olmadığı için bunlar farklıdır. $a < b$ ise $p_1, \dots, p_{k-2}, q_1, q_2$ bir $k$-kasedir. $a > b$ ise $p_{k-2}, q_1, q_2, \dots, q_{l-1}$ bir $l$-başlıktır. İkisi de olamaz ve bu çelişki teoremi ispatlar.
:::

Güvercin yuvası ilkesi, $S$'yi $T$ ve $S \setminus T$ olarak ayıran adımdır: parçalardan biri büyük olmak zorundadır. İspat, $q_1$'de biten bir kaseyi $q_1$'de başlayan bir başlıkla birleştirir ve ikisinden biri bir nokta kadar büyümek zorundadır.

Bu sayı kesindir: her $k$ ve $l$ için genel konumda, $k$-kase ve $l$-başlık içermeyen $f(k, l) - 1$ noktalık kümeler vardır. $k = l = 4$ için sayı $\binom42 + 1 = 7$'dir ve @fig:php-patterns, 4-kase ve 4-başlık içermeyen altı nokta gösterir.

## Dışbükey çokgenler

Bir kase, sırayla birleştirilip son noktasından ilk noktasına giden doğru parçasıyla kapatılırsa dışbükey bir çokgen olur, çünkü bütün dönüşleri aynı yöndedir. Başlık için de böyledir. $k = l = n$ ile @thm:php-cups-caps şu sonucu verir. Hiçbir üçü bir doğru üzerinde olmayan noktalar için, hiçbir iki noktanın $x$-koordinatı aynı olmasın diye düzlemi biraz döndürün.

::: corollary cor:php-convex-polygon (Dışbükey çokgenler)
Düzlemde hiçbir üçü bir doğru üzerinde olmayan her $\binom{2n - 4}{n - 2} + 1$ nokta arasında, dışbükey bir çokgenin köşeleri olan $n$ nokta vardır.
:::

$n = 4$ için sonuç 7 nokta ister ama 5 nokta yeter. Bu, konuyu başlatan Esther Klein'ın sorusuydu.

::: proposition prop:php-klein (Beş nokta)
Düzlemde hiçbir üçü bir doğru üzerinde olmayan her beş nokta arasında, dördü dışbükey bir dörtgenin köşeleridir.
:::

::: proof
Beş noktayı içeren en küçük dışbükey çokgenin köşeleri, bu noktalardan bazılarıdır. Dört ya da beş köşesi varsa bu köşelerden dördü dışbükey bir dörtgen oluşturur. Aksi hâlde çokgen bir $ABC$ üçgenidir ve öbür iki nokta $P$ ile $Q$ onun içinde yer alır. $PQ$ doğrusu hiçbir köşeden geçmez, bu yüzden iki köşeyi bir yanında, diyelim $A$ ve $B$'yi, üçüncüsünü öbür yanında bırakır. $A$, $B$, $P$, $Q$ noktalarından hiçbirinin, öbür üçünün üçgeninde olmadığını gösteririz. $ABQ$ üçgeni $PQ$ doğrusuyla yalnızca $Q$'da kesişir, bu yüzden $P$'yi içermez ve aynı biçimde $ABP$, $Q$'yu içermez. $BPQ$ üçgeni $ABC$ içinde yer alır ve $ABC$'nin bir köşesi, $ABC$'nin iki başka noktası arasında olamaz. Bu yüzden $BPQ$, $A$'yı ancak $A$ noktası $B$, $P$ ve $Q$ noktalarından biriyse içerir; oysa $A$ bunlardan biri değildir. Aynı biçimde $APQ$, $B$'yi içermez. Demek ki bu dört nokta dışbükey bir dörtgenin köşeleridir.
:::

::: figure fig:php-patterns {fig=d11-php-patterns}
Solda: beş nokta, üçü çevreleyen üçgen üzerinde, ikisi içeride. İki iç noktadan geçen doğru, iki köşeyi bir yanında bırakır ve bu dört nokta, taralı dışbükey dörtgeni oluşturur. Sağda: 4-kase ve 4-başlık içermeyen altı nokta. Düz yol bir 3-kase, kesikli yol bir 3-başlıktır.
:::

Klein'ın sorusu, dışbükey bir $n$-genin varlığını zorlayan en az nokta sayısını istiyordu. Cevap $n = 4$ için 5'tir (@prop:php-klein), $n = 5$ için 9'dur. Sonuç, gerçek değerin çok üstünde olan $\binom{2n-4}{n-2} + 1$ üst sınırını verir ve büyük $n$ için kesin cevap bilinmemektedir.

::: check chk:php-patterns
1. $3, 1, 4, 5, 9, 2, 6, 8, 7$ dizisinin en uzun artan ve en uzun azalan alt dizisini bulun ve uzunluklarını @thm:erdos-szekeres ile karşılaştırın.
2. $(0, 0)$, $(1, 1)$, $(2, 4)$, $(3, 9)$ noktalarının bir 4-kase oluşturduğunu gösterin. Hangi nokta listeleri her $n$ için bir $n$-başlık oluşturur?
3. @thm:php-cups-caps teoreminin ispatında $T$ neden boş değildir?
:::
