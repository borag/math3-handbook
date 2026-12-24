---
title: t ortak elemanlı aileler
source: content/D7-extremal-combinatorics/07-sunflowers/05-sunf-delta-systems.md
source_hash: "d148a6de"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Ayçiçeklerinin yerine çekirdeklerini koymak

Ayçiçekleri aynı zamanda bir araçtır. Bir ailede çok sayıda taç yaprağı olan bir ayçiçeği varsa, küçük bir küme taç yapraklarının hepsiyle birden kesişemez. Bu yüzden küçük küme çekirdeği görür ve bütün taç yapraklarının yerine çekirdeği koyabiliriz.

::: lemma lem:sunf-kernel (Küçük bir küme bir taç yaprağını ıskalar)
$B_1, \dots, B_s$, $s \ge 2$ taç yaprağı olan ve çekirdeği $K$ olan bir ayçiçeği olsun; $C$ de $s$'den az noktası olan bir küme olsun. O zaman en az bir $i$ için $C \cap B_i = C \cap K$ olur.
:::

::: proof
$B_i \setminus K$ taç yaprakları ikişer ikişer ayrıktır, bu yüzden $C$'nin her noktası bunların en çok birinde bulunur. $\lvert C \rvert < s$ olduğundan, $C$'nin hiçbir noktasını içermeyen bir taç yaprağı vardır.
:::

