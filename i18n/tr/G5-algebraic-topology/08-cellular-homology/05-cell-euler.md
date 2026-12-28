---
title: "Euler karakteristiği"
source: content/G5-algebraic-topology/08-cellular-homology/05-cell-euler.md
source_hash: "174b16a6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Yirmiyüzlü ile iki hücreli küre, @sec:cell-examples kısmında aynı $2$ sayısını verdi. Hücresel homoloji bunun nedenini açıklar ve küre üzerindeki başka hiçbir hücre yapısının başka bir sayı veremeyeceğini gösterir.

::: definition def:cell-euler (Bir CW kompleksinin Euler karakteristiği)
$X$, $k$ boyutlu $c_k$ hücresi olan sonlu bir CW kompleksi olsun. $X$ için **CW kompleksinin Euler karakteristiği** (Euler characteristic of a CW complex) şu tam sayıdır:
$$ \chi(X) = \sum_{k \ge 0} (-1)^k c_k = c_0 - c_1 + c_2 - \cdots . $$
:::

::: lean def:cell-euler
:::

Tanımlandığı biçimiyle $\chi(X)$ hücrelere bağlıdır. Sıradaki teorem onun yalnızca $X$'in homolojisine, dolayısıyla yalnızca homotopi tipine bağlı olduğunu gösterir. Bu, G3, Kısım 10.4'ün vaadidir; orada üçgenlenmiş bir yüzeyin $V - E + F$ sayısının bütün üçgenlemeler için aynı olduğu, eğrilikle ve yalnızca pürüzsüz yüzeyler için gösterilmişti.

