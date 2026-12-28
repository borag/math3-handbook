---
title: "Tahmin"
source: content/S22-statistics/07-least-squares-line/05-lsl-predict.md
source_hash: "d0ac86a7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

En küçük kareler doğrusu, $x$'ten $y$'yi tahmin etmek için kuruldu. Bu kısımda onu iyi kullanmanın yolunu anlatıyoruz: verinin aralığı içinde, tek tek durumlar için değil ortalamalar için ve doğru yönde.

## Verinin içinde tahmin

Yeni bir $x$ değeri için $y$'yi tahmin etmek üzere $x$'i doğrunun içine koyarız: $\hat{y} = a + bx$. Tahmin bir ortalamadır, bir garanti değildir. 30 derecelik bir gün için içecek doğrusu 150 içecek tahmin eder. Verideki günlerde gerçek satışlar, tipik bir durumda doğrunun $\sigma_e = 7.2$ içecek kadar altında ya da üstünde kalmıştır. Bu yüzden dükkân sahibi yaklaşık 150 içecek bekleyebilir; gerçek sayı 7 kadar eksik ya da fazla olabilir.

Doğru, geldiği veriyi anlatır. Bir dükkândan, bir okuldan ya da bir yıldan çıkan doğru başka birinde geçerli olmayabilir. Dükkân sahibi doğruyu aynı dükkân için gelecek yaz kullanabilir. Başka bir kasabadaki dükkân hakkında ise pek az şey söyler.

## Verinin dışında

::: definition def:lsl-extrapolation (Ekstrapolasyon)
Bir doğruyla, verinin $x$ değerlerinin aralığı dışında kalan bir $x$ değeri için yapılan tahmine **ekstrapolasyon** denir.
:::

Veriler, kendi aralıklarının dışında ilişkinin biçimi hakkında hiçbir şey söylemez. 22 ile 35 derece arasında iyi uyan bir doğru, başka sıcaklıklarda kıvrılabilir, durabilir ya da dönebilir.

::: example ex:lsl-cold (Soğuk bir gün)
İçecek doğrusu $y = -67.2 + 7.25x$'tir. 0 derecelik bir gün için $-67$ içecek tahmin eder ve bu imkânsızdır. 45 derece için 259 içecek tahmin eder, ama böyle bir günde dükkânın içeceği bitebilir ya da dükkân kapanabilir. @fig:lsl-extrapolate doğruyu verinin içinde ve dışında gösteriyor.
:::

::: figure fig:lsl-extrapolate {fig=s22-lsl-extrapolate width=0.6}
İçecek doğrusu, verinin olduğu 22 ile 35 derece arasında kesiksiz çizgiyle, dışında kesikli çizgiyle gösterilmiştir. 0 derecede $-67$ içecek tahmin eder.
:::

::: pitfall pit:lsl-time (Zaman boyunca doğrular)
2 ile 10 yaş arasındaki bir çocuğun boylarından geçen doğru yılda yaklaşık 6 cm yükselir. 40 yaş için 3 metreden uzun bir boy tahmin eder. Zamana bağlı eğilimler, ekstrapolasyon hatalarının sık görülen bir kaynağıdır, çünkü büyüme yavaşlar, fiyatlar sıçrar ve alışkanlıklar değişir.
:::

## İkinci doğru

Şimdiye kadar $x$'ten $y$'yi tahmin ettik. $y$'den $x$'i tahmin etmek için rolleri değiştiririz. Korelasyon değişmez (@prop:crr-swap), bu yüzden @thm:lsl-line gereğince $x$'i tahmin etmek için en iyi doğru şudur:
$$ \hat{x} = \bar{x} + r \frac{\sigma_x}{\sigma_y} (y - \bar{y}) . $$
Bu doğru da ortalamalar noktasından geçer. Ama farklı bir doğrudur, çünkü düşey artıkları değil, yatay artıkları küçük yapar.

