---
title: Alıştırmalar
source: content/S22-statistics/06-correlation/exercises.md
source_hash: "ddd50f3f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:crr-direction {level=1}
Pozitif ilişki mi, negatif ilişki mi, yoksa hiç ilişki mi beklediğinizi ve bir doğrunun iyi bir biçim olup olmadığını söyleyin. (a) Bir ağacın yaşı ve gövdesinin genişliği. (b) Bir otobüs biletinin fiyatı ve yolcu sayısı. (c) Bir yetişkinin yaşı ve evinin kapı numarası. (d) 1 ile 80 yaş arasındaki bir kişinin yaşı ve kişinin 10 dakikada koşabildiği uzaklık.
:::

::: exercise exr:crr-four {level=1}
$(1, 2)$, $(2, 1)$, $(3, 4)$, $(4, 3)$ çiftlerinin korelasyon katsayısını z puanlarıyla bulun.
:::

::: exercise exr:crr-five {level=1}
Beş örnek çift $(2, 9)$, $(4, 7)$, $(6, 8)$, $(8, 4)$, $(10, 2)$ olsun. $r$ değerini iki kez bulun: sapmalarla ve @prop:crr-formula önermesindeki ikinci formülle.
:::

::: exercise exr:crr-match {level=1}
Dört saçılım grafiğinin korelasyonları $-0.9$, 0, 0.3 ve 0.99'dur. Her değeri bir betimlemeyle eşleştirin. (a) Yönü olmayan yuvarlak bir bulut. (b) Neredeyse yükselen bir doğru üzerinde duran noktalar. (c) Soldan sağa inen dar bir şerit. (d) Biraz yükselen geniş bir şerit.
:::

::: exercise exr:crr-units {level=1}
Bir kasabadaki yetişkinler için santimetre cinsinden boy ile santimetre cinsinden kulaç uzunluğunun $r = 0.8$ olduğunu varsayın (örnek bir değer). Her durumda $r$ değerini bulun. (a) Boylar metre cinsinden, kulaç uzunlukları milimetre cinsinden. (b) Her kulaç uzunluğu yerine 200 cm eksi kulaç uzunluğu alınıyor. (c) Kulaç uzunluğu yatay eksende, boy düşey eksende.
:::

::: exercise exr:crr-true {level=1}
Doğru mu, yanlış mı? Bir gerekçe verin. (a) $r = 0$ ise $x$ ile $y$ arasında hiçbir ilişki yoktur. (b) Her $y$ değeri iki katına çıkarılırsa $r$ iki katına çıkar. (c) $-0.8$ korelasyonu, 0.6 korelasyonundan daha güçlüdür. (d) $r = 1$ ise her $i$ için $y_i = x_i$ olur.
:::

::: exercise exr:crr-two-points {level=2}
İspatlayın: $x_1 \ne x_2$ ve $y_1 \ne y_2$ olan $(x_1, y_1)$ ve $(x_2, y_2)$ çiftleri için $r = 1$ ya da $r = -1$ olur. Ne zaman 1 olur?
:::

::: exercise exr:crr-differences {level=2}
@ex:crr-study örneğinde z puanlarının $z_{y,i} - z_{x,i}$ farklarını sıralayın. @thm:crr-range teoreminin ispatında söylendiği gibi, bu farkların karelerinin ortalamasının $2(1 - r)$ olduğunu kontrol edin.
:::

::: exercise exr:crr-spoil {level=2}
$(1, 1)$, $(2, 2)$, $(3, 3)$, $(4, 4)$ noktaları bir doğru üzerindedir, bu yüzden $r = 1$ olur. $(5, 0)$ noktasını ekleyin. Yeni $r$ değerini bulun. Bu, tek bir nokta hakkında ne söylüyor?
:::

::: exercise exr:crr-deviations {level=2}
$\sum_{i=1}^{n} (x_i - \bar{x})(y_i - \bar{y}) = \sum_{i=1}^{n} (x_i - \bar{x}) \, y_i$ eşitliğini ispatlayın. Bunu kullanarak $r$ için üçüncü bir formül verin.
:::

::: exercise exr:crr-symmetric {level=2}
Bir saçılım grafiğinin noktalarının $x = \bar{x}$ düşey doğrusuna göre simetrik olduğunu varsayın: her $(\bar{x} + d, y)$ noktası için $y$ değeri aynı olan bir $(\bar{x} - d, y)$ noktası vardır. $r = 0$ olduğunu ispatlayın. @sec:crr-limits kısmındaki örneklerden hangisinde bu özellik vardır?
:::

::: exercise exr:crr-classes {level=2}
Üç sınıfın ortalama okuma saatleri 2, 4 ve 6, ortalama puanları 55, 60 ve 68'dir (örnek veri). Bu üç ortalama çiftinin korelasyonunu bulun. Bundan yola çıkarak öğrenciler için korelasyonun ne kadar güçlü olduğunu söyleyebilir misiniz?
:::

