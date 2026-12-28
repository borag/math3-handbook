---
title: Notlar
source: content/F14-monoidal-categories/06-rigid-categories/notes.md
source_hash: "eafd1b42"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Kelly ve Laplaza 1980'de, bir kategori üzerindeki serbest kompakt kapalı kategorinin ne olduğunu ispatladı [@kellylaplaza1980]. Freyd ve Yetter 1989'da katı pivotal kategorileri inceledi [@freydyetter1989; @barrettwestbury1999]. Barrett ve Westbury küresel kategorileri tanıttı [@barrettwestbury1999].

Temperley ve Lieb, @eq:rgpv-tl-relations bağıntılarıyla 1971'de, düzlemsel kafesler üzerindeki modelleri çözerken karşılaştı [@temperleylieb1971]. Jones aynı bağıntıları altfaktörler (subfactor) üzerine çalışmasında bağımsız olarak buldu [@jones1983] ve onlarla düğümlerin bir polinomunu tanımladı [@jones1985]. @eq:rgpv-normal normal sözcükleri ondan gelir; @exr:rgpv-idempotent içindeki idempotentleri ise Wenzl tanıttı [@ridoutsaintaubin2014]. Kauffman cebiri resimlerin bir cebiri olarak gördü ve Jones'un polinomunu @fig:rgpv-bracket resmindeki toplamla hesapladı [@kauffman1987; @abramsky2009].

Bennett ve beş kişi daha 1993'te ışınlamayı betimledi [@bennettetal1993]. Abramsky ve Coecke onu 2004'te kompakt kapalı kategorilerde ifade etti [@abramskycoecke2004]. Joyal, Street ve Verity izi, dualleri olması gerekmeyen kategoriler için, ek bir yapı olarak tanımladı [@joyalstreetverity1996].

## Buradan nereye

Bölüm 9, bir Hopf cebirinin modülleri için dualleri ve pivotal yapıları onun antipodundan bulur. Bölüm 10, sonlu bir grubu temsillerinden geri bulmak için @thm:rgpv-transformation-iso ve @lem:rgpv-generator sonuçlarını kullanır.

## Mathlib

Mathlib'de [@mathlib2026], yanların adları @pit:rgpv-sides içindeki gibi olmak üzere, `ExactPairing`, `HasRightDual` ve `RigidCategory` vardır. Eşler `rightAdjointMate`, eşleniklikler `tensorLeftAdjunction` ve `tensorRightAdjunction`'dır; @prop:rgpv-braided-duals ise `Rigid/Braided.lean` dosyasındadır. Orada pivotal kategoriler, kategorik izler ya da düzlemsel eşlemeler bulamadık.

## Başka kitaplar

[@etingof2015] dualleri Kısım 2.10'da, tensör kategorilerini Bölüm 4'te ele alır. Oradaki Kısım 4.7 izleri işler. Onun sol izi bizim sağ izimizdir ve küresel kategorileri $\dim V = \dim V^*$ ile tanımlanır. [@heunenvicary2019] dualleri ve ışınlamayı resimlerle geliştirir. [@delignemilne1982] simetrik rijit kategorileri ve vektör uzaylarına giden funktörleri işler. Oradaki Önerme 1.17, @prop:rgpv-unit-simple önermesinin simetrik durumudur.
