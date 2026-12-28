---
title: "Yön açıları"
source: content/S19-trigonometry/03-heights-distances/03-hgt-bearings.md
source_hash: "0d4e5d27"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir haritada ya da denizde bir yön, kuzeyden başlayan bir açıyla verilir. Denizciler, pilotlar ve pusula taşıyan yürüyüşçüler bu yolu kullanır. Bu yol, bir kenarı kuzeye, bir kenarı doğuya bakan dik üçgenlere götürür.

## Kuzeyden başlayan açılar olarak yönler

::: definition def:hgt-bearing (Yön açısı)
$B$ noktasının $A$ noktasından **yön açısı**, $A$ noktasında kuzey yönünden $AB$ ışınına kadar saat yönünde ölçülen açıdır. Üç rakamla yazılır: $000^\circ$ ile $360^\circ$ arasında, $360^\circ$ dahil değil. Coğrafyada ve askerlikte bu açıya azimut, denizcilikte kerteriz de denir.
:::

Buna göre doğunun yön açısı $090^\circ$, güneyin $180^\circ$, batının $270^\circ$'dir. @fig:hgt-bearing içindeki resim $060^\circ$ ve $300^\circ$ yön açılarını gösteriyor. Üç rakam, bir sayı telsizden okunurken hataları önler: “sıfır altı sıfır” sözü “altı yüz” diye duyulamaz.

::: figure fig:hgt-bearing {fig=s19-hgt-bearing width=0.85}
(a) $AB$ ışını kuzeyden saat yönünde $60^\circ$ döndürülmüştür: $B$'nin $A$'dan yön açısı $060^\circ$'dir. (b) $300^\circ$ yön açısı, batı ile kuzeybatı arasındaki bir yönü, kuzeyden batıya doğru $60^\circ$'yi gösterir.
:::

::: pitfall pit:hgt-clockwise (Yön açıları ve düzlemdeki açılar)
Matematikte açıları, doğuyu gösteren pozitif $x$ ekseninden saat yönünün tersine ölçeriz. Yön açısı ise kuzeyden saat yönünde ölçülür. Bu yüzden $060^\circ$ yön açısı, $x$ ekseninin $30^\circ$ yukarısındaki yöndür, $60^\circ$ değil. Her seferinde kuzey doğrusunu çizin ve açıyı ondan başlayarak işaretleyin.
:::

## Bir yolculuğun doğu ve kuzey bileşenleri

$B$, $A$'dan $d$ uzaklıkta ve $b$ yön açısında olsun. $B$'den $A$ noktasından geçen kuzey-güney doğrusuna bir dikme indirin. Bu, hipotenüsü $d$ olan bir dik üçgen oluşturur. Dik kenarları, $B$'nin $A$'nın ne kadar doğusunda ya da batısında, ne kadar kuzeyinde ya da güneyinde olduğunu söyler.

::: proposition prop:hgt-components (Doğu ve kuzey bileşenleri)
$B$, $A$'dan $d$ uzaklıkta ve $0^\circ < b < 90^\circ$ olacak şekilde $b$ yön açısında olsun. O zaman $B$, $A$'nın $d \sin b$ doğusunda ve $d \cos b$ kuzeyindedir.
:::

::: proof
$H$, $B$'den $A$ noktasındaki kuzey doğrusuna inen dikmenin ayağı olsun. $AHB$ üçgeninin $H$'de dik açısı, $AB = d$ hipotenüsü ve $A$'da $b$ açısı vardır. $b$ açısının karşı kenarı $HB$'dir: $B$, $A$'nın $HB = d \sin b$ kadar doğusundadır. Komşu kenar $AH$'dir: $B$, $A$'nın $AH = d \cos b$ kadar kuzeyindedir.
:::

Diğer yönler için $AB$ ışını ile kuzey-güney doğrusu arasındaki dar açıyı kullanın:

| yön açısı $b$ | dar açı | doğu ya da batı | kuzey ya da güney |
|---|---|---|---|
| $0^\circ < b < 90^\circ$ | $b$ | $d \sin b$ doğu | $d \cos b$ kuzey |
| $90^\circ < b < 180^\circ$ | $180^\circ - b$ | $d \sin(180^\circ - b)$ doğu | $d \cos(180^\circ - b)$ güney |
| $180^\circ < b < 270^\circ$ | $b - 180^\circ$ | $d \sin(b - 180^\circ)$ batı | $d \cos(b - 180^\circ)$ güney |
| $270^\circ < b < 360^\circ$ | $360^\circ - b$ | $d \sin(360^\circ - b)$ batı | $d \cos(360^\circ - b)$ kuzey |

