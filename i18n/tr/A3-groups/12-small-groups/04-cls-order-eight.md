---
title: 8. mertebe
source: content/A3-groups/12-small-groups/04-cls-order-eight.md
source_hash: "6b05b229"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

8\. mertebe, değişmeli olmayan ve dihedral olmayan bir grubun bulunduğu ilk mertebedir. @fig:cls-profiles-eight, tanıdığınız beş grubun profillerini gösterir. Hepsi birbirinden farklıdır, bu yüzden bu beş grubun hiçbir ikisi izomorf değildir. Bu kısım, 8. mertebeden her grubun bunlardan biri olduğunu ispatlar.

::: figure fig:cls-profiles-eight {fig=a3-cls-profiles-eight width=0.95}
8\. mertebeden beş grubun mertebe profilleri. Her çubuk, $d = 1, 2, 4, 8$ mertebeli elemanları sayar. Mavi grafikler değişmeli gruplara, turuncu grafikler değişmeli olmayan gruplara aittir. 2. mertebeden eleman sayısı 1, 3, 7, 5 ve 1'dir. 2. mertebeden tek elemanı olan iki grup, 8. mertebeden elemanlarda birbirinden ayrılır.
:::

## Kuaterniyon grubu

Beş grup içinde en az tanıdık olanı $Q_8$'dir. Elemanları $\pm 1$, $\pm i$, $\pm j$ ve $\pm k$'dir ve @def:cos-quaternion içindeki kurallara uyar. @fig:cls-q8-units bunları hatırlamanın bir yolunu verir. $i$, $j$ ve $k$'yi $i \to j \to k \to i$ okları olan bir çembere yerleştirin. Bunlardan ikisinin ok yönündeki çarpımı üçüncüsüdür, oklara ters yöndeki çarpımı ise üçüncünün eksilisidir: $ij = k$ ve $ji = -k$.

::: figure fig:cls-q8-units {fig=a3-cls-q8-units width=0.9}
Kuaterniyon grubu. (a) Çarpım kuralı: $ij = k$, $jk = i$, $ki = j$ ve oklara ters yönde işaret değişir. (b) $i$, $j$, $k$'nin her biri 4. mertebeden $\{1, u, -1, -u\}$ devirli alt grubunu üretir ve bu grup $1 \to u \to -1 \to -u \to 1$ biçiminde bir eşkenar dörtgen olarak çizilmiştir. Üçü de $1$ ve $-1$ elemanlarını paylaşır.
:::

$-1$ elemanı 2. mertebeden tek elemandır ve 4. mertebeden $\langle i \rangle$, $\langle j \rangle$ ve $\langle k \rangle$ alt gruplarının üçü de onu içerir. Böylece $Q_8$'in altı alt grubu vardır: $\{1\}$, $\{\pm 1\}$, 4. mertebeden üç alt grup ve $Q_8$. $Q_8$ değişmeli olmadığı hâlde bunların her biri normaldir: 4. mertebeden bir alt grubun indeksi 2'dir ve $\{\pm 1\}$ merkezdir.

## Sınıflandırma

::: theorem thm:cls-order-eight (8. mertebeden gruplar)
8\. mertebeden her grup, aşağıdakilerden tek biriyle izomorftur:
$$ \mathbb{Z}/8, \qquad \mathbb{Z}/4 \times \mathbb{Z}/2, \qquad \mathbb{Z}/2 \times \mathbb{Z}/2 \times \mathbb{Z}/2, \qquad D_4, \qquad Q_8 . $$
:::

::: proof
Beş grubun profilleri şunlardır:
$$ 1{:}1 \ 2{:}1 \ 4{:}2 \ 8{:}4, \quad 1{:}1 \ 2{:}3 \ 4{:}4, \quad 1{:}1 \ 2{:}7, \quad 1{:}1 \ 2{:}5 \ 4{:}2, \quad 1{:}1 \ 2{:}1 \ 4{:}6 , $$
Hepsi farklıdır, bu yüzden hiçbir ikisi izomorf değildir. Geriye, 8. mertebeden her $G$ grubunun bunlardan biriyle izomorf olduğunu göstermek kalır.

$G$ değişmeliyse @prop:fab-count-p-power gereğince $p(3) = 3$ değişmeli gruptan biridir: $\mathbb{Z}/8$, $\mathbb{Z}/4 \times \mathbb{Z}/2$ ve $(\mathbb{Z}/2)^3$. Bunların her biri $3$, $2 + 1$ ve $1 + 1 + 1$ bölüntülerinden birine karşılık gelir.

