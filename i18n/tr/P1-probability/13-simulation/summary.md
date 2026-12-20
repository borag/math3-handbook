---
title: Özet
source: content/P1-probability/13-simulation/summary.md
source_hash: "6a71cd5d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Sözde rastgele üreteç, çıktıları bağımsız düzgün sayıları taklit eden sonlu bir durum makinesidir (@def:pseudorandom-generator). Periyodu en fazla durum sayısı kadardır (@prop:sim-period). Doğrusal kongrüans üretecinin hesabı $x_{k+1} = (a x_k + c) \bmod m$ biçimindedir (@eq:sim-lcg). Go, PCG ve ChaCha8 kullanır ve sabit bir tohum bir çalıştırmayı yeniden üretilebilir kılar.
- Ters dönüşüm: $U$, $(0, 1)$ üzerinde düzgünse $F^{-1}(U)$ dağılım fonksiyonu $F$ olan bir dağılıma sahiptir. $F$ sürekliyse ve $X$'in dağılımı $F$ ise $F(X)$ düzgündür (@thm:inverse-transform).
- Sonlu bir dağılımdan, kısmi toplamlarının tablosunda arama yaparak örnek alınabilir. Her biri en fazla iki değer içeren $n$ sütunlu bir takma ad tablosu, ondan sabit zamanda örnek alır (@def:alias-table, @prop:alias-correct, @alg:alias-method).
- Reddetme örneklemesi: $f \le M g$ ise $Y \sim g$ önerilir ve $f(Y)/(M g(Y))$ olasılığıyla kabul edilir. Çıktının yoğunluğu $f$'dir ve tur sayısı ortalaması $M$ olan geometrik dağılıma sahiptir (@thm:rejection-correct). Yöntem $f$'yi yalnızca bir sabit farkıyla bilmeyi gerektirir.
- Box-Muller dönüşümü, iki düzgün sayıdan iki bağımsız standart normal sayı üretir: $\sqrt{-2 \ln U_1}\,(\cos 2\pi U_2, \sin 2\pi U_2)$ (@thm:box-muller). Kutupsal yöntem, kareden diske reddetme ile sinüs ve kosinüsten kaçınır.
- Monte Carlo kestiricisi $\hat\theta_n = \frac1n \sum h(X_k)$ yansızdır, güçlü yasa ile yakınsar ve standart hatası $\sigma/\sqrt n$'dir. Bu hata $s/\sqrt n$ ile kestirilir (@def:monte-carlo-estimator, @thm:monte-carlo-error). Monoton bir $h$ için antitetik çiftler varyansı azaltır (@prop:sim-antithetic) ve ortalaması bilinen bir kontrol değişkeni varyansın $\rho_{hc}^2$ kadarlık kesrini ortadan kaldırır (@eq:sim-control).
- Metropolis algoritması simetrik bir adım önerir ve $\min(1, \pi(j)/\pi(i))$ olasılığıyla kabul eder. Hedef $\pi$ ayrıntılı dengeyi sağlar ve durağandır (@thm:metropolis-stationary), bu yüzden ergodik teorem uzun dönem ortalamalarını yakınsatır. Durumlar bağımlıdır ve grup ortalamaları dürüst hata çubukları verir.
- Ki-kare istatistiği $X^2 = \sum (O_i - E_i)^2/E_i$ için ortalama $k - 1$'dir (@prop:sim-chi-squared-mean) ve istatistik $\chi^2(k - 1)$ dağılımına yaklaşır. Kolmogorov-Smirnov uzaklığı $D_n$ her sürekli $F$ için aynı dağılıma sahiptir (@prop:sim-ks-free) ve test, $D_n > 1.36/\sqrt n$ olduğunda $0.05$ düzeyinde reddeder. RANDU üçlülerini 15 düzlem üzerine yerleştirir (@eq:sim-randu-planes). Testleri geçmek bir kanıttır, bir ispat değildir.
