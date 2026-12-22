---
title: "Notlar"
source: content/G6-riemann-surfaces/04-hodge-decomposition/notes.md
source_hash: "820a5b82"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Green 1828'de, gereksindiği potansiyelin var olduğunu fizikten akıl yürüterek savundu, çünkü bir iletken üzerindeki elektrik yükü bir denge bulmak zorundadır [@green1828]. Riemann, 1851 tarihli tezinde ve 1857 tarihli Abel fonksiyonları makalesinde en küçük enerjiyi fonksiyonlar teorisinin temeli yaptı [@riemann1851; @riemann1857] ve ilkeye Dirichlet'nin adını verdi. Weierstrass itirazını, @ex:hodg-weierstrass örneğiyle birlikte, 14 Temmuz 1870'te Berlin Akademisi'nde okudu [@weierstrass1870]. Aynı yıl Schwarz, Dirichlet problemini birçok bölgede, minimum kullanmayan bir alterne yöntemle çözdü [@schwarz1870].

Hilbert 1900'de minimuma geri döndü [@hilbert1900]. Weyl'in 1913 tarihli kitabı Riemann yüzeyleri teorisini Hilbert'in yöntemi üzerine kurdu [@weyl1913]. Weyl 1940'ta minimumun yerine ortogonal izdüşümü koydu ve adını taşıyan lemmayı ispatladı [@weyl1940]. Hodge'un 1941 tarihli kitabı, her boyuttan manifoldlar üzerinde her dereceden harmonik formları ele alır [@hodge1941]. Courant'ın kitabı ilkeyi ve kullanımlarını anlatır [@courant1950].

## Buradan nereye

Bölüm 5, @thm:hodg-functions-exist teoreminin fonksiyonlarını bölenleri ve doğru demetlerini bulmak için kullanır. Bölüm 6, Riemann-Roch teoremini @cor:hodg-dbar sonucundan ispatlar. Bölüm 7, $g$ tane holomorf diferansiyelin periyotlarını inceler ve üçüncü tür diferansiyelleri kullanır. Bölüm 8, her kompakt Riemann yüzeyinin bir cebirsel eğri olduğunu gösterir. Bölüm 9, basit bağlantılı bir yüzey üzerinde @thm:hodg-singularities teoreminin dipolünden başlar.

Mathlib'de [@mathlib2026] normlu bir uzayın tamlaması `UniformSpace.Completion`'dır. İzdüşüm teoremi, `Submodule.HasOrthogonalProjection` ile ilgili dosyalardadır. Orada Weyl lemmasını, bir Riemann yüzeyi üzerinde yıldız operatörünü ya da Hodge ayrışımını bulamadık.

## Başka kitaplar

Donaldson [@donaldson2011], kompakt bir yüzey üzerinde $\Delta \varphi = \rho$ denklemini, Kısım 4.8'in taslağını verdiği yoldan, Riesz temsil teoremi ve Weyl lemmasıyla çözer. Forster [@forster1981] ise $\bar\partial f = \eta$ denklemini diskler üzerinde çözer ve demetlerin (sheaf) kohomolojisini kullanır.
