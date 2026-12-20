---
title: Notlar
source: content/N6-measure/05-lebesgue-integral/notes.md
source_hash: "32ceacb0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Henri Lebesgue integralini 1902 tarihli tezinde tanımladı [@lebesgue1902]. Sınırlı ölçülebilir bir fonksiyon için görüntü kümesini küçük aralıklara böldü, her aralığı ters görüntüsünün ölçüsüyle çarptı ve bölmeleri inceltti; @exr:lint-lebesgue-1904 alıştırmasında da böyle yapılır. 1904 tarihli dersleri [@lebesgue1904] teoriyi daha geniş bir okur kitlesine sundu ve onu Cauchy ve Riemann integralleriyle karşılaştırdı. Sonraki kitaplar, @def:lint-nonnegative içindeki basit fonksiyonlar üzerinden alınan supremumu olağan tanım yaptı.

Aynı integrale başka yollar da götürür. Percy Daniell 1918'de, basit fonksiyonlar uzayında tanımlı ve tek bir süreklilik koşulunu sağlayan doğrusal bir dönüşümden yola çıktı ve onu genişletti [@daniell1918]; @exr:lint-daniell-1918 alıştırmasında da böyle yapılır. Frigyes Riesz 1920'de integrali ölçü teorisi olmadan, basamak fonksiyonlarından kurdu [@riesz1920]. N3 onun yolunu izledi ve @thm:lint-riemann iki integralin aynı olduğunu gösterir. [@hawkins1970] bu fikirlerin ve onlara götüren Fourier serileri ile ilkeller üzerindeki problemlerin hikâyesini anlatır.

Kolmogorov 1933'te olasılığı ölçü teorisine dayandırınca [@kolmogorov1933] beklenen değer, yukarıdaki Bağlantı kısmında olduğu gibi, bu bölümün integrali oldu.

## Buradan nereye

Bölüm 6, @thm:lint-simple-increasing sonucunu monoton yakınsaklık teoremi hâline getirir ve Fatou lemması ile baskın yakınsaklık teoremini ispatlar. Ayrıca $A \mapsto \int_A f \, d\mu$ dönüşümünün bir ölçü olduğunu gösterir. Bölüm 7, $\int |f| \, d\mu$ değerini dağılım fonksiyonundan hesaplayan katmanlı pasta formülünü ispatlar. Bölüm 8, integrallenebilir fonksiyonları normlu uzay $L^1$ hâline getirir. @prop:lint-zero-ae önermesinin düşündürdüğü gibi, bu uzayda hemen her yerde eşit olan fonksiyonlar tek bir eleman sayılır. N1 Bölüm 10'daki Riemann integrali ve N1 Bölüm 12'deki has olmayan integraller, @thm:lint-riemann ve @thm:lint-improper gereğince özel durumlardır. N3 Bölüm 13 ise aynı integrale basamak fonksiyonlarından ulaşır.

## Başka kitaplar

[@folland1999, Bölüm 2] integrali, burada olduğu gibi, basit fonksiyonlar üzerinden alınan supremum olarak tanımlar ama toplamsallıktan önce monoton yakınsaklığı ispatlar. [@steinshakarchi2005, Bölüm 2] integrali dört aşamada kurar: basit fonksiyonlar, sonlu ölçülü bir küme üzerinde sınırlı fonksiyonlar, negatif olmayan fonksiyonlar ve integrallenebilir fonksiyonlar. [@tao2011, Kısım 1.3] basit, alt ve üst integralleri karşılaştırır. [@billingsley1995] beklenen değeri, bir olasılık ölçüsüne göre integral olarak ele alır.

Mathlib'de basit bir fonksiyonun integrali `MeasureTheory.SimpleFunc.lintegral`, $[0, \infty]$ aralığına giden bir fonksiyonun integrali ise `MeasureTheory.lintegral` ile verilir ve `∫⁻ x, f x ∂μ` diye yazılır. İntegrallenebilir bir fonksiyon `MeasureTheory.Integrable` özelliğini sağlar ve integrali `MeasureTheory.integral` ile verilir. Toplamsallık ve doğrusallık `MeasureTheory.lintegral_add_left`, `MeasureTheory.integral_add` ve `MeasureTheory.integral_smul` ile ifade edilir. Markov eşitsizliği `MeasureTheory.mul_meas_ge_le_lintegral` ile verilir ve `MeasureTheory.ae_lt_top`, @prop:lint-finite-ae sonucunu verir. Mathlib'de @thm:lint-riemann sonucunun doğrudan bir biçimi yoktur. `MeasureTheory.IntegrableOn.hasBoxIntegral` sonucu ters yönde gider: bir kutu üzerinde Lebesgue integrallenebilir bir fonksiyonun, değeri aynı olan McShane türünden bir kutu integrali vardır [@mathlib2026].
