---
title: Çift taraflı eşitsizlikler
source: content/S11-expressions-and-equations/10-inequalities/04-double-inequalities.md
source_hash: "adaa6540"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: "Bora Gonul"
---

Bir postane paketleri kütlelerine göre gruplara ayırarak kabul eder. Kütlesi $2$ kilogramdan fazla ve en fazla $5$ kilogram olan bir paketin ücreti $9$ liradır. Kütlesi $m$ kilogram olan bir paket için bu kuralın iki koşulu vardır: $m > 2$ ve $m \le 5$. İkisini tek bir cümlede yazarız: $2 < m \le 5$. $2$ kilogramlık bir paket bu grupta değildir, $5$ kilogramlık bir paket ise bu gruptadır.

::: definition def:ine-double (Çift taraflı eşitsizlik)
$a < x < b$ biçimindeki, $x$'in iki sayı arasında olduğunu belirten cümleye **çift taraflı eşitsizlik** denir. Bu, $a < x$ ve $x < b$ eşitsizliklerinin ikisinin de doğru olduğu anlamına gelir. İki işaretten her biri $\le$ de olabilir. Bir sayı, her iki parçayı da doğru yaptığında bir çözümdür.
:::

::: lean def:ine-double
:::

Çift taraflı bir eşitsizliğin çözüm kümesi, aynı anda iki ışında da bulunan sayıların kümesidir. @fig:ine-double, $-2 < x \le 3$ eşitsizliğini gösterir. İlk ışın $-2$'den büyük sayıları içerir. İkinci ışın $3$'e kadar olan sayıları içerir. Her iki ışında da bulunan sayılar bir doğru parçası oluşturur.

::: figure fig:ine-double {fig=s11-ine-double width=0.7}
$x > -2$ ışını, $x \le 3$ ışını ve her iki ışında da bulunan sayıların oluşturduğu $-2 < x \le 3$ doğru parçası. $-2$'deki noktanın içi boş, $3$'teki noktanın içi doludur.
:::

::: example ex:ine-integers (Bir doğru parçasındaki tam sayılar)
$-2 < x \le 3$ koşulunu sağlayan $x$ tam sayılarını bulun.

Adım 1. $-2$ sayısı bir çözüm değildir, çünkü $-2 < -2$ yanlıştır.

Adım 2. $3$ sayısı bir çözümdür, çünkü $3 \le 3$ doğrudur.

Adım 3. Tam sayılar $-1$, $0$, $1$, $2$ ve $3$'tür. Beş tane vardır.
:::

Bazı cümleler çift taraflı eşitsizlik gibi görünür ama kullanışlı değildir. $5 < x < 2$ cümlesi, $5$'ten büyük ve $2$'den küçük bir sayı ister. Hiçbir sayı bunu sağlamaz, bu yüzden çözüm kümesi boştur. $3 > x < 7$ cümlesi çift taraflı bir eşitsizlik değildir, çünkü $x$ iki sayının arasında değildir. Çift taraflı bir eşitsizliği, iki işaret aynı yönü gösterecek ve küçük sayı solda olacak şekilde yazın.

## Çift taraflı eşitsizlik çözme

Çift taraflı bir eşitsizliği çözmek için her işlemi üç parçaya da uygulayın. @prop:ine-moves içindeki kurallar iki parçanın her biri için geçerlidir, dolayısıyla cümlenin tamamı için de geçerlidir.

::: example ex:ine-double-solve-1 ($1 \le 2x + 3 < 9$ eşitsizliğini çözün)
Adım 1. Her üç parçadan da $3$ çıkarın: $-2 \le 2x < 6$.

Adım 2. Her üç parçayı da $2$'ye bölün: $-1 \le x < 3$.

Adım 3. $-1$'den $3$'e kadar olan doğru parçasını çizin. $-1$'deki noktanın içi dolu, $3$'teki noktanın içi boştur. @fig:ine-double-solve üç satırı gösterir.

Adım 4. Kontrol edin. $x = 0$ için: $2 \cdot 0 + 3 = 3$ ve $1 \le 3 < 9$ doğrudur. $x = 3$ için: $2 \cdot 3 + 3 = 9$ ve $9 < 9$ yanlıştır.
:::

::: figure fig:ine-double-solve {fig=s11-ine-double-solve width=0.75}
$1 \le 2x + 3 < 9$ eşitsizliğinin çözümündeki üç satır. Her işlem çözüm kümesini korur. Son satır bunu gösterir: $-1 \le x < 3$ doğru parçası.
:::

::: example ex:ine-double-solve-2 ($-5 < 1 - 2x \le 3$ eşitsizliğini çözün)
Adım 1. Her üç parçadan da $1$ çıkarın: $-6 < -2x \le 2$.

Adım 2. Her üç parçayı da $-2$'ye bölün ve iki eşitsizliğin de yönünü değiştirin: $3 > x \ge -1$.

Adım 3. Küçük sayı solda olacak şekilde yazın: $-1 \le x < 3$.

Adım 4. $x = 0$ için kontrol edin: $1 - 2 \cdot 0 = 1$ ve $-5 < 1 \le 3$ doğrudur.
:::

::: pitfall pit:ine-two-parts (Yalnızca iki parçaya uygulanan işlem)
$1 \le 2x + 3 < 9$ eşitsizliğinde bir öğrenci yalnızca ortadaki ve sağdaki parçadan $3$ çıkarır: $1 \le 2x < 6$. Bu aynı cümle değildir. Her işlem üç parçayı da değiştirmelidir. İyi bir kontrol şudur: cevabın uçlarındaki sayılar yerine konduğunda ortadaki ifade, sorunun uçlarındaki sayılara eşit olmalıdır. $x = -1$ için $2x + 3 = 1$ ve $x = 3$ için $2x + 3 = 9$ olur.
:::

::: check chk:ine-double
1. $0 \le x < 4$ eşitsizliğinin çözüm kümesini çizin.
2. $-3 < x - 2 \le 1$ eşitsizliğini çözün.
3. $-1 \le 3x + 2 \le 11$ eşitsizliğini çözün ve çözüm kümesindeki tam sayıları listeleyin.
4. $4 < x < 1$ eşitsizliğinin bir çözümü var mı?
:::
