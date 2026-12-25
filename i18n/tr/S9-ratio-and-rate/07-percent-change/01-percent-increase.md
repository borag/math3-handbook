---
title: Yüzde artış
source: content/S9-ratio-and-rate/07-percent-change/01-percent-increase.md
source_hash: "0ef1d189"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir kasabada 6000 kişi yaşıyordu. On yıl sonra kasabada %15 daha fazla kişi var. Kasabada şimdi kaç kişi var? Eski sayı bütündür, yani %100. Artış bunun %15'idir ve yeni sayı, eski sayı ile artışın toplamıdır.

## İki adım

::: definition def:pch-increase (Yüzde artış) {lean="none: the name of a change; the proposition of this section states the fact about the numbers"}
Bir niceliğin büyüme miktarı eski değerinin $\%p$'si ise niceliğin **yüzde artış**ı $\%p$'dir ya da nicelik $\%p$ artar. Eski değer, değişimin bütünüdür.
:::

Demek ki iki adım şunlardır: eski değerin $\%p$'sini bulun ve onu eski değere ekleyin. Kasaba için 6000'in %15'i $0.15 \times 6000 = 900$'dür ve kasabada şimdi $6000 + 900 = 6900$ kişi vardır.

@fig:pch-increase içindeki resim başka bir artışı iki yolla gösteriyor: 60'ın %15 artmasını.

::: figure fig:pch-increase {fig=s9-pch-increase width=1}
60, %15 artıyor. (a) İki adım: artış 60'ın %15'idir, yani 9'dur ve yeni değer $60 + 9 = 69$ olur. Şerit %100'den %115'e büyür. (b) Tek adım: çift sayı doğrusunda %100, 60'ın üstündedir, bu yüzden %115, $1.15 \times 60 = 69$'un üstündedir.
:::

## Değişim çarpanıyla tek adım

@fig:pch-increase içindeki (b) resmi, yeni değerin eski değerin %115'i olduğunu gösteriyor. Böylece onu tek bir çarpmayla bulabilirsiniz.

::: definition def:pch-multiplier (Değişim çarpanı) {lean="none: the name of a number in a computation; the proposition states the fact"}
Bir değişimin **değişim çarpanı**, yeni değeri bulmak için eski değeri çarptığınız sayıdır.
:::

::: proposition prop:pch-increase (Bir artışın değişim çarpanı)
Bir $x$ niceliği $\%p$ artıyor. O zaman yeni değeri $\left(1 + \tfrac{p}{100}\right) \times x$ olur. Yani $\%p$ artışın değişim çarpanı $1 + \tfrac{p}{100}$'dür.
:::

::: proof
Artış, @prop:pct-of gereği $x$'in $\%p$'sidir, yani $\tfrac{p}{100} \times x$'tir. Yeni değer, eski değer ile artışın toplamıdır: $x + \tfrac{p}{100} \times x$. Dağılma özelliğine göre $1 \times x + \tfrac{p}{100} \times x = \left(1 + \tfrac{p}{100}\right) \times x$.
:::

%15 artışın değişim çarpanı $1 + 0.15 = 1.15$'tir. %25 artışın değişim çarpanı 1.25, %100 artışın değişim çarpanı 2'dir: %100 artan bir nicelik iki katına çıkar. Bir artış %100'den fazla da olabilir. 4 cm'den 14 cm'ye büyüyen bir bitki %250 artmıştır ve değişim çarpanı 3.5'tir.

::: example ex:pch-salary (Artan bir maaş)
Mai ayda 1500 lira kazanıyor. Maaşı %4 artıyor. Yeni maaşı kaç liradır?

Değişim çarpanı $1 + 0.04 = 1.04$'tür. Yeni maaşı $1.04 \times 1500 = 1560$ liradır. İki adımla kontrol edin: 1500 liranın %4'ü 60 liradır ve $1500 + 60 = 1560$ lira eder.
:::

::: example ex:pch-train (Daha uzun bir tren)
Bir trenin her biri 25 m olan 8 vagonu var. Şirket treni %50 uzatıyor. Yeni trenin uzunluğu kaç metredir?

Eski trenin uzunluğu $8 \times 25 = 200$ m'dir. Değişim çarpanı 1.5'tir, bu yüzden yeni trenin uzunluğu $1.5 \times 200 = 300$ m'dir. Bu, 25 m'lik 4 vagon daha demektir.
:::

::: pitfall pit:pch-multiplier-p (Değişim çarpanı $\tfrac{p}{100}$ değildir)
Leo, 60'ı %15 artırmak istiyor ve $0.15 \times 60 = 9$ buluyor. Orada duruyor ve yeni değerin 9 olduğunu söylüyor. Oysa 9 artıştır, yeni değer değil. $0.15$ çarpanı, eklenen parçayı verir. $1.15$ çarpanı ise yeni değerin tamamını verir. Büyüklük kontrolü işe yarar: bir artıştan sonra yeni değer eski değerden büyük olmalıdır.
:::

::: check chk:pch-increase
1. 250'yi %12 artırın: iki adımda ve tek adımda.
2. %8, %40 ve %150 artışın değişim çarpanlarını yazın.
3. Bir okulda 640 öğrenci vardı ve bu sayı %5 arttı. Okulda şimdi kaç öğrenci var?
:::
