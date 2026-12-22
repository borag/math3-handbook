---
title: "Notlar"
source: content/T2-algebraic-number-theory/11-p-adic-numbers/notes.md
source_hash: "6647f8ae"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Hensel yeni sayıları 1897 tarihli bir notta tanıttı [@hensel1897]. Kuvvet serilerinden yola çıktı: tek değişkenli bir fonksiyonun her noktada bir açılımı vardır ve bir sayının her asalda bir açılımı olmalıdır. 1908 tarihli kitabı cebirsel sayılar teorisini bunların üzerine kurar [@hensel1908]. Ostrowski $\mathbb{Q}$ üzerindeki bütün mutlak değerleri buldu [@ostrowski1916], Strassmann ise $p$-adik kuvvet serilerinin değerlerini inceledi [@strassmann1928].

Hasse, bir kuadratik formun $\mathbb{Q}$ üzerinde temsil ettiği sayıları $\mathbb{R}$ ve bütün $\mathbb{Q}_p$'ler üzerinde temsil ettikleriyle karşılaştırdı [@hasse1923]. Üç değişken için aritmetik zaten Legendre teoremindeydi. Selmer $ax^3 + by^3 + cz^3 = 0$ denklemlerini inceledi ve ilkenin orada geçersiz olduğunu buldu [@selmer1951].

$x^2 + 7 = 2^n$ üzerine teorem Ramanujan ve Nagell'in adlarını taşır. Nagell 1948'de Norveççe bir ispat yayımladı [@nagell1948] ve onu 1961'de İngilizce verdi [@nagell1961]. Bizim gibi $\mathbb{Q}(\sqrt{-7})$'de çalışır. Sonra $7$ modülünde bir denklik, $42$ modülünde üç üs sınıfı bırakır ve o, bunların her birini ele alır. İspatımızın ikinci yarısı bunun yerine Skolem'in yöntemini kullanır [@skolem1934a].

## Buradan nereye

T5, $\mathbb{Q}_p$'nin genişlemelerini inceler ve Hasse-Minkowski teoremini bütün boyutlarda ispatlar. T6, bir sayı cisminin bütün tamlamalarını birlikte kullanır. Selmer'in denklemi T4 Eliptik Eğriler'e, birkaç yerde yaklaştırma ise T8'e aittir.

Mathlib'de [@mathlib2026] $\mathbb{Z}_p$ halkası `PadicInt`, cisim ise `Padic`'tir. Ostrowski teoremi `Rat.AbsoluteValue.equiv_real_or_padic`'tir. @thm:padl-hensel, aynı varsayımla, `hensels_lemma`'dır. Sayı cisimleri için çarpım formülü `NumberField.prod_abs_eq_one`'dır. Bir sayı cisminin bütün yerlerinin listesi Mathlib'e Aralık 2026'da, bizim kaynak gösterdiğimiz sürümden sonra girdi. Orada Strassmann teoreminin ya da $x^2 + 7 = 2^n$ üzerine teoremin bir ispatını bulamadık.

## Başka kitaplar

[@gouvea1997] birçok problemi olan, yavaş ilerleyen bir ilk derstir. [@koblitz1984], $\mathbb{Q}_p$ üzerinde analize ve zeta fonksiyonlarına kadar gider. [@serre1973] Hasse-Minkowski teoremini birkaç sayfada ispatlar. [@neukirch1999, Bölüm II] mutlak değerleri ve sayı cisimlerinin tamlamalarını genel olarak ele alır.
