---
title: Çizge limitleri ve Sidorenko sanısı
source: content/D7-extremal-combinatorics/11-graph-limits/index.md
source_hash: "1ec7d6d3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir rasyonel sayı dizisi $\sqrt{2}$'ye yaklaşabilir. Limitten söz etmek için önce gerçek sayılara ihtiyacımız vardır. Bu bölüm aynı şeyi çizgeler için yapar. Gittikçe büyüyen çizgelerden oluşan bir dizi bir şekle oturabilir, ama bu şekil bir çizge değildir.

::: figure fig:glim-opening {fig=d7-glim-opening width=1}
Siyah beyaz matrisler olarak, 10, 30 ve 90 köşeli üç çizge dizisi. Satır 1 en üsttedir. (a) Her köşe ikilisi $\frac{1}{2}$ olasılıkla bir ayrıttır. (b) $i$ ve $j$ köşeleri, $i + j > n$ ise komşudur. (c) $j$ köşesi, kendinden eski her $i < j$ köşesine $\frac{i}{j}$ olasılıkla bağlanır. Son sütun bir kare üzerinde üç fonksiyonu gösterir; büyük değerler daha koyudur.
:::

Uzaktan bakıldığında @fig:glim-opening içindeki matrisler sağdaki gri resimlere benzer. Üçünde de, küçük bir hata farkıyla, olası ayrıtların yarısı vardır ve yine de birbirlerinden farklıdırlar. Gri bir resim, $[0, 1]^2$ karesi üzerinde bir $W(x, y)$ fonksiyonudur. Böyle fonksiyonlar, yani grafonlar, çizgelerin limitleridir.

Limitin yararı, üzerinde analizin çalışabilmesidir. Grafonlar kompakt bir uzay oluşturur. Bu yüzden bu uzayda sürekli olan bir fonksiyonun bir minimumu vardır ve bir karşı örnekler dizisinin inceleyebileceğimiz bir limiti vardır. Bu yolla Bölüm 5'teki çıkarma lemmasını, Szemerédi'nin düzenlilik lemması olmadan yeniden ispatlarız. Grafonlar, eşitsizlikler üzerine ünlü bir sorunun da doğal yeridir. Hangi $H$ çizgeleri için büyük rastgele çizgeler, aynı büyüklükte ve aynı sayıda ayrıtı olan bütün çizgeler arasında, küçük bir hata farkıyla, en az sayıda $H$ kopyasına sahiptir?

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir çizgeyi basamak fonksiyonu olarak yazmak ve küçük $H$ çizgelerinin $t(H, W)$ homomorfizma yoğunluğunu hesaplamak;
- bir basamak fonksiyonunun kesim normunu bulmak ve iki grafonu kesim uzaklığında karşılaştırmak;
- kesim uzaklığında birbirine yakın olan grafonların yoğunluklarının neredeyse aynı olduğunu ispatlamak;
- grafonlar uzayının neden kompakt olduğunu, zayıf düzenlilik lemması ve martingallerin yakınsaması ile açıklamak;
- bir grafondan rastgele bir çizge almak ve büyük örneklemlerin grafona yakın olduğunu ispatlamak;
- büyük çizgeler hakkındaki bir önermeyi bir limit hakkındaki bir önermeye çevirmek ve geri dönmek;
- Sidorenko sanısının eşitsizliğini ağaçlar, çift döngüler, tam iki parçalı çizgeler ve karşı tarafın tamamına bağlı bir köşesi olan bütün iki parçalı çizgeler için ispatlamak;
- zorlayıcı çizgeler hakkında neyin sanıldığını ve neyin bilindiğini söylemek.

## Ön koşullar

Bu bölüm diğerlerinden daha çok analiz kullanır. N6'dan kare üzerinde integrale, Tonelli ve Fubini teoremlerine (@thm:fub-tonelli, @thm:fub-fubini), sınırlı yakınsamaya (@cor:mct-bounded) ve $L^1$ uzayına ihtiyacınız vardır. P3'ten bir bölüntü üzerinde [[conditional-expectation|koşullu beklenen değer]]lere (@prop:cexp-partition) ve sınırlı [[martingale|martingal]]lerin yakınsamasına (@prop:mconv-lp) ihtiyacınız vardır. P1'den Chebyshev ve Hoeffding eşitsizliklerini (@thm:chebyshev-inequality, @thm:hoeffding), Borel ve Cantelli'nin birinci lemmasını (@thm:borel-cantelli-first) ve güçlü yasayı (@thm:strong-law) kullanırız. Bu kitaptan Bölüm 4'teki [[weak-regularity-lemma|zayıf düzenlilik lemması]]na ve [[quasirandom-graph|kuazi rastgele çizge]]lere ihtiyacınız vardır. @sec:glim-applications, Bölüm 1 ve 5'teki teoremlerin yeni ispatlarını verir.

Bütün çizgeler sonludur, ilmek ve çoklu ayrıt içermez. $H$ sabit bir küçük çizge, $G$ ise büyük bir çizgedir. $\lvert S \rvert$, bir $S \subseteq [0, 1]$ kümesinin Lebesgue ölçüsü ve sonlu bir kümenin eleman sayısıdır. Bu bölümde $[0, 1]$ içindeki kümeler Borel kümeleri, $[0, 1]^k$ üzerindeki fonksiyonlar da [[borel-measurable-function|Borel fonksiyonu]] olarak alınır. Bu bir kayıp değildir, çünkü her Lebesgue ölçülebilir fonksiyon hemen her yerde bir Borel fonksiyonuna eşittir.
