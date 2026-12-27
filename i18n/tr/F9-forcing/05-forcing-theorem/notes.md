---
title: Notlar
source: content/F9-forcing/05-forcing-theorem/notes.md
source_hash: "94fd540a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Cohen'in zorlamaya verdiği ilk biçimde yeni kümeler, Gödel'in inşa edilebilir kümelerininki gibi bir hiyerarşinin her aşaması için niceleyiciler içeren özel bir dilin terimleriyle veriliyordu [@cohen1963; @cohen1966]. Zorlama bağıntısı bu dil için $M$ içinde tanımlanıyordu. Dana Scott 1963'te $\Vdash$ işaretini ve ayrıca değilleme için ayrı maddeyi önerdi: daha güçlü hiçbir koşul $\varphi$'yi zorlamıyorsa $p$, $\neg \varphi$'yi zorlar. Solomon Feferman, bir koşulun, çift değilleme farkıyla, bütün jenerik genişlemelerinde doğru olanı zorladığı biçimi ortaya koydu [@kanamori2008]. Bu, @def:fnam-forces ile verilen bağıntıdır.

Eylül 1965'te Robert Solovay, her formüle bir tam Boole cebirinde bir değer verme fikrini Scott'a anlattı. Ardından ikisi, her biri kendi başına, Boole değerli modelleri geliştirdi [@kanamori2008; @scott1967]. Burada özel dile gerek yoktu ve özyineleme adların rankı boyunca ilerliyordu. Petr Vopěnka'nın Prag'da benzer bir yaklaşımı vardı [@kanamori2008]. Joseph Shoenfield, 1967'de Los Angeles'taki derslerinde jenerik filtreli kısmi sıralamalar için basit adlar verdi [@shoenfield1971]. Bu bölümdeki ispatlar bu türdendir.

## Buradan nereye

Bölüm 6, $\operatorname{Fn}(\omega_2^M \times \omega, 2)$ ile birçok gerçek sayı ekler. Kontinuumu bulmak için güzel adları sayar ve kardinallerin kardinal kaldığını göstermek için bir adın olası değerlerini (@lem:fnam-decide) kullanır. Ayrıca kısmi sıralı kümenin otomorfizmalarını adlar üzerinde etki ettirir ve seçimin geçerli olmadığı bir model elde eder. Bölüm 9'da kısmi sıralı kümenin kendisinin bir adı vardır ve zorlama yinelenir. Kısım 12.4, Kısım 5.8'deki Boole değerlerini, elemanları bütün adlar olan bir modele dönüştürür.

$M$, sayılabilir bir $\alpha$ için $L_\alpha$ ise ve $c \notin M$ ise, $M[c]$ içinde inşa edilebilir olmayan bir küme $M[c]$'de vardır, çünkü $M[c]$'nin ordinalleri $M$'ninkilerle aynıdır. Dolayısıyla inşa edilebilirlik aksiyomu orada geçerli değildir.

## Başka kitaplar

Bu bölüme en yakın olanı [@kunen2011, Kısım IV.2 ve IV.5] kaynağıdır. Oradaki $\Vdash^*$ bağıntısının eşitlik ve elemanlık için maddeleri aynıdır. [@jech2003, Bölüm 14], zorlama teoremini Boole değerli modellerle ispatlar. Timothy Chow, fikirleri kümeler teorisi bilmeyen okurlar için açıklar [@chow2009]. Justin Moore, ZFC'nin teoremlerini ispatlamak için zorlamanın nasıl kullanılacağını gösterir [@moore2026].

Mathlib, zorlamayı ya da kümeler teorisi modellerinin jenerik genişlemelerini içermez. Kümeler için `PSet` ve `ZFSet` tiplerini içerir ve @exr:fnam-lean alıştırmasının çözümü ikincisini kullanır [@mathlib2026]. Jesse Han ve Floris van Doorn, süreklilik hipotezinin ZFC'den bağımsız olduğunu Lean 3'te Boole değerli modellerle ispatladı [@han2020].
