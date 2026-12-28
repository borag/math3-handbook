---
title: Kitap sonu değerlendirmesi
source: content/S21-counting-and-probability/99-back/01-s21-milestone-check.md
source_hash: "8baf0370"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kontrol kitabın dönüm noktasını sınar. Permütasyon ve kombinasyonla sıralamaları ve seçimleri sayabilir, $(a + b)^n$ ifadesini binom teoremiyle açabilir, koşullu olasılık, Bayes kuralı ve binom dağılımıyla olasılıkları hesaplayabilirsiniz. Kontrolde her bölüm için bir ya da iki olmak üzere 15 soru var. Kalem ve kâğıt, büyük sayılar için de bir hesap makinesi kullanın. Her olasılığı kesir olarak verin, kesir basit değilse ondalık gösterimle de verin. Çoğu kişi için yaklaşık 75 dakika gerekir. Cevaplar @sec:s21-answers kısmındadır ve her cevap, kitabın yeniden okunacak kısmını belirtir.

## Sayma

1. Bir parolada 6 karakter var. Her karakter, İngiliz alfabesinin 26 küçük harfinden biri ya da 10 rakamdan biridir. Kaç parola vardır? Bunlardan kaçında hiç rakam yoktur? Kaçında en az bir rakam vardır?
2. 8 koşucu birinci, ikinci ve üçüncü sırayı kaç farklı biçimde alabilir? 6 kişi yuvarlak bir masaya, yalnızca masa çevresindeki sıra önemliyse, kaç farklı biçimde oturabilir?
3. BANANA kelimesinin altı harfinin hepsini kullanarak kaç farklı dizgi oluşturabilirsiniz?
4. 7 kadın ve 5 erkek arasından 4 kişilik bir kurul seçiliyor. Kaç kurul vardır? Bunlardan kaçında tam olarak 2 kadın vardır? Kaçında en az bir erkek vardır?
5. Bir el, 52 kartlık bir desteden çekilen 5 karttır. Kaç elde tam olarak iki as vardır? Böyle bir elin olasılığını bulun.
6. 10 özdeş şeker 4 çocuğa kaç farklı biçimde verilebilir? Her çocuk en az bir şeker alıyorsa kaç farklı biçimde verilebilir?

## Pascal üçgeni ve binom teoremi

7. Pascal üçgeninin 6. satırını yazın. Sonra, $1 \le k \le n - 1$ için $\binom{n}{k} = \binom{n-1}{k-1} + \binom{n-1}{k}$ eşitliğinin neden doğru olduğunu kurul sayarak açıklayın.
8. Bir kafes üzerindeki yol, bir birim sağa ya da yukarı adımlarla $(0, 0)$ noktasından $(5, 3)$ noktasına gider. Kaç yol vardır? Bunlardan kaçı $(2, 1)$ noktasından geçer?
9. $(2x - 1)^7$ ifadesinde $x^3$'ün katsayısını bulun. Sonra binom teoremini kullanarak $\binom{n}{0} + \binom{n}{1} + \dots + \binom{n}{n} = 2^n$ olduğunu ispatlayın.

## Tümleyenler ve içerme-dışlama

10. 1'den 1000'e kadar olan sayılardan kaçı 3'e, 5'e veya 7'ye bölünür?

## Olasılık

11. İki hilesiz zar atılıyor. Zarlardan en az biri 6 geldiğine göre, toplamın 8 olma olasılığını bulun.
12. $A$ ve $B$ olayları bağımsızdır, $P(A) = 0.4$ ve $P(B) = 0.5$. $P(A \cap B)$ ve $P(A \cup B)$ değerlerini bulun. Olasılıkları 0.4 ve 0.5 olan iki ayrık olay bağımsız olabilir mi? Bir gerekçe verin.
13. Bir hastalık, bir kasabadaki insanların $\%1$'ini etkiliyor. Bu hastalık için yapılan test, hasta insanların $\%90$'ında ve sağlıklı insanların $\%5$'inde pozitif çıkıyor. Kasabadan bir kişinin testi pozitif çıkıyor. Bu kişinin hasta olma olasılığını bulun.
14. Hilesiz bir madenî para 3 kez atılıyor ve $X$ tura sayısıdır. $X$'in dağılımını verin, $E(X)$ ve $\operatorname{Var}(X)$ değerlerini bulun. Hilesiz bir zar 60 kez atılıyor. Altı gelme sayısının beklenen değerini bulun.
15. Bir testte 10 soru var, her sorunun 4 seçeneği ve tek bir doğru cevabı var. Bir öğrenci her cevabı rastgele tahmin ediyor. Tam olarak 3 doğru cevap olasılığını ve en az bir doğru cevap olasılığını bulun. Beklenen doğru cevap sayısını bulun.
