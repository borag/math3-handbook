---
title: Kayan nokta aritmetiği ve yuvarlama hatası
source: content/C1-numerical-analysis/01-floating-point/index.md
source_hash: "6c267e0e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir bilgisayar, ikili basamak sayısı sabit olan sonlu bir sayı kümesi tutar ve diğer her gerçek sayıyı bu kümeden ona yakın bir sayıyla değiştirir. @fig:flp-opening içindeki resim, üç ikili basamaklı oyuncak bir biçim için böyle bir kümeyi gösterir.

::: figure fig:flp-opening {fig=c1-flp-opening width=0.95}
Tabanı 2, üç ikili basamağı ve $-1, 0, 1, 2$ üslerine sahip bir oyuncak kayan noktalı sayı sisteminin pozitif sayıları. Boşluk, bir $[2^e, 2^{e + 1})$ aralığından sonrakine geçerken iki katına çıkar. $1/2$'nin altındaki içi boş noktalar alt normal sayılardır. Oklar en yakına yuvarlamayı gösterir: $2.7$, $2.5$'e gider; iki sayıya eşit uzaklıktaki $5.5$ ise son ikili basamağı çift olan $6$'ya gider.
:::

Her sayısal yöntem böyle sayılar üzerinde çalışır, bu yüzden her sonuç yuvarlama hataları taşır. Bir yuvarlama bir sayıyı en çok yaklaşık $10^{16}$'da bir oranında değiştirir, ama bazı hesaplamalar hataları, hiçbir doğru basamak kalmayıncaya kadar büyütür. Bu bölüm her işlemin hatası için bir model ispatlar, toplamların ve polinomların hatalarını sınırlar ve sadeleşme ile kararsız indirgeme bağıntılarının doğruluğu nasıl yok ettiğini gösterir. Sonra bir problemin koşul sayısı ve bir yöntemin geri hatası, ikisinden hangisinin suçlu olduğunu söyler.

Bu cildin algoritma blokları 1'den, Go programları 0'dan başlayarak sayılır. Programlar `examples/C1/` içindedir ve her resim, sayılarını kontrol eden `figs/C1/` içindeki bir programla çizilir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir kayan nokta sistemini tabanı, duyarlığı ve üs aralığıyla tanımlamak, IEEE tek ve çift duyarlığın parametrelerini vermek;
- birim yuvarlamayı, bir sayının yanındaki $\operatorname{ulp}(x)$ boşluğunu ve normal ile alt normal sayıların aralığını bulmak;
- $\operatorname{fl}(x) = x(1 + \delta)$, $\lvert \delta \rvert \le u$ sınırını ispatlamak ve bir işlem zincirinin hatasını sınırlamak için standart modeli kullanmak;
- özyinelemeli, ikişerli ve telafili toplamanın hatasını sınırlamak ve bir toplama yöntemi seçmek;
- bir formülde sadeleşmeyi bulmak ve formülü, sadeleşmeden kaçınacak biçimde yeniden yazmak;
- bir problemin bağıl koşul sayısını hesaplamak ve ileri hatayı geri hatadan ayırmak;
- bir polinomun değerini, hatası için bir sınırla birlikte Horner algoritmasıyla hesaplamak.

## Ön koşullar

N1'den `float64` kayan noktalı sayılarını ve $\operatorname{fl}(x) = x(1 + \delta)$ yuvarlama sınırını (@def:num-float, @prop:num-rounding, @rem:num-ieee, @pit:num-equality) ve Taylor teoremini bilmeniz gerekir. A1'den [[round-off-error|yuvarlama hatası]] ve bir matrisin [[condition-number|koşul sayısı]] gerekir. A2'den [[machine-epsilon|makine epsilonu]], @lem:nla-gamma içindeki $\gamma_n$ sabiti, bir iç çarpımın hatası (@prop:nla-dot) ve [[backward-stability|geriye doğru kararlılık]] (@def:nla-backward-stable) gerekir. Bu bölüm, bu bilgilerden yalnızca daha keskin bir biçimde kullandığı birkaçını yeniden ispatlar.
