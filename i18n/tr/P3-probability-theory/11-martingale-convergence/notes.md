---
title: Notlar
source: content/P3-probability-theory/11-martingale-convergence/notes.md
source_hash: "0d54f102"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Florian Eggenberger ve George Pólya torbayı 1923'te bir bulaşma modeli olarak önerdiler. Bu modelde her vaka, bir sonrakini daha olası kılar [@eggenbergerpolya1923]. @eq:mconv-beta-binomial içindeki beta-binom dağılımını buldular. Paul Lévy, yukarı doğru teoremi ve 0-1 yasasını, bağımlı değişkenlerin toplamları üzerine 1937 tarihli kitabında ispatladı [@levy1937]. Bruno de Finetti 1931'de değiştirilebilir madenî para atışlarının bağımsız olanların karışımı olduğunu ispatlamıştı. 1937 tarihli dersleri teoreme klasik biçimini verdi [@definetti1937].

Joseph Doob yakınsaklık teoremlerini 1940'ta ispatladı [@doob1940]. 1953 tarihli kitabı, yukarı geçiş eşitsizliğini ve bütün tam sayı zamanları için teoremleri bu bölümdeki biçimiyle verdi [@doob1953]. Shizuo Kakutani, sonsuz çarpım ölçüleri için dikotomiyi 1948'de martingal kullanmadan ispatladı [@kakutani1948]. Edwin Hewitt ve Leonard Savage 0-1 yasalarını 1955'te ispatladılar [@hewittsavage1955]. Güçlü yasanın geriye doğru martingal ile ispatı da aynı ruhtadır.

## Buradan nereye

Bölüm 12, yakınsaklık teoremini Markov zincirleri için kullanır: indirgenemez kalıcı bir zincirin sınırlı harmonik fonksiyonu sabittir, çünkü $f(X_n)$ sınırlı bir martingaldir. Bölüm 13, $B_t$ ve $B_t^2 - t$ süreçlerinin martingal olduğunu gösterir ve bu bölümün teoremleri onlar için sürekli zamanda da geçerlidir. P4, sürekli zamanda martingaller ve onlar üzerinde stokastik integrali kurar. N16, ergodik teoremi ispatlar. Bu teorem, bağımsız olması gerekmeyen durağan diziler için $S_n / n$ ortalamalarının yakınsadığını söyler. Teorem, @prop:mconv-slln önermesinin akrabasıdır.

## Başka kitaplar

David Williams (1991) bölümü Pólya torbası, dallanma süreçleri ve Kakutani teoremi etrafında kurar ve çok sayıda alıştırma verir [@williams1991, Bölüm 11 ile 14 arası]. Rick Durrett (2019) yakınsaklık teoremlerini daha fazla uygulamayla verir. Bunların arasında Lévy'nin Borel-Cantelli lemması ve değiştirilebilir diziler vardır [@durrett2019, Bölüm 4].

## Lean

Mathlib yukarı geçişleri `MeasureTheory.upcrossings` ve `MeasureTheory.upcrossingsBefore` ile sayar. @thm:mconv-upcrossing teoremindeki yukarı geçiş eşitsizliği, $Y_0$ terimi olmayan daha zayıf bir biçimde `MeasureTheory.Submartingale.mul_integral_upcrossingsBefore_le_integral_pos_part` adıyla bulunur. @thm:mconv-doob teoremi `MeasureTheory.Submartingale.ae_tendsto_limitProcess` adını taşır. Yukarı geçişlerin sonluluğu `Submartingale.upcrossings_ae_lt_top` içindedir ve @exr:mconv-lean-convergence alıştırması bunu kullanır. @thm:mconv-ui için Mathlib'de `Submartingale.ae_tendsto_limitProcess_of_uniformIntegrable`, `Submartingale.tendsto_eLpNorm_one_limitProcess` ve `Martingale.ae_eq_condExp_limitProcess` vardır. Lévy'nin yukarı doğru teoremi `MeasureTheory.tendsto_ae_condExp` adını taşır. `MeasureTheory.Integrable.tendsto_ae_condExp` ve `MeasureTheory.Integrable.tendsto_eLpNorm_condExp` ise $\mathcal{F}_\infty$ için ölçülebilir olan bir $X$ durumunu verir. Mathlib, Kolmogorov 0-1 yasasını martingal kullanmadan `ProbabilityTheory.measure_zero_or_one_of_measurableSet_limsup_atTop` adıyla ispatlar (Bölüm 3'ün notlarına bakın). Geriye doğru martingaller, Kakutani dikotomisi ve de Finetti teoremi Mathlib'de yoktur.
