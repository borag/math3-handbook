---
title: "Sonlu genişlemeler"
source: content/N15-several-complex-variables/07-weierstrass-preparation/08-wprp-finite.md
source_hash: "f8815041"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir Weierstrass polinomuna bölme, $\mathcal{O}_n$'yi $\mathcal{O}_{n - 1}$ ile karşılaştırır. Bu kısımda bunu yineliyoruz. Her $I$ ideali için $\mathcal{O}_n/I$ halkası, daha az değişkenli filizlerin bir $\mathcal{O}_d$ halkasının sonlu bir genişlemesi olur. Bölüm 8 bunu geometri olarak okur: $I$'nın ortak sıfırları $\mathbb{C}^d$'deki bir polidiskin üzerinde bulunur ve her noktanın üzerinde bunlardan sonlu sayıda vardır.

::: proposition prop:wprp-free (Bir denklem) {lean="none: rests on thm:wprp-division"}
$f \in \mathcal{O}_n$, $z_n$'ye göre $k$. mertebeden düzenli ve Weierstrass polinomu $W$ olsun. O zaman $\mathcal{O}_n/(f)$, $\mathcal{O}_{n - 1}$ üzerinde, tabanı $1, z_n, \dots, z_n^{k - 1}$ olan bir serbest modüldür. $\mathcal{O}_{n - 1}[z_n] \subseteq \mathcal{O}_n$ kapsaması bir $\mathcal{O}_{n - 1}[z_n]/(W) \cong \mathcal{O}_n/(f)$ izomorfizması verir.
:::

::: proof
$f$, tersinir bir eleman ile $W$'nin çarpımı olduğundan $(f) = (W)$'dir. @thm:wprp-division gereğince her sınıfın tam olarak bir $\sum_{j < k} r_jz_n^j$ temsilcisi vardır. Bu, birinci ifadedir. @thm:pring-division gereğince aynısı, aynı temsilcilerle, $\mathcal{O}_{n - 1}[z_n]/(W)$ için de geçerlidir.
:::

$n = 1$ ve $f = z^k$ için bu, $\mathcal{O}_1/(z^k)$'nin $\mathbb{C}$ üzerindeki boyutunun $k$ olduğunu söyler. $f = w^2 - z^3$ için $\mathcal{O}_2/(f)$ halkası, $w^2 = z^3$ ile $r_0(z) + r_1(z)w$ elemanlarından oluşur.

## Hensel lemması

$\mathcal{O}_{n - 1}$ üzerinde, monik olan ama Weierstrass polinomu olmayan bir polinomun $z' = 0$ üzerinde birkaç noktada sıfırı vardır. Bu noktaların her biri bir çarpan verir.

::: lemma lem:wprp-hensel (Filizler için Hensel lemması) {lean="none: rests on thm:wprp-preparation"}
$F \in \mathcal{O}_{n - 1}[z_n]$ monik olsun ve birbirinden farklı $\lambda_i$ sayıları ve $k_i \ge 1$ ile $F(0, z_n) = \prod_{i = 1}^{s} (z_n - \lambda_i)^{k_i}$ olsun. O zaman $F = F_1 \cdots F_s$ ve $F_i(0, z_n) = (z_n - \lambda_i)^{k_i}$ olan monik $F_1, \dots, F_s \in \mathcal{O}_{n - 1}[z_n]$ polinomlarından oluşan tam olarak bir sistem vardır. $F$'nin $(0, \lambda_i)$'deki filizi, $F_i$'nin filizi ile tersinir bir filizin çarpımıdır ve $F_i$ onun $z_n - \lambda_i$'ye göre Weierstrass polinomudur.
:::

