---
title: "Notlar"
source: content/A7-commutative-algebra/08-completion-artin-rees/notes.md
source_hash: "6387544e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Hensel, $p$-adik sayıları 1897 tarihli bir notta, kuvvet serilerine benzetmeyle, bir asalın kuvvetleri cinsinden açılımlar olarak tanıttı [@hensel1897]. 1938'de Krull, tek bir maksimal ideali olan Noether halkalarını inceledi ve onlara Stellenringe adını verdi [@krull1938]. Chevalley'nin 1943 tarihli makalesi İngilizce local ring adını kullandı ve maksimal idealin kuvvetlerinin tanımladığı topolojiyi tamlamayla birlikte inceledi [@chevalley1943]. Cohen, tam yerel halkalar için yapı teoremini 1946'da ispatladı [@cohen1946].

Rees'in 1956 tarihli makalesi, Krull'un iki teoreminin, kesişim teoreminin ve esas ideal teoreminin, kısa ispatlarını verir [@rees1956]. İlk lemması, @exr:acmp-rees alıştırmasındaki $A[It, t^{-1}]$ halkası yoluyla ispatlanan, idealler için Artin-Rees lemmasıdır. Sharp'ın anma yazısı, Rees'in adı nasıl açıkladığını aktarır. Rees'in ispatı 1954'te elindeydi ve makaleyi Mayıs 1955'te gönderdi. Emil Artin aynı argümanı kendi başına buldu ve Japonya'daki bir konferansta bunun üzerine bir konuşma yaptı. Nagata'ya hakkın kime verilmesi gerektiği soruldu ve o, bunun Artin-Rees lemması olduğu yanıtını verdi [@sharp2016].

## Buradan nereye

Bölüm 9, $A/\mathfrak{m}^n$'nin uzunluğunun nasıl büyüdüğünü ölçmek için ilişkili dereceli halkayı ve Artin-Rees lemmasını kullanır ve bu büyümenin derecesinin yerel halkanın boyutu olduğunu ispatlar. Bölüm 11, düzenli bir yerel halkayı tamlamasıyla karşılaştırır. Bölüm 12, @thm:acmp-exact ve @prop:acmp-tensor sonuçlarından, $\hat{A}$'nın bir $A$ Noether halkası üzerinde düz olduğunu çıkarır.

Mathlib'de [@mathlib2026] filtrasyonlar `Ideal.Filtration` ve `Ideal.Filtration.Stable`'dır, $(I^nM)$ için `Ideal.stableFiltration` vardır. @prop:acmp-same-topology, `Ideal.Filtration.Stable.bounded_difference`'tır. Bir halkanın topolojisi `Ideal.adicTopology`'dir. Tamlama, `AdicCompletion.of` dönüşümüyle birlikte `AdicCompletion`'dır. `IsAdicComplete` yüklemi `IsHausdorff` ile `IsPrecomplete`'i birleştirir, @prop:acmp-complete ise sonlu üreteçli bir ideal için `AdicCompletion.isAdicComplete`'tir. Bir $A$ yerel halkası için @prop:acmp-local önermesinin 2. maddesi, `AdicCompletion.maximalIdeal_eq_map_of_fg` ve `AdicCompletion.isAdicComplete_of_fg` ile birlikte `AdicCompletion.isLocalRing_of_fg`'dir. Rees cebiri `reesAlgebra`, @lem:acmp-stable-finite `Ideal.Filtration.submodule_fg_iff_stable`, @thm:acmp-artin-rees ise `Ideal.exists_pow_inf_eq_pow_smul`'dur. @thm:acmp-exact, `AdicCompletion.map_injective` ve `AdicCompletion.map_surjective` ile birlikte `AdicCompletion.map_exact`'tir. @prop:acmp-tensor, `AdicCompletion.ofTensorProduct_bijective_of_finite_of_isNoetherian`'dır. Kuvvet serileri `PowerSeries` ve `MvPowerSeries`, @cor:acmp-power-series ise `MvPowerSeries.isNoetherianRing`'dir. @thm:acmp-krull-intersection teoreminin maddeleri `Ideal.mem_iInf_smul_pow_eq_bot_iff`, `Ideal.iInf_pow_smul_eq_bot_of_le_jacobson` ve `Ideal.iInf_pow_eq_bot_of_isDomain`'dir; yerel halkalar için `Ideal.iInf_pow_eq_bot_of_isLocalRing` vardır. @prop:acmp-hensel, `HenselianRing` sınıfının bir örneği (instance) olan `IsAdicComplete.henselianRing`'dir; monik polinomlar içindir ve biricikliği içermez. $p$-adik tam sayılar, `hensels_lemma` ile birlikte `PadicInt`'tir. Kütüphanede @thm:acmp-noetherian teoreminin genel bir Noether halkası için bir biçimini bulamadık.

## Başka kitaplar

[@atiyahmacdonald1969, Bölüm 10] topolojik gruplardan tamlamalara gider ve tam dizilerin korunması ile Noether halkası olma teoremlerini aynı sırayla ispatlar. [@eisenbud1995] önce ilişkili dereceli halkayı ve Artin-Rees lemmasını, onlardan sonra Hensel lemmasıyla birlikte tamlamaları ele alır. [@matsumura1986] tamlamayı ve Artin-Rees lemmasını tek bir kısımda birleştirir.
