---
title: Kayan noktalı aritmetik ve geriye doğru kararlılık
source: content/C3-numerical-linear-algebra/02-backward-stability/index.md
source_hash: "7c4c332a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$10^8$ civarındaki dört sayının varyansı 30'dur. Bir formül bunu çift duyarlıkta 30 olarak hesaplar, başka bir formül $29.33$ olarak hesaplar. Veriler $10^9$ civarına kaydırılınca ikinci formül negatif bir varyans verir. İki formül de kesin aritmetikte doğrudur. Fark, her birinin yaptığı yuvarlama hatalarında ve bu hataların verilerle nasıl karşılaştığındadır. Bu bölüm, böyle algoritmaları çalışmadan önce ayırt etmek için gereken araçları verir.

Ana araç geri hata analizidir. Her yuvarlama hatasını sonuca kadar ileri doğru izlemek yerine, hesaplanan sonucun hangi veriler için kesin olduğunu sorar. Bu veriler verilen verilere yakınsa algoritma geriye doğru kararlıdır. İleri hata da en çok Bölüm 1'deki koşul sayısı çarpı geri hatadır. @fig:bks-backward-forward bunu gösterir. Bölüm bu yolla iç çarpımlar, matris çarpımları ve üçgen sistemler için hata sınırlarını ispatlar. $Ax = b$ denkleminin yaklaşık bir çözümünün geri hatasını iki ölçüyle bulur: norm bazında ve bileşen bazında. Sonra modern donanımın biçimlerine geçer: yarım duyarlık, bfloat16, stokastik yuvarlama ve karma duyarlık.

::: figure fig:bks-backward-forward {fig=c3-bks-backward-forward width=0.9}
$x$ verileri ve $y = f(x)$ sonuçları. Algoritma $x$'i $\hat{y}$'ye götürür. Küçük bir $\Delta x$ için $\hat{y} = f(x + \Delta x)$ ise algoritma geriye doğru kararlıdır ve $\lVert \hat{y} - y \rVert$ ileri hatası en çok yaklaşık olarak koşul sayısı çarpı geri hatadır.
:::

Programlar `examples/C3/fpa/` içindedir. Her resim, sayılarını kontrol eden ve `figs/C3/` içinde bulunan bir programla çizilir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- aynı nicelik için iki formülün neden birçok basamak farklı çıkabileceğini açıklamak ve varyans için Welford güncellemesini kullanmak;
- çift, tek, yarım duyarlık ve bfloat16 için $u$ değerini, aralığı ve en küçük normal sayıyı vermek ve bir sayıyı elle bir biçime yuvarlamak;
- $\gamma_n$ kurallarını ispatlamak ve kullanmak;
- bir iç çarpımın hatasını toplama sırası ne olursa olsun, bir matris çarpımının hatasını da eleman eleman sınırlamak;
- ileri, geriye doğru ve karma kararlılığı tanımlamak ve bir geri hata sınırından ileri hata sınırı çıkarmak;
- dış çarpımın ileri kararlı ama geriye doğru kararlı olmadığını ispatlamak;
- $Ax = b$ denkleminin yaklaşık bir çözümünün norm bazında ve bileşen bazında geri hatasını hesaplamak ve Rigal ile Gaches'in ve Oettli ile Prager'in formüllerini ispatlamak;
- yerine koymanın ileri hatasını bileşen bazında koşul sayısıyla sınırlamak;
- yürüyen bir hata sınırı hesaplamak, $\sqrt n \, u$ mertebesindeki olasılıksal sınırı ifade etmek ve durgunluğu ve stokastik yuvarlamayı açıklamak.

## Ön koşullar

C1'den [[floating-point-number|kayan noktalı sayılar]] (@def:flp-system), [[unit-roundoff|birim yuvarlama]] (@def:flp-unit-roundoff), [[standard-model-floating-point|standart model]] (@def:flp-standard-model), özyinelemeli ve ikişerli toplamanın hatası (@thm:flp-recursive-sum, @prop:flp-pairwise), [[forward-error|ileri hata]] ve [[backward-error|geri hata]] (@def:flp-forward-backward) ve [[relative-condition-number|bağıl koşul sayısı]] (@def:flp-condition-number) gerekir. Ayrıca bir üçgen sistem çözümünün hatası (@thm:dls-triangular-backward) ve [[iterative-refinement|yinelemeli iyileştirme]] (@def:dls-refinement) gerekir. A2'den $\gamma_n$ (@lem:nla-gamma), bir iç çarpımın hatası (@prop:nla-dot), [[backward-stability|geriye doğru kararlı]] bir algoritmanın tanımı (@def:nla-backward-stable) ve Strassen özdeşliği (@prop:tp-strassen) gerekir. Bölüm 1'den dual vektörler (@def:cond-dual-norm), rankı bir olan bir matrisin normu (@lem:cond-rank-one), pertürbasyon teoremi (@thm:cond-perturbation) ve bileşen bazında koşul sayıları (@def:cond-skeel) gerekir.
