---
title: Notlar
source: content/F14-monoidal-categories/02-coherence/notes.md
source_hash: "2057e766"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Stasheff, çarpımı bir yol farkıyla, sonra da yollar arasındaki yollar farkıyla birleşmeli olan uzayları inceledi. 1963'te bütün parantezlemelerin çokyüzlülerini betimledi [@stasheff1963]. Aynı yıl Mac Lane tutarlılık teoremini sözcüklerin yeniden yazılmasıyla ispatladı [@maclane1963natural]. Onun aksiyom listesi bugünkünden daha uzundu ve Bölüm 1, Kelly'nin bu listeyi nasıl kısalttığını anlatır.

Epstein 1966'da funktörler için bir tutarlılık teoremi ispatladı [@epstein1966b]. @thm:mlch-strictification için modül endofunktörleriyle verilen ispat, Joyal ve Street'in örgülü kategoriler üzerine makalesinde [@joyalstreet1993] ve Etingof, Gelaki, Nikshych ve Ostrik'in kitabında [@etingof2015, Bölüm 2] bulunur. Dört adım için o kitabı izledik.

## Buradan nereye

Bu cilt buradan sonra tensör çarpımlarını, @sec:mlch-coherence kısmındaki uzlaşım gereğince parantezsiz yazar. Bölüm 3 morfizmaları ip diyagramları olarak çizer. Bir diyagram ne parantezleri ne de birimleri gösterir ve bu, @thm:mlch-coherence sayesinde güvenlidir. Bölüm 5 formel morfizmalara değiş tokuş dönüşümlerini ekler ve orada iki morfizmanın eşit olup olmadığına artık yalın sözcük karar vermez.

@prop:mlch-skeletal bir sınıflandırmanın başlangıcıdır: bir $\omega$ koçevrimi, bütün izomorf nesneler eşit yapıldığında birleştiriciden geriye kalandır.

## Mathlib

Serbest monoidal kategori, harflerin bir `C` tipi için, Mathlib'de `FreeMonoidalCategory C` adını taşır [@mathlib2026]. @prop:mlch-free içindeki $\operatorname{ev}_X$ funktörü `FreeMonoidalCategory.project` adını taşır. En çok bir formel morfizma olduğunu söyleyen teorem, `FreeMonoidalCategory.subsingleton_hom` örneğidir. Bu teorem, bir sözcük ile onun normal biçimi arasındaki izomorfizma olan `FreeMonoidalCategory.fullNormalizeIso` kullanılarak çıkarılır. Oradaki normal biçimde, @eq:mlch-normalize eşitliğindeki gibi, parantezler soldadır ve biçim birimle başlar. Dosya, ispatın Beylin ve Dybjer'in 1996 tarihli bir makalesini izlediğini söyler; onlar bu ispatı bir ispat asistanında yazmıştır.

Taktikler `monoidal`, `monoidal_nf` ve `monoidal_coherence` taktikleridir. $\mathcal{C} \to \mathcal{C}$ funktörleri üzerindeki monoidal yapı `endofunctorMonoidalCategory` adını taşır. $\mathcal{E}(\mathcal{C})$ kategorisini, bir katılaştırma teoremini ya da Isbell'in örneğini Mathlib'de bulamadık.

## Başka kitaplar

[@maclane1998, Bölüm VII] yeniden yazmayla verilen ispatı ve Isbell'in örneğini içerir. [@etingof2015, Bölüm 2] tutarlılık teoremini katılaştırmadan, bir prizma resmiyle çıkarır. Aynı bölümde, bir derecesi ve bir koçevrimi olan $1$ boyutlu uzaylar için, daha büyük bir grupla kurulan katı bir kategori vardır.
