---
title: "Hazır mısınız?"
source: content/P4-stochastic-processes/00-front/02-p4-are-you-ready.md
source_hash: "b5245e13"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu test, bu kitabın P3 Olasılık Teorisi'nden kullandığı becerileri kontrol eder. 15 sorusu vardır. Soruları kurşun kalemle ve bilgisayarsız, elinizin altında bir normal dağılım tablosuyla çözün. Çoğu insanın yaklaşık 45 dakikaya ihtiyacı olur. Cevaplar kitabın arkasında, @sec:p4-answers kısmındadır ve her cevap, ilgili beceriyi öğreten P3 kısmını belirtir.

12 ya da daha çok soruyu doğru yaparsanız Bölüm 1'den başlayın. Bir soruyu yapamazsanız, cevabının belirttiği kısmı, bu kitabın ona ihtiyaç duyan bölümüne varmadan önce okuyun. Soru 1 ve 2 Bölüm 1'den itibaren, Soru 2 ayrıca Bölüm 11 ve 13'te gerekir. Soru 3, Bölüm 2, 7 ve 13 için gerekir. Soru 4 ve 5 Bölüm 13 için, Soru 6 ise Bölüm 5 için gerekir. Soru 7, Bölüm 9 için gerekir. Soru 8, Bölüm 3 ve 12 için, Soru 9 ise Bölüm 12 ve 13 için gerekir. Soru 10 Bölüm 8 için, Soru 11 ise Bölüm 2 ve 4 için gerekir. Soru 12 ve 13, Bölüm 5, 6 ve 7 için gerekir. Soru 14 ve 15, Bölüm 9-13 için gerekir.

## Bağımsızlık ve güçlü yasa

1. $X$ ve $Y$ bağımsız ve $(0, 1)$ üzerinde düzgün olsun. $(X, Y)$ ikilisinin dağılımı nedir? $\mathbb{P}(X + Y \le \frac12)$'yi ve $0 \le t \le 1$ için $\mathbb{P}(\max(X, Y) \le t)$'yi hesaplayın.
2. $A_1, A_2, \ldots$, $\mathbb{P}(A_n) = \frac1n$ olan bağımsız olaylar olsun. Bunlardan sonsuz tanesinin gerçekleşme olasılığı nedir? Bunun yerine $\mathbb{P}(A_n) = \frac{1}{n^2}$ olursa bu olasılık nedir? İki cevaptan hangisi bağımsızlığa ihtiyaç duyar?
3. $X_1, X_2, \ldots$ bağımsız ve ortalaması 2 olan üstel dağılıma sahip olsun. $\frac1n (X_1 + \cdots + X_n)$'nin ve $\frac1n (X_1^2 + \cdots + X_n^2)$'nin hemen hemen kesin limitlerini bulun. Bunları hangi teorem verir?

## Zayıf yakınsama ve dönüşümler

4. $\mu_n$, $\frac1n, \frac2n, \ldots, 1$ noktaları üzerindeki düzgün dağılım olsun. $\mu_n$'nin $[0, 1]$ üzerindeki düzgün dağılıma zayıf yakınsadığını gösterin. Her $\mu_n$ rasyonel sayılar kümesine 1 kütlesini, limit ise 0 kütlesini verir. Bu neden bir çelişki değildir?
5. $\mu_n = \delta_{(-1)^n}$, $(-1)^n$ noktasındaki nokta kütlesi olsun. $(\mu_n)$ ailesi sıkı mıdır? $\mu_n$ zayıf yakınsar mı? $n \ge 1$ için $N(n, 1)$ normal dağılımlarının ailesi sıkı mıdır?
6. Ortalaması $\lambda$ olan Poisson dağılımının karakteristik fonksiyonunu hesaplayın. $X$ ve $Y$, ortalamaları $\lambda$ ve $\nu$ olan bağımsız Poisson değişkenleri olmak üzere, $X + Y$'nin dağılımını bulmak için onu kullanın.

## Koşullama ve martingaller

7. $X$ ve $Y$ bağımsız ve $N(0, 1)$ dağılımlı olsun ve $S = X + Y$ olsun. $\mathbb{E}[X \mid S]$'yi ve $S = s$ verildiğinde $X$'in koşullu dağılımını bulun.
8. $\{0, 1, \ldots, 10\}$ üzerindeki basit simetrik bir rastgele yürüyüş 3'ten başlar ve 0'a ya da 10'a ilk ulaştığında durur. 10'da durma olasılığını ve durana kadar geçen ortalama zamanı bulmak için martingalleri ve isteğe bağlı durdurmayı kullanın.
9. $S_n$, $S_0 = 0$ olan basit simetrik rastgele yürüyüş olsun. $\mathbb{P}(\max_{k \le 100} \lvert S_k \rvert \ge 20)$'yi sınırlamak için Doob maksimal eşitsizliğini kullanın. Hangi alt martingali kullanırsınız?
10. Bir dallanma süreci $Z_0 = 1$ ile başlar ve her bireyin $\frac14$ olasılıkla 0, $\frac34$ olasılıkla 2 çocuğu olur. $m$, ortalama çocuk sayısı olsun. $W_n = Z_n / m^n$'nin bir martingal olduğunu gösterin ve neden hemen hemen kesin yakınsadığını söyleyin. Sürecin tükenme olasılığını bulun ve $\mathbb{P}(\lim W_n = 0)$ için bir alt sınır çıkarın.

## Markov süreçleri ve Brown hareketi

11. $\{1, 2, 3\}$ durumları üzerindeki bir zincirin geçiş matrisi şudur:
$$ P = \begin{pmatrix} \frac12 & \frac12 & 0 \\ \frac14 & \frac12 & \frac14 \\ 0 & \frac12 & \frac12 \end{pmatrix} . $$
Durağan dağılımını bulun. $X_n$'nin dağılımı her başlangıçtan ona yakınsar mı?
12. $N_t$, hızı 2 olan bir Poisson süreci ve $T_1$ ilk varışının zamanı olsun. $T_1$'in dağılımını ve ortalamasını bulun. $\mathbb{P}(N_1 = 3)$'ü hesaplayın. $N_1 = 1$ verildiğinde $T_1$'in dağılımı nedir?
13. Bir M/M/1 kuyruğunun varış hızı $\lambda = 1$ ve hizmet hızı $\mu = 2$'dir. Sistemdeki müşteri sayısının durağan dağılımını ve bunun ortalamasını bulun. Little yasasını kabul ederek, bir müşterinin sistemde geçirdiği ortalama zamanı bulun.
14. $(B_t)$ bir Brown hareketi olsun. $s, t \ge 0$ için $\operatorname{Cov}(B_s, B_t)$'yi ve $B_1 + B_4$'ün varyansını hesaplayın.
15. $0 \le s < t$ için $B_t - B_s$'nin dağılımı nedir ve bu, $B_s$'den bağımsız mıdır? $\mathbb{P}(B_3 - B_1 > 2)$'yi hesaplayın.
