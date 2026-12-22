---
title: "Bağlantı: N10'da Weyl teoremi"
source: content/N8-fourier-analysis/04-series-at-work/08-fwrk-link-n10.md
source_hash: "c01057fb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım, Kısım 4.4'ü N10'un ergodik ispatıyla karşılaştırır. Sonraki hiçbir şey buna bağlı değildir.

## Eşit dağılım ve dönmeler {#sec:fwrk-n10-link link=N10}

N10, $[0, 1)$ içindeki bir diziye, her aralık terimlerden kendi payını aldığında eşit dağılımlı der (@def:erg-equidistributed). Bu, @def:fwrk-uniform-distribution tanımındaki $1$ modülünde düzgün dağılımın kesir kısımlarına uygulanmış hâlidir. N10, Weyl ölçütünü aynı üç koşulla ifade eder (@thm:erg-weyl). Oradaki (1)'den (2)'nin ve (2)'den (3)'ün çıktığını gösteren ispatlar, @thm:fwrk-weyl-criterion ispatındakilerdir. (3)'ten (2)'ye geçen adım trigonometrik polinomların yoğunluğunu kullanır; bu yoğunluk N10'da Stone-Weierstrass teoreminden, burada Fejér teoreminden gelir.

$n\alpha$ katları için N10, @eq:fwrk-geometric içindeki geometrik toplamları aynı yolla sınırlar (@eq:erg-rotation-sum). Ayrıca $n\alpha$'yı, $1$ modülünde $R_\alpha(x) = x + \alpha$ dönmesi altında $0$'ın yörüngesi olarak görür; irrasyonel $\alpha$ için bu dönmenin tek bir değişmez integrali vardır (@thm:erg-rotation). Bu tek türlü ergodiklik daha fazlasını verir: periyodu $1$ olan her sürekli $\varphi$ için $\frac1N \sum_{n} \varphi(x + n\alpha)$ ortalamaları, $x$ başlangıç noktasına göre düzgün olarak $\int_0^1 \varphi$'ye yakınsar.

N10, sayımların limitlerine ne kadar hızlı yaklaştığını da $D_N^*$ yıldız sapmasıyla ölçer (@alg:erg-discrepancy). $n = 1, \dots, 1000$ için $n\sqrt2$'nin yıldız sapması $0.0016944$'tür. Ölçütün (3) koşulundaki toplamlar onu denetler. Erdős ve Turán eşitsizliği $D_N^*$'yi, bu toplamların $1 \le k \le K$ üzerinden ağırlıklı bir toplamı artı $1/K$ mertebesinde bir terimle sınırlar [@kuipers1974, Bölüm 2]. Demek ki @eq:fwrk-geometric içindeki geometrik toplamlar, $\alpha$'nın kesirlerle ne kadar iyi yaklaşıldığına bağlı olan hızlar verir.
