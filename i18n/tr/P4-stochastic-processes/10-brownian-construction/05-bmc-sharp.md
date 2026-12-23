---
title: "1/2 üssü keskindir"
source: content/P4-stochastic-processes/10-brownian-construction/05-bmc-sharp.md
source_hash: "ceba9574"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Artımların momentleri $\frac12$ ya da daha büyük bir mertebe veremez. Bu, yöntemin bir zayıflığı değildir. P3'ün karesel değişimi, ne kadar kısa olursa olsun her aralık üzerinde, $\frac12$'nin üstündeki mertebeleri yasaklar.

::: proposition prop:bmc-not-holder (1/2'nin üstünde hiçbir mertebe yoktur) {lean="none: the proof needs the sums of squared increments and a Borel-Cantelli argument, a long proof that is not in Lean yet"}
$B$ bir Brown hareketi olsun. Hemen hemen kesin olarak, $B$'nin yolunun $[a, b]$ üzerinde $\gamma$ mertebesinden Hölder sürekli olduğu hiçbir $0 \le a < b$ koşullu $[a, b]$ aralığı ve hiçbir $\gamma > \frac12$ yoktur.
:::

::: proof
$0 \le a < b$ rasyonel sayılarını sabitleyin ve şunu koyun:
$$ Q_n = \sum_{k=1}^{2^n} \big(B_{t_k} - B_{t_{k-1}}\big)^2 , \qquad t_k = a + k (b - a) 2^{-n} . $$
$W_t = B_{a+t} - B_a$ süreci bir Brown hareketidir (@thm:brown-invariance). $Q_n$'ler onun $[0, b - a]$ üzerinde, inceliği $(b - a) 2^{-n}$ olan bölüntüler boyunca kareler toplamlarıdır ve bu inceliklerin toplamı sonludur. Dolayısıyla hemen hemen kesin olarak $Q_n \to b - a$'dır (@thm:brown-quadratic-variation). $\Omega_{a,b}$, üzerinde bunun geçerli olduğu, olasılığı $1$ olan bir olay olsun ve $\Omega_0$, $\Omega_{a,b}$'lerin bütün rasyonel ikililer üzerinden kesişimi olsun. İkililer sayılabilir olduğundan bunun olasılığı $1$'dir.

$\omega \in \Omega_0$ olsun ve yolun bir $[a', b']$ aralığı üzerinde, $L$ sabitiyle, $\gamma > \frac12$ mertebesinden Hölder sürekli olduğunu varsayın. $[a', b']$'de rasyonel $a < b$ seçin. O zaman
$$ Q_n \le 2^n \, L^2 \big((b - a) 2^{-n}\big)^{2\gamma} = L^2 (b - a)^{2\gamma} \, 2^{-n (2\gamma - 1)} \to 0 . $$
Ama $Q_n \to b - a > 0$'dır; bu bir çelişkidir.
:::

$\Omega_0$ olayı aralıktan, mertebeden ve sabitten önce sabitlendi. Bu önemlidir: sayılamaz sayıda aralık vardır ve bunların her biri için ayrı bir sıfır ölçülü küme hiçbir şey ispatlamazdı.

@fig:bmc-quadratic içindeki resim iki etkiyi gösterir. Her bir kare $0$'a yakınsadığı hâlde kareler toplamları aralığın uzunluğunun yakınında oturur. $\gamma > \frac12$ mertebesinden bir yol onları $0$'a çekerdi.

::: figure fig:bmc-quadratic {fig=p4-bmc-quadratic width=1.0 panels=2}
Dyadik ızgaralarda adımların karelerinin toplamları. (a) $2^{16}$ adımlı, simüle edilmiş beş yol için $[0, 1]$ üzerindeki $Q_n$ toplamları, $n$'ye göre, $1$'den $5$'e kadar olan numpy tohumlarıyla. $n = 16$'da beşi de $0.991$ ile $0.999$ arasındadır. (b) $1$ tohumunun yolu için $[0, t]$ üzerindeki toplamlar, $t$'nin fonksiyonları olarak, $n = 4$ ve $n = 12$ olan ızgaralarda. Kesikli çizgi $t$'dir.
:::

::: example ex:bmc-orders (Kareler toplamının görmediği)
$X_t = \int_0^t B_s \, ds$ olsun. Yollarının sürekli $B$ türevi vardır, dolayısıyla her $[0, T]$ üzerinde Lipschitz'tirler. Aynı nedenle karesel değişimleri $0$'dır. Demek ki kareler toplamı $B$ ile daha pürüzsüz olan $X$ süreci arasındaki farkı görür, ama $X$'i bir sabitten ayırt etmez.
:::

$\frac12$ mertebesinin kendisinde ne olur? @fig:bmc-holder içinde $\gamma = 0.5$ için oran hâlâ büyür. $n$ düzeyindeki $2^n$ bağımsız adımın en büyüğünün büyüklüğü yaklaşık $2^{-n/2} \sqrt{2 n \ln 2}$'dir, dolayısıyla $2^{n/2} M_n$, $\sqrt{n}$ gibi büyür. Sıradaki sonuç bunu bir ispata çevirir.

::: proposition prop:bmc-half (1/2 mertebesi de geçerli değildir) {lean="none: the proof needs a block argument on dyadic increments, a long argument that is not in Lean yet"}
Hemen hemen kesin olarak $B$'nin yolu, uzunluğu pozitif olan hiçbir aralık üzerinde $\frac12$ mertebesinden Hölder sürekli değildir.
:::

::: proof
Yukarıdaki gibi, uçları rasyonel olan tek bir $[a, b]$ aralığı yeter ve @thm:brown-invariance teoremindeki kaydırma ve ölçekleme gereğince $[0, 1]$'i alırız. $L > 0$ olsun. $0 \le k < 2^n$ olmak üzere $Z_{n,k} = 2^{n/2} (B_{(k+1) 2^{-n}} - B_{k 2^{-n}})$ değişkenleri bağımsızdır ve dağılımları $N(0, 1)$'dir. $q = \mathbb{P}(\lvert Z_{n,k} \rvert \le L) < 1$ koyun. Yol, $L$ sabitiyle $\frac12$ mertebesinden Hölder sürekliyse bütün $n$ ve $k$ için $\lvert Z_{n,k} \rvert \le L$'dir. Her bir $n$ için bunun olasılığı en çok $q^{2^n}$'dir ve bu $0$'a yakınsar. Dolayısıyla olasılığı $0$'dır ve $L = 1, 2, \ldots$ üzerinden birleşim sıfır ölçülü bir kümedir.
:::

İki sonuç da bir bütün olarak alınan aralıklar hakkındadır ve tek bir an hakkında hiçbir şey söylemez. Bölüm 11 en büyük adımın kesin büyüklüğünü bulur ve @exr:bmc-paley1933, yolun hiçbir anda $\frac12$'nin üstünde bir mertebeden olmadığını gösterir.

::: check chk:bmc-sharp
1. Bir yol $[0, 1]$ üzerinde $\frac34$ mertebesinden Hölder süreklidir. $D_n$ ızgarasındaki adımlarının karelerinin toplamını sınırlayın.
2. @prop:bmc-not-holder önermesinden, hemen hemen hiçbir yolun bir aralık üzerinde sürekli türevlenebilir olmadığı neden çıkar?
3. @prop:bmc-half ispatında adımların bağımsızlığı nerede kullanılır?
:::
