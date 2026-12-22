---
title: Alıştırmalar
source: content/S22-statistics/09-confidence-intervals/exercises.md
source_hash: "94fe64e6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:cfi-margin {level=1}
Bir fabrikadan rastgele seçilen 200 telefonun %30'unda çizik var. Çizikli telefonların tüm telefonlar içindeki oranı için tahminî standart hatayı, %95 hata payını ve %95 güven aralığını bulun.
:::

::: exercise exr:cfi-read {level=1}
Bir rapor şöyle diyor: “Öğrencilerin %41'i okula yürüyerek gidiyor, hata payı %95 düzeyinde 4 puan.” %95 güven aralığını ve $\hat{p}$ değerini verin.
:::

::: exercise exr:cfi-levels {level=1}
900 kişilik bir ankette $\hat{p} = 0.64$ bulunuyor. %90 ve %99 düzeylerinde hata paylarını bulun.
:::

::: exercise exr:cfi-mean-large {level=1}
Rastgele seçilen 225 un torbasının kütle ortalaması 1003 g, standart sapması 15 g'dır. Tüm torbaların ortalama kütlesi için %95 güven aralığını bulun.
:::

::: exercise exr:cfi-size-4 {level=1}
Her $p$ için %95 hata payının en çok 4 puan olması isteniyorsa bir ankette kaç kişiye soru sorulmalıdır?
:::

::: exercise exr:cfi-t-small {level=1}
Normal dağılımlı bir evrenden alınan 10 değerden oluşan bir örneklemde $\bar{x} = 20$ ve $s = 3$ bulunuyor. $\mu$ için %95 güven aralığını $t^{*}$ ile bulun.
:::

::: exercise exr:cfi-true-false {level=2}
Bir yasayı destekleyen tüm seçmenlerin oranı için %95 güven aralığı 0.46 ile 0.52 arasındadır. Her cümlenin doğru olup olmadığını söyleyin ve yanlış olanları düzeltin. (a) Seçmenlerin %95'i yasayı %46 ile %52 arasında bir olasılıkla destekler. (b) Yöntem, tüm örneklemlerin %95'i için gerçek oranı içeren bir aralık verir. (c) Bir sonraki anketin 0.46 ile 0.52 arasında bir değer verme olasılığı %95'tir. (d) Aralık, seçmenlerin yarısından azının yasayı desteklediğini gösterir.
:::

::: exercise exr:cfi-90-size {level=2}
%90 hata payının en çok 3 puan olması için bir ankette kaç kişiye soru sorulmalıdır? %95 için gereken 1068 kişiyle karşılaştırın.
:::

::: exercise exr:cfi-halve {level=2}
600 kişilik bir anket 4 puanlık hata payı veriyor. Kaç kişilik bir anket 2 puanlık hata payı verir? 1 puanlık hata payı için kaç kişi gerekir?
:::

::: exercise exr:cfi-small-t {level=2}
20 koşucudan oluşan bir örneklemde ortalama süre 52 dakika ve $s = 6$ dakikadır. Ortalama süre için %95'lik aralığı $t^{*}$ ile ve $z^{*}$ ile bulun. Hangi aralığı bildirmelisiniz ve neden?
:::

::: exercise exr:cfi-mean-size {level=2}
Yetişkinlerin boy uzunluklarının standart sapması yaklaşık 12 cm'dir. Ortalama boy için %95 hata payının 2 cm olması isteniyorsa bir çalışmada kaç yetişkinin boyu ölçülmelidir? $\frac{1.96\sigma}{\sqrt{n}} \le 2$ eşitsizliğini kullanın.
:::

::: exercise exr:cfi-count-misses {level=2}
Yirmi öğrencinin her biri kendi rastgele örnekleminden %95'lik bir aralık hesaplıyor. Yirmi aralığın hepsinin $p$'yi içermesi olasılığını bulun. $0.95^{20} \approx 0.358$ değerini kullanın.
:::

::: exercise exr:cfi-bias {level=2}
Bir web sitesi okurlarından bir soruya oy vermelerini istiyor ve 12 000 okur cevap veriyor. Okurların %70'i evet diyor. Site, hata payını 0.8 puan olarak bildiriyor. Burada hata payının neden neredeyse hiçbir şey söylemediğini açıklayın.
:::

::: exercise exr:cfi-unbiased-small {level=2}
Bir evrenin değerleri 1, 3 ve 5 olan üç üyesi var. Yerine koyarak çekilen 2 büyüklüğündeki 9 örneklemi listeleyin, her biri için $s^2$ değerini hesaplayın ve $s^2$'nin dokuz değerinin ortalamasının $\sigma^2$ olduğunu kontrol edin.
:::

::: exercise exr:cfi-spreadsheet-99 {level=2}
Kısım 3'teki hesap tablosunu %99'luk aralıkları hesaplayacak biçimde değiştirin. Hangi hücre değişir ve doğru aralıkların oranının yaklaşık ne olmasını beklersiniz?
:::

