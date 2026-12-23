---
title: "Özet"
source: content/G13-schemes/11-flat-morphisms/summary.md
source_hash: "a44deaeb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir morfizma, bütün yerel halkaları tabanın yerel halkaları üzerinde düz ise düzdür. Düz morfizmalar bileşke ve taban değişimi altında kararlıdır (@prop:flm-permanence).
- Düzenli bir eğri üzerinde yerel Noether bir şema, ancak ve ancak afin açık kümelerinin bütün ilişkili asalları jenerik nokta üzerinde ise düzdür. Demek ki hiçbir bileşen ve hiçbir gömülü nokta tek bir lifin içinde değildir (@prop:flm-curve).
- Düz bir morfizma için $\dim\mathcal{O}_{X,x} = \dim\mathcal{O}_{S,s} + \dim\mathcal{O}_{X_s,x}$'tir (@thm:flm-dimension). Bir cisim üzerindeki indirgenemez şemalar için boş olmayan bütün liflerin boyutu $\dim X - \dim S$'dir (@cor:flm-equal-dimension).
- Bir Noether tamlık şemasına giden sonlu tipli bir morfizma, boş olmayan bir açık küme üzerinde düzdür (@cor:flm-generic-flat).
- Bir yerel Noether şeması üzerinde yerel olarak sonlu tipli olan düz bir morfizma açıktır (@thm:flm-open).
- Pürüzsüz olmak, düz olmak ve liflerin pürüzsüz olması demektir (@thm:flm-smooth).
- Bir eğri üzerinde, $C \setminus \{o\}$ üzerindeki düz bir ailenin yalnız bir düz genişlemesi vardır: kapanışı. $o$ üzerindeki lif düz limittir (@thm:flm-limit). Burulmuş kübiklerdeki gibi, gömülü noktaları olabilir (@ex:flm-cubic).
- Hilbert polinomu, bağlantılı bir taban üzerindeki düz bir projektif ailede sabittir (@thm:flm-hilbert) ve bunu limitler için ispatladık (@prop:flm-limit-hilbert).
- $A \to B$ sadık düz ise Amitsur kompleksi tamdır ve $A$ üzerindeki bir modül, $B$ üzerindeki, bir iniş verisi olan bir modüldür (@thm:flm-descent).
- Sonlu bir Galois genişlemesi için bir iniş verisi bir yarı doğrusal etkidir ve sabit kalan vektörler $K$ üzerindeki uzayı verir (@thm:flm-galois). $\mathbb{R}$ üzerindeki projektif doğrunun yalnız bir başka formu vardır: gerçek noktası olmayan bir konik (@ex:flm-conic).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $Z^\ast$ | bir ailenin $C \setminus \{o\}$ üzerindeki parçası | @sec:flm-limits |
| $Z_o$ | $o$'daki düz limit | @sec:flm-limits |
| $(I : \pi^\infty)$ | $I$'nın $\pi$ parametresine göre doygunlaştırması | @sec:flm-limits |
| $P_Z$ | $Z \subseteq \mathbb{P}^n_K$'nin Hilbert polinomu | @sec:flm-hilbert |
| $B^{\otimes n}$ | $n$ çarpanlı $B \otimes_A \dots \otimes_A B$ tensör çarpımı | @sec:flm-descent |
| $e_i$ | $B$'nin $i$ çarpanından sonra bir $1$ ekleyen dönüşüm | @sec:flm-descent |
| $\varphi_{12}$, $\varphi_{23}$, $\varphi_{13}$ | $\varphi$'nin $B^{\otimes 3}$'e üç geri çekmesi | @sec:flm-descent |
| $V^G$ | $G$'nin sabit bıraktığı vektörler | @sec:flm-galois |
| $\rho_s$ | $s \in G$'nin $Y_L$ üzerindeki etkisi | @sec:flm-galois |
