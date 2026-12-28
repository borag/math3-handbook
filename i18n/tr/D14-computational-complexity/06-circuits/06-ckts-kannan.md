---
title: Bir çöküşten alt sınırlar
source: content/D14-computational-complexity/06-circuits/06-ckts-kannan.md
source_hash: "662fead7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Karp-Lipton teoremi, büyük olasılıkla ortaya çıkmayan bir durumdan söz eder. Ama ondan koşulsuz teoremler için yararlanılabilir. Önce fikrini üstel zamana genişletiyoruz.

::: theorem thm:ckts-meyer (Meyer) {lean="none: Mathlib has no Boolean circuits and no time classes"}
$\mathrm{EXP} \subseteq \mathrm{P/poly}$ ise $\mathrm{EXP} = \Sigma_2^p$ olur.
:::

$\mathrm{EXP}$ için bir makinenin tablosunun üstel sayıda elemanı vardır. Küçük bir devre onları hesaplıyorsa, devreyi tahmin edebilir ve bütün elemanları tek bir “her ... için” niceleyicisiyle test edebiliriz. Karp ve Lipton, A. R. Meyer'in bu teoremini kendi makalelerinde yayımladı.

::: proof
*Tablo.* $A \in \mathrm{EXP}$ olsun. @prop:tihi-one-tape gereğince F5'teki türden tek şeritli bir $M$ makinesi, bir $k \geq 1$ için, $A$'ya en çok $t = 2^{n^k + k}$ adımda karar verir. $R(i, j)$, $0 \leq i \leq t$ ve $|j| \leq t$ için, $x$ üzerindeki tablosunun $w$ bitle kodlanmış elemanları olsun. $F$, @lem:ckts-table lemmasının ispatındaki gibi, bir elemanı onun üstündeki üç elemandan veren fonksiyon olsun.

*Bütün bitlerin kümesi.* $B$, $R(i, j)$'nin $v$ numaralı bitinin $1$ olduğu bütün $\langle x, i \, j \, v \rangle$'lerin kümesi olsun. Burada $i$, $j + t$ ve $v$, yalnızca $n$'ye bağlı sabit basamak sayılarıyla yazılır. Bu kelimelerin, $n$'ye göre polinom olan ve yalnızca $n$'ye bağlı bir $m$ uzunluğu vardır. $M$'yi $i$ adım çalıştıran bir makine, bir $k'$ için $2^{n^{k'} + k'}$ zamanda $B$'ye karar verir, dolayısıyla $B \in \mathrm{EXP}$ olur. Varsayım gereğince öyle bir $p$ polinomu vardır ki en çok $p(n)$ kapılı bir devre, $m$ uzunluğu için $B$'ye karar verir.

*Formül.* $m$ girdili bir $C$ devresi bir tablo ileri sürer: $R_C(i, j)$, $w$ tane $C(\langle x, i \, j \, v \rangle)$ değerinin kelimesi olsun. O zaman ancak ve ancak en çok $p(n)$ kapılı olan ve bütün $i$ ve $j$'ler için aşağıdakileri sağlayan bir $C$ devresi varsa $x \in A$ olur:

1. $R_C(0, j)$, $x$ girdisi için $0$ satırının doğru elemanıdır;
2. $i \geq 1$ ise $R_C(i, j) = F \big( R_C(i - 1, j - 1), R_C(i - 1, j), R_C(i - 1, j + 1) \big)$ olur; burada tablonun dışındaki elemanlar boşluktur;
3. $R_C(t, j)$'de, “hayır” anlamına gelen bir durumda ya da bir sembol üzerinde bulunan kafa yoktur.

$x \in A$ ise $B$ için olan bir devre bütün testleri geçer. Tersine, $C$ testleri geçsin. 1, 2 ve $i$ üzerinden tümevarımla $R_C = R$ olur. Çalışma $t$ adımdan sonra durmuştur, dolayısıyla $t$ satırı bir hücrede kafayı içerir ve 3 gereğince cevap evettir. Verilen $C$, $i$ ve $j$ için testler polinom zaman alır. Böylece $A \in \Sigma_2^p$ olur.

Öbür kapsama varsayımsız geçerlidir: $\Sigma_2^p \subseteq \mathrm{PSPACE} \subseteq \mathrm{EXP}$ (@exr:phie-ph-pspace, @thm:spcx-space-time).
:::

::: corollary cor:ckts-meyer (Bir algoritma bir alt sınır verir) {lean="none: Mathlib has no Boolean circuits and no time classes"}
$\mathrm{P} = \mathrm{NP}$ ise $\mathrm{EXP}$ içindeki en az bir küme $\mathrm{P/poly}$ içinde değildir.
:::

::: proof
$\mathrm{P} = \mathrm{NP}$ ise $\mathrm{PH} = \mathrm{P}$ olur (@exr:phie-p-np). Ayrıca $\mathrm{EXP} \subseteq \mathrm{P/poly}$ ise $\mathrm{EXP} = \Sigma_2^p = \mathrm{P}$ olur; bu, @cor:tihi-p-exp ile çelişir.
:::

