---
title: "Özet"
source: content/A7-commutative-algebra/09-hilbert-samuel/summary.md
source_hash: "b5c22bed"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir $S = \bigoplus S_n$ dereceli halkası ancak ve ancak $S_0$ Noether halkası ise ve $S$ sonlu üreteçli bir $S_0$-cebiri ise Noether halkasıdır (@prop:hsam-graded-noetherian).
- $\operatorname{gr}_I(A)$ ilişkili dereceli halkasının katmanları $I^n/I^{n + 1}$'dir. Orijindeki bir hiperyüzey için bu, $f_s$ en düşük dereceli formu modülünde polinom halkası, yani teğet koninin halkasıdır (@lem:hsam-lowest-form).
- Bir Artin halkası üzerinde $1$. dereceden $r$ elemanla üretilen bir dereceli halka üzerinde Hilbert serisi, $N$ bir polinom olmak üzere $N(t)/(1 - t)^r$'dir ve Hilbert fonksiyonu büyük $n$ için bir polinomdur (@thm:hsam-hilbert). Koni için $2n + 1$, burulmuş kübik için $3n + 1$'dir.
- Bir yerel Noether halkasının bir $\mathfrak{q}$ tanım ideali için $\ell(M/\mathfrak{q}^nM)$ büyük $n$ için bir polinomdur (@thm:hsam-samuel). Bunun $d(M)$ derecesi $\mathfrak{q}$'ya bağlı değildir (@prop:hsam-independent). Düğüm ve sivri nokta için $n \ge 1$ iken $2n - 1$'dir.
- $\dim A = d(A) = \delta(A)$: asal zincirleri, büyüme ve denklemlerin en az sayısı aynı sonucu verir (@thm:hsam-dimension).
- Tamlama boyutu korur (@cor:hsam-completion). Bir $f \in \mathfrak{m}$'ye bölmek boyutu en çok $1$ düşürür, $f$ sıfır bölen olmayan bir eleman ise tam olarak $1$ düşürür (@prop:hsam-hypersurface).
- Bir parametre sistemi, bir tanım ideali üreten $\dim A$ elemanlık bir dizidir. Vardır ve başlangıçları, boyutu her adımda düşüren dizilerdir (@prop:hsam-parameters-exist).
- Katlılık, $n^d$'nin katsayısının $d!$ katıdır. Bir tam sayıdır, toplamsaldır (@prop:hsam-multiplicity-rules) ve bir hiperyüzey için denklemin mertebesidir (@prop:hsam-plane-curve).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\ell(M)$ | bir $M$ modülünün uzunluğu, bir bileşim serisinin uzunluğu | @sec:hsam-opening |
| $\operatorname{gr}_I(A)$ | $A$'nın bir $I$ idealinin ilişkili dereceli halkası, $I^n/I^{n+1}$ katmanlarının toplamı | @sec:hsam-graded |
| $S_+$ | bir $S$ dereceli halkasının, derecesi pozitif olan elemanların ürettiği ideali, $n \ge 1$ için $S_n$'lerin toplamı | @sec:hsam-graded |
| $\operatorname{ord}(g)$ | $g$'nin orijindeki mertebesi, payının bir teriminin en küçük derecesi | @sec:hsam-graded |
| $\mathfrak{M}$ | $k[x_1, \dots, x_r]$'nin orijindeki yerel halkasının maksimal ideali | @sec:hsam-graded |
| $H_M(n)$ | bir $M$ dereceli modülünün Hilbert fonksiyonu, $n$ dereceli parçanın uzunluğu | @sec:hsam-hilbert |
| $P_M$ | bir $M$ dereceli modülünün Hilbert polinomu | @sec:hsam-hilbert |
| $\operatorname{HS}_M(t)$ | bir $M$ dereceli modülünün Hilbert serisi, $H_M(n) t^n$'lerin toplamı | @sec:hsam-hilbert |
| $\chi_{\mathfrak{q}, M}$ | $M$'nin $\mathfrak{q}$ tanım ideali için Hilbert-Samuel polinomu | @sec:hsam-samuel |
| $d(M)$ | bir $M$ modülünün Hilbert-Samuel polinomunun derecesi | @sec:hsam-samuel |
| $\delta(A)$ | bir $A$ yerel halkasının bir tanım idealinin üreteçlerinin en az sayısı | @sec:hsam-three |
| $e(\mathfrak{q}, M)$ | $M$'nin $\mathfrak{q}$ tanım ideali için katlılığı | @sec:hsam-multiplicity |
| $e(A)$ | bir $A$ yerel halkasının katlılığı | @sec:hsam-multiplicity |
