---
title: Olimpiyatta Ramsey problemleri
source: content/D11-olympiad-combinatorics/09-olympiad-graphs/06-ogr-ramsey.md
source_hash: "7c82a611"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

D1, parti problemini ispatladı: $K_6$'nın ayrıtlarının iki renkle her boyanışında bir [[monochromatic|tek renkli]] üçgen vardır (@thm:r33). D1 ayrıca, $K_{17}$'nin ayrıtlarının üç renkle her boyanışında da böyle bir üçgen olduğunu ispatladı (@prop:ram-r333). Bunlar [[ramsey-number|Ramsey sayıları]] hakkında önermelerdir: $R(3, 3) = 6$ ve $R(3, 3, 3) \le 17$. Olimpiyat problemleri bunları mektuplar, arkadaşlıklar ya da renkli doğru parçaları olarak giydirir ve biraz daha fazlasını sorar. Bu kısım bu türden üç problem çözer.

## On yedi bilim insanı

::: proposition prop:ogr-scientists (IMO 1964, Problem 4)
On yedi kişi birbirine mektup yazıyor, her biri bütün öbürlerine. Mektuplarda yalnızca üç konu işleniyor ve herhangi iki kişi birbirine yalnızca tek bir konuda yazıyor. O zaman birbirine aynı konuda yazan üç kişi vardır.
:::

::: proof
Kişileri $K_{17}$'nin köşeleri olarak alın ve her ayrıtı iki kişinin konusuna göre boyayın. Bir $v$ kişisi seçin. $v$'deki 16 ayrıt üç renklidir ve $16 = 3 \cdot 5 + 1$ olduğu için [[pigeonhole-principle|güvercin yuvası ilkesi]] gereğince bunların en az 6'sı aynı renktedir, diyelim birinci konu. $A$, $v$'nin birinci konuda yazdığı altı kişilik bir küme olsun. $A$'dan iki kişi birbirine de birinci konuda yazıyorsa, bunlar $v$ ile birlikte bu konuda bir üçgen oluşturur. Aksi hâlde $A$'nın içindeki ayrıtlar yalnızca öbür iki konuyu kullanır ve @thm:r33 gereğince $A$'nın altı kişisi tek bir konuda bir üçgen oluşturur.
:::

@fig:ogr-scientists iki adımı gösteriyor. İspat, @prop:ram-r333 ispatının problemin diliyle anlatılmış hâlidir. On yedi, işe yarayan en küçük sayıdır: Greenwood ve Gleason [@greenwood1955], $K_{16}$'nın ayrıtlarını tek renkli üçgen olmayacak şekilde üç renkle boyadılar.

::: figure fig:ogr-scientists {fig=d11-ogr-scientists}
Solda: bir $v$ kişisi ve diğer 16 kişi. Ayrıt renkleri konulardır ve 6, 5 ve 5 ayrıt vardır; birinci konunun altı ayrıtı daire içine alınmış kişilerde biter. Sağda: daire içine alınmış altı kişi. Aralarındaki ayrıtlar öbür iki konuyu kullanır ve tek konulu bir üçgen ortaya çıkar (kalın).
:::

## Tek renkli kaç üçgen var

Parti problemi $K_6$'da tek renkli bir üçgen vaat eder, aslında her zaman iki tane vardır (@exr:ram-goodman). Aynı fikir bunları her $n$ için sayar.

$K_n$'nin ayrıtlarını iki renkle boyayın. Bir $v$ köşesinde, farklı renkli iki ayrıt bir karışık açı oluşturur. Tek renkli bir üçgenin karışık açısı yoktur. İki renkli bir üçgenin tam olarak iki karışık açısı vardır: ayrıtlarının renkleri $x, x, y$ ise $y$ renkli ayrıtın bir $x$ renkli ayrıtla buluştuğu iki açı karışıktır.

