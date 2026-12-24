---
title: "Yüksek mertebeden karıştırma"
source: content/N16-ergodic-theory/04-mixing/06-wmx-orders.md
source_hash: "f9f0101a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Szemerédi teoremi, aynı kümede bulunan $x, T^n x, T^{2n} x, \dots$ noktalarını, yani aynı anda birkaç zamanı sorar. Zayıf karıştırıcı bir sistemde böyle çarpımların ortalamalarını buluruz. Araç, bir vektör dizisinin ortalamasını farklarıyla denetler.

::: lemma lem:wmx-van-der-corput (Van der Corput)
$H$ bir Hilbert uzayı ve $(u_n)_{n \ge 0}$, $H$ içinde $\lVert u_n \rVert \le C$ olan bir dizi olsun. $h \ge 0$ için $\gamma_h$, $\big\lvert \frac1N \sum_{n<N} \langle u_{n+h}, u_n \rangle \big\rvert$'nin $N \to \infty$ iken üst limiti olsun. $L \to \infty$ iken $\frac1L \sum_{h<L} \gamma_h \to 0$ ise $N \to \infty$ iken $\big\lVert \frac1N \sum_{n<N} u_n \big\rVert \to 0$ olur.
:::

Bu, **van der Corput fark lemması**dır (van der Corput difference lemma).

