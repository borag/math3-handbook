---
title: "Notlar"
source: content/G12-lie-groups/04-lie-correspondence/notes.md
source_hash: "f570955f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Lie, infinitezimal dönüşümlerle ve birim elemanın yakınındaki gruplarla çalıştı [@lie1888]. Schreier soyut sürekli grupları inceledi ve evrensel örtü grubunu kurdu [@schreier1925]. Aynı yıl Weyl, yarı basit grupların temsilleri için kompakt bir grup ile karmaşık bir grup arasında geçiş yaptı [@weyl1925]. Cartan'ın 1930 tarihli derlemesi Lie gruplarını global nesneler olarak ele alır [@cartan1930]. Chevalley'nin 1946 tarihli kitabında manifoldlar için eşleme vardır [@chevalley1946].

Birkhoff 1936'da, Heisenberg grubunun sonsuz devirli bir merkezî alt gruba göre bölüm grubunun bir doğrusal gruba izomorf olmadığını gösterdi [@birkhoff1936]. @exr:lcor-heisenberg-not-matrix bunu ispatlar. @exr:lcor-solvable-subgroups, Witte'nin açıklayıcı bir makalesindeki Önerme 4.3'ün bir parçasıdır; makale bunun için Hochschild'ın bir kitabını anar [@witte2001]. Ado teoremi de aynı yıllardandır. Onun makalelerini görmedik; [@jacobson1962] içinde bir ispat vardır.

## Fizik

@thm:lcor-low-rank teoreminin 5. maddesi gereğince $SL(2, \mathbb{C})$ grubu özel göreliliğin uzayı üzerinde etki eder. $\mathbb{C}^2$'nin, grubun üzerinde etki ettiği elemanlarına spinörler denir ve bunlar bir tam turdan sonra işaret değiştirir. C14 kuantum mekaniğindeki spini ele alır.

## Başka kitaplar

[@lee2013, Bölüm 19-21], @thm:lcor-subgroup için distribüsyonun yapraklarını kullanır. [@hall2015, Bölüm 3 ve 5] matris gruplarında kalır. [@knapp2023, Bölüm I] genel Lie gruplarını ve örtüleri ele alır, [@chevalley1946, Bölüm IV] ise manifoldlar için ilk anlatımdır.

Mathlib'de örtü dönüşümleri `Mathlib/Topology/Covering` içinde, bir kuadratik formun spin grubu da `spinGroup` olarak vardır [@mathlib2026].
