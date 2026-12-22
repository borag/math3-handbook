---
title: "Monadlar ve cebirleri"
source: content/F6-category-theory/08-monads/index.md
source_hash: "0beb70ac"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathcal{C}$'den $\mathcal{D}$'ye bir $F \dashv G$ eşlenikliği, $\mathcal{C}$ üzerinde $G \circ F$ funktörünü verir. Bir küme üzerindeki serbest monoid için $G(F(X))$, $X$'in harfleriyle yazılan kelimelerin kümesidir. Kelimelerden oluşan bir kelime, tek bir kelimeye düzleştirilebilir ve bir harf, uzunluğu bir olan bir kelimedir. Bu iki dönüşüm, bir düzey yukarıda, bir monoidin yasalarını sağlar: düzleştirme birleşmelidir ve harfler onun için birimdir. Böyle iki dönüşümü olan bir funktör bir monaddır. @fig:mnd-list içindeki resim, listeler için düzleştirme fonksiyonunu ve bu fonksiyonun $[a, b, b]$ listesine gönderdiği liste listelerini gösterir.

::: figure fig:mnd-list {fig=f6-mnd-list width=0.9}
Liste monadının çarpması, listelerden oluşan bir listeyi düzleştirir. Solda: $\mu$, $[[a, b], [\,], [b], [a, a, b]]$ liste listesini $[a, b, b, a, a, b]$ listesine gönderir. Elemanların sırasını korur ve köşeli ayraçları unutur; sonucun $6$ olan uzunluğu, uzunlukların $2 + 0 + 1 + 3$ toplamıdır. Sağda: $\mu$'nün $[a, b, b]$ listesine gönderdiği, boş olmayan listelerden oluşan $4$ liste; $2$ aralık arasından seçilen her kesme noktaları kümesi için bir tane vardır. Program, $\{a, b\}$ üzerinde, uzunluğu en çok $3$ olan en çok $3$ üyeli her liste listesini düzleştirir. $1$'den $5$'e kadar her $n$ için, uzunluğu $n$ olan bir kelimenin boş olmayan listelerden oluşan ters görüntülerinin sayısının $2^{n-1}$ olduğunu kontrol eder.
:::

Monadlar, ortada bir eşleniklik görünmeden de ortaya çıkar. Listeler, alt kümeler, eksik olabilen değerler ve bir grubun etkileri, hepsi $\mathsf{Set}$ üzerinde monad verir. Bir uzayın kapanışı, alt kümelerinin kısmi sıralı kümesi üzerinde bir monaddır. Bir küme üzerindeki ultrafiltreler bir monad verir ve bu monadın cebirleri kompakt Hausdorff uzaylarıdır. Bir monadın cebirleri vardır ve liste monadının cebirleri monoidlerdir. Demek ki bir monad, cebirsel bir yapıyı işlemlerinin adını vermeden betimler.

Her monad bir eşleniklikten, iki uç yoldan gelir. Kleisli kategorisi yalnızca serbest cebirleri tutar, Eilenberg-Moore kategorisi ise hepsini tutar. Beck teoremi, bir eşlenikliğin $\mathcal{D}$ kategorisinin ne zaman onun monadının cebirleri kategorisi olduğunu söyler. Gruplar, halkalar ve modüller bu testi geçer, topolojik uzaylar geçemez. Programlamada Moggi, monadları yan etkili programlar için kullandı ve Kleisli bileşkesi böyle programların bileşkesidir.

Bir Go paketi olan `monad`, sonlu kümeler üzerinde tablolarla verilen monadlarla hesap yapar. Monad yasalarını kontrol eder, Kleisli oklarının bileşkesini alır, sonlu bir küme üzerinde bir monadın cebirlerini ve sonlu bir kümenin ultrafiltrelerini listeler.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- monadı ve komonadı tanımlamak ve küçük kümelerde liste, belki, kuvvet kümesi ve etki monadlarının yasalarını kontrol etmek;
- bir kısmi sıralı küme üzerindeki bir monadın bir kapanış operatörü olduğunu ve her eşlenikliğin bir monad ve bir komonad verdiğini göstermek;
- bir monadın cebirlerini tanımlamak ve liste, kuvvet kümesi, belki ve etki monadları ile bir kapanış operatörü için bunları belirlemek;
- Kleisli ve Eilenberg-Moore kategorilerini kurmak, her monadın bir eşleniklikten geldiğini ispatlamak ve karşılaştırma funktörlerini bulmak;
- Beck monadiklik teoremini ifade edip ispatlamak ve grupların, halkaların, modüllerin ve uzayların unutkan funktörlerinin monadik olup olmadığına karar vermek;
- ultrafiltre monadını kurmak ve kompakt Hausdorff uzayları üzerine Manes teoremini ifade etmek;
- liste, belki ve durum monadlarıyla Go'da ve Lean'de yan etkili programlar yazmak.

## Ön koşullar

Bölüm 1'den [[monoid|monoidler]], [[preorder|ön sıralamalar]] ve [[split-epimorphism|parçalanan epimorfizmalar]] gerekir. Bölüm 2'den [[functor|funktörler]] ve [[natural-transformation|doğal dönüşümler]] gerekir. Bölüm 3'ten [[equivalence-of-categories|kategorilerin denklikleri]] ve @thm:eqv-criterion ölçütü gerekir. Bölüm 5'ten [[coequalizer|koeşitleyiciler]] ve [[creates-limits|limitlerin yaratılması]] gerekir. Bölüm 6'dan [[adjunction|eşleniklikler]], bunların birimleri, kobirimleri ve üçgen özdeşlikleri ile [[galois-connection|Galois bağlantıları]] gerekir. A3'ten [[group-action|grup etkileri]] (A3, Bölüm 4) gerekir. F3'ten [[set-filter|filtreler]] ve ultrafiltreler (F3, @def:club-ultrafilter) gerekir. G1'den [[kuratowski-closure-operator|Kuratowski kapanış operatörü]] (G1, @thm:tsp-closure-axioms) ve ultrafiltrelerle betimlenen [[top-compact-space|kompakt]] [[hausdorff-space|Hausdorff uzayları]] (G1, @thm:fil-compact-ultrafilters) gerekir.
