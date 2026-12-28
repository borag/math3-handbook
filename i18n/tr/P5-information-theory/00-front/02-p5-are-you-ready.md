---
title: Hazır mısınız?
source: content/P5-information-theory/00-front/02-p5-are-you-ready.md
source_hash: "79784541"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu test, kitabın P1 Olasılık, N3 Gerçek Analiz, N1 Analiz ve D1 Ayrık Matematik'ten kullandığı becerileri denetler. 15 soru içerir. Soruları kalemle ve basit bir hesap makinesiyle çözün. Çoğu kişi için yaklaşık 60 dakika yeterlidir. Cevaplar kitabın sonunda, @sec:p5-answers kısmındadır ve her cevap, becerinin öğretildiği kısmı belirtir.

12 ya da daha fazla soruyu doğru yaptıysanız Bölüm 1 ile başlayın. Bir soruyu yapamadıysanız, bu kitabın o soruya ihtiyaç duyan bölümüne gelmeden önce cevabında belirtilen kısmı okuyun. 1, 2, 3, 7, 11 ve 12. sorular Bölüm 1 için gereklidir. 13 ve 14. sorular Bölüm 2 ve 7 için, 15. soru Bölüm 3 için gereklidir. 4, 6, 8 ve 10. sorular Bölüm 4 için, 5. soru Bölüm 9 için, 9. soru Bölüm 10 için gereklidir.

## Rastgele değişkenler ve ortalamalar

1. $(X, Y)$ çifti için $X \in \{1, 2\}$ ve $Y \in \{1, 2, 3\}$'tür. $X = 1$ için ortak olasılıklar 0.3, 0.1 ve 0.1'dir, $X = 2$ için 0.05, 0.25 ve 0.2'dir. $X$'in dağılımını ve $Y$'nin dağılımını bulun. $Y = 2$ verildiğinde $X$'in koşullu dağılımını bulun. $X$ ve $Y$ bağımsız mıdır?
2. Rastgele bir $X$ harfi $p(a) = \frac12$, $p(b) = \frac14$ ve $p(c) = \frac14$ olasılıklarıyla a, b ya da c'dir. $\frac{1}{p(X)}$'in ortalamasını ve $\log_2 \frac{1}{p(X)}$'in ortalamasını bulun.
3. $X$ değişkeni, her biri $\frac12$ olasılıkla, 1 ya da 3'tür. $\mathbb{E} \ln X$ ve $\ln \mathbb{E} X$'i hesaplayın. Ortalaması sonlu olan her pozitif rastgele değişken için ikisinden hangisi daha büyüktür? Sonlu sayıda değeri olan bir değişken için ne zaman eşittirler?

## Çok sayıda deneme

4. Bir para 0.1 olasılıkla bir gösterir. 1000 kez atılır ve $S$, birlerin sayısıdır. $S$'nin ortalamasını ve varyansını bulun. $\mathbb{P}(\lvert S - 100 \rvert \ge 30)$'u önce Chebyshev eşitsizliğiyle, sonra Hoeffding eşitsizliğiyle sınırlayın. 30 yerine 100 ile aynısını yapın.
5. $2^{20}$ olay vardır ve her birinin olasılığı en çok $2^{-30}$'dur. Bunlardan en az birinin gerçekleşmesi olasılığını sınırlayın. Olayların bağımsız olmasına ihtiyaç duydunuz mu?
6. $X_1, X_2, \ldots$, sonlu bir küme üzerinde aynı dağılıma sahip bağımsız harfler ve $f$ bu küme üzerinde gerçek değerli bir fonksiyon olsun. $\frac1n \sum_{i \le n} f(X_i)$ ortalamaları hangi iki anlamda ve neye yakınsar? $A_1, A_2, \ldots$ olayları için $\mathbb{P}(A_n) \le \frac{1}{n^2}$'dir. Bunlardan sonsuz çoğunun gerçekleşmesi olasılığı nedir?
7. Hilesiz bir zar atıyor ve $N$ sayısını görüyorsunuz. Sonra $N$ hilesiz para atıyorsunuz. Turaların ortalama sayısını bulun ve kullandığınız kuralın adını söyleyin.
8. Soru 4'teki $S$'yi alın. $\mathbb{P}(S \le 115)$'i merkezî limit teoremiyle yaklaşık olarak bulun. Standart normal dağılım fonksiyonu $\Phi$ için $\Phi(1.63) \approx 0.948$'i kullanabilirsiniz.
9. $X$ ve $Z$ değişkenleri bağımsız ve normaldir, ortalamaları 0, varyansları $P$ ve $N$'dir. $X + Z$'nin dağılımı nedir? Yoğunluğunu yazın. $(X + Z)^2$'nin ortalaması nedir?
10. Bir zincirin iki durumu vardır. Durum 1'den 0.9 olasılıkla 1'e, 0.1 olasılıkla 2'ye gider. Durum 2'den 0.4 olasılıkla 1'e, 0.6 olasılıkla 2'ye gider. Durağan dağılımını bulun. Uzun vadede adımların ne kadarı durum 1'den durum 2'ye gider?

## Fonksiyonlar, seriler ve kompakt kümeler

11. $t > 0$ için $f(t) = t \ln t$ olsun. $f$'nin dışbükey olduğunu gösterin. $t \to 0$ için $f(t)$'nin limitini bulun. Bütün $t > 0$ için $\ln t \le t - 1$ olduğunu ve eşitliğin yalnızca $t = 1$'de geçerli olduğunu gösterin.
12. $\sum_{k \ge 1} k \, 2^{-k} = 2$ olduğunu gösterin. Her terimi $k$ eşit sayının toplamı olarak yazın ve başka bir sırada toplayın. Buna neden izin vardır?
13. $\Delta$, $\mathbb{R}^3$'ün $p_i \ge 0$ ve $p_1 + p_2 + p_3 = 1$ olan bütün $(p_1, p_2, p_3)$ noktalarının kümesi olsun. $\Delta$ üzerindeki her sürekli gerçek değerli fonksiyonun neden bir en büyük değeri vardır? $p_i > 0$ isterseniz bu doğru kalır mı?
14. $0 < t \le 1$ için $g(t) = -t \ln t$ ve $g(0) = 0$ olsun. $g$, $[0, 1]$ üzerinde düzgün sürekli midir? Bir Lipschitz dönüşümü müdür?

## Çizgeler

15. Bağımsız bir küme, herhangi ikisi arasında ayrıt bulunmayan bir köşeler kümesidir. Boş küme de böyledir. $C_6$ döngü çizgesinin kaç bağımsız kümesi vardır? Kaç mükemmel eşlemesi vardır? Neden iki parçalı bir çizgedir?
