---
title: Hazır mısınız?
source: content/C7-combinatorial-optimization/00-front/02-c7-are-you-ready.md
source_hash: "c349db25"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu test, kitabın C4 Optimizasyon, D3 Çizge Teorisi, D1 Ayrık Matematik, D12 Algoritmalar, A1 Doğrusal Cebir ve P1 Olasılık'tan kullandığı becerileri denetler. 15 soru içerir. Soruları kalemle ve bilgisayarsız çözün. Çoğu kişi için yaklaşık 60 dakika yeterlidir. Cevaplar kitabın sonunda, @sec:c7-answers kısmındadır ve her cevap, becerinin öğretildiği kısmı belirtir.

12 ya da daha fazla soruyu doğru yaptıysanız Bölüm 1 ile başlayın. Bir soruyu yapamadıysanız, bu kitabın o soruya ihtiyaç duyan bölümüne gelmeden önce cevabında belirtilen kısmı okuyun. 7, 12 ve 13. sorular Bölüm 1 için, 1, 2, 3 ve 4. sorular Bölüm 2 için gereklidir. 10. soru Bölüm 3 için, 11. soru Bölüm 4 için, 6 ve 8. sorular Bölüm 5 için gereklidir. 9. soru Bölüm 8 için, 15. soru Bölüm 4 ve 10 için, 5 ve 14. sorular Bölüm 11 için gereklidir.

## Doğrusal programlar ve dışbükeylik

1. $x + y \le 4$, $x + 3y \le 6$, $x \ge 0$ ve $y \ge 0$ koşulları altında $2x + 3y$'yi maksimize edin. Dual programı yazın ve cevabınızın en iyisi olduğunu onun çözümlerinden biriyle ispatlayın.
2. $x \ge 0$, $y \ge 0$, $x + 2y \ge 2$ ve $2x + y \ge 2$ ile verilen kümenin bütün uç noktalarını bulun. Bu küme bir politop mudur? $x + y$ nerede en küçüktür?
3. Hiçbir sayı ikilisinin $x + y \le 2$, $-x + 2y \le -1$ ve $-y \le -1$'i aynı anda sağlamadığını gösterin. Üç eşitsizlik için, bunu bir satırda ispatlayan çarpanlar bulun ve böyle çarpanların her zaman var olduğunu söyleyen lemmanın adını verin.
4. 1. sorunun programına $x \le 5$ koşulunu ekleyin. Yeni bir hesap yapmadan, en iyi çözümün ne olduğunu ve bu koşulun değişkeninin dual programda hangi değeri aldığını söyleyin. Hangi kuralı kullanıyorsunuz?
5. $\begin{pmatrix} 1 & t \\ t & 1 \end{pmatrix}$ matrisi hangi $t$'ler için pozitif yarı tanımlıdır? Bu matrisler üzerinden $t$'yi minimize eden yarı tanımlı programı düşünün. Onun duali, $\begin{pmatrix} -y_1 & 1/2 \\ 1/2 & -y_2 \end{pmatrix}$ pozitif yarı tanımlı olacak biçimde toplamı en büyük olan $y_1$ ve $y_2$ sayılarını ister. Dualin, bulduğunuz en küçük $t$'yi ispatlayan bir çözümünü bulun.

## Çizgeler

6. Ortak köşesi olmayan üç üçgen ve bir $v$ köşesi daha alın. $v$'yi her üçgenin bir köşesiyle birleştirin. On köşeli bu çizgenin bir en büyük eşlemesinin kaç ayrıtı vardır? Bunu hangi köşe kümesi ispatlar?
7. İki parçalı bir çizgede iki tarafın da $n$ köşesi vardır ve her köşenin üç ayrıtı vardır. Çizgenin bir mükemmel eşlemesi olduğunu ispatlayın. Bir en küçük köşe örtüsünün kaç köşesi vardır?
8. Bağlantılı bir çizgede derecesi tek sayı olan tam olarak dört köşe vardır. Bir yürüyüşte her ayrıttan tam olarak bir kez geçebilir misiniz? Ortak ayrıtı olmayan iki yürüyüşün, her ayrıtı bir kez kullanmaya yettiğini gösterin.

## Algoritmalar

9. Bir yolun sırayla, ağırlıkları 2, 3 ve 2 olan üç ayrıtı $a$, $b$ ve $c$ vardır. Açgözlü algoritma her zaman hâlâ sığan en ağır ayrıtı alırsa hangi eşlemeyi bulur? En iyisi hangisidir? Bir çizgenin eşlemelerinin genel olarak bir matroidin bağımsız kümeleri olmadığını bu ayrıtlarla gösterin.
10. Bir yönlü çizgenin yayları, maliyeti 4 olan $s \to a$, 2 olan $s \to b$, $-1$ olan $b \to a$, 3 olan $a \to t$ ve 6 olan $b \to t$'dir. $s$'den $a$'ya ve $t$'ye uzaklıkları bulun. Toplamı negatif olan bir döngü varsa uzaklıklara ne olur ve bunu hangi algoritma fark eder?
11. Bir ağın yayları, kapasitesi 3 olan $s \to a$, 2 olan $s \to b$, 1 olan $a \to b$, 1 olan $a \to t$ ve 3 olan $b \to t$'dir. $s$'den $t$'ye değeri en büyük olan bir akış ve bunu ispatlayan bir kesim bulun.
12. Bir problemin NP-tam olması ne demektir? “Bu çizgenin en çok $k$ köşeli bir köşe örtüsü vardır” cümlesi için bir sertifika verin. Cümle yanlışsa her zaman kısa bir sertifika var mıdır?
13. Üç eşyanın ağırlıkları 2, 3 ve 4, değerleri 3, 4 ve 6'dır. 6 ağırlığını taşıyan bir çantaya bunların hangilerini koyarsınız? $n$ eşya ve $W$ sınırı için dinamik program yaklaşık $nW$ adım sürer. Bu, girdinin uzunluğuna göre neden polinom değildir?

## Matrisler ve şans

14. $\begin{pmatrix} 2 & -1 & -1 \\ -1 & 2 & -1 \\ -1 & -1 & 2 \end{pmatrix}$ matrisinin pozitif yarı tanımlı olduğunu gösterin ve özdeğerlerini bulun. Düzlemde, iç çarpımları matrisin elemanları olan üç vektör bulun.
15. $m$ ayrıtlı bir çizgenin her köşesi, hilesiz bir paranın atılmasıyla sola ya da sağa gider. Ortalama olarak kaç ayrıtın uçları iki farklı taraftadır? Bu, köşelerin en az bir bölünüşünün en az $m/2$ ayrıtı ayırdığını neden gösterir?
