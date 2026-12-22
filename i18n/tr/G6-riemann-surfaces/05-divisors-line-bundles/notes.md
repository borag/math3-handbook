---
title: "Notlar"
source: content/G6-riemann-surfaces/05-divisors-line-bundles/notes.md
source_hash: "ee954127"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Riemann 1857'de, bir yüzey üzerindeki kaç fonksiyonun verilen $m$ noktada en çok basit kutupları olduğunu sordu ve serbest sabitlerin sayısı için bir alt sınır buldu [@riemann1857]. Öğrencisi Roch bu sayıyı 1865'te belirledi [@roch1865]. Bölen sözcüğü aritmetikten gelir. Dedekind ve Weber kuramı 1882'de, yüzeyler ve limitler olmadan, bir eğrinin fonksiyonlarının cisminden kurdu [@dedekindweber1882]. Orada noktalar, @exr:divl-dedekind-weber içindeki gibi, idealler ya da değerlemeler olur ve fonksiyonların bölenleri sayıların çarpanlara ayrılışlarının rolünü oynar. Brill ve Noether aynı kuramı 1874'te, bir düzlem eğrisi üzerinde başka eğrilerin kestiği nokta grupları yoluyla işledi [@brillnoether1874]. Doğrusal sistemler bu geometrik çizgiden gelir. Weil, Hasse'ye yazdığı ve 1938'de basılan bir mektupta Riemann-Roch teoreminin cebirsel bir ispatını verdi [@weil1938]. Serre 1955'te demetleri (sheaf) cebirsel geometriye getirdi [@serre1955].

## Buradan nereye

Bölüm 6, $l(D)$'yi ikinci bir terim farkıyla hesaplar: $l(D) - l(K - D) = \deg D + 1 - g$, yani Riemann-Roch teoremi. Bölüm 7, derecesi $0$ olan hangi bölenlerin esas olduğuna, bir simit üzerindeki toplamın yerine holomorf diferansiyellerin integralleriyle karar verir. Bölüm 8, her kompakt Riemann yüzeyini bir projektif uzaya gömmek için büyük $n$ ile $|n p|$'yi kullanır.

Mathlib'de [@mathlib2026] $\mathbb{C}$'nin bir alt kümesi üzerindeki bir fonksiyonun böleni `MeromorphicOn.divisor`'dur. Değerleri `meromorphicOrderAt` mertebeleridir ve tipi `Function.locallyFinsuppWithin`, yani desteği yerel olarak sonlu olan fonksiyonlardır. @eq:divl-div-product kuralı, her noktada mertebesi sonlu olan fonksiyonlar için `MeromorphicOn.divisor_mul`'dur. Kompakt bir Riemann yüzeyi üzerindeki bölenleri, sınıflarını ya da $L(D)$ uzayını onda bulamadık.

## Başka kitaplar

Miranda [@miranda1995] birçok örnek üzerinde bölenleri, doğrusal sistemleri ve onların dönüşümlerini hesaplar. Forster [@forster1981] baştan itibaren demetlerle (sheaf) çalışır ve kendi kitabının Kısım 29'unda her holomorf doğru demetinin meromorf bir kesiti olduğunu ispatlar. Griffiths ve Harris [@griffithsharris1978], herhangi bir boyuttaki karmaşık manifoldlar üzerinde bölenleri, doğru demetlerini ve eğriliği işler.
