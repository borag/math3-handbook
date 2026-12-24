---
title: Özet
source: content/P8-high-dimensional-probability/01-sub-gaussian/summary.md
source_hash: "3ce4dcb2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Alt Gauss normu $\lVert X \rVert_{\psi_2}$, $\mathbb{E}\exp(X^2/s^2) \le 2$ koşulunu sağlayan en küçük $s$'dir (@def:sgv-psi2). Bu norm şunlara denktir: $2e^{-t^2/K^2}$ kuyruğu, $\lVert X \rVert_{L^p} \le K\sqrt{p}$ momentleri ve beklenen değer 0 ise $\mathbb{E}[e^{\lambda X}] \le e^{K^2\lambda^2}$ (@thm:sgv-equivalence).
- Bu norm standart bir Gauss değişkeni için $\sqrt{8/3}$'tür, $|X| \le M$ ise en çok $M/\sqrt{\log 2}$'dir. Merkezlemenin bedeli en çok 2 çarpanıdır (@prop:sgv-norm).
- Beklenen değeri 0 olan bağımsız terimler için normların kareleri $\frac{16}{3}$ çarpanı farkıyla toplanır (@prop:sgv-sum). Toplamın kuyruğu en çok $2\exp(-t^2/(4\sum_i K_i^2))$ olur (@thm:sgv-hoeffding) ve toplamın bütün $L^p$ normları $|a|$ ile karşılaştırılabilirdir (@thm:sgv-khinchin).
- Alt üstel norm, $e^{-t/K}$ kuyruklarına (@def:sgv-psi1) ve alt Gauss değişkenlerin karelerine ve çarpımlarına aittir (@lem:sgv-product). Bu durumda $e^{K^2\lambda^2}$ sınırı yalnızca $|\lambda| \le \frac{1}{K}$ için geçerlidir (@prop:sgv-psi1).
- Bernstein eşitsizliğinin iki rejimi vardır: $t = 2V/M$ değerine kadar $e^{-t^2/(4V)}$, ötesinde $e^{-t/(2M)}$ (@thm:sgv-bernstein). Sınırlı terimler için eşitsizlik varyansı kullanır (@thm:sgv-bernstein-bounded).
- Bennett eşitsizliği (@thm:sgv-bennett) Poisson dağılımı için doğru üssü verir (@prop:sgv-poisson). Ortalama derece $\log n$'ye göre büyükse $G(n, p)$'nin dereceleri neredeyse eşittir (@prop:sgv-degrees).
- $N$ değişkenin en büyüğünün beklenen değeri, bağımsızlık olmadan en çok $\sigma\sqrt{2\log N}$ olur (@prop:sgv-maximum), bir Orlicz normu için ise en çok $K\,\psi^{-1}(N)$ olur (@prop:sgv-orlicz-maximum).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\lVert X \rVert_{\psi_2}$ | $X$'in alt Gauss normu | @sec:sgv-psi2 |
| $C$, $c$ | biri büyük, biri küçük evrensel sabit | @sec:sgv-psi2 |
| $\varepsilon$ | indisli yazıldığında, bağımsız rastgele işaretler | @sec:sgv-examples |
| $g$ | standart bir Gauss değişkeni | @sec:sgv-examples |
| $\lVert X \rVert_{\psi_1}$ | $X$'in alt üstel normu | @sec:sgv-psi1 |
| $G(n, p)$ | $n$ köşeli, ayrıt olasılığı $p$ olan rastgele çizge | @sec:sgv-bennett |
| $\lVert X \rVert_\psi$ | $X$'in $\psi$ fonksiyonu için Orlicz normu | @sec:sgv-maxima |