::: proof
$s$ üzerinden tümevarım kullanırız. $s = 1$ için $F$ polinomu $z_n - \lambda_1$'e göre bir Weierstrass polinomudur ve $F_1 = F$'dir. $s > 1$ olsun. $(0, \lambda_1)$ noktasında $F$'nin filizi $z_n$'ye göre $k_1$. mertebeden düzenlidir. @thm:wprp-preparation gereğince o, tersinir bir filiz ile, $z_n - \lambda_1$'e göre $k_1$. dereceden bir $F_1$ Weierstrass polinomunun çarpımıdır. Bu noktada uygulanan @cor:wprp-polynomial-quotient gereğince $G \in \mathcal{O}_{n - 1}[z_n]$ ile $F = F_1G$'dir. O zaman $G$ moniktir ve $G(0, z_n) = \prod_{i > 1} (z_n - \lambda_i)^{k_i}$'dir. Demek ki $G$'nin $F_2, \dots, F_s$ çarpanları vardır. Son ifade ve teklik için $F = F_1 \cdots F_s$ böyle herhangi bir çarpım olsun. $j \ne i$ için $F_j(0, \lambda_i) \ne 0$'dır. Demek ki $(0, \lambda_i)$'de $F$'nin filizi, $F_i$ ile tersinir bir filizin çarpımıdır ve @thm:wprp-preparation teoremindeki teklik $F_i$'yi belirler.
:::

$F = w^2 - 1 - z$ için sayılar $\lambda = \pm 1$'dir ve lemma, @ex:wprp-split içindeki iki $\pm\sqrt{1 + z}$ karekökünü verir.

## Normalleştirme teoremi

::: theorem thm:wprp-noether (Filizler için Noether normalleştirmesi) {lean="none: rests on thm:wprp-division"}
$I \ne \mathcal{O}_n$ bir ideal ve $d = \dim \mathcal{O}_n/I$ olsun. Doğrusal bir koordinat değişiminden sonra şunlar geçerlidir.

1. $z_1, \dots, z_d$'ye göre bir filizi sınıfına götüren $\mathcal{O}_d \to \mathcal{O}_n/I$ halka homomorfizması birebirdir ve $\mathcal{O}_n/I$, $\mathcal{O}_d$ üzerinde sonlu üreteçli bir modüldür.
2. $d < j \le n$ olan her $j$ için $I$ ideali, $z_j$'ye göre, katsayıları yalnızca $z_1, \dots, z_d$'ye bağlı olan bir $W_j \in \mathcal{O}_d[z_j]$ Weierstrass polinomu içerir.

Her birinin kendi $d$'si olan sonlu sayıda $I_1, \dots, I_m$ ideali için ortak bir doğrusal değişim hepsi için işe yarar ve bu değişim, birim dönüşüme istediğimiz kadar yakın olabilir. $\mathcal{O}_e \to \mathcal{O}_n/I$ homomorfizması bir $e$ için birebir ve sonluysa $e = d$'dir.
:::

Bir $L$ değişiminden sonra ideal $\{f \circ L : f \in I\}$'dır ve $d$ boyutu aynıdır. $I = 0$ için $d = n$'dir ve yapılacak bir şey yoktur. $d = 0$ durumunda $\mathcal{O}_0$ halkası $\mathbb{C}$'dir. O zaman $\mathcal{O}_n/I$ sonlu boyutlu bir vektör uzayıdır ve $I$ her koordinatın bir kuvvetini içerir, çünkü $z_j$'ye göre, katsayıları sabit olan bir Weierstrass polinomu $z_j^k$'dir.

::: proof
*$e$ sayısı.* $\mathcal{O}_e \to \mathcal{O}_n/I$ birebir ve sonlu olsun. @thm:intx-integral-criteria gereğince bu bir tam genişlemedir. Demek ki @cor:intx-dimension ve @cor:wprp-dimension gereğince $\dim \mathcal{O}_n/I = \dim \mathcal{O}_e = e$'dir.

