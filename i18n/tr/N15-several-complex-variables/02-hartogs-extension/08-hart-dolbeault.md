---
title: "Bir polidisk üzerinde denklem"
source: content/N15-several-complex-variables/02-hartogs-extension/08-hart-dolbeault.md
source_hash: "4a67ed10"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\bar\partial f = 0$ koşulu, $\bar\partial u = f$'nin bir çözümünün olması için gereklidir. Hangi kümeler üzerinde yeterlidir? Bu kısım, polidiskler için ve her tipten formlar için cevabı verir.

::: theorem thm:hart-dolbeault (Dolbeault-Grothendieck lemması) {lean="none: not in Mathlib"}
$n \ge 1$ olsun, $D_1, \ldots, D_n$ düzlemde sınırlı açık kümeler ve $D = D_1 \times \cdots \times D_n$ olsun. $0 \le p \le n$ ve $q \ge 0$ olsun; $f$ de $\overline D$'yi içeren bir açık küme üzerinde $(p, q + 1)$ tipinde, $\bar\partial f = 0$ olan pürüzsüz bir form olsun. O zaman $\overline D$'yi içeren bir açık küme üzerinde, orada $\bar\partial u = f$ olan, $(p, q)$ tipinde pürüzsüz bir $u$ formu vardır.
:::

Bu, **Dolbeault-Grothendieck lemması**dır (Dolbeault-Grothendieck lemma). $q + 1 > n$ için $f = 0$ dışında form yoktur ve $u = 0$ bir çözümdür.

İspatın planı dört adımdır. @fig:hart-induction bunları $n = 3$ için gösterir.

1. $f$'nin terimlerini $d\bar z_1, \ldots, d\bar z_n$ diferansiyellerine göre sıralayın ve $d\bar z_k$ bunlardan görünenlerin sonuncusu olsun.
2. $\bar\partial f = 0$ olduğundan $d\bar z_k$'nin yanındaki katsayılar sonraki $z_{k+1}, \ldots, z_n$ değişkenlerine göre holomorftur.
3. $z_k$ değişkenindeki bir denklemi Cauchy dönüşümüyle çözün. Sonraki değişkenler yalnızca parametredir, dolayısıyla çözüm onlara göre holomorf kalır.
4. Çıkarın. Kalan yalnızca $d\bar z_1, \ldots, d\bar z_{k-1}$ içerir. Daha küçük bir açık küme üzerinde yineleyin.

::: figure fig:hart-induction {fig=n15-hart-induction width=0.9}
$n = 3$ ve $(0, 1)$ tipinde bir form için adımlar. Her adım son diferansiyeli kaldırır ve açık kümeyi küçültür, ama küme her zaman $\overline D$'yi içerir. $u_j$ fonksiyonu $z_j$ değişkenindeki denklemi çözer. Dolu bir kutu, 0'dan farklı olabilen bir katsayıdır. Yandaki yazı, bütün katsayıların hangi değişkenlere göre holomorf olduğunu söyler.
:::

::: proof
$0 \le k \le n$ için $S_k$, teoremin yalnızca $d\bar z_1, \ldots, d\bar z_k$ içeren ve $d\bar z_{k+1}, \ldots, d\bar z_n$'lerden hiçbirini içermeyen $f$ formları için ifadesi olsun. $S_k$'yi $k$ üzerinden tümevarımla ispatlarız. Teorem $S_n$'dir.

*Başlangıç.* $(p, q + 1)$ tipinde bir form her teriminde en az bir $d\bar z_j$ içerir. Demek ki $k = 0$ için $f = 0$'dır ve $u = 0$ bir çözümdür.

