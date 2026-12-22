---
title: "Örnekler ve sınıflandırma"
source: content/N9-partial-differential-equations/01-examples-classification/index.md
source_hash: "098a7372"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İnce bir metal çubuk $[0, \pi]$ aralığı boyunca uzanıyor ve iki ucu $0$ sıcaklığında tutuluyor. Sıcaklığı daha sonraki bir anda bilmek için şimdi neyi bilmeniz gerekir? @fig:pcl-opening içindeki resim, başlangıçtaki sıcaklıkları farklı olan üç çubuğu gösteriyor. Isının denklemi üçü için de aynıdır ve başlangıç verilmeden sıcaklığı belirlemez.

::: figure fig:pcl-opening {fig=n9-pcl-opening width=0.95}
Uçları $0$ sıcaklığında tutulan bir çubuğun üç sıcaklığı. (a) $t = 0$ anında: $\sin x$, $\sin x + \frac12 \sin 3x$ ve $\sin x - \frac12 \sin 2x$. (b) Denklem $u_t = u_{xx}$ iken aynı çubuklar $t = 0.4$ anında. $\sin 3x$ parçası neredeyse yok olmuştur, $\sin 2x$ parçası ise küçüktür.
:::

Bir kısmi diferansiyel denklem, çok değişkenli bir fonksiyon ile onun kısmi türevleri arasında bir denklemdir. $m$ mertebeli bir adi denklem için, bir noktadaki değer ve $m - 1$ türev bir çözümü seçer. Bir kısmi denklem için doğru veriler denkleme bağlıdır: bütün sınırda, tek bir anda ya da ikisinde birden verilebilirler. Yanlış verilerle küçük bir hata sınırsız büyüyebilir.

Bu bölüm, cildin denklemlerini en yüksek mertebeli türevlerinin cebirine göre ayırır. Her tip için, hangi verilerin, veriler az değişince az değişen tek bir çözüm verdiğini sorar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir denklemin mertebesini ve sınıfını bulmak;
- taşıma, ısı, dalga ve Laplace denklemlerini bir denge yasasından türetmek;
- ikinci mertebeden bir denklemin tipini bulmak ve onu iki değişkende kanonik biçime getirmek;
- bir baş sembolü ve onun karakteristik yüzeylerini hesaplamak;
- Laplace denklemi için Cauchy probleminin iyi konulmuş olmadığını göstermek;
- doğrusal sistemler için Cauchy-Kovalevskaya teoremini, ispatın verdiği zaman aralığıyla birlikte ispatlamak;
- analitik verilerle ısı denkleminin neden ıraksak bir kuvvet serisi olabileceğini açıklamak.

## Ön koşullar

N2'den Schwarz teoremini (@thm:schwarz), zincir kuralını (@thm:chain-rule-rn), ters fonksiyon teoremini (@thm:inverse-function) ve diverjans teoremini (@thm:gauss-general) bilmeniz gerekir. N4'ten adi denklemler için varlık teoremini ve başlangıç değerine pürüzsüz bağımlılığı (@thm:exu-picard-lindelof, @cor:dep-ck) bilmeniz gerekir. N5'ten Cauchy kestirimlerini ve holomorf fonksiyon serilerini (@thm:cif-estimates, @cor:cif-series) bilmeniz gerekir. Kısım 1.4 spektral teoremi ve Sylvester'ın eylemsizlik yasasını (@thm:spectral-real, @thm:form-sylvester) kullanır. Kısım 1.5, N8'deki çember üzerindeki ısı denklemini (@thm:fwrk-heat), bir alıştırma da N5'in yansıma ilkesini (@thm:harm-schwarz-reflection) kullanır.

Alt indisler kısmi türevlerdir: $u_t = \partial u/\partial t$ ve $u_{xy} = \partial^2 u / \partial y \, \partial x$. $x \in \mathbb{R}^n$ için $\nabla u$ gradyanı ve $\Delta u = \sum_j u_{x_j x_j}$ [[laplacian]] yalnızca uzay değişkenlerini kullanır. $U$, $\mathbb{R}^n$'de bir açık kümedir.
