---
title: "Notlar"
source: content/A9-lie-algebras/11-highest-weight-modules/notes.md
source_hash: "8ad419b1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Élie Cartan 1913'te $\mathbb{C}$ üzerindeki basit Lie cebirlerinin sonlu boyutlu indirgenemez modüllerini en yüksek ağırlıklarıyla sınıflandırdı. Temel ağırlıkların modüllerini durum durum kurdu, ötekileri tensör çarpımlarının içinde buldu. Bütün tipler için aynı anda geçerli olan cebirsel bir kuruluş, zarf cebirini kullanır. Bunu Harish-Chandra 1951'de yayımladı [@harishchandra1951]. Bu kuruluş, @exr:hwm-harish-chandra alıştırmasındaki gibi, $U(\mathfrak{g})$'nin bir sol ideale göre bölüm modülünü alır.

$M(\lambda)$ modülleri adını, sonuçlarını 1968'de duyuran Daya-Nand Verma'nın tezinden alır [@verma1968]. Verma, bunların herhangi ikisi arasındaki sıfırdan farklı her homomorfizmanın birebir olduğunu ispatladı (@prop:hwm-verma-injective) ve böyle birçok homomorfizma buldu. Bernstein, Gelfand ve Gelfand 1971'de başkalarının olmadığını gösterdi [@bernstein1971]. Kostant'ın $L(\lambda)$'daki katlılıklar için 1959 tarihli formülü, @def:hwm-partition-function tanımındaki $p$ fonksiyonunu kullanır.

## Buradan nereye

Sonlu boyutlu modülleri artık adlarıyla biliyoruz, ama boyutlarını yalnızca küçük durumlarda bulduk. Bölüm 12; karakterler, boyutlar ve katlılıklar için Weyl, Freudenthal ve Kostant formüllerini ispatlar.

Baskın ağırlıklar, kompakt Lie gruplarının indirgenemez temsillerini de etiketler. @ex:hwm-b2 örneğindeki $\mathfrak{so}_5$'in spin modülü, $SO(5)$'in çift örtüsünün bir temsilidir.

Mathlib'de [@mathlib2026] `LieModule.Weight` yapısı, nilpotent bir $H$ Lie cebiri üzerinde, verilen bir modülde genelleştirilmiş ağırlık uzayı sıfırdan farklı olan bir fonksiyonu tutar. `LieModule.Weight.instFinite` örneği (instance), burulmasız bir Noether modülünün sonlu sayıda ağırlığı olduğunu söyler. `LieModule.iSupIndep_genWeightSpace` teoremi, @exr:hwm-lean alıştırmasının kullandığı bağımsızlıktır. Bu el kitabının kontrol ettiği sürümde yarı basit bir Lie cebirinin ağırlık kafesini, Verma modülünü ve en yüksek ağırlık teoremini bulamadık.

## Başka kitaplar

Humphreys [@humphreys1972] $L(\lambda)$'yı bir Verma modülünün bölüm modülü olarak kurar ve en yüksek ağırlık teoremini bizim gibi ispatlar. Carter [@carter2005] benzer bir ispat verir ve basit cebirlerin temel modüllerini tip tip betimler. Etingof'un ders notları [@etingof2024] konuyu Lie gruplarıyla birlikte işler. [@humphreys2008] kitabı, Verma modüllerini ve bölüm modüllerini içeren modül kategorisi üzerinedir. Kac [@kac1990], sonsuz boyutlu cebirler üzerindeki en yüksek ağırlık modüllerini ele alır; bunlar için bu bölümün yalnızca bazı parçaları doğru kalır.
