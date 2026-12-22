---
title: "Özet"
source: content/C8-classical-mechanics/09-hamilton-jacobi/summary.md
source_hash: "58347b13"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Karışık türevi tersinir olan bir $S(q, P)$ fonksiyonu, her noktanın yakınında, $p = \partial S/\partial q$, $Q = \partial S/\partial P$ ile bir kanonik dönüşüm üretir (@prop:hjac-generating). Birim dönüşüme yakın dönüşümler bu tiptendir. Birim dönüşümün $S(q, Q)$ fonksiyonu yoktur (@prop:hjac-types).
- $S$, $t$'ye bağlıysa yeni Hamilton fonksiyonu $H + \partial S/\partial t$'dir (@prop:hjac-time).
- Hamilton-Jacobi denkleminin bir tam integralinin $n$ parametresi vardır. Bir noktanın yakınındaki bütün hareketleri diferansiyel denklem olmadan verir (@thm:hjac-jacobi).
- Sabit tutulan bir başlangıçtan çıkan hareketler boyunca etki, ilk momentumun $(q, t)$ ucunun pürüzsüz bir fonksiyonu olduğu yerde, $d\mathcal{S} = p\,dq - H\,dt$'yi sağlar (@thm:hjac-principal-function). Karakteristik fonksiyon $dW = p\,dq + t\,dE$'yi sağlar.
- Bir zincir için ve bazı oranlar için değişkenler ayrılır (@prop:hjac-separation). O zaman hareket integrallerle elde edilir (@alg:hjac-quadrature).
- Delaunay değişkenlerinde $H = -mk^2/(2\Lambda^2)$'dir ve yalnızca $\ell$ değişir (@prop:hjac-delaunay). Çembersel yörüngeler için ve $x_3 = 0$ düzlemindeki yörüngeler için bozulurlar.
- İki sabit merkez, eliptik koordinatlarda değişkenlerine ayrılır ve yörüngeleri eş odaklı elipsler ve hiperboller sınırlar (@prop:hjac-two-centers).
- Momentumu $dS$ olan hareketler, kinetik enerjinin metriğinde $S = \text{sabit}$ cephelerine normal olan ışınlardır. $S$'nin pürüzsüz olduğu yerde, Jacobi metriği için en kısa eğrilerdir (@prop:hjac-fronts).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $S$ | bir üreteç fonksiyon ya da bir tam integral | @sec:hjac-opening |
| $K$ | yeni koordinatlarda Hamilton fonksiyonu | @sec:hjac-equation |
| $\mathcal{S}$ | Hamilton'ın baş fonksiyonu | @sec:hjac-principal-function |
| $W$ | Hamilton'ın karakteristik fonksiyonu | @sec:hjac-principal-function |
| $w_j$ | ayrılmış bir momentum | @sec:hjac-separation |
| $\Lambda$, $\ell$ | birinci Delaunay momentumu $\sqrt{mka}$ ve ortalama anomali | @sec:hjac-kepler |
| $g$ | çıkış düğümünden en yakın noktaya olan açı | @sec:hjac-kepler |
| $h$ | çıkış düğümünün boylamı | @sec:hjac-kepler |
| $\xi$ | $\xi > 0$ eliptik koordinatı | @sec:hjac-two-centers |
| $\eta$ | eliptik koordinatların açısı | @sec:hjac-two-centers |
