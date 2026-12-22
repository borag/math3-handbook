---
title: "Notlar"
source: content/N8-fourier-analysis/07-poisson-summation/notes.md
source_hash: "943a701e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Poisson'un 1823 tarihli incelemesinde, Gauss fonksiyonu için formül, yani teta fonksiyonunun yasası bulunur. Onu, Euler ve Maclaurin'in toplama formülündeki kalanı kestirirken buldu [@poisson1823; @kosmann2022, Kısım 2.5]. Jacobi'nin 1829 tarihli kitabı eliptik fonksiyonları teta fonksiyonlarıyla ifade eder [@jacobi1829], sonraki dersleri ise teta serilerinden başlar. Riemann, fonksiyonel denklemin ikinci ispatı için yasayı Jacobi'den aldı [@riemann1859] ve [@edwards1974] iki ispatı da açıklar.

Gauss, toplamının işaretini 1801'de bir sanı olarak ortaya attı ve 1805'te ispatladı. 1811'de yayımlanan ispat cebirseldir ve bugün $q$-binom katsayıları denen polinomları kullanır [@gauss1811].

E. T. Whittaker 1915'te, kardinal fonksiyon adını verdiği @eq:psum-sampling serisini inceledi [@whittaker1915]. Kotelnikov, 1933'teki bir Sovyet kongresi için yazdığı bir makalede iletişim için örnekleme teoremleri ispatladı [@kotelnikov1933]. Shannon'ın 1949 tarihli makalesi teoremi geniş çevrelere tanıttı. Shannon bu olgunun iletişim alanında herkesçe bilindiğini söyledi ve $\frac{1}{2F}$ aralığına Nyquist'in adını verdi [@shannon1949b].

## Buradan nereye

Bölüm 8, @eq:psum-poisson-zero eşitliğini, Dirac tarağının kendi dönüşümü olduğu ifadesi olarak okur. Bölüm 9, sonlu değişmeli grupları ve hızlı Fourier dönüşümünü ele alır. Bölüm 11 bant sınırlı fonksiyonlara döner ve bir fonksiyon ile dönüşümünün ikisinin birden ne ölçüde yoğunlaşabileceğini sorar.

## Başka kitaplar

[@steinshakarchi2003a, Bölüm 5], formülü Schwartz fonksiyonları için ispatlar ve uygulama olarak teta ve zeta fonksiyonlarını verir. [@katznelson2004, Bölüm VI] onu daha zayıf varsayımlarla ele alır.

Mathlib'de @prop:psum-periodization-coefficients önermesinin 2. maddesi, ötelemelerinin her kompakt kümedeki maksimumlarının toplamı sonlu olan sürekli $f$'ler için `Real.fourierCoeff_tsum_comp_add` olarak bulunur. Bu, $L^1$'in tamamını kapsamaz. @thm:psum-poisson, `Real.tsum_eq_tsum_fourier_of_rpow_decay` ve `SchwartzMap.tsum_eq_tsum_fourier` olarak bulunur [@mathlib2026]. Teta fonksiyonu `jacobiTheta`, yasası `jacobiTheta_S_smul`'dur. İki değişkenli fonksiyon `jacobiTheta₂`, yasası `jacobiTheta₂_functional_equation`'dır. Mathlib'de bir örnekleme teoremi, genel bir kafes için bir formül ve $G(N)$'nin değerini bulamadık. Bu bölüm için bir Lean modülü `Math3/N8/Ch07PoissonSummation.lean` olurdu.
