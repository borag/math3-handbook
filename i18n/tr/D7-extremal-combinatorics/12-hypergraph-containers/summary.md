---
title: Özet
source: content/D7-extremal-combinatorics/12-hypergraph-containers/summary.md
source_hash: "f953cc6b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Yasaklı bir örüntü içermeyen kümeleri sayarız. Örüntüler bir hiperçizgenin ayrıtlarıdır, kümeler ise onun bağımsız kümeleridir (@def:hcon-independent).
- $[n]$ üzerindeki bütün üçgensiz çizgeleri kapsayan üçgensiz çizgelerden oluşan bir listenin en az $2^{n^2/8}$ üyesi olması gerekir (@prop:hcon-many-maximal). Az sayıda üçgeni olan çizgelerden oluşan bir liste kısa olabilir.
- Kleitman ve Winston'ın algoritması, bir çizgedeki bir $I$ bağımsız kümesinin küçük bir $S$ parçasını bulur (@alg:hcon-graph-container). $I$'nın kapsayıcısı yalnızca $S$'ye bağlıdır (@lem:hcon-graph-container).
- $[n]$ üzerinde 4-döngü içermeyen en çok $2^{C n^{3/2}}$ çizge vardır (@thm:hcon-c4-free).
- Kapsayıcı lemması, ayrıtları yayılmış olan bir hiperçizge gerektirir: en büyük eş dereceler için @eq:hcon-condition sınırları. O zaman her bağımsız kümenin en çok $(k-1) b$ elemanlı bir parmak izi ve en az $\delta r$ köşeyi dışarıda bırakan bir kapsayıcısı vardır (@lem:hcon-container).
- İspatın en çok $k$ turu vardır. Her tur ya birçok köşeyi dışlar ya da ayrıtları daha küçük olan ve yine de birçok ayrıtı bulunan bir hiperçizge verir (@lem:hcon-round).
- Lemmayı, kapsayıcının az sayıda ayrıtı kalana kadar tekrar tekrar kullanırız (@cor:hcon-iterate). $H$ içermeyen çizgeler için parmak izlerinin en çok $C n^{2 - 1/m_2(H)}$ ayrıtı vardır ve kapsayıcılarda $\varepsilon n^{v(H)}$ sayısından az $H$ kopyası bulunur (@thm:hcon-containers). Aşırı doygunluk gereğince kapsayıcıların ayrıtları da azdır (@cor:hcon-few-edges).
- $[n]$ üzerinde $H$ kopyası içermeyen $2^{\operatorname{ex}(n, H) + o(n^2)}$ çizge vardır (@thm:hcon-count). Hemen hemen bütün üçgensiz çizgeler, en çok $\varepsilon n^2$ ayrıt silersek iki parçalı olur (@thm:hcon-typical).
- $p \ge C n^{-1/m_2(H)}$ için $G(n, p)$ çizgesinin $H$ içermeyen en büyük alt çizgesinin tipik olarak en çok $(\pi(H) + \varepsilon) p \binom n2$ ayrıtı vardır (@thm:hcon-random-turan). Küçük bir $c > 0$ ile $p = c\, n^{-1/m_2(H)}$ için bu yanlıştır (@prop:hcon-sharp).
- $[n]$ kümesinin $2^{n/2 + o(n)}$ toplamsız alt kümesi vardır (@thm:hcon-sum-free).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $F_n(H)$ | $[n]$ üzerindeki $H$ içermeyen çizgelerin sayısı | @sec:hcon-counting |
| $S(I)$ | $I$ bağımsız kümesinin parmak izi | @sec:hcon-graphs |
| $A(I)$ | algoritma durduğunda hâlâ açık olan köşeler | @sec:hcon-graphs |
| $R$ | algoritmanın durduğu açık köşe sayısı | @sec:hcon-graphs |
| $f(S)$ | $S$ parmak izine ait olan kapsayıcı | @sec:hcon-lemma |
| $V(\mathcal{H})$, $e(\mathcal{H})$ | $\mathcal{H}$ hiperçizgesinin köşe kümesi ve ayrıt sayısı | @sec:hcon-lemma |
| $\mathcal{H}[U]$ | $\mathcal{H}$ hiperçizgesinin $U$ içindeki ayrıtlarının hiperçizgesi | @sec:hcon-lemma |
| $d_{\mathcal{H}}(T)$ | $\mathcal{H}$ hiperçizgesinin $T$ kümesini içeren ayrıtlarının sayısı | @sec:hcon-lemma |
| $\Delta_\ell(\mathcal{H})$ | $\ell$ köşeli bir kümeyi içeren ayrıtların en büyük sayısı | @sec:hcon-lemma |
| $\mathcal{T}_n$ | $K_n$ içindeki üçgenlerin hiperçizgesi; köşeleri $[n]$ içindeki ikililerdir | @sec:hcon-lemma |
| $b$, $r$ | kapsayıcı lemmasının koşulundaki iki sayı | @sec:hcon-lemma |
| $\delta$ | kapsayıcı lemmasının $2^{-k(k+1)}$ sabiti | @sec:hcon-lemma |
| $D_\ell^{(i)}$ | ispatın $i$ numaralı turundaki dereceler için sınır | @sec:hcon-proof |
| $m_2(H)$ | $H$ çizgesinin 2-yoğunluğu | @sec:hcon-main |
| $\pi(H)$ | $H$ çizgesinin Turán yoğunluğu | @sec:hcon-main |
| $V_p$ | $V$ kümesinin, her elemanı $p$ olasılıkla içeren rastgele bir alt kümesi | @sec:hcon-random-turan |
