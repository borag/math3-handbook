---
title: Yürüyüşler ve parite
source: content/D11-olympiad-combinatorics/09-olympiad-graphs/04-ogr-parity.md
source_hash: "c3f210da"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

El sıkışma lemması pariteyle ilgili bir önermedir ve parite birçok çizge probleminde karşımıza çıkar. D1'deki Euler teoremi bunun ilk örneğidir: bağlantılı bir çizgenin, her ayrıtı tam olarak bir kez kullanan bir kapalı yürüyüşü ancak ve ancak her derecesi çiftse vardır (@thm:euler-trail). İspat, takılana kadar kullanılmamış ayrıtlar boyunca yürür ve çift dereceler nerede takılabileceğimizi söyler. Bu kısım aynı yürüyüşü ayrıtları etiketlemek için kullanır, sonra bir çizgeyi dereceleri çift olan iki parçaya ayırır.

## Bir yürüyüş boyunca etiketler

::: proposition prop:ogr-imo1991 (IMO 1991, Problem 4)
$G$, $k$ ayrıtlı bağlantılı bir çizge olsun. O zaman ayrıtlar $1, 2, \dots, k$ ile öyle etiketlenebilir ki iki ya da daha fazla ayrıt üzerinde bulunan her köşede, o köşedeki etiketlerin [[greatest-common-divisor|en büyük ortak böleni]] 1 olur.
:::

Ardışık iki tam sayı $j$ ve $j + 1$ için en büyük ortak bölen 1'dir, çünkü bir ortak bölen onların farkı olan 1'i böler. Bu yüzden derecesi en az 2 olan her köşeye ardışık iki etiket vermek ya da köşeye 1 etiketini vermek yeter. Bir yürüyüş bunu sağlar: bir yürüyüşün ortasındaki köşe, kendisine giren ayrıtın ve kendisinden çıkan ayrıtın etiketlerini alır.

::: proof
Bir $v_0$ köşesi seçin ve ondan başlayarak henüz etiketlenmemiş ayrıtlar boyunca yürüyün. Ayrıtları yürüyüş sırasına göre $1, 2, 3, \dots$ ile etiketleyin ve şu anki köşenin etiketlenmemiş ayrıtı kalmayınca durun. Etiketlenmemiş ayrıtlar kalmışsa, $G$ bağlantılı olduğu için, etiketli bir ayrıt üzerinde bulunan bir köşenin etiketlenmemiş bir ayrıtı vardır. Yeni bir yürüyüşü orada başlatın ve etiketlere son yürüyüşün durduğu yerden devam edin. Her ayrıtın bir etiketi olana kadar tekrarlayın.

İlk yürüyüşten sonraki her yürüyüş, zaten etiketli bir ayrıt üzerinde bulunan bir köşeden başlar. Bu yüzden $u \ne v_0$ köşesi ilk kez etiket aldığında, $j$ etiketli bir ayrıt bir yürüyüşün ortasında $u$'ya girer. O anda $u$ köşesindeki ayrıtlardan yalnızca biri etiketlidir. $\deg(u) \ge 2$ ise yürüyüş $u$'da takılmaz ve $u$'dan $j + 1$ etiketli bir ayrıtla çıkar. Böylece $u$ köşesinde $j$ ve $j + 1$ etiketleri vardır ve bunların en büyük ortak böleni 1'dir. $v_0$ köşesinde 1 etiketi vardır.
:::

@fig:ogr-labels içindeki resim, ispatı on ayrıtlı bir çizgede çalıştırır.

::: figure fig:ogr-labels {fig=d11-ogr-labels}
7 köşesi ve 10 ayrıtı olan, ispattaki yürüyüşlerle etiketlenmiş bir çizge. İlk yürüyüş $v_0$'dan başlar, 1'den 5'e kadar olan etiketleri (renkli) kullanır ve bütün ayrıtları etiketli olan bir köşede durur. İkinci yürüyüş yine $v_0$'dan başlar ve 6'dan 9'a kadar olan etiketleri kullanır, üçüncü yürüyüş 10 etiketini kullanır. $v_0$ dışındaki her köşede ardışık iki etiket vardır.
:::

## Dereceleri çift olan iki parça

Sıradaki teorem olimpiyattan daha eskidir ve ispatı dikkatli bir tümevarımdır. Köşelerden oluşan bir $A$ kümesi için, $A$ ile üretilen alt çizgenin köşeleri $A$'nın köşeleri, ayrıtları ise $G$'nin iki ucu da $A$'da olan ayrıtlarıdır (bir [[induced-subgraph|üretilmiş alt çizge]]). $v$'nin komşularından oluşan kümeye $N(v)$ deyin.

::: theorem thm:ogr-gallai-even (Gallai)
Her çizgenin köşeleri $A$ ve $B$ gibi iki kümeye öyle ayrılabilir ki $A$ ile üretilen alt çizgede ve $B$ ile üretilen alt çizgede her derece çift olur.
:::

