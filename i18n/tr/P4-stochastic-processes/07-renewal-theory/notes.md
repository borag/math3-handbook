---
title: "Notlar"
source: content/P4-stochastic-processes/07-renewal-theory/notes.md
source_hash: "28876ab0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

William Feller 1949'da tekrarlayan olayları inceledi. Bunlar, bir zincirin bir duruma ziyaretleri gibi, bağımsız ve aynı dağılımlı, tam sayı değerli boşlukları olan olaylardır [@feller1949]. David Blackwell 1948'de, aritmetik olmayan dağılımlar için bir penceredeki yenilemeler hakkındaki teoremi ispatladı [@blackwell1948]. Walter Smith'in 1958 tarihli derlemesi, teorinin on yıl sonra ne kadar ilerlediğini gösterir [@smith1958].

Kuyruklar teorisi onun yanında büyüdü. David Kendall 1951'de bir kuyruğa ayrılışlarda baktı; böylece Markov özelliği olmayan bir süreç bir Markov zinciri verdi [@kendall1951]. 1953 tarihli makalesi yöntemi çok sunuculu kuyruklara uygular [@kendall1953] ve F. G. Foster'ın böyle zincirler hakkındaki makalesi aynı yıldandır [@foster1953]. John Little 1961'de $L = \lambda W$'yi ispatladı [@little1961]. Felix Pollaczek ve Aleksandr Khinchine, ortalama uzunluğun formülüne adlarını verdi.

## Buradan nereye

Sürekli zamanlı zincirler bölümü, yaşın önemli olmadığı üstel boşlukları kullanır. Genel durum uzayları bu kitapta daha sonra gelir. Oradaki bir zincir bir noktaya hiç dönmeyebilir, dolayısıyla döngülere kesmek yeni bir fikre ihtiyaç duyar ve merkezî limit teoremi daha geniş bir biçimde geri gelir. Kuyruk ağları kitabı Little yasasından ve Kısım 7.7'nin kuyruğundan başlar.

## Başka kitaplar

William Feller'in kitabının ikinci cildi (1971), birçok örnekle, yenileme teorisini uzun uzun ele alır [@feller1971]. Rick Durrett (2019) yenileme teoremini, anahtar teoremle birlikte, bir bağlaşımla ispatlar [@durrett2019]. Sean Meyn ve Richard Tweedie (2009), genel durum uzayları üzerindeki zincirler için merkezî limit teoremini ele alır [@meyn2009].

## Lean

Mathlib'de güçlü yasa `ProbabilityTheory.strong_law_ae_real` adıyla vardır ve @exr:renw-lean-slln alıştırması yenileme zamanlarını elde etmek için onu kullanır. Mathlib'de bir yenileme fonksiyonu, Blackwell teoremi ya da kendini yenileyen süreç bilmiyoruz [@mathlib2026].