$G$ değişmeli olmasın. O zaman $G$'nin 8. mertebeden elemanı yoktur, çünkü böyle bir eleman $G$'yi üretirdi. Her elemanın $g^2 = e$ eşitliğini sağlaması olanaksızdır, çünkü o zaman $G$ değişmeli olurdu (@exr:grp-exponent-two). Lagrange teoremine göre mertebeler 1, 2 ya da 4'tür, dolayısıyla 4. mertebeden bir $x$ elemanı vardır. $N = \langle x \rangle$ olsun. İndeksi 2'dir, bu yüzden normaldir. $N$ içinde olmayan herhangi bir $y$ alın. O zaman $G = N \cup N y$ olur ve her eleman $0 \leq m < 4$ ve $0 \leq n \leq 1$ için $x^m y^n$ biçimindedir.

$N$ normal olduğundan $y x y^{-1}$ elemanı $N$ içindedir ve 4. mertebedendir, yani $x$ ya da $x^3$'tür. $x$ olsaydı $y$, $x$ ile değişmeli olurdu ve $x$ ile $y$, $G$'yi ürettiği için $G$ değişmeli olurdu. Demek ki $y x y^{-1} = x^{-1}$, yani $y x = x^{-1} y$.

@lem:cos-index-two-squares gereğince $y^2 \in N$. $y^2$ elemanı $y$ ile değişmelidir, bu yüzden $y y^2 y^{-1} = y^2$. Ama $y$ ile eşleme $N$'nin her elemanını tersine götürür, bu yüzden $y^2 = y^{-2}$ ve $y^4 = e$ olur. $N$ içinde kendi tersine eşit olan elemanlar $e$ ve $x^2$'dir. Böylece iki durum vardır.

1. *$y^2 = e$.* $x^4 = e$, $y^2 = e$ ve $y x = x^{-1} y$ kuralları, $x^m y^n$ biçimindeki herhangi iki elemanın çarpımını $x^{m'} y^{n'}$ biçiminde verir. $D_4$'ün $r$ ve $s$ elemanları da aynı üç kuralı sağlar (@prop:pres-dihedral). Bu yüzden $x^m y^n \mapsto r^m s^n$ dönüşümü çarpımları korur ve birebir örtendir, yani $G \cong D_4$.
2. *$y^2 = x^2$.* Kurallar şimdi $x^4 = e$, $y^2 = x^2$ ve $y x = x^{-1} y$'dir. $Q_8$'de $i$ ve $j$ elemanları bunları sağlar: $i^4 = 1$, $j^2 = -1 = i^2$ ve $j i = -k = i^{-1} j$, çünkü $i^{-1} j = -ij = -k$. 1. durumdaki gibi $x^m y^n \mapsto i^m j^n$ bir izomorfizmadır ve $G \cong Q_8$.
:::

İspat, 8. mertebeden bir grubu iki üreteç arasındaki birkaç bağıntıya indirger. 1. durum, $D_4$'ün $\langle x, y \mid x^4, y^2, (yx)^2 \rangle$ sunumudur ve 2. durum, @exr:pres-quaternion alıştırmasındaki $Q_8$ sunumudur. $y^2 \in \{e, x^2\}$ olmasını zorlayan adım yalnızca $y$ ile eşlemenin $N$'yi tersine götürmesini kullanır.

## Alt gruplar

Beş grup alt gruplarıyla da birbirinden ayrılır ve @fig:cls-lattices-eight bunları çizer. Devirli $\mathbb{Z}/8$ grubunun 1, 2, 4, 8 mertebelerinin her birinden bir alt grubu vardır (@thm:cos-cyclic-subgroups). En çok alt grup $(\mathbb{Z}/2)^3$ grubundadır. 2. mertebeden yedi elemanının her biri 2. mertebeden bir alt grup verir ve 4. mertebeden alt gruplar, $\mathbb{Z}/2$ cismi üzerindeki $(\mathbb{Z}/2)^3$ vektör uzayının yedi düzlemidir.

::: figure fig:cls-lattices-eight {fig=a3-cls-lattices-eight width=0.95}
8\. mertebeden beş grubun alt grupları; satırlar 1, 2, 4, 8 mertebelerine göredir. Birinin ötekindeki indeksi 2 ise iki alt grubu bir çizgi birleştirir. Alt grup sayıları 4, 8, 16, 10 ve 6'dır. Aşikâr grup ve grubun kendisi mavidir.
:::

4, 8, 16, 10, 6 alt grup sayıları da birbirinden farklıdır, bu yüzden beş grubun izomorf olmadığının ikinci bir ispatını verirler. Bunları elle hesaplamak profili hesaplamaktan daha zordur ve `smallgroups` paketi bunları sayar.

::: check chk:cls-order-eight
1. Bir karenin sekiz simetrisinden $D_4$'ün mertebe profilini bulun.
2. $Q_8$'de $(i j)^2$, $i j i^{-1}$ ve $k j$ değerlerini hesaplayın.
3. $U(24)$ grubunun mertebesi 8'dir. İçindeki her $x$ için $x^2 = 1$ olduğunu gösterin ve grubu adlandırın.
:::
