---
title: Özet
source: content/F6-category-theory/07-adjoint-functor-theorems/summary.md
source_hash: "6b8dc006"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Limitleri koruyan bir funktörün sol eşleniği olmak zorunda değildir. $\mathsf{Ord}^{\mathrm{op}}$ kategorisinden tek nesneli kategoriye giden funktör ve tam Boole cebirlerinin unutkan funktörü, büyüklük nedenleriyle başarısız olur (@sec:aft-question, @thm:aft-gaifman-hales).
- Zayıf başlangıç kümesi olan tam bir kategorinin başlangıç nesnesi vardır; bir çarpım ve bir ortak eşitleyici bunu sağlar (@thm:aft-initial). Küçük tam bir kategori bir ön sıralamadır (@thm:aft-freyd-preorder).
- $X$ noktasındaki sol eşlenik, $(X \downarrow G)$ virgül kategorisinin bir başlangıç nesnesidir (@lem:aft-comma-initial). $G$ limitleri koruyorsa bu kategori tamdır (@lem:aft-comma-complete).
- Genel eşlenik funktör teoremi: tam bir kategoriden çıkan bir funktörün bir sol eşleniği, ancak ve ancak funktör limitleri koruyorsa ve çözüm kümesi koşulunu sağlıyorsa vardır (@thm:aft-general). Kısmi sıralı kümeler için bu, @alg:aft-poset içindeki formüldür.
- Üretilen nesnelerin büyüklüğü için bir sınır, çözüm kümelerini verir. Bu, serbest grupları, değişmelileştirmeleri ve serbest modülleri verir (@prop:aft-free-group, @prop:aft-abelianization). Yoğun bir $D$ kümesi olan bir Hausdorff uzayı üzerindeki $2^{2^{|D|}}$ sınırı da Stone-Čech kompaktlaştırmasını verir (@prop:aft-stone-cech).
- Koayırıcı kümesi olan, tam ve iyi kuvvetli bir kategorinin başlangıç nesnesi vardır (@lem:aft-special-initial). Özel eşlenik funktör teoremi bundan çıkar: böyle bir kategoriden çıkan bir funktörün bir sol eşleniği, ancak ve ancak funktör limitleri koruyorsa vardır (@thm:aft-special). $[0, 1]$ aralığı kompakt Hausdorff uzaylarının bir koayırıcısıdır, grupların ise koayırıcı kümesi yoktur (@prop:aft-grp-no-coseparator).
- Tam bir kategori üzerinde $\mathsf{Set}$'e giden bir funktör, ancak ve ancak limitleri koruyorsa ve tek bir noktada çözüm kümesi varsa temsil edilebilirdir (@thm:aft-representable).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $(X \downarrow G)$ | $X$'ten bir $G$ funktörünün değerlerine giden morfizmaların virgül kategorisi | @sec:aft-general |
| $\operatorname{Sub}(X)$ | bir $X$ nesnesinin alt nesneleri | @sec:aft-special |
