---
title: p ve p kare mertebeli gruplar
source: content/A3-groups/12-small-groups/02-cls-prime-squares.md
source_hash: "8488aa26"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Mertebesi 1 olan tek bir grup vardır: aşikâr grup $\{e\}$. Mertebe 2 için yalnızca bir tablo mümkündür: $a \neq e$ elemanı $a^2 = e$ sağlamalıdır, çünkü $a^2 = a$ olsaydı $a = e$ olurdu. Mertebe 4 için iki tablo vardır. Bir elemanın mertebesi 4 ise grup devirlidir. Değilse her $g$ elemanı $g^2 = e$ sağlar ve böyle bir grup değişmelidir (@exr:grp-exponent-two). Tablosu, $\mathbb{Z}/2 \times \mathbb{Z}/2$ tablosudur: bir kutunun üç ekseni etrafındaki yarım dönüşlerle elde edilen dönmeler. Bu kısım aynı işi her $p$ asalı ve her $p^2$ karesi için yapar.

## Asal mertebeler

::: proposition prop:cls-prime (Asal mertebeli gruplar)
$p$ bir asal olsun. Mertebesi $p$ olan her grup $\mathbb{Z}/p$ ile izomorftur. Mertebe profili $1{:}1 \ p{:}(p-1)$'dir.
:::

::: proof
$|G| = p$ olsun. @cor:cos-prime-order gereğince $G$ devirlidir. $g$, $G$'yi üretsin. $\mathbb{Z}/p \to G$, $k \mapsto g^k$ dönüşümü $g^p = e$ olduğu için iyi tanımlıdır, üs kuralları gereğince bir homomorfizmadır ve örtendir. İki kümenin de $p$ elemanı vardır, bu yüzden dönüşüm birebir örtendir. Lagrange teoremi gereğince $e$ dışındaki her elemanın mertebesi $p$'dir.
:::

::: lean prop:cls-prime
:::

Böylece 2, 3, 5, 7, 11 ve 13 mertebelerinin her biri bir grup verir. Asal mertebeli bir grubun $\{e\}$ ve kendisi dışında alt grubu yoktur, çünkü bir alt grubun mertebesi $p$'yi böler.

## p kare mertebeler

::: proposition prop:cls-p-squared (p kare mertebeli gruplar) {lean="none: Lean proves only that a group of order p squared is abelian, and that it is cyclic or every element has g^p = e. The two isomorphism types, the fact that the group is exactly one of them, and the order profiles are not proved"}
$p$ bir asal olsun. Mertebesi $p^2$ olan her grup, $\mathbb{Z}/p^2$ ve $\mathbb{Z}/p \times \mathbb{Z}/p$ gruplarından tek birine izomorftur. Mertebe profilleri şunlardır:
$$ \mathbb{Z}/p^2 : \ 1{:}1 \ \ p{:}(p - 1) \ \ p^2{:}(p^2 - p), \qquad \mathbb{Z}/p \times \mathbb{Z}/p : \ 1{:}1 \ \ p{:}(p^2 - 1). $$ {#eq:cls-p-squared-profiles}
:::

::: proof
$|G| = p^2$ olsun. @cor:act-order-p-squared gereğince $G$ değişmelidir. @prop:fab-count-p-power gereğince mertebesi $p^2$ olan $p(2) = 2$ değişmeli grup vardır; bunlar $2$ ve $1 + 1$ bölüntülerine karşılık gelen $\mathbb{Z}/p^2$ ve $\mathbb{Z}/p \times \mathbb{Z}/p$ gruplarıdır. $\mathbb{Z}/p^2$ grubunun profili @prop:cos-phi-sum sonucundan gelir: mertebesi $p$ olan $\varphi(p) = p - 1$ eleman ve mertebesi $p^2$ olan $\varphi(p^2) = p^2 - p$ eleman vardır. $\mathbb{Z}/p \times \mathbb{Z}/p$ grubunda her $x$ elemanı $px = 0$ sağlar, bu yüzden $0$ dışındaki her elemanın mertebesi $p$'dir. İki profil farklıdır, çünkü yalnızca ilkinde mertebesi $p^2$ olan elemanlar vardır.
:::

$p = 2$ için mertebesi 4 olan iki grup şunlardır: profili $1{:}1 \ 2{:}1 \ 4{:}2$ olan $\mathbb{Z}/4$ ve profili $1{:}1 \ 2{:}3$ olan $\mathbb{Z}/2 \times \mathbb{Z}/2$. İkincisine çoğu zaman Klein dörtlü grubu $V_4$ denir. Onunla birçok biçimde karşılaşırsınız:

- kare olmayan bir dikdörtgenin simetrileri: birim eleman, yarım dönüş ve eksenlere göre iki yansıma;
- üç farklı kenar uzunluğu olan bir kutunun üç ekseninden biri etrafındaki yarım dönüşle elde edilen dönmeler;
- $3^2 = 5^2 = 7^2 = 1$ olan $U(8) = \{1, 3, 5, 7\}$ grubu;
- $A_4$ grubunun $\{e, (1\ 2)(3\ 4), (1\ 3)(2\ 4), (1\ 4)(2\ 3)\}$ alt grubu.

$U(5) = \{1, 2, 3, 4\}$ grubu öbür gruptur: $2^2 = 4$ olduğundan $2$'nin mertebesi 4'tür ve $U(5) \cong \mathbb{Z}/4$.

$p = 3$ için mertebesi 9 olan iki grup şunlardır: profili $1{:}1 \ 3{:}2 \ 9{:}6$ olan $\mathbb{Z}/9$ ve profili $1{:}1 \ 3{:}8$ olan $\mathbb{Z}/3 \times \mathbb{Z}/3$. İkincisi, bir kenardan çıkıp karşı kenardan geri döndüğünüz $3 \times 3$ bir ızgaranın ötelemelerinin grubudur.

İspat, $G$'nin değişmeli olduğunu göstermek için sınıf denklemini, @cor:act-order-p-squared aracılığıyla kullandı. $p = 2$ için bu kısmın başındaki akıl yürütme sonucu onsuz verir. $p = 3$ için elemanlarla yapılan ikinci bir akıl yürütme vardır. Mertebesi 9 olan elemanı bulunmayan bir grubun, mertebesi 3 olan dört alt grupta yer alan sekiz elemanı vardır ve @exr:cls-order-nine bunun değişmeli olduğunu gösterir.

::: check chk:cls-prime-squares
1. $\mathbb{Z}/25$ ve $\mathbb{Z}/5 \times \mathbb{Z}/5$ gruplarının mertebe profilini bulun.
2. $U(10)$ grubu $\mathbb{Z}/4$ ile mi, yoksa $\mathbb{Z}/2 \times \mathbb{Z}/2$ ile mi izomorftur? $U(12)$ için de yanıtlayın.
3. $\mathbb{Z}/p \times \mathbb{Z}/p$ grubunun mertebesi $p$ olan kaç alt grubu vardır?
:::