İki kümeden biri boş olabilir. $G$'nin her derecesi çiftse $A = V$ ve $B = \varnothing$ işe yarar. Tümevarım, derecesi tek sayı olan bir köşeyi çıkarır ve parite tutsun diye çizgeyi onun yakınında değiştirir.

::: proof
Köşe sayısı $n$ üzerinden tümevarım kullanırız. $n = 0$ için ispatlanacak bir şey yoktur. $n \ge 1$ olsun. Her derece çiftse $A = V$ ve $B = \varnothing$ alın. Değilse $v$, derecesi tek sayı olan bir köşe olsun.

Diğer $n - 1$ köşe üzerinde bir $G'$ çizgesi kurun. $N(v)$ içindeki iki köşe $G'$'de ancak ve ancak $G$'de komşu değillerse komşudur. Diğer her köşe ikilisi $G'$'de ancak ve ancak $G$'de komşuysa komşudur. Tümevarım hipotezine göre $G'$'nin köşeleri, ürettikleri $G'$ alt çizgelerinde bütün dereceler çift olacak biçimde $A'$ ve $B'$ olarak ayrılır.

$a = \lvert N(v) \cap A' \rvert$ ve $b = \lvert N(v) \cap B' \rvert$ olsun. O zaman $a + b = \deg(v)$ tek sayıdır, bu yüzden $a$ ile $b$'den tam olarak biri çifttir. $a$ çift olsun; diğer durum adlar değiştirilerek aynı biçimde çözülür. $A = A' \cup \{v\}$ ve $B = B'$ alın. $G$'deki her köşeyi kontrol edelim.

$v$ köşesinin $A$ içinde $a$ komşusu vardır ve bu çift bir sayıdır. $u \notin N(v)$ olan bir köşenin, kendi kümesinin diğer köşelerine giden ayrıtları $G$'de de $G'$'dekiyle aynıdır ve $u$ köşesi $v$ ile komşu değildir. Yani derecesi hâlâ çifttir.

Şimdi $u \in N(v) \cap A'$ olsun. $A'$ içinde $u$ köşesinin $N(v)$'den $a - 1$ başka köşesi vardır. $u$ köşesinin $G$'de bunlardan $x$ tanesiyle komşu olduğunu söyleyelim, yani $G'$'de $a - 1 - x$ tanesiyle komşudur. $u$ köşesinin $A'$ içindeki diğer bütün ayrıtları iki çizgede de aynıdır. $G$'de $u$ köşesinin ayrıca $v \in A$ köşesine giden ayrıtı vardır. Böylece $u$ köşesinin $G$'de $A$ içindeki derecesi, $G'$'de $A'$ içindeki derecesine eşit olup
$$ x - (a - 1 - x) + 1 = 2x - a + 2 , $$
kadar değişir ve $a$ çift olduğu için bu sayı çifttir. Son olarak $u \in N(v) \cap B'$ olsun. Aynı sayım, $a - 1$ yerine $b - 1$ alınarak ve $B$ içinde $v$'ye giden ayrıt olmadan yapılırsa $x - (b - 1 - x) = 2x - b + 1$ değişimini verir. $b$ tek sayı olduğu için bu sayı çifttir. Böylece $A$ içindeki ve $B$ içindeki bütün dereceler çifttir.
:::

@fig:ogr-even-split böyle bir ayrımı gösteriyor. İspat, derecesi tek sayı olan köşeleri tek tek çıkararak onu hesaplamanın bir yolunu verir.

::: figure fig:ogr-even-split {fig=d11-ogr-even-split}
Dereceleri $4, 3, 3, 5, 3, 2, 3, 5$ olan 8 köşeli bir çizge, @thm:ogr-gallai-even ispatındaki tümevarımla ayrılmış. Soldaki dört köşe bir döngü üretir, sağdaki dört köşe de öyle, bu yüzden bir küme içindeki her derece 2'dir. Kesikli gri ayrıtlar iki küme arasındadır ve sayılmaz.
:::

T. Gallai bu teoremi 1960'larda ispatladı ve teorem Lovász'ın kitabında bir alıştırmadır [@lovasz1993]. Kısa bir hile, teoremi $A$ içindeki bütün derecelerin çift, $B$ içindeki bütün derecelerin tek olduğu bir ayrıma çevirir (@exr:ogr-gallai-odd).

::: check chk:ogr-parity
1. 3 ayrıtlı yolun ayrıtlarını @prop:ogr-imo1991 yöntemiyle etiketleyin, ilk yürüyüş bir uçtan başlasın. Sonra ilk yürüyüş derecesi 2 olan bir köşeden başlayacak biçimde yeniden etiketleyin. Koşulu iki seferde de kontrol edin.
2. $K_3$ üçgeninin köşelerini @thm:ogr-gallai-even gibi ayırın. 3 köşeli yol için de aynısını yapın.
3. @thm:ogr-gallai-even ispatında $v$ köşesinin derecesi 3'tür ve $a = 1$, $b = 2$'dir. $v$ hangi kümeye girer?
4. İspatın adımında $v$ neden derecesi çift olan bir köşe olarak seçilemez?
:::
