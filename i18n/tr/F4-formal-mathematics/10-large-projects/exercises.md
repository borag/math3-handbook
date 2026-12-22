---
title: Alıştırmalar
source: content/F4-formal-mathematics/10-large-projects/exercises.md
source_hash: "e6989186"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Lean ile yapılan alıştırmalar, Mathlib'i bu kitabın sabitlediği sürümde kullanır. Go ile yapılan alıştırmalar, Kısım 10.2'deki `examples/F4/blueprint` programını kullanır.

::: exercise exr:blue-read-frontier {level=1}
Kısım 10.2'deki aritmetiğin temel teoreminin blueprint'inde (@fig:blue-frontier) `def:divides`, `thm:well-ordering` ve `def:gcd` düğümleri ispatlanmıştır, başka hiçbir düğüm ispatlanmamıştır. Hangi düğümler hazırdır? Hangi düğümler bekliyor ve neyi bekliyor?
:::

::: exercise exr:blue-draw-short {level=1}
F1'deki ispatıyla birlikte, sonsuz sayıda asal olduğunu söyleyen Öklid teoremi için (@thm:infinitely-many-primes) bir blueprint yazın. En çok altı düğüm kullanın. Bağımlılık çizgesini çizin ve bir topolojik sıra verin.
:::

::: exercise exr:blue-colours {level=1}
Bir blueprint düğümünün Lean'de önermesi var ama ispatı yok. Düğüm iki düğümü kullanıyor. Bunlardan biri ispatlanmış, öbürünün Lean'de önermesi var ama ispatı yok. Düğüm, bu bölümün hangi durumundadır? `leanblueprint` kuralına göre düğümün ispatı üzerindeki çalışma başlayabilir mi?
:::

::: exercise exr:blue-history-order {level=1}
Bunları zaman sırasına koyun ve her birinin ispat sistemini söyleyin. Liste: tek mertebe teoremi, Landau'nun *Grundlagen* kitabı, Liquid Tensor Experiment, dört renk teoremi, Flyspeck ve PFR sanısı. Her biri için biçimsel ispatının tamamlandığı yılı alın.
:::

::: exercise exr:blue-write-chapter {level=2}
Bölüm 9 için üç blueprint düğümünü `leanblueprint` LaTeX biçiminde yazın: rank-sıfırlık teoremi (@thm:fla-rank-nullity), @thm:fla-kernel-injective ölçütü ve operatörlere ilişkin sonuç olan @cor:fla-injective-iff-surjective. `\lean` içinde `LinearMap.finrank_range_add_finrank_ker`, `LinearMap.ker_eq_bot` ve `LinearMap.injective_iff_surjective` Mathlib adlarını kullanın. Her ispat hangi `\uses` komutlarına ihtiyaç duyar?
:::

::: exercise exr:blue-orders {level=2}
Bir blueprint'te $a, b, c, d, e$ olmak üzere beş düğüm var. $b$ düğümü $a$'yı, $c$ düğümü $a$'yı, $d$ düğümü $b$ ve $c$'yi kullanıyor, $e$ ise hiçbir şeyi kullanmıyor. Kaç topolojik sırası vardır? $e$ ile başlayanları listeleyin.
:::

::: exercise exr:blue-workers-bound {level=2}
Bir blueprint'te $n$ düğüm var ve en uzun yolu $L$ düğümden oluşuyor. Her düğüm bir çalışanın bir gününü alıyor. $k$ çalışanın en az $\max(L, \lceil n/k \rceil)$ güne ihtiyaç duyduğunu ispatlayın. Sınırı, Kısım 10.4'teki PFR çizgesinin günleriyle, $n = 94$, $L = 17$ ve $k = 2$, $4$, $8$ için kontrol edin.
:::

::: exercise exr:blue-eight-days {level=3}
İki çalışanın, Kısım 10.2'deki aritmetiğin temel teoreminin blueprint'ini yedi günde bitiremeyeceğini ispatlayın. Oysa en uzun yolu yedi düğümdür. Demek ki programdaki sekiz günlük plan en iyi plandır.
:::

::: exercise exr:blue-leanblueprint-ready {level=2}
Sıfırıncı günde biri, aritmetiğin temel teoreminin blueprint'indeki 13 düğümün hepsini Lean'de, her birinin ispatı `sorry` olacak şekilde yazıyor. `leanblueprint` kuralına göre hangi ispatlar başlayabilir? O zaman iki çalışan kaç güne ihtiyaç duyar? Bu neden @exr:blue-workers-bound ile çelişmez?
:::

::: exercise exr:blue-frontier-run {level=2 compute=true}
`examples/F4/blueprint` testlerini `go test` ile çalıştırın. Sonra PFR çizgesinin bütün hazır düğümlerini tur tur aynı anda ispatlayan ve her sınırın boyutunu yazdıran bir test yazın. Kaç tur vardır ve bu sayı neden en uzun yolun uzunluğudur?
:::

::: exercise exr:blue-ready-lean {level=3 lean=true}
Hazır düğümlere ilişkin @prop:blue-ready-nodes önermesini biçimselleştirin. Düğümlerin tipi olarak bir `α` tipi, yaylar için bir `uses : α → α → Prop` bağıntısı ve bir `done : Set α` kümesi alın. `Ready uses done b` tanımını yapın. İki hazır düğümün birbirini kullanmadığını ispatlayın. Sonra, `α` sonluysa, `uses` döngü içermiyorsa ve bitmemiş bir düğüm varsa, hazır bir düğüm olduğunu ispatlayın. Döngü olmadığını `Relation.TransGen` ile ifade edin.
:::

::: exercise exr:blue-two-nodes {level=3 lean=true}
Kısım 10.2'deki blueprint'in iki düğümünü Lean'de tam sayılar üzerinde ispatlayın. Önce `lem:div-coprime-divides`: `IsCoprime a b` ve `a ∣ b * c` ise `a ∣ c`. Yalnızca `IsCoprime` tanımını kullanın. Sonra indirgenemez bir `p : ℤ` için Öklid lemmasını, ilk lemma ve `Irreducible.coprime_iff_not_dvd` ile ispatlayın.
:::

::: exercise exr:blue-kepler {level=4 source=hales2017}
Flyspeck makalesinin girişini okuyun [@hales2017]. 1998 ispatının hangi parçaları hesaplamaydı? Proje bunların her birini nasıl kontrol etti ve neden iki ispat sistemi kullandı? Makale, projenin aldığı süre hakkında ne söylüyor?
:::

::: exercise exr:blue-lte-lessons {level=4 source=commelin2024}
Commelin ve Topaz'ın Liquid Tensor Experiment hakkındaki makalesini okuyun [@commelin2024]. Soyutlama sınırı nedir ve onların anlattığı, bir belirtimle yönlendirilen geliştirme nedir? Her birine bu kitabın Bölüm 9'undan bir örnek bulun.
:::
