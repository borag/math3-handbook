---
title: Notlar
source: content/P2-statistics/07-bayesian-inference/notes.md
source_hash: "c2e1c85f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Thomas Bayes 1761'de öldü. Arkadaşı Richard Price, onun kâğıtları arasında bir deneme buldu ve bunu Royal Society'ye gönderdi. Deneme, 1763 cildinde basıldı [@bayes1763]. Denemede düz bir masaya bir top atılır, böylece topun konumu düzgün dağılır, sonraki atışlar da topun soluna ya da sağına düşer. Bayes, bilinmeyen konumun iki sınır arasında kalma olasılığını buldu. Bu, bir parametrenin ilk sonsal olasılığıdır. Fiziksel düzen, onun düzgün önselini deneyin bir parçası yaptı.

Pierre-Simon Laplace, nedenlerin olasılığı üzerine makalesini 1773'te yazdı ve 1774'te yayımladı [@laplace1774]. Nedenlerin olasılıklarının, her neden verildiğinde olayın olasılıklarıyla orantılı olduğu ilkesini ortaya koydu. Bu ilke, önsel olasılıkların eşit olduğu durumda Bayes kuralıdır. Aynı makalede, bir torbadan çekilen biletler için, bugün ardışıklık kuralı denen sonucu buldu. Stephen Stigler makaleyi çevirdi ve tarih kitabında anlattı. Orada Laplace'ın bunu yazarken Bayes'in çalışmasından haberi olmadığını belirtir [@stigler1986, Bölüm 3].

Ladislaus von Bortkiewicz, at tekmesi sayımlarını 1898'de, nadir olaylar üzerine bir çalışmada yayımladı [@bortkiewicz1898]. Harold Jeffreys, değişmez önseli 1946'da bir ve birkaç parametre için önerdi [@jeffreys1946]. Dennis Lindley, büyük örneklemlerde anlamlılık testleri ile sonsal olasılıklar arasındaki çatışmayı 1957'de anlattı [@lindley1957].

## Buradan nereye

Eşlenik önseller birkaç model için kesin cevaplar verir. Diğer modellerde sonsal dağılımın kapalı bir biçimi yoktur. Sonraki ciltler onu, Markov zincirleri cildindeki yakınsama sonuçlarıyla birlikte, Markov zinciri Monte Carlo yöntemiyle hesaplar. P7, @sec:conj-decision kısmındaki Bayes riskinden karar teorisini, kabul edilebilirliği ve minimaks kestiricileri geliştirir ve Bernstein-von Mises teoremini ispatlar. P17, önselleri sonsuz boyutlu kümeler üzerine koyar. Dağılımlar üzerindeki Dirichlet süreci bunun bir örneğidir. Makine öğrenmesi de aynı fikirleri kullanır: düzenlileştirilmiş kestirimler sonsal modlardır, ridge regresyonu normal bir önsel altında sonsal ortalamadır ve sonsal öngörü dağılımı Bayesçi öngörünün temelidir.

## Başka kitaplar

Gelman ve ortak yazarları (2013), eşlenik modelleri, hiyerarşik modelleri ve model denetimini gerçek verilerle ele alır [@gelman2013]. Wasserman (2004), Bayesçi ve sıklıkçı çıkarımı tek bir bölümde karşılaştırır [@wasserman2004]. Efron ve Hastie (2016), Bayesçi yöntemlerin, ampirik Bayes dahil, modern istatistikteki yerini tartışır [@efron2016].

## Lean

Mathlib, bir önselin ve bir Markov çekirdeğinin sonsalını `ProbabilityTheory.posterior` olarak `Mathlib/Probability/Kernel/Posterior.lean` dosyasında tanımlar. Bu, genel uzaylar için @def:conj-posterior biçimidir. Olaylar için Bayes kuralı `ProbabilityTheory.cond_eq_inv_mul_cond_mul` ile verilir. @def:conj-bayes-estimator tanımındaki Bayes riski `ProbabilityTheory.bayesRisk`, önsel üzerinden ortalaması alınmış risk `ProbabilityTheory.avgRisk` ve bir Bayes kestiricisi `ProbabilityTheory.IsBayesEstimator` yüklemidir. Beta ve gama dağılımları `ProbabilityTheory.betaPDFReal`, `ProbabilityTheory.betaMeasure`, `ProbabilityTheory.gammaPDFReal` ve `ProbabilityTheory.gammaMeasure` ile verilir. `Math3/P2/Ch07BayesianInference.lean` adlı bir Lean modülü, Mathlib'de karşılığı olmayan @thm:conj-beta-binomial, @thm:conj-normal-normal ve @thm:conj-posterior-mean-optimal sonuçlarını ispatlayabilir.
