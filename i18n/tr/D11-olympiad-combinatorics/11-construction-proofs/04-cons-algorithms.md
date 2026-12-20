---
title: Varlığı ispatlayan algoritmalar
source: content/D11-olympiad-combinatorics/11-construction-proofs/04-cons-algorithms.md
source_hash: "da55077e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir nesnenin var olduğunu göstermek için, onu kuran bir yöntem tarif edebilir ve yöntemin işe yaradığını ispatlayabiliriz. İspat, her algoritmanın iki parçasını taşır. Her adıma izin verilmiş olmalıdır ve yöntem istediğimiz nesnede bitmelidir. Büyük sayılar bir engel değildir: yöntemin yalnızca var olması gerekir, onu kimsenin çalıştırması gerekmez.

## Madenî paralı altı kutu

::: proposition prop:cons-boxes (IMO 2010, Problem 5)
$B_1, B_2, B_3, B_4, B_5, B_6$ altı kutusunun her birinde başlangıçta bir madenî para var. İki tür işleme izin verilir:

- Tür 1: $1 \le j \le 5$ olmak üzere boş olmayan bir $B_j$ kutusu seçin. $B_j$ kutusundan bir madenî para çıkarın ve $B_{j+1}$ kutusuna iki madenî para ekleyin.
- Tür 2: $1 \le k \le 4$ olmak üzere boş olmayan bir $B_k$ kutusu seçin. $B_k$ kutusundan bir madenî para çıkarın ve (boş olabilen) $B_{k+1}$ ile $B_{k+2}$ kutularının içeriklerini değiştirin.

Bu işlemlerden oluşan, sonunda $B_1, B_2, B_3, B_4, B_5$ kutularının boş olduğu ve $B_6$ kutusunda tam olarak $2010^{2010^{2010}}$ madenî para bulunduğu sonlu bir dizi olup olmadığını belirleyin. ($a^{b^c} = a^{(b^c)}$ olduğuna dikkat edin.)

Bu, Astana'da yapılan olimpiyatın 5. problemidir [@imo2010]. Cevap evettir.
:::

$A = 2010^{2010^{2010}}$ yazalım ve bir durumu kutulardaki madenî para sayılarının listesi olarak yazalım. Tür 1 bir hamle, bir madenî parayı ikiye katlar ve bir kutu sağa taşır. Tür 2 bir hamle, iki kutuyu değiştirmek için bir madenî para harcar. Yalnızca tür 1 hamlelerle altı madenî para, son kutuda en çok $2^5 + 2^4 + \dots + 1 = 63$ madenî para verir. Sayıları büyüten şey değiştirmelerdir. Yöntemi, her biri birkaç ardışık kutuyla ilgili olan iki lemmadan kurarız ve öteki kutular değişmez. @fig:cons-boxes solda bütün yolu, sağda birinci lemmayı gösteriyor.

::: lemma lem:cons-double (İkiye katlama)
$a \ge 1$ ve $k \le 4$ olsun. $B_k, B_{k+1}, B_{k+2}$ kutularının $(a, 0, 0)$ durumu $(0, 2^a, 0)$ durumuna dönüşebilir.
:::

::: proof
$B_k$ üzerinde tür 1 bir hamle $(a - 1, 2, 0)$ verir. Şimdi durumun $(a - j, 2^j, 0)$ olduğunu ve $a - j \ge 1$ olduğunu varsayalım. $B_{k+1}$ üzerinde $2^j$ tane tür 1 hamle yaparak $(a - j, 0, 2^{j+1})$ elde ederiz. Sonra $B_k$ üzerinde tür 2 bir hamle son iki kutuyu değiştirir ve $(a - j - 1, 2^{j+1}, 0)$ verir. Böyle $a - 1$ turdan sonra durum $(0, 2^a, 0)$ olur.
:::

::: lean lem:cons-double
:::

$P_1 = 2$ ve $P_{j+1} = 2^{P_j}$ olsun. Böylece $P_2 = 4$, $P_3 = 16$ ve $P_4 = 65536$ olur. $P_j$ sayıları 2'lerden oluşan kulelerdir.

