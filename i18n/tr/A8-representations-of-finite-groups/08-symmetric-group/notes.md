---
title: "Notlar"
source: content/A8-representations-of-finite-groups/08-symmetric-group/notes.md
source_hash: "458b74cf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Frobenius simetrik grupların karakterlerini 1900'de, her bölüntü için bir karakter olmak üzere, hesapladı [@frobenius1900]. Değerlerini, kuvvet toplamlarının çarpımının değişkenlerin farklar çarpımıyla çarpımındaki katsayılar olarak verdi. @exr:symr-frobenius-formula bunu $\xi^\alpha$ karakterlerinin işaretli bir toplamı olarak yazar. Young, yerine koymaların analizi üzerine makaleler dizisine 1900'de başladı [@young1901]. Orada $1, \dots, n$ sayılarını bir bölüntünün diyagramına koydu, satırların permütasyonları üzerinden toplamlar ve sütunların permütasyonları üzerinden işaretli toplamlar oluşturdu. @exr:symr-column-sums alıştırmasının fikri budur. James, 1978 tarihli ders notlarında, $S_n$'nin temsillerini herhangi bir cisim üzerinde tabloitlerden ve $M^\lambda$ permütasyon modüllerinden geliştirdi [@james1978]. Bu bölüm aynı nesneleri $\mathbb{C}$ üzerinde, onun alt modül teoreminin yerine Mackey formülünü koyarak izler.

## Buradan nereye

Bölüm 9, $M^\lambda$'nın içinde karakteri $\chi^\lambda$ olan bir modül kurar, Young kafesinde $\lambda$'ya giden yollarla indislenen bir taban bulur ve $\chi^\lambda(1) = f^\lambda$ olduğunu ispatlar. Ayrıca @prop:symr-triangular önermesinin $m_{\lambda\mu}$ katlılıklarını sayar, $f^\lambda$ için bir formül ve $\chi^\lambda$'nın değerleri için bir kural verir. Bölüm 10, karesi $1$ olan permütasyonları $\chi^\lambda$ karakterleriyle sayar.

Mathlib'de [@mathlib2026] bir permütasyonun devir tipi `Equiv.Perm.cycleType`'tır ve `Equiv.Perm.partition` onu bir `Nat.Partition` yapar. `Equiv.Perm.isConj_iff_cycleType_eq` teoremi, @exr:symr-lean-inverse alıştırmasının kullandığı A3, @thm:alt-conjugacy teoremidir. Young diyagramları `YoungDiagram`, eşlenik ise `YoungDiagram.transpose`'dur. $M^\lambda$ modülleri, bölüntüler üzerindeki baskınlık sıralaması ve $\chi^\lambda$ karakterleri henüz Mathlib'de yoktur.

## Başka kitaplar

[@sagan2001, Bölüm 2] Young alt gruplarını, tabloitleri ve $M^\lambda$ modüllerini kurar, baskınlık sıralaması için satırlar ve sütunlar hakkındaki lemmayı ispatlar. Sonra Specht modülleriyle, Young'ın doğal temsiliyle, dallanma kuralıyla ve Young kuralıyla sürer. [@james1978] herhangi bir cisim üzerinde çalışır ve modüler durumu inceler. [@fultonharris1991, Ders 4] $S_n$'nin temsillerini Young simetrikleştiricilerinden kurar ve Frobenius formülünü ispatlar.
