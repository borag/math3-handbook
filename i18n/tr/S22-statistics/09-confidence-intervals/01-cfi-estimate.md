---
title: "Tahminler ve hata payları"
source: content/S22-statistics/09-confidence-intervals/01-cfi-estimate.md
source_hash: "41b0d025"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir istatistik bir parametreyi tahmin eder. $\hat{p}$ örneklem oranı $p$'yi, $\bar{x}$ örneklem ortalaması ise $\mu$'yü tahmin eder. Böyle tek bir sayıya nokta tahmini denir. Bölüm 8'e göre bu sayı neredeyse hiçbir zaman tam doğru değildir. İyi bir rapor, sayının gerçek değerden ne kadar uzak olabileceğini de söyler.

## Hata payı

::: definition def:cfi-margin (Hata payı)
Bir istatistiğin örnekleme dağılımı normal, merkezi parametre ve standart hatası $\operatorname{SE}$ olsun. %95 düzeyindeki **hata payı** $1.96\operatorname{SE}$'dir. Bir tahmin “tahmin $\pm$ hata payı” biçiminde bildirilir.
:::

@prop:sdi-95 uyarınca, bütün örneklemlerin %95'inde istatistik, parametreden en çok bir hata payı kadar uzaktadır. Yani hata payı, örneklemlerin nadir görülen %5'ini saymazsak, bir örneklemde şansın yapabileceği hatanın büyüklüğünü ölçer.

::: example ex:cfi-poll-margin (1000 kişilik bir anket)
Bir anket rastgele seçilen 1000 seçmene soru soruyor ve $\hat{p} = 0.52$ buluyor. Bölüm 8'e göre $\operatorname{SE}(\hat{p}) = \sqrt{\frac{p(1 - p)}{n}}$. $p$'yi bilmiyoruz, bu yüzden onun yerine $\hat{p}$'yi koyarız:
$$ \sqrt{\frac{0.52 \cdot 0.48}{1000}} \approx 0.0158 , \qquad 1.96 \cdot 0.0158 \approx 0.031 . $$
Rapor şöyledir: “%52 $\pm$ 3.1 yüzde puan”.
:::

$p$ yerine $\hat{p}$ konularak bulunan standart hataya tahminî standart hata denir. Büyük örneklemlerde ikisi birbirine yakındır, çünkü $\hat{p}$, $p$'ye yakındır. Örneğin $p = 0.5$ ve $n = 1000$ için $\hat{p} = 0.52$ değeri 0.0158 verir, gerçek değer de 0.0158'dir.

## Yanlılığı olmayan tahminler

İyi bir tahmin ortalamada doğrudur. Bölüm 8 bunu iki istatistik için ispatladı: $E(\hat{p}) = p$ ve $E(\bar{x}) = \mu$.

::: definition def:cfi-unbiased (Yansız tahmin)
İncelenen türden her evren için $E(T) = \theta$ ise $T$ istatistiğine $\theta$ parametresinin **yansız tahmin**i denir. Aksi hâlde $E(T) - \theta$ farkı, $T$'nin yanlılığıdır.
:::

Demek ki $\hat{p}$ ve $\bar{x}$ yansızdır. Bölüm 3, örneklem standart sapması $s$'yi $n$ ile değil $n - 1$ ile bölerek hesaplar. Nedeni bir sonraki teoremdir.

::: theorem thm:cfi-variance-unbiased (n - 1 böleni)
Ortalaması $\mu$, standart sapması $\sigma$ olan bir evrenden yerine koyarak seçilen rastgele bir örneklemin değerleri $X_1, \ldots, X_n$ ($n \ge 2$) olsun ve $\bar{x}$ bunların ortalaması olsun. O zaman şu eşitlik geçerlidir:
$$ E\left(\frac{(X_1 - \bar{x})^2 + \cdots + (X_n - \bar{x})^2}{n - 1}\right) = \sigma^2 . $$
Yani $s^2$, $\sigma^2$'nin yansız tahminidir.
:::

