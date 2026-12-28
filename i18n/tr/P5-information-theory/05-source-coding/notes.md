---
title: Notlar
source: content/P5-information-theory/05-source-coding/notes.md
source_hash: "cae6a4ef"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Claude Shannon 1948'de, kodlanmış bir blokta harf başına bit sayısının entropiye yaklaşabildiğini ve hiçbir kodlamanın limitte daha iyi olmadığını ispatladı [@shannon1948]. Önek kodları için eşitsizlik, Leon Kraft'ın 1949 tarihli yüksek lisans tezindedir [@kraft1949]. Brockway McMillan onu 1956'da tek türlü çözülebilen bütün kodlar için ispatladı [@mcmillan1956]. August Sardinas ve George Patterson, kalanlarla yapılan testi 1953'te verdi [@sardinaspatterson1953]. David Huffman algoritmasını 1952'de yayımladı [@huffman1952]. Robert Gallager @eq:srcd-gallager sınırını 1978'de buldu [@gallager1978].

@sec:srcd-elias kısmındaki kod adını Shannon, Robert Fano ve Peter Elias'tan alır, oysa kodu Elias icat etmedi [@verdu1998]. Jorma Rissanen 1976'da rasyonel sayılarla çalışan bir kodu betimledi [@rissanen1976]. Glen Langdon ile birlikte 1979'da genel bir biçim verdi [@rissanenlangdon1979]. Ian Witten, Radford Neal ve John Cleary 1987'de birçok programın kullandığı bir kodlayıcı yayımladı [@wittenneal1987]. Alistair Moffat, Radford Neal ve Ian Witten onu 1998'de geliştirdi [@moffat1998].

## Buradan nereye

Bölüm 6 aritmetik kodları, metinden öğrenen modellerle kullanır ve hiçbir model gerektirmeyen kodları ele alır. Bölüm 11, geri gelen metinde hatalara izin verir ve en az bit sayısını sorar. D12, Huffman algoritmasını bir açgözlü algoritma olarak ele alır ve çalışma süresini verir.

## Başka kitaplar

Thomas Cover ve Joy Thomas, bir harf için kodları ve Huffman kodunu Bölüm 5'te, aritmetik kodları Bölüm 13'te ele alır [@coverthomas2006]. Yury Polyanskiy ve Yihong Wu, değişken uzunluklu kodları kendi Bölüm 10'larında, evrensel kodları Bölüm 13'te inceler [@polyanskiywu2025].

## Lean

Mathlib, `InformationTheory.IsPrefixFree` ve `InformationTheory.IsUniquelyDecodable` özelliklerini kelime kümeleri için tanımlar. Boş kelimeyi içermeyen bir önek kodunun tek türlü çözülebildiğini ispatlar (`InformationTheory.IsPrefixFree.isUniquelyDecodable`). Kraft ve McMillan eşitsizlikleri de `InformationTheory.IsPrefixFree.finsetSum_one_div_card_pow_length_le_one` ve `InformationTheory.IsUniquelyDecodable.finsetSum_one_div_card_pow_length_le_one` adlarıyla vardır [@mathlib2026]. Kraft eşitsizliğinin karşıtı, Huffman teoremi ve aritmetik kodlar orada bulunamadı.
