---
title: "Notlar"
source: content/A9-lie-algebras/06-root-space-decomposition/notes.md
source_hash: "9871183f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Killing kökleri, 1888'de başlayan bir makale dizisinde buldu [@killing1888]. Bir Lie cebirinin bir $x$ elemanı için, kökleri $x$'in fonksiyonları olan $\det(t - \operatorname{ad} x) = 0$ karakteristik denklemini inceledi. Kök adının kaynağı budur. $0$'ın katlılığının en küçük olduğu bir $x$ aldı. Kısım 6.7'nin kök dizileri ve tam sayıları ikinci makalededir [@killing1888b], $G_2$ cebiri de öyle. İspatlarının birkaçında boşluklar vardı. Cartan, 1894 tarihli tezinde tam ispatlar verdi [@cartan1894] ve $H$ alt cebiri bugün onun adını taşır. Hawkins bu tarihi [@hawkins2000] içinde anlatır. Eşleniklik teoremi (@thm:rtsp-conjugacy) Chevalley'indir.

## Buradan nereye

Bölüm 7, @thm:rtsp-euclidean teoreminin özelliklerini bir kök sisteminin tanımı olarak alır ve böyle vektör kümelerini bir Lie cebiri olmadan inceler. Bölüm 8, yansımaların ürettiği grubu inceler. Bölüm 9, kök sistemlerini sınıflandırır ve onlardan cebirlere geri döner. Bölüm 10, bütün parantezlerin bilgisini tek bir cebirde toplar; Bölüm 11 ve 12, bütün modüllerin ağırlıklarını inceler.

Mathlib'de [@mathlib2026] bir Cartan alt cebiri `LieSubalgebra.IsCartanSubalgebra`, bir kök uzayı `LieAlgebra.rootSpace`'tir. Killing formu dejenere olmayan cebirler için @thm:rtsp-dim-one, `LieAlgebra.IsKilling.finrank_rootSpace_eq_one`'dır ve `LieAlgebra.IsKilling.rootSystem` kökleri bir kök sistemi olarak verir. Eşleniklik teoremi henüz Mathlib'de yoktur.

## Başka kitaplar

[@humphreys1972, Kısım 8] maksimal toral alt cebirlerden Öklid uzayına aynı yolu izler; aynı kitapta Kısım 15 ve 16, Cartan alt cebirlerini genel olarak ele alır. [@erdmannwildon2006, Bölüm 10] birçok örnekle yavaş ilerler. [@fultonharris1991, Kesim III] her klasik serinin köklerini ve modüllerini, kendilerine ayrılmış derslerde hesaplar.
