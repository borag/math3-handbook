---
title: "İki tam dizi"
source: content/G13-schemes/10-smooth-morphisms/03-smo-sequences.md
source_hash: "8ffbf4b1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Diziler

Bir $A \to B \to C$ halkalar zinciri üç diferansiyeller modülü verir. Bunlar arasındaki ilişki nedir? Aşağıdaki birinci dizi zincir kuralıdır. İkincisi bir kapalı alt şemayı betimler.

::: theorem thm:smo-sequences (İki tam dizi) {lean="none: this library has only the first exact sequence"}
$A \to B \to C$ halkaların homomorfizmaları olsun.

1. $C$-modüllerinin
$$ C \otimes_B \Omega_{B/A} \xrightarrow{\ \alpha\ } \Omega_{C/A} \to \Omega_{C/B} \to 0, \qquad \alpha(c \otimes db) = c\,db , $$ {#eq:smo-first}
dizisi tamdır. $\alpha$ dönüşümü, ancak ve ancak her $C$-modülü $M$ için her $B \to M$ $A$-türetmesi bir $C \to M$ $A$-türetmesine genişliyorsa birebirdir ve görüntüsü bir direkt toplam terimidir.
2. $C = B/J$ olsun. O zaman $\Omega_{C/B} = 0$'dır ve $C$-modüllerinin
$$ J/J^2 \xrightarrow{\ \beta\ } C \otimes_B \Omega_{B/A} \xrightarrow{\ \alpha\ } \Omega_{C/A} \to 0, \qquad \beta(b) = 1 \otimes db , $$ {#eq:smo-second}
dizisi tamdır. $\beta$ dönüşümü, ancak ve ancak $B/J^2 \to C$ ile bileşkesi birim dönüşüm olan bir $s : C \to B/J^2$ $A$-cebirleri homomorfizması varsa birebirdir ve görüntüsü bir direkt toplam terimidir.
:::

::: proof
*Madde 1.* $\Omega_{C/B}$'nin üreteçleri ve bağıntıları, $\Omega_{C/A}$'nınkilerdir; bunlara $b \in B$ için $db = 0$ bağıntıları eklenir. Demek ki $\Omega_{C/B}$, $\Omega_{C/A}$'nın, $db$'lerin ürettiği alt modüle göre bölüm modülüdür ve bu alt modül $\alpha$'nın görüntüsüdür.

Bir $C \otimes_B \Omega_{B/A} \to M$ doğrusal dönüşümü bir $B \to M$ $A$-türetmesidir ve bir $\Omega_{C/A} \to M$ doğrusal dönüşümü bir $C \to M$ $A$-türetmesidir. $\alpha$ ile bileşke, türetmenin kısıtlamasıdır. $\alpha$ için $\rho\alpha = 1$ olan bir $\rho$ doğrusal dönüşümü varsa $C \otimes_B \Omega_{B/A}$ üzerindeki her $u$ doğrusal dönüşümü $(u\rho)\alpha$'dır, dolayısıyla her türetme genişler. Tersine, $M = C \otimes_B \Omega_{B/A}$ olsun ve $b \mapsto 1 \otimes db$ türetmesini genişletin. Genişleme, $\Omega_{C/A}$ üzerinde $\rho\alpha = 1$ olan bir $\rho$ doğrusal dönüşümüdür.

*Madde 2, tamlık.* Bütün $b \in B$'ler için $d\bar{b} = 0$ olduğundan $\Omega_{C/B} = 0$'dır. $b, b' \in J$ için $1 \otimes d(bb') = \bar{b} \otimes db' + \bar{b}' \otimes db$ elemanı $0$'dır. $c \in B$ ve $b \in J$ için $1 \otimes d(cb) = \bar{c} \otimes db$'dir. Demek ki $\beta$ iyi tanımlı ve doğrusaldır ve $\alpha\beta = 0$'dır. $Q$, $\beta$'nın koçekirdeği olsun. $B \to Q$, $b \mapsto 1 \otimes db$, türetmesi $J$ üzerinde $0$'dır, dolayısıyla bir $C \to Q$ türetmesi ve bir $\Omega_{C/A} \to Q$ doğrusal dönüşümü verir. Bu dönüşüm $Q \to \Omega_{C/A}$'nın tersidir, çünkü ikisi de $db$'lerin sınıflarını korur.

*Madde 2, parçalanma.* $s$ verilsin. $b \in B$ için $D(b) = b - s(\bar{b}) \in J/J^2$ koyun. $B/J^2$ halkasında
$$ D(bb') = bb' - s(\bar{b})s(\bar{b}') = b\,D(b') + s(\bar{b}')\,D(b) = \bar{b}\,D(b') + \bar{b}'D(b) . $$
olur. Demek ki $D$, $b \in J$ için $D(b) = b$ olan bir $B \to J/J^2$ $A$-türetmesidir. $C \otimes_B \Omega_{B/A}$ üzerinde $\rho\beta = 1$ olan bir $\rho$ doğrusal dönüşümü verir. Tersine, $\rho\beta = 1$ olsun ve $D(b) = \rho(1 \otimes db)$ koyun. $B$'den $B/J^2$'ye giden $b \mapsto b - D(b)$ dönüşümü $A$-cebirlerinin bir homomorfizmasıdır, çünkü $D(b)D(b')$ çarpımları $0$'dır. $J$ üzerinde $0$'dır, dolayısıyla $s$'yi verir.
:::

::: example ex:smo-not-injective (Soldaki dönüşümlerin çekirdeği olabilir)
*Birinci dizi.* $k$ herhangi bir cisim ve $B = k[t^2, t^3] \subset C = k[t]$ olsun. $x = t^2$ ve $y = t^3$ ile $B$ halkası $y^2 = x^3$ sivri noktalı eğrisidir. @ex:smo-node-cusp gereğince $C \otimes_B \Omega_{B/k}$ modülünün üreteçleri $dx$, $dy$ ve biricik bağıntısı $t^3(2\,dy - 3t\,dx) = 0$'dır. $\omega = 3t\,dx - 2\,dy$ elemanı bağıntının bir katı değildir, çünkü $t^3$ tersinir değildir. Demek ki $\omega \neq 0$'dır. Ama $\Omega_{C/k}$'de $\alpha(\omega) = 3t \cdot 2t\,dt - 2 \cdot 3t^2dt = 0$'dır.

*İkinci dizi.* $C = k[x]/(x^2)$ ve $J = (x^2) \subset B = k[x]$ olsun. O zaman $J/J^2$, $C$ üzerinde serbesttir, tabanı $x^2$'dir ve $\beta(x^2) = 2x\,dx$'tir. Demek ki $x^3$'ün sınıfı $0$ değildir, ama $\beta(x^3) = 2x^2dx = 0$'dır.
:::

Birinci türden çekirdek sivri noktalı eğrinin kendisi üzerinde görülür. $\Omega_{B/k}$'de şunu ele alın:
$$ \omega = 3y\,dx - 2x\,dy, \qquad y\,\omega = 3x^3dx - x(2y\,dy) = 3x^3dx - 3x^3dx = 0 . $$ {#eq:smo-torsion}
Yine de $\omega \neq 0$'dır. Aksi hâlde bir $c \in B$ için $(3y, -2x) = c\,(-3x^2, 2y)$ olurdu. $k(t)$'de bu $c = -1/t$'yi verir: $k$'de $2 \neq 0$ ise ikinci bileşenden, $2 = 0$ ise birinciden. Ama $-1/t \notin B$'dir. Demek ki $B$ bir tamlık bölgesi olduğu hâlde $\Omega_{B/k}$'nin bir burulma elemanı vardır. $k(t) \otimes \Omega_{B/k}$'ye giden dönüşüm onu sıfırlar.

## Yerelleştirme ve taban değişimi

::: proposition prop:smo-base-change (Yerelleştirme ve taban değişimi) {lean="none: this library has the base change in part 3, but not the localizations in parts 1 and 2"}
$A \to B$ halkaların bir homomorfizması olsun.

1. $T$, $B$'nin çarpımsal bir alt kümesi olsun. O zaman $T^{-1}\Omega_{B/A} \to \Omega_{T^{-1}B/A}$ bir izomorfizmadır.
2. $A \to A_1$, $A \to B$'nin üzerinden çarpanlandığı, $A$'nın bir yerelleştirmesi olsun. O zaman $\Omega_{B/A} = \Omega_{B/A_1}$'dir.
3. $A \to A'$ herhangi bir homomorfizma ve $B' = A' \otimes_A B$ olsun. O zaman $A' \otimes_A \Omega_{B/A} \to \Omega_{B'/A'}$, $a' \otimes db \mapsto a'\,d(1 \otimes b)$, bir izomorfizmadır.
:::

::: proof
1. $C = T^{-1}B$, $M$ bir $C$-modülü ve $D : B \to M$ bir $A$-türetmesi olsun. $B \to C \oplus M$, $b \mapsto (b, D(b))$, homomorfizması her $t \in T$'yi tersinir bir elemana gönderir, çünkü $(t, m)$'nin tersi $(t^{-1}, -t^{-2}m)$'dir. Demek ki yalnız bir biçimde $C$'ye genişler ve $D$ yalnız bir biçimde $C$'nin bir türetmesine genişler. @thm:smo-sequences gereğince $\alpha$ birebirdir. $\Omega_{C/B}$ koçekirdeği $0$'dır, çünkü onun içinde $0 = d(t \cdot t^{-1}) = t\,d(t^{-1})$'dir.
2. $a \in A$, $A_1$'de tersinir olsun. O zaman $\Omega_{B/A}$'da $0 = d(a \cdot a^{-1}) = a\,d(a^{-1})$'dir. Demek ki $d$, $A_1$'in görüntüsü üzerinde zaten $0$'dır.
3. $B$'nin $A$ üzerindeki bir sunumu, aynı Jacobi matrisiyle, $B'$'nün $A'$ üzerindeki bir sunumudur. @prop:smo-jacobian önermesini uygulayın.
:::

3\. madde $\Omega$'nın liflerinin morfizmanın lifleri üzerinde hesaplanabileceğini söyler. $\mathbb{Z}[i]$ ve $A' = \mathbb{F}_p$ için, $p$ tek sayı ise $\Omega = 0$ elde ederiz. $p = 2$ için $\mathbb{F}_2[x]/(x^2 + 1)$'i, yani kendisi üzerinde rankı $1$ olan bir serbest modülü elde ederiz.

::: check chk:smo-sequences
1. $\mathbb{Z} \to \mathbb{Z}[x] \to \mathbb{Z}[x, y]$ için @eq:smo-first dizisini hesaplayın. Parçalanır mı?
2. $A = k$, $B = k[x]$ ve $J = (x)$ için @eq:smo-second dizisini hesaplayın. Bir $s$ dönüşümü verin.
3. $p$ bir asal olsun. $\mathbb{Z}/p^2 \to \mathbb{F}_p$'nin bir $s$ kesiti olmadığını gösterin. $A = B = \mathbb{Z}$ ve $J = (p)$ için $\beta$ nedir?
4. $n \ge 1$ ile $B = k[x]/(x^n)$ olsun. $k$'nin hangi karakteristikleri için $\Omega_{B/k}$, $B$ üzerinde rankı $1$ olan bir serbest modüldür?
:::
