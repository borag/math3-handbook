---
title: Özet
source: content/N5-complex-analysis/08-harmonic/summary.md
source_hash: "7c93f9a7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Holomorf bir fonksiyonun gerçek kısmı harmoniktir. Basit bağlantılı bir bölgede her harmonik fonksiyon, holomorf bir fonksiyonun gerçek kısmıdır, bu yüzden bir harmonik eşleniği vardır (@thm:harm-real-part, @thm:harm-conjugate-exists).
- Harmonik bir fonksiyon, bölgesindeki her çember üzerindeki değerlerinin ortalamasına eşittir (@thm:harm-mean-value). Bu yüzden sabit değilse iç noktada maksimum ya da minimum değeri olmaz ve sınırlı bir bölgede Dirichlet probleminin en çok bir çözümü vardır (@thm:harm-maximum, @cor:harm-uniqueness).
- $P_r(t) = \frac{1 - r^2}{1 - 2r \cos t + r^2}$ Poisson çekirdeği pozitiftir, ortalaması $1$'dir ve $r \to 1$ iken $t = 0$ noktasında yoğunlaşır (@prop:harm-kernel-properties).
- Kapalı diskin bir komşuluğunda harmonik olan bir fonksiyon, sınır değerlerinin Poisson integralidir (@thm:harm-poisson-formula). Her sürekli $g$ için Poisson integrali diskte Dirichlet problemini çözer (@thm:harm-dirichlet-disc) ve Schwarz formülü gerçek kısmı $g$ olan holomorf fonksiyonu verir (@prop:harm-schwarz-formula).
- @alg:harm-poisson ile verilen algoritma Poisson integralini yamuk kuralıyla hesaplar, @alg:harm-relax ile verilen algoritma ise ayrık problemi bir ızgara üzerinde gevşetmeyle çözer.
- Harnack eşitsizliği, bir diskte pozitif bir harmonik fonksiyonu merkezdeki değeriyle sınırlar (@thm:harm-harnack). Bu eşitsizlik harmonik fonksiyonlar için Liouville teoremini ve artan diziler için Harnack ilkesini verir (@cor:harm-liouville, @thm:harm-harnack-principle).
- Ortalama değer özelliğine sahip sürekli bir fonksiyon harmoniktir (@thm:harm-mean-value-converse). Bu teorem sayesinde, gerçek eksenin bir parçası üzerinde $0$ olan bir harmonik fonksiyon ve orada gerçek değerli olan bir holomorf fonksiyon, yansıma yoluyla bu parçanın ötesine genişletilir (@thm:harm-schwarz-reflection).
- Harmonik fonksiyonlar durağan ısıyı, elektrostatiği ve ideal akışı betimler. Bir $\Phi$ karmaşık potansiyeli $\overline{\Phi'}$ hızını verir (@def:harm-complex-potential) ve yarı düzlemdeki Dirichlet probleminin Poisson çekirdeği $Q_y$'dir (@prop:harm-half-plane).