*Sıralama.* $k \ge 1$ olsun ve $S_{k-1}$ ispatlanmış olsun. $f$ yalnızca $d\bar z_1, \ldots, d\bar z_k$ içersin. Şöyle yazın:
$$ f = d\bar z_k \wedge g + h , \qquad g = \sum_{J, K} g_{JK} \, dz_J \wedge d\bar z_K , $$ {#eq:hart-sort}
burada $g$ ve $h$ yalnızca $d\bar z_1, \ldots, d\bar z_{k-1}$ içerir. $g$'nin tipi $(p, q)$'dur; $\lvert J \rvert = p$, $\lvert K \rvert = q$ ve $K \subseteq \{1, \ldots, k-1\}$'dir. $j > k$ olsun. $\bar\partial f$ içinde hem $d\bar z_j$ hem $d\bar z_k$ içeren terimler şunlardır:
$$ \sum_{J, K} \bar\partial_j g_{JK} \, d\bar z_j \wedge d\bar z_k \wedge dz_J \wedge d\bar z_K , $$
çünkü $\bar\partial h$'nin ikisini birden içeren terimi yoktur. Diferansiyellerin bu çarpımları doğrusal bağımsızdır, dolayısıyla
$$ \bar\partial_j g_{JK} = 0 \qquad \text{bütün şu indisler için: } j > k . $$ {#eq:hart-later}

*Bir denklem.* Kompakt $\overline D = \overline{D_1} \times \cdots \times \overline{D_n}$ kümesinin, $f$'nin verildiği açık kümenin tümleyenine uzaklığı pozitiftir. Demek ki, $D'' = D_1'' \times \cdots \times D_n''$ olmak üzere, $f$ $\overline{D''}$'yi içeren bir açık küme üzerinde verilmiş olacak biçimde sınırlı açık $D_j'' \supset \overline{D_j}$ kümeleri vardır. $\overline{D_j} \subset D_j'$ ve $\overline{D_j'} \subset D_j''$ olan $D_j'$ açık kümelerini ve, @prop:pou-cutoff gereğince, $D_k'$ üzerinde $\psi = 1$ olan bir $\psi \in C^\infty_c(D_k'')$ fonksiyonunu seçin. $z \in D''$ için şunu koyun:
$$ G_{JK}(z) = \frac1\pi \int_{D_k''} \frac{\psi(\zeta) \, g_{JK}(z_1, \ldots, z_{k-1}, \zeta, z_{k+1}, \ldots, z_n)}{z_k - \zeta} \, d\lambda(\zeta) . $$ {#eq:hart-step}
$\psi g_{JK}$ fonksiyonu pürüzsüzdür ve $D_k''$'nin kompakt bir alt kümesinin dışındaki $\zeta$'lar için 0'dır. Öteki değişkenler parametre olmak üzere @prop:hart-transform gereğince $G_{JK}$, $D''$ üzerinde pürüzsüzdür ve
$$ \bar\partial_k G_{JK} = \psi \, g_{JK} , \qquad \bar\partial_j G_{JK} = 0 \quad \text{şunlar için: } j > k . $$
$D' = D_1' \times \cdots \times D_n'$ üzerinde birinci sağ yan $g_{JK}$'dir.

*Çıkarma.* $G = \sum_{J, K} G_{JK} \, dz_J \wedge d\bar z_K$ olsun. $D'$ üzerinde
$$ \bar\partial G = \sum_{J, K} \sum_{j \le k} \bar\partial_j G_{JK} \, d\bar z_j \wedge dz_J \wedge d\bar z_K = d\bar z_k \wedge g + h_1 , $$
burada $h_1$, $j < k$ olan terimleri toplar ve yalnızca $d\bar z_1, \ldots, d\bar z_{k-1}$ içerir. Demek ki $D'$ üzerinde $f - \bar\partial G = h - h_1$'dir. Bu form yalnızca $d\bar z_1, \ldots, d\bar z_{k-1}$ içerir ve $\bar\partial$-kapalıdır. $D'$ açık kümesi $\overline D$'yi içerir. $S_{k-1}$ gereğince $\overline D$ yakınında $\bar\partial v = f - \bar\partial G$ olan pürüzsüz bir $v$ formu vardır. O zaman $u = v + G$, $\overline D$ yakınında $\bar\partial u = f$'yi sağlar ve $S_k$ ispatlanmıştır.
:::

$p = 0$, $q = 0$ ve $n = 2$ için ispat şöyle okunur. $f = f_1 \, d\bar z + f_2 \, d\bar w$ olsun. Her Cauchy dönüşümünden önce, yalnızca üzerinden integral aldığımız değişkene bağlı bir kesme fonksiyonuyla çarparız. Demek ki denklemler daha küçük bir çarpım üzerinde geçerlidir. $\frac{\partial G}{\partial \bar w} = f_2$'yi $w$'ye göre Cauchy dönüşümüyle çözün. O zaman $f - \bar\partial G = h \, d\bar z$'dir ve bu form kapalı olduğundan $h$, $w$'ye göre holomorftur. $\frac{\partial v}{\partial \bar z} = h$'yi $z$'ye göre Cauchy dönüşümüyle çözün. Bu, $\frac{\partial v}{\partial \bar w} = 0$'ı korur, dolayısıyla $u = G + v$'dir.

## Polidiskin tamamı

Lemmanın çözümü, $f$'ninkinden daha küçük bir küme üzerinde tanımlıdır. Bir polidisk üzerinde hiçbir şey kaybolmaz.

::: corollary cor:hart-polydisc (Bir polidisk üzerinde denklem) {lean="none: not in Mathlib"}
$0 < r_j \le \infty$ ile $P = \{ z \in \mathbb{C}^n : \lvert z_j - a_j \rvert < r_j \text{ bütün şu indisler için: } j \}$ olsun. Özel olarak $P = \mathbb{C}^n$ olabilir. $f$, $P$ üzerinde $(p, q + 1)$ tipinde, $q \ge 0$ ve $\bar\partial f = 0$ olan pürüzsüz bir form olsun. O zaman $P$ üzerinde $\bar\partial u = f$ olan, $(p, q)$ tipinde pürüzsüz bir $u$ formu vardır.
:::

::: proof
$\overline{P_m} \subset P_{m+1}$ olacak ve bütün $P_m$'lerin birleşimi $P$ olacak biçimde, merkezi $a$ ve yarıçapları sonlu olan $P_1, P_2, \ldots$ polidisklerini seçin.

@thm:hart-dolbeault gereğince her $m$ için $\overline{P_m}$ yakınında $\bar\partial v_m = f$ olan pürüzsüz bir $v_m$ formu vardır. Onu, $P_m$ üzerinde 1 olan ve desteği $v_m$'nin verildiği kümenin içinde olan bir kesme fonksiyonuyla çarpın. Demek ki $v_m$'nin $P$ üzerinde pürüzsüz olduğunu ve $P_m$ üzerinde $\bar\partial v_m = f$ olduğunu varsayabiliriz. Aynı iki özelliği olan ve birbirine yakın olan yeni $u_m$ formları kurarız. $u_1 = v_1$ ve $u_2 = v_2$ ile başlayın. $m \ge 2$ olsun ve $u_m$ bulunmuş olsun. $v_{m+1} - u_m$ formu $P_m$ üzerinde $\bar\partial$-kapalıdır.

*$q \ge 1$ durumu.* $\overline{P_{m-1}} \subset P_m$ için @thm:hart-dolbeault gereğince, $\overline{P_{m-1}}$ yakınında $\bar\partial w = v_{m+1} - u_m$ olan, $(p, q - 1)$ tipinde pürüzsüz bir $w$ formu vardır. Bir kesme fonksiyonuyla $w$'yi $P$ üzerinde pürüzsüz elde ederiz ve denklem $P_{m-1}$ üzerinde geçerlidir. $u_{m+1} = v_{m+1} - \bar\partial w$ koyun. O zaman $P_{m+1}$ üzerinde $\bar\partial u_{m+1} = f$ ve $P_{m-1}$ üzerinde $u_{m+1} = u_m$'dir. Demek ki her $P_{m-1}$ üzerinde $u_m, u_{m+1}, \ldots$ formlarının hepsi eşittir. $u$ bu ortak form olsun. $P$ üzerinde pürüzsüzdür ve $\bar\partial u = f$'dir.

*$q = 0$ durumu.* Şimdi $v_{m+1} - u_m = \sum_J h_J \, dz_J$'dir ve $h_J$'ler $P$ üzerinde, $P_m$ üzerinde holomorf olan fonksiyonlardır. @thm:hsev-taylor gereğince $h_J$'nin $a$'daki Taylor serisi $\overline{P_{m-1}}$ üzerinde düzgün yakınsar. Demek ki $P_{m-1}$ üzerinde $\lvert h_J - p_J \rvert \le 2^{-m}$ olan $p_J$ polinomları vardır. $u_{m+1} = v_{m+1} - \sum_J p_J \, dz_J$ koyun. Polinomlar holomorftur, dolayısıyla $P_{m+1}$ üzerinde $\bar\partial u_{m+1} = f$'dir ve $u_{m+1} - u_m$'nin katsayıları $P_{m-1}$ üzerinde en çok $2^{-m}$'dir. Demek ki $u_m$'nin katsayıları her $P_l$ üzerinde düzgün yakınsar. $u$ limit olsun.

$l \ge 2$'yi sabitleyin. $m \ge l$ için $u_m - u_l$'nin katsayıları $P_l$ üzerinde holomorftur, çünkü iki form da orada $\bar\partial u = f$'yi çözer. $P_{l-1}$ üzerinde düzgün yakınsarlar, dolayısıyla @thm:hsev-weierstrass gereğince $u - u_l$'nin katsayıları $P_{l-1}$ üzerinde holomorftur. Demek ki $u$ orada pürüzsüzdür ve $P_{l-1}$ üzerinde $\bar\partial u = \bar\partial u_l = f$'dir. Bu, her $l$ için geçerlidir.
:::

İki durum birbirinden farklıdır. $q \ge 1$ için iki çözümün farkının kendisi $\bar\partial w$ biçimindedir ve onu kaldırabiliriz. $q = 0$ için bu fark holomorftur. Yalnızca küçük yapılabilir ve bunun için $P_m$ üzerinde holomorf olan bir fonksiyonun, $P$'nin tamamında holomorf olan bir fonksiyona yakın olması gerekir. Başka kümeler üzerinde bu olmayabilir: bir çember üzerinde integral alınarak görüldüğü gibi, düzlemdeki $1 < \lvert z \rvert < 2$ dairesel halkası üzerinde $\frac1z$ bir tam fonksiyona yakın değildir. Kısım 6.5 bu soruya döner.

$q \ge 1$ olsun. Bir açık küme üzerindeki $(p, q)$ tipinde $\bar\partial$-kapalı pürüzsüz formlar, $u$ $(p, q - 1)$ tipinde pürüzsüz olmak üzere $\bar\partial u$ formlarına göre bölüm alınınca, bir vektör uzayı, bir *Dolbeault grubu* oluşturur. Sonuç, bu uzayların bir polidisk için 0 olduğunu söyler. Bölüm 10 onları $p = 0$ için inceler.

::: check chk:hart-dolbeault
1. $n = 1$ olsun. @thm:hart-dolbeault içindeki $f$ formu hangi $p$ ve $q$ için 0'dan farklı olabilir? O zaman denklemi hangi formül çözer?
2. $\mathbb{C}^2$ üzerinde $\bar\partial u = \bar w \, d\bar z \wedge d\bar w$'yi ispatın adımlarıyla çözün.
3. @cor:hart-polydisc ispatında neden $v_m$ formlarının limitini alamayız?
:::
