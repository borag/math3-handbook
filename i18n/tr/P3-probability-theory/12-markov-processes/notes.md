---
title: Notlar
source: content/P3-probability-theory/12-markov-processes/notes.md
source_hash: "43d8196b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Andrei Markov, büyük sayılar yasasının bağımsızlığa ihtiyaç duymadığını göstermek için 1906'da zincirleri ortaya koydu [@markov1906]. Agner Krarup Erlang 1909'da, bir telefon santraline gelen çağrıların bir Poisson akışı olarak geldiğini buldu ve bekleme süreleri üzerine sonraki çalışması kuyruk teorisini başlattı [@erlang1909]. Andrey Kolmogorov 1931'de sürekli zamanlı Markov süreçlerini geçiş fonksiyonlarıyla kurdu ve ileri ve geri denklemlerini türetti [@kolmogorov1931b]. Cassius Ionescu Tulcea 1949'da, tutarlı çekirdeklerin çarpım uzayında bir dağılım tanımladığını, uzaylar üzerinde hiçbir koşul gerekmeden ispatladı [@ionescutulcea1949]. Daniel Gillespie 1977'de sıçrama zinciri kurulumunu kimyasal tepkimelerin simülasyonu için standart bir yöntem yaptı [@gillespie1977].

## Buradan nereye

Bölüm 13, sürekli yollara sahip sürekli zamanlı bir Markov süreci olan Brown hareketini kurar ve onun sabit zamanlardaki Markov özelliğini ispatlar. P4 onun güçlü Markov özelliğini ispatlar. P4 ayrıca sonsuz kümeler üzerinde sürekli zamanlı zincirleri, patlamayı, yenileme süreçlerini ve kuyruk ağlarını, P6 ise difüzyonları inceler. N16, durağan bir zincirin zaman ortalamalarını veren ergodik teoremi ispatlar.

## Başka kitaplar

James Norris (1997), bu bölümdeki sıçrama zinciri kurulumuyla ve birçok uygulamayla, kesikli ve sürekli zamanlı zincirleri ele alır [@norris1997, Bölüm 1 ile 3 arası]. John Kingman (1993), genel uzaylarda Poisson süreçleri üzerine kısa bir kitaptır ve boyama teoremini içerir [@kingman1993]. David Levin, Yuval Peres ve Elizabeth Wilmer (2017), sonlu zincirlerin ne kadar hızlı yakınsadığını inceler [@levin2017]. Rick Durrett (2019), genel Markov zincirlerini ve onların güçlü Markov özelliğini verir [@durrett2019, Bölüm 5].

## Lean

Mathlib'de çekirdekler `ProbabilityTheory.Kernel` olarak bulunur; @def:mkv-kernel için `ProbabilityTheory.IsMarkovKernel` sınıfı vardır. Bileşke `ProbabilityTheory.Kernel.comp` ile verilir ve `IsMarkovKernel.comp` örneği @prop:mkv-kernel-compose sonucunu verir. Ionescu-Tulcea teoremi `ProbabilityTheory.Kernel.traj` ile verilir ve bir çekirdek dizisinden bütün yolun dağılımını kurar. Poisson dağılımı `ProbabilityTheory.poissonMeasure` ile verilir; toplamlar için `poissonMeasure_conv_poissonMeasure` ve `IndepFun.hasLaw_add_poissonMeasure` vardır ve @exr:mkv-lean-poisson-sum bunları kullanır. Mathlib'de Markov zincirleri için bir yapı yoktur; Poisson süreci, Q-matrisi ve güçlü Markov özelliği de yoktur.