::: proof
$X_i - \mu = (X_i - \bar{x}) + (\bar{x} - \mu)$ yazın ve karesini alın:
$$ \sum_i (X_i - \mu)^2 = \sum_i (X_i - \bar{x})^2 + 2(\bar{x} - \mu)\sum_i (X_i - \bar{x}) + n(\bar{x} - \mu)^2 . $$
Ortadaki toplam $\sum_i X_i - n\bar{x} = 0$'dır. Böylece $\sum_i (X_i - \bar{x})^2 = \sum_i (X_i - \mu)^2 - n(\bar{x} - \mu)^2$ olur. @prop:sdi-one-draw uyarınca her $(X_i - \mu)^2$'nin beklenen değeri $\sigma^2$'dir ve @thm:sdi-mean uyarınca $E\big((\bar{x} - \mu)^2\big) = \operatorname{Var}(\bar{x}) = \frac{\sigma^2}{n}$'dir. Beklenen değerin doğrusallığından $E\left(\sum_i (X_i - \bar{x})^2\right) = n\sigma^2 - \sigma^2 = (n - 1)\sigma^2$ bulunur. $n - 1$'e bölün.
:::

Bir örneklemdeki değerler kendi ortalamaları $\bar{x}$'e, $\mu$'ye olduğundan daha yakındır. Bu yüzden $\bar{x}$ çevresindeki kareler toplamı ortalamada fazla küçük çıkar. $n - 1$ böleni bunu tam olarak düzeltir.

::: example ex:cfi-two-values (Küçük bir kontrol)
Bir evrenin iki üyesi var ve değerleri 0 ile 2. O zaman $\mu = 1$ ve $\sigma^2 = 1$ olur. Yerine koyarak seçilen 2 büyüklüğünde bir örneklem $(0, 0)$, $(0, 2)$, $(2, 0)$ ya da $(2, 2)$'dir ve her birinin olasılığı $\frac14$'tür. $s^2$ değerleri 0, 2, 2 ve 0'dır, ortalamaları 1'dir. 1 yerine 2 ile bölseydik 0, 1, 1 ve 0 bulurduk, ortalamaları 0.5 olurdu. $s$ değerleri 0, $\sqrt2$, $\sqrt2$ ve 0'dır, ortalamaları $\frac{\sqrt2}{2} \approx 0.71$ olup $\sigma = 1$'den küçüktür.
:::

Son satır, $s^2$ ifadesi $\sigma^2$ için yansız olsa da $s$'nin kendisinin $\sigma$ için yansız olmadığını gösterir. Büyük örneklemlerde $s$'nin yanlılığı küçüktür.

## Hata payının kapsadığı şey

Hata payı tek bir hata türünü sayar: rastgele bir örneklemin şans hatasını. Yanlılığı saymaz. Bir anket yalnızca evinde telefonu olanlara soruluyorsa ya da insanların yarısı cevap vermiyorsa, örneklem evrenden hiçbir formülün göremeyeceği biçimde uzak olabilir. Bölüm 1 bu kusurları anlatır: [[selection-bias|seçim yanlılığı]] ve [[nonresponse-bias|yanıtsızlık yanlılığı]].

::: pitfall
“$\pm 3$ puan” bildiren bir anket, gerçek değere 3 puandan daha yakın olduğunu vaat etmez. Bu vaat yalnızca rastgele bir örneklem için geçerlidir ve o zaman bile bütün örneklemlerin yalnızca yaklaşık %95'inde doğrudur. 100 000 kişilik yanlı bir anketin hata payı çok küçüktür ve yine de gerçek değerden uzak olabilir.
:::

::: example ex:cfi-mean-margin (Uyku saatleri)
Hayalî bir ankette rastgele seçilen 64 öğrenci uyku saatlerini bildiriyor. Ortalama $\bar{x} = 7.1$ saat, örneklem standart sapması $s = 1.2$ saattir. $\bar{x}$'in tahminî standart hatası $\frac{1.2}{\sqrt{64}} = 0.15$ saattir, bu yüzden hata payı $1.96 \cdot 0.15 \approx 0.29$ saattir. Rapor şöyledir: “7.1 saat $\pm$ 0.29 saat”.
:::

::: check chk:cfi-estimate
1. Rastgele seçilen 400 kişilik bir anket, bunların %25'inin bisikleti olduğunu buluyor. Hata payını bulun.
2. 1000 kişilik bir anket yalnızca öğlen vakti bir şehir merkezinin sokaklarında yapılıyor. Anket 3 puanlık bir hata payı bildiriyor. Hata payı neyi kapsamaz?
3. 100 değerden oluşan bir örneklemde $\bar{x} = 52$ ve $s = 10$. $\bar{x}$'in hata payını bulun.
:::
