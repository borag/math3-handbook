---
title: Özet
source: content/P2-statistics/06-hypothesis-tests/summary.md
source_hash: "58fdd2d6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $H_0 : \theta \in \Theta_0$ sıfır hipotezinin $H_1 : \theta \in \Theta_1$ alternatif hipotezine karşı testi, bir test istatistiği önceden belirlenmiş bir ret bölgesine düştüğünde $H_0$'ı reddeder (@def:hyt-hypotheses, @def:hyt-test). $H_0$'ı reddetmemek onu ispatlamaz (@pit:hyt-accept).
- Büyüklük, doğru bir sıfır hipotezini reddetme olasılığının en büyük değeridir. Güç fonksiyonu $\beta(\theta)$ ise her $\theta$ için reddetme olasılığını verir (@def:hyt-size, @def:hyt-power-function). z testi için $\beta(\mu) = \Phi(\sqrt n\, d - z_\alpha)$ olur (@prop:hyt-power-normal).
- p-değeri, verinin sıfır hipotezini reddettiği en küçük düzeydir (@def:hyt-p-value). Sıfır hipotezi altında düzgün dağılır, kesikli veride ise daha büyüktür (@thm:hyt-p-uniform). Sıfır hipotezinin doğru olma olasılığı değildir (@pit:hyt-p-not-probability).
- Basit bir sıfır hipotezinin basit bir alternatife karşı testinde, $\frac{f_1}{f_0}$ büyük olduğunda reddeden test en iyisidir (@def:hyt-randomized, @thm:hyt-neyman-pearson).
- Monoton olabilirlik oranlı bir ailede, büyük bir istatistik için reddeden tek yönlü test bir düzgün en güçlü testtir (@def:hyt-ump, @def:hyt-mlr, @thm:hyt-karlin-rubin). İki yönlü bir alternatif için düzgün en güçlü test yoktur (@prop:hyt-no-two-sided-ump).
- t testleri, Welch testi ve F testi normal veriye hizmet eder (@prop:hyt-t-test, @prop:hyt-two-sample). Bir testin tarafını veriyi görmeden önce seçin (@pit:hyt-one-sided-after).
- Olabilirlik oranı testi, $H_0$ altındaki en iyi uyumu genel en iyi uyumla karşılaştırır (@def:hyt-lrt, @prop:hyt-t-test-lrt). Wilks teoremine göre $-2 \ln \Lambda_n$ dağılımda $\chi^2(r)$'ye yakınsar; burada $r$, $H_0$'ın sabitlediği parametrelerin sayısıdır (@thm:hyt-wilks). $\Theta$'nın sınırında ise bu sonuç geçersizdir (@pit:hyt-wilks-boundary).
- Pearson istatistiği, sayımlar için olabilirlik oranına yaklaşır (@prop:hyt-pearson-lr). Kestirilen her parametre bir serbestlik derecesini azaltır. $r$ satırlı ve $c$ sütunlu bir tablonun $(r - 1)(c - 1)$ serbestlik derecesi vardır (@prop:hyt-pearson-df, @prop:hyt-independence-test). Beklenen sayımı küçük olan hücreleri birleştirin (@pit:hyt-small-counts).
- Bir test ailesinin kabul ettiği değerler bir güven kümesi oluşturur ve bir güven kümesi bir test verir (@thm:hyt-duality).
- Bonferroni düzeltmesi ve Holm yöntemi, her bağımlılık altında aile bazında hata oranını denetler ve Holm yöntemi en az o kadar çok reddeder (@def:hyt-fwer, @alg:hyt-holm, @prop:hyt-holm). Anlamlı bir etki, önemli olamayacak kadar küçük olabilir (@pit:hyt-significant-not-important).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $H_0$ | sıfır hipotezi, $\theta \in \Theta_0$ önermesi | @sec:hyt-logic |
| $H_1$ | alternatif hipotez, $\theta \in \Theta_1$ önermesi | @sec:hyt-logic |
| $\Theta_0$ | sıfır hipotezinin parametre değerleri kümesi | @sec:hyt-logic |
| $\beta(\theta)$ | güç fonksiyonu, testin $\theta$ için reddetme olasılığı | @sec:hyt-logic |
| $p(t)$ | gözlenen $t$ istatistiğinde bir testin p-değeri | @sec:hyt-p-values |
| $\phi(x)$ | test fonksiyonu, rastgeleleştirilmiş bir testin $x$ için reddetme olasılığı | @sec:hyt-neyman-pearson |
| $\Lambda_n$ | $n$ büyüklüğündeki bir örneklemin olabilirlik oranı istatistiği | @sec:hyt-likelihood-ratio |
