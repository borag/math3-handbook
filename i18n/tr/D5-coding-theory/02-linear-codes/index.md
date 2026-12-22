---
title: "Doğrusal kodlar ve sendromla çözme"
source: content/D5-coding-theory/02-linear-codes/index.md
source_hash: "6b98802e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

200 bitlik iletiler için bir kodun $2^{200}$ kod kelimesi, yani $10^{60}$'tan çok kelimesi vardır. Hiçbir bellek böyle bir listeyi tutamaz. Bu bölüm listenin yerine bir matris tutar. Resimdeki kodun 16 kod kelimesi vardır ve bunların dördü, $G$'nin satırları, ötekilerin hepsini yazmaya yeter (@fig:lcod-opening).

::: figure fig:lcod-opening {fig=d5-lcod-opening width=1}
$m = 1011$ iletisi ile $G$ matrisinin çarpımı, [7,4] Hamming kodunun $0110011$ kod kelimesini verir. Çarpım, $G$'nin, $m$'de 1 bulunan yerlerdeki satırlarını, burada 1, 3 ve 4. satırları toplar.
:::

Bu fikir işler, çünkü kod kelimeleri bir alt uzay oluşturur ve 200 vektörlük bir taban onların $2^{200}$ tanesini betimler. Aynı doğrusal cebir, bir kelimenin kodda olup olmadığını test eden ikinci bir matris verir. Onun alınan bir kelimedeki değeri olan sendrom yalnızca hatalara bağlıdır ve bir sendrom tablosu, bütün kod kelimeleri üzerindeki aramanın yerini alır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- doğrusal bir kodu bir üreteç matrisi ya da bir parite denetim matrisi olarak saklamak ve birinden ötekine geçmek;
- en küçük uzaklığı kod kelimelerinin ağırlıklarından ya da bir denetim matrisinin sütunlarından okumak;
- bir kodun dualini hesaplamak ve öz-dual kodları tanımak;
- sendromlarla ve yan küme liderleriyle çözmek ve bunun en yakın bir kod kelimesini verdiğini ispatlamak;
- doğrusal kodları saymak ve rastgele bir doğrusal kod kullanmak;
- bilgi kümesiyle çözmenin nasıl işlediğini ve çok hata olduğunda neden yavaş olduğunu açıklamak.

## Ön koşullar

Bölüm 1'den Hamming uzaklığı ve ağırlığı (@def:chan-weight), en küçük uzaklık (@def:chan-min-distance), en yakın kod kelimesine çözme (@def:chan-nearest), @thm:chan-correct-detect ve bir yuvarın hacmi (@thm:chan-ball-volume) gerekir. Bir alıştırma ikili simetrik kanalı (@prop:chan-ml-nearest) kullanır. A1'den [[subspace|alt uzaylar]], [[basis|tabanlar]], [[dimension|boyut]], [[row-reduction|satır indirgeme]], bir matrisin [[null-space|sıfır uzayı]] ve [[rank-of-matrix|rankı]] ve Hamming kodu (@eq:hamming-matrix, @alg:hamming) gerekir. A2'den [[dual-space|dual uzaylar]] (@thm:dual-annihilator-dimension), dejenere olmayan formlar (@def:form-nondegenerate) ve [[quotient-space|bölüm uzayları]] (@thm:quo-dimension) gerekir.

A3'ten yan kümelere ayrılış (@prop:cos-cosets-partition) ve yörünge-sabitleyen teoremi (@thm:act-orbit-stabilizer), A5'ten $q$ elemanlı cisim (@thm:ffld-existence) gerekir. D1'den sonlu olasılık, beklenen değerin doğrusallığı (@thm:linearity-expectation-finite) ve Markov eşitsizliği (@prop:dp-markov) gerekir. D2'den [[gaussian-binomial|Gauss binom katsayıları]] (@thm:qan-subspace-count) ve genel doğrusal grubun mertebesi (@thm:qan-gl-order) gerekir.
