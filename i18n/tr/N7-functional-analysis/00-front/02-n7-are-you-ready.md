---
title: Hazır mısınız?
source: content/N7-functional-analysis/00-front/02-n7-are-you-ready.md
source_hash: "9f11887c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu test, bu kitabın N6 Ölçü ve A2 İleri Doğrusal Cebir kitaplarından, ayrıca bunların kapanışındaki N3 Gerçek Analiz ve G1 Topoloji kitaplarından kullandığı becerileri kontrol eder. Testte 15 soru var. Kalemle çözün, bilgisayar kullanmayın. Çoğu kişinin yaklaşık 45 dakikaya ihtiyacı olur. Cevaplar kitabın sonunda, @sec:n7-answers içinde yer alır ve her cevap, o beceriyi öğreten N6, A2, A1, N3 ya da G1 kısmını belirtir.

12 ya da daha fazla soruyu doğru yaptıysanız Bölüm 1 ile başlayın. Bir soruyu yapamadıysanız, bu kitabın o soruya ihtiyaç duyan bölümüne gelmeden önce cevabının belirttiği kısmı okuyun. 1 ile 3 arasındaki sorular Bölüm 1'den itibaren, 4. soru Bölüm 2'den itibaren gerekir. 5, 9, 10 ve 11. sorular Bölüm 3 ve 4 için, 13. soru Bölüm 5 için gerekir. 14 ve 15. sorular Bölüm 7 için, 6, 7, 8 ve 12. sorular Bölüm 8 ile 10 arası için gerekir.

## Ölçü ve integral

1. $[0, 1]$ aralığında $f(x) = x$ olsun. $\|f\|_1$, $\|f\|_2$ ve $\|f\|_\infty$ değerlerini bulun.
2. $[1, \infty)$ üzerinde $f(x) = 1/x$ fonksiyonunun $L^2$ içinde olduğunu ve $L^1$ içinde olmadığını gösterin.
3. $[0, 1]$ üzerinde $f(x) = x$ ve $g(x) = 1 - x$ için $p = q = 2$ olan Hölder eşitsizliğini yazın. İki tarafı da hesaplayın.
4. $L^2[0, 1]$ içinde $x^2$'ye en yakın $a + bx$ fonksiyonunu bulun. Farkın $1$'e ve $x$'e ortogonal olduğunu kontrol edin.
5. $\Lambda f = f(0) + \int_0^1 f(x) \, dx$ fonksiyoneli $C[0, 1]$ üzerinde pozitif ve doğrusaldır. $\Lambda f = \int f \, d\mu$ olacak şekilde $\mu$ ölçüsünü bulun. $\Lambda$'nın sup normuna göre normu nedir?

## Doğrusal cebir

6. $A$, satırları $(1, i)$ ve $(2, 1 + i)$ olan matris olsun. Eşleniği olan $A^*$'ı bulun. A2'deki iç çarpım için $\langle Ae_2, e_1 \rangle = \langle e_2, A^* e_1 \rangle$ eşitliğini kontrol edin.
7. $A$, satırları $(0, 2)$ ve $(1/2, 0)$ olan matris olsun. Özdeğerlerini, spektral yarıçapını ve $\mathbb{R}^2$ üzerindeki Öklid normuna göre operatör normunu bulun. $\|A^k\|^{1/k}$ değerini hesaplayın ve $k \to \infty$ iken limitini bulun.
8. Satırları $(2, 1, 0)$, $(1, 2, 1)$ ve $(0, 1, 2)$ olan matrisin özdeğerlerini bulun. $x_2 = 0$ olan her sıfırdan farklı vektörde Rayleigh bölümünün $2$ olduğunu gösterin. Bu olgudan ortadaki özdeğeri bulmak için Courant ve Fischer teoremini kullanın.
9. $e_1, e_2, e_3$, $\mathbb{R}^3$'ün standart tabanı olsun. $\mathbb{R}^3$'ün ikinci dualinin bir tabanını verin ve bunun dual tabanla nasıl ilişkili olduğunu söyleyin.

## Gerçek analiz

10. Sup normlu $C[0, 1]$ üzerinde $(Tf)(x) = \int_0^1 xy f(y) \, dy$ olsun. $T$'nin normunu ve normun elde edildiği bir fonksiyonu bulun.
11. $A$, her elemanı $1/4$ olan $2 \times 2$ matris olsun. Öklid normuna göre $\|A\| = 1/2$ olduğunu ve $A^2 = A/2$ olduğunu gösterin. $(I - A)^{-1}$ için Neumann serisinin toplamını bulun ve $\|(I - A)^{-1}\|$ değerini $1/(1 - \|A\|)$ sınırıyla karşılaştırın.
12. $[0, 1]$ üzerinde $n = 1, 2, 3, \ldots$ için $x^n$ fonksiyonlarının sınırlı fakat eş sürekli olmayan bir aile oluşturduğunu gösterin. Eş süreklilik hangi noktada bozulur?
13. $[0, 1]$ içinde hiçbir yerde yoğun olmayan ve sonsuz sayıda noktası olan kapalı bir alt küme verin. Bu küme neden hiçbir yerde yoğun değildir?

## Topoloji

14. Çarpım topolojisiyle $[0, 1]^{[0, 1]}$ uzayının neden kompakt olduğunu açıklayın. $t \in [0, 1)$ için $f_n(t)$, $t$'nin bir yerden sonra hep 1 olmayan ikili açılımındaki $n$-inci basamak olsun ve $f_n(1) = 0$ olsun. $(f_n)$ dizisinin hiçbir alt dizisinin yakınsamadığını gösterin. Bu neden uzayın metriklenebilir olmadığını ispatlar?
15. Çarpım topolojisiyle $[0, 1]^{\mathbb{N}}$ uzayının neden kompakt olduğunu açıklayın. $[0, 1]^{\mathbb{N}}$ içindeki bir nokta dizisinin ancak ve ancak her koordinat yakınsıyorsa yakınsadığını gösterin. Sonra köşegen yönteminin her dizinin yakınsak bir alt dizisini nasıl bulduğunu açıklayın.
