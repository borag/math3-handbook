---
title: Özet
source: content/P3-probability-theory/09-conditional-expectations/summary.md
source_hash: "a5e6f869"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Olasılığı pozitif olan olaylardan oluşan bir bölüntüde $\mathbb{E}[X \mid \mathcal{G}]$, $X$'in her hücredeki ortalamasıdır (@prop:cexp-partition, @alg:cexp-partition). Genel durumda ise @eq:cexp-defining tanımlayıcı özelliğini sağlayan $\mathcal{G}$-ölçülebilir değişkendir ve hemen hemen kesin olarak tektir. Açılış örneğinde $k = 4$'ten itibaren, ikili dilimlerle verilen bilginin her yeni düzeyinde hata yarıya iner.
- $X \in L^2$ için $\mathbb{E}[X \mid \mathcal{G}]$, $L^2(\mathcal{G})$ kapalı alt uzayı üzerine ortogonal izdüşümdür (@thm:cexp-l2-projection) ve bu yüzden ortalama karede en iyi kestiricidir (@prop:cexp-best-predictor). Kırpma ve monoton yakınsaklık bunu $L^1$'e genişletir (@thm:cexp-existence-l1).
- Kurallar şunlardır: doğrusallık, monotonluk, ortalama, bilinenin dışarı çıkarılması ve kule kuralı (@thm:cexp-properties). Bağımsızlık sabit $\mathbb{E}[X]$ değerini verir (@prop:cexp-independent). Sonra koşullu Jensen eşitsizliği (@thm:cexp-conditional-jensen), $L^p$ içindeki büzülme (@prop:cexp-contraction) ve koşullu yakınsaklık teoremleri (@prop:cexp-convergence) gelir.
- $\mathbb{P}(A \mid \mathcal{G}) = \mathbb{E}[\mathbf{1}_A \mid \mathcal{G}]$ (@def:cexp-conditional-probability) aksiyomları yalnızca hemen hemen kesin olarak sağlar. Her olay dizisi için sıfır ölçülü bir küme vardır ve bu sıfır ölçülü kümeler $\Omega$'yı kaplayabilir (@ex:cexp-bad-versions).
- Koşullu olasılıklar için çarpma kuralı geçerliyse (@def:cexp-conditional-independence) ya da $\mathcal{A}$'yı kestirmek için $\mathcal{B}$, $\mathcal{G}$'ye bir şey eklemiyorsa (@prop:cexp-ci-forms), $\mathcal{A}$ ve $\mathcal{B}$, $\mathcal{G}$ verilince koşullu bağımsızdır. Düzgün dağılımlı rastgele yanlılığı olan bir madenî paranın atışları, yanlılık verilince koşullu bağımsızdır ama bağımsız değildir. Laplace kuralı bir sonraki tura için $\frac{S_n + 1}{n + 2}$ değerini verir (@prop:cexp-random-bias).
- Her $B$ için $\mathbb{P}(X \in B \mid Y)$ olasılığının bir sürümünü aynı anda veren bir olasılık çekirdeği (@def:cexp-kernel), bir düzenli koşullu dağılımdır (@def:cexp-regular). Gerçek değerli $X$ için vardır (@thm:cexp-regular-exists) ve beklenen değerleri ayrıştırır (@thm:cexp-disintegration). Olasılığı sıfır olan tek bir noktadaki değerinin anlamı yoktur ve küçülen koşulların limitleri, nasıl küçüldüklerine bağlıdır (@prop:cexp-borel-kolmogorov).
- Bir Gauss vektörü için $\mathbb{E}[X \mid Y]$, $Y$'nin afin fonksiyonudur ve koşullu dağılım, varyansı $Y$'ye bağlı olmayan bir Gauss dağılımıdır (@prop:cexp-gaussian). Kalman filtresi, gizli bir durumun koşullu ortalamasını ve varyansını her yeni ölçümle günceller (@prop:cexp-kalman, @eq:cexp-kalman, @alg:cexp-kalman).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathbb{E}[X \mid \mathcal{G}]$ | $X$'in $\mathcal{G}$ σ-cebiri verilince koşullu beklenen değeri | @sec:cexp-partition |
| $\mathbb{E}[X \mid Z]$ | $\sigma(Z)$ verilince koşullu beklenen değer | @sec:cexp-partition |
| $L^2(\mathcal{G})$ | $\mathcal{G}$'ye göre ölçülebilir, karesi integrallenebilir değişkenler | @sec:cexp-projection |
| $\mathbb{P}(A \mid \mathcal{G})$ | koşullu olasılık $\mathbb{E}[\mathbf{1}_A \mid \mathcal{G}]$ | @sec:cexp-probability |
| $\operatorname{Var}(X \mid \mathcal{G})$ | koşullu varyans | @sec:cexp-properties |
| $\kappa(y, B)$ | bir olasılık çekirdeği ya da $Y = y$ verilince $X$'in düzenli koşullu dağılımı | @sec:cexp-regular |
| $\mathbb{P}_Y$ | $Y$'nin dağılımı | @sec:cexp-regular |
| $m_k$, $p_k$ | Kalman filtresinde durumun koşullu ortalaması ve varyansı | @sec:cexp-gaussian |
| $p_k^-$, $g_k$ | ölçümden önceki varyans ve Kalman filtresinin $k$. adımdaki kazancı | @sec:cexp-gaussian |
| $q$ | durum gürültüsünün varyansı | @sec:cexp-gaussian |
| $r$ | ölçüm gürültüsünün varyansı | @sec:cexp-gaussian |
