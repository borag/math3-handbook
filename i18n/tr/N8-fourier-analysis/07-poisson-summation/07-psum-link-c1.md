---
title: "İnterpolasyon ve ayrık dönüşüm"
source: content/N8-fourier-analysis/07-poisson-summation/07-psum-link-c1.md
source_hash: "6eaec33a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım, bölümü C1 cildinin trigonometrik interpolasyonuyla karşılaştırır.

## Sonlu gruplar üzerinde aynı formül {#sec:psum-c1-link link=C1}

$2\pi$ periyotlu bir fonksiyonu eşit aralıklı $N$ noktada örneklemek $N$ sayı verir ve A2'nin ayrık Fourier dönüşümünün (@def:cip-dft) $\sqrt N$'ye bölümü, bunları $N$ tane $\tilde c_k$ katsayısına dönüştürür. C1 bunlardan $p$ trigonometrik interpolasyon polinomunu, yani frekansları yaklaşık $\frac N2$'ye kadar olan dalgaların bir toplamını kurar (@def:tgi-interpolant). Bu polinom bütün örneklerden geçer (@thm:tgi-interpolant). Demek ki Kısım 7.6'nın $Sf$ serisi doğru üzerindeki bir fonksiyon için neyse, $p$ de periyodik bir fonksiyon için odur.

$\sum_k |c_k| < \infty$ olmak üzere $f(x) = \sum_k c_k e^{ikx}$ ise @thm:tgi-aliasing şunu söyler:
$$ \tilde c_k = \sum_{m \in \mathbb{Z}} c_{k + mN}, \qquad \lVert f - p \rVert_\infty \le 2 \sum_{|k| \ge N/2} |c_k| . $$
Bunlar, integrallerin yerinde toplamlarla @eq:psum-folding ve @eq:psum-aliasing-bound sonuçlarıdır: örnekler frekansları $N$ modülünde katlar ve hata, bandın dışında kalan kısmın en çok iki katıdır.

İkisini de tek bir formül kapsar: bir alt grup üzerinden toplam, o alt grup üzerinde sabit olan dalgalar üzerinden bir toplama eşittir. $\mathbb{R}$ üzerinde alt grup $\mathbb{Z}$'dir ve $\mathbb{Z}$ üzerinde $1$ olan $e^{2\pi i \xi x}$ dalgaları, $\xi \in \mathbb{Z}$ olanlardır. C1 için grup çember, alt grup $N$ örnek noktasının kümesi, dalgalar $e^{imNx}$'tir. Yukarıdaki $k = 0$ durumu $\frac1N \sum_{j=0}^{N-1} f(\frac{2\pi j}{N}) = \sum_m c_{mN}$'dir. Sonlu bir grup üzerinde formül analiz gerektirmez. $M = ND$ olsun, $a$, $\mathbb{Z}/M$ üzerinde bir fonksiyon olsun ve $\hat a(k) = \sum_{x} a(x) e^{-2\pi i k x/M}$ olsun. $D$'nin katları $N$ elemanlı bir alt grup oluşturur ve şu geçerlidir:
$$ \sum_{j=0}^{N-1} a(jD) = \frac1D \sum_{l=0}^{D-1} \hat a(lN) . $$ {#eq:psum-finite}
Gerçekten de sağda $a(x)$'in katsayısı $\frac1D \sum_l e^{-2\pi i l x/D}$'dir; bu, $D$ sayısı $x$'i böldüğünde $1$, bölmediğinde $0$'dır. Bölüm 9, sonlu değişmeli gruplar üzerindeki Fourier dönüşümünü genel olarak ele alır.

$N$ örneğin ayrık dönüşümü, tanımından hesaplanırsa $N^2$ çarpma ister; bu, $N = 1024$ için $1\,048\,576$'dır. Hızlı Fourier dönüşümü $\frac N2 \log_2 N = 5120$ çarpma gerektirir (@thm:tgi-fft-count). Kısım 9.6 işlemleri gruplar açısından yeniden sayar.

::: check chk:psum-link-c1
1. Örtüşme formülünde $N = 4$ ve $f(x) = \cos 5x$ alın. Hangi $\tilde c_k$'ler $0$'dan farklıdır ve $p$ hangi dalgadır?
2. @eq:psum-finite eşitliğini $M = 4$, $N = D = 2$ ve $a = (1, 2, 3, 4)$ için kontrol edin.
:::
