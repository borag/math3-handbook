---
title: Hazır mısınız?
source: content/P1-probability/00-front/02-p1-are-you-ready.md
source_hash: "a6987d96"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu test, bu kitabın N1 Analiz'den ve D1 Ayrık Matematik'ten kullandığı becerileri ve F1 İspatlar'dan birkaç beceriyi kontrol eder. 15 soru içerir. Soruları bilgisayar kullanmadan, kurşun kalemle çözün. Çoğu kişinin yaklaşık 40 dakikaya ihtiyacı olur. Cevaplar kitabın sonunda, @sec:p1-answers kısmındadır ve her cevap, o beceriyi öğreten kısmın adını verir.

12 ya da daha fazla soruya doğru cevap verirseniz Bölüm 1'den başlayın. Bir soruyu yapamazsanız, bu kitabın o soruyu gerektiren bölümüne gelmeden önce cevabında adı geçen kısmı okuyun. Soru 1, 2 ve 9, Bölüm 1'den; Soru 3, Bölüm 2'den; Soru 8, Bölüm 3'ten başlayarak gerekir. Soru 4 ve 5, Bölüm 4 için; Soru 11, Bölüm 3, 4 ve 6 için gerekir. Soru 10, Bölüm 5 ve 9 için; Soru 12, Bölüm 6 için; Soru 13, Bölüm 5 ve 11 için gerekir. Soru 14, Bölüm 10 ve 11 için; Soru 15, Bölüm 11 ve 12 için; Soru 6 ve 7, Bölüm 12 için gerekir.

## Sayma ve sonlu olasılık

1. Hilesiz beş madenî para atılıyor. Tam olarak iki tura gelme olasılığı nedir?
2. $1, 2, \ldots, 100$ tam sayılarından kaçı 2'ye ya da 3'e bölünür?
3. Hilesiz iki zar atılıyor. Toplamın 8 olduğu bilindiğinde, birinci zarın 6 göstermesi olasılığı nedir? “Birinci zar çifttir” ve “toplam 7'dir” olayları bağımsız mıdır?
4. $n!$ permütasyonun hepsi eşit olasılıklı olmak üzere, $\{1, 2, \ldots, n\}$ kümesinin rastgele bir permütasyonu seçiliyor. Bir sabit nokta, permütasyonun $i$'ye gönderdiği bir $i$ sayısıdır. Sabit noktaların beklenen sayısını gösterge değişkenleriyle bulun.
5. Hilesiz bir madenî para 100 kez atılıyor ve $X$ tura sayısıdır. $X$'in varyansını bulun. Chebyshev eşitsizliğini kullanarak $\mathbb{P}(|X - 50| \ge 10)$ olasılığını sınırlayın.

## İndirgeme bağıntıları ve çizgeler

6. $a_0 = 0$ ve $a_1 = 1$ olmak üzere, $n \ge 2$ için $a_n = a_{n - 1} + 2 a_{n - 2}$ indirgeme bağıntısını çözün.
7. $C_6$ döngü çizgesinde, sabit bir köşeden yeniden kendisine giden 2 uzunluğunda kaç yürüyüş vardır? $C_6$'nın uzunluğu tek sayı olan kapalı bir yürüyüşü var mıdır? $C_5$ ve $C_6$'dan hangisi iki parçalıdır?

## Kümeler ve fonksiyonlar

8. $f : A \to B$ bir fonksiyon, $T, U \subseteq B$ ve $S, S' \subseteq A$ olsun. $f^{-1}(T \cap U) = f^{-1}(T) \cap f^{-1}(U)$ ve $f^{-1}(B \setminus T) = A \setminus f^{-1}(T)$ olduğunu gösterin. Her $f$ için $f(S \cap S') = f(S) \cap f(S')$ olur mu? İspatlayın ya da bir karşı örnek verin.

## Seriler, integraller ve limitler

9. $\sum_{k \ge 1} \frac{1}{k^2}$, $\sum_{k \ge 1} \frac{1}{k}$ ve $\sum_{k \ge 1} \frac{(-1)^{k + 1}}{k}$ serilerinden hangileri yakınsar? Hangileri mutlak yakınsar?
10. $|x| < 1$ için $\sum_{k \ge 1} k x^{k - 1}$ serisinin toplamını bulun. Buradan $\sum_{k \ge 1} k \left(\frac{1}{2}\right)^k$ toplamının değerini çıkarın.
11. $\int_0^\infty x e^{-2x} \, dx$ integralini hesaplayın.
12. $\int_{-\infty}^\infty e^{-x^2} \, dx = \sqrt{\pi}$ olduğu veriliyor. $\int_{-\infty}^\infty e^{-x^2 / 2} \, dx$ integralini hesaplayın.
13. $\lim_{n \to \infty} \left(1 - \frac{3}{n}\right)^n$ limitini bulun.
14. $\ln(1 + x)$'in 0'daki Taylor açılımını $x^2$'li terime kadar, $o(x^2)$ kalanıyla yazın. Bunu kullanarak, sabit bir $t$ gerçek sayısı için $n \to \infty$ iken $\left(1 + \frac{t}{\sqrt{n}}\right)^n e^{-t \sqrt{n}}$ ifadesinin limitini bulun.
15. Stirling formülünü kullanarak, büyük $n$ için $\binom{2n}{n} / 4^n$'nin $\frac{1}{\sqrt{\pi n}}$'ye yakın olduğunu gösterin. Hilesiz bir madenî paranın 100 atışında tam olarak 50 tura gelme olasılığını tahmin edin.
