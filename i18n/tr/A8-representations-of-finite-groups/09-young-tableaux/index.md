---
title: "Young tabloları ve Specht modülleri"
source: content/A8-representations-of-finite-groups/09-young-tableaux/index.md
source_hash: "0fa73a59"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 8, $n$'nin her $\lambda$ bölüntüsü için $S_n$'nin bir indirgenemez $\chi^\lambda$ karakterini, $\xi^\lambda$ ile $\varepsilon\xi^{\lambda'}$'nün ortak indirgenemez bileşeni olarak buldu. Ama karakteri bu olan bir temsil vermedi. $\chi^\lambda$ için, tabanı ve açık matrisleriyle birlikte, bir modül yazabilir miyiz? Bölüm 8'de ayrıca $\chi^\lambda(1)$ derecesinin, $\lambda$'nın diyagramını $1, \dots, n$ sayılarıyla satırlar ve sütunlar artacak biçimde doldurma yollarının $f^\lambda$ sayısına eşit göründüğünü gördük. @fig:ytab-opening, $(3, 2)$'nin bu türden beş doldurmasını gösterir; $\chi^{(3, 2)}(1) = 5$'tir.

::: figure fig:ytab-opening {fig=a8-ytab-opening width=0.95}
Şekli $(3, 2)$ olan beş standart Young tablosu. Her birinde sayılar satırlar boyunca ve sütunlarda aşağıya doğru artar. Bölüm, $\chi^{(3, 2)}$ için, bu beş tablonun her birine bir taban vektörü karşılık gelen bir modül kurar.
:::

Yanıt, $S^\lambda$ Specht modülüdür. Bu modül, Bölüm 8'in $M^\lambda$ permütasyon modülünün içindedir ve diyagramın her doldurması için bir tane olmak üzere, tabloitlerin işaretli toplamları tarafından gerilir. James'in bir alt modül teoremi, $S^\lambda$'nın indirgenemez ve karakterinin $\chi^\lambda$ olduğunu gösterir. Satırları ve sütunları artan doldurmalar $S^\lambda$'nın bir tabanını verir, dolayısıyla $\chi^\lambda(1) = f^\lambda$ olur. Bundan üç kural çıkar: $S_{n-1}$'e kısıtlama için dallanma kuralı, $\xi^\mu$'nün indirgenemez bileşenleri için Young kuralı ve $\chi^\lambda$'nın değerleri için Murnaghan-Nakayama kuralı. Kanca uzunluğu formülü, $f^\lambda$'yı çarpımların bir oranı olarak hesaplar. Bir Go paketi tabloları listeler, karakterleri hesaplar ve $S^\lambda$'nın matrislerini yazar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- Young tablolarıyla, standart tablolarla ve bunların satır ve sütun gruplarıyla çalışmak;
- $S^\lambda$ Specht modülünü politabloitlerden kurmak ve onun indirgenemez, karakterinin de $\chi^\lambda$ olduğunu ispatlamak;
- bir politabloidi Garnir bağıntılarıyla düzleştirmek ve onu standart politabloitlerin tabanında yazmak;
- $\chi^\lambda$'yı dallanma kuralıyla $S_{n-1}$'e kısıtlamak ve $\xi^\mu$'yü Kostka sayılarıyla Young kuralını kullanarak ayrıştırmak;
- $f^\lambda$'yı kanca uzunluğu formülüyle, karakter değerlerini Murnaghan-Nakayama kuralıyla hesaplamak.

## Ön koşullar

Bölüm 8'den tabloitler ve $M^\lambda$ modülleri (@def:symr-tabloid, @def:symr-permutation-module) ile baskınlık sıralaması (@def:symr-dominance) gerekir. Satırlar ve sütunlar hakkındaki lemma (@lem:symr-row-column), $\chi^\lambda$ karakterleri (@thm:symr-irreducibles), $\xi^\lambda$'nın üçgensel biçimi (@prop:symr-triangular) ve Young kafesi (@sec:symr-lattice) de gerekir. Bölüm 2'den Maschke teoremi (@thm:msk-maschke) ve ortogonal tümleyenler (@cor:msk-unitary-complement), Bölüm 5'ten de Frobenius karşılıklılığı (@thm:indr-frobenius-reciprocity) gerekir.
