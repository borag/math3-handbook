---
title: "Eşikler, yayılmış aileler ve Kahn-Kalai sanısının ispatı"
source: content/D4-probabilistic-method/12-thresholds/index.md
source_hash: "6f683a51"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$[n]$'nin $\binom{n}{3}$ üçlüsünün her birini, birbirinden bağımsız olarak, $p$ olasılıkla seçin. Seçilen üçlüler hangi $p$ için bir mükemmel eşleme, yani $[n]$'yi örten $n/3$ ayrık üçlüden oluşan bir küme içerir? @fig:kkc-opening, bir programın $n = 6$, $9$ ve $12$ için verdiği yanıtı gösteriyor. Büyük $n$ için bu soru Shamir problemi olarak bilinir. A. Johansson, J. Kahn ve V. Vu yanıtın mertebesini 2008'de bulana kadar soru açık kaldı [@johanssonkahnvu2008].

::: figure fig:kkc-opening {fig=d4-kkc-opening width=1}
$n$ köşe üzerinde rastgele bir $3$-düzgün hiperçizgenin bir mükemmel eşlemesi olması olasılığı, her üçlünün $p$ olasılığına göre. $n = 6$ için eğri $1 - (1 - p^2)^{10}$ kesin formülüdür ve $1/2$'yi $p = 0.259$'da geçer. $n = 9$ ve $n = 12$ için her eğri, $20\,000$ örnek (tohum 2026) içinde bir mükemmel eşleme içerenlerin oranıdır ve $1/2$'yi $p = 0.145$ ve $p = 0.090$ yakınında geçer.
:::

Sayma yoluyla iki kolay sınır elde edilir. $n!/\big(6^{n/3} (n/3)!\big)$ mükemmel eşleme vardır ve her biri $p^{n/3}$ olasılıkla bulunur. $p$ yaklaşık $2e^2/n^2$'nin altındayken bunların beklenen sayısı $1$'den küçüktür ve o zaman bir mükemmel eşleme bulunması pek olası değildir. Ama her köşenin seçilen bir üçlüde bulunması da gerekir. Seçilen hiçbir üçlüde bulunmayan köşelerin beklenen sayısı $n (1 - p)^{\binom{n-1}{2}}$'dir ve $p$ yaklaşık $2 \ln n / n^2$ olana kadar büyüktür. İkinci sınır, $\ln n$ mertebesinde bir çarpanla daha büyüktür; Johansson, Kahn ve Vu onun doğru mertebeyi verdiğini ispatladı.

2007'de J. Kahn ve G. Kalai bütün artan özellikler için cesur bir tahminde bulundu [@kahnkalai2007]. Sayımların beklenen değerlerinden elde edilen sınır, en iyi biçimde alındığında, hiçbir zaman gerçek eşiğin bir logaritmik çarpandan daha fazla altında değildir. Bu en iyi sınıra beklenen değer eşiği dediler. 2022'de J. Park ve H. T. Pham sanıyı birkaç sayfada ispatladı [@parkpham2024].

@sec:kkc-opening ve @sec:kkc-expectation, $p_c(\mathcal{F})$ kritik olasılığını ve $q(\mathcal{F})$ beklenen değer eşiğini tanımlar; $q(\mathcal{F}) \le p_c(\mathcal{F})$'dir. @sec:kkc-conjecture sanıyı ve kesirli biçimini ifade eder. @sec:kkc-park-pham, $\ell(\mathcal{F})$ bir minimal elemanın en büyük büyüklüğü olmak üzere, $p_c(\mathcal{F}) \le 16 \, q(\mathcal{F}) \big( \lfloor \log_2 \ell(\mathcal{F}) \rfloor + 1 \big)$ olduğunu ispatlar. @sec:kkc-consequences Hamilton döngülerinin, hiperçizgelerdeki mükemmel eşlemelerin ve kapsayan ağaçların eşiklerini sabit bir çarpan farkıyla türetir. @sec:kkc-sunflowers, yeni sınırları aynı fikri kullanan ayçiçeklerini ele alır; @sec:kkc-open da hâlâ açık olanları listeler.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- küçük bir yukarı kümenin $\mu_p(\mathcal{F})$'sini ve kritik olasılığını hesaplamak ve beklenen değer eşiğini örtülerinden bulmak;
- $q(\mathcal{F}) \le q_f(\mathcal{F}) \le p_c(\mathcal{F})$ olduğunu ispatlamak ve $q(\mathcal{F})$'yi yayılmış bir ölçüyle üstten sınırlamak;
- Park ve Pham teoremini, parçalar için sayma lemmasıyla ve açık sabitlerle ispatlamak;
- Hamilton döngülerinin, düzgün hiperçizgelerdeki mükemmel eşlemelerin ve derecesi sınırlı kapsayan ağaçların eşikleri için üst sınırlar türetmek;
- ayçiçekleri üzerine Erdős ve Rado sınırını ispatlamak ve ayçiçekleri ile yayılmış aileler arasındaki bağlantıyı açıklamak;
- ispatın her adımını küçük aileler üzerinde bir programla kontrol etmek.

## Ön koşullar

F1'den: [[power-set|kuvvet kümesi]] (@def:power-set). P1'den: birleşim sınırı (@thm:union-bound) ve Markov eşitsizliği (@thm:markov-inequality). D1'den: [[perfect-matching|mükemmel eşlemeler]] (@def:perfect-matching), [[hamiltonian-cycle|Hamilton döngüleri]] (@def:hamiltonian-cycle), [[spanning-tree|kapsayan ağaçlar]] (@def:spanning-tree) ve kupon toplayıcı (@prop:coupon-collector). Bölüm 1'den: [[uniform-hypergraph|düzgün hiperçizgeler]] (@def:fmm-hypergraph). Bölüm 4'ten: $G(n, p)$ [[binomial-random-graph|rastgele çizgesi]] (@def:gnp-model), [[monotone-graph-property|artan özellikler]] (@def:gnp-monotone, @prop:gnp-monotone-coupling), [[threshold-function|eşik fonksiyonları]] (@def:gnp-threshold) ve Bollobás ve Thomason teoremi (@thm:gnp-bollobas-thomason). Bölüm 8'den: [[up-set|yukarı kümeler]] (@def:corr-up-set) ve $\mu_p$ çarpım ölçüsü (@eq:corr-product).
