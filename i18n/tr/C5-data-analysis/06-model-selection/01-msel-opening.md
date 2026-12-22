---
title: "En iyi uyum en iyi model değildir"
source: content/C5-data-analysis/06-model-selection/01-msel-opening.md
source_hash: "b98ddb5a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir model yeni veri içindir. Bu kısım eğitim verisi üzerindeki hatayı ve yeni veri üzerindeki hatayı tanımlar ve ikisinin birbirinden ne kadar uzak olabileceğini gösterir.

## Eğitim otomobilleri ve test otomobilleri

Bölüm 2'nin 392 eksiksiz otomobilini alır ve SplitMix64 üretecinden, 7 tohumuyla, dosyadaki sırayla her otomobil için bir düzgün dağılımlı sayı çekeriz. Sayıları en küçük olan 50 otomobil eğitim otomobilleri, öteki 342 otomobil test otomobilleridir. @sec:linm-basis kısmındaki gibi, beygir gücü $t = (2\,\text{hp} - 276)/184$ ile $[-1, 1]$ üzerine götürülür ve $d$ dereceli uyum, $1, t, \dots, t^d$ sütunları üzerinde en küçük karelerdir.

Eğitim otomobillerinin beygir gücü 46 ile 200 arasındadır. On test otomobilinin 200'den çok beygir gücü vardır; bu yüzden test kümesi, eğitim verisinin aralığının dışında da öngörü ister.

::: definition def:msel-training-error (Eğitim hatası)
$(x_1, y_1), \dots, (x_n, y_n)$ eğitim verisi, $\hat f$ de ona uydurulan fonksiyon olsun. Karesel kayıpla, $\hat f$'nin **eğitim hatası** (training error) şudur:
$$ \overline{\operatorname{err}} = \frac{1}{n} \sum_{i=1}^n \big(y_i - \hat f(x_i)\big)^2 . $$
:::

::: lean def:msel-training-error
:::

::: definition def:msel-test-error (Test hatası)
$(x_i, y_i)$ ikilileri bir $(X, Y)$ rastgele ikilisinin bağımsız çekilişleri, $(X^0, Y^0)$ da onlardan bağımsız yeni bir çekiliş olsun. Uydurulan fonksiyonun **test hatası** (test error) şudur:
$$ \operatorname{Err}_{\mathcal T} = E\big[(Y^0 - \hat f(X^0))^2 \mid \mathcal T\big] , $$ {#eq:msel-test-error}
burada $\mathcal T$ eğitim verisidir. Bunun eğitim kümeleri üzerinden beklenen değeri, $\operatorname{Err} = E\,\operatorname{Err}_{\mathcal T}$ beklenen test hatasıdır. Test hatasına genelleme hatası da denir.
:::

::: lean def:msel-test-error
:::

$m$ yeni ikiliden oluşan bir test kümesi $\operatorname{Err}_{\mathcal T}$'yi, $\frac{1}{m}\sum_k (y^0_k - \hat f(x^0_k))^2$ hata kareler ortalamasıyla kestirir. Bir sınıflandırıcı için kayıp, doğru bir etikette $0$, yanlış bir etikette $1$'dir. O zaman test hatası yeni veri üzerindeki yanlış sınıflandırma oranıdır ve $m$ ikilik bir test kümesindeki hataların sayısı, bu oranın $m$ katını kestirir. Bölüm 5 bu sayıya test hatası der (@sec:clf-opening).

## Dereceye karşı eğitim hatası ve test hatası

@fig:msel-fits uyumlardan üçünü gösterir, @fig:msel-opening ise 1 ile 12 arası dereceler için iki hatayı da verir.

::: figure fig:msel-fits {fig=c5-msel-fits width=0.85}
Yakıt ekonomisinin beygir gücüne göre 1, 3 ve 12 dereceli polinom uyumları, 50 eğitim otomobiline (koyu) uydurulmuş. 342 test otomobili gridir. 12 dereceli eğri tek tek eğitim otomobillerine doğru kıvrılır; 180 ile 200 beygir gücü arasında çerçeveden çıkar ve 195 beygir gücünde galon başına 433 mil verir. 200 beygir gücünün ötesinde çerçevenin altına düşer.
:::

Eğitim hatası her adımda düşer: 1. derecede 25.4 iken 12. derecede 17.2'dir. Düşmek zorundadır: $d$ derecesinin sütunları $d + 1$ derecesinin sütunları arasındadır, bu yüzden büyük uyum, küçük uyumun yaptığı her şeyi yapabilir. Test hatası 1. derecedeki 24.5'ten 2. derecedeki 19.1'e düşer. Sonra her adımda yükselir: 3. derecede 19.5, 8. derecede 5268 ve 12. derecede $6.6 \cdot 10^{8}$'dir.

Büyük hatalar uçlardan gelir. Eğitim verisindeki en büyük değer olan 200 beygir gücünde 1, 3 ve 12 dereceli uyumlar galon başına 6.8, 11.3 ve 10.0 mil verir. Bunun ötesinde 12 dereceli eğri 230 beygir gücünde $-357781$'e düşer ve test hatasının çoğu 200 beygir gücünün üzerindeki on otomobilden gelir. Eğri, eğitim otomobillerinin arasında da savrulur: hiçbir eğitim otomobilinin bulunmadığı 195 beygir gücünde 433'e ulaşır.

Bir uyum eğitim verisinin gürültüsünü izliyorsa ve bu yüzden aynı ailenin daha basit bir uyumu yeni veriyi daha iyi öngörüyorsa, bu duruma **aşırı uyum** (overfitting) denir. Derece, karmaşıklığın bir ölçüsüdür. Derece yükseldikçe uyum gerçeğin daha çoğunu, ama gürültünün de daha çoğunu izleyebilir. Eğitim hatası ikisini de ödüllendirir, test hatası ise yalnızca birincisini ödüllendirir.

## Bölümün geri kalanı ne yapar

Test kümesi 2. dereceyi seçti. Ama bir modeli seçmiş olan bir test kümesi, @sec:rgl-choose kısmının şaraplar için belirttiği gibi, artık o modeli dürüstçe ölçemez. Çoğu zaman da ayrılacak bir test kümesi yoktur: veri azdır ve uyum için her satır gerekir. Bu yüzden bölümün geri kalanı test hatasını eğitim verisinden kestirir.

::: check chk:msel-opening
1. Bir model her otomobili eğitim otomobillerinin ortalama yakıt ekonomisiyle öngörür. Eğitim hatası doğrununkinden büyük müdür, küçük müdür?
2. 12\. derecenin eğitim hatası neden 11. derecenin eğitim hatasını aşamaz?
3. 200 beygir gücünün üzerindeki on test otomobili test kümesinden çıkarılıyor. O zaman 12. derecenin kazanmasını bekler miydiniz?
:::
