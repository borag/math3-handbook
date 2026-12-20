---
title: Notlar
source: content/N2-multivariable-calculus/02-open-sets-continuity/notes.md
source_hash: "c7fad418"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Georg Cantor, bir sayı kümesinin yığılma noktalarını 1872'de trigonometrik seriler üzerine yazdığı bir makalede tanıttı ve sonraki yıllarda kapalı kümeleri ve yapılarını inceledi. Eduard Heine 1872'de, kapalı ve sınırlı bir aralıkta sürekli olan bir fonksiyonun düzgün sürekli olduğunu ispatladı. Bu, @thm:uniform-continuity-rn teoreminin tek değişkenli hâlidir.

Örtülerle tanımlanan kompaktlık, aynı fikir çevresinden doğdu. 1895'te Émile Borel, kapalı ve sınırlı bir aralığın açık aralıklardan oluşan bir diziyle her örtüsünün sonlu bir alt örtüsü olduğunu, fonksiyon serileri üzerine çalışmasının bir adımı olarak ispatladı [@borel1895]. Henri Lebesgue bunu, integral üzerine derslerinde açık aralıkların her ailesi için ispatladı [@lebesgue1904]; kullandığı gerekçe @exr:top-lebesgue-number alıştırmasındakidir. Maurice Fréchet 1906 tarihli tezinde, her dizisinin yakınsak bir alt dizisi bulunan kümeler için kompakt sözcüğünü kullandı. Bu, @def:compact-rn tanımıdır [@frechet1906].

Felix Hausdorff 1914'te açık kümeleri başlangıç noktası olarak aldı [@hausdorff1914]. Bir uzayı komşulukları ve onların sağladığı aksiyomlarla tanımladı ve böylece genel topolojiyi başlattı. Yol bağlantılı kümeler eğrilerin incelenmesinden doğdu. @rem:top-connected anlamında bağlantılı küme kavramı ise 1911'de Nels Lennes'e ve Hausdorff'a dayanır.

## Buradan nereye

Bölüm 3, hız vektörü olan yolları, yani $\mathbb{R}^n$ içindeki eğrileri inceler. Bölüm 4, türevleri bir açık kümenin noktalarında tanımlar, çünkü her yönde $\mathbf{f}(\mathbf{a} + \mathbf{h})$ ile $\mathbf{f}(\mathbf{a})$ değerini karşılaştırmak için noktanın çevresinde bir yuvar gerekir. Bölüm 7 ve 9'daki maksimum ve minimum arayışı @thm:extreme-value-rn teoreminden başlar. Kompakt bir küme üzerinde sürekli bir fonksiyonun bir maksimumu vardır ve bu maksimum ya içteki bir kritik noktadadır ya da sınırdadır. Bölüm 10, sürekli fonksiyonların kutular üzerinde integralini almak için @thm:uniform-continuity-rn teoremini kullanır. Analiz ve topoloji üzerine sonraki ciltler, açık kümeleri metrik uzaylarda ve topolojik uzaylarda tanımlar. Orada örtülerle ve dizilerle tanımlanan kompaktlık genel olarak artık birbiriyle örtüşmez.

## Başka kitaplar

[@spivak1965, Bölüm 1] kompaktlığı açık örtülerle tanımlar ve Heine-Borel teoremini bu örtülerle birkaç sayfada ispatlar. [@rudin1976, Bölüm 2 ve 4] bir metrik uzayda açık kümeleri, kompakt kümeleri ve bağlantılı kümeleri, ardından sürekliliği ele alır ve bu bölümün sonuçlarını bu genellikte ispatlar. Mathlib bunları topolojik ve metrik uzaylar için `IsOpen`, `IsClosed`, `IsCompact` ve `IsPathConnected` ile ifade eder [@mathlib2026].
