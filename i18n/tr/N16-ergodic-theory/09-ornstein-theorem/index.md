---
title: "İzomorfizma, Bernoulli kaydırmaları ve Ornstein teoremi"
source: content/N16-ergodic-theory/09-ornstein-theorem/index.md
source_hash: "1ce67f82"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir kaynak her anda dört sembolden birini gönderir; her sembolün olasılığı $\frac14$'tür. İkinci bir kaynak beş sembolden birini $\frac12, \frac18, \frac18, \frac18, \frac18$ olasılıklarıyla gönderir. Birinci kaynağın her sembolü $2$ bit taşır. İkinci kaynakta sık görülen sembol $1$ bit, ötekiler $3$ bit taşır ve ortalama yine $2$ bittir (@fig:orn-opening). Birinci kaynağın metinlerinden ikinci kaynağın metinlerine, hiçbir kayıp olmadan, bir sözlük var mıdır?

::: figure fig:orn-opening {fig=n16-orn-opening width=0.95}
İki dağılım. Bir sütunun genişliği bir sembolün olasılığı, yüksekliği ise bit cinsinden bilgidir. Alan, bir sembolün ortalama bilgisidir ve iki yanda da $2$ bittir.
:::

1959'da Meshalkin bu iki kaynak için böyle bir sözlük buldu. 1970'te Ornstein, ortalama bilgileri aynı olan bu türden herhangi iki kaynak için böyle bir sözlüğün var olduğunu ispatladı. Demek ki iki yönlü iki Bernoulli kaydırmasının ne zaman aynı sistem olduğuna entropi karar verir. Bu bölüm birinci sözlüğü eksiksiz verir, ikinci teoremi ise kaynağıyla birlikte ifade ettiğimiz tek bir lemmadan ispatlar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- iki sistemin izomorf olmadığına değişmezlerle karar vermek;
- σ-cebirlerin bir dönüşümünü noktaların bir dönüşümüne çevirmek;
- bir Bernoulli kaydırmasını eşlenmiş parantezlerle bir başkasına kodlamak ve kodu geri almak;
- iki durağan sürecin birbirinden ne kadar uzak olduğunu ölçmek;
- bir izomorfizmayı, birleştirmelerin kompakt bir uzayının bir noktası olarak bulmak;
- bir sistemi ergodik sistemlerle Bernoulli kaydırmaları arasında yerine koymak.

## Ön koşullar

Bu ciltten çarpanlara ve standart uzaylara (@def:mps-factor, @def:mps-standard, @lem:mps-inverse), zayıf karıştırmaya (@thm:wmx-forms), değişmez ölçülerin uzayına (@prop:uqe-set) ve entropiye (@thm:kse-entropy-rules, @prop:kse-rate, @thm:kse-kolmogorov-sinai) ihtiyacınız var. P3'ten bir yürüyüş için yansıma ilkesine (@thm:brown-walk-reflection), N3'ten Baire teoremine (@cor:baire-category) ihtiyacınız var.

Aksini söylemedikçe bu bölümdeki bütün kaydırmalar iki yönlüdür. Sonlu bir $A$ kümesi için $\sigma$ kaydırması $A^{\mathbb{Z}}$ üzerinde etki eder ve $p^{\mathbb{Z}}$, $A^{\mathbb{Z}}$ üzerinde sembolleri bağımsız ve $p$ dağılımlı yapan ölçüdür. $(A^{\mathbb{Z}}, p^{\mathbb{Z}}, \sigma)$ sistemine $p$'nin kaydırması deriz. $A = \{0, \dots, k - 1\}$ için bu, @def:mps-bernoulli tanımındaki, $\Sigma_k^{\pm}$ üzerindeki $\mu_p$ ölçüsüdür. Sembollerin dağılımlarının olasılıkları pozitiftir, dolayısıyla hiçbir sembol boş değildir. Logaritmalar doğaldır ve “bit” sözü $\log 2$'ye böldüğümüz anlamına gelir. İlk okumada @thm:orn-sinai bir olgu olarak alınabilir.
