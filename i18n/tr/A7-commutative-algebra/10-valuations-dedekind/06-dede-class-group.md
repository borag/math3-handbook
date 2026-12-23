---
title: "İdeal sınıf grubu"
source: content/A7-commutative-algebra/10-valuations-dedekind/06-dede-class-group.md
source_hash: "bc85e6a4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sıfırdan farklı her sayı bir esas ideal verir ve $\mathbb{Z}[\sqrt{-5}]$'in $P$ ideali, bazı ideallerin bu yolla ortaya çıkmadığını gösterir. Aradaki fark bir gruptur.

::: definition def:dede-class-group (İdeal sınıf grubu)
$A$, kesirler cismi $K$ olan bir Dedekind bölgesi olsun. $\operatorname{Cl}(A)$ **ideal sınıf grubu** (ideal class group), $A$'nın sıfırdan farklı kesirli ideallerinin grubunun, $\alpha \in K^\times$ ile esas olan $\alpha A$'ların alt grubuna göre bölüm grubudur. $I$'nın sınıfını $[I]$ ile gösteriyoruz.
:::

::: lean def:dede-class-group
:::

Demek ki ancak ve ancak bir $\alpha \in K^\times$ için $J = \alpha I$ ise $[I] = [J]$ olur. Bir ortak paydayla çarpmak, her sınıfın $A$'nın bir idealini içerdiğini gösterir.

::: proposition prop:dede-class-trivial (Aşikâr sınıf grubu)
Bir $A$ Dedekind bölgesi için aşağıdakiler denktir: $\operatorname{Cl}(A)$ aşikârdır; $A$ bir esas ideal bölgesidir; $A$ bir tek türlü çarpanlama bölgesidir.
:::

::: proof
İlk ikisi çakışır, çünkü sıfırdan farklı ideallerin hepsi ancak ve ancak sıfırdan farklı kesirli ideallerin hepsi esas ise esastır. Bir esas ideal bölgesi, bir tek türlü çarpanlama bölgesidir (A4, @thm:ufd-pid-ufd). $A$ bir tek türlü çarpanlama bölgesi ve $\mathfrak{p}$ sıfırdan farklı bir asal olsun. $\mathfrak{p}$'nin sıfırdan farklı bir elemanı asal elemanların bir çarpımıdır, dolayısıyla bunlardan biri, $\pi$, $\mathfrak{p}$ içindedir. $(\pi)$ ideali sıfırdan farklı bir asaldır, dolayısıyla maksimaldir ve $\mathfrak{p} = (\pi)$ olur. @thm:dede-factorization gereğince sıfırdan farklı her ideal esas ideallerin bir çarpımıdır.
:::

::: lean prop:dede-class-trivial
:::

Bir cismin, $\mathbb{Z}$'nin, $\mathbb{Z}[i]$'nin, $k[x]$'in ve her DVR'nin sınıf grubu aşikârdır. Sıradaki amaç $\mathbb{Z}[\sqrt{-5}]$'in sınıf grubudur.

## Bir idealin normu

Bir $A$ Dedekind bölgesinin sıfırdan farklı bir $I$ ideali için $N(I)$, $A/I$'nın elemanlarının sayısı olsun. Norm, idealler üzerine soruları tam sayılar üzerine sorulara dönüştürür.

::: lemma lem:dede-norm (Norm çarpımsaldır)
1. $A$, sıfırdan farklı her $\mathfrak{p}$ asalı için $A/\mathfrak{p}$ sonlu olan bir Dedekind bölgesi olsun. O zaman sıfırdan farklı bütün $I$, $J$ idealleri için $N(I)$ sonludur ve $N(IJ) = N(I)N(J)$ olur.
2. $d$ tam kare olmamak üzere $A = \mathbb{Z}[\sqrt d]$ olsun. O zaman sıfırdan farklı her $\alpha \in A$ için $\alpha A$'nın $A$ içindeki indeksi $|N(\alpha)|$'dır.
:::

