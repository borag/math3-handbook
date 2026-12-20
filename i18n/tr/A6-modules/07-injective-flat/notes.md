---
title: Notlar
source: content/A6-modules/07-injective-flat/notes.md
source_hash: "c5901d15"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Prüfer 1923'te değişmeli $p$-gruplarını inceledi ve sayılabilir bir $p$-grubunun devirli grupların direkt toplamı olmasının ne zaman gerçekleştiğini sordu [@prufer1923]. @def:injf-prufer-group içindeki $\mathbb{Z}(p^\infty)$ grupları bu çalışmada ortaya çıkar ve onun adını taşır. Baer 1940'ta, kendilerini içeren her grubun bir toplam terimi olan değişmeli grupların bölünebilir gruplar olduğunu gösterdi [@baer1940]. Aynı makalede @thm:injf-baer ölçütünü herhangi bir halka üzerindeki modüller için ispatladı ve her modülün bir injektif modülün içinde yer aldığını gösterdi. İspatında sonlu ötesi tümevarım kullandı. Karakterlerle yapılan daha kısa @thm:injf-enough-injectives ispatı sonradan geldi. Eckmann ve Schopf 1953'te her modülün en küçük bir injektif modülün, yani injektif zarfının içinde yer aldığını gösterdi (@exr:injf-eckmannschopf1953) [@eckmannschopf1953].

Serre düz modülleri 1956'da tanımladı [@serre1956]. Bunları, $\mathbb{C}$ üzerindeki bir cebirsel çeşitliliğin yerel halkalarını, o çeşitliliğin noktalarındaki yakınsak kuvvet serileri halkalarıyla karşılaştırmak için kullandı. @prop:injf-localization-exact gereğince bir halkanın kesirler halkaları o halka üzerinde düzdür, bu kuvvet serileri halkaları da öyledir. Aynı yıl Cartan ve Eilenberg homolojik cebiri projektif ve injektif modüller üzerine kurdu [@cartaneilenberg1956]. Lambek 1964'te @prop:injf-lambek içindeki karakter modülü testini herhangi bir halka üzerinde ispatladı [@lambek1964]. Baer'in $\mathbb{Z}^{\mathbb{N}}$ grubunun serbest olmadığını gösteren ispatı [@baer1937], paydalar kullanmadan, projektif olmayan bir düz grup verir.

## Buradan nereye

A7, @sec:injf-localization içindeki yerelleştirme üzerine değişmeli cebiri kurar: yerel halkalar $R_{\mathfrak{p}}$, bir modülün desteği ve @sec:injf-local içindeki yerel özellikler. Bölüm 9, $\mathbb{Z}_{(p)}$ gibi tek maksimal ideali olan halkaları adlandırır ve inceler. A10, injektif çözülümleri kurmak için @thm:injf-enough-injectives teoremini kullanır ve bunlarla $\operatorname{Ext}$ gruplarını elde eder. $\operatorname{Tor}$ grupları $- \otimes N$ funktörünün tam olmama ölçüsüdür ve $N$ düz olduğunda sıfır olurlar.

Mathlib'de [@mathlib2026] `Module.Injective`, @def:injf-injective tanımıdır. `Module.Baer`, @thm:injf-baer teoremindeki koşuldur; `Module.Baer.injective` ve `Module.Baer.of_injective` teoremi verir. `Module.Baer.of_divisible`, @thm:injf-pid-divisible teoreminin 2. maddesinin $R = \mathbb{Z}$ durumudur ve `AddCommGrpCat.injective_of_divisible` değişmeli grupların durumudur. `DivisibleBy`, @def:injf-divisible tanımıdır. `Module.Flat`, @def:injf-flat tanımıdır. `Module.Flat.iff_rTensor_injective` düzlüğü sonlu üreteçli ideallerde test eder; `Module.Flat.of_projective` ve `Module.Flat.of_free` ise @prop:injf-projective-flat önermesidir. `Module.Flat.iff_characterModule_injective`, @prop:injf-lambek önermesidir. `Module.Flat.flat_iff_torsion_eq_bot_of_isBezout`, @thm:injf-flat-torsion-free teoremini verir, çünkü bir esas ideal bölgesi bir Bézout bölgesidir. `LocalizedModule` ve `IsLocalizedModule`, @def:injf-localized-module tanımıdır. `LocalizedModule.equivTensorProduct`, @thm:injf-localization-tensor teoremidir ve `IsLocalization.flat`, @prop:injf-localization-exact önermesinin 2. maddesidir. `injective_of_localized_maximal`, `surjective_of_localized_maximal` ve `Module.subsingleton_of_localization_maximal`, @thm:injf-local-global teoremini verir; `Module.flat_of_localized_maximal` ise düzlüğün yerel olduğunu söyler.

## Başka kitaplar

[@lam1999, Kısım 3 ve 4], herhangi bir halka üzerinde injektif ve düz modülleri, injektif zarflar ve karakter modülüyle birlikte ele alır. [@rotman1995, Bölüm 10], bölünebilir grupların yapısını ve sonlu üreteçli olmayan değişmeli gruplar üzerine çok daha fazlasını ispatlar. [@dummitfoote2004, Kısım 10.5], $\mathbb{Z}$ üzerinde çok sayıda örnekle Baer ölçütünü, bölünebilir grupları ve düz modülleri verir. [@lang2002, Bölüm II], halkaların ve modüllerin yerelleştirilmesini ele alır.
