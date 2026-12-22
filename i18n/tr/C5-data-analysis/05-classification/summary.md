---
title: "Özet"
source: content/C5-data-analysis/05-classification/summary.md
source_hash: "b42cd1b4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir sınıflandırıcı ölçümlerden bir sınıf söyler. Onu, bir test kümesindeki hatalarının bir karışıklık matrisindeki dökümü ölçer (@sec:clf-opening).
- Bayes sınıflandırıcısı, sonsalı en büyük olan sınıfı seçer ve hata oranı en küçük olandır; bu oran Bayes hatasıdır (@thm:clf-bayes-optimal). Eşit olmayan maliyetler eşiği $c_0 / (c_0 + c_1)$'e kaydırır (@prop:clf-cost-threshold).
- Ortak kovaryanslı Gauss sınıfları doğrusal sınırlar verir (@thm:clf-lda-linear). LDA ve QDA kestirimleri Bayes formülünde yerine koyar (@def:clf-lda, @alg:clf-lda).
- Fisher'ın yönleri $B w = \lambda S_W w$ denklemini, en çok $K - 1$ pozitif özdeğerle çözer (@thm:clf-fisher). İki sınıf için LDA normalini verirler (@prop:clf-fisher-lda).
- Lojistik regresyon modeli log bahis oranını doğrusal yapar (@def:clf-logistic-model). Log-olabilirliği içbükeydir ve Hesse matrisi $-X^T W X$'tir (@prop:clf-concave); maksimum noktası ancak ve ancak sınıflar ayrılmış değilse vardır (@thm:clf-logistic-existence).
- Lojistik model için Newton yöntemi IRLS'dir ve kuadratik olarak yakınsar (@thm:clf-irls-newton, @alg:clf-irls). $\beta = 0$'dan attığı ilk adım daha şimdiden LDA yönünü gösterir (@prop:clf-first-step). Bir ridge cezası, ayrılmış sınıflar için tek bir kestirim verir. Multinom model softmax fonksiyonunu ve onun Hesse matrisini kullanır (@def:clf-softmax, @prop:clf-softmax-hessian, @alg:clf-softmax-newton).
- k-NN sınıflandırıcısı en yakın eğitim noktaları arasında oylama yapar (@def:clf-knn, @alg:clf-knn). Limitte 1-NN hatası, Bayes hatasının en çok iki katıdır (@prop:clf-cover-hart). Ölçekleme uzaklıklarını değiştirir.
- ROC eğrisi bütün eşikler için duyarlılığı yanlış pozitif oranına karşı gösterir ve altındaki alan, bir pozitifin bir negatiften yüksek skor alma olasılığıdır (@def:clf-roc, @thm:clf-auc).

## Semboller

| Sembol | Anlamı | Kısım |
| --- | --- | --- |
| $\pi_k$ | $k$ sınıfının önsel olasılığı | @sec:clf-bayes |
| $p_k(x)$ | $k$ sınıfının $x$'teki sonsal olasılığı | @sec:clf-bayes |
| $R^*$ | Bayes hatası, Bayes sınıflandırıcısının hata oranı | @sec:clf-bayes |
| $\sigma(t)$ | $1 / (1 + e^{-t})$ lojistik fonksiyonu | @sec:clf-logistic |
| $\operatorname{softmax}(\eta)$ | bir vektörün softmax fonksiyonu; elemanları, $e^{\eta_k}$'ların toplamlarına bölümüdür | @sec:clf-irls |
