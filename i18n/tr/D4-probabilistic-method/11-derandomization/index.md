---
title: "Koşullu beklenen değerlerle rastgelelikten arındırma"
source: content/D4-probabilistic-method/11-derandomization/index.md
source_hash: "dd3e6d8b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Petersen çizgesinin 15 ayrıtı vardır. Rastgele bir köşe kümesi her ayrıtı $1/2$ olasılıkla keser; bu yüzden D1, en az 8 ayrıtlı bir kesimin var olduğu sonucuna vardı (@prop:large-cut). İspat böyle bir kesimi göstermez. Rastgele bitler kullanmadan ve $2^{10}$ kümenin hepsine bakmadan böyle bir kesim bulabilir miyiz?

::: figure fig:drnd-opening {fig=d4-drnd-opening width=1}
Petersen çizgesi üzerinde koşullu beklenen değerler yöntemi. (a) Köşeler $0, 1, \dots, 9$ sırasıyla yerleştirilir; her köşe, yerleştirilmiş komşularının çoğunun bulunduğu tarafın karşı tarafına, eşitlik durumunda açık renkli tarafa gider. Kalın çizilmiş 12 ayrıt kesilir. (b) Her adımdan sonra kesim büyüklüğünün koşullu beklenen değeri: $7.5$'ten başlar, hiç azalmaz ve bulunan kesimin büyüklüğü olan 12'de biter. Petersen çizgesinin hiçbir kesiminin 12'den çok ayrıtı yoktur.
:::

Yanıt evettir ve araç, beklenen değerin kendisidir. Köşeleri birer birer yerleştirin. O ana kadar seçilen taraflar verildiğinde kesim büyüklüğünün beklenen değeri, bir sonraki adımdan sonraki iki beklenen değerin ortalamasıdır; dolayısıyla seçeneklerden biri onu düşürmez. Sonunda beklenen değer, kesimin büyüklüğüdür.

Bu bölüm, birinci moment yöntemiyle yapılan ispatları algoritmalara dönüştürür. Koşullu beklenen değerler yöntemi büyük kesimler, tümcelerin çoğunu sağlayan atamalar ve $K_n$'nin az sayıda tek renkli klik içeren boyamalarını bulur. Bir oyunda Bozan'a bir strateji verir. Koşullu beklenen değeri hesaplamak zor olduğunda, aynı ortalama alma özelliğine sahip bir üst sınır bu işi görür. Bir ispat yalnızca $k$'li bağımsızlık kullanıyorsa küçük bir örnek uzayda yapılan bir arama, rastgele seçimin yerini alır. Bölüm, böyle uzayların büyüklüğü için bir alt sınırla biter.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- koşullu beklenen değerler yöntemini kesimler, $k$-SAT formülleri ve $K_n$'nin boyamaları üzerinde çalıştırmak;
- Erdős ve Selfridge teoremini ispatlamak ve Ramsey oyununa uygulamak;
- bir kötümser kestirici kurmak ve bir küme sistemini deterministik bir algoritmayla, diskrepansı $\sqrt{2n \ln(2m)}$'den küçük olacak biçimde dengelemek;
- asal bir cisim üzerindeki polinomlardan $k$'li bağımsız değişkenler kurmak ve böyle bir uzayda arama yapmak;
- sabit olmayan $n$ değişkenin $k$'li bağımsız bir uzayının en az $\sum_{i \le k/2} \binom{n}{i}$ noktası olduğunu ispatlamak;
- bölümün algoritmalarını program olarak çalıştırmak.

## Ön koşullar

D1'den: [[graph-cut|kesimler]] (@def:dp-cut, @prop:large-cut), sonlu bir uzay üzerinde [[expectation-finite|beklenen değer]] (@def:expectation-finite, @thm:linearity-expectation-finite), [[indicator-variable|gösterge değişkenleri]] (@def:indicator-variable), [[ramsey-number|Ramsey sayıları]] (@def:ramsey-number) ve [[monochromatic|tek renkli]] klikler (@def:monochromatic). P1'den: [[conditional-probability|koşullu olasılık]] (@def:conditional-probability), bir değer verildiğinde [[conditional-expectation|koşullu beklenen değer]] (@def:conditional-expectation-value), [[independent-random-variables|bağımsız rastgele değişkenler]] (@def:independent-random-variables, @thm:expectation-product-independent), [[pairwise-independent|ikişerli bağımsızlık]] (@prop:pairwise-not-mutual), birleşim sınırı (@thm:union-bound) ve Markov eşitsizliği (@thm:markov-inequality). A1'den: cisimler (@def:field), doğrusal bağımsızlık (@thm:exchange) ve ortonormal listeler (@def:inner-product, @thm:orthogonal-independent). Bölüm 1'den: [[first-moment-method|birinci moment yöntemi]] (@rem:fmm-method) ve tek renkli kliklerin beklenen sayısı (@eq:fmm-ramsey-mean). Bölüm 2'den: silmeyle bağımsız kümeler (@thm:altr-independent). Bölüm 10'dan: [[discrepancy|diskrepans]] (@def:dsc-discrepancy) ve rastgele boyama (@thm:dsc-random).
