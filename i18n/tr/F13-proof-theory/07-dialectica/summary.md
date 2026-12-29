---
title: Özet
source: content/F13-proof-theory/07-dialectica/summary.md
source_hash: "ef607fad"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Hiçbir program bir fonksiyonun en küçük değerini aldığı yeri bulmaz (@prop:dial-no-minimum), ama bir program, verilen bir soru için yeterince iyi olan bir yer bulur.
- Heyting aritmetiği, çelişkiyle ispatları olmayan Peano aritmetiğidir (@def:dial-heyting-arithmetic). Negatif çeviri $\mathsf{PA}$'nın her teoremini $\mathsf{HA}$'ya taşır ve tanıkları atar (@thm:dial-negative).
- $\mathsf{HA}$'nın her teoreminin delili bir programın numarasıdır (@thm:dial-realizability). Demek ki $\mathsf{HA}$, her programın durduğunu ya da durmadığını ispatlamaz (@cor:dial-no-excluded-middle).
- $\bot$ yerine $\exists y \, P$ konunca $\neg \neg \exists y \, P$'nin bir ispatı $\exists y \, P$'nin bir ispatı olur (@thm:dial-markov-rule). Demek ki $\mathsf{PA}$ ve $\mathsf{HA}$ aynı $\Pi_2$ cümlelerini ispatlar (@thm:dial-pi2-conservation).
- Delil, T sisteminin terimlerinden bir liste de olabilir (@thm:dial-modified). O zaman seçim aksiyomu bedavadır, ama Markov ilkesinin delili yoktur.
- Dialectica yorumu her formüle tanıklar ve itirazlar verir (@def:dial-dialectica). $A \rightarrow B$ için bir tanık, $A$'nın tanıklarını $B$'nin tanıklarına ve $B$'ye karşı örnekleri $A$'ya karşı örneklere çevirir.
- Her ispat böyle terimler sağlar ve T sisteminin eşitlikleri tümevarımla birlikte bunların iyi olduğunu gösterir (@thm:dial-soundness). Bir karar, bir varsayıma yöneltilen iki itirazı birleştirir (@lem:dial-contraction). Demek ki bu eşitlikler tutarlıysa $\mathsf{PA}$ tutarlıdır (@cor:dial-peano).
- T sisteminin fonksiyonları tam olarak $\mathsf{PA}$'nın ispatlanabilir biçimde tam fonksiyonlarıdır (@thm:dial-system-t). $\mathsf{PA}$, her bir terim için bir değeri olduğunu ispatlar, ama bütün terimler için birden ispatlamaz (@cor:dial-termination).
- Bir program terimleri bir türetimden okuyabilir (@alg:dial-extract). En küçük değeri kullanan klasik ispattan bir yürüyüş okur. 0 ile 1 arasındaki azalan bir sayı dizisi için bu yürüyüş sakin bir pencereye götürür. Bunun sınırı diziye bağlı değildir (@prop:dial-metastable).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathsf{HA}$, $\mathsf{PA}$ | Heyting aritmetiği, Peano aritmetiği | @sec:dial-heyting |
| $A^N$ | $A$'nın negatif çevirisi | @sec:dial-heyting |
| $E$ | “her sayı çift ya da tektir” cümlesi | @sec:dial-heyting |
| $\varphi_e(x)$, $\langle a, b \rangle$, $(c)_0$ | $e$ numaralı programın değeri, bir ikilinin kodu, bu kodun birinci parçası | @sec:dial-realizability |
| $e \mathrel{\mathbf{r}} A$ | $e$ sayısı $A$'yı gerçekler | @sec:dial-realizability |
| $\Lambda a . \, t$ | $a \mapsto t$ için bir programın numarası | @sec:dial-realizability |
| $H(e)$ | $e$ programı $e$ girdisinde durur | @sec:dial-realizability |
| $A^C$ | $\bot$ yerine $C$ konan, $A$'nın Friedman çevirisi | @sec:dial-friedman |
| $\mathsf{HA}^\omega$ | bütün sonlu tiplerde Heyting aritmetiği | @sec:dial-modified |
| $0^\sigma$, $\operatorname{if}(z, a, b)$, $\chi_P$ | $\sigma$ tipinde sabit 0, durumlara ayırma, karakteristik terim | @sec:dial-modified |
| $t \mathrel{\mathbf{mr}} A$ | $t$ terimleri $A$'yı değiştirilmiş anlamda gerçekler | @sec:dial-modified |
| $\mathsf{AC}$, $\mathsf{IP}_{\mathrm{ef}}$, $\mathsf{IP}_\forall$, $\mathsf{MP}^\omega$ | seçim, öncüllerden bağımsızlık, Markov ilkesi | @sec:dial-interpretation |
| $A^D$, $A_D(u, x)$ | Dialectica yorumu ve onun niceleyicisiz parçası | @sec:dial-interpretation |
| $\mathsf{T}$ | tümevarımla birlikte T sisteminin eşitlikleri | @sec:dial-soundness |
| $C_\sigma(a)$ | $\sigma$ tipindeki $a$ terimi hesaplanabilirdir | @sec:dial-system-t |
