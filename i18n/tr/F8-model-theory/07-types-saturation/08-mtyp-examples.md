---
title: Doygun cisimler ve sıralamalar
source: content/F8-model-theory/07-types-saturation/08-mtyp-examples.md
source_hash: "d6ecbda2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi ana örnekler için doygunluğa karar veririz. Cebirsel kapalı cisimler için cevap aşkınlık derecesidir. Gerçek doğru ve gerçek sayılar cismi doygun değildir; nedenini sonsuz küçük elemanlar gösterir.

## Cebirsel kapalı cisimler

::: proposition prop:mtyp-acf-saturated (Doygun cebirsel kapalı cisimler)
$K$, asal cismi $F$ olan cebirsel kapalı bir cisim ve $B$, $K$'nin $F$ üzerinde bir aşkınlık tabanı olsun. O zaman $\lvert K \rvert = \max(\aleph_0, \lvert B \rvert)$ olur ve $K$, ancak ve ancak $B$ sonsuzsa doygundur. Özel olarak sayılamaz her cebirsel kapalı cisim doygundur.
:::

::: proof
*Büyüklük.* $F(B)$ cismi, $B$'nin sonlu sayıda elemanında $F$ üzerindeki polinomların oranlarından oluşur, dolayısıyla $\lvert F(B) \rvert \leq \max(\aleph_0, \lvert B \rvert)$ olur. $K$'nin her elemanı, $F(B)$ üzerinde sıfırdan farklı bir polinomun bir köküdür ve bunların her birinin sonlu sayıda kökü vardır. Demek ki $\lvert K \rvert \leq \max(\aleph_0, \lvert B \rvert)$ olur. Tersine, $B \subseteq K$'dir ve $K$ sonsuzdur, çünkü sonlu bir $\{c_1, \dots, c_m\}$ cismi $(x - c_1) \cdots (x - c_m) + 1$'in hiçbir kökünü içermez.

*$B$ sonluysa.* O zaman $K$ sayılabilirdir ve $B$ sonlu bir parametre kümesidir. $B$ üzerindeki, ideali $F(B)[x]$'in $(0)$ ideali olan jenerik tip gerçeklenmez, çünkü $K$, $F(B)$ üzerinde cebirseldir. Demek ki $K$ doygun değildir.

*$B$ sonsuzsa.* O zaman $\lvert B \rvert = \lvert K \rvert$ olur. $A \subseteq K$, $\lvert A \rvert < \lvert K \rvert$ olsun, $k$, $A$'nın ürettiği alt cisim ve $p \in S_1(A)$ olsun. $k$'nin her elemanı $A$ üzerinde tanımlanabilir, dolayısıyla $p$, $k$ üzerinde tam olarak bir tipe genişler ve bu tipi gerçeklemek yeter. @prop:mtyp-prime-ideals gereğince ideali, $f$ indirgenemez olmak üzere $(f)$'dir ya da $(0)$'dır. Birinci durumda onu $f$'nin $K$ içindeki bir kökü gerçekler. İkinci durumda $K$'nin, $k$ üzerinde aşkın bir elemanına ihtiyacımız vardır. $S \subseteq A$, $k$'nin $F$ üzerinde bir aşkınlık tabanı olsun (@thm:aclo-degree-invariant). O zaman $\lvert S \rvert < \lvert B \rvert$ olur: $A$ sonluysa $S$ sonludur, aksi hâlde $\lvert S \rvert \leq \lvert A \rvert < \lvert K \rvert$ olur. $K$, $k$ üzerinde cebirsel olsaydı $F(S)$ üzerinde de cebirsel olurdu. O zaman $S$, $K$'nin $F$ üzerinde bir aşkınlık tabanı olurdu ve @thm:aclo-degree-invariant gereğince büyüklüğü $B$'ninkine eşit olurdu; bu bir çelişkidir.
:::

Demek ki $\mathbb{C}$ doygundur. @thm:mtyp-saturated-unique gereğince, izomorfizma farkıyla, $\operatorname{ACF}_0$'ın $2^{\aleph_0}$ büyüklüğündeki tek doygun modelidir. $\overline{\mathbb{Q}}$ cismi doygun değildir ve $t_i$'ler bağımsız aşkın elemanlar olmak üzere $\mathbb{Q}(t_1, t_2, \dots)$'nin bir cebirsel kapanışı $\operatorname{ACF}_0$'ın sayılabilir doygun modelidir. Alıştırma 13, $\overline{\mathbb{Q}}$'nun homojen olduğunu gösterir, dolayısıyla @thm:mtyp-homogeneous-universal gereğince evrensel değildir.

