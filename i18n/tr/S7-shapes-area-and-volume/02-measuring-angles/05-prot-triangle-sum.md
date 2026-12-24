---
title: Üçgenin açıları
source: content/S7-shapes-area-and-volume/02-measuring-angles/05-prot-triangle-sum.md
source_hash: "9847e3a1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İstediğiniz bir üçgen çizin: büyük ya da küçük, ince ya da tombul. Üç açısını ölçün ve toplayın. Bu kısımda toplamın ne çıktığını ve neden hep aynı çıktığını öğreneceksiniz.

## Ölçün ve toplayın

Canan, Eren ve Kim birer üçgen çizip açılarını ölçüyor.

| Çocuk | Açılar | Toplam |
| --- | --- | --- |
| Canan | $40^\circ$, $62^\circ$, $76^\circ$ | $178^\circ$ |
| Eren | $90^\circ$, $35^\circ$, $56^\circ$ | $181^\circ$ |
| Kim | $105^\circ$, $30^\circ$, $45^\circ$ | $180^\circ$ |

Üç üçgen birbirinden farklı görünüyor ama üç toplam da $180^\circ$'ye yakın. Her ölçüm bir derece şaşabilir, bu yüzden Canan ve Eren küçük hatalar yapmış olabilir. Toplam her zaman $180^\circ$ mi? Birçok üçgeni ölçmek bunu kesin olarak söyleyemez. Bir gerekçeye ihtiyacımız var.

## Köşeleri koparın

Kâğıttan bir üçgen kesin. Üç köşesini boyayın. Sonra üç köşeyi koparın ve uçları aynı noktada olacak şekilde yan yana koyun. @fig:prot-tear bunu gösteriyor.

::: figure fig:prot-tear {fig=s7-prot-tear width=1}
(a) Köşeleri $50^\circ$, $60^\circ$ ve $70^\circ$ olan kâğıt bir üçgen. (b) Koparılan üç köşe bir doğru üzerinde yan yana oturur: $50^\circ + 70^\circ + 60^\circ = 180^\circ$.
:::

Üç köşe bir doğru üzerinde birleşir. Bir doğru açıyı doldururlar, yani $180^\circ$ eder. Başka bir üçgenle deneyin. Her seferinde bir doğru elde edersiniz. Bu iyi bir denemedir ama henüz bir gerekçe değildir. Gerekçe şimdi geliyor.

## Toplam neden hep 180 derecedir

Önce paralel doğrularla ilgili bir bilgiye ihtiyacımız var. İki paralel doğru çizin ve ikisini de kesen üçüncü bir doğru çizin, böylece Z harfini görürsünüz. Z'nin köşelerindeki iki açı eşittir. Bunu görmek için Z biçimini kesin ve eğik çizgisinin ortası çevresinde bir yarım dönüş kadar döndürün. Z kendi üzerine oturur ve her köşe açısı öbürünün üzerine düşer.

::: proposition prop:prot-triangle-sum (Üçgenin açıları)
Her üçgende üç açının toplamı $180^\circ$'dir.
:::

::: proof (Neden işe yarar)
@fig:prot-parallel içindeki gibi bir ABC üçgeni alın. A'daki açıya a, B'deki açıya b, C'deki açıya c deyin. C'den geçen ve AB kenarına paralel olan doğruyu çizin. CA kenarı ile iki paralel doğru bir Z oluşturur, bu yüzden yeni doğru ile CA arasındaki, C'nin solundaki açı a'ya eşittir. Aynı biçimde CB kenarı ikinci bir Z oluşturur, bu yüzden C'nin sağındaki açı b'ye eşittir. C'de a, c ve b açıları yeni doğru üzerinde yan yana durur. @prop:prot-on-a-line gereğince toplamları $180^\circ$'dir. Yani $a + b + c = 180^\circ$. Bu üçgenin hiçbir ölçüsünü kullanmadık, bu yüzden ispat her üçgen için geçerlidir.
:::

::: figure fig:prot-parallel {fig=s7-prot-parallel width=0.6}
C'den geçen ve AB'ye paralel olan doğruyla birlikte bir ABC üçgeni. Ok işaretleri iki paralel doğruyu gösterir. A'daki a açısı C'nin solunda, B'deki b açısı C'nin sağında yeniden görünür.
:::

::: example ex:prot-missing-triangle (Eksik açı)
Bir üçgenin iki açısı $48^\circ$ ve $67^\circ$. Birlikte $48 + 67 = 115$ derece eder. O hâlde üçüncü açı $180 - 115 = 65$ derecedir.
:::

::: example ex:prot-right-triangle (Dik açılı bir üçgen)
Bir üçgenin bir açısı dik açı, ikinci açısı $34^\circ$. Öbür iki açı birlikte $180 - 90 = 90$ derece eder. O hâlde üçüncü açı $90 - 34 = 56$ derecedir.
:::

::: pitfall pit:prot-two-obtuse (İki büyük açı sığmaz)
Eren, iki geniş açısı olan, $100^\circ$ ve $95^\circ$'lik bir üçgen çizmeye çalışıyor. Başaramaz: iki açı $195^\circ$ eder, bu üç açının toplamından fazladır. Bir üçgenin en fazla bir dik açısı ya da geniş açısı olabilir. Öbür iki açı her zaman dar açıdır.
:::

## Dört kenarlı ve daha fazla kenarlı şekiller

Dört kenarlı bir şeklin dört açısı vardır. @fig:prot-polygons içindeki (a) resminde olduğu gibi bir köşeden karşısındaki köşeye bir doğru parçası çizin. Bu doğru parçası bir köşegendir. Şekli iki üçgene böler.

::: figure fig:prot-polygons {fig=s7-prot-polygons width=0.95}
(a) Bir köşegen dört kenarlı bir şekli iki üçgene böler, bu yüzden açıları $2 \times 180^\circ = 360^\circ$ eder. (b) Bir köşeden çizilen iki köşegen beş kenarlı bir şekli üç üçgene böler, bu yüzden açıları $3 \times 180^\circ = 540^\circ$ eder.
:::

::: proposition prop:prot-four-sides (Dört kenarlı bir şeklin açıları)
İçe doğru bakan köşesi olmayan dört kenarlı bir şekilde dört açının toplamı $360^\circ$'dir.
:::

::: proof (Neden işe yarar)
Köşegen şekli iki üçgene böler. İki üçgenin açıları birlikte şeklin dört açısını oluşturur: şeklin iki açısı köşegenle iki parçaya ayrılır ve parçalar farklı üçgenlere aittir. Her üçgen $180^\circ$ verir, bu yüzden dört açı $180 + 180 = 360$ derece eder.
:::

Dikdörtgen bu kuralı doğrular: dört dik açısı vardır ve $4 \times 90 = 360$. Aynı biçimde beş kenarlı bir şekil üç üçgendir, bu yüzden açıları $3 \times 180 = 540$ derece eder.

::: check chk:prot-triangle
1. Bir üçgenin iki açısı $70^\circ$ ve $50^\circ$. Üçüncü açı kaç derecedir?
2. Bir üçgenin açıları $90^\circ$, $60^\circ$ ve $40^\circ$ olabilir mi? Nedenini söyleyin.
3. Dört kenarlı bir şeklin üç açısı $90^\circ$, $90^\circ$ ve $70^\circ$. Dördüncü açı kaç derecedir?
:::
