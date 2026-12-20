---
title: Veri ve temel bileşenler
source: content/A1-linear-algebra/14-data-pca/index.md
source_hash: "6156a7a8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1930'ların başında botanikçi Edgar Anderson, üç türe ait 150 iris çiçeğini ölçtü [@anderson1935]. Her çiçek için dört uzunluğu santimetre cinsinden yazdı: bir çanak yaprağın uzunluğu ve genişliği, bir taç yaprağın uzunluğu ve genişliği. Sonuç, 150 satırlı ve 4 sütunlu bir tablodur, yani $150 \times 4$ boyutunda bir matristir. @fig:pca-opening bu matrisin iki sütununu birbirine karşı çizer. Nokta bulutu uzun ve incedir, bir yana doğru eğiktir.

::: figure fig:pca-opening {fig=a1-pca-opening width=0.8}
Anderson'ın 150 iris çiçeği. Yatay eksende taç yaprak uzunluğu, dikey eksende çanak yaprak uzunluğu var, ikisi de cm cinsinden. Renkli ok ilk temel doğrultuyu, siyah ok ikinci temel doğrultuyu gösterir. Oklar ortalama noktadan çizilmiştir ve her birinin uzunluğu, verinin o doğrultudaki iki standart sapmasına eşittir. Elips, ortalamadan iki standart sapma uzaklıktaki noktaların kümesidir.
:::

Böyle bir bulutun uzun eksenini iki sayı anlatır: bir doğrultu ve noktaların bu doğrultu boyunca yayılımı. Birinciye dik olan ikinci bir doğrultu, kısa ekseni anlatır. Bu bölüm, bu doğrultuları herhangi bir boyuttaki bir bulut için bulur. Bu doğrultular, verilerden kurulan simetrik bir matrisin, yani kovaryans matrisinin özvektörleridir. Bu yüzden Bölüm 12'deki spektral teorem uygulanır. Aynı doğrultular veri matrisinin kendisinin sağ tekil vektörleridir. Bu yüzden Bölüm 13'teki tekil değer ayrışımı onları hesaplar. Yöntemin adı temel bileşenler analizi, kısaca PCA'dır.

PCA, bir sayı tablosu hakkında üç soruyu yanıtlar. Sütunların hangi bileşimleri en çok değişir? Bilginin çoğunu korumak için her satırdan kaç sayı tutmanız gerekir? Hangi doğru, düzlem ya da alt uzay satırlara en yakındır? Üç sorunun yanıtı aynıdır ve bunu Bölüm 13'teki Eckart-Young teoremi ispatlar. Bölümün sonunda PCA'yı iris tablosunun dört sütununun hepsine Go ile uygularız ve PCA'nın yanlış bir resim verdiği durumlara bakarız.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir veri kümesini matris olarak yazmak, onu merkezlemek ve standartlaştırmak;
- örneklem kovaryans matrisini hesaplamak ve neden pozitif yarı tanımlı olduğunu açıklamak;
- iki ya da üç özellik için temel doğrultuları, bu doğrultular boyunca varyansları ve skorları elle bulmak;
- PCA'yı merkezlenmiş verinin tekil değer ayrışımından hesaplamak ve bunun, kovaryans matrisine uygulanan bir özdeğer programından neden daha iyi olduğunu söylemek;
- ilk $k$ temel doğrultunun veriye en yakın alt uzayı gerdiğini ispatlamak ve en iyi doğruyu regresyon doğrusuyla karşılaştırmak;
- iris verisinde PCA'yı Go ile çalıştırmak, sonucu okumak ve PCA'nın yanıltıcı olduğu verileri tanımak.

## Ön koşullar

[[transpose|Devrik]], [[trace|iz]] ve [[rank-of-matrix|rank]] kavramlarına, Bölüm 10'dan da [[orthogonal-projection|ortogonal izdüşüme]] ve onun en iyi yaklaşım özelliğine ihtiyacınız var. Bölüm 11'den [[regression-line|regresyon doğrusunu]] bilmeniz gerekir. Bölüm 12 [[spectral-decomposition|spektral teoremi]], [[positive-semidefinite|pozitif yarı tanımlı]] matrisleri ve [[rayleigh-quotient|Rayleigh bölümünü]] verir. Bölüm 13 [[svd|tekil değer ayrışımını]] ve daha düşük rankta bir matrisin hatasının [[frobenius-norm|Frobenius normu]] için Eckart-Young teoremini verir. Go kodları Bölüm 13'teki paketi kullanır.
