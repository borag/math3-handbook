---
title: "MacWilliams özdeşliği"
source: content/D5-coding-theory/10-macwilliams/03-macw-identity.md
source_hash: "e2745ef8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Uzunluğu 7 olan simpleks kodunun ağırlık sayacı $x^7 + 7x^3y^4$, dualinin, yani Hamming kodununki $x^7 + 7x^4y^3 + 7x^3y^4 + y^7$'dir. Sıradaki teoreme göre birinci polinom ikincisini belirler.

::: theorem thm:macw-identity (MacWilliams özdeşliği)
$C$, $\mathbb{F}_q$ üzerinde uzunluğu $n$ olan bir doğrusal kod olsun. O zaman
$$ W_{C^{\perp}}(x, y) = \frac{1}{|C|} \, W_C\bigl( x + (q - 1)y, \; x - y \bigr) . $$ {#eq:macw-identity}
Buna **MacWilliams özdeşliği** (MacWilliams identity) denir.
:::

::: proof
$\chi$, $\mathbb{F}_q$'nun aşikâr olmayan bir toplamsal karakteri olsun ve $v \in \mathbb{F}_q^n$ için $f(v) = x^{n - \operatorname{wt}(v)} y^{\operatorname{wt}(v)}$ diyelim. Şu toplamı iki yoldan hesaplarız:
$$ S = \sum_{u \in C} \sum_{v \in \mathbb{F}_q^n} \chi(u \cdot v) \, f(v) $$ {#eq:macw-double-sum}
Önce $u$ üzerinden toplayın. @prop:macw-code-sum gereğince yalnızca $v \in C^{\perp}$ kelimeleri, her biri $|C|$ çarpanıyla, kalır. Demek ki $S = |C| \, W_{C^{\perp}}(x, y)$.

Şimdi $u$'yu sabit tutun ve $v$ üzerinden toplayın. $g(0) = x$ ve $b \ne 0$ için $g(b) = y$ olsun. O zaman $f(v) = \prod_j g(v_j)$ ve $\chi(u \cdot v) = \prod_j \chi(u_j v_j)$'dir, dolayısıyla
$$ \sum_{v \in \mathbb{F}_q^n} \chi(u \cdot v) f(v) = \prod_{j=1}^{n} \Bigl( \sum_{b \in \mathbb{F}_q} \chi(u_j b) \, g(b) \Bigr) = \bigl( x + (q - 1)y \bigr)^{n - \operatorname{wt}(u)} (x - y)^{\operatorname{wt}(u)} . $$ {#eq:macw-word-transform}
Burada $u_j = 0$ ise çarpan $x + (q - 1)y$'dir. $u_j \ne 0$ ise $b$ ile birlikte $u_j b$ de $\mathbb{F}_q$'yu tarar. @prop:macw-character-sum gereğince $b \ne 0$ olan $\chi(u_j b)$ değerlerinin toplamı $-1$'dir ve çarpan $x - y$'dir. $u \in C$ üzerinden toplam $W_C(x + (q - 1)y, x - y)$'dir.
:::

::: lean thm:macw-identity
:::

$C = \{0\}$ için formül, uzayın tamamının ağırlık sayacı olan $(x + (q - 1)y)^n$'yi verir. İki kez uygulanan değişken değişimi $(qx, qy)$ verir ve $W_C(qx, qy) = q^n W_C(x, y)$'dir. Bu, $(C^{\perp})^{\perp} = C$ ve $|C| \, |C^{\perp}| = q^n$ ile uyuşur.

::: example ex:macw-hamming (Hamming kodları)
$\mathbb{F}_q$ üzerinde boyutu $r$ olan simpleks kodunun sıfırdan farklı her kelimesinin ağırlığı $q^{r-1}$'dir (@thm:hgol-simplex-weights). Demek ki $\operatorname{Ham}(r, q)$'nun ağırlık sayacı şudur:
$$ \frac{1}{q^r} \Bigl[ \bigl( x + (q-1)y \bigr)^n + (q^r - 1) \bigl( x + (q-1)y \bigr)^{n - q^{r-1}} (x - y)^{q^{r-1}} \Bigr] . $$ {#eq:macw-hamming}
$q = 2$ ve $r = 3$ için $x = 1$ koyun. $y^3$'ün katsayısı $(1 + y)^7$'de 35, $(1 + y)^3 (1 - y)^4 = (1 - y^2)^3 (1 - y)$'de 3'tür. Demek ki $A_3 = (35 + 7 \cdot 3)/8 = 7$. @fig:macw-dual-pair $r = 4$ durumunu gösterir. $r = 7$ için, $2^{120}$ kelimenin listesi olmadan $A_3 = 2667$ buluruz.
:::

::: figure fig:macw-dual-pair {fig=d5-macw-dual-pair width=1}
Sol: uzunluğu 15 olan simpleks kodunun ağırlığı 8 olan 15 kelimesi ve 0 kelimesi vardır. Sağ: dualinin, yani $[15, 11, 3]$ Hamming kodunun 2048 kelimesi vardır.
:::

## Golay kodlarının ağırlıkları

Öz-dual bir kod için özdeşlik, $W_C$'nin kendisi üzerinde bir koşuldur. Genişletilmiş Golay kodları için tek bir olanak bırakır; Kısım 3.5 ve 3.6 onu bilgisayarla bulmuştu.

::: proposition prop:macw-golay-weights (Genişletilmiş Golay kodlarının ağırlıkları)
Ağırlık dağılımlarının sıfırdan farklı sayıları şöyledir.

1. $\mathcal{G}_{24}$ için: $A_0 = A_{24} = 1$, $A_8 = A_{16} = 759$ ve $A_{12} = 2576$.
2. $\mathcal{G}_{12}$ için: $A_0 = 1$, $A_6 = 264$, $A_9 = 440$ ve $A_{12} = 24$.
:::

::: proof
1. @thm:hgol-golay24 gereğince kod öz-dualdir ve her ağırlığı $0, 8, 12, 16, 24$ sayılarından biridir. Bütün ağırlıklar çift sayıdır, dolayısıyla $11\dots1$ kelimesi bütün kod kelimelerine ortogonaldir ve $\mathcal{G}_{24}$'tedir. Onu eklemek, ağırlığı $i$ olan kelimeleri ağırlığı $24 - i$ olanlara gönderir. Demek ki $A_{24} = 1$'dir ve $a = A_8 = A_{16}$ ile $A_{12} = 4094 - 2a$ olur. Özdeşlikte $x = 1$ koyun ve $y^2$'nin katsayılarını karşılaştırın. $(1 + y)^{24-i} (1 - y)^i$'de bu katsayı $\frac{1}{2}((24 - 2i)^2 - 24)$'tür, yani $i = 0, 8, 12, 16, 24$ için $276, 20, -12, 20, 276$'dır. Kodun ağırlığı 2 olan kelimesi yoktur. Demek ki $0 = 2 \cdot 276 + 2 \cdot 20a - 12(4094 - 2a) = 64a - 48\,576$ ve $a = 759$.

2. @prop:hgol-ternary-self-dual ve @thm:hgol-ternary-perfect gereğince kod öz-dualdir ve her ağırlığı $0, 6, 9, 12$ sayılarından biridir. $3^6 = 729$ kelimesi vardır ve ağırlığı 1 ya da 2 olan kelimesi yoktur. $(1 + 2y)^{12-i} (1 - y)^i$'de $y$ ve $y^2$'nin katsayıları $i = 0, 6, 9, 12$ için $24, 6, -3, -12$ ve $264, 3, -6, 66$'dır. Demek ki
$$ \begin{aligned} A_6 + A_9 + A_{12} &= 728 , \\ 24 + 6A_6 - 3A_9 - 12A_{12} &= 0 , \\ 264 + 3A_6 - 6A_9 + 66A_{12} &= 0 . \end{aligned} $$ {#eq:macw-g12}
Bu sistemin determinantı $-729$'dur, dolayısıyla tek bir çözümü vardır ve yukarıdaki sayılar onu çözer.
:::

::: lean prop:macw-golay-weights
:::

@exr:macw-golay-punctured, $\mathcal{G}_{23}$ ve $\mathcal{G}_{11}$'in ağırlıklarını aynı yolla bulur.

::: check chk:macw-identity
1. $C$, uzunluğu $n$ olan ikili tekrar kodu olsun. Özdeşlik $C^{\perp}$ hakkında ne söyler ve bu hangi koddur?
2. İkili bir $C$ doğrusal kodu için $W_C = x^4 + 2x^2y^2 + y^4$'tür. $W_{C^{\perp}}$'i hesaplayın. $C$ öz-dual olmak zorunda mıdır?
3. @thm:macw-identity teoreminin ispatı $C$'nin doğrusal olduğunu nerede kullanır?
:::
