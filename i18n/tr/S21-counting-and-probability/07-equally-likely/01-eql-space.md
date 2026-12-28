---
title: "Örnek uzaylar ve olaylar"
source: content/S21-counting-and-probability/07-equally-likely/01-eql-space.md
source_hash: "108f9e58"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Biri kırmızı, biri mavi iki zar atın. S13'te bu deney için 36 hücreli bir tablo çizmiştiniz. Her hücre bir sayı çiftine karşılık geliyordu. Tablo bir kümedir: olabilecek her şeyin kümesi. Bu kısımda bu kümeye bir ad veriyoruz ve zarlarla ilgili her soruyu kümenin bir parçası hakkında bir soru olarak yazıyoruz.

## Örnek uzay

::: definition def:eql-space (Örnek uzay ve çıktı) {lean="none: the school name for a finite set of outcomes of an experiment, the carrier of a probability measure on a finite type"}
Bir deneyin bütün olası sonuçlarının kümesine deneyin **örnek uzay**ı denir. Onu Yunan alfabesinin büyük omega harfiyle $\Omega$ diye yazarız. $\Omega$'nın her elemanı bir çıktıdır. Bu kitapta örnek uzay her zaman sonlu bir kümedir ve deneyi her yaptığımızda tam olarak bir çıktı gerçekleşir.
:::

Tek bir zar için $\Omega = \{1, 2, 3, 4, 5, 6\}$ olur. Bir madenî para için $\Omega = \{\mathrm{T}, \mathrm{Y}\}$ olur. Kırmızı zar ve mavi zar için bir çıktı bir $(r, b)$ çiftidir: kırmızı zardaki $r$ sayısı ve mavi zardaki $b$ sayısı. Böylece şunu buluruz:
$$ \Omega = \{(r, b) : r, b \in \{1, 2, 3, 4, 5, 6\}\}, $$
ve çarpma yoluyla sayma ilkesine (@thm:mpr-product) göre $|\Omega| = 6 \cdot 6 = 36$ olur.

Örnek uzay, olası her sonucu tam olarak bir kez listelemelidir. Şu iki liste işe yaramaz. Bir zar için $\{1, 2, 3, 4, 5\}$ listesi 6'yı dışarıda bırakır. $\{\text{çift}, \text{tek}, 6\}$ listesi ise 6 çıktısını iki kez içerir, çünkü 6 çifttir.

## Olaylar

Deneyle ilgili bir sorunun, örneğin “toplam 8 mi?” sorusunun cevabı bazı çıktılar için evet, diğerleri için hayırdır. Cevabı evet olan çıktılar $\Omega$'nın bir alt kümesini oluşturur.

::: definition def:eql-event (Olay) {lean="none: the school name for a subset of a finite sample space"}
Örnek uzayın bir alt kümesine **olay** denir. Deneyin çıktısı $A$ kümesinin bir elemanı olduğunda $A$ olayı gerçekleşir.
:::

İki zar için “toplam 8” olayı şu kümedir:
$$ A = \{(2, 6), (3, 5), (4, 4), (5, 3), (6, 2)\}, $$
Bu olay için $|A| = 5$ olur. “İki zar aynı” olayı $B = \{(1, 1), (2, 2), \dots, (6, 6)\}$ kümesidir ve $|B| = 6$ olur. @fig:eql-dice içinde iki olay da 36 çıktılı tabloda gösteriliyor.

::: figure fig:eql-dice {fig=s21-eql-dice width=0.6}
Kırmızı bir zar ve mavi bir zarın 36 çıktısı. “Toplam 8” olayı olan $A$, sağ üstten sol alta uzanan 5 hücreli köşegendir. “İki zar aynı” olayı olan $B$, 6 hücreli diğer köşegendir. İki olay $(4, 4)$ hücresini paylaşır.
:::

İki olay özeldir. Boş küme $\varnothing$ hiçbir zaman gerçekleşmeyen bir olaydır, yani S13'teki [[impossible-event]] olur. Bütün $\Omega$ kümesi her zaman gerçekleşen bir olaydır, yani [[certain-event]] olur.

## Veya, ve, değil

Olayları birleştiren sözcükler, kümeler üzerinde işlemlere dönüşür. $A$ ve $B$ birer olay olsun.

- “$A$ veya $B$” olayı, $A$ gerçekleştiğinde, $B$ gerçekleştiğinde ya da ikisi birden gerçekleştiğinde gerçekleşir. Bu olay $A \cup B$ birleşimidir.
- “$A$ ve $B$” olayı, ikisi de gerçekleştiğinde gerçekleşir. Bu olay $A \cap B$ kesişimidir.
- “$A$ değil” olayı, $A$ gerçekleşmediğinde gerçekleşir. Bu olay $A^c$ tümleyenidir, yani $\Omega$'nın $A$ içinde olmayan çıktılarının kümesidir. Bu, S13'teki [[complementary-event]] olur.

