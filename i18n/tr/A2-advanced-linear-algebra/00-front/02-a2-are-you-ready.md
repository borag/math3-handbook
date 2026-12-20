---
title: Hazır mısınız?
source: content/A2-advanced-linear-algebra/00-front/02-a2-are-you-ready.md
source_hash: "d06ba5dd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu test, bu kitabın A1 Doğrusal Cebir ve F1 İspatlar kitaplarından kullandığı becerileri denetler. 15 soru içerir. Soruları bilgisayar kullanmadan, kalemle çözün. Çoğu kişinin yaklaşık 40 dakikaya ihtiyacı olur. Cevaplar kitabın sonunda, @sec:a2-answers kısmındadır ve her cevap, o beceriyi öğreten A1 ya da F1 kısmının adını verir.

12 ya da daha fazla soruya doğru cevap verirseniz Bölüm 1'den başlayın. Bir soruyu yapamazsanız, bu kitabın o soruyu gerektiren bölümüne gelmeden önce cevabında adı geçen kısmı okuyun. Soru 1 ile 8 arası, Bölüm 1'den başlayarak gerekir. Soru 9 ve 10, Bölüm 4 ile 7 arası için gerekir. Soru 11 ve 12, Bölüm 8 ile 10 arası ve Bölüm 13 için gerekir. Soru 13 ile 15 arası, Bölüm 1, 2 ve 5 için gerekir.

## Sistemler ve matrisler

1. $x_1 + 2x_2 + x_3 = 1$, $2x_1 + 4x_2 + 3x_3 = 4$ sisteminin bütün çözümlerini bulun. Hangi değişken serbesttir?
2. $\begin{bmatrix} 2 & 1 \\ 5 & 3 \end{bmatrix}$ matrisinin tersini bulun ve cevabınızı bir çarpımla kontrol edin.

## Uzaylar ve boyut

3. $W$, derecesi en çok 3 olan ve $p(1) = 0$ koşulunu sağlayan $p$ polinomlarının kümesi olsun. $W$'nin, derecesi en çok 3 olan polinomların oluşturduğu $\mathcal{P}_3$ uzayının bir alt uzayı olduğunu gösterin. $W$'nin bir tabanını ve boyutunu bulun.
4. $(1, 2, 3)$, $(4, 5, 6)$ ve $(7, 8, 9)$ vektörleri doğrusal bağımsız mıdır? Değilse, katsayıların hepsi sıfır olmayacak biçimde, sıfıra eşit olan bir doğrusal bileşimlerini yazın.
5. Boyutu $4 \times 6$ olan bir $A$ matrisinin rankı 3'tür. Sütun uzayının, sıfır uzayının, satır uzayının ve $A^T$'nin sıfır uzayının boyutlarını verin.

## Doğrusal dönüşümler

6. $\mathcal{P}_2$ üzerinde $T(p) = p'$ olsun. $T$'nin $1, x, x^2$ tabanındaki matrisini yazın. $T$'nin çekirdeğini ve görüntüsünü bulun.
7. Rank-sıfırlık teoremini ifade edin. $T : \mathbb{R}^5 \to \mathbb{R}^3$ doğrusal dönüşümü örtendir. Çekirdeğinin boyutu kaçtır?
8. $P$ tersinir olmak üzere $B = P^{-1} A P$ olsun. $A$ ile $B$'nin aynı karakteristik polinoma sahip olduğunu gösterin.

## Özdeğerler

9. $A = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$ matrisinin özdeğerlerini ve özvektörlerini bulun. $D$ köşegen olmak üzere $A = PDP^{-1}$ yazın.
10. $\begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$ matrisinin köşegenleştirilebilir olmadığını gösterin. Sonra $\begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$ matrisinin özdeğerlerini karmaşık sayılar üzerinde bulun.

## Ortogonallik

11. $b = (1, 2, 3)$ vektörünün, $a = (1, 1, 1)$ vektörünün gerdiği doğru üzerindeki ortogonal izdüşümünü bulun. Sonra Gram-Schmidt yöntemini kullanarak $(1, 1, 0)$ ve $(1, 0, 1)$ vektörlerinin gerdiği düzlemin bir ortonormal tabanını bulun.
12. Gerçek simetrik matrisler için spektral teoremi ifade edin. $\begin{bmatrix} 2 & 2 \\ 2 & -1 \end{bmatrix}$ matrisi pozitif tanımlı mıdır?

## İspatlar ve sayılar

13. Öklid algoritmasıyla 84 ile 30'un en büyük ortak böleni $d$'yi bulun ve $84u + 30v = d$ olacak biçimde $u$ ve $v$ tam sayılarını bulun. Sonra 7'nin 11 modülündeki tersini bulun.
14. Tam sayılar üzerinde, 5 sayısı $a - b$'yi bölüyorsa $a \sim b$ olsun. $\sim$ bağıntısının bir denklik bağıntısı olduğunu ispatlayın ve denklik sınıflarını sıralayın.
15. $\mathbb{N}$'nin sonlu alt kümelerinin kümesinin sayılabilir olduğunu ispatlayın. Sonra $\mathbb{R}$'nin sayılamaz olduğunu gösteren yöntemin adını verin.
