---
title: "Notlar"
source: content/T5-local-fields/01-absolute-values/notes.md
source_hash: "5402d63b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Dedekind ve Weber 1882'de cebirsel fonksiyonları cebirsel sayılar gibi ele aldı [@dedekindweber1882]. Eğrinin bir noktası fonksiyon cisminin bir asalı oldu. Kürschák 1913'te değerlemeli cisimleri genel olarak tanımladı ve tamlamalarını kurdu [@kurschak1913]. Ostrowski aynı yıl o makaledeki soruları yanıtladı [@ostrowski1913]. 1916'da $\mathbb{Q}$ üzerindeki bütün mutlak değerleri ve Arşimetçi bir mutlak değeri olan bütün tam cisimleri buldu [@ostrowski1916]. Krull 1932'de gerçek sayıların yerine herhangi bir sıralı grup koydu [@krull1932]. Artin ve Whaples çarpım formülünü bir aksiyom olarak aldı. Yerler üzerine tek bir koşulla birlikte, onun yalnızca sayı cisimleri için ve tek değişkenli fonksiyon cisimleri için geçerli olduğunu gösterdiler [@artinwhaples1945].

## Buradan nereye

Bölüm 2, $K$'yi tek bir yerde tamlar. Bölüm 5, bir mutlak değeri daha büyük bir cisme genişletir ve sıfırların büyüklüklerini @fig:labs-gauss-norm içindeki köşelerden okur. Bölüm 10, $\mathbb{F}_q((t))$'ye geri döner. T6, bir sayı cisminin bütün yerlerini aynı anda kullanır, T8 ise bir yaklaşım probleminin bir çözümünün ne kadar küçük olabileceğini sorar.

Mathlib'in 16 Kasım 2026 sürümünde [@mathlib2026] mutlak değerlerin denkliği (`AbsoluteValue.isEquiv_iff_lt_one_iff`), zayıf yaklaşım (`AbsoluteValue.denseRange_algebraMap_pi`), $K[x]$ üzerindeki Gauss normu (`Polynomial.gaussNorm_isAbsoluteValue`) ve $k(t)$'nin yerleri (`RatFunc.valuation_isEquiv_infty_or_adic`) vardır. @thm:labs-archimedean teoreminden Adım 3 ve Adım 4'ün ilk yarısı vardır: $\mathbb{R}$ üzerinde normlu bir cebir olan bir cisim, cebir olarak $\mathbb{R}$'ye ya da $\mathbb{C}$'ye izomorftur (`NormedAlgebra.Real.nonempty_algEquiv_or`). O sürümde aynı dosya, teoremin tamamını yapılacak bir iş olarak anar.

## Başka kitaplar

[@cassels1986] bu konuyla başlar ve denklemlere birçok kısa uygulaması vardır. [@neukirch1999, Bölüm II] değerlemeleri ve tamlamaları Kısım 3 ve 4'te ele alır. [@gouvea1997], $\mathbb{Q}_p$ üzerine, disklerin geometrisini birçok problemle açıklayan, yavaş ilerleyen bir derstir.
