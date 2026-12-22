---
title: İntegral olarak beklenen değer ve yakınsaklık teoremleri
source: content/P3-probability-theory/02-expectation-integral/index.md
source_hash: "be32baa0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$U$, $(0, 1)$ üzerinde düzgün olsun ve $X_n = n \, \mathbf{1}\{U < 1/n\}$ alalım. Her $n$ için ortalama $\mathbb{E}[X_n] = n \cdot \frac1n = 1$ olur. Sabit her $U > 0$ için $n > 1/U$ olur olmaz $X_n = 0$ olur, bu yüzden $X_n$ hemen hemen kesin olarak $0$'a yakınsar. Limitin ortalaması $0$'dır, $X_n$'lerin ortalamaları ise $1$'de kalır. @fig:pexp-opening içindeki resim kütlenin nereye gittiğini gösterir.

::: figure fig:pexp-opening {fig=p3-pexp-opening width=1.0 panels=2}
$X_n = n \, \mathbf{1}\{U < 1/n\}$ sivri uçları. (a) $(0, 1)$ örnek uzayı üzerinde fonksiyon olarak $X_2$, $X_4$ ve $X_8$, alanı $1$ olan bloklardır. (b) Tohum $1$ ile simüle edilen $4000$ noktada, $X_n > 0$ olan noktaların oranı $1/n$ gibi azalır, $X_n$'nin örneklem ortalaması ise $1$ düzeyi çevresinde sıçrar.
:::

Demek ki rastgele değişkenlerin limiti ile ortalamalarının limiti birbirinden farklı olabilir. Bu bölüm, ikisinin ne zaman aynı olduğunu söyler. P1'deki beklenen değer, N6'daki integralin olasılığa göre alınmış hâlidir. Bu yüzden N6'daki yakınsaklık teoremleri hemen uygulanır. Yeni fikir düzgün integrallenebilirliktir: ortalamanın hiçbir kısmı, sivri uçlarda olduğu gibi, büyük değerlere kaçmaz. Bununla Vitali teoremi, olasılıkta yakınsamanın ortalamaların yakınsamasını ne zaman verdiğini tam olarak söyler.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir ortalamayı örnek uzay üzerinde ya da dağılıma göre hesaplamak ve değişken değiştirme formülünü ispatlamak;
- Markov, Chebyshev, Jensen, Hölder ve Lyapunov eşitsizliklerini ve ortalama için kuyruk formülünü kullanmak;
- limit ile beklenen değerin yer değiştirip değiştiremeyeceğine karar vermek;
- bir ailenin düzgün integrallenebilirliğini kuyruk ortalamalarıyla, $L^p$ içindeki bir sınırla ya da de la Vallée Poussin ölçütüyle test etmek;
- yakınsama türlerinin diyagramını, geçerli olmayan her ok için bir karşı örnekle çizmek;
- olasılığı bir yoğunlukla değiştirmek ve yeni olasılık altında ortalamaları hesaplamak.

## Ön koşullar

P1'den beklenen değeri ve eşitsizliklerini (Bölüm 4) ve üç yakınsama türünü (Bölüm 10) bilmeniz gerekir. N6'dan integrali (Bölüm 5), yakınsaklık teoremlerini ve düzgün integrallenebilirliği (Bölüm 6), Tonelli teoremini (Bölüm 7) ve Hölder ve Jensen eşitsizlikleriyle $L^p$ uzaylarını (Bölüm 8) bilmeniz gerekir. @sec:pexp-change-measure, N6, Bölüm 9'daki Radon-Nikodym teoremini hatırlatır. Bölüm 1'den rastgele değişkenleri, dağılımlarını ve kantil dönüşümünü bilmeniz gerekir.