::: lemma lem:cons-tower (Kuleler)
$a \ge 1$ ve $k \le 3$ olsun. $B_k, \dots, B_{k+3}$ kutularının $(a, 0, 0, 0)$ durumu $(0, P_a, 0, 0)$ durumuna dönüşebilir.
:::

::: proof
$B_k$ üzerinde tür 1 bir hamle $(a - 1, P_1, 0, 0)$ verir. Durumun $(a - j, P_j, 0, 0)$ olduğunu ve $a - j \ge 1$ olduğunu varsayalım. @lem:cons-double lemması $B_{k+1}, B_{k+2}, B_{k+3}$ kutularına uygulanınca $(a - j, 0, 2^{P_j}, 0)$ verir, bu da $(a - j, 0, P_{j+1}, 0)$ durumudur. $B_k$ üzerinde tür 2 bir hamle $(a - j - 1, P_{j+1}, 0, 0)$ verir. Böyle $a - 1$ turdan sonra durum $(0, P_a, 0, 0)$ olur.
:::

::: figure fig:cons-boxes {fig=d11-cons-boxes}
Sol: her kutuda bir madenî paradan $B_6$ kutusunda $A$ madenî paraya giden yol. Her adımda değişen kutular boyalıdır. Beş tekil hamle $(0, 3, 0, 0, 0, 0)$ verir. @lem:cons-tower lemmasının iki kez kullanılması $B_3$ kutusunda 16, sonra $B_4$ kutusunda $P_{16}$ madenî para verir. $B_4$ üzerindeki tür 2 hamleler, $A/4$ kalana kadar madenî para çıkarır ve tür 1 hamleler onları iki kez ikiye katlar. Sağ: $a = 3$ için @lem:cons-double lemması, $(3, 0, 0)$ durumundan $(0, 8, 0)$ durumuna.
:::

::: proof (@prop:cons-boxes önermesinin ispatı)
$B_5$ üzerinde bir tür 1 hamleyle başlayın, sonra $B_4$, $B_3$, $B_2$ ve $B_1$ üzerinde tür 2 hamleler yapın:

$$
(1, 1, 1, 1, 1, 1) \to (1, 1, 1, 1, 0, 3) \to (1, 1, 1, 0, 3, 0) \to (1, 1, 0, 3, 0, 0) \to (1, 0, 3, 0, 0, 0) \to (0, 3, 0, 0, 0, 0).
$$

@lem:cons-tower lemması $B_2, \dots, B_5$ kutularına uygulanınca $(0, 0, P_3, 0, 0, 0) = (0, 0, 16, 0, 0, 0)$ verir. @lem:cons-tower lemması $B_3, \dots, B_6$ kutularına uygulanınca $(0, 0, 0, P_{16}, 0, 0)$ verir.

Şimdi $A$ ile $P_{16}$'yı karşılaştıralım. $2010 < 2^{11}$ olduğundan $A < 2^{11 \cdot 2010^{2010}}$ buluruz. Ayrıca $11 \cdot 2010^{2010} < 2^4 \cdot 2^{11 \cdot 2010} = 2^{22114}$ olur. Yani $A < 2^{2^{22114}}$ olur. $P_j$ sayıları artar, bu yüzden $P_{14} \ge P_4 = 65536 > 22114$ olur ve sonra $P_{15} = 2^{P_{14}} > 2^{22114}$ ve $P_{16} = 2^{P_{15}} > 2^{2^{22114}} > A$ elde edilir.

2010 çift olduğundan ve üs en az 2 olduğundan $A$ sayısı 4'e bölünür. $B_4$ üzerinde tür 2 bir hamle, $B_4$ kutusundan bir madenî para çıkarır ve boş olan $B_5$ ile $B_6$ kutularını değiştirir. $(0, 0, 0, A/4, 0, 0)$ durumuna ulaşmak için böyle $P_{16} - A/4$ hamle kullanın. Sonra $B_4$ üzerinde $A/4$ tane tür 1 hamle $(0, 0, 0, 0, A/2, 0)$ verir ve $B_5$ üzerinde $A/2$ tane tür 1 hamle $(0, 0, 0, 0, 0, A)$ verir.
:::

