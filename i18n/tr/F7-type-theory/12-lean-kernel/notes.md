---
title: Notlar
source: content/F7-type-theory/12-lean-kernel/notes.md
source_hash: "a12ea426"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

De Bruijn, her ispatı küçük bir denetleyicinin okuması için Automath'ı tasarladı. Dilin anlatımı, F4'ün de Bruijn ölçütü dediği fikri ortaya koyar [@debruijn1970]. Diaconescu 1975'te, seçim aksiyomunun geçerli olduğu bir toposun Boole olduğunu ispatladı [@diaconescu1975]. Goodman ve Myhill bu argümanı yapıcı küme teorisi için verdi [@goodman1978]. De Moura, Kong, Avigad, van Doorn ve von Raumer 2015'te ilk Lean'i anlattı. Bu sistemde küçük bir çekirdek, ayrıntılandırıcıdan ayrı tutuluyordu [@demoura2015]. De Moura ve Ullrich, sistemin büyük bölümünün Lean'in kendisiyle yazıldığı yeni bir gerçekleştirme olan Lean 4'ü anlattı [@demoura2021]. Carneiro, Lean 3'ün tip teorisini eksiksiz olarak yazdı ve onun modelini küme teorisi içinde kurdu [@carneiro2019]. Daha sonra Lean 4'ün çekirdeğini `lean4lean` adıyla yeniden Lean ile yazdı [@carneiro2024].

## Buradan nereye

Bölüm 13, çekirdeğini bu bölümde okuduğumuz tip teorisinin gücünü ölçer. Konusu, Lean'in erişilemez kardinaller içeren küme teorisine göre tutarlılığıdır. Bu tutarlılık burada @thm:lkern-carneiro ile ifade edilmiştir.

## Başka kitaplar

[@leanreference2026], Lean'in aksiyomlarını, dışa aktarma biçimini ve dış çekirdekleri verir. Bir ispatı doğrulamak için öneriler de içerir. [@avigad2024tpil], Lean'in aksiyomlarını ve bölüm tiplerini kullanıcının bakış açısından tanıtır. [@carneiro2019], Lean 3 çekirdeğinin eksiksiz kurallarını ve @thm:lkern-carneiro içindeki olguların ispatlarını verir.