::: exercise exr:crr-range {level=2}
Hesap makinesi kullanın. @fig:crr-opening içindeki günlerden yalnızca 29 derece ve üzerindeki altısını alın: $(29, 135)$, $(30, 160)$, $(31, 150)$, $(32, 172)$, $(33, 165)$, $(35, 190)$. $r$ değerini bulun ve 12 günün hepsi için bulunan $r = 0.966$ ile karşılaştırın. Neden daha küçüktür?
:::

::: exercise exr:crr-confound {level=2}
Verilen her korelasyon için (gerçek veri değildir) bir karıştırıcı değişken söyleyin ve bunun korelasyona nasıl yol açabileceğini açıklayın. (a) Bir ülkenin kasabaları arasında kilise sayısı ve suç sayısı. (b) Çocuklar arasında el büyüklüğü ve bir yazım sınavındaki puan. (c) Bir yılın günleri arasında şemsiye satışları ve trafik kazası sayısı.
:::

::: exercise exr:crr-mean-point {level=3}
$n$ çiftten oluşan bir listeye, $(\bar{x}, \bar{y})$ ortalamalar noktasında yeni bir çift ekleyin. $r$ değerinin değişmediğini ispatlayın. Bunu @ex:crr-study ile kontrol edin.
:::

::: exercise exr:crr-sum-list {level=3}
$x$ ve $y$ listelerinin standart sapması aynı ve $\sigma > 0$, korelasyonları da $r > -1$ olsun. $s_i = x_i + y_i$ olsun. $(x_i, s_i)$ çiftlerinin korelasyonunun $\sqrt{\frac{1 + r}{2}}$ olduğunu ispatlayın.
:::

::: exercise exr:crr-cauchy {level=3}
$a_1, \dots, a_n$ ve $b_1, \dots, b_n$ ortalaması 0 olan ve hepsi 0 olmayan listeler olsun. @thm:crr-range kullanarak şunu ispatlayın:
$$ \left( \sum_{i=1}^{n} a_i b_i \right)^2 \le \sum_{i=1}^{n} a_i^2 \cdot \sum_{i=1}^{n} b_i^2 . $$
:::

::: exercise exr:crr-zero-cases {level=3}
Noktalarının hepsi yatay doğru olmayan bir eğri üzerinde bulunan, düşey bir doğruya göre simetrik olmayan ve $r = 0$ olan beş çift bulun.
:::

::: exercise exr:crr-robinson {level=4 source=robinson1950}
Robinson, @ex:crr-robinson örneğindeki nüfus sayımı verilerinde siyah olmak ile okuma yazma bilmemek arasındaki korelasyonu da buldu. Bu korelasyon kişiler için 0.203, 48 eyalet için 0.773, 9 nüfus sayımı bölgesi için 0.946 idi [@robinson1950]. Gruplar büyüdükçe korelasyonun neden büyüdüğünü açıklayın. Bir ortalamanın, kendi grubunun içindeki yayılımı gizlediği düşüncesini kullanın.
:::

::: exercise exr:crr-quartet {level=4 source=anscombe1973}
Anscombe'un [@anscombe1973] yaptığı gibi, ortalamaları, standart sapmaları ve $r$ değerleri aynı olan, beşer çiftten oluşan iki liste yapın. Grafikleri farklı görünmelidir: biri bir doğru çevresinde bir bulut, öbürü bir eğri ya da uzakta tek bir noktası olan bir grafik olsun. Bütün sayıları kontrol edin.
:::

## Konuşalım

1. Dükkân içecekleri yüzlük birimlerle saysa bile sıcak günlerle soğuk içeceklerin korelasyonunun neden değişmediğini bir arkadaşınıza açıklayın. Formülleri değil, z puanlarını kullanın.
2. Bir gazete şöyle yazıyor: “Kahvaltı eden çocuklar okulda daha başarılı oluyor, bu yüzden okullar kahvaltı vermeli.” @sec:crr-cause kısmındaki açıklamalardan hangileri bu verileri açıklayabilir? Hangi çalışma soruyu çözerdi?
3. Anscombe makalesine neden “Korelasyon” değil de “İstatistiksel analizde grafikler” adını verdi? Bir grafiğin göstereceği ama tek bir sayının gösteremeyeceği şeyleri tartışın.
4. Proje. Gerçek çift veriler bulun, örneğin sınıfınızın boyları ve kulaç uzunlukları ya da ücretsiz OpenIntro kitabındaki [@diez2019] bir veri kümesinin iki değişkeni. Saçılım grafiğini çizin, $r$ değerini hesaplayın ve etkili noktalara bakın. $r$ değerinin neyi söylediğini ve neyi söylemediğini yazın.
