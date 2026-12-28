---
title: Çözümler
source: content/S22-statistics/09-confidence-intervals/solutions.md
source_hash: "52bc83f1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:cfi-estimate
1. $1.96\sqrt{\frac{0.25 \cdot 0.75}{400}} \approx 1.96 \cdot 0.0217 \approx 0.042$, yani yaklaşık 4.2 yüzde puan.
2. Hata payı, örneklemin yanlılığını kapsamaz: öğle vakti şehir merkezindeki insanlar, bütün insanlardan alınmış rastgele bir örneklem değildir. Hata payı yalnızca rastgele bir örneklemin şans hatasını kapsar.
3. $1.96 \cdot \frac{10}{\sqrt{100}} = 1.96$.
:::

::: answer chk:cfi-proportion
1. Hata payı $1.96\sqrt{\frac{0.6 \cdot 0.4}{500}} \approx 0.043$'tür, bu yüzden aralık 0.557 ile 0.643 arasındadır.
2. $\hat{p}$ merkezdir, $\frac{0.42 + 0.48}{2} = 0.45$, hata payı da uzunluğun yarısıdır, 0.03.
3. Evet. Örneklemde $500 \cdot 0.6 = 300$ başarı ve 200 başarısızlık vardır, ikisi de en az 10'dur.
:::

::: answer chk:cfi-meaning
1. Her biri 0.10 olasılıkla parametreyi içermez, bu yüzden bunlardan yaklaşık $200 \cdot 0.10 = 20$ tanesi parametreyi içermez.
2. “%95 güvenle, $p$ değeri 0.30 ile 0.38 arasındadır.” Bu, yöntemin bütün örneklemlerin %95'i için doğru bir aralık verdiği anlamına gelir. Aralık sabittir, bu yüzden $p$'yi ya içerir ya da içermez.
3. $\operatorname{SE} \approx \sqrt{\frac{0.25}{400}} = 0.025$ ve $2.576 \cdot 0.025 \approx 0.064$. Aralık 0.436 ile 0.564 arasındadır.
:::

::: answer chk:cfi-difference
1. Standart hata $\sqrt{\frac{0.30 \cdot 0.70}{400} + \frac{0.20 \cdot 0.80}{400}} \approx 0.0304$'tür ve hata payı $1.96 \cdot 0.0304 \approx 0.060$'tır. Aralık $0.10 \pm 0.060$, yani 0.040 ile 0.160 arasındadır.
2. Hayır. Aralıktaki bütün değerler pozitiftir, bu yüzden veriler kızların daha büyük bir oranının bir çalgı çaldığını gösterir.
3. Standart hatalar değil, varyanslar toplanır. Standart hata, varyansların toplamının kareköküdür ve $a, b > 0$ için $\sqrt{a^2 + b^2} < a + b$'dir.
:::

::: answer chk:cfi-size
1. $\left(\frac{1.96}{0.04}\right)^2 = 2401$, yani $n = 2401$.
2. $1.96 \cdot \sqrt{\frac{0.25}{2401}} = \frac{1.96}{2 \cdot 49} = 0.02$, yani 2 puan.
3. $0.3 \cdot 0.7 = 0.21 < 0.25$.
:::

::: answer chk:cfi-mean
1. $\operatorname{SE} = \frac{5}{10} = 0.5$ ve aralık $40 \pm 0.98$, yani 39.02 ile 40.98 arasındadır.
2. 4 serbestlik derecesi için $t^{*} = 2.776$'dır. Hata payı $2.776 \cdot \frac{2}{\sqrt5} \approx 2.48$'dir, bu yüzden aralık 9.52 ile 14.48 arasındadır.
3. Küçük bir örneklemde $s$, $\sigma$'dan çok daha küçük olabilir. $t$ eğrisinin kuyrukları bunu hesaba katmak için daha kalındır, bu yüzden ortadaki $C$ alanı için daha büyük bir sınır gerekir.
:::

## Alıştırmalar

::: solution exr:cfi-margin
Tahminî standart hata $\sqrt{\frac{0.3 \cdot 0.7}{200}} \approx 0.032$'dir. Hata payı $1.96 \cdot 0.032 \approx 0.064$'tür. Aralık 0.236 ile 0.364 arasındadır.
:::

::: solution exr:cfi-read
Aralık 0.37 ile 0.45 arasındadır ve $\hat{p} = 0.41$'dir.
:::

::: solution exr:cfi-levels
$\operatorname{SE} = \sqrt{\frac{0.64 \cdot 0.36}{900}} = \frac{0.48}{30} = 0.016$. %90 için: $1.645 \cdot 0.016 \approx 0.026$. %99 için: $2.576 \cdot 0.016 \approx 0.041$.
:::

::: solution exr:cfi-mean-large
$\operatorname{SE} = \frac{15}{15} = 1$ g, bu yüzden aralık $1003 \pm 1.96$, yani 1001.04 ile 1004.96 g arasındadır.
:::

::: solution exr:cfi-size-4
$\left(\frac{1.96}{0.08}\right)^2 = 600.25$, yani $n = 601$.
:::

::: solution exr:cfi-t-small
9 serbestlik derecesi için $t^{*} = 2.262$'dir. Hata payı $2.262 \cdot \frac{3}{\sqrt{10}} \approx 2.15$'tir, bu yüzden aralık 17.85 ile 22.15 arasındadır.
:::

::: solution exr:cfi-true-false
(a) Yanlış. Aralık, bütün seçmenlerin oranı hakkındadır ve hesaplandıktan sonra şans taşımaz. (b) Doğru. (c) Yanlış. Bir sonraki anket bu aralığın değil, $p$'nin çevresinde değişir. (d) Yanlış. Aralık, 0.51 gibi 0.5'in üstündeki değerleri içerir, bu yüzden bunu göstermez.
:::

