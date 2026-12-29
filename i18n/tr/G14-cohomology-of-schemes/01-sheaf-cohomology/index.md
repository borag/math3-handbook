---
title: "Demetlerin türetilmiş funktör kohomolojisi"
source: content/G14-cohomology-of-schemes/01-sheaf-cohomology/index.md
source_hash: "57f78c90"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir $k$ cismi üzerindeki projektif doğruda iki nokta alın ve her birinde $k$'den bir değer seçin. Bütün doğru üzerinde bu iki değeri alan bir fonksiyon var mıdır? Bütün doğru üzerindeki fonksiyonlar yalnızca sabitlerdir. Demek ki cevap yalnızca iki değer eşit olduğunda evettir. Değer ikilileri $k^2$ düzlemini oluşturur ve fonksiyonlar yalnızca bu düzlemin köşegenine ulaşır (@fig:shfc-missing). Bir boyut eksiktir.

::: figure fig:shfc-missing {fig=g14-shfc-missing width=0.95}
Solda: $0$ ve $\infty$ noktalarıyla projektif doğru ve her noktada bir değer. Sağda: bütün $(a, b)$ değer ikililerinin düzlemi. Bütün doğru üzerindeki fonksiyonlar $a = b$ olan ikilileri verir. $(1, 0)$ gibi köşegen üzerinde olmayan bir ikili hiçbir fonksiyondan gelmez.
:::

Hiçbir noktanın yakınında bir sorun yoktur: her değer ikilisi, küçük açık kümeler üzerindeki fonksiyonlardan gelir. Engel, küçük açık kümelerden bütün uzaya geçiştedir. Demet kohomolojisi bu engeli ölçen araçtır. Eksik boyutu bir $H^1$ grubuna yerleştirir ve bu grup yalnızca iki noktada sıfır olan fonksiyonların demetine bağlıdır.

A10, her uzay üzerindeki her değişmeli grup demeti için $H^i(X, \mathcal{F})$ gruplarını kurdu. Bu bölüm onları şemalar için hazırlar. Modül demetleri için nasıl işlerler? Bir tam diziden ne kadarını hesaplayabilirsiniz? Gruplar hangi derecelerde sıfırdan farklı olabilir? Peki, $H^1$'in bir elemanı neye benzer?

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- kesitler hakkındaki bir soruya ait tam diziyi yazmak ve soruyu karara bağlayan grubun adını söylemek;
- bir halkalı uzay üzerindeki modül demetleri için injektif çözülümleri, gevşek çözülümleri ve Godement çözülümlerini kullanmak;
- filtrasyonu olan bir demeti katmanlarına, nilpotent fonksiyonları olan bir şemayı ise indirgenmiş kısmına indirgemek;
- bir Noether uzayı üzerinde kohomolojiyi bir filtreli kolimitin içinden geçirmek;
- boyutu $n$ olan bir Noether uzayının $n$'den büyük derecelerde kohomolojisi olmadığını ispatlamak;
- $H^1$'deki bir sınıfı bir torsor, bir genişleme ya da bir doğru demeti olarak okumak;
- bir kaynağın ve bir hedefin kohomolojilerini yüksek direkt görüntülerle karşılaştırmak.

## Ön koşullar

A10'dan türetilmiş funktörlere, demetlerin kohomolojisine ve Mayer-Vietoris dizilerine (Bölüm 4) ve injektif çözülümlere (Bölüm 3) ihtiyacınız vardır. Komplekslerin filtreli kolimitlerine (@prop:lexh-filtered), Ext funktörlerine (Bölüm 5) ve alt köşesiyle birlikte Leray spektral dizisine (@thm:grss-leray, @prop:grss-edges) de ihtiyacınız vardır. F6'dan demetlere, saplara ve direkt görüntülere (Bölüm 12) ihtiyacınız vardır.

G13'ten modül demetlerine (@def:qcoh-module, @prop:qcoh-abelian), kuazi koherent demetlere (@thm:qcoh-affine), kapalı alt şemalara ve ideallerine (@thm:qcoh-closed), projektif uzay üzerindeki $\mathcal{O}(d)$ demetlerine (@thm:qcoh-sections) ve Picard grubuna (@def:lbd-picard, @prop:lbd-transition) ihtiyacınız vardır. A7'den indirgenemez uzaylara, Noether uzaylarına ve bunların boyutuna (Bölüm 1) ihtiyacınız vardır. Bir örnek, pürüzsüz bir kübik eğrinin tek bir basit kutbu olan ve başka kutbu olmayan bir fonksiyonunun bulunmadığını kullanır (@cor:cdiv-one-pole). Alıştırmalar projektif modülleri, injektif modülleri ve idempotentlerin kaldırılmasını (A6, Bölüm 3, 7 ve 12) ve sonlu sunumlu düz modüllerin projektif olduğunu (@prop:flt-projective) kullanır.