İspat, iki parçalı bir algoritmadır. Lemmalar ihtiyacımızdan fazla madenî para üretir ve son parça bunu tam sayıya indirir. İlk kutunun madenî paraları, bir döngünün sayacı gibi, lemmadaki turları yürütür. @exr:cons-boxes-finite ile her hamle dizisinin durması gerektiği görülür. Bu yüzden büyük sayılar, sonsuza kadar çalışan bir süreçten değil, hamlelerin sırasından gelir.

## Sihirbazın kartları

Sıradaki problem bir sayma ister. İyi nesneleri saymak için hepsini bulmamız gerekir ve arama bir yöntemdir: bir seçim bir sonrakini zorunlu kılar, ta ki bütün nesne belirlenene kadar.

::: proposition prop:cons-magician (IMO 2000, Problem 4)
1'den 100'e kadar numaralanmış kartlar üç kutuya yerleştiriliyor ve her kutuya en az bir kart düşüyor. Sonra iki kutu seçiliyor, her birinden bir kart alınıyor ve toplamları duyuruluyor. Bu toplamın her zaman seçilmeyen kutuyu söylemesi için kartlar kaç yolla yerleştirilebilir?

Bu, Taejon'da yapılan olimpiyatın 4. problemidir [@imo2000], kendi sözlerimizle. Cevap 12'dir.
:::

$x$, $X$ kümesinden ve $y$, $Y$ kümesinden olmak üzere $x + y$ toplamlarının kümesini $X + Y$ diye yazalım. $X$, $Y$, $Z$ kutularına bir yerleştirme, ancak ve ancak $X + Y$, $Y + Z$ ve $X + Z$ kümelerinin ikişer ikişer ortak elemanı yoksa iyidir. O zaman her toplam kendi kutu ikilisini, dolayısıyla üçüncü kutuyu da söyler. Farklı kutularda duran ardışık $t$ ve $t + 1$ kartlarına bir değişim diyelim. @fig:cons-magician, ispatın bulduğu iki tür iyi yerleştirmeyi gösteriyor.

::: figure fig:cons-magician {fig=d11-cons-magician}
Sol: 1'den 15'e kadar kartlar, 3 ile bölümünden kalana göre yerleştirilmiş; üç kutu için üç tür nokta kullanılmıştır. Sağ: $\{1\}$, $B = \{2, \dots, 99\}$, $\{100\}$ yerleştirmesi. Üç kutu ikilisinin toplamları, sayı doğrusunun birbirine değmeyen üç parçasını doldurur: 3'ten 100'e, sonra 101, sonra 102'den 199'a.
:::

::: lemma lem:cons-change (Bir değişim komşularını belirler)
Bir yerleştirme iyi olsun, $n$ sayısı $X$ kutusunda ve $n + 1$ sayısı $Y$ kutusunda olsun ve $Z$ üçüncü kutu olsun. O zaman $2 \le z \le 99$ olan her $z \in Z$ için $z - 1$ kartı $Y$ kutusundadır ve $z + 1$ kartı $X$ kutusundadır.
:::

::: proof
$n + z$ toplamı $X + Z$ kümesindedir ve $n + z = (n + 1) + (z - 1)$ olur. $z - 1$ kartı $X$ kutusunda olsaydı bu toplam $Y + X$ kümesinde de olurdu. $z - 1$ kartı $Z$ kutusunda olsaydı $Y + Z$ kümesinde de olurdu. İkisi de olanaksızdır, bu yüzden $z - 1$ kartı $Y$ kutusundadır. Aynı biçimde $(n + 1) + z$ toplamı $Y + Z$ kümesindedir ve $n + (z + 1)$ toplamına eşittir. $z + 1$ kartı $Y$ kutusunda olsaydı bu toplam $X + Y$ kümesinde olurdu, $Z$ kutusunda olsaydı $X + Z$ kümesinde olurdu. Bu yüzden $z + 1$ kartı $X$ kutusundadır.
:::

::: proof (@prop:cons-magician önermesinin ispatı)
*İki iyi yerleştirme ailesi.* Her kartı, 3 ile bölümünden kalanın kutusuna koyun. Kalanları 1 ve 2 olan kutulardan gelen iki kartın toplamı 3'ün katıdır. 0 ile 1 ve 0 ile 2 kalan ikilileri, kalanı 1 ve 2 olan toplamlar verir. Bu yüzden toplamın kalanı ikiliyi söyler. Üç kalan üç kutuya $3! = 6$ yolla dağıtılabilir. Sonra 1 kartını bir kutuya, 2'den 99'a kadar kartları ikinci kutuya, 100 kartını üçüncü kutuya koyun. @fig:cons-magician içindeki gibi toplamlar 3'ten 100'e, sonra 101, sonra 102'den 199'a olur. Bu yüzden yerleştirme iyidir. Bu, ilk 6'dan farklı 6 yerleştirme daha verir.

