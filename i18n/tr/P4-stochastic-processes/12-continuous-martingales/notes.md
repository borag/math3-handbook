---
title: "Notlar"
source: content/P4-stochastic-processes/12-continuous-martingales/notes.md
source_hash: "4478f55a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Joseph Doob'un kitabı (1953) ayrık ve sürekli zamanda martingalleri, yollarıyla ve isteğe bağlı durdurmayla birlikte ele alır [@doob1953]. Paul Lévy, Brown hareketinin maksimumunu, geçiş zamanlarını ve sıfırlarını, hareketin yolları üzerinden inceledi. 1948 tarihli kitabı arksinüs yasalarını içerir [@levy1948].

Özel rastgele zamanlarda Markov özelliği 1930'lardan beri kullanılıyordu. Gilbert Hunt (1956) ve ondan bağımsız olarak Eugene Dynkin kesin ispatlar verdi [@hunt1956; @morters2010]. Robert Blumenthal (1957) bu konuda bir makale yayımladı [@blumenthal1957]. Shizuo Kakutani (1944) düzlemsel Brown hareketini harmonik fonksiyonlara bağladı [@kakutani1944]. @thm:ctm-dynkin teoreminin formülü, Markov süreçleri üzerine 1959 tarihli kitabı 1961'de İngilizce yayımlanan Eugene Dynkin'in adını taşır [@dynkin1961].

## Buradan nereye

Bölüm 13, yürüyüşlerin, yolun bütünüyle, Brown hareketine yakınsadığını gösterir. O zaman maksimumun ve son sıfırın dağılımları genel adımlı yürüyüşlere geçer. P6, $\frac12 \Delta$'nın yerine başka operatörler, Dynkin formülündeki integralin yerine bir stokastik integral koyar. Bu bölümün càdlàg yollu martingalleri orada integratörlerdir.

## Başka kitaplar

Peter Mörters ve Yuval Peres'in kitabı güçlü Markov özelliğini, sıfırları ve çok boyutlu Dirichlet problemini ele alır [@morters2010]. Rick Durrett'in kitabında aynı sonuçlar birçok alıştırmayla birlikte vardır [@durrett2019].

## Lean

Mathlib'de genel indis kümeleri için filtrasyonlar ve durma zamanları (`MeasureTheory.Filtration`, `MeasureTheory.IsStoppingTime`), sağdan sürekli filtrasyonlar (`MeasureTheory.Filtration.IsRightContinuous`) ve càdlàg fonksiyonlar (`IsCadlag`) vardır. İsteğe bağlı durdurma sayılabilir indis kümeleri için (`MeasureTheory.Martingale.stoppedValue_ae_eq_condExp_of_le`), Doob maksimal eşitsizliği ise ayrık zaman için (`MeasureTheory.maximal_ineq`) vardır. Brown hareketi, değişmezlik kurallarıyla birlikte, `ProbabilityTheory.IsBrownianReal` yüklemidir. Càdlàg modifikasyonun, güçlü Markov özelliğinin, yansıma ilkesinin ya da Dynkin formülünün Mathlib'de bir sürümünü bilmiyoruz [@mathlib2026].
