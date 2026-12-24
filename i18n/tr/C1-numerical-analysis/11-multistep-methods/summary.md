---
title: Özet
source: content/C1-numerical-analysis/11-multistep-methods/summary.md
source_hash: "45e4065e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- *Adams yöntemleri.* $f$ fonksiyonunun geçmiş değerlerinin bir interpolasyon polinomunu son adım üzerinde integre edin. $k$ adımlı açık Adams-Bashforth yöntemi $k$ mertebesindedir. Aynı geçmiş değerleri kullanan kapalı Adams-Moulton yöntemi ise $k + 1$ mertebesindedir ve hata sabiti daha küçüktür (@prop:lmm-adams-coefficients). Bir öngörücü ve düzeltici çifti adım başına iki değerlendirme gerektirir ve hatasını @eq:lmm-milne Milne tekniğiyle kestirir.
- *Genel biçim.* Doğrusal $k$ adımlı bir yöntem, $\rho$ ve $\sigma$ karakteristik polinomlarıyla verilir (@def:lmm-method, @def:lmm-characteristic). $C_0, \dots, C_p$ sabitleri sıfır olduğunda yöntem $p$ mertebesindedir (@thm:lmm-order-conditions). Hata sabiti $C_{p + 1}/\sigma(1)$ olur (@def:lmm-error-constant). Geriye doğru türev formülleri $f$ yerine $y$'yi interpole eder ve $k$ mertebesindedir.
- *Tutarlılık.* Yöntem, $\rho(1) = 0$ ve $\rho'(1) = \sigma(1)$ olduğunda tutarlıdır. Bu, mertebenin en az 1 olması demektir (@prop:lmm-consistency). O zaman yerel hata $o(h)$ olur.
- *Sıfır kararlılık.* Yöntem $y' = 0$ denklemine uygulandığında doğrusal bir fark denklemi elde edilir. Bu denklemin çözümleri, $\rho$'nun $\zeta$ kökleri için $n^{l} \zeta^{n}$ terimlerinden oluşur (@thm:lmm-difference-equation). Kök koşulu, bütün köklerin kapalı birim diskte olmasını ve çember üzerindeki köklerin basit olmasını ister (@def:lmm-root-condition). Bu koşul, ancak ve ancak eşlik matrisinin kuvvetleri sınırlıysa sağlanır (@lem:lmm-companion-norm).
- *Dahlquist denklik teoremi.* Bir yöntem, ancak ve ancak tutarlı ve sıfır kararlı ise yakınsaktır (@thm:lmm-equivalence). Başlangıç hataları $O(h^{p})$ olan, $p$ mertebesindeki sıfır kararlı bir yöntemin global hatası $O(h^{p})$ olur (@thm:lmm-order-convergence).
- *Birinci engel.* Sıfır kararlı bir $k$ adımlı yöntemin mertebesi, çift $k$ için en çok $k + 2$, tek $k$ için $k + 1$, yöntem açıksa $k$ olur (@thm:lmm-first-barrier). Milne-Simpson gibi engele ulaşan yöntemler zayıf kararsızdır. BDF$k$ yalnızca $k \le 6$ için sıfır kararlıdır (@prop:lmm-bdf-zero-stable).
- *Uygulama.* Çok adımlı yöntemler başlangıç değerleri ister ve adımı ya da mertebeyi değiştirmek dikkat gerektirir. $f$ değerlendirmeleri pahalı ve problem pürüzsüz olduğunda kazandırırlar. Dış merkezliği küçük bir Kepler probleminde 6. mertebeden bir PECE çifti, uyarlamalı bir Runge-Kutta çiftini geride bırakır; dış merkezlik daha büyük olduğunda uyarlamalı çift kazanır.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\rho(\zeta)$ | doğrusal çok adımlı bir yöntemin birinci karakteristik polinomu | @sec:lmm-general |
| $\sigma(\zeta)$ | doğrusal çok adımlı bir yöntemin ikinci karakteristik polinomu | @sec:lmm-general |
| $C_q$ | doğrusal çok adımlı bir yöntemin $q$. sabiti, yerel hatasındaki $h^q y^{(q)}(t)$ teriminin katsayısı | @sec:lmm-general |
| $\tau_{n + k}$ | doğrusal çok adımlı bir yöntemin $n$. adımdaki yerel kesme hatası | @sec:lmm-general |