*Madde 1.* Sonlu sayıda ideal için aynı anda, $n$ üzerinden tümevarım kullanırız. $n = 0$ için her $I_i$, $0$'dır. $n \ge 1$ olsun. @lem:wprp-regular gereğince birim dönüşüme yakın öyle bir doğrusal değişim vardır ki ondan sonra her $I_i \ne 0$ ideali $z_n$'ye göre düzenli bir filiz, dolayısıyla $z_n$'ye göre bir $W^{(i)}$ Weierstrass polinomu içerir. $I_i = 0$ ise herhangi koordinatlar işe yarar. Ötekiler için $J_i = I_i \cap \mathcal{O}_{n - 1}$ olsun. Bu, $\mathcal{O}_{n - 1}$'in bir idealidir ve halkanın tamamı değildir. $\mathcal{O}_{n - 1}/J_i \to \mathcal{O}_n/I_i$ dönüşümü birebirdir. $W^{(i)}$'ye bölme gereğince $1, z_n, \dots, z_n^{k - 1}$ kuvvetleri $\mathcal{O}_n/I_i$'yi $\mathcal{O}_{n - 1}$ üzerinde üretir. Demek ki bu dönüşüm sonludur. Tümevarım varsayımı gereğince $z'$'nin birim dönüşüme yakın öyle ortak bir doğrusal değişimi vardır ki her $i$ için bir $\mathcal{O}_{e_i} \to \mathcal{O}_{n - 1}/J_i$ dönüşümü birebir ve sonludur. Bu değişim $z_n$'ye dokunmaz, dolayısıyla $W^{(i)}$, $z_n$'ye göre bir Weierstrass polinomu olarak kalır. $\mathcal{O}_{e_i} \to \mathcal{O}_n/I_i$ bileşkesi birebir ve sonludur ve birinci adım gereğince $e_i$ boyuttur.

*Madde 2.* $j > d$ olsun. 1. madde gereğince $z_j$'nin $\mathcal{O}_n/I$'daki sınıfı $\mathcal{O}_d$ üzerinde tamdır. Demek ki $I$ monik bir $F \in \mathcal{O}_d[z_j]$ polinomu içerir. $I$ tersinir eleman içermediğinden $F(0) = 0$'dır. Demek ki $0$, $z_1, \dots, z_d, z_j$ değişkenlerindeki $F$ için @lem:wprp-hensel içindeki $\lambda_i$ sayılarından biridir. Lemma gereğince $F$, $\mathcal{O}_n$'nin tersinir bir elemanı ile $z_j$'ye göre bir $W_j$ Weierstrass polinomunun çarpımıdır ve $W_j \in I$'dır.
:::

::: example ex:wprp-noether (İki ideal)
$I = (zw)$ olsun. Verilen koordinatlarda $\mathcal{O}_1 = \mathbb{C}\{z\} \to \mathcal{O}_2/I$ birebirdir, ama modül sonlu değildir: $w$'ye göre hiçbir monik polinom $I$'da değildir. $z = z^* + w$'den sonra ideal $w^2 + z^*w$'yi içerir ve $\mathcal{O}_2/I$, $\mathbb{C}\{z^*\}$ üzerinde, tabanı $1, w$ olan bir serbest modüldür.

$I = (w^2, zw)$ olsun. O zaman $w^2 \in I$'dır ve $\mathcal{O}_2/I$, $\mathbb{C}\{z\}$ üzerinde $1$ ve $w$ ile üretilir. $\mathbb{C}\{z\} \to \mathcal{O}_2/I$ dönüşümü birebirdir, dolayısıyla $d = 1$'dir. Ama modül serbest değildir, çünkü onun içinde $z \cdot w = 0$ ve $w \ne 0$'dır. Teorem sonlu der, serbest demez.
:::

::: check chk:wprp-finite
1. $\mathcal{O}_2/(w^3 - z^2w + z^5)$'in halka olarak boyutu nedir? $\mathbb{C}\{z\}$ üzerinde hangi tabanı vardır?
2. @ex:wprp-ideal içindeki $(w^2 - z, zw)$ ideali için neden $d = 0$'dır? $z$'nin ve $w$'nin hangi kuvvetlerini içerir?
:::
