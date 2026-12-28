---
title: "Korelasyon ve neden-sonuç ilişkisi"
source: content/S22-statistics/06-correlation/05-crr-cause.md
source_hash: "dfe87ca7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Güçlü bir korelasyon bir hikâyeyi çağırır: “$x$'in artması $y$'yi artırır”. Bölüm 1, bir [[observational-study|gözlemsel çalışmadaki]] ilişkinin neden-sonuç ilişkisini ispatlamadığını gösterdi (@pit:sty-association). Korelasyon katsayısı böyle bir ilişki için bir sayıdır ve aynı uyarı onun için de geçerlidir. Bu kısımda bir korelasyonun ortaya çıkabileceği yolları sıralıyoruz ve hangi tasarımların bu yolları birbirinden ayırabildiğini söylüyoruz.

## Korelasyon elde etmenin dört yolu

Bazı verilerde $x$ ve $y$ değişkenlerinin güçlü bir korelasyonu olsun. Dört yaygın açıklama vardır ve birden fazlası aynı anda doğru olabilir.

1. $x$, $y$'yi etkiler. Sıcak hava insanları susatır, bu yüzden dükkân daha çok içecek satar.
2. $y$, $x$'i etkiler. Neden öbür yönde işler. Daha çok polis memuru olan kasabalarda daha çok suç vardır. Bunun olası bir açıklaması, çok suç olan kasabaların daha çok polis memuru işe almasıdır.
3. Üçüncü bir değişken ikisini de etkiler. $w$ adlı bir [[confounding-variable|karıştırıcı değişken]] $x$'i ve $y$'yi etkiler. $x$ ve $y$ birlikte hareket eder, oysa hiçbiri ötekini etkilemez.
4. Şans. Küçük bir listede korelasyon, çekilişin şansından doğabilir. Bölüm 10, bir sonucun şansın vereceğinden büyük olup olmadığına nasıl karar verileceğini gösterir.

::: example ex:crr-shoes (Ayakkabı numarası ve okuma)
Hayalî bir ilkokulda, 6 ile 11 yaş arasındaki 300 öğrencinin ayakkabı numaraları ile okuma puanlarının korelasyonu $r = 0.7$'dir. Büyük ayaklar kimsenin okumasına yardım etmez. Yaş ikisini de etkiler: yaşça büyük öğrencilerin ayakları daha büyüktür ve daha çok yıl okumuşlardır. Aynı yaştaki öğrencilerin içinde korelasyon 0'a yakındır.
:::

::: example ex:crr-sunburn (Soğuk içecekler ve güneş yanığı)
Hayalî bir kasabada, yaz günlerinde satılan soğuk içecek sayısı ile güneş yanığı nedeniyle tedavi edilen kişi sayısı arasında güçlü bir pozitif korelasyon vardır. Soğuk içecekler cildi yakmaz. Güneşli ve sıcak günler ikisini birden getirir: daha çok insan içecek içer ve daha çok insan güneşte kalır.
:::

İki örnekte de karıştırıcı değişkenin adını koyunca onu görmek kolaydır. Gerçek çalışmalarda çoğu zaman gizlidir. Bir şeyi yapmayı seçen insanlar, yapmayanlardan çoğu zaman başka yönlerden de farklıdır. @ex:sty-coffee örneğindeki kahve içenler buna örnektir.

## Zamanla büyüyen değişkenler

Birçok nicelik yıldan yıla büyür: bir kentin nüfusu, dükkânlarındaki fiyatlar, telefon sayısı, doktor sayısı. Böyle iki dizinin yıllar boyunca güçlü bir pozitif korelasyonu vardır, çünkü karıştırıcı değişken zamandır. İki dizinin zaman içindeki korelasyonu, ikisinin de değiştiğini söyler. Aralarındaki bir bağ hakkında pek az şey söyler.