::: solution exr:cfi-90-size
$\left(\frac{1.645}{0.06}\right)^2 \approx 751.7$, yani $n = 752$. Bu, %95 için gerekenden 316 kişi azdır.
:::

::: solution exr:cfi-halve
Hata payını yarıya indirmek için dört kat büyük bir örneklem gerekir: 2 puan için 2400 kişi, 1 puan için 9600 kişi.
:::

::: solution exr:cfi-small-t
19 serbestlik derecesi için $t^{*} = 2.093$'tür ve hata payı $2.093 \cdot \frac{6}{\sqrt{20}} \approx 2.81$'dir: 49.19 ile 54.81 dakika arasında. $z^{*}$ ile hata payı yaklaşık 2.63 olur. $t$ aralığını bildirin: 20 koşucuyla $s$, $\sigma$'nın güvenilir bir değeri değildir ve $z$ aralığı gereğinden fazla iddia eder.
:::

::: solution exr:cfi-mean-size
$\sqrt{n} \ge \frac{1.96 \cdot 12}{2} = 11.76$, yani $n \ge 138.3$ ve çalışma 139 yetişkini ölçmelidir.
:::

::: solution exr:cfi-count-misses
Örneklemler bağımsızdır, bu yüzden olasılık $0.95^{20} \approx 0.358$'dir. Böyle sınıfların yaklaşık %64'ünde en az bir aralık parametreyi içermez.
:::

::: solution exr:cfi-bias
Oy veren okurlar kendilerini seçmiştir, bu yüzden hiçbir evrenin rastgele örneklemi değildirler. Hata payı yalnızca rastgele bir örneklemin şans hatasını ölçer. Kendiliğinden seçilmiş bir örneklemin yanlılığı 0.8 puandan çok daha büyük olabilir ve hiçbir formül bunu ölçmez.
:::

::: solution exr:cfi-unbiased-small
Burada $\mu = 3$ ve $\sigma^2 = \frac{4 + 0 + 4}{3} = \frac83$'tür. Büyüklüğü 2 olan bir $(a, b)$ örneklemi için $s^2 = \frac{(a - b)^2}{2}$'dir. $(1, 1)$, $(3, 3)$, $(5, 5)$ örneklemleri 0 verir. $a$ ve $b$'nin 2 farklı olduğu dört örneklem 2 verir. $(1, 5)$ ve $(5, 1)$ örneklemleri 8 verir. Ortalama $\frac{4 \cdot 2 + 2 \cdot 8}{9} = \frac{24}{9} = \frac83$'tür.
:::

::: solution exr:cfi-spreadsheet-99
Yalnızca CX1 hücresi değişir: 1.96 yerine 2.576 (hücrede 1,96 yerine 2,576) yazın. Aralıkların yaklaşık %99'u 0.4'ü içermelidir, hata payı $\hat{p}$'yi kullandığı için biraz daha azı.
:::

::: solution exr:cfi-diff-hospital
Oranlar $\hat{p}_A = \frac{30}{200} = 0.15$ ve $\hat{p}_B = \frac{33}{300} = 0.11$'dir. Farkın standart hatası $\sqrt{\frac{0.15 \cdot 0.85}{200} + \frac{0.11 \cdot 0.89}{300}} \approx 0.0310$'dur ve hata payı $1.96 \cdot 0.0310 \approx 0.061$'dir. Aralık $0.04 \pm 0.061$, yani $-0.021$ ile 0.101 arasındadır. Aralık 0'ı içerir, bu yüzden veriler bir fark göstermez.
:::

::: hint exr:cfi-divisor-n
$v = \frac{n - 1}{n}s^2$, bu yüzden $E(v) = \frac{n - 1}{n}\sigma^2$'dir ve yanlılık $-\frac{\sigma^2}{n}$'dir. $n$ büyüdükçe 0'a gider.
:::

::: hint exr:cfi-quarter-check
$(2p - 1)^2 = 4p^2 - 4p + 1 = 1 - 4p(1 - p)$. Sonra $\sqrt{\hat{p}(1 - \hat{p})} \le \frac12$ olur ve $1.96 \cdot \frac12 = 0.98$'dir.
:::

::: hint exr:cfi-length
Aralık $\hat{p} - m$ değerinden $\hat{p} + m$ değerine kadar gider, bu yüzden uzunluğu $2m$'dir. Sonra $\sqrt{4n} = 2\sqrt{n}$ eşitliğini kullanın.
:::

::: hint exr:cfi-both
Olasılık $0.95 \cdot 0.95 = 0.9025$'tir. 0.95 olasılık için her düzey $C$, $C^2 = 0.95$ koşulunu sağlamalıdır, yani $C = \sqrt{0.95} \approx 0.975$.
:::

::: hint exr:cfi-zero
$\hat{p}(1 - \hat{p}) = 0$, bu yüzden hata payı 0'dır ve aralık yalnızca 0 noktasından oluşur. Yalnızca 20 çekilişten sonra %95 güvenle $p = 0$ olduğunu iddia eder. 10 başarı ve 10 başarısızlık kuralı burada tutmaz: örneklemde hiç başarı yoktur.
:::

::: hint exr:cfi-overlap
$d = |\hat{p}_1 - \hat{p}_2|$ olsun. $d > m_1 + m_2$ olduğunda aralıklar üst üste binmez. Farkın hata payı $\sqrt{m_1^2 + m_2^2}$'dir. $\sqrt{m_1^2 + m_2^2} \le m_1 + m_2$ olduğunu göstermek için iki tarafın karesini alın.
:::
