---
title: "Hazır mısınız?"
source: content/D4-probabilistic-method/00-front/02-d4-are-you-ready.md
source_hash: "ca3cad07"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu test, bu kitabın D1 Ayrık Matematik, D3 Çizge Teorisi, P1 Olasılık ve P3 Olasılık Teorisi kitaplarından kullandığı becerileri kontrol eder. Testte 15 soru var. Soruları kurşun kalemle ve bilgisayar kullanmadan çözün; soru 4, 6 ve 14'te $e^x$ ve $\ln x$ için bir hesap makinesi yardımcı olur. Çoğu kişi için yaklaşık 45 dakika yeter. Cevaplar kitabın sonunda, @sec:d4-answers kısmındadır ve her cevap, o beceriyi öğreten D1, D3, P1 ya da P3 kısmını belirtir.

12 ya da daha fazla soruyu doğru yaparsanız Bölüm 1 ile başlayın. Bir soruyu yanlış yaparsanız, bu kitabın o beceriye ihtiyaç duyan bölümüne gelmeden önce cevabın belirttiği kısmı okuyun. Soru 1, 2, 7, 10, 11 ve 13, Bölüm 1'den itibaren gerekir. Soru 8, 9 ve 12, Bölüm 2 ve 6 için, soru 3, 14 ve 15 ise Bölüm 3, 4, 9 ve 11 için gerekir. Soru 4, Bölüm 4'ten itibaren, soru 5 ve 6 ise Bölüm 7-11 için gerekir.

## Beklenen değerler ve varyanslar

1. 10 kişi arasındaki 45 ikilinin her biri, öteki ikililerden bağımsız olarak 1/2 olasılıkla arkadaştır. Üçünün de birbiriyle arkadaş olduğu kişi üçlülerinin beklenen sayısını bulun. Bu sayıyı gösterge değişkenlerinin toplamı olarak yazın.
2. $X$, $n = 48$ ve $p = 1/4$ olan bir binom değişkeni olsun. Beklenen değerini ve varyansını bulun. $\mathbb{P}(X \ge 24)$ olasılığını Markov eşitsizliğiyle ve Chebyshev eşitsizliğiyle sınırlayın. Hangi sınır daha iyidir?
3. $B_1$ ve $B_2$ bağımsız hilesiz bitler ve $B_3 = B_1 + B_2 \bmod 2$ olsun. $B_1$, $B_2$, $B_3$ bitlerinin ikişerli bağımsız olduğunu ama bağımsız olmadığını gösterin. $B_1 + B_2 + B_3$ toplamının varyansını iki yoldan bulun: toplamın dağılımından ve varyansların toplamı olarak.

## Kuyruklar ve martingaller

4. 100 hilesiz para atın ve $S$, turaların sayısı olsun. $\mathbb{P}(S \ge 60)$ olasılığını Chernoff sınırı $e^{-n D(a \| p)}$ ile sınırlayın; burada $D(a \| p) = a \ln(a/p) + (1 - a) \ln((1 - a)/(1 - p))$. Bunu Chebyshev eşitsizliğinin verdiği sınırla karşılaştırın.
5. Üç hilesiz para atın. $X$, turaların sayısı olsun; $X_1$ ise ilk para tura gelirse 1, gelmezse 0 olsun. $\mathbb{E}(X \mid X_1)$ ve $\mathbb{E}(X^2 \mid X_1)$ değerlerini $X_1$'in fonksiyonları olarak bulun.
6. Bir martingal için $M_0 = 0$ ve $k = 1, \dots, 100$ için $|M_k - M_{k-1}| \le 1$ olsun. $\mathbb{P}(M_{100} \ge 30)$ ve $\mathbb{P}(|M_{100}| \ge 30)$ olasılıklarını Azuma-Hoeffding eşitsizliğiyle sınırlayın.

## Çizgeler ve turnuvalar

7. $K_6$'nın ayrıtlarının kırmızı ve mavi her boyamasında, üç ayrıtı da aynı renk olan bir üçgen bulunduğunu gösterin. $K_5$'in ayrıtlarının böyle bir üçgen içermeyen bir boyamasını verin. Bu, $R(3, 3)$ Ramsey sayısı hakkında ne söyler?
8. $C_5$ döngüsünün $\omega$ klik sayısını, $\alpha$ bağımsızlık sayısını ve $\chi$ kromatik sayısını bulun. $\chi \ge n/\alpha$ olduğunu kontrol edin.
9. 9 köşeli ve $K_4$ içermeyen bir çizgenin ayrıt sayısı en çok kaçtır? Hangi çizgenin bu kadar ayrıtı vardır ve Turán sınırı $(1 - 1/r) n^2/2$ burada ne verir?
10. $(0, 2, 2, 3, 3)$, 5 oyunculu bir turnuvanın puan dizisi midir? $(0, 1, 1, 4, 4)$ böyle bir dizi midir? Puan dizisi olan her dizi için bir turnuva verin.
11. Bir turnuvanın kralı, öteki her oyuncuya uzunluğu en çok 2 olan bir yönlü yolla ulaşan bir oyuncudur. Puanı en büyük olan bir oyuncunun kral olduğunu gösterin.
12. Petersen çizgesinin köşeleri $\{1, 2, 3, 4, 5\}$ kümesinin 2 elemanlı alt kümeleridir; iki alt küme ayrık olduklarında komşudur. Bu çizgede uzunluğu 3 ya da 4 olan bir döngü bulunmadığını gösterin ve uzunluğu 5 olan bir döngü bulun. Çizgenin çevresi kaçtır?
13. $C_4 = K_{2,2}$ döngüsünün, köşelerinde 2 renkli hangi listeler olursa olsun bu listelerden boyanabildiğini, dolayısıyla seçim sayısının 2 olduğunu gösterin. Sonra $K_{3,3}$ üzerinde, çizgenin boyanamadığı 2 renkli listeler verin.

## Limitler

14. $X$, $n = 1000$ ve $p = 0.002$ olan bir binom değişkeni olsun. Ona hangi Poisson dağılımı yaklaşır? $\mathbb{P}(X = 0)$ olasılığını Poisson yaklaşımıyla karşılaştırın.
15. $A_1, A_2, \dots$ olayları için $\mathbb{P}(A_n) = 1/n^2$ olsun. 1 olasılıkla bunlardan yalnızca sonlu tanesinin gerçekleştiğini gösterin. Olayların bağımsız olması gerekir mi? $\mathbb{P}(A_n) = 1/n$ olduğunda ne söyleyebilirsiniz?