Demek ki bir problem için hızlı bir algoritma, bir başkasının küçük devreleri olmadığını gösterir. @exr:ckts-exp-hard bunu üstel büyüklüğe iyileştirir.

## Sabit bir polinomu yenen bir küme

R. Kannan hiçbir varsayımı olmayan bir teorem buldu [@kannan1982].

::: theorem thm:ckts-kannan (Kannan) {lean="none: Mathlib has no Boolean circuits and no polynomial hierarchy"}
Her $k \geq 1$ için şu özelliği taşıyan bir $A \in \Sigma_2^p$ kümesi vardır. Hiçbir $c$ sabiti için $A$'ya, en çok $c \, n^k + c$ kapılı bir devre ailesi karar vermez.
:::

Yeterince niceleyiciyle, verilen bir büyüklükteki ilk fonksiyonun adını verebiliriz. $\mathrm{SAT}$'ın küçük devreleri varsa hiyerarşi çöker ve iki niceleyici yeter. Yoksa $\mathrm{SAT}$'ın kendisi zordur.

::: proof
*Dört niceleyicili zor bir küme.* $k$'yi sabitleyin. Her $n$ için, $n$ girdili bir devreye en çok $n^{k+1}$ kapısı varsa *küçük*, en çok $n^{k+1} + n$ kapısı varsa *büyük* diyelim. Büyük devrelerin bütün kodlarının uzunluğu aynıdır, dolayısıyla onları kelimeler olarak sıralayabiliriz. Hiçbir küçük devre aynı fonksiyonu hesaplamıyorsa büyük bir devre *zordur*. Varsa ilk zor büyük devre $C^*_n$ olsun. $L_k$, $C^*_{|x|}$'in var olduğu ve $x$'teki değerinin $1$ olduğu bütün $x$'lerin kümesi olsun.

@thm:ckts-shannon gereğince en büyük büyüklük $S_n$, $2^n / (2n)$'den büyüktür ve bu da bütün büyük $n$'ler için $n^{k+1}$'den büyüktür. O zaman $s = n^{k+1}$ ile @thm:ckts-size-hierarchy zor bir büyük devre verir. Demek ki bütün büyük $n$'ler için $L_k$'nin devrelerine $n^{k+1}$'den fazla kapı gerekir. Her $c$ sabiti için bu, $n > 2c$ ve $n \geq 1$ ise $c \, n^k + c$'den fazladır.

Niceleyicileri sayalım. $x$ kelimesi ancak ve ancak $C(x) = 1$ olan ve iki özellik taşıyan büyük bir $C$ devresi varsa $L_k$ içindedir. $C$ zordur: her küçük $D$ için $D(a) \neq C(a)$ olan bir $a$ vardır. Ve $C$'den önceki hiçbir büyük $C'$ zor değildir: bütün $a'$'ler için $D'(a') = C'(a')$ olan küçük bir $D'$ vardır. Birlikte:
$$ \exists C \; \forall (D, C') \; \exists (a, D') \; \forall a' \; \bigl[ C(x) = 1 \wedge D(a) \neq C(a) \wedge ( C' \geq C \vee D'(a') = C'(a') ) \bigr] . $$ {#eq:ckts-kannan}
Bütün kelimelerin uzunlukları $n$'ye göre polinomdur, dolayısıyla $L_k \in \Sigma_4^p$ olur.

*İki durum.* $\mathrm{NP} \not\subseteq \mathrm{P/poly}$ ise $A = \mathrm{SAT}$ alın. Bu küme $\mathrm{NP} \subseteq \Sigma_2^p$ içindedir ve @prop:ckts-closure gereğince polinom büyüklükte hiçbir ailesi yoktur. $\mathrm{NP} \subseteq \mathrm{P/poly}$ ise @thm:ckts-karp-lipton gereğince $\mathrm{PH} = \Sigma_2^p$ olur. Böylece $L_k \in \Sigma_4^p = \Sigma_2^p$ olur ve $A = L_k$ alırız.
:::

İspat iki küme verir ve hangisinin işe yaradığını söylemez. Bütün polinomları yenen tek bir küme de vermez, çünkü $L_k$, $k$ ile değişir. Bu kitap, $\mathrm{NEXP}$ içinde olup $\mathrm{P/poly}$ içinde olmayan bir küme bulunup bulunmadığına karar vermez.

::: check chk:ckts-kannan
1. $0$ satırının $2t + 1$ elemanı olduğu hâlde, @thm:ckts-meyer teoreminin ispatındaki Koşul 1 neden yalnızca polinom zaman ister?
2. @eq:ckts-kannan içinde $D'$ devresi $C'$'ye bağlı olabilir. Niceleyicilerin hangi sırası bunu mümkün kılar?
3. $\mathrm{P} = \mathrm{NP}$ ise @thm:ckts-kannan teoreminin ispatındaki hangi durum doğru olandır?
:::