Bölüm 5 her açının sinüsünü ve kosinüsünü tanımlar. O zaman tek bir kural dört satırın hepsini kapsar: $B$, $d \sin b$ doğuda ve $d \cos b$ kuzeydedir; negatif bir sayı batı ya da güney demektir.

## Dönüş yolu

::: proposition prop:hgt-back (Dönüşteki yön açısı)
$B$'nin $A$'dan yön açısı $b$ ise, $A$'nın $B$'den yön açısı $b < 180^\circ$ olduğunda $b + 180^\circ$, $b \ge 180^\circ$ olduğunda $b - 180^\circ$'dir.
:::

::: proof
$B$'den $A$'ya giden yolun doğu ve kuzey bileşenleri, $A$'dan $B$'ye giden yolun bileşenlerinin işaretleri değiştirilmiş hâlidir: doğu batıya, kuzey güneye dönüşür. Yukarıdaki tabloda bu, bir satırı iki yer aşağı ya da yukarı taşır ve dar açı aynı kalır. Yeni satırdaki yön açıları $b$'den $180^\circ$ farklıdır.
:::

Örneğin @fig:hgt-bearing (a) içinde $A$'nın $B$'den yön açısı $240^\circ$'dir.

## İki parçalı bir yolculuk

@fig:hgt-ship içinde bir gemi rotasını bir kez değiştirir ve iki rota bir dik açı yapar.

::: figure fig:hgt-ship {fig=s19-hgt-ship width=0.55}
Bir gemi $S$'den $060^\circ$ yön açısıyla 12 km yol alarak $T$'ye, sonra $150^\circ$ yön açısıyla 8 km giderek $E$'ye ulaşır. İki rota $90^\circ$ farklıdır, bu yüzden $T$'deki açı bir dik açıdır.
:::

::: example ex:hgt-ship (Dik açıyla bir dönüş)
Bir gemi $060^\circ$ yön açısıyla 12 km, sonra $150^\circ$ yön açısıyla 8 km gidiyor. Başlangıç noktasından uzaklığı nedir ve geri dönmek için hangi yön açısıyla gitmelidir?

İki yön açısı $90^\circ$ farklıdır, bu yüzden rota $T$'de bir dik açı kadar döner (@fig:hgt-ship). Pisagor bağıntısı $SE = \sqrt{12^2 + 8^2} = \sqrt{208} \approx 14.42$ km verir. $STE$ dik üçgeninde $\tan \angle TSE = \frac{8}{12}$ olduğundan $\angle TSE \approx 33.69^\circ$ olur. $E$'nin $S$'den yön açısı $60^\circ + 33.69^\circ \approx 093.7^\circ$'dir. @prop:hgt-back gereğince gemi geri dönmek için $273.7^\circ$ yön açısıyla gitmelidir.
:::

Dönüş bir dik açı değilse iki rotanın doğu ve kuzey bileşenlerini toplayın.

::: example ex:hgt-two-legs (Bileşenleri toplamak)
Bir yürüyüşçü $030^\circ$ yön açısıyla 10 km, sonra $110^\circ$ yön açısıyla 6 km gidiyor. Başlangıç noktasından uzaklığı ve yön açısını bulun.

İlk parça $10 \sin 30^\circ = 5$ km doğuya ve $10 \cos 30^\circ \approx 8.660$ km kuzeye gider. İkinci parçanın güney doğrusuyla yaptığı dar açı $180^\circ - 110^\circ = 70^\circ$'dir. Bu parça $6 \sin 70^\circ \approx 5.638$ km doğuya ve $6 \cos 70^\circ \approx 2.052$ km güneye gider. Yürüyüşçü başlangıç noktasının toplam $5 + 5.638 = 10.638$ km doğusunda ve $8.660 - 2.052 = 6.608$ km kuzeyindedir. Yani uzaklık $\sqrt{10.638^2 + 6.608^2} \approx 12.52$ km'dir. $b$ yön açısı için $\tan b = \frac{10.638}{6.608}$ olduğundan $b \approx 058.2^\circ$'dir.
:::

Bölüm 4 aynı problemi kosinüs teoremiyle, tek bir üçgende çözer.

::: check chk:hgt-bearings
1. Kuzeydoğunun, güneydoğunun ve güneybatının yön açılarını yazın.
2. $Q$'nun $P$'den yön açısı $215^\circ$'dir. $P$'nin $Q$'dan yön açısı nedir?
3. Bir uçak $250^\circ$ yön açısıyla 300 km uçuyor. Başlangıç noktasının ne kadar batısında ve ne kadar güneyindedir?
:::