::: proof
1. @thm:dede-factorization gereğince sıfırdan farklı bir $\mathfrak{p}$ asalı için $N(I\mathfrak{p}) = N(I)N(\mathfrak{p})$ olduğunu göstermek yeter. Bu, $I/I\mathfrak{p}$'nin $N(\mathfrak{p})$ elemanı olduğu anlamına gelir. $I/I\mathfrak{p}$, $A/\mathfrak{p}$ cismi üzerinde bir vektör uzayıdır ve çarpanlara tek türlü ayrılış gereğince $0$ değildir. $I\mathfrak{p} \subseteq J \subseteq I$ olan bir $J$ ideali $\mathfrak{p} \subseteq I^{-1}J \subseteq A$ verir, dolayısıyla $J$, $I\mathfrak{p}$ ya da $I$'dır. O hâlde $I/I\mathfrak{p}$'nin boyutu $1$'dir.
2. $\alpha = a + b\sqrt d$ için $1$, $\sqrt d$ taban elemanları $\alpha$ ile çarpma altında $a + b\sqrt d$'ye ve $bd + a\sqrt d$'ye gider. Determinant $a^2 - db^2 = N(\alpha)$'dır. Tam sayı elemanlı bir matrisin görüntüsünün indeksi, $0$ olmadığında, Smith normal biçimi gereğince (A4, @thm:snf-smith) determinantının mutlak değeridir.
:::

::: lean lem:dede-norm
:::

$N(I) = n$ ise $A/I$ içinde $n \cdot 1 = 0$, dolayısıyla $n \in I$ olur ve $I$, $(n)$'yi böler. Demek ki normu küçük olan idealleri bulmak için asal sayıları çarpanlara ayırırız.

::: proposition prop:dede-quadratic-primes ($\mathbb{Z}[\sqrt d]$ içinde asal sayılar)
$d \ne 0, 1$, $d \equiv 2, 3 \pmod 4$ olan karesiz bir tam sayı, $A = \mathbb{Z}[\sqrt d]$ ve $p$ bir asal sayı olsun.

1. Bir $r$ tam sayısı için $r^2 \equiv d \pmod p$ ise $\mathfrak{p} = (p, \sqrt d - r)$ ve $\mathfrak{p}' = (p, \sqrt d + r)$, normu $p$ olan asallardır ve $(p) = \mathfrak{p}\mathfrak{p}'$ olur. Bunlar ancak ve ancak $p \mid 2r$ ise eşittir.
2. $d$, $p$ modülünde bir kare değilse $(p)$, normu $p^2$ olan bir asaldır.
:::

::: proof
@prop:intx-quadratic gereğince $A$ tam kapalıdır, dolayısıyla bir Dedekind bölgesidir ve $A/(p) \cong \mathbb{F}_p[x]/(x^2 - d)$ olur.

1. $\sqrt d$'yi $r$'ye göndermek, çekirdeği $\mathfrak{p}$ olan bir $A \to \mathbb{F}_p$ halka homomorfizması tanımlar, dolayısıyla $\mathfrak{p}$, normu $p$ olan bir asaldır. Aynısı $-r$ ile $\mathfrak{p}'$ için geçerlidir. $\mathfrak{p}\mathfrak{p}'$ çarpımı, hepsi $(p)$ içinde olan $p^2$, $p(\sqrt d + r)$, $p(\sqrt d - r)$ ve $d - r^2$ ile üretilir. $\mathfrak{p}\mathfrak{p}'$'nün de $(p)$'nin de normu $p^2$'dir, dolayısıyla bunlar eşittir. $\mathfrak{p} = \mathfrak{p}'$ ise $2r \in \mathfrak{p} \cap \mathbb{Z} = p\mathbb{Z}$ olur. $p \mid 2r$ ise $\sqrt d + r = (\sqrt d - r) + 2r \in \mathfrak{p}$ olur ve idealler çakışır.
2. $x^2 - d$ polinomu $\mathbb{F}_p$ üzerinde indirgenemezdir, dolayısıyla $A/(p)$, $p^2$ elemanlı bir cisimdir.
:::

::: lean prop:dede-quadratic-primes
:::

