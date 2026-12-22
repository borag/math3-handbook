---
title: "Laplace denklemi: ortalama değerler ve maksimum ilkesi"
source: content/N9-partial-differential-equations/03-laplace-equation/index.md
source_hash: "672a0a2e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kare biçiminde bir metal levhanın bir kenarı $1$ sıcaklığında, öteki üç kenarı $0$ sıcaklığında tutuluyor. Uzun bir süre sonra sıcaklık artık değişmez. Levhanın merkezinde sıcaklık kaçtır? Serilerle hesap yapmak gerekmez: $\frac14$'tür. @fig:plp-opening bütün levhayı gösteriyor.

::: figure fig:plp-opening {fig=n9-plp-opening width=0.55}
Üst kenarı $1$'de, öteki kenarları $0$'da tutulan bir karenin durağan sıcaklığı. Eğriler, sıcaklığı eşit olan noktaları birleştirir. Merkezde sıcaklık $\frac14$'tür; içerideki hiçbir nokta ne üst kenar kadar sıcak ne de öteki kenarlar kadar soğuktur.
:::

Durağan sıcaklık Laplace denklemini çözer. Bu denklemin çözümlerinin, yani harmonik fonksiyonların, öteki özelliklerin hemen hemen hepsinin kendisinden çıktığı bir özelliği vardır: bir noktadaki değer, o noktanın çevresindeki her küre üzerindeki değerlerin ortalamasıdır. Demek ki bir harmonik fonksiyonun içeride sıcak noktası yoktur. Onu sınır değerleri belirler. Her mertebeden türevi vardır ve hızlı salınamaz.

N5 bunun büyük kısmını düzlemde holomorf fonksiyonlarla ispatladı. $\mathbb{R}^n$'de onların yerini ortalama değer özelliği alır. İspatların çoğu yalnızca ortalamaları ve bağlantılı kümeleri kullanır, dolayısıyla bir ızgara üzerinde de işler.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $\mathbb{R}^n$'de ortalama değer özelliğini ispatlamak ve onu iki yönde de kullanmak;
- maksimum ilkesini bağlantılı olan kümelerde ve bağlantılı olmayan kümelerde uygulamak;
- Dirichlet probleminin en çok bir çözümü olduğunu göstermek ve çözümü ikinci dereceden fonksiyonlarla sınırlamak;
- Hopf lemmasını ispatlamak ve onu Neumann problemi için kullanmak;
- bir harmonik fonksiyonun türevlerini fonksiyonun büyüklüğüyle kestirmek;
- pozitif bir harmonik fonksiyonun değerlerini Harnack eşitsizliğiyle karşılaştırmak;
- bir harmonik fonksiyonu bir integral özdeşliğinden tanımak;
- alt harmonik fonksiyonlarla ve onların yükseltmeleriyle çalışmak;
- Laplace denklemini bir ızgara üzerinde, hata için bir sınırla birlikte çözmek.

## Ön koşullar

N2'den Taylor formülü, birim yuvarın $\omega_n$ hacmi ve diverjans teoremi (@thm:taylor-higher-order-rn, @thm:volume-ball, @thm:gauss-general) gerekir. N3'ten $\mathbb{R}^n$'deki kompakt ve bağlantılı kümeler (@thm:mcon-open-path-connected) gerekir. N6'dan kutupsal koordinatlar, baskın yakınsaklık ve yumuşatıcılar (@thm:cvar-polar, @thm:mct-dominated, @prop:lsp-mollify) gerekir. N5'te sonuçların düzlemdeki hâlleri vardır (@thm:harm-mean-value, @thm:harm-dirichlet-disc). Bunlar örnek olarak kullanılır ve metin aksini söylemedikçe hiçbir ispat onlara dayanmaz.

$U$, $n \ge 2$ olmak üzere $\mathbb{R}^n$'de bir açık küme, $\partial U$ onun sınırı ve $\nu$ dışa doğru birim normaldir. $B(x, r)$ açık yuvar, $\bar B(x, r)$ ise kapalı yuvardır. Metin aksini söylemedikçe fonksiyonlar gerçek değerlidir.
