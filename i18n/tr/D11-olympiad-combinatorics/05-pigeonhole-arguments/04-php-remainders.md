---
title: Kalanlar ve toplamlar
source: content/D11-olympiad-combinatorics/05-pigeonhole-arguments/04-php-remainders.md
source_hash: "510cdf42"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kalanlar, olimpiyat problemlerinde en sık karşılaşılan kutulardır. $n$ modülünde tam $n$ tane kalan vardır ve aynı kutudaki iki tam sayının farkı $n$'nin bir katıdır. D1, bunları $n$ tam sayılık herhangi bir listede toplamı $n$'ye bölünen ardışık terimlerden oluşan bir blok bulmak için kullandı (@prop:pig-block-sum). Oradaki nesneler, $n$ kutuya yerleşen $n + 1$ toplamdı: $0, a_1, a_1 + a_2, \dots, a_1 + \dots + a_n$. Kalanı aynı olan iki toplamın farkı, $n$'ye bölünen bir blok toplamıdır.

Demek ki herhangi $n$ tam sayı arasında, toplamı $n$'ye bölünen boş olmayan bir küme vardır. Kümedeki terim sayısı denetimimizde değildir. Bu kısım ise tam $n$ terim ister.

## Erdős, Ginzburg ve Ziv teoremi

::: theorem thm:php-egz (Erdős-Ginzburg-Ziv teoremi)
$n \ge 1$ olsun. Herhangi $2n - 1$ tam sayı arasında, toplamı $n$'ye bölünen $n$ tanesi vardır [@egz1961].
:::

$2n - 1$ sayısı daha küçük yapılamaz. $n - 1$ tane sıfır ve $n - 1$ tane bir alın. Bu $2n - 2$ sayıdan seçilen $n$ sayı, $1 \le k \le n - 1$ olmak üzere $k$ tane bir içerir ve toplamları olan $k$, $n$'ye bölünmez.

Teoremi $n = 2$, $3$ ve $4$ için ispatlıyoruz. $n = 2$ durumu bir güvercin yuvası adımıdır: üç tam sayı arasında ikisinin paritesi aynıdır ve toplamları çifttir.

$n = 3$ için beş tam sayı alın ve 3 modülündeki kalanlarına bakın. 0, 1 ve 2 kalanlarının üçü de varsa, her kalandan bir tam sayı alın. Toplamlarının kalanı $0 + 1 + 2 = 3$ sayısının kalanıdır, yani 0'dır. Değilse beş tam sayı arasında en çok iki kalan görülür, bu yüzden bir $r$ kalanı en az $\lceil 5/2 \rceil = 3$ kez görülür. Kalanı $r$ olan üç tam sayının toplamının kalanı $3r$ sayısının kalanıdır, yani 0'dır.

$n = 4$ durumu yeni bir fikir istemez. $n = 2$ durumunu üç kez, sonra bir kez daha kullanır.

::: proof
Yedi tam sayı alın. Bunların herhangi üçü arasında, $n = 2$ durumuna göre, ikisinin toplamı çifttir. İlk üçten böyle bir ikili alın ve kenara koyun. Beş tam sayı kalır, bu yüzden onların üçünden toplamı çift olan ikinci bir ikili alabiliriz, sonra kalan son üçten de üçüncü bir ikili alırız. Bu, toplamları çift olan ve $2b_1$, $2b_2$, $2b_3$ ile gösterilen üç ayrık ikili verir. $n = 2$ durumu bir kez daha kullanılırsa $b_1$, $b_2$, $b_3$ sayılarından ikisinin toplamı çifttir, diyelim $b_i + b_j = 2c$. O zaman $i$ ve $j$ ikililerinin dört tam sayısının toplamı $2b_i + 2b_j = 4c$ olur ve 4'e bölünür.
:::

::: lean thm:php-egz
:::