Bir ailenin herhangi iki üyesinin en az $t$ ortak noktası varsa bu aileye *$t$-kesişen* denir. $[n]$ içindeki $k$-kümelerden oluşan en büyük $t$-kesişen aileleri arıyoruz. Bir aday *yıldız*dır: $t$ noktalı sabit bir kümeyi içeren bütün $k$-kümeler. Yıldızın $\binom{n-t}{k-t}$ üyesi vardır. Büyük $n$ için bundan daha büyüğü yoktur. Teoremde $n$ en az şu açık sayı kadardır:
$$ n_0(k, t) = t + 1 + (k - t) \, S , \qquad S = \sum_{j=t+1}^{k} j! \, k^j . $$ {#eq:sunf-n-zero}

::: theorem thm:sunf-t-intersecting (Herhangi iki üyenin t ortak noktası var)
$1 \le t \le k$ ve $n \ge n_0(k, t)$ olsun. $\mathcal{F}$, $[n]$ içindeki $k$-kümelerden oluşan $t$-kesişen bir aile olsun. O zaman şu geçerlidir:
$$ \lvert \mathcal{F} \rvert \le \binom{n - t}{k - t} , $$
ve eşitlik yalnızca $\mathcal{F}$, $[n]$ içindeki $k$-kümelerden $t$ noktalı sabit bir kümeyi içerenlerin tümünün ailesi ise sağlanır.
:::

::: proof
Plan: $\mathcal{F}$'yi, üreten kümelerden oluşan küçük bir $\mathcal{B}$ ailesiyle betimleyin. $\mathcal{B}$'de $k + 1$ taç yaprağı olan bir ayçiçeği bulunduğu sürece taç yapraklarının yerine çekirdeği koyun. Sonunda $\mathcal{B}$, $k$ cinsinden sınırlı olur ve $\mathcal{F}$'nin, $\mathcal{B}$'deki bir kümeyi içeren üyelerini sayarız.

$\mathcal{F}$'nin boş olmadığını varsayabiliriz. En çok $k$ noktalı kümelerden oluşan bir $\mathcal{B}$ ailesine, şu koşullar sağlanıyorsa *taban* diyelim:

- $\mathcal{F}$'nin her üyesi $\mathcal{B}$'nin bir üyesini içerir ve
- bütün $B, B' \in \mathcal{B}$ için $\lvert B \cap B' \rvert \ge t$ olur; burada $B = B'$ olabilir.

İkinci koşul, $B = B'$ için, bir tabanın her üyesinin en az $t$ noktası olduğunu söyler. $k \ge t$ olduğundan $\mathcal{F}$ ailesi bir tabandır.

*Adım 1, yerine koyma.* Bir $\mathcal{B}$ tabanı, çekirdeği $K$ olan bir $B_1, \dots, B_{k+1}$ ayçiçeğini içersin. Bu $k + 1$ kümeyi $\mathcal{B}$'den çıkarın ve $K$'yi ekleyin. Yeni aile de bir tabandır. $\mathcal{F}$'nin $B_i$'yi içeren bir üyesi $K$'yi de içerir. $\lvert K \rvert = \lvert B_1 \cap B_2 \rvert \ge t$ olur. $C$ başka bir üye olsun. $C$'nin en çok $k$ noktası vardır, bu yüzden en az bir $i$ için $C \cap K = C \cap B_i$ olur; bu, @lem:sunf-kernel gereğincedir. Dolayısıyla $\lvert C \cap K \rvert \ge t$ olur.

Yeni tabanın daha az üyesi vardır, çünkü $k + 1 \ge 2$ kümenin yerine en çok bir küme konur. Böylece sonlu sayıda adımdan sonra, $k + 1$ taç yaprağı olan bir ayçiçeği içermeyen bir $\mathcal{B}$ tabanına ulaşırız. @thm:kkc-erdos-rado gereğince, $r = k + 1$ alınırsa, bu tabanın her $j$ için $j$ büyüklüğünde en çok $j! \, k^j$ üyesi vardır.

*Adım 2, $t$ noktalı bir taban kümesi.* Bir $D \in \mathcal{B}$ kümesinin $t$ noktası olduğunu varsayalım. Her $B \in \mathcal{B}$ için $\lvert B \cap D \rvert \ge t$ sağlanır, bu yüzden $D \subseteq B$ olur. O zaman $\mathcal{F}$'nin her üyesi $D$'yi içerir. Böylece $\mathcal{F}$, $D$'nin yıldızının bir parçasıdır ve teorem geçerlidir; eşitlik yalnızca yıldızın tamamı için sağlanır.

*Adım 3, bütün taban kümeleri daha büyük.* Şimdi $\mathcal{B}$'nin her üyesinin en az $t + 1$ noktası olsun. O zaman $k > t$ olur, çünkü $\mathcal{B}$ boş değildir. $j$ noktalı bir küme, $[n]$ içindeki $k$-kümelerin $\binom{n-j}{k-j}$ tanesinin içinde bulunur. Bu sayı $j$ ile artmaz, çünkü $\binom{n-j-1}{k-j-1} = \frac{k-j}{n-j} \binom{n-j}{k-j}$ olur. Böylece şunu elde ederiz:
$$ \lvert \mathcal{F} \rvert \le \sum_{j=t+1}^{k} j! \, k^j \binom{n-j}{k-j} \le S \binom{n-t-1}{k-t-1} = \frac{(k-t) \, S}{n - t} \binom{n-t}{k-t} . $$
@eq:sunf-n-zero gereğince $n - t > (k-t) S$ olur. Dolayısıyla $\lvert \mathcal{F} \rvert < \binom{n-t}{k-t}$ olur.
:::

Ayçiçeklerine delta sistemleri de dendiği için, ayçiçeklerinin yerine çekirdeklerini koymaya **delta sistemi yöntemi** (delta-system method) denir. Bu yöntem, büyük bir temel küme üzerindeki bir aileyi, büyüklüğü yalnızca $k$'ye bağlı olan bir tabana dönüştürür. @fig:sunf-kernel sondaki iki durumu gösteriyor.

::: figure fig:sunf-kernel {fig=d7-sunf-kernel width=1}
$k = 3$ ve $t = 1$ için ispatın sonu. (a) Taban $\{1\}$ kümesini içerir ve $\mathcal{F}$'nin bütün üyeleri 1 noktasından geçer. Bunlardan yaklaşık $\frac{n^2}{2}$ tane olabilir. (b) Taban $12$, $13$, $23$ kümelerinden oluşur. Her üye bu ikililerden birini ve bir nokta daha içerir, bu yüzden bunlardan en çok $3(n - 2)$ tane vardır.
:::

$k = t$ durumu teoremin içindedir. Farklı iki $k$-kümenin $k$ ortak noktası olamaz, bu yüzden $\mathcal{F}$'nin en çok bir üyesi vardır ve bu, $k$ noktalı bir kümenin yıldızıdır.

::: example ex:sunf-base (İki büyüklük)
$k = 3$ ve $t = 1$ olsun; $\mathcal{F}$ de $[n]$ içindeki üçlülerden, en az iki noktası $\{1, 2, 3\}$ içinde olanların tümünün ailesi olsun. Herhangi iki üye kesişir. $\{12, 13, 23\}$ ailesi bir tabandır ve $4$ taç yaprağı olan bir ayçiçeği içermez. Hiçbir nokta bütün üyelerin içinde değildir. Üye sayısı $3(n - 3) + 1$'dir. Bu sayı $n$ gibi büyür; bir noktanın yıldızının ise $\binom{n-1}{2}$ üyesi vardır ve bu sayı $\frac{n^2}{2}$ gibi büyür. $n = 10$ için sayılar 22 ve 36'dır.
:::

::: pitfall pit:sunf-petals (Neden k taç yaprağı değil de k + 1 taç yaprağı)
$k$ taç yaprağıyla yerine koyma başarısız olabilir. $k = 2$ ve $t = 1$ olsun ve $12$, $13$, $23$ tabanına bakın. $12$ ve $13$ kümeleri, iki taç yaprağı olan ve çekirdeği $\{1\}$ olan bir ayçiçeği oluşturur. Bunların yerine $\{1\}$ kümesini koyarsak yeni aile $\{1\}$ ve $\{2, 3\}$ kümelerini içerir ve bunlar ayrıktır. $C = \{2, 3\}$ kümesinin $k$ noktası vardır ve bu küme $k$ taç yaprağının her biriyle kesişir.
:::

## n ne kadar büyük olmalı?

$n_0(k, t)$ sayısı olabilecek en iyi değerden çok uzaktır. $k = 2$ ve $t = 1$ için $S = 2! \cdot 2^2 = 8$ ve $n_0 = 1 + 1 + 1 \cdot 8 = 10$ olur. Gerçekte sınır $n = 4$'ten itibaren geçerlidir. $n = 3$ için bir üçgenin üç ayrıtı fazla gelir, çünkü yıldızın yalnızca iki ayrıtı vardır. $n = 4$ için üçgenin de yıldızın da üç ayrıtı vardır, bu yüzden sınıra yalnızca yıldızların ulaşması $n = 5$'ten itibaren geçerlidir. $k = 3$ ve $t = 1$ için $S = 2! \cdot 3^2 + 3! \cdot 3^3 = 180$ ve $n_0 = 2 + 2 \cdot 180 = 362$ olur; oysa Erdős, Ko ve Rado'nun teoremi (@thm:sset-ekr) sınır için yalnızca $n \ge 6$ koşulunu gerektirir. Genel olarak @thm:sset-ahlswede-khachatrian bütün $n$ değerleri için maksimumu verir. $t < k < n$ için yıldız, ancak ve ancak $n \ge (t+1)(k-t+1)$ ise en büyüktür.

Ama yöntem, böyle kesin bir teoremin bilinmediği başka birçok koşul için de işe yarar. P. Frankl ve Z. Füredi bu yöntemi, kesişimin bir büyüklüğünün yasaklandığı aileler için kullandı.

::: theorem thm:sunf-frankl-furedi (Frankl ve Füredi, ispatsız verilmiştir)
$l \ge 0$ ve $k \ge 2l + 2$ olsun. Şu özelliği taşıyan bir $n_1(k)$ sayısı vardır. $n \ge n_1(k)$ olsun ve $\mathcal{F}$, $[n]$ içindeki $k$-kümelerden oluşan, hiçbir farklı iki üyesinin tam olarak $l$ ortak noktası olmayan bir aile olsun. O zaman $\lvert \mathcal{F} \rvert \le \binom{n-l-1}{k-l-1}$ olur [@franklfuredi1985].
:::

$l + 1$ noktalı bir kümenin yıldızı, sınırın olabilecek en iyi sınır olduğunu gösterir. Teoremdeki gibi bir ailenin iki üyesinin $l$'den az ortak noktası olabilir. Bu yüzden koşul, $(l+1)$-kesişen ailelerden çok daha fazlasına izin verir, ama büyük $n$ için maksimum aynıdır.

::: check chk:sunf-delta-systems
1. $n_0(3, 2)$ değerini hesaplayın.
2. $k = 2$, $t = 1$ olsun ve $\mathcal{F}$, $2 \le x \le 10$ olmak üzere $\{1, x\}$ ikililerinin ailesi olsun. İlk yerine koyma adımı olabilecek bir adımı betimleyin. İspat Adım 2 ile mi, yoksa Adım 3 ile mi biter?
3. @thm:sunf-t-intersecting için verilen ispat, bir tabanın üyelerinin en çok $k$ noktası olduğunu nerede kullanır?
:::
