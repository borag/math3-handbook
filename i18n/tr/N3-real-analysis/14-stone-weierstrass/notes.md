---
title: Notlar
source: content/N3-real-analysis/14-stone-weierstrass/notes.md
source_hash: "6e89d514"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Karl Weierstrass, yaklaşım teoremini 1885'te Berlin Akademisi'nin raporlarında iki bölüm hâlinde yayımladı [@weierstrass1885]. Sürekli bir fonksiyonu, ısı denkleminin $e^{-t^2/s}$ çekirdeğiyle, @exr:sw-heat içindeki gibi pürüzsüzleştirdi ve pürüzsüz fonksiyonu kuvvet serisinin kısmi toplamlarıyla değiştirdi. Aynı makale, trigonometrik polinomların her sürekli periyodik fonksiyona yaklaştığını da ispatlar. Birçok yeni ispat izledi. Henri Lebesgue, 1898'deki ilk makalesinde teoremi tek bir fonksiyona, $|x|$ fonksiyonuna indirdi [@lebesgue1898]. $|x| = \sqrt{1 - (1 - x^2)}$ fonksiyonuna binom serisinin kısmi toplamlarıyla, her sürekli fonksiyona ise $|x - c|$ fonksiyonlarının katlarının toplamı olan kırık doğrularla yaklaştı. Edmund Landau, @thm:sw-weierstrass teoreminin ispatını 1908'de $(1 - t^2)^n$ polinom çekirdekleriyle verdi [@landau1908]. Sergei Bernstein, N1 içindeki ispatı 1912'de, yazı tura atışları için büyük sayılar yasasıyla verdi [@bernstein1912]. Allan Pinkus bu ispatların tarihini anlatır [@pinkus2000].

Marshall Stone genel teoremi 1937'de, kompakt uzaylar üzerindeki sürekli fonksiyon halkaları hakkındaki uzun bir makalede buldu [@stone1937]. 1948'de daha geniş bir okur kitlesi için daha basit bir ispat yayımladı [@stone1948]. Bu ispat, @sec:sw-lattices ve @sec:sw-theorem kısımlarındaki yapıyı izler: $|t|$ fonksiyonuna yaklaşım, maksimum ve minimuma göre kapalılık ve kompaktlık akıl yürütmesi. Louis de Branges 1959'da farklı türden kısa bir ispat verdi [@debranges1959]. Bu ispat, cebir üzerinde sıfır olan ölçüleri ve bu tür ölçülerin dışbükey bir kümesinin uç noktalarını kullanır; bunları N7 sağlar. Herman Müntz, 1914'te $x^{\lambda_k}$ kuvvetlerine ilişkin, @exr:sw-muntz alıştırmasındaki teoremi ispatladı. Bu teorem Bernstein'ın bir sorusunu yanıtladı [@muntz1914].

Pafnuty Chebyshev, en iyi düzgün yaklaşımın incelenmesine 1854'te, buhar makinelerinin piston kollarını yönlendiren mafsal düzenekleri hakkındaki bir makalede başladı [@chebyshev1854]. Baş katsayısı $1$ olan ve bir aralıkta sıfırdan en az sapan, verilen dereceden polinomu sordu ve @prop:sw-chebyshev-minimal içindeki $T_n$ polinomlarını buldu. Ayrıca hatanın uç değerlerinde sırayla işaret değiştirdiğini de buldu. Teoremin @thm:sw-equioscillation biçimindeki, bütün sürekli fonksiyonlar için tam ispatları yirminci yüzyılın başında geldi. Evgeny Remez, değiş tokuş algoritmasını 1934'te yayımladı [@remez1934]. Bilgisayarlar çağında bu algoritma, kütüphanelerin temel fonksiyonlar için kullandığı polinom ve rasyonel yaklaşımları hesaplamanın standart yolu oldu.

## Buradan nereye

N7 Fonksiyonel Analiz, $C(K)$ uzayının dual uzayını ölçülerle betimler ve bunu de Branges tarzı yoğunluk ispatlarında kullanır. C1 Sayısal Analiz, interpolasyon için Chebyshev noktalarını, kayan noktalı aritmetikte fonksiyonlara yaklaşım için ise Chebyshev serisini ve Remez algoritmasını kullanır.

## Başka kitaplar

[@rudin1976, Bölüm 7], Weierstrass teoremini @sec:sw-weierstrass içindeki gibi Landau çekirdekleriyle ispatlar, sonra Stone-Weierstrass teoremini gerçek ve karmaşık biçimleriyle ispatlar. [@trefethen2019], Chebyshev polinomlarını, Chebyshev interpolasyonunu, en iyi yaklaşımı ve Remez algoritmasını sayısal deneylerle ele alır. [@pinkus2000], Weierstrass teoreminin 1885'ten itibaren ispatlarını derler. Mathlib'de bir küme üzerindeki polinomlar `polynomialFunctions` alt cebirini oluşturur. Bunların bir aralıktaki yoğunluğu `polynomialFunctions_closure_eq_top'` ile ifade edilir; tek bir fonksiyon için `exists_polynomial_near_of_continuousOn`, Bernstein ispatı için ise `bernsteinApproximation_uniform` vardır. Bir alt cebirin kapanışı `Subalgebra.topologicalClosure`, noktaları ayırmak ise `Subalgebra.SeparatesPoints` ile ifade edilir. Kafes adımları `ContinuousMap.abs_mem_subalgebra_closure`, `ContinuousMap.sup_mem_subalgebra_closure` ve `ContinuousMap.sublattice_closure_eq_top` ile verilir. Teorem `ContinuousMap.subalgebra_topologicalClosure_eq_top_of_separatesPoints`, karmaşık biçimi ise `ContinuousMap.starSubalgebra_topologicalClosure_eq_top_of_separatesPoints` ile verilir. Trigonometrik polinomların yoğunluğu `span_fourier_closure_eq_top`, Chebyshev polinomları ise `Polynomial.Chebyshev.T` ile verilir. Mathlib'de @thm:sw-equioscillation teoreminin hiçbir biçimi yoktur [@mathlib2026].
