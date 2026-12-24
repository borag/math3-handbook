---
title: Erdős-Stone-Simonovits teoremi
source: content/D7-extremal-combinatorics/02-erdos-stone-simonovits/index.md
source_hash: "c21cdabb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$n$ köşeli bir çizge, sekizyüzlü içermiyorsa en çok kaç ayrıta sahip olabilir? Sekizyüzlü, $K_{2,2,2}$ çizgesidir. 6 köşesi, 12 ayrıtı ve 8 üçgeni vardır. Bir çizgenin $n^2/4$ sayısından fazla ayrıtı olduğu anda bir üçgen ortaya çıkar. @fig:esst-opening sekizyüzlüyü ve 6 köşeli, sekizyüzlü içermeyen en büyük çizgeyi gösteriyor.

::: figure fig:esst-opening {fig=d7-esst-opening width=1}
(a) 12 ayrıtlı sekizyüzlü $K_{2,2,2}$. Kesikli üç çizgi aynı parçanın ikilileridir ve bunlar ayrıt değildir. (b) 6 köşeli, 13 ayrıtlı ve sekizyüzlü içermeyen bir çizge. Kesikli iki çizgi, çizgenin eksik olan yegâne ayrıtlarıdır ve bir köşede buluşurlar.
:::

Büyük $n$ için cevap şaşırtıcıdır: sekizyüzlü, üçgenin gerektirdiğinden yalnızca $o(n^2)$ fazla ayrıt gerektirir. Aynısı, ne kadar büyük olursa olsun, kromatik sayısı 3 olan her çizge için doğrudur. Bunun nedeni şudur: üçgen için olan sınırın $\varepsilon n^2$ ayrıt üstünde olan bir çizgede bir üçgen değil, bütün üçlülerin pozitif bir oranı kadar üçgen vardır. Üçlülerin böyle yoğun bir kümesi, üç sınıfa ayrılabilen her örüntüyü içerir.

Bu bölüm bunu kesin biçimde ifade eder ve baştan itibaren hiperçizgelerle çalışır. D3'ün ispatsız ifade ettiği Erdős ve Stone teoremi, böylece Turán teoreminin kısa bir sonucu olur. Hiperçizgeler için aynı araçlar ilk bilgileri verir ve ilk çözülmemiş problem yalnızca dört köşeyle karşımıza çıkar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir hiperçizgenin Turán yoğunluğunu tanımlamak ve onu küçük bir durumdan ortalama alarak sınırlamak;
- Turán yoğunluğunun üstündeki bir yoğunluğun, olası bütün kopyaların pozitif bir oranını verdiğini ispatlamak;
- Erdős'ün tam $k$-parçalı hiperçizgeler hakkındaki teoremini ispatlamak ve bir hiperçizgenin şişirilmesinin, hiperçizgenin kendisiyle aynı Turán yoğunluğuna sahip olduğunu çıkarmak;
- Erdős-Stone teoremini, parçaların büyüklüğü $c \log n$ olduğunda da ispatlamak ve bu büyüklüğün doğru mertebede olduğunu göstermek;
- $\operatorname{ex}(n, K_{2,2,2})$ sayısının ikinci terimini alttan bulmak;
- $5/9 \le \pi(K_4^{(3)}) \le 2/3$ olduğunu ispatlamak ve her ayrıtında 3 köşe olan hiperçizgeler için neyin bilindiğini, neyin çözülmemiş olduğunu söylemek.

## Ön koşullar

D3 Bölüm 8'den [[extremal-number|ekstremal sayı]] (@def:tur-extremal-number), [[turan-graph|Turán çizgesi]] $T_r(n)$ ve onun ayrıt sayısı $t_r(n)$ (@prop:tur-edge-count) gerekir. Ayrıca Turán teoremi (@thm:tur-turan), Kővári, Sós ve Turán'ın sınırı (@thm:tur-kst) ve bir çizgenin [[turan-density|Turán yoğunluğu]] (@def:tur-turan-density) gerekir. D4 Bölüm 1'den [[uniform-hypergraph|düzgün hiperçizgeler]] (@def:fmm-hypergraph) ve birinci moment yöntemi gerekir. D4 Bölüm 4'ten [[binomial-random-graph|binom rastgele çizge]] $G(n, p)$ (@def:gnp-model) gerekir. Jensen eşitsizliği (@thm:jensen) ile Markov ve Chebyshev eşitsizlikleri (@thm:markov-inequality ve @thm:chebyshev-inequality) P1'den gelir. Bu cildin Bölüm 1'i ispatlar için gerekli değildir ama aynı türden bir soruyu klikler için cevaplar.
