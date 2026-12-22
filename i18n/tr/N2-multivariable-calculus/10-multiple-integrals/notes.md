---
title: Notlar
source: content/N2-multivariable-calculus/10-multiple-integrals/notes.md
source_hash: "bd8f6175"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Hacimler, integral ortaya çıkmadan çok önce dilimlerle hesaplanıyordu. Arşimet, yuvarın hacmini, dilimlerini bir silindirin ve bir koninin dilimleriyle dengeleyerek buldu. Bonaventura Cavalieri 1635'te @eq:mult-slices ile verilen ilkeyi ortaya koydu: her yükseklikteki dilimlerinin alanları eşit olan iki cismin hacimleri de eşittir. Euler ve Lagrange çift katlı integralleri ardışık integral olarak hesapladılar ve sıranın önemli olmadığını ispatlamadan sırayı serbestçe değiştirdiler. Cauchy 1814'te bazı fonksiyonlar için iki sıranın farklı sayılar verdiğini gördü. Bu, @pit:mult-fubini-unbounded ile gösterilen durumun etkisidir.

Bir bölge üzerindeki integralin teorisi, bir bölgenin alanının teorisini gerektirir. Camille Jordan bu teoriyi 1892'de kurdu [@jordan1892]. Bir kümeyi bir ızgaranın kareleriyle örttü, kümenin içinde kalan karelerle kümeyle kesişen kareleri karşılaştırdı ve iki toplam aynı limite sahip olduğunda kümeye ölçülebilir dedi. Bu, @def:jordan-measurable içindeki, sınırın içeriğinin sıfır olması koşuludur. Jordan ayrıca böyle bir küme üzerinde bir fonksiyonun çift katlı integralinin ardışık integrale eşit olduğunu ispatladı.

Henri Lebesgue 1902 tarihli tezinde kümeleri sayılabilir çoklukta kutularla ölçtü ve @rem:mult-measure-zero ile verilen ölçütü ispatladı [@lebesgue1902]. Guido Fubini 1907'de bir çarpım uzayı üzerinde Lebesgue anlamında integrallenebilen bir fonksiyonun iki sırada da ardışık integrallerinin bulunduğunu ve bunların eşit olduğunu ispatladı [@fubini1907]. Leonida Tonelli 1909'da negatif olmayan fonksiyonlar için olan sürümü ekledi.

Monte Carlo yöntemi, adını ve ilk basılı tanımını 1949'da Nicholas Metropolis ve Stanislaw Ulam'dan aldı [@metropolis1949]. Yöntem, çok boyutlu integrallerin nötronların yollarını betimlediği ilk nükleer silahların hesaplarından doğdu. @exr:mult-basel içindeki $\sum 1/n^2 = \pi^2/6$ ispatı Frits Beukers, Eugenio Calabi ve Johan Kolk'a aittir [@beukers1993].

## Buradan nereye

Bölüm 11, katlı integralde değişken değiştirmeyi, Jacobi determinantının mutlak değerini çarpan olarak kullanarak yapar ve diskler ve yuvarlar üzerindeki integralleri kutupsal ve küresel koordinatlarla hesaplar. Bölüm 12 ve 13, eğriler ve yüzeyler üzerinde integral alır. N6 Ölçü cildi Lebesgue integralini kurar (@rem:mult-lebesgue) ve Fubini ile Tonelli teoremlerini tam olarak ispatlar. Olasılık, yoğunluğu olan rastgele vektörler için katlı integralleri kullanır. Burada vektörün bir fonksiyonunun beklenen değeri bir katlı integraldir. Yüksek boyutta integral hesabı geniş bir konudur: yarı Monte Carlo, rastgele noktalardan daha düzgün dağılmış noktalar kullanır, seyrek ızgaralar ise bir çarpım kuralından çok daha az nokta kullanır.

## Başka kitaplar

[@spivak1965, Bölüm 3], kutular üzerinde integrali, içeriği sıfır olan kümeleri, Jordan ölçülebilir kümeleri ve Fubini teoremini bu bölümle aynı sırada, kısaca geliştirir. [@lebl2023, Bölüm 10], çok sayıda alıştırmayla daha uzun bir anlatım sunar ve Lebesgue ölçütünü de ispatlar. Mathlib, kutular üzerindeki Riemann integralini ayrı bir integral olarak tanımlamaz: Lebesgue integraliyle çalışır ve orada Fubini teoremi `MeasureTheory.integral_prod` ile verilir [@mathlib2026].