@exr:php-egz-product alıştırmasında aynı adımlar, teorem $m$ ve $n$ için doğruysa $mn$ için de doğru olduğunu ispatlar. En az $2n - 1$ tam sayı kaldığı sürece toplamı $n$'ye bölünen $n$'li gruplar alın, sonra bu gruplardan $m$ tanesini seçin. Demek ki teoremin yalnızca asal sayılar için ispatlanması gerekir ve zor kısım budur: @exr:php-egz-prime. Erdős, Ginzburg ve Ziv asal durumu, bir asal modülünde alt kümelerin toplamlarının kalanlarını sayan bir lemmayla ispatladılar. O zamandan beri pek çok ispat bulundu ve birinde sonlu bir cisim üzerindeki polinomlar için Chevalley ve Warning teoremi kullanılır.

## Kareler ve dördüncü kuvvetler

$n = 4$ durumundaki eşleştirme, kalanların yerine üslerin paritelerinin geçtiği 1985 tarihli bir problemi de çözer.

::: proposition prop:php-fourth-power (IMO 1985, Problem 4)
$M$, hiçbirinin 26'dan büyük bir asal böleni olmayan, birbirinden farklı 1985 pozitif tam sayıdan oluşan bir küme olsun. O zaman $M$'nin, çarpımı bir tam sayının dördüncü kuvveti olan, birbirinden farklı dört elemanı vardır [@imo1985].
:::

26'ya kadar olan asallar $2, 3, 5, 7, 11, 13, 17, 19, 23$'tür, yani dokuz asaldır. Bu yüzden $M$'nin her elemanı, $e_1, \dots, e_9$ doğal sayıları için $2^{e_1} 3^{e_2} \cdots 23^{e_9}$ biçimindedir. Bir elemanın parite vektörü, $e_1, \dots, e_9$ sayılarının paritelerinin listesidir; 0 ya da 1 olan dokuz basamaklık bir listedir. $2^9 = 512$ parite vektörü vardır. Parite vektörü aynı olan iki sayının çarpımının üsleri çifttir ve bu çarpım bir karedir.

::: proof
$M$'nin herhangi 513 elemanı arasında ikisinin parite vektörü aynıdır ve çarpımları bir karedir. Böyle bir ikili alın ve kenara koyun. En az 513 eleman kaldığı sürece bunu tekrarlayın. $k$. ikiliden önce $1985 - 2(k - 1)$ elemanımız vardır ve bu sayı $k \le 737$ için en az 513'tür. Böylece 737 ayrık ikili elde ederiz ve $i$. ikilinin çarpımı, bir pozitif tam sayı olan $c_i$ için $c_i^2$ olur.

Her $c_i$'nin 26'dan büyük bir asal böleni yoktur, bu yüzden onun da bir parite vektörü vardır. 737 tane $c_i$ sayısı ve yalnızca 512 vektör olduğundan, bunlardan ikisinin, $i \ne j$ olmak üzere $c_i$ ve $c_j$ sayılarının vektörü aynıdır. O zaman bir $d$ tam sayısı için $c_i c_j = d^2$ olur. $i$ ve $j$ ikililerinin dört elemanı farklıdır ve çarpımları $c_i^2 c_j^2 = d^4$'tür.
:::

İspat, @thm:php-egz içindeki $n = 4$ durumunun bir kez daha uygulanmasıdır; bu kez tam sayılar yerine parite vektörleri için. Bir kare, bütün pariteleri 0 olan bir çarpımdır ve vektörü aynı olan ikililer, toplamı çift olan ikililerin rolünü oynar. 1985 sayısı olimpiyatın yılıydı ve ispatın ihtiyaç duyduğundan çok daha fazladır, @chk:php-remainders.

::: check chk:php-remainders
1. $n = 3$ durumunun iddiasını $1, 4, 7, 2, 5$ tam sayıları üzerinde kontrol edin ve toplamı 3'e bölünen üçünü bulun.
2. @prop:php-fourth-power ispatı $M$'nin kaç elemanına ihtiyaç duyar?
3. İspat, çarpımları kare olan 737 ikiliyle ilk adımdan sonra neden duramaz?
:::
