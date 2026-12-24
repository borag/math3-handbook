---
title: Kitap sonu değerlendirmesi
source: content/D2-combinatorics/99-back/02-d2-milestone-check.md
source_hash: "a6cda06a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kontrol kitabın dönüm noktasını sınar: bir kuvvet serisinin tersini Lagrange ters çevirme formülüyle bulabilirsiniz ve bu formülle düzlem ağaçlarını, etiketli ormanları ve verilen derecelere sahip ağaçları sayabilirsiniz. Kontrol, oraya götüren yöntemleri de sınar. Kitabın beş kesiminde, her bölüm için bir ya da iki tane olmak üzere 15 soru vardır. Soruları kurşun kalemle çözün ve kitabın programlarını yalnızca bir cevabı kontrol etmek için kullanın. Çoğu kişinin yaklaşık 90 dakikaya ihtiyacı olur. Cevaplar @sec:d2-milestone-answers kısmındadır ve her cevap, yeniden okunacak kısımların adını verir.

## Eşlemeler ve yollar

1. $n$'nin ekle-çıkar dönüşümünü kullanarak $n \ge 1$ ve $0 \le m < n$ için $\sum_{k=0}^{m} (-1)^k \binom{n}{k} = (-1)^m \binom{n-1}{m}$ olduğunu ispatlayın. Ekle-çıkar dönüşümü hangi kümeleri sabit bırakır? Sonra devir lemmasını kullanarak yedi tane $+1$ harfi ve üç tane $-2$ harfi olan, kısmi toplamlarının hepsi pozitif olan kelimeleri sayın.
2. Aşağıdaki yollar doğuya ve kuzeye birim adımlar kullanır. Lindström-Gessel-Viennot lemmasını kullanarak, biri $A_1 = (0, 1)$ noktasından $B_1 = (2, 3)$ noktasına, biri $A_2 = (1, 0)$ noktasından $B_2 = (3, 2)$ noktasına giden ve hiçbir ortak noktası olmayan yol ikililerini sayın. $A_1$ noktasından $B_2$ noktasına giden bir yol, $A_2$ noktasından $B_1$ noktasına giden bir yolla neden her zaman kesişir? Sayınızı $a = b = c = 2$ için MacMahon'un kutu formülüyle karşılaştırın.
3. $C_k$ bir Catalan sayısı olmak üzere $\det(C_{i+j})_{i,j=0}^{2}$ ve $\det(C_{i+j+2})_{i,j=0}^{1}$ değerlerini hesaplayın. İlk determinant için, lemmanın saydığı tek kesişmeyen yol ailesini tarif edin.

## Permütasyonlar ve bölüntüler

4. $w = 31524$ için $\operatorname{inv}(w)$ değerini, $L(w)$ Lehmer kodunu, iniş kümesini ve $\operatorname{maj}(w)$ değerini bulun. $[4]$ kümesinin kaç permütasyonunun tek bir inişi vardır ve kaç permütasyonunun tek bir aşımı vardır? $\operatorname{maj}(w) = 2$ olan kaç $w \in S_4$ vardır? Liste yapmayın, bir teorem kullanın.
5. Gauss binom katsayısı $\binom{4}{2}_q$ değerini $q$ cinsinden bir polinom olarak hesaplayın. Katsayılarını bir kutudaki bölüntülerin sayısı olarak okuyun ve bu bölüntüleri listeleyin. Sonra $\mathbb{F}_2^4$ uzayının 2 boyutlu alt uzaylarının sayısını bulun.
6. 7'nin ve 8'in, parçaları birbirinden farklı olan bölüntülerini listeleyin. Her durumda, çift sayıda parçası olanların sayısıyla tek sayıda parçası olanların sayısını karşılaştırın ve sonucu beşgen sayı teoremiyle açıklayın. Sonra $p(0), \dots, p(9) = 1, 1, 2, 3, 5, 7, 11, 15, 22, 30$ değerlerinden Euler'in indirgeme bağıntısıyla $p(10)$ değerini hesaplayın.

