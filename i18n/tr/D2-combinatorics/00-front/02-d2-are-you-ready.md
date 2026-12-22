---
title: Hazır mısınız?
source: content/D2-combinatorics/00-front/02-d2-are-you-ready.md
source_hash: "f04212e2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu test, bu kitabın D1 Ayrık Matematik ve A1 Doğrusal Cebir kitaplarından kullandığı becerileri kontrol eder. 15 sorusu vardır. Soruları kurşun kalemle ve bilgisayarsız çözün. Çoğu kişinin yaklaşık 45 dakikaya ihtiyacı olur. Cevaplar kitabın sonunda, @sec:d2-answers kısmındadır ve her cevap, o beceriyi öğreten D1 ya da A1 kısmının adını verir.

12 ya da daha fazla doğru cevabınız varsa Bölüm 1 ile başlayın. Bir soruyu kaçırırsanız, bu kitabın o soruya ihtiyaç duyan bölümüne gelmeden önce cevabının adını verdiği kısmı okuyun. Soru 1-5, Bölüm 1'den itibaren gerekir. Soru 6-9, Kesim III ve Bölüm 5 için, soru 7 de ayrıca Bölüm 12 için gerekir. Soru 10 ve 11, Bölüm 8, 9 ve 12 için gerekir. Soru 12 ve 13, Bölüm 1-3 için, soru 14 ve 15 de Bölüm 6 için gerekir.

## Sayma

1. $n \ge 1$ olsun. $\{1, \dots, n\}$ kümesinin çift sayıda elemanı olan alt kümelerinden tek sayıda elemanı olan alt kümelerine bir eşleme bulun. Her türden kaç alt küme vardır?
2. $x \in S \subseteq \{1, \dots, n\}$ koşulunu sağlayan $(x, S)$ ikililerini iki yoldan sayın ve buradan $\sum_{k=0}^{n} k \binom{n}{k} = n \, 2^{n-1}$ olduğunu çıkarın.
3. E ve N adımlarıyla $(0, 0)$ noktasından $(4, 3)$ noktasına kaç kafes yolu gider? Bunların kaçı $(2, 2)$ noktasından geçer?
4. 1'den 100'e kadar olan tam sayıların kaçı 2, 3 ve 5'in hiçbirine bölünmez?
5. Bir düzensiz sıralama, sabit noktası olmayan bir permütasyondur. $\{1, \dots, n\}$ kümesinin düzensiz sıralamalarının $D_n$ sayısı için D1'deki formülü verin ve $D_4$ ile $D_5$'i hesaplayın.

## Üreteç fonksiyonlar

6. $a_0 = 0$, $a_1 = 1$ ve $n \ge 2$ için $a_n = 5a_{n-1} - 6a_{n-2}$ olsun. $A(x) = \sum_{n \ge 0} a_n x^n$ üreteç fonksiyonunu iki polinomun oranı olarak, sonra da $a_n$ için bir formül bulun.
7. Dört U harfi ve dört D harfi olan kaç kelimenin her önekinde en az D harfi kadar U harfi vardır? $C_n$ Catalan sayısının formülünü ve $C(x)$ üreteç fonksiyonunun sağladığı denklemi verin.
8. 6'nın bütün parçaları tek sayı olan bölüntülerini ve parçaları birbirinden farklı olan bölüntülerini listeleyin. $n$'nin bölüntülerinin üreteç fonksiyonunu sonsuz bir çarpım olarak yazın.
9. $\{1, \dots, n\}$ kümesinin her permütasyonu, bir sabit noktalar kümesi ile geri kalan elemanların bir düzensiz sıralamasından oluşur. Bunu kullanarak $n! = \sum_{k=0}^{n} \binom{n}{k} D_{n-k}$ olduğunu ve düzensiz sıralama sayılarının üstel üreteç fonksiyonunun $\hat{D}(x) = E(-x) / (1 - x)$ olduğunu gösterin; burada $E(x) = \sum_{n \ge 0} x^n / n!$.

## Bölüntüler ve ağaçlar

10. $k = 1, 2, 3, 4$ için $S(4, k)$ ikinci tür Stirling sayılarını ve $B_4$ Bell sayısını hesaplayın. $S(n, k)$ için indirgeme bağıntısını yazın.
11. Köşe kümesi $\{1, 2, 3, 4\}$ olan kaç ağaç vardır? Köşe kümesi $\{1, 2, 3, 4, 5\}$ ve ayrıtları $12$, $23$, $24$ ve $45$ olan ağacın Prüfer kodunu bulun.

## Doğrusal cebir

12. $3 \times 3$ bir matrisin determinantını $\{1, 2, 3\}$ kümesinin altı permütasyonu üzerinden işaretli bir toplam olarak yazın. Bu toplamla, köşegeninde 0 ve öteki bütün yerlerinde 1 olan matrisin determinantını hesaplayın ve sıfır olmayan terimleri hangi permütasyonların verdiğini söyleyin.
13. $\{1, 2, 3, 4\}$ kümesinin $w$ permütasyonu için $w(1), \dots, w(4)$ sırasıyla $2, 4, 1, 3$'tür. İnversiyonlarını sayın, işaretini bulun ve devir gösterimiyle yazın.
14. $A$, köşeleri 1, 2 ve 3, ayrıtları $12$ ve $23$ olan yolun komşuluk matrisi olsun. $A^2$ ve $A^3$'ü hesaplayın. 1 köşesinden 2 köşesine giden 3 uzunluklu kaç yürüyüş vardır? Bunları listeleyin.
15. $M = \begin{bmatrix} 1 & 1 \\ 1 & 0 \end{bmatrix}$ matrisinin özdeğerlerini bulun. $F_0 = 0$, $F_1 = 1$ ve $F_{n+1} = F_n + F_{n-1}$ Fibonacci sayıları olmak üzere, $n \ge 1$ için $M^n = \begin{bmatrix} F_{n+1} & F_n \\ F_n & F_{n-1} \end{bmatrix}$ olduğunu tümevarımla ispatlayın.
