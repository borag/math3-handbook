---
title: "Özet"
source: content/F13-proof-theory/11-predicativity/summary.md
source_hash: "9ef23d62"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $\varphi_{\alpha}$ fonksiyonu, $\gamma < \alpha$ olan bütün $\varphi_{\gamma}$'ların ortak sabit noktalarını listeler ve $\varphi_0(\beta) = \omega^{\beta}$'dır. Bu fonksiyonların hepsi normaldir (@thm:pdic-veblen-normal). İki değeri karşılaştırmak için önce indisler karşılaştırılır (@prop:pdic-compare).
- $\Gamma_0$, $\varphi_{\alpha}(0) = \alpha$ olan en küçük $\alpha$ ordinalidir. Onun altında toplamlar ve $\varphi$'nin değerleri dışarı çıkmaz (@prop:pdic-gamma-closed).
- $\Gamma_0$'ın altındaki her ordinalin tek bir normal biçimi vardır ve bu, sonlu bir koddur (@thm:pdic-normal-form). Bir program iki kodu karşılaştırır (@alg:pdic-compare).
- $\mathsf{RCA}_0$ üzerinde “$X$ bir iyi sıralamaysa $\omega^X$ de öyledir” ifadesi $\mathsf{ACA}_0$'a denktir (@thm:pdic-girard-hirst). Bir kuvvetin bedeli bir Turing sıçramasıdır.
- Dallandırılmış analiz kümeleri düzeylere koyar. $\forall X^{\beta} F$'nin örneklerinin rankları, formülün kendisininkinden küçüktür (@lem:pdic-instance-rank).
- Kesme ranklarını $\beta + \omega^{\gamma}$'dan $\beta$'ya indirmek, yüksekliği $\alpha$'dan $\varphi_{\gamma}(\alpha)$'ya çıkarır (@thm:pdic-predicative-elimination).
- Demek ki $\Gamma_0$'ın altındaki ordinallerden yalnızca $\Gamma_0$'ın altındaki ordinallere ulaşılır (@thm:pdic-gamma-upper). $\Gamma_0$'ın kesin limit olması, belirli sistemler hakkında bir teoremdir (@thm:pdic-gamma-lower). Yüklemsel matematiğin orada bittiği ise bir tezdir ve tartışmalıdır.
- Sonsuz sayıda sonlu ağaç arasında, sonraki bir ağaca gömülebilen bir ağaç vardır (@thm:pdic-kruskal). Bu, $\Gamma_0$'ın iyi sıralı olduğunu gerektirir (@thm:pdic-kruskal-gamma).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\varphi_{\alpha}(\beta)$ | Veblen fonksiyonları; $\varphi_1(\beta) = \varepsilon_{\beta}$ | @sec:pdic-veblen |
| $\Gamma_0$ | $\varphi_{\alpha}(0) = \alpha$ olan en küçük $\alpha$ ordinali | @sec:pdic-veblen |
| $\omega^X$, $\varepsilon_X$ | doğrusal bir $X$ sıralamasından kurulan sıralamalar | @sec:pdic-girard-hirst |
| $X^{\beta}$, $\forall X^{\beta}$ | düzeyi $\beta$'nın altında olan kümeler için değişken | @sec:pdic-ramified |
| $\mathsf{RA}_{\alpha}$ | $\beta \le \alpha$ olan $X^{\beta}$ değişkenleriyle dallandırılmış analiz sistemi | @sec:pdic-gamma |
| $\mathrm{TI}_{\sqsubset}(X)$ | $X$ kümesi için $\sqsubset$ boyunca tümevarım | @sec:pdic-gamma |
| $h(T)$ | $T$ ağacının ordinali | @sec:pdic-kruskal |
