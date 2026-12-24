---
title: Özet
source: content/D7-extremal-combinatorics/03-bipartite-turan/summary.md
source_hash: "7832bea6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $z(m, n; s, t)$, birlerden oluşan $s$ çarpı $t$ bir blok içermeyen $m$ çarpı $n$ bir matristeki birlerin en büyük sayısıdır (@def:zara-function). Geniş matrisler için $z(m, n; 2, 2) = n + \binom{m}{2}$ olur (@prop:zara-wide).
- Kővári, Sós ve Turán: bütün $m, n, s, t \ge 1$ için $z(m, n; s, t) \le (t - 1)^{1/s} m \, n^{1 - 1/s} + (s - 1) n$ (@thm:zara-kst-matrix). $2 \operatorname{ex}(n, K_{s,t}) \le z(n, n; s, t)$ olduğundan, bu, çizgeler için sınırı verir (@prop:zara-graphs).
- Reiman: $z(n, n; 2, 2) \le \frac{n}{2} (1 + \sqrt{4n - 3})$; eşitlik ancak ve ancak matris bir projektif düzlemin geliş matrisi ise sağlanır (@thm:zara-reiman).
- Her tek asal sayı $p$ için norm çizgesinin, derecesi $p^2 - 1$ ya da $p^2 - 2$ olan $p^3 - p^2$ köşesi vardır ve üç köşenin en çok 2 ortak komşusu vardır (@thm:zara-norm-graph). Dolayısıyla $\operatorname{ex}(n, K_{3,3})$ sayısının mertebesi $n^{5/3}$ olur (@cor:zara-k33).
- Kirişi olan bir döngüde, köşelerin iki parçası arasında her uzunlukta yol vardır; parçaların iki parçalı bir çizgenin sınıfları olduğu durum bunun dışındadır (@lem:zara-ab-paths).
- Bondy ve Simonovits: $k \ge 2$ için, $n$ köşeli ve $C_{2k}$ içermeyen bir çizgenin ayrıt sayısı $8k \, n^{1 + 1/k}$ sayısından azdır (@thm:zara-bondy-simonovits).
- $\mathbb{F}_p^k$ uzayının noktaları ve yönü $(1, z, \dots, z^{k-1})$ olan doğrular, $2p^k$ köşeli ve $p^{k+1}$ ayrıtlı bir çizge verir. Bu çizge, $j \in \{2, 3, 5\}$ ve $j \le k$ için $C_{2j}$ içermez (@thm:zara-wenger). Dolayısıyla $1 + 1/k$ üssü $k = 2, 3, 5$ için doğrudur (@cor:zara-three-orders).
- En az iki ayrıtı olan bir çizgenin üssü, çizge iki parçalı değilse 2, bir orman ise 1'dir. Diğer bütün çizgeler için mertebe, $n$'nin üsleri kesin olarak 1 ile 2 arasında olan iki kuvveti arasındadır (@prop:zara-exponents).
- Bir birim uzaklık çizgesi $K_{2,3}$ içermez, bu yüzden $u(n) \le n^{3/2}$ olur (@prop:zara-unit). Kesişmeler $u(n) \le 5 n^{4/3}$ sınırını verir (@exr:zara-unit-four-thirds).
- Sıralanmış satırlar, eşit sütunların sınıfları ve eksik satırlar için bir sınır kullanan bir arama, küçük $n$ için $z(n, n; 2, 2)$ değerini bulur (@alg:zara-search).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $z(m, n; s, t)$ | birlerden oluşan $s$ çarpı $t$ bir blok içermeyen $m$ çarpı $n$ bir matristeki birlerin en büyük sayısı | @sec:zara-opening |
| $\mathbb{F}_p[\sqrt d]$ | karesel kalan olmayan bir $d$ için, $x, y \in \mathbb{F}_p$ olmak üzere $x + y \sqrt d$ elemanlarının cismi | @sec:zara-norm-graph |
| $\bar X$ | $X = x + y \sqrt d$ elemanının eşleniği $x - y \sqrt d$ | @sec:zara-norm-graph |
| $N(X)$ | $X = x + y \sqrt d$ elemanının normu $X \bar X = x^2 - d y^2$ | @sec:zara-norm-graph |
| $\theta_{k,\ell}$ | iki köşe arasında $k$ uzunluğunda $\ell$ yolu olan teta çizgesi | @sec:zara-even-cycles |
| $\gamma(z)$ | $\mathbb{F}_p^k$ içindeki $(1, z, \dots, z^{k-1})$ yönü | @sec:zara-wenger |
| $W_k(p)$ | $\mathbb{F}_p^k$ uzayının noktalarının ve yönü $\gamma(z)$ olan doğruların çizgesi | @sec:zara-wenger |
| $u(P)$ | $P$'nin, aralarındaki uzaklık 1 olan nokta ikililerinin sayısı | @sec:zara-unit-distances |
| $u(n)$ | düzlemdeki $n$ nokta için $u(P)$'nin en büyük değeri | @sec:zara-unit-distances |
