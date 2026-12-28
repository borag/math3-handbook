---
title: Notlar
source: content/F14-monoidal-categories/04-hopf-algebras/notes.md
source_hash: "c1bb34d0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

1941'de Hopf, sol ve sağ çarpmaların derecesi sıfırdan farklı olan, sürekli bir çarpımı bulunan kapalı yönlendirilmiş manifoldları inceledi [@hopf1941]. Böyle bir manifoldun rasyonel homoloji halkasının, boyutları tek sayı olan kürelerin bir çarpımınınki olduğunu ispatladı. Bugünkü dille, manifoldun çarpımı onun kohomolojisi üzerinde bir koçarpım verir. Milnor ve Moore 1965'te dereceli Hopf cebirlerinin yapısını inceledi [@milnormoore1965]. 1969'da Larson ve Sweedler, sonlu boyutlu bir Hopf cebirinin dejenere olmayan birleşmeli bir çift doğrusal formu olduğunu [@larsonsweedler1969], dolayısıyla bir Frobenius cebiri olduğunu ispatladı. Taft örneklerini 1971'de, antipodun mertebesinin 4'ten başlayarak herhangi bir çift sayı olabileceğini göstermek için kurdu [@taft1971]. Bu örnekler en küçük durum olarak Sweedler cebirini içerir.

## Buradan nereye

Bölüm 9, bir Hopf cebirinin modüllerini ve komodüllerini, tensör çarpımları ve dualleriyle birlikte ele alır ve Larson ve Sweedler'in teoremini ispatlar. Kısım 11.2'de değişmeli Hopf cebirleri, afin grup şemaları üzerindeki fonksiyonlardır.

## Mathlib

Mathlib'de [@mathlib2026] `Coalgebra`, `Bialgebra` ve `HopfAlgebra` sınıfları, `IsGroupLikeElem` ve `Bialgebra.IsPrimitiveElem` yüklemleri ve bir monoidal kategoride `MonObj`, `ComonObj`, `BimonObj` ve `HopfObj` vardır. Grup benzeri elemanların bağımsızlığı `linearIndepOn_isGroupLikeElem`, @thm:hpfm-antipode içindeki madde 2 ise `HopfAlgebra.antipode_mul_antidistrib` adını taşır. Taft adıyla yapılan bir arama hiçbir şey bulmadı.

## Başka kitaplar

Montgomery [@montgomery1993] ve Kassel [@kassel1995] bir cisim üzerindeki Hopf cebirlerini ele alır. Joyal ve Street [@joyalstreet1991b] onları monoidal kategorilerle ilişkilendirir. Heunen ve Vicary [@heunenvicary2019] kuantum teorisinde Frobenius monoidlerini ve resimlerini kullanır.
