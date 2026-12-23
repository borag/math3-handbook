---
title: "Bağlantı: Fourier analizinde Poisson formülü"
source: content/T3-analytic-number-theory/02-zeta-critical-strip/10-anzf-link-n8.md
source_hash: "ea116c10"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım N8 Fourier Analizi okurları içindir. Sonraki hiçbir bölüm buna ihtiyaç duymaz.

## Fourier analizinde Poisson formülü {#sec:anzf-n8-link link=N8}

N8, Bölüm 7, Poisson formülünün kendisi hakkındadır. Bu bölümle aynı $\hat f(\xi) = \int f(x) \, e^{-2\pi i \xi x} \, dx$ integralini kullanır ve ötelemelerin toplamına $f$'nin periyodikleştirmesi der. İki şey farklıdır.

Birincisi, varsayımlar daha zayıftır. @thm:psum-poisson, $f$'nin sürekli olmasını ve bir $\delta > 0$ için hem $f$'nin hem de $\hat f$'nin en çok $C (1 + |x|)^{-1 - \delta}$ olmasını ister. Hiçbir türev gerekmez. $\hat f$'nin sönümü, ispatımızın 3. adımındaki ikinci türevin yerini alır. İspatın geri kalanı buradakiyle aynıdır.

İkincisi, formül daha çok boyutta da geçerlidir. $\mathbb{R}^n$'deki bir $L$ kafesi için @thm:psum-lattice, $f$'nin $L$ üzerinden toplamının, $\hat f$'nin $L^*$ dual kafesi üzerinden toplamının $L$'nin bir hücresinin hacmine bölümü olduğunu söyler. $L = c\mathbb{Z}$ için bu, Kısım 2.2'deki sınamanın ikinci sorusudur. Kafeslerin teta fonksiyonları $\theta(\frac1t) = \sqrt t \, \theta(t)$'ye benzer bir kural sağlar ve bu, modüler formlar teorisinin başlangıcıdır.

N5'teki fonksiyonel denklem ispatı artık tek satırda okunabilir. Gauss fonksiyonu kendi Fourier dönüşümüdür, Poisson formülü bunu $\theta$ için kurala çevirir ve $\theta$'nın $t^{s/2 - 1}$ ile çarpımının integrali kuralı $\xi(s) = \xi(1 - s)$'ye çevirir. Bölüm 4 aynısını $q$ modülündeki bir $\chi$ karakteri için yapar. Orada @cor:anzf-theta-shift içindeki $a = \frac kq$ ötelemesi ortaya çıkar ve Gauss toplamı, $k$ üzerinden $\chi(k)$ ağırlıklarıyla toplamaktan gelir.