::: proposition prop:ogr-goodman (Goodman)
$K_n$'nin ayrıtlarının iki renkle her boyanışında en az
$$ \binom{n}{3} - \frac{n}{2} \left\lfloor \frac{(n - 1)^2}{4} \right\rfloor $$ {#eq:ogr-goodman}
tek renkli üçgen vardır.
:::

::: proof
$T$, iki renkli üçgenlerin sayısı olsun. Karışık açıları iki yoldan sayın. Üçgenlere göre tam olarak $2T$ tanedir. Köşelere göre, birinci renkten $r$ ayrıtı ve ikinci renkten $b = n - 1 - r$ ayrıtı olan bir köşenin $r b$ karışık açısı vardır. $r + b = n - 1$ olan tam sayılar için $r b$ çarpımı, $r$ ile $b$ en çok 1 farklı olduğunda en büyüktür, yani $r b \le \lfloor (n - 1)^2/4 \rfloor$. Böylece
$$ 2T \le n \left\lfloor \frac{(n - 1)^2}{4} \right\rfloor , $$
ve tek renkli üçgenlerin sayısı $\binom{n}{3} - T$ olduğundan en az @eq:ogr-goodman içindeki sınır kadardır.
:::

$n = 6$ için sınır $20 - 3 \cdot 6 = 2$'dir ve bu, @exr:ram-goodman alıştırmasının sonucudur. @fig:ogr-scientists içindeki sağdaki boyamanın tam olarak iki tek renkli üçgeni vardır, yani sınıra ulaşılır. $n = 3, 4, \dots, 9$ için sınırın bir tam sayıya yukarı yuvarlanmış değerleri $0, 0, 0, 2, 4, 8, 12$'dir. Bütün boyamalar üzerinde yapılan bir tarama bunların gerçek minimumlar olduğunu doğrular. Goodman [@goodman1959], yuvarlanmış sınırın her $n$ için kesin minimum olduğunu ispatladı. Sınır yaklaşık $\binom{n}{3}/4$'tür, yani boyama ne olursa olsun üçgenlerin yaklaşık dörtte biri tek renklidir. @exr:ogr-goodman-sharp, çift $n$ için bu sınıra ulaşan boyamalar kurar.

## Uzayda dokuz nokta

::: proposition prop:ogr-imo1992 (IMO 1992, Problem 3)
Uzayda hiçbir dördü aynı düzlemde olmayan dokuz nokta verilmiştir. Her nokta ikilisi bir doğru parçasıyla birleştirilir ve her doğru parçası kırmızıya ya da maviye boyanır ya da boyanmadan bırakılır. Tam olarak $n$ doğru parçasının her boyanışında bütün kenarları aynı renkte olan bir üçgenin bulunduğu en küçük $n$ değeri $n = 33$'tür.
:::

Düzlemlerle ilgili koşul yalnızca 36 doğru parçasının birbirinden farklı olmasını sağlar ve problem $K_9$ ile ilgilidir. Problemin iki yanı vardır: 33 boyalı doğru parçası her zaman böyle bir üçgen verir, 32 boyalı doğru parçası ise vermeyebilir.

::: proof
Tam olarak 33 doğru parçası boyalı olsun, yani tam olarak 3 tanesi boyasız olsun. Boyasız her doğru parçası için uçlarından birini çıkarın. En çok 3 nokta çıkarılır, dolayısıyla en az 6 nokta kalır ve aralarındaki her doğru parçası boyalıdır. @thm:r33 gereğince bunlar tek renkli bir üçgen içerir.

32 doğru parçası için, düzgün bir beşgenin kenarlarının kırmızı, köşegenlerinin mavi olduğu $K_5$ boyamasından başlayın. D1'in gösterdiği gibi bunda tek renkli üçgen yoktur: her renk sınıfı uzunluğu 5 olan bir döngüdür. Şimdi dokuz noktayı beş gruba ayırın: $\{1, 2\}$, $\{3, 4\}$, $\{5, 6\}$, $\{7, 8\}$ ve $\{9\}$. Grupları, beşgenin çevresinde bu sırayla gelecek biçimde beş köşesine yerleştirin. Bir grubun içindeki 4 doğru parçasını boyasız bırakın ve diğer her doğru parçasına, iki grup arasındaki beşgen ayrıtının rengini verin. Bu, $36 - 4 = 32$ doğru parçasını boyar. Üç kenarı da boyalı olan bir üçgenin köşeleri üç farklı gruptadır, dolayısıyla renkleri beşgenin bir üçgeninin renkleridir ve bunların hepsi aynı değildir.
:::

@fig:ogr-nine-points örneği gösteriyor.

::: figure fig:ogr-nine-points {fig=d11-ogr-nine-points}
Solda: kenarları bir renkte, köşegenleri öbür renkte olan düzgün bir beşgen. Tek renkli üçgeni yoktur. Sağda: beşgenin köşelerinde beş grup hâlinde dokuz nokta. Grupların içindeki noktalı gri doğru parçaları boyasızdır ve diğer her doğru parçası, iki grubu arasındaki beşgen ayrıtının rengini alır. 36 doğru parçasından 32'si boyalıdır ve hiçbir üçgen tek renkli değildir.
:::

Örneğin hilesi yaygındır: iyi bir boyamanın her köşesini bir gruba şişirin ve grupların içindeki ayrıtları serbest bırakın. Aynı hile, beşgenin kendisinden yola çıkarak @thm:r33 içindeki 6 sayısının daha aşağı çekilemeyeceğini gösterir.

::: check chk:ogr-ramsey
1. @prop:ogr-scientists içinde 16 kişi almak neden işe yaramaz? (Greenwood ve Gleason'ın sonucunu kullanın.)
2. @eq:ogr-goodman ifadesini $n = 7$ için hesaplayın ve yukarı yuvarlayın.
3. @prop:ogr-imo1992 içinde 34 boyalı doğru parçası neden yine tek renkli bir üçgen verir?
4. 32 doğru parçalı örnekte 1, 3 ve 5 noktaları üç grupta bulunur. 1, 3, 5 üçgeninin renkleri nelerdir?
:::
