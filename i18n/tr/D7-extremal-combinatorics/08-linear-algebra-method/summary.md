---
title: Özet
source: content/D7-extremal-combinatorics/08-linear-algebra-method/summary.md
source_hash: "fa4d6735"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Geliş vektörleri için $v_S \cdot v_T = \lvert S \cap T \rvert$ (@eq:ldim-product). Kesişimler üzerine bir kural, $\mathbb{R}$ ya da $\mathbb{F}_p$ üzerinde skaler çarpımlar için bir kurala dönüşür.
- $[n]$ içinde, eleman sayısı tek, kesişimleri çift olan kümeler: en çok $n$ (@thm:ldim-oddtown). Eleman sayısı çift, kesişimleri çift olan farklı kümeler: en çok $2^{\lfloor n/2 \rfloor}$ (@thm:ldim-eventown).
- $[n]$ kümesinin, herhangi ikisinin tam olarak $\lambda \ge 1$ ortak elemanı olan farklı alt kümeleri: en çok $n$ (@thm:ldim-fisher).
- $K_n$ çizgesinin ayrıtları $n - 1$'den az sayıda tam iki parçalı çizgeye ayrılamaz (@thm:ldim-graham-pollak).
- $\mathbb{R}^n$ içinde yalnızca iki uzaklığı olan bir kümenin en çok $\binom{n+2}{2}$ noktası vardır (@thm:ldim-two-distance) ve $n \ge 3$ için $\binom{n+1}{2}$ noktalı böyle bir küme vardır (@ex:ldim-pairs).
- $[n]$ içindeki $k$-kümelerden oluşan ve kesişimleri $s$ farklı büyüklük alan bir ailenin en çok $\binom ns$ üyesi vardır (@thm:ldim-ray-chaudhuri-wilson). Aynı sınır, bir $p$ asalı modülüne göre $s$ sınıf için de, $s \le k$ ise ve $k$'nin sınıfı bu sınıflardan biri değilse geçerlidir (@thm:ldim-frankl-wilson). 6 modülüne göre geçerli değildir (@exr:ldim-mod-six).
- $[p^3]$ içindeki $p^2 - 1$ elemanlı kümeler, $N$ köşeli ve $t$'den fazla köşeli hiçbir kliği ya da bağımsız kümesi olmayan açık bir çizge verir; burada $\log N$ yaklaşık olarak $\frac14 (\log t)^2 / \log \log t$ kadardır (@thm:ldim-ramsey, @eq:ldim-ramsey-growth).
- Her $d \ge 1325$ için $\mathbb{R}^d$ içindeki en az bir sonlu küme, çapı daha küçük olan $d + 1$ kümenin birleşimi değildir (@thm:ldim-borsuk). $d = 1325$ için küme, $p = 13$ değerinden ve $x \mapsto x \otimes x$ dönüşümünden gelir ve en az 1562 parça gerektirir.
- $0 < c < \frac12 (1 + \sqrt 2)$ koşulunu sağlayan her $c$ ve bütün büyük $n$ sayıları için $\chi(\mathbb{R}^n) \ge c^n$ olur (@thm:ldim-chromatic-space).
- $\lvert A_i \rvert = a$, $\lvert B_i \rvert = b$, $A_i \cap B_i = \emptyset$ ve $i < j$ için $A_i \cap B_j \ne \emptyset$ ise en çok $\binom{a+b}{a}$ ikili vardır (@thm:ldim-skew-bollobas). Buna göre $n \ge r$ köşeli, zayıf $K_r$-doygun bir çizgenin en az $\binom n2 - \binom{n-r+2}{2}$ ayrıtı vardır ve bu sayı mümkündür (@cor:ldim-weak-saturation).
- Yok etme, $\mathbb{F}_p$ üzerindeki rankı bulur (@alg:ldim-rank). Bu, elemanları tam sayı olan bir matrisin $\mathbb{Q}$ üzerindeki rankı için bir alt sınırdır.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $v_S$ | bir $S \subseteq [n]$ kümesinin geliş vektörü | @sec:ldim-oddtown |
| $x \cdot y$ | herhangi bir cisim üzerinde $\sum_i x_i y_i$ skaler çarpımı | @sec:ldim-oddtown |
| $U^{\perp}$ | $x \cdot y = 0$ eşitliğini bütün $x \in U$ için sağlayan bütün $y$ vektörlerinin uzayı | @sec:ldim-oddtown |
| $J$ | bütün elemanları 1 olan matris | @sec:ldim-oddtown |
| $N_i$ | $i$-kümelerin ve bir ailenin kapsama matrisi | @sec:ldim-intersections |
| $G_p$ | $[p^3]$ kümesinin $(p^2-1)$ elemanlı alt kümeleri üzerindeki çizge | @sec:ldim-ramsey |
| $x_A$ | bir $A$ yarı kümesinin işaret vektörü | @sec:ldim-borsuk |
| $x \otimes x$ | bütün $x_i x_j$ çarpımlarının vektörü | @sec:ldim-borsuk |
| $\chi(\mathbb{R}^n)$ | uzayın kromatik sayısı | @sec:ldim-borsuk |
