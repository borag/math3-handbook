---
title: "Özet"
source: content/G7-algebraic-varieties/04-dimension-of-varieties/summary.md
source_hash: "ebc44e9d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir varyetenin boyutu, indirgenemez kapalı alt kümelerin en uzun zincirlerinden birinin uzunluğudur (@def:vdim-dimension). İndirgenemez bir varyete için bu, fonksiyon cisminin aşkınlık derecesidir ve inceltilemeyen bütün zincirlerin uzunluğu budur (@thm:vdim-trdeg).
- İndirgenemez bir varyetenin boş olmayan açık alt kümelerinin, birasyonel varyetelerin ve projektif kapanışların boyutu aynıdır. Çarpımlarda boyutlar toplanır (@prop:vdim-product) ve afin koninin boyutu bir fazladır (@lem:vdim-cone).
- Sonlu bir morfizma kapalıdır, lifleri sonludur ve kapalı kümelerin boyutunu korur (@prop:vdim-finite). Sonlu bir morfizma için sonlu lifler yetmez (@pit:vdim-finite-fibres), ama bir projektif varyete üzerinde yeter (@prop:vdim-finite-fibres).
- Boyutu $r$ olan her projektif varyeteden $\mathbb{P}^r$'ye, doğrusal formlarla verilen sonlu ve örten bir morfizma vardır (@thm:vdim-projection).
- Bir denklem, boyutu $r$ olan indirgenemez bir varyete üzerinde özdeş olarak $0$ değilse sıfır kümesinin her bileşeninin boyutu $r - 1$'dir (@thm:vdim-hypersurface). $m$ denklem için her bileşenin boyutu en az $r - m$'dir (@cor:vdim-many-equations).
- $\mathbb{A}^n$ ve $\mathbb{P}^n$ içinde $X \cap Y$'nin bileşenlerinin boyutu en az $r + s - n$'dir. $\mathbb{P}^n$ içinde $r + s \ge n$ ise kesişim boş değildir (@thm:vdim-intersection).
- İndirgenemez varyetelerin baskın bir morfizmasının liflerinin boyutu en az $r - s$'dir ve boş olmayan bir açık küme üzerinde eşitlik geçerlidir (@thm:vdim-fibres). Görüntüler inşa edilebilirdir (@prop:vdim-image).
- İndirgenemez bir varyeteye giden, lifleri indirgenemez ve aynı boyutta olan kapalı ve örten bir morfizmanın kaynağı indirgenemezdir (@thm:vdim-irreducible). Rankı en çok $r$ olan matrisler, koboyutu $(m - r)(n - r)$ olan indirgenemez bir varyete oluşturur (@prop:vdim-determinantal).
- İndirgenemez her varyete bir hiperyüzeyle birasyoneldir (@thm:vdim-hypersurface-model).
- Burulmuş kübik iki formun sıfır kümesidir, ama ideali üç üreteç gerektirir (@prop:vdim-twisted-cubic). $k$ üzerinde indirgenemez olan, boyutu $r$ olan bir varyetenin $\mathbb{F}_q$ üzerinde yaklaşık $q^r$ noktası vardır (@sec:vdim-computing).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\dim X$ | $X$ varyetesinin boyutu; $\dim \emptyset = -1$ | @sec:vdim-definition |
| $\pi_p$ | $p$ noktasından izdüşüm | @sec:vdim-finite |
| $M_r$ | rankı en çok $r$ olan $m \times n$ matrislerin varyetesi | @sec:vdim-irreducible |
