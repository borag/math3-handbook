---
title: "Notlar"
source: content/F6-category-theory/08-monads/notes.md
source_hash: "bbc0abd8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Godement, demetler üzerine kitabında, demetlerin çözülümlerini kurmak için “standart inşa” adıyla bir monad kullandı [@godement1958]. Huber 1961'de her eşlenikliğin bir monad verdiğini gösterdi. 1965'te Eilenberg ile Moore [@eilenbergmoore1965] ve Kleisli [@kleisli1965], birbirinden bağımsız olarak, her monadın bir eşleniklikten geldiğini gösterdi. Eilenberg ile Moore cebirleri, Kleisli ise serbest cebirleri kullandı. 1980'lere kadar bir monad için “triple” (üçlü) adı yaygındı ve bazı yazarlar bu adı hâlâ kullanır.

Beck, monadiklik teoremini 1967 tarihli tezinde ispatladı [@beck1967]. Bu tez basılmadan önce onlarca yıl elden ele dolaştı. Manes ultrafiltre monadını buldu ve cebirlerinin kompakt Hausdorff uzayları olduğunu ispatladı [@manes1969]. Demek ki kompakt Hausdorff uzayları, işlemlerinin argüman sayısı için hiçbir sınır yeterli olmadığı halde, $\mathsf{Set}$ üzerindeki bir monadın cebirleridir. Moggi, monadları yan etkili programların bir modeli olarak önerdi [@moggi1991] ve Wadler onları fonksiyonel programlamanın bir yöntemi yaptı [@wadler1995]. Haskell kısa süre sonra `Monad` sınıfını benimsedi, Lean de onu oradan aldı.

## Buradan nereye

Bölüm 9 toplamsal kategorileri ve Abel kategorilerini inceler; bu bölümün koeşitleyicileri orada koçekirdeklere dönüşür. Bölüm 10, bir monadın, çarpımı bileşke olan endofunktörler kategorisinde bir monoid nesnesi olduğunu gösterir ve bu, @sec:mnd-examples kısmındaki benzetmeyi kesinleştirir. $\mathsf{Set}$ üzerindeki bir monadın cebirleri, evrensel cebirin varyetelerini de verir: @prop:mnd-grp-monadic önermesinin gösterdiği gibi grupları, halkaları ve modülleri.

`monad` paketi, sonlu kümeler üzerinde bir monadın yasalarını @alg:mnd-laws ile kontrol eder ve Kleisli morfizmalarının bileşkesini @alg:mnd-kleisli ile alır. Bir monadın sonlu bir küme üzerindeki cebirlerini @alg:mnd-algebras ile, sonlu bir kümenin ultrafiltrelerini @alg:mnd-ultrafilter ile listeler. Testleri belki, kuvvet kümesi ve grup etkisi monadlarını kontrol eder. $2$ elemanlı bir küme üzerindeki $4$ monoid yapısını liste cebirleri olarak bulur, bunlar izomorfizma farkıyla $2$ tanedir. Ayrıca $4$ elemanlı bir küme üzerinde kısmi fonksiyonların bir Kleisli bileşkesini, $3$ elemanlı bir kümenin $3$ ultrafiltresini ve durum monadındaki bir programı kontrol eder.

## Mathlib

Mathlib'de [@mathlib2026] bir monad, `η` ve `μ` alanları ile `assoc`, `left_unit` ve `right_unit` yasaları olan `CategoryTheory.Monad`'dır, bir komonad ise `CategoryTheory.Comonad`'dır. @thm:mnd-from-adjunction, `Adjunction.toMonad` ve `Adjunction.toComonad` ile verilir. Bir cebir `Monad.Algebra`, morfizmaları `Monad.Algebra.Hom`'dur. @thm:mnd-eilenberg-moore teoremindeki eşleniklik, `Monad.free` ile `Monad.forget` arasındaki `Monad.adj`'dir. Kleisli kategorisi, `Kleisli.Adjunction.adj` eşlenikliğiyle birlikte `CategoryTheory.Kleisli`'dir. Karşılaştırma funktörü `Monad.comparison`'dır ve monadik bir funktör `MonadicRightAdjoint` sınıfıdır. @thm:mnd-beck, `Monad.monadicOfCreatesGSplitCoequalizers` ile, karşıtı da `Monad.createsGSplitCoequalizersOfMonadic` ile verilir. Bir parçalanan koeşitleyici `CategoryTheory.IsSplitCoequalizer`'dır.

## Başka kitaplar

[@maclane1998, Bölüm VI] monadları, cebirleri, karşılaştırma funktörünü ve Beck teoremini ele alır ve kompakt Hausdorff uzaylarının kümeler üzerinde monadik olduğunu ispatlar. [@riehl2016, Bölüm 5] çok sayıda örnek ve monadiklik teoreminin, @thm:mnd-beck ile aynı adımları izleyen bir ispatını verir.
