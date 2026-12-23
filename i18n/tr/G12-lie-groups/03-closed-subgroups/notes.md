---
title: "Notlar"
source: content/G12-lie-groups/03-closed-subgroups/notes.md
source_hash: "cee824f6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Von Neumann 1929'da, tersinir matrislerin kapalı bir grubunun analitik bir manifold olduğunu ispatladı [@vonneumann1929]. Cartan'ın 1930 tarihli derlemesinde, herhangi bir Lie grubunun kapalı alt grupları için teorem vardır [@cartan1930]. Chevalley'nin 1946 tarihli kitabı Lie gruplarını bir bütün olarak manifoldlar biçiminde ele alır [@chevalley1946].

Stiefel 1935'te manifoldlar üzerindeki yön alanlarının sistemlerini inceledi [@stiefel1935] ve çatıların manifoldları onun adını taşır. Hurewicz aynı yıl bütün boyutlardaki homotopi gruplarını inceledi [@hurewicz1935]. @thm:gsub-exact-sequence içindeki dizi, bu gruplar için daha uzun bir dizinin sonudur. Lif demetleri üzerine ilk kitabı Steenrod yazdı [@steenrod1951].

Montgomery ve Samelson, küreler üzerinde geçişli olarak etki eden grupları inceledi [@montgomerysamelson1943]. @exr:gsub-sphere-groups alıştırmasındaki problem oradan gelir. Higham, kutupsal çarpan için Newton yinelemesini matrislerin bir ölçeklenmesiyle hızlandırdı ve kararlılığını inceledi [@higham1986].

## İspatlamadığımız bir teorem

Bir Lie grubunun bir alt grubu, yalnızca sürekli olan yaylarla bağlantılı ise bir Lie alt grubudur. Yamabe bunu iki sayfalık bir notta ispatladı [@yamabe1950]. @exr:gsub-arcwise, pürüzsüz yaylar durumudur.

## Başka kitaplar

[@lee2013, Bölüm 7, 20 ve 21] kapalı alt grupları, bölüm uzaylarını ve yörüngeleri ele alır. [@broeckertomdieck1985, Bölüm I] içinde kompakt grupların homojen uzayları vardır. [@hall2015] kapalı alt grup teoremini matris grupları için ispatlar ve [@knapp2023] bu bölümün çok ötesine gider.

Mathlib'de açık alt gruplar için `Subgroup.isOpen_of_mem_nhds`, $G/N$ topolojik grubu için `QuotientGroup.instIsTopologicalGroup` vardır [@mathlib2026].
