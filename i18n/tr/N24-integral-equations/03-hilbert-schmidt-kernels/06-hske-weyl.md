---
title: "Özdeğerler ve tekil değerler"
source: content/N24-integral-equations/03-hilbert-schmidt-kernels/06-hske-weyl.md
source_hash: "0639c2f1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Önceki iki kısım tekil değerleri sınırladı. Bir $u - \lambda K u = g$ integral denklemi içinse özdeğerleri bilmek isteriz. $K$ öz-eşlenik, hatta yalnızca normal ise $s_n = |\mu_n|$'dir ve iki liste uyuşur. Genel bir çekirdek için listeler farklıdır. $V$ integral alma operatörünün tekil değerleri $\frac{1}{(n - \frac12) \pi}$'dir ve hiç özdeğeri yoktur. Demek ki tekil değerler özdeğerler için alt sınır vermez. Ama aşağıdaki anlamda bir üst sınır verirler.

$H \ne \{0\}$ karmaşık bir Hilbert uzayı ve $T$, $H$ üzerinde kompakt bir operatör olsun. Her $\mu \ne 0$ özdeğeri için $\ker (\mu - T)^m$, $m = 1, 2, \dots$, uzayları sonlu boyutludur ve bir yerden sonra büyümez (@thm:fred-riesz, @prop:fred-chains). Birleşimleri olan $E(\mu)$'nün boyutu, $\mu$'nün [[algebraic-multiplicity|cebirsel katlılığıdır]]. $T$'nin sıfırdan farklı özdeğerlerini $|\mu_1| \ge |\mu_2| \ge \cdots$ olan bir $\mu_1, \mu_2, \dots$ listesine yazarız ve her özdeğer cebirsel katlılığı kadar tekrarlanır. Liste boş, sonlu ya da sonsuz olabilir; sonsuzsa $\mu_n \to 0$'dır (@thm:fred-spectrum).

