---
title: "Tümevarımsal yapılar hesabı"
source: content/F7-type-theory/09-inductive-constructions/index.md
source_hash: "3219258e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 7, yapılar hesabıyla bitti ve Bölüm 8, Lean'e tümevarımsal tipleri her seferinde tek bir bildirimle ekledi. Bu bölüm ikisini tek bir kurallar sisteminde birleştirir. Bu sistem, Coq ve Lean çekirdeklerinin denetlediği teoridir. @fig:cic-opening her kuralı, ilk geçtiği bölümle birlikte gösteriyor.

::: figure fig:cic-opening {fig=f7-cic-opening width=1.0}
Tümevarımsal yapılar hesabının kuralları. Değişkenler, λ ve uygulama kuralları Bölüm 2'deki basit tipli hesaptan, Π kuralı ve çevrim kuralı Bölüm 7'den gelir. Düzeyleriyle birlikte sıralar F4'ten, tümevarımsal tiplerin ve özyineleyicilerinin kuralları Bölüm 8'den gelir. Sabitler ve δ-adımları bu bölümde yenidir.
:::

Bu bölüm kuralları verir, çekirdeğin bir bildirim üzerinde denetlediği koşulları listeler, özyineleyicileri Coq'un korumalı sabit noktalarıyla karşılaştırır ve metateoriyi ifade eder. Go paketi `examples/F7/cic`, terimleri denetleyen ve her yargıyı ve çevrimin her adımını yazdıran küçük bir çekirdektir. Lean 4.36.0 da aynı örnekleri denetler. Son kısım, kuralların Lean'de neyi açık bıraktığını gösterir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- hesabın tipleme kurallarını sıraları, sabitleri ve çevrim kuralıyla birlikte ifade etmek;
- bir tümevarımsal bildirim üzerindeki koşulları denetlemek ve karşılıklı ya da iç içe bir tipi sade bir tipe indirgemek;
- bir özyineleyiciyi korumalı bir sabit noktayla karşılaştırmak;
- özne indirgemesini, konfluentliği, normalleşmeyi ve karar verilebilirliği ifade etmek ve her birinin neye ihtiyaç duyduğunu söylemek;
- bir çekirdeğin β, δ, ι ve η boyunca izini takip etmek;
- Lean'de tanımsal eşitliğin nerede geçişken olmaktan çıktığını söylemek.

## Ön koşullar

Bölüm 7'den saf tip sistemlerini (@def:dept-pts), çevrimi (@def:dept-conversion) ve yapılar hesabını ve normalleşmesini (@thm:dept-coc-sn) bilmeniz gerekir. Bölüm 8'den tümevarımsal bildirimleri (@def:indt-declaration), kesin pozitifliği (@def:indt-positive), özyineleyicileri ve ι-kurallarını (@def:indt-recursor) ve özyinelemeli tanımların derlenmesini (@prop:indt-compile) bilmeniz gerekir. F4'ten Lean'in evrenlerini (@sec:typ-universes) bilmeniz gerekir.