::: theorem thm:cell-euler-invariance (Euler karakteristiği bir homotopi değişmezidir) {lean="none: the proof needs cellular homology, which Mathlib does not have"}
$X$ sonlu bir CW kompleksi olsun. O zaman
$$ \chi(X) = \sum_{k \ge 0} (-1)^k b_k(X) , $$ {#eq:cell-euler-betti}
burada $b_k(X)$, @def:shom-betti tanımındaki Betti sayısıdır. Demek ki aynı homotopi tipindeki iki sonlu CW kompleksinin, hücreleri ne olursa olsun, Euler karakteristikleri aynıdır.
:::

::: proof
$N$, $X$'in boyutu ve $D_k$, $d_k$'nin hücrelerin tabanındaki, $c_{k-1}$ satırlı ve $c_k$ sütunlu tam sayı matrisi olsun. $D_k$'yi, rankı $r_k$ ve sıfırlığı $z_k = \dim \ker D_k$ olan bir $\mathbb{Q}^{c_k} \to \mathbb{Q}^{c_{k-1}}$ doğrusal dönüşümü olarak görün. $r_0 = r_{N+1} = 0$ alın. Rank-sıfırlık teoremi gereğince her $k$ için $c_k = z_k + r_k$'dir.

Smith normal biçimine tersinir satır ve sütun işlemleriyle ulaşıldığından, $r_k$ rankı $D_k$'nin değişmez çarpanlarının da sayısıdır. Demek ki @thm:shom-snf-homology ve @thm:cell-cellular-singular $b_k(X) = c_k - r_k - r_{k+1} = z_k - r_{k+1}$ verir. O hâlde
$$ \sum_k (-1)^k c_k = \sum_k (-1)^k (b_k + r_{k+1} + r_k) = \sum_k (-1)^k b_k + \sum_k (-1)^k (r_k + r_{k+1}) . $$
Son toplamda $1 \le k \le N$ olan her $r_k$ iki kez, $(-1)^k$ ve $(-1)^{k-1}$ işaretleriyle geçer, dolayısıyla toplam $0$'dır. Homotopi denk uzayların homolojileri izomorftur (@thm:shom-homotopy-invariance), dolayısıyla @eq:cell-euler-betti eşitliğinin sağ tarafı yalnızca homotopi tipine bağlıdır.
:::

Aynı hesap, herhangi bir sonlu serbest zincir kompleksi için @prop:shom-euler önermesidir. Bir cisim üzerinde, $0 \to \ker D_k \to \mathbb{Q}^{c_k} \to \operatorname{im} D_k \to 0$ tam dizilerine uygulanan @exr:quo-alternating-proof ifadesidir. $c_k = z_k + r_k$ adımı, @exr:cell-lean-rank-nullity alıştırmasının Lean'de kontrol ettiği adımdır.

::: algorithm alg:cell-euler (İki yoldan Euler karakteristiği)
1. girdi: sonlu bir CW kompleksinin $c_0, \ldots, c_N$ hücre sayıları ve $D_1, \ldots, D_N$ sınır matrisleri
2. $\chi_1 = \sum_k (-1)^k c_k$ olsun
3. $b_k$ Betti sayılarını @alg:shom-homology ile bulun ve $\chi_2 = \sum_k (-1)^k b_k$ olsun
4. $\chi_1$ ve $\chi_2$'yi döndürün; @thm:cell-euler-invariance gereğince eşittirler
:::

`cellular` paketinin `EulerCells` ve `EulerBetti` fonksiyonları $\chi_1$ ve $\chi_2$'yi hesaplar. $\mathbb{R}P^n$ için hücreler $1 - 1 + 1 - \cdots \pm 1$ verir; bu, $n$ çift iken $1$, $n$ tek iken $0$'dır. @prop:cell-rpn önermesinin Betti sayıları aynısını verir: $b_0 = 1$ ve $n$ tek iken $b_n = 1$'dir. $\mathbb{C}P^n$ için ikisi de $n + 1$ verir. @prop:cell-surfaces önermesinin yüzeyleri $\chi(S^2) = 2$, $\chi(M_g) = 1 - 2 g + 1 = 2 - 2 g$ ve $\chi(N_h) = 2 - h$ verir. $n \ge 1$ için $T^n$ simidi $\sum_k (-1)^k \binom{n}{k} = 0$ verir.

## Çokyüzlüler

$\mathbb{R}^3$'te dışbükey bir $P$ çokyüzlüsünün $V$ köşesi, $E$ ayrıtı ve $F$ yüzü vardır. $P$'nin içinde bir $o$ noktası seçin. Dışbükeylik gereğince $o$'dan çıkan her ışın $\partial P$ sınırıyla tek bir noktada kesişir ve bu, $\partial P$'den $o$ merkezli birim küre üzerine bir homeomorfizma verir. Köşeler, açık ayrıtlar ve açık yüzler, $\partial P$ üzerindeki bir CW yapısının hücreleridir. Her yüz bir dışbükey çokgen, yani sınırı bir ayrıtlar çevrimi olan bir kapalı disktir.

::: corollary cor:cell-euler-polyhedra (Euler formülü) {lean="none: the proof needs the invariance of the Euler characteristic, which this library has not stated yet"}
$V$ köşesi, $E$ ayrıtı ve $F$ yüzü olan bir dışbükey çokyüzlü için $V - E + F = 2$'dir.
:::

::: proof
$\partial P$'nin hücreleri $\chi(\partial P) = V - E + F$ verir. @thm:cell-euler-invariance gereğince bu, $S^2$ üzerindeki bir noktalı ve bir $2$-hücreli yapının $\chi$'sine eşittir ve o da $1 + 1 = 2$'dir.
:::

@fig:cell-polyhedra beş Platon cismini listeler. Bunlar için $(V, E, F)$ sırasıyla $(4, 6, 4)$, $(8, 12, 6)$, $(6, 12, 8)$, $(20, 30, 12)$ ve $(12, 30, 20)$'dir ve her biri $2$ verir. Euler, formülü 1758'de bütün dışbükey çokyüzlüler için ifade etti. Dışbükeylik yalnızca $S^2$ ile olan homeomorfizma aracılığıyla önem taşır. Kare kesitli borulardan yapılmış bir resim çerçevesi gibi çokyüzlü bir simit için $V - E + F = 0 = \chi(T^2)$'dir.

::: figure fig:cell-polyhedra {fig=g5-cell-polyhedra width=1}
Köşe, ayrıt ve yüz sayılarıyla beş Platon cismi. Dörtyüzlü $4 - 6 + 4$, küp $8 - 12 + 6$, sekizyüzlü $6 - 12 + 8$, onikiyüzlü $20 - 30 + 12$, yirmiyüzlü $12 - 30 + 20$. Her alterne toplam $2$'dir, yani kürenin Euler karakteristiğidir.
:::

Aynı argüman her boyutta işler. $d$ boyutlu dışbükey bir politopun sınırı $S^{d-1}$'e homeomorftur ve boyutu $k < d$ olan yüzleri hücrelerdir. $k$ boyutlu $f_k$ yüzü varsa
$$ f_0 - f_1 + f_2 - \cdots + (-1)^{d-1} f_{d-1} = \chi(S^{d-1}) = 1 + (-1)^{d-1} . $$ {#eq:cell-euler-poincare}
$4$-küpün sınırında $16$ köşe, $32$ ayrıt, $24$ kare ve $8$ küp vardır ve $16 - 32 + 24 - 8 = 0$'dır. Poincaré @eq:cell-euler-betti formülünü kendi kompleksleri için ispatladı [@poincare1895; @poincare1899b] ve @eq:cell-euler-poincare onun ilk uygulamaları arasındaydı. @exr:cell-compute-polytopes onu daha çok örnekte kontrol eder.

## Örtüler

Sonlu bir kompleksin $k$ yapraklı bir örtüsü her hücreyi $k$ kez yükseltir. Demek ki her $c_n$ sayısını $k$ ile çarpar.

::: proposition prop:cell-covering-euler (Bir örtünün Euler karakteristiği) {lean="none: this library has not stated it yet"}
$X$ bağlantılı ve sonlu bir CW kompleksi olsun ve $p \colon \tilde{X} \to X$, $1 \le k < \infty$ olmak üzere $k$ yapraklı bir örtü dönüşümü olsun. O zaman $\tilde{X}$, $c_n$ $X$'in $n$-hücrelerinin sayısı olmak üzere, $n$ boyutlu $k c_n$ hücresi olan sonlu bir CW kompleksidir. Demek ki $\chi(\tilde{X}) = k \, \chi(X)$'tir.
:::

::: proof
$\Phi_\alpha \colon D^n \to X$ bir karakteristik dönüşüm olsun. $D^n$ diski basit bağlantılı ve yerel yol bağlantılıdır. Demek ki $\Phi_\alpha(0)$ üzerindeki $k$ tane $\tilde{x}$ noktasının her biri için, $\Phi_\alpha$'nın $\tilde{\Phi}(0) = \tilde{x}$ olan tek bir $\tilde{\Phi}$ yükseltmesi vardır (@cor:covr-simply-connected-lift). Bu yükseltmelerden, bir noktada aynı değeri alan ikisi, @thm:covr-lifting-criterion teoremindeki teklik gereğince eşittir, dolayısıyla açık diskin bunlar altındaki görüntüleri ayrıktır. $e_\alpha$ açık hücresi üzerindeki her $\tilde{y}$ noktası bu görüntülerden birindedir. Gerçekten $p(\tilde{y}) = \Phi_\alpha(u)$ ise $\tilde{\Phi}(u) = \tilde{y}$ olan yükseltme, $k$ yükseltmeden biridir. $\Phi_\alpha$ açık disk üzerinde birebir olduğundan her yükseltme de orada birebirdir.

Demek ki $\tilde{X}$, $k c_n$ tane $\tilde{\Phi}(\operatorname{int} D^n)$ açık hücresinin ayrık birleşimidir. $\tilde{X}^n = p^{-1}(X^n)$ alın. $\Phi_\alpha$, $S^{n-1}$'i $X^{n-1}$'in içine gönderdiğinden her yükseltme onu $\tilde{X}^{n-1}$'in içine gönderir. $X$ uzayı kompakt ve Hausdorff'tur (@prop:cw-finite-hausdorff). Bir Hausdorff uzayının bir örtü uzayı Hausdorff'tur ve $\tilde{X}^n$, $m \le n$ olan kompakt $\tilde{\Phi}(D^m)$ görüntülerinin sonlu bir birleşimidir. Demek ki @lem:cw-recognize, $\tilde{X}^n$'nin $\tilde{X}^{n-1}$'den, yükseltilmiş hücrelerin $S^{n-1}$'e kısıtlamaları boyunca yapıştırılmasıyla elde edildiğini gösterir. Kompleks sonludur, dolayısıyla @def:cw-complex tanımının 3. koşulu sağlanır. Hücrelerin sayımı $\chi(\tilde{X}) = \sum_n (-1)^n k c_n = k \, \chi(X)$ verir.
:::

@fig:cell-covering bir $M_3 \to M_2$ çift örtüsünü gösterir. $M_3$'ü uzaya, orta deliğinden geçen ve yüzeyle hiçbir noktada kesişmeyen bir eksen etrafındaki $\pi$ açılı bir $\rho$ dönmesiyle birlikte yerleştirin. Yörünge uzayı $M_2$'dir. Örtü, $M_2$'nin $-2$ olan Euler karakteristiğini $2$ ile çarpar ve $-4 = \chi(M_3)$ elde edilir. Genel olarak bir $M_{\tilde{g}} \to M_g$ örtüsü için $\chi(\tilde{X}) = k \chi(X)$, $2 - 2 \tilde{g} = k (2 - 2 g)$ olmasını zorunlu kılar. Demek ki $\tilde{g} = k (g - 1) + 1$'dir ve bir $M_{\tilde{g}}$ yüzeyi simidi yalnızca $\tilde{g} = 1$ iken örter. $2 = k \chi(X)$, $k \le 2$ olmasını zorunlu kıldığından küre, kendisinden ve $N_1 = \mathbb{R}P^2$'den başka hiçbir $M_g$ ya da $N_h$ yüzeyini örtmez.

::: figure fig:cell-covering {fig=g5-cell-covering width=0.9}
Cinsi $2$ olan $M_2$ yüzeyinin, cinsi $3$ olan $M_3$ yüzeyiyle bir çift örtüsü. $M_3$'ün orta deliğinden geçen düşey eksen etrafındaki $\pi$ açılı dönmenin yüzey üzerinde sabit noktası yoktur. Dıştaki iki kulpun yerlerini değiştirir ve orta kulpu kendisine gönderir. $M_2$'nin her hücresinin iki yükseltmesi vardır ve $\chi(M_3) = -4 = 2 \chi(M_2)$'dir.
:::

Önerme, bir serbest grubun bir alt grubunun rankını bir kez daha verir. $X$, bir köşesi ve $n$ ayrıtı olan $n$ çemberlik buket olsun; dolayısıyla $\chi(X) = 1 - n$ ve $\pi_1(X) = F_n$'dir. İndeksi $k$ olan bir $H$ alt grubu, $k$ yapraklı bağlantılı bir $\tilde{X} \to X$ örtüsüne karşılık gelir (@thm:covr-classification, @prop:covr-sheets). Örtü uzayı bağlantılı bir çizge, yani Schreier çizgesidir (@prop:covr-schreier). @prop:cw-graph-bouquet gereğince $1 - \chi(\tilde{X})$ çemberlik bir buketin homotopi tipine sahiptir: çemberler, $c_0 - 1$ ayrıtı olan bir maksimal ağacın dışındaki ayrıtlardır. Demek ki $H \cong \pi_1(\tilde{X})$ serbesttir ve rankı
$$ 1 - \chi(\tilde{X}) = 1 - k (1 - n) = k (n - 1) + 1 , $$
sayısıdır; bu, @prop:pres-schreier-index formülüdür. $n = 2$ ve $k = 2$ için rank $3$'tür: $F_2$'nin indeksi $2$ olan bir alt grubu üç eleman üzerinde serbesttir.

::: check chk:cell-euler
1. $S^1 \times S^1 \times S^2$'nin $\chi$'sini hücrelerden ve Betti sayılarından bulun.
2. Bir futbol topu, her köşede üç yüz olacak biçimde, beşgenlerden ve altıgenlerden dikilir. $V - E + F = 2$ eşitliğini kullanarak $12$ beşgeni olduğunu gösterin.
3. $N_2$ Klein şişesi $\mathbb{R}P^2$'yi örtebilir mi? $N_3$, $N_2$'yi örtebilir mi?
:::
