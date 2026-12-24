---
title: Yüksek boyutta rastgele vektörler
source: content/P8-high-dimensional-probability/02-random-vectors/index.md
source_hash: "5a5c706b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$1000$ tane bağımsız standart normal sayı çekin ve bunları tek bir $g$ vektörü olarak yazın. Bu vektörün uzunluğu, $1000$ rastgele karenin toplamının köküdür ama neredeyse sabittir. Uzunluk $0.99999$'un üzerinde bir olasılıkla $28$ ile $36$ arasındadır ve standart sapması $0.71$'dir. Aynı yolla çekilen ikinci bir vektör birincisine neredeyse ortogonaldir. @fig:rvd-opening, boyutun üç değeri için uzunlukları karşılaştırıyor.

::: figure fig:rvd-opening {fig=p8-rvd-opening width=1.0 panels=2}
$150$ standart Gauss vektörünün $\lvert g \rvert$ uzunluğu; boyutlar $n = 2$, $20$ ve $1000$, her boyutta $150$ vektör var. (a) Uzunluklar; kısa çizgiler $1.25$, $4.42$ ve $31.6$ ortalamalarını gösterir. (b) Aynı uzunluklar ve ortalamalar, $\sqrt n$ ile bölünmüş olarak. $n = 1000$ için hepsi $1$'e yakındır.
:::

Düzlemde bir Gauss bulutunun noktalarının çoğu orijinden uzak değildir. $1000$ boyutta ise örneklemin hiçbir noktası orijine yakın değildir ve noktalar ince bir kabuğun içindedir. Bu bölüm kabuğu birçok dağılım için ölçer ve hangi dağılımların her yönde Gauss dağılımı gibi davrandığını bulur.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bağımsız koordinatlar için $\lvert X \rvert$'in $\sqrt n$'ye uzaklığını, $n$'ye bağlı olmayan bir sabitle sınırlamak;
- bir rastgele vektörün izotrop olup olmadığına karar vermek ve onu bir doğrusal dönüşümle izotrop yapmak;
- küre, küp, Gauss dağılımı ve bir tabanın rastgele bir vektörü için, bir rastgele vektörün alt Gauss normunu hesaplamak ya da sınırlamak;
- kürenin rastgele bir noktasının bazı koordinatlarının dağılımını türetmek ve bu dağılımın bir Gauss dağılımına yakınsadığını ispatlamak;
- $\mathbb{R}^n$'de üstel sayıda neredeyse ortogonal yön bulunduğunu göstermek;
- Grothendieck eşitsizliğini ispatlamak ve birim vektörleri işaretlere yuvarlamak.

## Ön koşullar

Bölüm 1'den $\lVert \cdot \rVert_{\psi_2}$ ve $\lVert \cdot \rVert_{\psi_1}$ normlarına, bir toplamın normuna (@prop:sgv-sum) ve Bernstein eşitsizliğine (@thm:sgv-bernstein) ihtiyacınız var. N6'dan kutupsal koordinatlarla (@thm:cvar-polar) birlikte değişken değiştirmeye (@thm:cvar-change-of-variables), Jensen eşitsizliğine (@prop:lsp-jensen), Tonelli teoremine (@thm:fub-tonelli) ve monoton ve baskın yakınsaklık teoremlerine (@thm:mct-monotone, @thm:mct-dominated) ihtiyacınız var. P1'den Hoeffding eşitsizliğine (@thm:hoeffding) ve birleşim sınırına (@thm:union-bound) ihtiyacınız var. P3'ten Gauss vektörlerine (@def:lind-gaussian-vector, @prop:lind-gaussian-linear) ihtiyacınız var. Bir çözüm karakteristik fonksiyonları (@prop:chf-vector-uniqueness) ve Prokhorov teoremini (@thm:wconv-prokhorov) kullanır. A1 ve A2'den simetrik matrislere (@thm:spectral-real, @thm:spec-square-root) ihtiyacınız var ve bir ispat tensörleri (@def:tp-tensor-product) kullanır.

Bu bölümde $\lvert x \rvert$ Öklid uzunluğudur ve $g$ bir standart Gauss vektörüdür: $n$ koordinatı bağımsızdır ve $N(0, 1)$ dağılımına sahiptir. $C$ ve $c$ harfleri pozitif evrensel sabitlerdir. Bunlar $n$'ye ya da dağılıma bağlı değildir ve bir önermeden diğerine değişebilir.

Programlar `examples/P8/vectors/` klasöründedir.