## Üreteç fonksiyonlar

7. $t_n$, $3 \times n$ boyutlu bir şeridin domino döşemelerinin sayısı olsun. $n$ tek sayı ise neden $t_n = 0$ olur? $t_n = 4 t_{n-2} - t_{n-4}$ indirgeme bağıntısından $t_4$ ve $t_6$ değerlerini hesaplayın ve $m$ büyürken $t_{2m}$ dizisinin büyüme hızını bulun.
8. Sembolik yöntemi kullanarak $n$'nin bütün parçaları tek sayı olan bileşimlerinin üreteç fonksiyonunu ve $n = 6$ için bunların sayısını bulun. Sonra $n$'nin bütün parçaları en çok 3 olan bölüntülerinin üreteç fonksiyonunu ve $n = 6$ için bunların sayısını bulun.
9. $[n]$ kümesinin involüsyonlarının üstel üreteç fonksiyonunu ve $[5]$ kümesinin involüsyonlarının sayısını bulun. Sonra bütün etiketli çizgelerin serisinin logaritmasını kullanarak $[4]$ üzerindeki bağlantılı etiketli çizgelerin sayısını bulun.

## Sıra ve simetri

10. Bölenlerin sıralamasında $\mu(1, 12)$ ve $\mu(1, 30)$ değerlerini, $\Pi_4$ bölüntü kafesinde de $\mu(\hat{0}, \hat{1})$ değerini bulun. Sonra Möbius ters çevirmesini kullanarak iki harfli bir alfabe üzerindeki, uzunluğu 6 olan Lyndon kelimelerini sayın.
11. 2 renkte 6 boncuklu kolyeleri sayın; bir çevirmeyle birbirinden elde edilen iki kolye aynı sayılır. Sonra yansımaya da izin verilen bilezikleri sayın.
12. $S_4$ grubunun 6 köşe çiftine etkisinin devir indeksini yazın. Bunu kullanarak izomorfizma farkıyla 4 köşeli çizgelerin sayısını ve yine izomorfizma farkıyla 4 köşeli ve 3 ayrıtlı çizgelerin sayısını bulun.

## Asimptotik ve ters çevirme

13. $n$'nin her parçası 1 ya da 2 olan bileşimlerinin üreteç fonksiyonu $1/(1 - x - x^2)$ ifadesidir. Baskın kutbunu bulun ve bileşimlerin sayısı için bir asimptotik formül verin. Sonra $[4]$ kümesinin sıralı küme bölüntülerinin sayısı olan $a_4$ değerini $n! / \bigl(2 (\log 2)^{n+1}\bigr)$ tahminiyle karşılaştırın. Son olarak, $e^x$ için eyer noktası sınırını kullanarak $n! \ge (n/e)^n$ olduğunu ispatlayın.
14. $T(x) = x \, (1 + T(x))^3$ olsun. Lagrange ters çevirme formülünü kullanarak $[x^n] \, T$ ve $[x^3] \, T^2$ değerlerini bulun ve $[x^n] \, T$ değerinin neyi saydığını söyleyin. Sonra 3 çocuklu iki düğümü, 1 çocuklu bir düğümü olan ve çocuklu başka düğümü olmayan düzlem ağaçlarını sayın.
15. $T = x e^T$ denklemini ve Lagrange ters çevirme formülünü kullanarak Cayley formülünü yeniden ispatlayın. Sonra $[5]$ üzerindeki 2 ağaçlı köklü ormanları ve $[6]$ üzerinde $1, \dots, 6$ köşelerinin dereceleri $3, 2, 2, 1, 1, 1$ olan ağaçları sayın.

## Nereden başlamalı

12 ya da daha fazla soruyu doğru yaparsanız dönüm noktasına ulaşmışsınız demektir. O zaman @sec:d2-where-next kısmındaki kitaplara geçin. Bir kesimde soru kaçırırsanız, cevaplarının adını verdiği kısımları yeniden okuyun ve o kesimin sorularını bir hafta sonra yeniden çözün.
