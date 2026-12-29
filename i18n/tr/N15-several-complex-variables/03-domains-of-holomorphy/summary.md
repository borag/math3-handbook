---
title: "Özet"
source: content/N15-several-complex-variables/03-domains-of-holomorphy/summary.md
source_hash: "148b4ada"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $\mathcal{O}(\Omega)$'daki bütün fonksiyonların aracılığıyla genişlediği hiçbir $V$, $W$ çifti yoksa $\Omega$ açık kümesi bir holomorfluk bölgesidir (@def:dhol-domain). Düzlemin açık kümeleri holomorfluk bölgeleridir; holomorfluk bölgelerinin çarpımları da öyledir (@prop:dhol-first).
- $\hat K_\Omega$ örtüsü, $\mathcal{O}(\Omega)$'daki hiçbir fonksiyonun $K$ üzerindeki maksimumundan daha büyük olmadığı noktaların kümesidir. Sınırlıdır ve $\Omega$ içinde kapalıdır. Ancak ve ancak sınırdan uzak kalırsa kompakttır (@prop:dhol-hull).
- Örtünün her noktasında bütün fonksiyonların, yarıçapı yalnızca $K$'ye bağlı olan bir polidisk üzerinde Taylor serileri vardır (@lem:dhol-radius). Demek ki bir holomorfluk bölgesinde örtünün tümleyene uzaklığı $K$'ninkiyle aynıdır (@cor:dhol-radius).
- Cartan ile Thullen'in teoremi: $\Omega$, ancak ve ancak holomorf dışbükeyse ve ancak ve ancak bir tek fonksiyon sınırın tamamında duruyorsa bir holomorfluk bölgesidir (@thm:dhol-cartan-thullen).
- Dışbükey açık kümeler, sonlu kesişimler, ters görüntüler ve analitik çokyüzlüler holomorfluk bölgeleridir (@prop:dhol-operations). Birleşimlerin öyle olması gerekmez.
- Kendi örtüsü olan kompakt bir kümenin çevresinde küçük analitik çokyüzlüler vardır (@cor:dhol-polyhedra).
- Hartogs üçgeni bir holomorfluk bölgesidir, ama kapanışının yakınında holomorf olan her fonksiyon $\Delta^2$'ye genişler (@ex:dhol-triangle).
- Bir tam Reinhardt bölgesi, ancak ve ancak logaritmik dışbükeyse ve ancak ve ancak bir kuvvet serisinin yakınsaklık bölgesiyse bir holomorfluk bölgesidir (@thm:dhol-reinhardt).
- Düzlemde, polinomlara göre dışbükey olan bir kümenin tümleyeni bağlantılıdır. $\mathbb{C}^2$'de topoloji karar vermeye yetmez: iki çemberden biri polinomlara göre dışbükeydir, öteki değildir (@ex:dhol-circles).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $V$, $W$ | holomorfluk bölgesi tanımındaki açık kümeler | @sec:dhol-definitions |
| $C$, $p$ | $V \cap \Omega$'nın bir bileşeni ve sınırının $V$'deki bir noktası | @sec:dhol-definitions |
| $\hat K_\Omega$ | $K$'nin $\Omega$ içindeki holomorf dışbükey örtüsü | @sec:dhol-hull |
| $\delta_r(z)$ | $P(z, tr) \subseteq \Omega$ olan en büyük $t$ | @sec:dhol-radius |
| $\delta_r(M)$ | $\delta_r$'nin $M$ kümesi üzerindeki infimumu | @sec:dhol-radius |
| $\lVert z \rVert_r$ | $\max_j \lvert z_j \rvert / r_j$ normu | @sec:dhol-radius |
| $T$ | Hartogs üçgeni | @sec:dhol-examples |
| $\hat K$ | $K$'nin polinom örtüsü | @sec:dhol-polynomial |
