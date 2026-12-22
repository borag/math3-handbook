---
title: "Notlar"
source: content/D4-probabilistic-method/01-first-moment/notes.md
source_hash: "293fe98e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

T. Szele 1943'te, en az $n!/2^{n-1}$ Hamilton yolu olan bir turnuvanın bulunduğunu göstermek için rastgele bir turnuva kullandı [@szele1943]. Szele bunu bir sayım olarak ifade etmiş olsa da bu, çoğu zaman olasılıksal yöntemin ilk ispatı olarak anılır. P. Erdős yöntemi 1947'de Ramsey sayıları için verdiği alt sınırla ünlü yaptı [@erdos1947]. O makale boyamaları sayar ve hiçbir yerde “olasılık” demez; Erdős olasılıksal biçimi daha sonra verdi.

Turnuvalar üzerine problem K. Schütte'den geldi; Schütte Erdős'e, her $k$ için $S_k$ özelliğine sahip bir turnuvanın var olup olmadığını sordu. Erdős 1963'te @thm:fmm-erdos-tournament ile yanıt verdi [@erdos1963]. R. L. Graham ve J. H. Spencer 1971'de karesel kalan turnuvalarının açık örnekler olduğunu gösterdi [@grahamspencer1971]. E. Szekeres ve G. Szekeres, $S_k$'nin en az $c k 2^k$ oyuncu gerektirdiğini ispatladı; demek ki $2^k$ üstel çarpanı doğrudur.

B özelliğine adını 1937'de, F. Bernstein'ın onuruna, E. W. Miller verdi. Erdős 1963'te $m(k) \ge 2^{k-1}$ [@erdos1963b], 1964'te de $m(k) = O(k^2 2^k)$ olduğunu ispatladı [@erdos1964]. Erdős ve L. Lovász 1975'te 3-kromatik hiperçizgeleri inceledi [@erdoslovasz1975]. Aynı makale, Bölüm 5'in yerel lemmasını ortaya koydu. B. Bollobás, küme ikilileri üzerine teoremini 1965'te ispatladı [@bollobas1965]. Erdős, A. L. Rubin ve H. Taylor, @thm:fmm-list-knn teoremini seçilebilirlik üzerine makalelerinde ispatladı [@erdos1979]. Erdős @thm:fmm-sum-free teoremini 1965'te ispatladı [@erdos1965]; $1/3$'ün yükseltilip yükseltilemeyeceği sorusu S. Eberhard, B. Green ve F. Manners'ın çalışmasına kadar açık kaldı [@eberhard2014].

## Buradan nereye

Bölüm 2 kusurları siler ve @prop:fmm-ramsey-sharper önermesini bir $\sqrt 2$ çarpanıyla iyileştirir. Bölüm 3 varyansı ekler. Bölüm 5, ayrıtları az sayıda başka ayrıtla kesişen hiperçizgelerin B özelliği olduğunu gösterir. Bölüm 11 rastgeleliği koşullu beklenen değerlerle kaldırır.

## Başka kitaplar

[@alon2016, Bölüm 1] bu bölümün standart kaynağıdır; turnuvaları, B özelliğini, toplamsız kümeleri ve Bollobás teoremini içerir. [@aigner2018] içinde saymada olasılık üzerine, Ramsey sayıları için alt sınırı ve B özelliğini içeren bir bölüm vardır. Mathlib'de birleşim sınırı ve Markov eşitsizliği vardır, ama turnuvalar yoktur [@mathlib2026].
