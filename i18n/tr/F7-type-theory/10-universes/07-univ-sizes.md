---
title: "Bağlantı: evrenlerin büyüklükleri"
source: content/F7-type-theory/10-universes/07-univ-sizes.md
source_hash: "2f339d17"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım, kümelerin kümülatif hiyerarşisini kuran ve Lean'in evrenleriyle kümeler açısından tanışan F3 ile buluşur. Her evreni bir küme olarak okur ve ne kadar büyük olduğunu sorar. Sonraki bölümler ona bağlı değildir.

## Evrenlerin büyüklükleri {#sec:univ-link-f3 link=F3}

F3, Lean'in evrenleriyle @def:stl-universe-level içindeki [[universe-level|evren düzeyleri]] olarak tanıştı: `Type u : Type (u + 1)` ve `Type u` üzerinde niceleme yapan bir tip bir düzey yukarıda yaşar. Bu bölüm 0. düzeyde `Prop`'u, `imax` içeren düzey ifadelerini ve `Prop`'un impredikatif olduğu kuralını ekledi. F3 ayrıca bir [[inaccessible-cardinal|erişilemez kardinal]] tanımladı (@def:cum-inaccessible): sayılamaz, düzenli, güçlü limit bir $\kappa$. $\kappa$ erişilemez ise kümülatif hiyerarşinin $V_\kappa$ aşaması ZFC'nin bir modelidir (@thm:cum-inaccessible-model).

Lean'in küme modeli bir tipi küme, bir terimi üye, bir Π-tipini de bağımlı fonksiyonların kümesi olarak okur. Bir önerme, en çok bir üyesi olan bir küme olarak okunur. Bu yüzden `Prop`, iki doğruluk değerinin $\{\emptyset, \{\emptyset\}\}$ kümesi olarak okunur. O zaman bir önermenin bütün ispatları aynı değeri alır ve bu, tanımsal ispat ilgisizliğini sağlar (@prop:univ-irrelevance). `Prop` içine giden bir Π-tipi bir önermedir, bu yüzden model onu da bir doğruluk değeri olarak okur: her çarpan boş değilse $\{\emptyset\}$, aksi hâlde $\emptyset$ olarak. @sec:tstr-set-model bunu açıklar.

`Type u`, $V_{\kappa_u}$ olarak okunur. Burada $\kappa_0 < \kappa_1 < \kappa_2 < \dots$ erişilemez kardinallerdir. Evren, üyeleri üzerindeki Π-tipleri altında kapalı olmalıdır. $\kappa$ düzenli bir güçlü limit olduğunda, her birinin $\kappa$'dan az üyesi olan $\kappa$'dan az kümenin çarpımının da $\kappa$'dan az üyesi vardır. Erişilemezlik tam burada devreye girer. `Type u` evreni `Type (u + 1)` evreninin bir üyesidir, yani $V_{\kappa_u} \in V_{\kappa_{u+1}}$ ve kardinaller artmak zorundadır. Carneiro, Lean'in tip teorisinin böyle bir modelini ZFC içinde, her evren için bir erişilemez kardinalle kurar [@carneiro2019]. @fig:univ-sizes resmi gösterir.

::: figure fig:univ-sizes {fig=f7-univ-sizes width=1.0}
Küme modelinde Lean'in evrenleri. `Prop`, iki doğruluk değerinin kümesidir. `Type`, `Type 1` ve `Type 2`, kümülatif hiyerarşinin erişilemez kardinallerdeki $V_{\kappa_0} \in V_{\kappa_1} \in V_{\kappa_2}$ aşamalarıdır. Her evren bir sonrakinin üyesidir ve her biri üyeleri üzerindeki Π-tipleri altında kapalıdır.
:::

Mathlib, küçüklüğü Lean'in içinde ifade eder. `α : Type v` için `Small.{u} α` önermesi, `α`'nın `Type u` içindeki bir tipe denk olduğunu söyler. Küme modelinde `Small.{u} α`, `α` kümesinin $\kappa_u$'dan az üyesi olduğunu söyler. `not_small_type : ¬Small.{u} (Type (max u v))` teoremi, `Type u`'nun `Type u` içinde bir kopyası olmadığını söyler ve bu, $|V_{\kappa_u}| = \kappa_u$ ile uyuşur. Bu, bütün kümelerin sınıfının bir küme olmadığını söyleyen ZFC kuralının tip biçimidir. @thm:univ-hurkens teoreminin Lean biçimi de aynı türden bir ispat verir.

Model, bu erişilemez kardinallerle birlikte ZFC tutarlı ise Lean'in de tutarlı olduğunu gösterir. ZFC'nin ötesinde bir miktar güç gerekir. Lean'in evrenleri ZFC'nin bir modelini barındırır (Mathlib'de `ZFSet`). Bu yüzden Lean'in tutarlı olduğunu ZFC içinde ispatlamak, ZFC'nin tutarlı olduğunu ZFC içinde ispatlamak olurdu. Bu, Gödel'in ikinci teoremine aykırıdır (@thm:inc-second). Bölüm 13, Lean'in gücünü küme teorisinin gücüyle karşılaştırır.

::: check chk:univ-sizes
1. Küme modelinde `∀ α : Type, Nonempty α → Nonempty α` kümesinin kaç üyesi vardır?
2. `Type 0` neden, kalıtsal sonlu kümelerin kümesi olan $V_\omega$ olarak okunamaz?
:::
