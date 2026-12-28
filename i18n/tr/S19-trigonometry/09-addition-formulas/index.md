---
title: Toplam ve fark formülleri
source: content/S19-trigonometry/09-addition-formulas/index.md
source_hash: "154065c9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 2'den $30^\circ$, $45^\circ$ ve $60^\circ$ açılarının sinüs ve kosinüs değerlerini tam olarak biliyoruz. $75^\circ$ açısı $45^\circ + 30^\circ$ demektir. $\sin 75^\circ$ değerini $45^\circ$ ve $30^\circ$ açılarının değerlerinden bulabilir miyiz? İlk tahmin $\sin 45^\circ + \sin 30^\circ = \frac{\sqrt2}{2} + \frac12 \approx 1.21$ olur. Bu tahmin yanlıştır, çünkü bir sinüs hiçbir zaman 1'den büyük olmaz. @fig:afm-opening içindeki resim, $75^\circ$ açısının birim çember üzerindeki noktasını gösterir.

::: figure fig:afm-opening {fig=s19-afm-opening width=0.75}
$30^\circ$, $45^\circ$ ve $75^\circ$ açılarının birim çember üzerindeki noktaları. $75^\circ$ açısının noktasının yüksekliği $\sin 75^\circ \approx 0.966$ olur. Bu değer 1'den küçüktür ve $\sin 45^\circ + \sin 30^\circ \approx 1.21$ değerinden çok daha küçüktür.
:::

Bir toplamın sinüsü, sinüslerin toplamı değildir. Ama bunun için bir kural vardır, toplamın kosinüsü için de bir kural vardır. Bunlar toplam formülleridir. Trigonometrideki özdeşliklerin çoğu bu formüllerden çıkar: Bölüm 10'daki iki kat ve yarım açı formülleri, Bölüm 12'deki birçok adım ve daha sonra S23'teki karmaşık sayı kuralları hep onlardan gelir. Bu bölümde formülleri tek bir özellikten yola çıkarak ispatlayacağız: bir çemberin merkezi etrafında yapılan bir dönme, bir kirişin uzunluğunu değiştirmez.

::: note {for=teachers}
Kısım 1, $\cos(a - b)$ formülünü uzaklık formülü ve bir dönme ile bütün açılar için bir kerede ispatlar; bölgelere göre ayrı durumlar yoktur. Kısım 2, diğer üç formülü bundan $0$ ve $\frac{\pi}{2}$ değerlerini kullanarak çıkarır ve $\sin(a + b)$ formülünü dar açılar için bir resimle kontrol eder. Kısım 3, $\tan(a + b)$ formülünü ve iki doğru arasındaki açıyı verir. Kısım 4, $a\sin x + b\cos x$ ifadesini tek bir dalga olan $R\sin(x + \varphi)$ biçiminde yazar. $\sin(a + b) = \sin a + \sin b$ hatası sık görülür; öğrencilerden her yeni formülü değerlerini bildikleri iki açıyla denemelerini isteyin.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. $\cos(a - b)$ formülünü ispatlamak ve ondan $\cos(a + b)$, $\sin(a + b)$ ve $\sin(a - b)$ formüllerini çıkarmak;
2. $\sin 75^\circ$ ve $\cos 15^\circ$ gibi tam değerleri bulmak;
3. $\tan(a + b)$ formülünü kullanmak ve iki doğru arasındaki açıyı eğimlerinden bulmak;
4. $a\sin x + b\cos x$ ifadesini $R\sin(x + \varphi)$ biçiminde yazmak ve en büyük ile en küçük değerlerini bulmak.

## Başlamadan önce

Bölüm 2'den $30^\circ$, $45^\circ$ ve $60^\circ$ açılarının sinüs ve kosinüsünün tam değerlerini bilmeniz gerekir. Bölüm 5'ten bir açının birim çember üzerindeki noktasını bilmeniz gerekir: $\theta$ açısının noktası $(\cos\theta, \sin\theta)$ olur. Orijin etrafında $\varphi$ açısı kadar yapılan bir dönme, $\theta$ açısının noktasını $\theta + \varphi$ açısının noktasına götürür. Bölüm 5 ayrıca, orijinden geçen ve açısı $\theta$ olan doğrunun eğiminin $\tan\theta$ olduğunu verir. Bölüm 6'dan radyanı, Bölüm 8'den $\sin^2\theta + \cos^2\theta = 1$ özdeşliğini bilmeniz gerekir. S16'dan @eq:pyt-distance uzaklık formülünü, S12'den de bir dönmenin izometri olduğunu, yani bütün uzaklıkları koruduğunu bilmeniz gerekir (@def:mov-rigid).
