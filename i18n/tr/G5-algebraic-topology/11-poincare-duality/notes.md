---
title: "Notlar"
source: content/G5-algebraic-topology/11-poincare-duality/notes.md
source_hash: "c6d4bbbe"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Poincaré, kapalı ve yönlendirilebilir manifoldlar için $b_k = b_{n-k}$ dualitesini 1895 tarihli Analysis situs'unda ifade etti [@poincare1895]. Heegaard 1898'de ispatı ve tanımları eleştirdi. Poincaré 1899 tarihli birinci ekinde Kısım 11.1'in dual hücreleriyle yanıt verdi ve bir üçgenlemenin ve onun dualinin geliş matrislerini karşılaştırdı [@poincare1899b]. Burulma katsayıları ikinci ekinde geldi, onlarla birlikte de burulmanın, @cor:pdual-betti-symmetry sonucunun ispatladığı, $k$ ve $n - k - 1$ derecelerindeki dualitesi.

Veblen'in 1922 tarihli Colloquium dersleri, kombinatoryal teorinin ilk sistemli anlatımını, komplekslerle verilen manifoldlar için dualiteyle birlikte verdi [@veblen1922]. Aynı yıl Alexander, bir kompleksin bir küredeki tümleyeni için bir dualite ispatladı; bu, Jordan ve Brouwer'ın ayırma teoremini genişletir [@alexander1922]. Lefschetz 1926'da çevrimlerin kesişimini kurdu, dualiteyi sınırlı manifoldlara genişletti ve onu sabit noktaları saymak için kullandı [@lefschetz1926]. De Rham 1931'de, kapalı formların periyotlarının pürüzsüz bir manifoldun gerçek kohomolojisini verdiğini ispatladı [@derham1931]; bu, Kısım 11.7'deki teoremdir.

Kap çarpımı, kup çarpımıyla birlikte Whitney'nin 1938 tarihli makalesinde ortaya çıktı [@whitney1938b]. Kısım 11.5'in, kompakt desteklerle ve açık kümeler üzerinde tümevarımla yapılan ispatı, üçgenlemesi olmayan topolojik manifoldlar için de işler.

## Buradan nereye

Bölüm 12 sabit noktaları izlerle sayar. Kapalı ve yönlendirilmiş bir manifold üzerinde, bir dönüşümün Lefschetz sayısı, $M \times M$ üzerindeki dualite gereğince, grafiğinin köşegenle kesişim sayısıdır. G6, kapalı bir yüzeyin $H_1$'i üzerindeki kesişim formunu holomorf formların periyotları için kullanır. Diferansiyel topoloji, dereceyi ve altmanifoldların kesişim sayılarını transversallikle tanımlar ve onları bu bölümün eşleşmeleriyle özdeşleştirir. Bir vektör demetinin Thom izomorfizması @thm:pdual-duality teoremini genelleştirir ve kesişim formunun imzası, bir $4$-manifoldun bir karakteristik sayısıdır.

Mathlib'de [@mathlib2026] determinant `Matrix.det`, dejenere olmayan çift doğrusal formlar `LinearMap.BilinForm.Nondegenerate`'tir. Gerçek bir vektör uzayının yönlendirmeleri, yani @def:pdual-orientation tanımının yerel resmi, `Orientation`'dır. Tekil kohomoloji, kap çarpımı, temel sınıf ve Poincaré dualitesi henüz Mathlib'de yoktur.

## Başka kitaplar

Hatcher [@hatcher2002, Kısım 3.3] dualiteyi, bu bölümün yaptığı gibi, kompakt desteklerle ispatlar ve yönlendirmeleri $M_R$ örtüsüyle ele alır. Bredon [@bredon1993, Bölüm VI] kap çarpımını ve dualiteyi, aynı bölümde kesişim çarpımı ve Lefschetz sabit nokta teoremiyle birlikte ele alır.
