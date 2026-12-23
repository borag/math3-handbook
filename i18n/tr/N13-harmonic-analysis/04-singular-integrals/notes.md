---
title: "Notlar"
source: content/N13-harmonic-analysis/04-singular-integrals/notes.md
source_hash: "f5e278b8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

M. Riesz 1928'de, Hilbert dönüşümünün $L^p$ üzerindeki sınırını, analitik fonksiyonlarla bir ispatla yayımladı [@riesz1928]. Tricomi 1928'de iki değişkenli tekil integralleri inceledi ve Giraud ile Mikhlin böyle integralleri 1952'den önce inceledi. Calderón ve Zygmund 1952'de $L^p$ üzerindeki sınırları, bir fonksiyonun bir yükseklikte kesilmesiyle ispatladı [@calderonzygmund1952]. 1956 tarihli makaleleri dönmeler yöntemini içerir ve hiç pürüzsüzlüğü olmayan çekirdekleri ele alır [@calderonzygmund1956]. Hörmander çekirdek üzerindeki integral koşulunu 1960'ta buldu [@hormander1960].

Maksimal kesilme için olan eşitsizlik 1955'tendir [@cotlar1955]. Benedek, Calderón ve Panzone 1962'de Banach uzaylarındaki değerleri ele aldı [@benedek1962]. David ve Journé T1 teoremini 1984'te buldu [@davidjourne1984].

## Buradan nereye

Bölüm 5 teoremi bir Hilbert uzayındaki değerlerle, Bölüm 6 Hörmander koşulunu çarpanlar için kullanır. Bölüm 7 ve 8, $p = \infty$ ve $p = 1$ uçlarını ele alır ve Bölüm 9 ağırlıkları ekler. N11 ikinci türevlerin sınırını kullanır.

## Başka kitaplar

[@stein1970, Bölüm II ve III] klasik anlatımdır. [@duoandikoetxea2001, Bölüm 4 ve 5] dönmeler yönteminden başlar ve T1 teoremini Bölüm 9'da verir. [@grafakos2014, Bölüm 5] birçok sabit verir. [@stein1993, Bölüm I], @exr:hcz-doubling alıştırmasındaki gibi, ikiye katlama özelliği olan bir ölçü taşıyan uzaylarda çalışır.

Mathlib'de ılımlı distribüsyonların çarpanları vardır, ama bu satırlar yazılırken tekil integraller, zayıf $L^p$ ve bir ayrışım yoktur [@mathlib2026]. Carleson projesi ayrışımı ve ikiye katlama özelliği olan uzaylarda bir zayıf sınırı Lean'de ispatlar.
