---
title: İki grubu karşılaştırmak
source: content/S13-data-and-chance/05-box-plots/04-box-compare.md
source_hash: "099f8c1f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Artık iki sınıfın uzun atlama sorusunu cevaplayabiliriz. Her sınıfın beş sayı özetini buluruz ve iki kutu grafiğini, @fig:box-compare içindeki gibi, aynı ölçek üzerinde alt alta çizeriz.

::: figure fig:box-compare {fig=s13-box-compare width=1}
7A ve 7B sınıflarının atlayışları, tek bir ölçek üzerinde kutu grafikleri olarak. 7A'nın ortancası olan 152 cm, 7B'nin kutusunun tamamının sağında kalır.
:::

## Yan yana kutu grafikleri

::: definition def:box-parallel (Paralel kutu grafikleri) {lean="none: a school picture of the box plots of several groups above one scale"}
İki ya da daha fazla grubun aynı ölçek üzerinde alt alta çizilmiş kutu grafiklerine **paralel kutu grafikleri** denir.
:::

Bütün gruplar için tek bir ölçek olunca göz, parçaların konumlarını ve uzunluklarını karşılaştırabilir. İki grubu karşılaştırmak için dört şeye bakın ve her birini veri hakkında bir cümleyle yazın:

- merkez: hangi ortanca daha büyük ve ne kadar;
- yayılım: hangi grubun çeyrekler açıklığı ve açıklığı daha büyük;
- örtüşme: bir kutunun ne kadarı öbür kutunun üzerine biniyor;
- aykırı değerler: bir grupta diğerlerinden uzak değerler var mı?

::: example ex:box-jumps (Hangi sınıf daha uzağa atlıyor?)
7A ve 7B sınıflarının atlayışlarını karşılaştırın.

Adım 1. 7A'nın beş sayı özeti 128, 142, 152, 163, 182, 7B'nin beş sayı özeti 118, 132, 140, 148, 160'tır. Birim santimetredir.

Adım 2. Merkez. 7A'nın ortancası, 7B'nin ortancasından $152 - 140 = 12$ cm büyüktür. 7A'da olağan bir öğrenci, 7B'de olağan bir öğrenciden daha uzağa atlar.

Adım 3. Yayılım. 7A'nın çeyrekler açıklığı $163 - 142 = 21$ cm, 7B'ninki $148 - 132 = 16$ cm'dir. Açıklıklar 54 cm ve 42 cm'dir. 7A'nın atlayışları daha çok yayılmıştır.

Adım 4. Örtüşme ve aykırı değerler. Kutular 142 ile 148 cm arasında örtüşür. 7A'nın ortancası, 7B'nin kutusunun tamamının üstünde kalır. 7A'nın sınırları 110.5 ve 194.5, 7B'ninkiler 108 ve 172'dir, bu yüzden aykırı değer yoktur.

Adım 5. Sözle: genel olarak 7A sınıfı 7B sınıfından daha uzağa atlıyor ve atlayışları daha çok değişiyor. Ama gruplar örtüşüyor ve 7B'nin en iyi atlayışları, 7A'nın birçok atlayışından daha iyidir.
:::

7A'nın ortancası olan 152, 7B'nin üst çeyreği olan 148'den büyüktür. Bu, “7A biraz daha iyi” demekten fazlasını söyler.

::: proposition prop:box-median-above (Öbür kutunun üstünde kalan bir ortanca)
İki grubun nicel verisi var. Birinci grubun ortancası, ikinci grubun üst çeyreği $Q_3$'ten büyükse, birinci grubun değerlerinin en az yarısı bu $Q_3$'ten büyüktür.
:::

::: proof
Birinci grubun sıralanmış $n$ değeri olsun. $n$ tek ise ortanca, ortadaki $\dfrac{n + 1}{2}$ numaralı sıradaki değerdir. Bu sıradan sona kadar olan değerler en az ortanca kadardır ve bunlardan $\dfrac{n + 1}{2}$ tane vardır, yani yarıdan fazla. $n$ çift ise ortanca, $\dfrac{n}{2}$ ve $\dfrac{n}{2} + 1$ numaralı sıralardaki değerlerin aritmetik ortalamasıdır. $\dfrac{n}{2} + 1$ numaralı sıradan sona kadar olan değerler en az ortanca kadardır ve bunlardan $\dfrac{n}{2}$ tane vardır, yani değerlerin yarısı. Her iki durumda da değerlerin en az yarısı ortancadan küçük değildir. Ortanca ikinci grubun $Q_3$'ünden büyük olduğu için bu değerler de bu $Q_3$'ten büyüktür.
:::

Atlayışlar için, 7A'nın en az yarısı, yani 8 öğrenci ya da daha fazlası, 148 cm'den daha uzağa atladı. Gerçekte 7A'dan 9 öğrenci bu kadar uzağa atladı. 7B sınıfında ise üst çeyreğin söylediği gibi yalnızca 3 öğrenci, yani sınıfın yaklaşık dörtte biri atladı.

::: example ex:box-not-same-scale (Örnek olmayan bir durum: iki ölçek)
Kim, 7A'nın kutu grafiğini 120 ile 190 arasındaki bir ölçeğin üstüne, 7B'nin kutu grafiğini de onun altına 110 ile 170 arasındaki bir ölçeğin üstüne çiziyor. İki ölçeği sayfada aynı genişlikte yapıyor. Şimdi ortancalar 12 cm farklı olduğu hâlde iki kutu aynı yerde görünüyor. Bunlar paralel kutu grafikleri değildir, çünkü ölçekler aynı değildir. Kutu grafikleri gözle ancak tek bir ölçek üzerinde karşılaştırılabilir.
:::

::: pitfall pit:box-every (Daha iyi bir ortanca herkes için daha iyi değildir)
Sam şöyle diyor: “7A'nın ortancası daha büyük, o hâlde 7A'daki her öğrenci 7B'deki her öğrenciden daha uzağa atlıyor.” Bu yanlıştır. Kutu grafikleri grupları karşılaştırır, tek tek öğrencileri değil. 7B'nin en iyi öğrencisi 160 cm atladı, bu da 7A'dan 10 öğrencinin atlayışından daha uzaktır. “Genel olarak” ya da “olağan bir öğrenci” yazın ve grupların ne kadar örtüştüğünü söyleyin.
:::

::: check chk:box-compare
1. P grubunun beş sayı özeti 10, 14, 18, 21, 25, Q grubununki 8, 15, 22, 26, 31'dir. Hangi grubun ortancası daha büyüktür? Hangisinin çeyrekler açıklığı daha büyüktür?
2. 1\. sorudaki gruplar için @prop:box-median-above ne söylüyor?
3. Paralel kutu grafikleri neden aynı ölçeği kullanmalıdır?
4. İki grubun ortancası aynı, çeyrekler açıklıkları farklıdır. Onları karşılaştıran bir cümle yazın.
:::
