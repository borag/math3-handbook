---
title: Niceleyiciler
source: content/F1-proofs/02-quantifiers/index.md
source_hash: "22ab0881"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir otelin yüz odası var ve her kapı bir kartla açılıyor. Yönetici şunu söylüyor: her kapı için onu açan bir kart vardır. Temizlikçi şunu söylüyor: her kapıyı açan bir kart vardır. İki cümle aynı sözcükleri farklı bir sırayla kullanıyor ama aynı şeyi söylemiyor. Yönetici, her kapıya bir tane olmak üzere yüz karttan söz ediyor ve bu kartların hepsi birbirinden farklı olabilir. Temizlikçi ise bütün kapıları açan tek bir karttan, yani ana karttan söz ediyor. @fig:quant-opening iki oteli çiziyor. Temizlikçi haklıysa yönetici de haklıdır. Karşıtı doğru değildir: bir otelde her kapı için bir kart olabilir ama ana kart olmayabilir.

::: figure fig:quant-opening {fig=f1-quantifiers-opening width=0.9}
Kartlar ve kapılar. Bir karttan bir kapıya giden ok, kartın o kapıyı açtığı anlamına gelir. (a) Her kapının kendi kartı vardır: her kapı için bir kart vardır. (b) Tek bir ana kart her kapıyı açar: bütün kapılar için bir kart vardır.
:::

“Her” ve “vardır” sözcükleri niceleyicilerdir. Bir cümlenin kaç nesne için geçerli olduğunu söylerler: hepsi için mi, yoksa en az biri için mi. Bölüm 1, “yağmur yağıyor” gibi bütün önermelerle çalıştı. “$x > 3$” gibi harf içeren cümleleri dışarıda bıraktı. Bu bölüm harfleri işin içine getiriyor. Harf içeren bir cümle, harfin yerine bir değer koyduğunuzda ya da önüne bir niceleyici koyduğunuzda önerme olur.

Matematikteki hemen her tanımda niceleyiciler vardır ve çoğu zaman art arda iki ya da üç tane bulunur. “$n$ sayısı çifttir”, “$n = 2k$ olacak biçimde bir $k$ tam sayısı vardır” demektir. “$a_n$ dizisi 0'a yakınsar” cümlesinde art arda üç niceleyici vardır ve N1, bütün analizi bu türden cümlelerin üzerine kurar. Böyle bir tanımı okumak, değillemek ve ispatlamak için niceleyicileri Bölüm 1'deki bağlaçlar kadar dikkatle ele almalısınız. Bu bölüm size bunu gösteriyor. Sonunda niceleyicileri Lean'de yazacaksınız. Orada “her” önermesinin ispatı bir fonksiyon, “vardır” önermesinin ispatı ise bir ikilidir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- verilen bir tanım kümesinde bir yüklemin doğruluk kümesini bulmak;
- “her” ve “vardır” içeren önermeleri sözcüklerle ve simgelerle okumak ve yazmak;
- niceleyicili bir önermeyi yer değiştirme kuralıyla değillemek ve değillemeyi sade sözcüklerle söylemek;
- iki ya da üç iç içe niceleyicili bir önermenin doğruluğuna karar vermek ve sıralarının neden önemli olduğunu görmek;
- limit tanımını iki oyuncu arasında bir oyun olarak okumak;
- bir özelliğe tek bir nesnenin sahip olduğunu iki adımda ispatlamak: varlık ve teklik;
- $\forall$ ve $\exists$ içeren önermelerin kısa Lean ispatlarını okumak ve yazmak.

## Ön koşullar

Bölüm 1'i bilmeniz gerekir: önermeler, bağlaçlar, doğruluk tabloları, De Morgan yasaları ve karşıt ters. Okuldan doğal sayıları, tam sayıları, kesirleri ve sayı doğrusunu bilmeniz gerekir. Bu kitapta $\mathbb{N}$, Lean'deki gibi 0 dahil olmak üzere $0, 1, 2, 3, \dots$ doğal sayılarının kümesidir. Tam sayılar $\mathbb{Z}$, rasyonel sayılar (kesirler) $\mathbb{Q}$, gerçek sayılar (sayı doğrusunun noktaları) $\mathbb{R}$ ile gösterilir.