::: proposition prop:lsl-two-lines (İki doğru)
$0 < |r| < 1$ olsun. $x$ yatay, $y$ düşey olan düzlemde, $x$'ten $y$'yi tahmin eden doğrunun eğimi $r \frac{\sigma_y}{\sigma_x}$, $y$'den $x$'i tahmin eden doğrunun eğimi $\frac{1}{r} \frac{\sigma_y}{\sigma_x}$'tir. İki doğru ortalamalar noktasında kesişir ve başka hiçbir yerde kesişmez.
:::

::: proof
İlk eğim @thm:lsl-line teoreminden gelir. İkinci doğru için $x = \bar{x} + r \frac{\sigma_x}{\sigma_y}(y - \bar{y})$ denklemini $y$ için çözelim: $y = \bar{y} + \frac{1}{r} \frac{\sigma_y}{\sigma_x} (x - \bar{x})$. İki doğru da $(\bar{x}, \bar{y})$ noktasından geçer. Eğimlerin oranı $r^2 \ne 1$ olduğundan eğimler farklıdır ve eğimleri farklı iki doğru yalnızca bir noktada kesişir.
:::

@fig:lsl-two-lines, @ex:lsl-tests örneğindeki sınavlar için iki doğruyu gösteriyor.

::: figure fig:lsl-two-lines {fig=s22-lsl-two-lines width=0.6}
@ex:lsl-tests örneğindeki iki sınav. Kesiksiz doğru, ikinci sınavı birinciden tahmin eder ve eğimi 0.61'dir. Kesikli doğru birinci sınavı ikinciden tahmin eder; bu grafikte eğimi 1.68'dir. İkisi ortalamalar noktasında kesişir.
:::

::: example ex:lsl-backwards (Birinci sınavı tahmin etmek)
İki sınav için ikinci sınavın doğrusu $\hat{y} = 23.3 + 0.614x$, birinci sınavın doğrusu $\hat{x} = 24.0 + 0.596y$'dir. Bir öğrenci ikinci sınavda 70 puan almıştır. İkinci doğru, birinci sınavda $24.0 + 0.596 \cdot 70 = 65.7$ puan tahmin eder. Bunun yerine ilk doğruyu $x$ için çözersek $\frac{70 - 23.3}{0.614} = 76.1$ buluruz ve bu, regresyon etkisini yok sayar.
:::

::: pitfall pit:lsl-invert (Doğruyu tersine çözmeyin)
$x$'ten $y$'yi tahmin eden doğru, $y$'den $x$'i tahmin etmez. Onu $x$ için çözmek, yatık doğruyu yanlış yönde kullanmak demektir ve tahmin, $x$'in ortalamasından çok uzağa düşer. İkinci doğruyu kullanın.
:::

## Tek bir nokta doğruyu oynatabilir

En küçük kareler doğrusu $r$ ile aynı toplamları kullanır, bu yüzden @sec:crr-limits kısmındaki uzak noktalar doğruyu da oynatır. @fig:crr-anscombe içindeki IV. kümede tek bir nokta eğimin tamamını belirler. $\bar{x}$'ten uzak bir nokta doğruyu en çok çeker, çünkü büyük bir kaldıraç etkisi vardır: onun $y$ değerinin $d$ kadar değişmesi eğimi $\frac{d (x_i - \bar{x})}{n\sigma_x^2}$ kadar değiştirir. Doğruyu böyle bir noktayla ve onsuz bildirin.

::: remark rem:lsl-more
Gerçek çalışmalar çoğu zaman birden çok açıklayıcı değişken kullanır; örneğin içecekler için sıcaklık ve haftanın günü gibi. En küçük kareler fikri aynıdır ve A1 bunu matrislerle çözer. S22 tek bir açıklayıcı değişkenle kalır.
:::

::: check chk:lsl-predict
İçecek doğrusu, 22 ile 35 derece arasındaki günlerden çıkan $y = -67.2 + 7.25x$'tir. (a) 26 derece için satışları tahmin edin. (b) 15 derece için yapılan bir tahmin güvenli midir? Neden? (c) Dükkân sahibi 180 içeceğin hangi sıcaklığa karşılık geldiğini öğrenmek istiyor. Hangi doğruyu kullanmalıdır?
:::