::: algorithm alg:dede-factor ($\mathbb{Z}[\sqrt d]$ içinde $(p)$'nin asal çarpanları)
Girdi: bir $p$ asal sayısı ve karesiz bir $d \ne 0, 1$. Çıktı: tekrarlarıyla birlikte $(p)$'nin asal çarpanları ya da $\mathbb{Z}[\sqrt d]$ tam kapalı değilse bir hata.

```go file=examples/A7/dedekind/dedekind.go region=factor
if mod(d, 4) == 1 {
    return nil, fmt.Errorf("Z[√%d] is not integrally closed", d)
}
for r := int64(0); r < p; r++ {
    if mod(r*r-d, p) == 0 { // a root r of x^2 - d modulo p
        one := Generated(d, Elem{p, 0}, Elem{-r, 1})
        two := Generated(d, Elem{p, 0}, Elem{r, 1})
        return []Ideal{one, two}, nil // equal when 2r = 0 modulo p
    }
}
return []Ideal{Generated(d, Elem{p, 0})}, nil // no root: (p) is prime
```
:::

$d \equiv 1 \pmod 4$ için $\mathbb{Z}[\sqrt d]$ halkası bir Dedekind bölgesi değildir ve çarpanlara ayırma $2$'de bozulur. $2$'yi içeren biricik asal $I = (2, 1 + \sqrt d)$'dir. $(1 + \sqrt d)^2 = 2(1 + \sqrt d) + (d - 1)$ ve $4 \mid d - 1$ olduğundan $I^2 = 2I$ buluruz. $(2)$ asalların bir çarpımı olsaydı $I$'nın bir kuvveti olurdu. Ama $I$ ve $I^2 = 2I$'nın indeksleri $2$ ve $8$'dir, $(2)$'nin indeksi ise $4$'tür.

## $\mathbb{Z}[\sqrt{-5}]$'in sınıf grubu

$\mathbb{Z}[\sqrt{-5}]$'e karmaşık düzlemde bakın. Sıfırdan farklı bir $I$ ideali bir kafestir ve $\alpha$'nın mutlak değerinin karesi $N(\alpha)$'dır. $d > 0$ olan $\mathbb{Z}[\sqrt d]$ içinde norm bir mutlak değerin karesi değildir, dolayısıyla aşağıdaki argüman yalnızca $d < 0$'ı kapsar. Bir kafesin *alanı*, bir taban üzerindeki paralelkenarın alanıdır. Halkanın tamamı için $\sqrt 5$, $I$ için $\sqrt 5\,N(I)$'dır.

::: lemma lem:dede-short-vector (Bir kafeste kısa bir vektör)
$\Lambda = \mathbb{Z}\alpha_1 + \mathbb{Z}\alpha_2 \subset \mathbb{C}$, alanı $\Delta > 0$ olan bir kafes olsun. Mutlak değeri en küçük olan, sıfırdan farklı bir $\alpha \in \Lambda$, $|\alpha|^2 \le \frac{2}{\sqrt 3}\Delta$ eşitsizliğini sağlar.
:::

::: proof
$\alpha$ en kısa olduğundan $m \ge 2$ için $\alpha/m \notin \Lambda$'dır. Demek ki $\alpha_1, \alpha_2$ tabanındaki koordinatları aralarında asaldır ve $\alpha$, $\Lambda$'nın bir $\alpha, \beta$ tabanının parçasıdır. $h$, $\beta$'nın $\mathbb{R}\alpha$ doğrusuna uzaklığı olsun, dolayısıyla $\Delta = |\alpha|h$'dir. $\beta$'ya $\alpha$'nın bir katını ekleyerek, $\beta$'dan doğruya inen dikmenin ayağının $0$'a uzaklığının en çok $|\alpha|/2$ olduğunu varsayabiliriz. O zaman
$$ |\alpha|^2 \le |\beta|^2 \le \tfrac14|\alpha|^2 + h^2 , $$
olur, dolayısıyla $h \ge \frac{\sqrt 3}{2}|\alpha|$ ve $\Delta = |\alpha|h \ge \frac{\sqrt 3}{2}|\alpha|^2$ olur.
:::

::: lean lem:dede-short-vector
:::

Demek ki $\mathbb{Z}[\sqrt{-5}]$'in sıfırdan farklı her $I$ ideali, şu koşulu sağlayan, sıfırdan farklı bir $\alpha$ içerir:
$$ N(\alpha) \le \frac{2}{\sqrt 3}\sqrt 5\,N(I) < 3N(I) , $$ {#eq:dede-short-bound}
çünkü $2\sqrt 5/\sqrt 3 = \sqrt{20/3} < 3$'tür. @fig:dede-lattice-bound, $I = Q$ durumunu gösterir.

::: figure fig:dede-lattice-bound {fig=a7-dede-lattice-bound width=0.62}
Bir kafes olarak $Q$ ideali ve $0$ çevresindeki $r$ yarıçaplı disk; burada $r^2 = \sqrt{20/3} \cdot N(Q)$ yaklaşık $7.75$'tir. Sınır, diskte $Q$'nun sıfırdan farklı bir noktası olduğunu garanti eder. En kısa olanlar, normu $6$ olan $\pm(1 + \sqrt{-5})$'tir.
:::

::: proposition prop:dede-class-z-sqrt-5 ($\mathbb{Z}[\sqrt{-5}]$'in sınıf grubu)
$\mathbb{Z}[\sqrt{-5}]$'in sınıf grubunun mertebesi $2$'dir. Grup, $P = (2, 1 + \sqrt{-5})$'in sınıfıyla üretilir.
:::

::: proof
$A = \mathbb{Z}[\sqrt{-5}]$ olsun ve bir sınıf alın. $I$, $A$'nın ters sınıftaki bir ideali olsun. $\alpha \in I$'yı @eq:dede-short-bound içindeki gibi seçin ve $J = \alpha I^{-1}$ koyun. $\alpha A \subseteq I$ olduğundan bu, $A$'nın bir idealidir ve verilen sınıftadır. $IJ = \alpha A$ eşitliğinden ve @lem:dede-norm lemmasından $N(J) = N(\alpha)/N(I) < 3$ buluruz. $N(J) = 1$ ise $J = A$'dır. $N(J) = 2$ ise $J$, $(2) = P^2$'yi böler, dolayısıyla $J = P$ olur. Demek ki her sınıf $[A]$ ya da $[P]$'dir.

Bu ikisi farklıdır. $P$'nin bir üretecinin normu $2$ olurdu, oysa $a^2 + 5b^2 = 2$'nin tam sayılarda çözümü yoktur.
:::

::: lean prop:dede-class-z-sqrt-5
:::

İspat bir yöntemdir: @fig:dede-class-group, normu küçük olan idealleri bununla sınıflara ayırır. $I$ ve $J$'nin hiçbiri esas değilse $IJ$ esastır. @eq:dede-four-products içinde her esas idealin, $P$'nin sınıfından çift sayıda çarpanı vardır. $\mathbb{Z}[\sqrt{-5}]$'in indirgenemez bir sayısı ya esas bir asal ideal ya da esas olmayan iki asalın bir çarpımını verir.

::: figure fig:dede-class-group {fig=a7-dede-class-group width=0.9}
$\mathbb{Z}[\sqrt{-5}]$'in normu en çok $10$ olan bütün idealleri, sınıflarına göre ayrılmış. Solda, bir üreteçle, esas olanlar. Sağda $P$'nin sınıfı; burada $S = (7, \sqrt{-5} - 3)$ ve $S' = (7, \sqrt{-5} + 3)$'tür. Kesikli çizgi $2$ normunun yukarısındadır: @prop:dede-class-z-sqrt-5 gereğince her sınıfın onun aşağısında zaten bir ideali vardır.
:::

Normu bir $p$ asalı olan bir ideal için test tek bir denklemdir: bu ideal ancak ve ancak $a^2 + 5b^2 = p$'nin bir çözümü varsa esastır. Çözümü varsa $a \pm b\sqrt{-5}$'in ürettiği idealler, normu $p$ olan asallardır ve @prop:dede-quadratic-primes gereğince başkası yoktur.

::: algorithm alg:dede-principal ($\mathbb{Z}[\sqrt{-5}]$ içinde normu $p$ olan esas asallar)
Girdi: bir $p$ asal sayısı. Çıktı: varsa, normu $p$ olan bir $a + b\sqrt{-5}$ sayısı.

```go file=examples/A7/dedekind/dedekind.go region=principal
for b := int64(0); 5*b*b <= p; b++ {
    for a := int64(0); a*a+5*b*b <= p; a++ {
        if a*a+5*b*b == p {
            return Elem{a, b}, true // a + b√-5 has norm p
        }
    }
}
return Elem{}, false
```
:::

Testler $p = 5$ için $\sqrt{-5}$, $p = 29$ için $3 + 2\sqrt{-5}$ üretecini bulur, $2$, $3$, $7$ ve $23$ için ise hiç üreteç bulmaz. Minkowski'nin kafes noktaları hakkındaki teoremi, argümanı her sayı cismine genişletir ve $\mathcal{O}_L$'nin sınıf grubunun her zaman sonlu olduğunu gösterir. Bu, T2 Cebirsel Sayı Teorisi'nin bir teoremidir. Başka Dedekind bölgeleri için sınıf grubu sonsuz olabilir.

::: check chk:dede-class-group
1. $PQ$ esas mıdır? $PQQ'$ esas mıdır?
2. $Q^2$'nin esas olduğunu gösterin ve bir üretecini bulun.
3. İspat $\mathbb{Z}[i]$ için $N(J)$'ye hangi sınırı verir? Bu, $\operatorname{Cl}(\mathbb{Z}[i])$ hakkında ne söyler?
:::
