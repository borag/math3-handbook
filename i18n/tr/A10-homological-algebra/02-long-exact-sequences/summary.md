---
title: "Özet"
source: content/A10-homological-algebra/02-long-exact-sequences/summary.md
source_hash: "66e8baa7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Komplekslerin bir kısa tam dizisi bir uzun tam dizi verir (@thm:lexh-long-exact). Bağlantı morfizması bir koçevrimi kaldırır, $d$'yi uygular ve geri çeker; işaret yoktur (@prop:lexh-delta-formula). Doğaldır (@prop:lexh-natural).
- Burulmasız grupların bir $C$ kompleksi için $H^i(C/nC)$, $H^i(C)/nH^i(C)$'den ve $H^{i+1}(C)$'nin $n$-burulmasından oluşur. Bockstein homomorfizması $\beta^2 = 0$ eşitliğini sağlar ve bir $p$ asalı için $\mathbb{Z}/p$ toplam terimlerini görür (@prop:lexh-bockstein).
- $f\colon A \to B$'nin konisinin terimleri $A^{i+1} \oplus B^i$'dir ve $d(a, b) = (-da,\ fa + db)$'dir. Koni ancak ve ancak $f$ bir kuazi izomorfizma ise asiklik (@cor:lexh-cone-qis), ancak ve ancak $f$ bir homotopi denkliği ise büzülebilirdir (@thm:lexh-cone-contractible).
- Bir kısa tam dizi için $\operatorname{cone}(f) \to C$ bir kuazi izomorfizmadır ve dizi her derecede parçalandığında bir homotopi denkliğidir (@prop:lexh-ses-cone, @thm:lexh-split-cone). Onun üzerinden $\pi$, $-\delta$ olur (@prop:lexh-triangle-sign).
- $\iota$'nın konisi $A[1]$'e homotopi denktir ve sonraki morfizma $-f[1]$'dir (@thm:lexh-rotation). Demek ki $[X, -]$ ve $[-, X]$ uzun tam diziler verir (@cor:lexh-hom-sequence).
- Bir epi içeren bir geri çekme karesi Mayer-Vietoris dizisini verir (@prop:lexh-mayer-vietoris). İki monomorfizmanın bir bileşkesi, dört diziden oluşan bir örgü verir (@prop:lexh-triple). Kohomoloji, modüllerin filtreli kolimitlerini korur (@prop:lexh-filtered).
- @sec:lexh-signs kısmındaki tablo bu bölümün işaretlerini içerir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\delta$ | bir uzun tam dizinin bağlantı morfizması | @sec:lexh-sequence |
| ${}_nM$ | bir değişmeli grubun $n$-burulması | @sec:lexh-bockstein |
| $\beta$ | Bockstein homomorfizması | @sec:lexh-bockstein |
| $\operatorname{cone}(f)$ | $\iota$ ve $\pi$ morfizmalarıyla, bir morfizmanın konisi | @sec:lexh-cone |
| $\operatorname{cyl}(f)$ | bir morfizmanın silindiri | @sec:lexh-ses-cone |
| $[X, Y]$ | morfizmaların homotopi sınıflarının grubu | @sec:lexh-rotation |
