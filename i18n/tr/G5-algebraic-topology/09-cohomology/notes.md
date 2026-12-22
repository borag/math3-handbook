---
title: "Notlar"
source: content/G5-algebraic-topology/09-cohomology/notes.md
source_hash: "e71753f1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

1935 ve 1936'da Alexander ve Kolmogorov, birbirinden bağımsız olarak, simpleksler üzerindeki fonksiyonların, dereceyi yükselten bir kosınırı olan gruplarını buldular [@alexander1936]. Alexander onları her uzay için, nokta sıralıları üzerindeki fonksiyonlarla tanımladı (@exr:coh-alexander) ve ikisi de yeni grupların bir çarpım taşıdığını gördü. Whitney 1938'de değişmeli grupların tensör çarpımını tanımladı [@whitney1938].

Eilenberg ve Mac Lane 1942'de değişmeli grupların genişlemelerini inceledi ve $\operatorname{Ext}(A, G)$ grubunu, bir uzayın katsayıları $G$'de olan kohomolojisinde buldu [@eilenbergmaclane1942]. Cartan ve Eilenberg 1956'da homolojik cebiri, her halka üzerinde türetilmiş funktörler olarak Ext ve Tor ile kurdu [@cartaneilenberg1956].

## Buradan nereye

Bölüm 10, $\mathbb{C}P^2$ ile $S^2 \vee S^4$'ü birbirinden ayıran kup çarpımını tanımlar (@exr:coh-sphere-wedge). Bölüm 11 kapalı manifoldlar için Poincaré dualitesini ispatlar ve tümler derecelerdeki burulmayı karşılaştırmak için @thm:coh-uct teoremini kullanır.

Mathlib'de [@mathlib2026] tensör çarpımı `TensorProduct`, Ext `CategoryTheory.Abelian.Ext`, Tor `CategoryTheory.Tor` ve tekil homoloji `AlgebraicTopology.singularHomologyFunctor`'dur. Tekil kohomoloji, evrensel katsayı teoremi ve çembere giden dönüşümlerin sınıflandırılması Mathlib'de yoktur.

## Başka kitaplar

Hatcher [@hatcher2002, Kısım 3.1 ve 3.A] iki evrensel katsayı teoremini de aynı parçalanan diziyle ispatlar. Massey [@massey1991], tekil teoriden önce hücresel kozincirlerle birçok örnek hesaplar.
