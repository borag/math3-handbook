---
title: "Parametreler ve istatistikler"
source: content/S22-statistics/08-sampling-distributions/01-sdi-parameter.md
source_hash: "67d3e6be"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir anket, bir ülkenin 1000 seçmenine yeni bir yasayı destekleyip desteklemediğini soruyor ve 520 kişi evet diyor. Gazete “%52 yasayı destekliyor” diye yazıyor. Ama bu %52, 1000 kişi hakkında bir bilgidir. Gazetenin bilmek istediği sayı, ülkedeki bütün seçmenlerin yüzde kaçının yasayı desteklediğidir ve bunu kimse bilmez. Bu kısımda iki tür sayıya yeniden bakacağız ve bu bölümün en çok incelediği istatistiği tanıyacağız.

## İki tür sayı

Bölüm 1 bunlara adlarını verdi. Bir [[population-parameter|parametre]], bir evrenin tamamını anlatan bir sayıdır. Bir [[sample-statistic|istatistik]] ise bir örneklemden hesaplanan bir sayıdır.

Bir parametre sabittir ama çoğu çalışmada bilinmez. Bir istatistik, örneklemi alır almaz bilinir ama bir örneklemden ötekine değişir. Bir parametreyi tahmin etmek için bir istatistik kullanırız. Tablo, bu kitapta kullanılan çiftleri gösteriyor.

| | Parametre (evren) | İstatistik (örneklem) |
| --- | --- | --- |
| bir özelliği taşıyanların oranı | $p$ | $\hat{p}$ |
| ortalama | $\mu$ | $\bar{x}$ |
| standart sapma | $\sigma$ | $s$ |

$\hat{p}$ harfi “p şapka” diye okunur. Şapka, sayının verilerden elde edilen bir $p$ tahmini olduğunu söyler.

::: definition def:sdi-sample-proportion (Örneklem oranı)
Bir evrenden $n$ üyeli bir örneklem alınsın ve bunların $X$ tanesi verilen bir özelliği taşısın. $\hat{p} = \frac{X}{n}$ sayısına **örneklem oranı** denir. Bütün evrende bu özelliği taşıyan üyelerin $p$ oranına da evren oranı denir.
:::

::: example ex:sdi-poll-names (Bir anketin sayıları)
Yukarıdaki ankette $n = 1000$ ve $X = 520$ olduğundan $\hat{p} = 0.52$ olur. Bu bir istatistiktir. Yasayı destekleyen bütün seçmenlerin oranı $p$ ise bir parametredir. Başka 1000 seçmenle yapılan ikinci bir anket başka bir $\hat{p}$ verir ama $p$ aynı kalır.
:::

::: example ex:sdi-heights (Bir okuldaki boylar)
Bir okulda 1200 öğrenci var. Bir öğretmen rastgele seçilen 40 öğrencinin boyunu ölçüyor ve ortalama boyu $\bar{x} = 163.2$ cm, örneklem standart sapmasını $s = 8.1$ cm buluyor. Bu sayılar istatistiktir. 1200 öğrencinin tamamının ortalama boyu $\mu$ ise bir parametredir. Öğretmen 1200 öğrencinin hepsini ölçseydi çalışma bir sayım olurdu ve $\mu$ bilinirdi.
:::

## Rastgele bir çekiliş

Bu bölümde örneklem her zaman rastgele bir örneklemdir ve onu yerine koyarak alırız. Evrenden rastgele bir üye seçeriz; her üyenin seçilme olasılığı aynıdır. Üyeyi not eder ve yerine koyarız. Sonra aynı biçimde yeniden seçeriz, toplam $n$ kez. Seçimler, S21'deki anlamıyla bağımsız denemelerdir. Bir üye iki kez gelebilir. Gerçek anketler yerine koymadan çeker ama Kısım 4'te büyük bir evren için farkın küçük olduğunu göreceğiz.

Bir evrenin $N$ üyesi olsun ve bunların $M$ tanesi bir özelliği taşısın. Tek bir rastgele çekilişte her üyenin çekilme olasılığı $\frac{1}{N}$'dir. Bu yüzden özelliği taşıyan bir üyeyi çekme olasılığı $\frac{M}{N} = p$ olur. Yerine koyarak yapılan $n$ çekiliş, başarı olasılığı hep $p$ olan bağımsız denemelerdir. Böylece örneklemde özelliği taşıyan üyelerin $X$ sayısı, $n$ ve $p$ parametreli binom dağılımına uyar.

::: pitfall
Örneklem oranı $\hat{p}$, evren oranı $p$ değildir. Bir anketten sonra “seçmenlerin %52'si yasayı destekliyor” yazan bir haber, bir istatistiği parametreymiş gibi verir. Bu bölümün geri kalanı, ikisinin birbirinden ne kadar uzak olabileceğini ölçer.
:::

Bir istatistik, evren hakkında ancak örneklem yanlı değilse güvenilir bilgi verir. Çevrim içi bir soruyu cevaplayan kişilerden ya da anketörün arkadaşlarından oluşan bir örneklem rastgele değildir. Bölüm 1, böyle bir örneklemin ne kadar büyük olursa olsun evrenden nasıl uzak olabileceğini gösterir. Bu bölümün formülleri yalnızca rastgele örneklemler için geçerlidir.

::: check chk:sdi-parameter
1. Bir fabrika bir haftada 50 000 ampul üretiyor. Bir denetçi rastgele seçtiği 200 ampulü deniyor ve 6 tanesi çalışmıyor. $n$, $X$ ve $\hat{p}$ değerlerini verin. Burada parametre nedir?
2. Her sayı için parametre mi istatistik mi olduğunu söyleyin. (a) Bir sayımdan elde edilen, bir kasabadaki bütün insanların ortalama yaşı. (b) 30 kişilik bir sınıftaki solak öğrencilerin yüzdesi; bir öğrenci bunu bütün ülkedeki yüzdeyi tahmin etmek için kullanıyor. (c) Bir kamyondan rastgele seçilen 20 elmanın ortalama kütlesi.
3. Bir evrenin 5 üyesi var ve bunların 2 tanesi bir özelliği taşıyor. Yerine koyarak yapılan 3 rastgele çekilişte, 3 çekilişin de özelliği taşıyan bir üye vermesi olasılığı nedir?
:::
