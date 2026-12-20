---
title: Notlar
source: content/G2-classical-geometry/09-projective-maps/notes.md
source_hash: "d69f9895"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Girard Desargues, 1639 tarihli kısa bir incelemesinde konikleri bir çemberin merkezi izdüşüm altındaki görüntüleri olarak inceledi [@field1987]. Blaise Pascal bu incelemeyi okudu ve 1640 yılında, on altı yaşındayken, konikler üzerine tek sayfalık bir yazı bastırdı. Bu yazıda altıgen teoremi vardı [@pascal1640]. Charles Julien Brianchon, 1806 yılında kutuplar ve kutup doğrularıyla dual teoremi ispatladı [@brianchon1806]. Jean-Victor Poncelet, şekillerin projektif özellikleri üzerine incelemesini Rusya'da savaş esiriyken yazdı ve 1822 yılında bastırdı [@poncelet1822]. Merkezi izdüşümü ve kutupsal karşılıklılığı geometrinin ana araçları hâline getirdi.

August Ferdinand Möbius, 1827 tarihli barisentrik hesabında homojen koordinatları verdi. Bunlarla birlikte çapraz oranı ve düzlemin projektif dönüşümlerini de verdi [@mobius1827]. Jakob Steiner, 1832 yılında konikleri projektif demetlerden kurdu (@thm:pmap-steiner) [@steiner1832]. Karl Georg Christian von Staudt, 1847 yılında kalan son metrik fikirleri ortadan kaldırdı: projektiviteleri harmonik dörtlülerle tanımladı ve koordinatları yalnızca geliş ilişkisinden kurdu [@staudt1847]. Emil Artin, temel teoremin modern anlatımını verdi. Bunu herhangi bir bölme halkası üzerindeki yarı doğrusal dönüşümlerle yaptı [@artin1957].

## Buradan nereye

Bölüm 10, imzası $(2, 1)$ olan bir formdan hiperbolik düzlemi kurar. Bölüm 12, onu $\mathbb{RP}^2$ içindeki bir koniğin içine Klein modeli olarak yerleştirir. Orada doğrular kirişlerdir, izometriler koniği koruyan projektif dönüşümlerdir ve uzaklık, bir çapraz oranın logaritmasının yarısıdır. Bölüm 11, dört karmaşık sayının çapraz oranını kullanır. Bu oran, $\mathbf{P}^1(\mathbb{C})$ uzayının çapraz oranıdır. @alg:pmap-four-points içindeki dört noktalı projektif dönüşüm, bilgisayarlı görmedeki homografidir. Homografi fotoğrafları düzeltir ve onları panoramalar hâlinde birleştirir.

## Başka kitaplar

Richter-Gebert, projektif geometriyi ana araçlar olarak determinantları ve çapraz oranları kullanarak işler ve burada kullanılan türden, hesaplamaya dayanan birçok ispat verir [@richtergebert2011]. Stillwell, geometriye dört yoldan girişi anlatan kısa bir derste projektif dönüşümleri ve çapraz oranı işler [@stillwell2005]. Coxeter ve Greitzer, klasik teoremleri şekillerle Bölüm 3 ve 6'da verir [@coxeter1967].

Mathlib'de `Projectivization.map` vardır; bu, bire bir yarı doğrusal bir dönüşümün verdiği projektif uzaylar arası dönüşümdür. $\mathrm{PGL}_n(R)$ grubu `Matrix.ProjGenLinGroup` olarak yazılır ve `PGL.mk_smul_mk`, bir $K$ cismi için bu grubun $\mathbf{P}(K^n)$ üzerindeki etkisini verir. `generalLinearGroup_is_two_pretransitive` örneği, etkinin herhangi iki farklı noktayı herhangi iki noktaya götürdüğünü söyler. Mathlib'de çapraz oran, projektif konik ya da Pascal teoreminin bir ifadesini bulamadık [@mathlib2026].
