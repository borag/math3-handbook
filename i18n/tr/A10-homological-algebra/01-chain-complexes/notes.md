---
title: "Notlar"
source: content/A10-homological-algebra/01-chain-complexes/notes.md
source_hash: "607f1670"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

1920'lere kadar topologlar bir uzayı sayılarla betimledi: insidans matrislerinin rankları ve burulma katsayıları. 1925'te Emmy Noether bu sayıların bir grubu betimlediğine dikkat çekti [@noether1925]. Mayer 1929'da zincir komplekslerini, çevrimleri ve homoloji gruplarıyla birlikte, salt cebirsel nesneler olarak tanıttı [@mayer1929]. Kelley ve Pitcher 1947'de tam diziye adını verdi ve zincir komplekslerinin dizilerini inceledi [@kelley1947]. Eilenberg ve Steenrod derece olarak bütün tam sayılara izin verdi ve bir kozincir kompleksini @eq:chcx-index ile bir zincir kompleksi olarak okudu. Kitapları beş lemmasını da ifade eder [@eilenbergsteenrod1952]. Yılan lemması Cartan ile Eilenberg'in kitabında geçer [@cartaneilenberg1956].

Sonra Buchsbaum [@buchsbaum1955] ve Grothendieck [@grothendieck1957], bütün bunların geçerli olduğu kategoriler için aksiyomlar buldu. Çalışmaları, bir diyagram lemmasının elemansız nasıl ispatlanacağı sorusunu ortaya çıkardı. Gömme teoremi bir yanıttır, @sec:chcx-covers bir başkasıdır. Weibel'in makalesi [@weibel1999] tarihi ayrıntılı olarak anlatır ve burada onu izliyoruz.

## Buradan nereye

Bölüm 2, @thm:chcx-snake ile üç kompleksin kohomolojisini tek bir uzun tam dizide birleştirir. Bölüm 3 bir nesnenin yerine projektif ya da injektif nesnelerin bir kompleksini koyar, Bölüm 4 buna funktörler uygular. @cor:chcx-rows-qis, böyle iki kompleksi karşılaştıran araçtır ve Bölüm 5'te Tor'u ve Ext'i simetrik yapar. Bölüm 9, @thm:chcx-acyclic-rows teoremini spektral dizilere inceltir. Bölüm 11 ve 12, türetilmiş kategoriyi $\mathsf{K}(\mathcal{A})$'dan kurar.

Mathlib [@mathlib2026] `CochainComplex`, `Homotopy`, `HomotopyCategory` ve `QuasiIso` kavramlarını, uygun her kategorideki kompleksler için, buradaki gibi tanımlar. @prop:chcx-covers `CategoryTheory.epi_iff_surjective_up_to_refinements`, @prop:chcx-exact-covers ise `CategoryTheory.ShortComplex.exact_iff_exact_up_to_refinements`'tır. Dosya, yöntemi George Bergman'ın yayımlanmamış notlarına atfeder. `CochainComplex.HomComplex`'in diferansiyelinin işareti @eq:chcx-hom-complex içindekidir.

## Başka kitaplar

[@weibel1994] kitabında Bölüm 1, aynı konuları zincir kompleksleriyle kapsar. [@gelfandmanin2003, Bölüm III] komplekslerden doğrudan türetilmiş kategoriye gider. [@kashiwaraschapira2006, Bölüm 11] toplamsal kategorilerdeki kompleksleri, kaydırmalar ve çift komplekslerle birlikte ele alır. [@maclane1963, Bölüm XII] elemanların yerine alt nesneleri ve bölüm nesnelerini takip eder.