::: theorem thm:hske-weyl (Weyl'in çarpımsal eşitsizliği) {lean="none: the library has singular values only in finite dimension, and no inequality of Weyl"}
$T$, karmaşık bir Hilbert uzayı üzerinde, özdeğerleri yukarıdaki gibi $\mu_1, \mu_2, \dots$ ve tekil değerleri $s_1 \ge s_2 \ge \cdots$ olan kompakt bir operatör olsun. Listedeki özdeğerlerin sayısını aşmayan her $n$ için $T$'nin en az $n$ tekil değeri vardır ve şu geçerlidir:
$$ |\mu_1 \mu_2 \cdots \mu_n| \le s_1 s_2 \cdots s_n . $$ {#eq:hske-weyl}
:::

::: proof
Plan şudur: $T$'yi, üzerinde determinantı $\mu_1 \cdots \mu_n$ olan $n$ boyutlu değişmez bir alt uzaya kısıtlarız. Bir determinantın modülü tekil değerlerin çarpımıdır ve bir kısıtlama tekil değerleri büyütmez.

*Adım 1: alt uzay.* Modülleri aynı olan özdeğerlerin sırası @eq:hske-weyl için önemli değildir. Demek ki eşit özdeğerlerin yan yana durduğunu varsayabiliriz. $\nu_1, \dots, \nu_q$, $\mu_1, \dots, \mu_n$ arasındaki farklı sayılar olsun. $i < q$ olan bütün $E(\nu_i)$'ler listede tümüyle kullanılır, $E(\nu_q)$'nun ise yalnızca $m \le \dim E(\nu_q)$ boyutunu kullanırız. $E(\nu_q)$ uzayı $T$ altında değişmezdir. @thm:spec-schur gereğince, $T$'nin üst üçgensel olduğu bir ortonormal tabanı vardır. Bu tabanın ilk $m$ vektörünün $E'$ germesi değişmezdir ve $T|_{E'}$, köşegeninde $\nu_q$ olan bir üçgensel operatördür. Farklı özdeğerlere ait genelleştirilmiş özvektörler doğrusal bağımsızdır (@thm:jor-decomposition), dolayısıyla
$$ M = E(\nu_1) \oplus \dots \oplus E(\nu_{q-1}) \oplus E' $$
toplamı direkttir. Boyutu $n$'dir ve $T$ altında değişmezdir. $S = T|_M \colon M \to M$ olsun. $E(\nu_i)$ üzerinde $T - \nu_i$ operatörü nilpotenttir, dolayısıyla $S$'nin karakteristik polinomu $\prod_{j \le n} (z - \mu_j)$ ve $\det S = \mu_1 \cdots \mu_n$'dir.

*Adım 2: determinant.* $M$ uzayında $H$'nin iç çarpımı vardır. $M$'nin bir ortonormal tabanında $S^*$'ın matrisi, $S$'nin matrisinin eşlenik devriğidir. $s_j(S)^2$'ler $S^* S$'nin özdeğerleri olduğundan
$$ |\det S|^2 = \det (S^* S) = \prod_{j \le n} s_j(S)^2 , $$
olur. $\det S \ne 0$ olduğundan hiçbir $s_j(S)$ 0 değildir.

*Adım 3: kısıtlama.* $B \colon M \to H$, $B x = x$ kapsama dönüşümü olsun. $x \in M$ için $\lVert T B x \rVert = \lVert S x \rVert$'dir, dolayısıyla $(TB)^* (TB) = S^* S$ ve $s_j(S) = s_j(TB)$'dir. @lem:hske-approximation-numbers lemmasının 4. maddesi gereğince $s_j(TB) \le s_j(T) \lVert B \rVert = s_j(T)$'dir. Demek ki $j \le n$ olan bütün $s_j(T)$'ler pozitiftir ve $|\mu_1 \cdots \mu_n| = \prod_{j \le n} s_j(S) \le \prod_{j \le n} s_j(T)$'dir.
:::

Buna **Weyl'in çarpımsal eşitsizliği** (Weyl's multiplicative inequality) denir. Eşitsizlik sayıları birer birer değil, çarpımları karşılaştırır: $|\mu_1| \le s_1$'dir, ama $|\mu_2|$, $s_2$'den büyük olabilir. Çarpımlardan kuvvet toplamlarına geçeriz.

::: corollary cor:hske-weyl-sums (Kuvvet toplamları) {lean="none: the library has singular values only in finite dimension, and no inequality of Weyl"}
$T$, $\mu_j$ ve $s_j$, @thm:hske-weyl teoremindeki gibi ve $p > 0$ olsun. O zaman listedeki özdeğerlerin sayısını aşmayan her $n$ için şu geçerlidir:
$$ \sum_{j \le n} |\mu_j|^p \le \sum_{j \le n} s_j^p , \qquad \text{dolayısıyla} \qquad \sum_j |\mu_j|^p \le \sum_j s_j^p . $$ {#eq:hske-weyl-sums}
$C, c > 0$ ve $\rho > 1$ olsun. Bütün $n$'ler için $s_n \le C n^{-c}$ ise listedeki bütün $n$'ler için $|\mu_n| \le C e^c n^{-c}$'dir. Bütün $n$'ler için $s_n \le C \rho^{-n}$ ise listedeki bütün $n$'ler için $|\mu_n| \le C \rho^{-(n+1)/2}$'dir.
:::

::: proof
$j \le n$ için $a_j = \ln |\mu_j|$ ve $b_j = \ln s_j$ olsun. Teorem, her $j \le n$ için $B_j = \sum_{i \le j} (b_i - a_i) \ge 0$ olduğunu söyler. $t \mapsto e^{pt}$'nin grafiği teğetlerinin üstündedir, dolayısıyla $c_j = p e^{p a_j} = p |\mu_j|^p$ ile $e^{p b_j} - e^{p a_j} \ge c_j (b_j - a_j)$'dir. $c_j$ sayıları pozitiftir ve azalır. $B_0 = 0$ ve $b_j - a_j = B_j - B_{j-1}$ ile şu geçerlidir:
$$ \sum_{j \le n} (s_j^p - |\mu_j|^p) \ge \sum_{j \le n} c_j (B_j - B_{j-1}) = c_n B_n + \sum_{j < n} (c_j - c_{j+1}) B_j \ge 0 . $$
Özdeğerlerin listesi sonluysa $n$ olarak listenin uzunluğunu alın. Sonsuzsa $n \to \infty$ olsun. Bu, @eq:hske-weyl-sums ifadesindeki ikinci eşitsizliği verir; orada sağ yan $\infty$ olabilir.

Son kısım için $|\mu_n|^n \le |\mu_1 \cdots \mu_n| \le s_1 \cdots s_n$ eşitsizliğini kullanırız. Birinci durumda sağ yan en çok $C^n (n!)^{-c}$'dir ve $e^n \ge \frac{n^n}{n!}$ olduğundan $n! \ge (n/e)^n$'dir. Demek ki $|\mu_n| \le C (e/n)^c$'dir. İkinci durumda sağ yan en çok $C^n \rho^{-n(n+1)/2}$'dir.
:::

$p = 2$ için bu, özdeğerleri çekirdekle sınırlayan, 1909 tarihli Schur eşitsizliğidir:
$$ \sum_j |\mu_j|^2 \le \sum_j s_j^2 = \int_I \int_I |k(x, y)|^2 \, dx \, dy . $$ {#eq:hske-schur}
@thm:fdet-regularized teoreminin ispatı bunu, üçgensel biçimle, sonlu ranklı operatörler için içerir; @exr:hske-schur ise aynı yolu bütün Hilbert-Schmidt operatörleri için izler. $p = 1$ için özdeğerlerin toplamının ne zaman mutlak yakınsadığını öğreniriz. Çekirdeğin $x$'e göre bir türevi $L^2$'deyse, $r = 1$ ile @thm:hske-smooth gereğince $s_n \le C n^{-3/2}$'dir. Demek ki o zaman $\sum |\mu_j| \le \sum s_j < \infty$'dur. Yalnızca sürekli olan bir çekirdek bu özelliği taşımayabilir. @exr:fdet-circle-kernel, $\sum |\mu_j| = \infty$ olan bir çekirdek kurar.

::: example ex:hske-weyl-matrix (Bir matris)
$A$, 8 satırlı ve 8 sütunlu, elemanları $i \le j$ için $a_{ij} = \frac1j$ ve $i > j$ için $a_{ij} = 0$ olan matris olsun. Özdeğerleri köşegendedir: $\mu_j = \frac1j$. Tekil değerleri program bulur.

| $j$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $\mu_j$ | 1 | 0.5000 | 0.3333 | 0.2500 | 0.2000 | 0.1667 | 0.1429 | 0.1250 |
| $s_j$ | 1.3798 | 0.7058 | 0.4110 | 0.2701 | 0.1909 | 0.1409 | 0.1064 | 0.0801 |
| $\mu_1 \cdots \mu_j$ | 1 | 0.5 | 0.167 | 0.0417 | 0.00833 | 0.00139 | 0.000198 | 0.0000248 |
| $s_1 \cdots s_j$ | 1.380 | 0.974 | 0.400 | 0.108 | 0.0206 | 0.00291 | 0.000310 | 0.0000248 |

$j = 5$'ten başlayarak $\mu_j$, $s_j$'den büyüktür. Ama çarpımların sırası doğru kalır ve son ikisi eşittir, çünkü ikisi de $|\det A|$'dır. Toplamlar için $2.718 \le 3.285$, karelerin toplamları için $1.527 \le 2.718$'dir. Çarpımları @fig:hske-weyl gösterir.
:::

::: figure fig:hske-weyl {fig=n24-hske-weyl width=0.72}
@ex:hske-weyl-matrix içindeki matris için özdeğerlerin $\mu_1 \cdots \mu_j$ çarpımları ve tekil değerlerin $s_1 \cdots s_j$ çarpımları, logaritmik ölçekte. İki çarpım $j = 8$ için eşittir.
:::

::: check chk:hske-weyl
1. $n = 1$ için @thm:hske-weyl neden $r(T) \le \lVert T \rVert$'den fazlasını söylemez?
2. $[0, 1]^2$ üzerinde sürekli bir çekirdeğin $x$'e göre iki sürekli türevi var. $\mu_n$'nin büyüklüğü hakkında ne biliyorsunuz?
3. 2 satırlı ve 2 sütunlu, $|\mu_2| > s_2$ olan bir matris verin.
:::
