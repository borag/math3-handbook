---
title: "Bir ortalama için aralık"
source: content/S22-statistics/09-confidence-intervals/05-cfi-mean.md
source_hash: "fb813c9f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Aynı fikir, bir evren ortalaması $\mu$ için de bir aralık verir. Bölüm 8'e göre örneklem ortalaması $\bar{x}$'in merkezi $\mu$, standart hatası $\frac{\sigma}{\sqrt{n}}$'dir ve büyük $n$ için örnekleme dağılımı normale yakındır.

## Büyük örneklemler

@prop:cfi-level önermesini $T = \bar{x}$ ve $\operatorname{SE} = \frac{\sigma}{\sqrt{n}}$ ile uygulayalım: $\bar{x}$'in örnekleme dağılımı normal olduğunda $\bar{x} \pm z^{*}\frac{\sigma}{\sqrt{n}}$ aralığı $\mu$'yü $C$ olasılığıyla içerir. $\sigma$'yı bilmiyoruz, bu yüzden onun yerine örneklem standart sapması $s$'yi kullanırız.

::: definition def:cfi-mean-interval (Bir ortalama için aralık, büyük örneklemler)
Büyüklüğü $n$, ortalaması $\bar{x}$ ve örneklem standart sapması $s$ olan bir rastgele örneklem için, $\mu$'nün $C$ düzeyindeki güven aralığı şu iki sayı arasındaki aralıktır:
$$ \bar{x} - z^{*}\frac{s}{\sqrt{n}} \quad \text{ile} \quad \bar{x} + z^{*}\frac{s}{\sqrt{n}} . $$
:::

Örneklem büyük olduğunda düzey $C$'ye yakındır, çünkü o zaman $s$, $\sigma$'ya yakındır ve merkezî limit teoremi geçerlidir. Yaygın bir kural $n \ge 30$'dur. Evren çarpıksa daha büyük bir $n$ gerekir.

::: example ex:cfi-sleep (Uyku saatleri)
@ex:cfi-mean-margin örneğinde 64 öğrencinin $\bar{x} = 7.1$ saat ve $s = 1.2$ saat değerleri vardı. Standart hata 0.15 saattir. Bütün öğrencilerin ortalaması için %95'lik aralık $7.1 \pm 0.294$'tür, yani 6.81 ile 7.39 saat arasıdır.
:::

::: pitfall
Aralık, tek tek öğrencilerle ilgili değil, $\mu$ ortalamasıyla ilgilidir. Öğrencilerin %95'inin 6.81 ile 7.39 saat arasında uyuduğunu söylemez. $s = 1.2$ iken birçok öğrenci 6 saatten az ya da 8 saatten fazla uyur.
:::

## Küçük örneklemler ve Student'ın $t$ dağılımı

Küçük bir örneklemde $s$, $\sigma$'dan uzak olabilir. O zaman $z^{*}$ ile bulunan aralık fazla kısadır ve $\mu$'yü iddia edilenden daha seyrek içerir. 1908'de Student adıyla yazan William Gosset, normal bir evrenden alınan örneklemler için düzeltmeyi buldu.

::: remark rem:cfi-t (Student'ın t dağılımı)
$\bar{x}$ ve $s$, normal dağılımlı ve ortalaması $\mu$ olan bir evrenden alınan, büyüklüğü $n$ olan bir rastgele örneklemden gelsin. O zaman $t = \frac{\bar{x} - \mu}{s/\sqrt{n}}$ değerinin dağılımı yalnızca $n$'ye bağlıdır. Bu dağılım, **serbestlik derecesi** $n - 1$ olan **t dağılımı**dır. Eğrisi 0 merkezli bir çan biçimindedir, ortada normal eğriden daha alçaktır ve kuyrukları daha kalındır. $n$ büyüdükçe standart normal eğriye yaklaşır. Bu bilgileri ispatsız kullanırız.
:::

@fig:cfi-t içindeki resim, $t$ eğrilerini normal eğriyle karşılaştırır. $C$ düzeyi için kritik değer $t^{*}$, $t$ eğrisinin altında $-t^{*}$ ile $t^{*}$ arasındaki alanı $C$ yapan sayıdır. Tablo, $t$ eğrisinin formülünden sayısal integral ve ikiye bölme yöntemiyle hesaplandı.

::: figure fig:cfi-t {fig=s22-cfi-t width=1}
2 serbestlik dereceli $t$ eğrisi (sürekli çizgi, renkli), 9 serbestlik dereceli $t$ eğrisi (kesikli çizgi) ve standart normal eğri (siyah). Serbestlik derecesi ne kadar azsa kuyruklar o kadar kalındır.
:::

| Serbestlik derecesi | 4 | 9 | 19 | 29 | normal |
| --- | --- | --- | --- | --- | --- |
| %90 için $t^{*}$ | 2.132 | 1.833 | 1.729 | 1.699 | 1.645 |
| %95 için $t^{*}$ | 2.776 | 2.262 | 2.093 | 2.045 | 1.960 |
| %99 için $t^{*}$ | 4.604 | 3.250 | 2.861 | 2.756 | 2.576 |

Normale yakın bir evrenden alınan küçük bir örneklem için aralık, $n - 1$ serbestlik dereceli $\bar{x} \pm t^{*}\frac{s}{\sqrt{n}}$ aralığıdır. $n = 30$ için 2.045 değeri 1.960'a yakındır. Büyük örneklemlerin $z^{*}$ kullanabilmesinin nedeni budur.

::: example ex:cfi-bread (On ekmek)
Bir fırıncı bir günün 10 ekmeğini gram olarak tartıyor: 498, 503, 495, 507, 501, 492, 499, 505, 496, 504. Bu sayılar gerçek değildir, örnek için seçilmiştir. Ortalama $\bar{x} = 500.0$ g, örneklem standart sapması $s \approx 4.83$ g'dır. Standart hata $\frac{4.83}{\sqrt{10}} \approx 1.53$ g'dır. 9 serbestlik derecesiyle $t^{*} = 2.262$ olur ve %95'lik aralık $500.0 \pm 3.46$'dır, yani 496.5 ile 503.5 g arasıdır. $z^{*} = 1.96$ değeri daha kısa olan $500.0 \pm 2.99$ aralığını verirdi ve bu aralık verinin gösterdiğinden fazlasını iddia ederdi.
:::

::: check chk:cfi-mean
1. 100 büyüklüğünde bir örneklemde $\bar{x} = 40$ ve $s = 5$. $\mu$ için %95'lik güven aralığını bulun.
2. Normal bir evrenden alınan 5 değerden oluşan bir örneklemde $\bar{x} = 12$ ve $s = 2$. $t^{*}$ ile %95'lik aralığı bulun.
3. Aynı düzey için $t^{*}$ neden $z^{*}$ değerinden büyüktür?
:::
