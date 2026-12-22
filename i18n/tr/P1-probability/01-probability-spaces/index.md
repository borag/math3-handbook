---
title: Olasılık uzayları
source: content/P1-probability/01-probability-spaces/index.md
source_hash: "71f27b6a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İki zar atın, biri kırmızı, biri mavi. İki sayının toplamının 7 olma şansı nedir? Cevabı okuldan ve ayrık matematik dersinden biliyorsunuz: eşit olasılıklı 36 ikili var, bunların altısının toplamı 7, bu yüzden olasılık $\frac{6}{36} = \frac16$ olur. @fig:ps-sample-space 36 ikiliyi bir ızgara olarak, toplamı 7 olan altı ikiliyi de bir köşegen olarak gösteriyor.

::: figure fig:ps-sample-space {fig=p1-sample-space width=0.75}
İki zarın örnek uzayı, 36 sonuçtan oluşan bir ızgara olarak. Boyalı köşegen, 6 sonuçlu “toplam 7” olayı $A$'dır. Çerçeveli sütun, “ilk zar 6 gelir” olayı $B$'dir. İki olay tek bir sonuçta, $(6, 1)$'de kesişir.
:::

O derste olasılık saymaktı: bir sonuç kümesinin olasılığı, kümenin eleman sayısının bütün kümenin eleman sayısına bölünmesiydi. Şimdi iki başka soru sorun. Hilesiz bir madenî parayı durmadan, tekrar tekrar atın. Hiç tura görmeme olasılığı nedir? Kare bir tahtaya, tahtanın hiçbir yeri tercih edilmeyecek biçimde bir ok atın. Okun verilen bir diskin içine düşme olasılığı nedir? Saymak bu soruların hiçbirini yanıtlamaz. Birincisinde sonsuz sayıda sonuç vardır ve sonsuz atış dizilerinin her birinin olasılığı 0'dır. İkincisinde bir bölgenin olasılığı onun alanıdır ve alan sayılarak bulunmaz.

Bu bölüm üç sorunun hepsi için tek bir çerçeve kurar. Bu, Andrey Kolmogorov'un 1933 tarihli çerçevesidir [@kolmogorov1933] ve modern olasılığın tamamı onu kullanır. Bir olasılık uzayı üç parçadan oluşur. Birincisi sonuçların $\Omega$ kümesi, ikincisi $\Omega$'nın olay dediğimiz alt kümelerinden oluşan bir $\mathcal{F}$ ailesidir. Üçüncüsü her olaya 0 ile 1 arasında bir sayı veren $\mathbb{P}$ fonksiyonudur. Üç aksiyom bu parçaları birbirine bağlar. En önemli aksiyom şunu söyler: sayılabilir çoklukta ayrık olayın birleşiminin olasılığı, olasılıklarının toplamıdır.

Aksiyomlardan zarlarla kullandığınız kuralları ispatlarız: tümleyen kuralı, iki olayın birleşimi için kural ve çok sayıda olayın birleşimi için bir sınır. Sonra saymanın hiç ihtiyaç duymadığı yeni bir kuralı ispatlarız: olasılık, artan ve azalan olay aileleri boyunca süreklidir. İki büyük örnek ailesi kurarız: sayılabilir bir küme üzerindeki olasılıklar ve bir aralık üzerindeki düzgün olasılık. Sonunda $\mathcal{F}$'nin neden her zaman bütün alt kümelerin ailesi olamayacağını görürüz: $[0, 1)$ üzerinde öyle garip bir küme vardır ki hiçbir adil olasılık onu ölçemez.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir rastgele deneyi örnek uzayıyla anlatmak ve olayları küme diliyle yazmak;
- sonsuz paranın ve okun neden saymadan fazlasına ihtiyaç duyduğunu açıklamak;
- bir σ-cebirin ve bir olasılık uzayının tanımlarını söylemek ve küçük örneklerde kontrol etmek;
- tümleyen, fark ve birleşim kurallarını ispatlamak ve birleşim sınırını kullanmak;
- olasılığın aşağıdan ve yukarıdan sürekli olduğunu ispatlamak ve bunu olasılıkların limitlerini hesaplamak için kullanmak;
- ağırlıklardan sayılabilir bir küme üzerinde bir olasılık kurmak ve onunla hesap yapmak;
- bir aralık üzerindeki düzgün olasılıkla hesap yapmak ve Buffon'un iğnesini onunla modellemek;
- düzgün olasılığın neden $[0, 1)$'nin bütün alt kümeleri üzerinde tanımlanamayacağını açıklamak.

## Ön koşullar

Ayrık matematik dersinden sonlu olasılık uzayını bilmeniz gerekir: toplamı 1 olan ağırlıklarla birlikte sonlu bir sonuç kümesi. İspat dersinden kümeleri, birleşimleri, kesişimleri ve tümleyenleri, aileler için De Morgan kurallarını (@prop:sets-de-morgan-families), fonksiyonları ve denklik bağıntılarını bilmeniz gerekir. Analiz dersinden negatif olmayan terimli serileri (@prop:ser-nonneg-bounded), mutlak yakınsak serilerin yeniden düzenlenmesini (@prop:ser-rearrange-absolute), dizilerin limitlerini, aralıkları, supremumları ve gerçek sayıların sayılamaz olduğunu (@thm:reals-uncountable) bilmeniz gerekir. Bir küme, sonluysa ya da elemanları $x_1, x_2, x_3, \ldots$ dizisi olarak listelenebiliyorsa sayılabilirdir.