@fig:eql-dice içinde $A \cap B = \{(4, 4)\}$ olur, yani iki zarda da 4. Bölüm 6'daki içerme-dışlama ilkesine göre $A \cup B$ birleşiminin $5 + 6 - 1 = 10$ çıktısı vardır. $B^c$ tümleyeni “iki sayı farklı” olayıdır ve $36 - 6 = 30$ çıktısı vardır.

Matematikte “veya” her zaman “ikisi birden” durumunu da kapsar. “Tura veya altı” ifadesi, turanın ve altının birlikte gelmesini de içerir. “İkisinden biri ama ikisi birden değil” demek istediğimizde bunu açıkça söyleriz.

## Sayıların oranı olarak olasılık

S13, tüm çıktıların [[equally-likely-outcomes|eş olasılıklı]] olduğu durumda bir olayın olasılığını tanımlamıştı: olaydaki çıktı sayısının tüm çıktıların sayısına bölümü. Bu kısmın sözcükleriyle bu, iki kümenin büyüklüklerinin oranıdır.

::: definition def:eql-probability (Eş olasılıklı çıktılarla olasılık) {lean="none: the uniform probability on a finite sample space, the counting measure divided by the size of the space"}
$\Omega$, çıktıları eş olasılıklı olan bir örnek uzay olsun. Bir $A$ olayının olasılığı şudur:
$$ P(A) = \frac{|A|}{|\Omega|}. $$
:::

Zarlar için $P(A) = \frac{5}{36}$, $P(B) = \frac{6}{36} = \frac{1}{6}$ ve $P(A \cap B) = \frac{1}{36}$ olur.

::: theorem thm:eql-range (Bir olasılığın aralığı)
$\Omega$, çıktıları eş olasılıklı bir örnek uzay ve $A$ bir olay olsun. O zaman $0 \le P(A) \le 1$ olur. Ayrıca $P(\varnothing) = 0$ ve $P(\Omega) = 1$ olur.
:::

::: proof
$A$ olayı $\Omega$'nın bir alt kümesidir, bu yüzden $0 \le |A| \le |\Omega|$ olur. Pozitif olan $|\Omega|$ ile bölelim: $0 \le P(A) \le 1$ olur. Ayrıca $|\varnothing| = 0$ olduğundan $P(\varnothing) = 0$ olur ve $P(\Omega) = \frac{|\Omega|}{|\Omega|} = 1$ bulunur.
:::

::: example ex:eql-letters (OLASILIK kelimesinden bir kart)
OLASILIK kelimesinin 8 harfi 8 karta yazılmıştır ve rastgele bir kart çekilir. $V$ olayı “ünlü harf”, $L$ olayı “L harfi” olsun.

Örnek uzay 6 farklı harfin kümesi değil, 8 kartın kümesidir. Çünkü kartlar eş olasılıklıdır, harfler değildir. Ünlü harfler O, A, I, I olduğundan $|V| = 4$ ve $P(V) = \frac{4}{8} = \frac{1}{2}$ olur. L harfi 2 kartın üzerindedir, bu yüzden $P(L) = \frac{2}{8} = \frac{1}{4}$ olur. İki olayın ortak kartı yoktur, bu yüzden $V \cap L = \varnothing$ ve $P(V \cap L) = 0$ olur.
:::

::: pitfall pit:eql-letters (Farklı harfler çıktı değildir)
Leo şöyle yazıyor: “OLASILIK kelimesinde 6 farklı harf var: O, L, A, S, I ve K. Bunlardan biri L. O hâlde $P(L) = \frac{1}{6}$.” Bu 6 harf eş olasılıklı değildir, çünkü L ve I'nın her biri iki kartın üzerindedir. Önce çıktıları eş olasılıklı yapın: S13 içindeki sayma pullarında olduğu gibi, L yazan iki karta $\mathrm{L}_1$ ve $\mathrm{L}_2$ adlarını verin.
:::

::: check chk:eql-space
1. Bir madenî para üç kez atılıyor. Örnek uzayı TYT gibi dizgilerin kümesi olarak yazın. Kaç çıktısı vardır?
2. Birinci sorudaki deneyde “tam olarak iki tura” olayını bir küme olarak yazın ve olasılığını bulun.
3. İki zar atılıyor. $A$ “toplam 7”, $B$ “kırmızı zar 1” olsun. $A \cap B$ kümesini yazın ve $|A \cup B|$ değerini bulun.
4. İki zar için “iki zar aynı değil” olayını “ve” içeren sözcüklerle yazın ve olasılığını bulun.
:::