*Başka yerleştirme yoktur.* İyi bir yerleştirme alın. Kutular boş olmadığından bir değişim vardır. İki durum var.

Durum 1: bir $n, n + 1$ değişiminin üçüncü kutusunda, $2 \le z \le 99$ olan bir $z$ kartı var. Kutuları, $n$ kartı $X$ kutusunda, $n + 1$ kartı $Y$ kutusunda ve $z$ kartı $Z$ kutusunda olacak biçimde adlandırın. @lem:cons-change lemmasına göre $z - 1$ kartı $Y$ kutusunda, $z + 1$ kartı $X$ kutusundadır. Böylece $z - 1, z$ kartları $Y$'den $Z$'ye bir değişimdir ve $X$'in $z + 1$ kartı 2 ile 99 arasındadır. Ayrıca $z, z + 1$ kartları $Z$'den $X$'e bir değişimdir ve $Y$'nin $z - 1$ kartı bu aralıktadır. Lemmayı üç değişimin hepsine uygularız: $X$'ten $Y$'ye, $Y$'den $Z$'ye ve $Z$'den $X$'e. Bu, $2 \le t \le 99$ olan her $t$ kartı için bir kural verir: $t + 1$ kartının kutusu, $X \to Y \to Z \to X$ döngüsünde $t$ kartının kutusundan sonra gelir ve $t - 1$ kartının kutusu ondan önce gelir. Kuralın ilk kısmı $t = 2, \dots, 99$ için, $3, \dots, 100$ kartlarının kutularını 2 kartının kutusundan belirler. $t = 2$ için ikinci kısım 1 kartının kutusunu belirler. Böylece $1, 2, \dots, 100$ kartlarının kutuları döngüyü izler ve yerleştirme, kalanlara göre olan altı yerleştirmeden biridir.

Durum 2: her değişim için üçüncü kutuda 2'den 99'a kadar hiçbir kart yoktur. 2'den 99'a kadar iki kartın farklı kutularda olduğunu varsayalım. O zaman $2 \le t < t + 1 \le 99$ olan bir $t, t + 1$ değişimi vardır, diyelim $X$'ten $Y$'ye, ve üçüncü kutu $Z$, $\{1, 100\}$ kümesinin bir alt kümesidir. 1 kartı $Z$ kutusundaysa 1 ve 2 kartları bir değişim oluşturur ve onun üçüncü kutusunda $t$ ya da $t + 1$ vardır, yani 2 ile 99 arasında bir kart. 100 kartı $Z$ kutusundaysa 99 ve 100 kartları aynı sorunla bir değişim oluşturur. İkisi de Durum 2 ile çelişir. Bu yüzden 2'den 99'a kadar kartlar tek bir kutudadır. Öteki iki kutu boş değildir ve yalnızca 1 ile 100 kartlarını kullanır, yani biri 1'i, öbürü 100'ü tutar. Bu, ikinci ailenin altı yerleştirmesinden biridir.
:::

Resmi çizen betik, 1'den $n$'ye kadar kartların iyi yerleştirmelerini hepsini deneyerek de sayar ve 4'ten 10'a kadar her $n$ için 12 bulur. $n = 3$ için iki aile çakışır ve 6 yerleştirme vardır.

::: check chk:cons-algorithms
1. Yalnızca tür 1 hamlelerle $B_6$ kutusu neden hiçbir zaman 63'ten çok madenî para tutamaz?
2. @lem:cons-double lemmasını $a = 2$ için izleyin ve durumları sıralayın.
3. Kalanlara göre yerleştirmede 100 toplamı hangi kutu ikilisini söyler?
4. @prop:cons-magician önermesinin ispatındaki Durum 1'de $z - 1$, $z$ ve $z + 1$ kartlarının kutuları neden hep farklıdır?
:::