::: proof
$L \ge 1$ sayısını sabit tutalım ve $v_n = \frac1L \sum_{h<L} u_{n+h}$ olsun. Ardışık $N$ tane $u_n$ teriminin bir toplamı $h$ yer kaydırılırsa en çok $2hC$ kadar değişir. Demek ki $\frac1N \sum_{n<N} u_n$ ile $\frac1N \sum_{n<N} v_n$ arasındaki fark en çok $2LC / N$'dir. Normun karesinin dışbükeyliğinden
$$ \Big\lVert \frac1N \sum_{n<N} v_n \Big\rVert^2 \le \frac1N \sum_{n<N} \lVert v_n \rVert^2 = \frac{1}{L^2} \sum_{h, h' < L} \frac1N \sum_{n<N} \langle u_{n+h}, u_{n+h'} \rangle . $$
$h \ge h'$ olsun. En çok $2 h' C^2 / N$'lik bir hata farkıyla iç ortalama $\frac1N \sum_{n<N} \langle u_{n+h-h'}, u_n \rangle$'dir ve modülünün üst limiti $\gamma_{h-h'}$'dür. $h < h'$ için karmaşık eşlenikleri alın. Her $h'$ için bir $\lvert h - h' \rvert = j$ farkı en çok iki kez ortaya çıkar, dolayısıyla
$$ \limsup_{N \to \infty} \Big\lVert \frac1N \sum_{n<N} u_n \Big\rVert^2 \le \frac{1}{L^2} \sum_{h, h' < L} \gamma_{\lvert h - h' \rvert} \le \frac{2}{L} \sum_{j<L} \gamma_j . $$ {#eq:wmx-vdc}
Sol taraf $L$'ye bağlı değildir. $L \to \infty$ olsun.
:::

::: theorem thm:wmx-multiple (Birkaç kuvvet boyunca ortalamalar)
$T$, tersinir olsun ya da olmasın, zayıf karıştırıcı olsun; $k \ge 1$ olsun ve $f_1, \dots, f_k$ sınırlı ölçülebilir fonksiyonlar olsun. O zaman $L^2(\mu)$ içinde
$$ \frac1N \sum_{n=0}^{N-1} (f_1 \circ T^n)(f_2 \circ T^{2n}) \cdots (f_k \circ T^{kn}) \to \int f_1 \, d\mu \int f_2 \, d\mu \cdots \int f_k \, d\mu . $$ {#eq:wmx-multiple}
:::

::: proof
$k$ üzerinden tümevarım kullanırız. $T$ ergodik olduğundan $k = 1$ durumu @thm:bkh-von-neumann teoremidir. $k \ge 2$ olsun.

*İndirgeme.* $a_j = \int f_j \, d\mu$ ve $g_j = f_j - a_j$ olsun. Çarpanları birbiri ardınca değiştirmek şunu verir:
$$ \prod_{j=1}^{k} f_j \circ T^{jn} - \prod_{j=1}^{k} a_j = \sum_{i=1}^{k} \Big( \prod_{j<i} a_j \Big) \, (g_i \circ T^{in}) \prod_{j>i} f_j \circ T^{jn} . $$
Sağdaki her terim aynı biçimde bir çarpımdır ve $i$ numaralı çarpanının integrali $0$'dır. Demek ki, bir $i$ için $\int f_i \, d\mu = 0$ ise @eq:wmx-multiple içindeki ortalamaların $0$'a yakınsadığını göstermek yeter.

*Farklar.* $u_n = \prod_j f_j \circ T^{jn}$ olsun. Bu fonksiyonlar $\prod_j \lVert f_j \rVert_\infty$ ile sınırlıdır. $h \ge 0$ için $F_j = (f_j \circ T^{jh}) \, \overline{f_j}$ olsun. O zaman $\langle u_{n+h}, u_n \rangle$, $\prod_j F_j \circ T^{jn}$'nin integralidir. Bu fonksiyon $\big( F_1 \prod_{j \ge 2} F_j \circ T^{(j-1)n} \big) \circ T^n$'dir ve $T^n$, $\mu$'yü korur, dolayısıyla
$$ \langle u_{n+h}, u_n \rangle = \int F_1 \, (F_2 \circ T^n) (F_3 \circ T^{2n}) \cdots (F_k \circ T^{(k-1)n}) \, d\mu . $$ {#eq:wmx-differences}
Şimdi $n$'ye bağlı $k - 1$ çarpan vardır. $F_2, \dots, F_k$ için tümevarım varsayımı, $\overline{F_1}$ ile bir iç çarpımla, $\frac1N \sum_{n<N} \langle u_{n+h}, u_n \rangle \to \prod_{j} \int F_j \, d\mu$ verir, dolayısıyla $\gamma_h = \prod_{j} \lvert \langle U^{jh} f_j, f_j \rangle \rvert$ olur.

*Sonuç.* $b_m = \lvert \langle U^m f_i, f_i \rangle \rvert$ olsun. O zaman $C' = \prod_{j \ne i} \lVert f_j \rVert_\infty^2$ sabitiyle $\gamma_h \le C' b_{ih}$ olur. @eq:wmx-weak-functions ve $\int f_i \, d\mu = 0$ gereğince $b_m$'nin ortalamaları $0$'a yakınsar. $h < L$ olan $ih$ sayıları $m < iL$ sayıları arasındadır, dolayısıyla $b_{ih}$'nin $h < L$ üzerinden ortalaması, $b_m$'nin $m < iL$ üzerinden ortalamasının en çok $i$ katıdır ve $0$'a yakınsar. Demek ki @lem:wmx-van-der-corput, $\frac1N \sum_{n<N} u_n \to 0$ verir.
:::

$f_1 = \dots = f_k = 1_A$ ve $1_A$ ile iç çarpım alın. Zayıf karıştırıcı bir sistemde
$$ \frac1N \sum_{n=0}^{N-1} \mu(A \cap T^{-n}A \cap \dots \cap T^{-kn}A) \to \mu(A)^{k+1} . $$ {#eq:wmx-szemeredi}
Demek ki $\mu(A) > 0$ ise bir $n \ge 1$ için $A$'nın bir noktası $n, 2n, \dots, kn$ adımdan sonra $A$'ya geri gelir. Bölüm 11 bunu bütün sistemler için ispatlar ve ondan Szemerédi teoremini çıkarır. @eq:wmx-multiple için ergodik sistemler yetmez. $R_\alpha$, $f_1 = e_2$ ve $f_2 = e_{-1}$ için her terim $e_{2}(x + n\alpha) e_{-1}(x + 2n\alpha) = e_1(x)$'tir, dolayısıyla limit $0$ değil, $e_1$'dir.

::: definition def:wmx-order-k (k. mertebeden karıştırma)
$k \ge 2$ olsun. Bütün $A_1, \dots, A_k \in \mathcal{B}$ için, bütün $n_2, n_3 - n_2, \dots, n_k - n_{k-1}$ boşlukları sonsuza giderken $\mu(A_1 \cap T^{-n_2}A_2 \cap \dots \cap T^{-n_k}A_k) \to \mu(A_1) \cdots \mu(A_k)$ oluyorsa sistemin özelliğine **k. mertebeden karıştırma** (mixing of order k) denir.
:::

2\. mertebe, karıştırmadır. İkiye katlama dönüşümü ve Bernoulli kaydırmaları her mertebeden karıştırıcıdır (@exr:wmx-doubling-orders). Karıştırıcı olup 3. mertebeden karıştırıcı olmayan bir sistem kimse tarafından bilinmemektedir. OpenAI'ın 23 Eylül 2026 tarihli bir ön baskısı, her karıştırıcı sistemin her mertebeden karıştırıcı olduğunu öne sürüyor [@openai2026ai]. Bu satırlar yazılırken ön baskı hakem değerlendirmesinden geçmemiştir ve bu bölüm onu kullanmaz.

::: check chk:wmx-orders
1. $H = \mathbb{C}$ ve irrasyonel $\alpha$ ile $u_n = e^{2 \pi i n^2 \alpha}$ olsun. $h \ge 1$ için $\gamma_h$'yi bulun. @lem:wmx-van-der-corput, $n^2 \alpha \bmod 1$ hakkında ne söyler?
2. @eq:wmx-differences eşitliğini $k = 2$ için yazın ve kontrol edin.
:::
