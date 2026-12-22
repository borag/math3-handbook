---
title: "Notlar"
source: content/P4-stochastic-processes/09-gaussian-processes/notes.md
source_hash: "d7341f41"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

James Mercer'in bir çekirdeğin açılımı üzerine teoremi 1909'dandır [@mercer1909]. Norbert Wiener, 1923'te Brown hareketinin dağılımını bir fonksiyon uzayı üzerine koydu [@wiener1923]. George Uhlenbeck ve Leonard Ornstein, 1930'da sürtünmeli bir parçacığın hızını ve yer değiştirmesini ele aldı [@uhlenbeckornstein1930]. Joseph Doob'un 1953 tarihli kitabı durağan süreçleri ve Gauss süreçlerini uzun uzun ele alır [@doob1953]. Benoit Mandelbrot ve John Van Ness, 1968'de kesirli Brown hareketlerini bu adla inceledi [@mandelbrotvanness1968]. Kari Karhunen ve Michel Loève, adlarını Kısım 9.6'nın açılımına verdi.

Mauna Loa için kovaryans, Carl Rasmussen ve Christopher Williams'ınkidir (2006). Onların verisi 2003'te biter [@rasmussenwilliams2006, Kısım 5.4.3].

## Buradan nereye

Bölüm 10, kovaryans üzerine, yolları sürekli olan bir versiyonun var olmasını sağlayan bir koşul verir.

## Başka kitaplar

Durağan süreçler için Doob (1953) [@doob1953]. Regresyon ve kovaryansın seçimi için Rasmussen ve Williams (2006) [@rasmussenwilliams2006].

## Lean

Mathlib'de `ProbabilityTheory.IsGaussianProcess`, birlikte Gauss olan süreçlerin sıfır kovaryanslardan gelen bağımsızlığı ve @exr:gpr-lean-min alıştırmasının kullandığı, Brown hareketinin sonlu boyutlu dağılımları vardır. Mathlib'de bir Ornstein-Uhlenbeck süreci, bir sürecin spektral ölçüsü ya da Mercer teoremi bilmiyoruz [@mathlib2026].
