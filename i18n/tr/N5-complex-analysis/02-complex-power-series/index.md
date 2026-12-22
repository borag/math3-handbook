---
title: Kuvvet serileri ve karmaşık üstel fonksiyon
source: content/N5-complex-analysis/02-complex-power-series/index.md
source_hash: "282aeb56"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Üstel fonksiyonun $1 + z + z^2/2! + \cdots$ serisi her karmaşık $z$ sayısı için anlamlıdır. @fig:cps-opening, bu serinin kısmi toplamları altında birim çemberin görüntüsünü çiziyor. Sonraki kısmi toplamlar, çemberin $e^z$ altındaki görüntüsüne yaklaşır.

::: figure fig:cps-opening {fig=n5-cps-opening width=0.65}
$|z| = 1$ birim çemberinin, $n = 1, 2, 3, 5$ için $s_n(z) = \sum_{k=0}^{n} z^k/k!$ kısmi toplamları altındaki görüntüleri ve $e^z$ altındaki görüntüsü (mürekkep rengi). Çember üzerinde $s_n(z)$ ile $e^z$ arasındaki en büyük uzaklık $e - s_n(1)$ değeridir. Bu dört $n$ değeri için bu uzaklık $0.718$, $0.218$, $0.052$ ve $0.0016$'dır.
:::

Bir kuvvet serisi bir disk üzerinde yakınsar ve toplamının orada karmaşık türevi vardır. Euler formülü $e^{iy} = \cos y + i \sin y$, üstel fonksiyonun, sinüsün ve kosinüsün serilerinden çıkar. Üstel fonksiyonun periyodu $2\pi i$'dir, bu yüzden onun tersi olan logaritma için bir seçim gerekir. Bir ışın boyunca kesilmiş düzlemde sürekli bir seçim vardır ama $0$ çıkarılmış düzlemde yoktur. Son kısım, bir kuvvet serisinin toplamının kendi diskinde analitik olduğunu ispatlar. Bölüm 4 bunun karşıtını ispatlar: her holomorf fonksiyon analitiktir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir kuvvet serisinin yakınsaklık yarıçapını bulmak ve seriyi yakınsaklık çemberi üzerinde test etmek;
- bir kuvvet serisinin terim terim türevini almak ve katsayılarını toplamının türevlerinden bulmak;
- karmaşık üstel fonksiyon, sinüs, kosinüs ve kuvvetlerle hesap yapmak ve bu fonksiyonlar altında doğruların ve dikdörtgenlerin görüntülerini çizmek;
- bir bölgede logaritmanın bir dalını seçmek ve $0$ çıkarılmış düzlemde neden sürekli bir logaritma bulunmadığını açıklamak;
- büyük $|z|$ için $e^z$ değerini yarılama ve kare alma ile hesaplamak ve hata için bir sınır vermek;
- bir kuvvet serisinin merkezini kaydırmak ve toplamının yakınsaklık diskinde analitik olduğunu ispatlamak.

## Ön koşullar

N1'den kuvvet serilerini, temel fonksiyonları ve Cauchy çarpımını bilmeniz gerekir (@thm:cauchy-hadamard, @thm:binomial-series, @def:exp, @def:log, @thm:cauchy-product). N3'ten düzgün yakınsaklığı ve M-testini (@thm:nsp-uniform-limit, @prop:nsp-m-test), Bölüm 1'den karmaşık türevi, holomorf fonksiyonları, bölgeleri ve esas argümanı bilmeniz gerekir (@def:hol-complex-differentiable, @def:hol-holomorphic, @def:hol-region, @def:hol-argument).