## Gerçek doğru ve gerçek sayılar cismi

::: proposition prop:mtyp-real-not-saturated (Gerçek sayılar doygun değildir)

1. $(\mathbb{R}, <)$ sıralaması $\aleph_0$-doygundur ve $\aleph_1$-doygun değildir, dolayısıyla doygun değildir.
2. $\mathbb{R}$ sıralı cismi $\aleph_0$-doygun değildir.
:::

::: proof
1. $A \subseteq \mathbb{R}$ sonlu olsun. @prop:mtyp-cuts gereğince $A$ üzerindeki her tip, $A$'nın bir elemanının tipi ya da $A$'nın bir kesimidir. Sonlu bir kümenin bir kesimi gerçeklenir: $A$'nın komşu iki elemanı arasında yoğunluk gereğince, $A$'nın uçlarının ötesinde ise $\mathbb{R}$'nin uç noktası olmadığından. Şimdi $A = \{0\} \cup \{1/n : n \geq 1\}$ olsun; bu sayılabilir bir kümedir. $\{0 < x\} \cup \{x < 1/n : n \geq 1\}$ kümesi $A$ üzerinde bir kısmi tiptir, ama hiçbir gerçek sayı onu sağlamaz. @lem:mtyp-one-variable gereğince $\mathbb{R}$ $\aleph_1$-doygun değildir. $\lvert \mathbb{R} \rvert > \aleph_0$ olduğundan doygun değildir.

2. Kısım 7.1'deki $\Pi$ kümesi boş küme üzerinde bir kısmi tiptir ve hiçbir gerçek sayı onu sağlamaz.
:::

$\mathbb{R}$ sıralı cismi $\operatorname{RCF}$'nin bir modelidir, dolayısıyla bazı elemanter genişlemeleri $\Pi$'yi ve sıradaki tipi gerçekler.

::: example ex:mtyp-infinitesimal (Gerçek sayılar cismi üzerinde sonsuz küçük bir sayı)
Kısım 7.1'deki $\Sigma_0$ kümesini şimdi $\mathbb{R}$ üzerinde alırız: $\mathbb{R}$ sıralı cisminde $\Sigma_0(x) = \{0 < x\} \cup \{x < r : r \in \mathbb{R}, r > 0\}$ olsun. Bu bir kısmi tiptir. Tam olarak bir $0^+$ tam tipinin içinde olduğunu gösteririz. $\varphi(x)$, $\mathbb{R}$ üzerinde bir formül olsun. @cor:rcfm-line gereğince $\varphi(\mathbb{R})$, noktaların ve aralıkların sonlu bir birleşimidir. Demek ki bir $\delta > 0$ gerçek sayısı için $(0, \delta)$ aralığı $\varphi(\mathbb{R})$'nin içindedir ya da ondan ayrıktır. Birinci durumda $\Sigma_0$'ı içeren her tam tip $0 < x < \delta$'yı, dolayısıyla $\varphi$'yi içerir; ikinci durumda $\neg \varphi$'yi içerir.

$\mathbb{R}$ üzerinde, $a_k \neq 0$ olan sıfırdan farklı bir $f = a_k x^k + a_{k+1} x^{k+1} + \dots$ polinomu için $0 < f(x)$ formülü, ancak ve ancak $a_k > 0$ ise $0^+$ içindedir. Gerçekten de $f(x) = x^k (a_k + x g(x))$ olur ve $a_k + x g(x)$'in işareti bir $(0, \delta)$ aralığında $a_k$'nin işaretidir. Demek ki $0^+$'yı gerçekleyen bir $\varepsilon$ için $f(\varepsilon)$'un işareti, sıfırdan farklı en düşük katsayının işaretidir.
:::

::: check chk:mtyp-examples

1. $\mathbb{F}_p(t)$'nin cebirsel kapanışı doygun mudur? $\mathbb{F}_p(t_1, t_2, \dots)$'nin cebirsel kapanışı doygun mudur?
2. Sayılabilir bir küme üzerinde, $(\mathbb{R}, <)$'nin atladığı ve sonsuz küçük bir elemanı betimlemeyen bir kısmi tip verin.
3. $0^+$'yı gerçekleyen bir $\varepsilon$ için hangisi daha büyüktür: $\varepsilon^2$ mi, $\varepsilon^3$ mü?
:::