::: pitfall pit:crr-time (Artan iki dizi)
İkisi de artan iki niceliğin 20 yıllık grafiği, artan bir doğruya yakın noktalar verir ve $r$ 0.9'un üstünde olabilir. Böyle bir $r$'yi yorumlamadan önce, her niceliğin zaten artıp artmayacağını sorarız. Daha doğru bir karşılaştırma, yıldan yıla değişimleri ya da kişi başına değerleri kullanır.
:::

## Neden nasıl bulunur

$x$'in $y$'yi etkilediğini göstermenin en sağlam yolu bir [[randomized-controlled-experiment|rastgele kontrollü deneydir]] (@def:sty-rce). Hangi birimlerin $x$'in hangi değerini alacağına şans karar verir. @prop:sty-balance gereğince şans, bilinen ve bilinmeyen karıştırıcı değişkenleri gruplar arasında dengeler. Böylece gruplar arasında $y$'deki bir fark, şansın payı dışında, $x$'in etkisidir.

Çoğu zaman deney yapmak mümkün ya da izinli değildir. Öğrencilerin yaşını biz seçemeyiz; kimin sigara içeceğini de seçmemeliyiz. O zaman bir nedene ilişkin kanıt, birçok gözlemsel çalışmanın birlikte verdiği sonuçtan gelir. İlişki güçlüyse ve birçok grupta ve birçok çalışmada görülüyorsa neden daha inandırıcı olur. Nedenin etkiden önce gelmesi, neden arttıkça etkinin de artması ve bir mekanizmanın bunu açıklaması da yardımcı olur.

::: remark rem:crr-smoking
1950'lerde sigara içenler ve akciğer kanseri üzerine yapılan çalışmalar birçok ülkede ve birçok grupta güçlü ilişkiler buldu. Günde daha çok sigara içmek daha yüksek bir riskle birlikte görülüyordu ve hayvanlar üzerindeki deneyler bir mekanizma gösterdi. İnsanlar üzerinde hiçbir zaman rastgele bir deney yapılmadı ama kanıtların bütünü bilim insanlarını sigaranın akciğer kanserine neden olduğuna ikna etti [@freedman2007].
:::

## Zayıf korelasyon, güçlü etki

Ters yön de geçerli değildir: küçük bir $r$, etki olmadığını ispatlamaz.

::: pitfall pit:crr-zero (Küçük bir r, etki yok demek değildir)
0'a yakın bir korelasyon, @ex:crr-parabola örneğindeki gibi bir eğriyi izleyen güçlü bir ilişkiyi gizleyebilir. Yalnızca bazı kişilerde görülen bir etkiyi de gizleyebilir. Bir ilaç on hastadan birine çok yardım edip diğerlerini olduğu gibi bırakabilir. O zaman bütün hastaların doz ile sağlığı arasındaki korelasyon küçüktür ama etki, yardım ettiği kişiler için gerçektir.
:::

::: example ex:crr-range (Dar bir x aralığı)
Bir üniversite yalnızca giriş puanı yüksek öğrencileri kabul ediyor. Öğrencileri arasında giriş puanı ile birinci yıl notları arasındaki korelasyon küçüktür, belki $r = 0.2$. Bu, giriş sınavının hiçbir şeyi öngörmediğini göstermez. Zayıf öğrenciler verilerde yoktur, bu yüzden giriş puanlarının açıklığı dardır ve dar bir açıklık nokta bulutunu yuvarlak yapar. Bütün adaylar arasında korelasyon çok daha büyük olabilir.
:::

::: check chk:crr-cause
50 kasabayı kapsayan hayalî bir ankette itfaiye aracı sayısı ile bir yıldaki yangın sayısının korelasyonu $r = 0.85$'tir. (a) $y$'nin $x$'i etkilediği ikinci türden bir açıklama verin. (b) Bir karıştırıcı değişken söyleyin. (c) Anket, itfaiye araçlarının yangınlara neden olduğunu gösteriyor mu?
:::
