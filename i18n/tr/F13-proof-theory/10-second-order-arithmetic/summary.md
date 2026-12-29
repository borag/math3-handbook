---
title: Özet
source: content/F13-proof-theory/10-second-order-arithmetic/summary.md
source_hash: "5a845c91"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir program, limitini hiçbir programın hesaplamadığı, 1'in altında kalan artan bir kesir dizisi hesaplar (@prop:soar-specker).
- $\mathsf{RCA}_0$'da, küme parametreleriyle, $\Sigma^0_1$ formülleri için tümevarım ve $\Delta^0_1$ formülleri için kavrama vardır (@def:soar-rca). Onun ω-modelleri Turing idealleridir (@thm:soar-turing-ideals).
- $\mathsf{RCA}_0$ üzerinde şunlar denktir: $\mathsf{ACA}_0$, birebir fonksiyonların görüntü kümeleri, sınırlı ve artan dizilerin limitleri ve König lemması (@thm:soar-aca).
- Hesaplanabilir yolu olmayan, hesaplanabilir ve sonsuz bir 0-1 ağacı vardır (@thm:soar-kleene-tree). Zayıf König lemması Heine-Borel teoremine denktir (@thm:soar-heine-borel).
- $X$ düşükse, $X$'ten hesaplanabilir her sonsuz 0-1 ağacının, $X \oplus P$ düşük olacak biçimde bir $P$ yolu vardır (@thm:soar-low-basis). Demek ki $\mathsf{WKL}_0$, $\mathsf{ACA}_0$'ı ispatlamaz (@cor:soar-wkl-not-aca).
- Küme değişkeni içermeyen cümleler hakkında $\mathsf{RCA}_0$, $\mathsf{I}\Sigma_1$ ile, $\mathsf{ACA}_0$ da $\mathsf{PA}$ ile aynı şeyleri ispatlar (@thm:soar-rca-conservative, @thm:soar-aca-conservative). $\mathsf{ACA}_0$'ın ordinali $\varepsilon_0$'dır (@cor:soar-aca-ordinal).
- $\mathsf{WKL}_0$, aritmetiğin, $\mathsf{PRA}$'nın ispatlamadığı hiçbir $\Pi_2$ cümlesini ispatlamaz (@cor:soar-friedman). Bu, yalnızca ifade ettiğimiz Harrington teoremine dayanır.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathcal{L}_2$, $\mathsf{PA}_2$ | sayıların ve kümelerin dili ve teorisi | @sec:soar-language |
| $\mathsf{RCA}_0$ | temel teori | @sec:soar-language |
| $\Sigma^0_n$, $\Pi^0_n$ | küme parametreli, kümeler üzerinde niceleyicisi olmayan formül sınıfları | @sec:soar-language |
| $\mathrm{REC}$ | hesaplanabilir kümeler ailesi | @sec:soar-omega-models |
| $\mathsf{ACA}_0$ | aritmetiksel kavramayla birlikte $\mathsf{RCA}_0$ | @sec:soar-aca |
| $\mathsf{WKL}_0$ | zayıf König lemmasıyla birlikte $\mathsf{RCA}_0$ | @sec:soar-wkl |
| $I_\sigma$, $J_\sigma$ | $\sigma$'nın aralıkları, yarılarla ve üçte birlerle | @sec:soar-wkl |
| $X \oplus \sigma$ | $X$'i ve bir yolun ilk basamaklarını bilen bir kâhin | @sec:soar-low-basis |
| $\mathsf{ATR}_0$, $\Pi^1_1\text{-}\mathsf{CA}_0$ | beş sistemin en güçlü ikisi | @sec:soar-five |
