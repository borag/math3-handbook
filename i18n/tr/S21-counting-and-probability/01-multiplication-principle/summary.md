---
title: Özet
source: content/S21-counting-and-probability/01-multiplication-principle/summary.md
source_hash: "d8a66d1e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1. Bu bölümün başında, 2 giriş yemeği, 3 ana yemeği ve 2 tatlısı olan bir kafe $2 \cdot 3 \cdot 2 = 12$ yemek sunuyordu. Her yemek bir ağaçta bir yoldur.
2. Sözlük sırasıyla bir liste yapın. O zaman hiçbir nesne eksik kalmaz, hiçbir nesne tekrarlanmaz ve liste grupları gösterir.
3. Çarpma yoluyla sayma ilkesi (@thm:mpr-product): Birinci adım $m$ yolla yapılabilsin ve bunların her biri için ikinci adım $n$ yolla yapılabilsin. O zaman iki adım $mn$ yolla yapılabilir. Aynısı herhangi bir sayıda adım için de geçerlidir (@cor:mpr-steps).
4. Sonraki bir adımın seçenekleri önceki adımlara göre değişebilir ama sayıları değişmemelidir. En güçlü koşulu olan adımla başlayın.
5. Toplama yoluyla sayma ilkesi: her nesne birkaç gruptan tam birinde yer alıyorsa sayım, grupların büyüklüklerinin toplamıdır (@thm:mpr-addition). Bir sayımı durumlara ayırın, her durumun içinde çarpın, sonra toplayın.
6. $S$ kümesinden seçilen $n$ uzunluğundaki dizgi, $S$ içindeki $n$ simgenin tekrarlara izin verilerek sıralı bir listesidir. $|S| = k$ olduğunda bu tür $k^n$ dizgi vardır (@thm:mpr-strings). 62 simgeyle 8 karakterlik $62^8 \approx 2.2 \cdot 10^{14}$ parola vardır.
7. $n$ elemanlı bir kümenin $2^n$ alt kümesi vardır (@thm:mpr-subsets). İspat, her alt kümeyi E ve H harflerinden oluşan bir dizgiyle eşleştirir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\lvert A \rvert$ | sonlu bir $A$ kümesinin eleman sayısı | @sec:mpr-words |
