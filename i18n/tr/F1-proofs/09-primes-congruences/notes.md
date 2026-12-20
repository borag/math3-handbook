---
title: Notlar
source: content/F1-proofs/09-primes-congruences/notes.md
source_hash: "04367310"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Kalbur, MÖ üçüncü yüzyılda yaşamış ve dünyanın büyüklüğünü de ölçmüş olan Kyrene'li Eratosthenes'in adını taşır. Biraz daha önce yazılmış olan Öklid'in Elemanlar'ı, bu bölümün en eski iki teoremini içerir. VII. Kitabın 30. önermesi Öklid lemmasıdır: bir asal, iki sayının çarpımını bölüyorsa sayılardan birini böler [@joyce1996d]. IX. Kitabın 20. önermesi “asal sayılar, verilmiş herhangi bir asal sayı topluluğundan daha çoktur” der. Bu, @sec:infinitely-many-primes içindeki ispatla birlikte @thm:infinitely-many-primes teoremidir [@joyce1996b]. Öklid, çarpanlara ayırmanın tek türlü olduğunu ifade etmez. Bunun ilk tam ispatını 1801'de Gauss verdi.

Pierre de Fermat küçük teoremini 1640 tarihli bir mektupta, ispatsız olarak ifade etti. Leonhard Euler ilk ispatları 1730'lu ve 1740'lı yıllarda yayımladı, daha sonra da genel biçimini $\varphi$ fonksiyonuyla ispatladı. Carl Friedrich Gauss, 1801 tarihli Disquisitiones Arithmeticae adlı kitabında $\equiv$ işaretini ve “denk” sözcüğünü getirdi ve bunlarla $n$ modülünde aritmetiği başlı başına bir konu yaptı [@stillwell2010]. @ex:pc-sunzi içindeki Sunzi problemi, Çin kalan teoreminin bilinen en eski örneğidir. Knuth, Qin Jiushao'nun 1247'de yayımladığı genel yöntemle birlikte bu teoremin tarihini anlatır [@knuth1997, Kısım 4.3.2].

İki bin yıl boyunca sayılar kuramının matematik dışında bir kullanımı olmadı. Bu, 1977'de Rivest, Shamir ve Adleman'ın @sec:rsa kısmındaki yöntemi bulmasıyla değişti. Alice ve Bob adları da ilk kez onların 1978 tarihli makalesinde görünür [@rivest1978]. Fermat'nın ifade ettiği ve Euler'in ispatladığı bir teorem olan, $p \equiv 1 \pmod{4}$ olan her asalın iki karenin toplamı olduğunun @exr:pc-zagier alıştırmasındaki ispatı, Don Zagier tarafından tek cümlelik bir makalede yayımlandı [@zagier1990].

## Buradan nereye

$n$ modülünde kalan sınıfları, toplamları ve çarpımlarıyla birlikte $\mathbb{Z}_n$ halkasını oluşturur. $p$ bir asalsa sıfırdan farklı her sınıfın bir tersi vardır, dolayısıyla $\mathbb{Z}_p$ bir cisimdir. Cebir ciltleri bu örneklerden başlar. Orada Fermat ve Euler teoremleri, bir alt grubun mertebesi hakkındaki Lagrange teoreminin özel durumları olur. Çin kalan teoremi de $\gcd(m, n) = 1$ olduğunda $\mathbb{Z}_{mn}$ ile $\mathbb{Z}_m \times \mathbb{Z}_n$'nin aynı halka olduğu önermesine dönüşür. $x$'e kadar olan asalların sayısı, yaklaşık $x / \ln x$, asal sayı teoremidir ve bunun için analiz gerekir. Bölüm 12, bu bölümdeki Lean ispatlarına geri döner. D1 Ayrık Matematik ise karma fonksiyonları ve kodlar için $n$ modülünde aritmetiği kullanır.

## Başka kitaplar

Hardy ve Wright bu bölümdeki her sonucu, daha pek çoğuyla birlikte ele alır [@hardy2008]. Stillwell'in tarih kitabı bunları bağlamı içine yerleştirir [@stillwell2010]. Ribenboim'in asal rekorları kitabı, büyük asal arayışının hikâyesini, 341 ve 561 gibi Fermat testini yanıltan sayıları ve işe yarayan testleri anlatır [@ribenboim1996]. Knuth'un ikinci cildi, bilgisayarların büyük sayılarla $n$ modülünde aritmetiği nasıl yaptığını, asallığı nasıl test ettiğini ve çarpanlara nasıl ayırdığını açıklar [@knuth1997]. Hammack, denklikleri bu bölümün düzeyinde ele alır [@hammack2018]. Mathlib'de asallar `Nat.Prime`, Öklid lemması `Nat.Prime.dvd_mul`, Öklid teoremi `Nat.exists_infinite_primes`, çarpanlara ayırma `Nat.primeFactorsList` ile gösterilir. Denklik `Int.ModEq`, kalan sınıfları `ZMod n`, Fermat teoremi `ZMod.pow_card_sub_one_eq_one`, $\varphi$ ise `Nat.totient` ile gösterilir; Euler teoremi `Nat.ModEq.pow_totient`, Çin kalan teoremi `Nat.chineseRemainder` ile gösterilir [@mathlib2026].