::: exercise exr:cfi-diff-hospital {level=2}
A hastanesinin rastgele seçilen 200 hastasından 30'unda bir ilacın yan etkisi görülüyor. B hastanesinin bağımsız olarak seçilen 300 hastasından 33'ünde görülüyor. $p_A - p_B$ için %95 güven aralığını bulun. Veriler hastaneler arasında bir fark gösteriyor mu?
:::

::: exercise exr:cfi-divisor-n {level=3}
Böleni $n$ olan $v = \frac{1}{n}\sum_i (X_i - \bar{x})^2$ ifadesini alın. @thm:cfi-variance-unbiased teoremini kullanarak $E(v)$ değerini ve $v$'nin $\sigma^2$ için bir tahmin olarak yanlılığını bulun. $n$ büyüdükçe yanlılığa ne olur?
:::

::: exercise exr:cfi-quarter-check {level=3}
Lemmayı kullanmadan $(2p - 1)^2 \ge 0$ eşitsizliğinden $4p(1 - p) \le 1$ olduğunu gösterin. Sonra $1.96\sqrt{\frac{\hat{p}(1 - \hat{p})}{n}}$ hata payının en çok $\frac{0.98}{\sqrt{n}}$ olduğunu gösterin.
:::

::: exercise exr:cfi-length {level=3}
Bir oran için %95'lik aralığın uzunluğunun $3.92\sqrt{\frac{\hat{p}(1 - \hat{p})}{n}}$ olduğunu ve sabit bir $\hat{p}$ için örneklemi dört katına çıkarmanın uzunluğu yarıya indirdiğini ispatlayın.
:::

::: exercise exr:cfi-both {level=3}
İki bağımsız çalışmanın her biri, iki farklı parametre için %95'lik bir aralık hesaplıyor. İki aralığın da doğru olması olasılığını bulun. İkisinin de doğru olması olasılığının 0.95 olması için her aralığın düzeyi ne kadar yüksek olmalıdır?
:::

::: exercise exr:cfi-zero {level=3}
20 büyüklüğünde bir örneklemde hiçbir üye bu özelliğe sahip değil, yani $\hat{p} = 0$. @def:cfi-proportion-interval tanımı hangi aralığı verir? Bu aralığın neden işe yaramadığını ve bölümün hangi kuralının bu konuda uyardığını açıklayın.
:::

::: exercise exr:cfi-overlap {level=3}
İki bağımsız örneklem $\hat{p}_1 \pm m_1$ ve $\hat{p}_2 \pm m_2$ %95'lik aralıklarını veriyor. İki aralık üst üste binmiyorsa, @def:cfi-difference-interval tanımındaki $p_1 - p_2$ için %95'lik aralığın 0'ı içermediğini ispatlayın. Karşıtının yanlış olduğunu göstermek için @fig:cfi-two içindeki resmi kullanın.
:::

::: exercise exr:cfi-wilson {level=4 source=wilson1927}
Standart hatanın içine $\hat{p}$ koymak yerine $p$'yi tutun. $|\hat{p} - p| \le 1.96\sqrt{\frac{p(1 - p)}{n}}$ eşitsizliğini sağlayan 0 ile 1 arasındaki tüm $p$ değerlerinin kümesinin bir aralık olduğunu ispatlayın ve uçlarını $p$ cinsinden ikinci dereceden bir eşitsizliği çözerek bulun. $\hat{p} = 0$ ve $n = 20$ için aralığı hesaplayın ve @exr:cfi-zero alıştırmasıyla karşılaştırın.
:::

::: exercise exr:cfi-gosset {level=4 source=student1908}
Bir bilgisayarla, $\mu = 0$ ve $\sigma = 1$ olan normal bir evrenden 5 büyüklüğünde 10 000 örneklem simüle edin. Her örneklem için $\bar{x}$ ve $s$ değerlerini hesaplayın; $\bar{x} \pm 1.96\frac{s}{\sqrt5}$ aralığının 0'ı içerip içermediğini ve $\bar{x} \pm 2.776\frac{s}{\sqrt5}$ aralığının 0'ı içerip içermediğini kontrol edin. Hangi oranları buluyorsunuz? Sonucu açıklayın.
:::

## Konuşalım

1. “%95 güvenle, $p$ değeri 0.489 ile 0.551 arasındadır” cümlesinin ne anlama geldiğini bir arkadaşınıza kendi sözlerinizle açıklayın. @fig:cfi-fifty içindeki elli aralığı kullanın.
2. 20 000 kişilik bir kasaba ile 80 milyonluk bir ülke, aynı hata payı için aynı büyüklükte örneklem ister. Bu neden doğrudur ve insanlar bunu neden garip bulur?
3. Proje. Bir gazetede ya da bir anket şirketinin web sitesinde, örneklem büyüklüğü ve hata payı verilmiş yayımlanmış bir anket bulun. Hata payını bu bölümün formülüyle kontrol edin. Sonra seçimin sonucunu ya da sonraki resmî sayımı bulun ve aralığın bu sonucu içerip içermediğine bakın.
