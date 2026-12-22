---
title: Alıştırmalar
source: content/A3-groups/12-small-groups/exercises.md
source_hash: "94336e23"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:cls-name-units {level=1}
Her grubun mertebe profilini bulun ve grubu @sec:cls-table kısmındaki tabloyla adlandırın.

1. $U(7)$ ve $U(9)$.
2. $U(15)$ ve $U(16)$.
:::

::: exercise exr:cls-name-shapes {level=1}
Her grubu adlandırın.

1. Üç ayrıtının uzunlukları birbirinden farklı olan bir kutunun dönmeleri.
2. $S_4$ içindeki $\langle (1\ 2\ 3\ 4), (1\ 3) \rangle$ alt grubu.
3. $\mathbb{F}_2$ üzerindeki tersinir $2 \times 2$ matrislerin $\mathrm{GL}_2(\mathbb{F}_2)$ grubu.
:::

::: exercise exr:cls-profiles-ten {level=1}
$D_5$, $\mathbb{Z}/10$ ve $\mathbb{Z}/2 \times \mathbb{Z}/5$ gruplarının mertebe profillerini bulun. Bu gruplardan hangi ikisi izomorftur?
:::

::: exercise exr:cls-count-orders {level=1}
22, 25, 26, 33, 35 ve 39 mertebesinde kaç grup vardır? Kullandığınız, bu bölümdeki sonuçları adlandırın.
:::

::: exercise exr:cls-order-nine {level=2}
$G$, 9 mertebeli ve 9 mertebeli elemanı olmayan bir grup olsun. Sınıf denklemini kullanmadan $G$'nin değişmeli olduğunu gösterin. $a \neq e$ ve $H = \langle a \rangle$ alın ve $H$'nin normal olduğunu göstermek için @cor:act-smallest-prime-index sonucunu kullanın. Sonra herhangi bir $b \in G$ ile eşlemenin $H$'nin mertebesi 3'ü bölen bir otomorfizması olduğunu ve $\operatorname{Aut}(H)$ grubunun mertebesinin 2 olduğunu gösterin.
:::

::: exercise exr:cls-order-21 {level=2}
$G = \mathbb{Z}/7 \rtimes_\varphi \mathbb{Z}/3$ olsun ve $\varphi_1(x) = 2x$ olsun.

1. $2$'nin $U(7)$ içinde mertebesinin 3 olduğunu, dolayısıyla $\varphi$'nin bir homomorfizma olduğunu ve $G$'nin değişmeli olmadığını gösterin.
2. $j \neq 0$ olan her $(a, j)$ elemanının mertebesinin 3 olduğunu gösterin ve $G$'nin mertebe profilini bulun.
3. $G'$, $\varphi_1(x) = 2x$ yerine $\varphi_1(x) = 4x$ olan grup olsun. $(a, j) \mapsto (a, 2j)$ dönüşümünün $G'$'den $G$'ye bir izomorfizma olduğunu gösterin.
:::

::: exercise exr:cls-tell-twelve {level=2}
$D_6$, $A_4$ ve $\mathrm{Dic}_3$ gruplarında mertebesi 2 olan ve mertebesi 3 olan elemanları sayın ve her birinin merkezini bulun. Bu değişmezlerden hangileri üç grubu birbirinden ayırır?
:::

::: exercise exr:cls-two-p {level=2}
$p$ tek sayı olan bir asal ve $G$, $2p$ mertebeli bir grup olsun. @prop:cls-2p sonucunu kullanmadan, $G$'nin mertebesi 2 olan ya tek bir elemanı ya da tam $p$ elemanı olduğunu gösterin. İlk durumda mertebesi 2 olan elemanın merkezde olduğunu ve $G$'nin devirli olduğunu gösterin.
:::

::: exercise exr:cls-matrices {level=2}
Her maddede iki matrisin ürettiği grubu adlandırın ve mertebe profilini verin.

1. Gerçek elemanlı $A = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$ ve $B = \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}$.
2. Karmaşık elemanlı $I = \begin{pmatrix} i & 0 \\ 0 & -i \end{pmatrix}$ ve $J = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$.
:::

::: exercise exr:cls-compute {level=2 compute=true}
@alg:cls-isomorphic içindeki `smallgroups` paketini kullanın.

1. `All` içindeki 28 grup için `Profile`, `Center` ve `Subgroups` çıktılarını yazdırın ve çıktıyı @sec:cls-table kısmındaki tabloyla karşılaştırın.
2. Aynı mertebeli her grup çifti için `Isomorphism` çalıştırın ve hiçbir izomorfizma bulmadığını kontrol edin.
3. $U(21)$ için çarpım tablosunu oluşturun ve `Isomorphism` kullanarak bunun gruplar tablosundaki hangi grupla eşleştiğini bulun.
:::

::: exercise exr:cls-pq-choice {level=3}
$p < q$ asal sayılar olsun, $p \mid q - 1$ olsun ve $b$ ile $c$, $U(q)$ içinde mertebesi $p$ olan iki eleman olsun. $\varphi_1(x) = bx$ ve $\varphi_1(x) = cx$ için $\mathbb{Z}/q \rtimes \mathbb{Z}/p$ gruplarının izomorf olduğunu gösterin. $c = b^j$ ve $p \nmid j$ yazmak için @prop:fab-field-cyclic sonucunu kullanın ve @exr:cls-order-21 alıştırmasının 3. maddesini genelleştirin.
:::

::: exercise exr:cls-abelian-p-cubed {level=3}
$p$ bir asal olsun. $\mathbb{Z}/p^3$, $\mathbb{Z}/p^2 \times \mathbb{Z}/p$ ve $(\mathbb{Z}/p)^3$ gruplarının her birinde $p x = 0$ koşulunu sağlayan $x$ elemanlarını sayın. Bu üç grubun hiçbir ikisinin izomorf olmadığı sonucuna varın ve $p^3$ mertebeli her değişmeli grubun bunlardan birine izomorf olduğunu göstermek için @thm:fab-structure teoremini kullanın.
:::

::: exercise exr:cls-dic3-order {level=3}
$G = \langle a, x \mid a^6, \ x^2 = a^3, \ x a x^{-1} = a^{-1} \rangle$ olsun. $G$'nin her elemanının $0 \leq m < 6$ ve $0 \leq n \leq 1$ için $a^m x^n$ biçiminde olduğunu gösterin. $|G| = 12$ ve $G \cong \mathrm{Dic}_3$ olduğunu göstermek için @sec:cls-order-twelve kısmındaki $\mathrm{Dic}_3$'e örten homomorfizmayı kullanın.
:::

::: exercise exr:cls-twelve-no-six {level=3}
$G$, dört Sylow 3-alt grubu olan 12 mertebeli bir grup olsun. @thm:cls-order-twelve teoremini kullanmadan şunları gösterin.

1. $G$'nin mertebesi 3 olan tam sekiz elemanı vardır.
2. Geriye kalan dört eleman normal bir alt grup oluşturur.
3. $G$'nin mertebesi 6 olan elemanı yoktur. @thm:syl-third içindeki $n_3 = [G : N_G(P)]$ eşitliğini kullanın.
:::

::: exercise exr:cls-abelianization {level=3}
12 mertebeli beş $G$ grubunun her biri için komütatör alt grubu $G'$ ve @prop:hom-abelianization içindeki $G / G'$ bölüm grubunu bulun. Beş bölüm grubunun $A_4$, $D_6$ ve $\mathrm{Dic}_3$ gruplarını birbirinden ayırdığını gösterin.
:::

::: exercise exr:cls-sixteen-compute {level=3 compute=true}
`smallgroups` paketini kullanın. 16 mertebeli on bir grup oluşturun: @sec:cls-beyond kısmındaki beş değişmeli grup, $D_4 \times \mathbb{Z}/2$, $Q_8 \times \mathbb{Z}/2$, $a = 3, 5, 7$ için `Twist(8, 2, a)` ve `Twist(4, 4, 3)`.

1. Her grubun mertebe profilini ve aynı profili paylaşan grupları bulun.
2. `Center` ve `Subgroups` ile on bir grubun hiçbir ikisinin izomorf olmadığını gösterin.
:::

::: exercise exr:cls-p-cubed {level=4 source=holder1893}
$p$ tek sayı olan bir asal ve $G$, değişmeli olmayan $p^3$ mertebeli bir grup olsun. @prop:cls-p-cubed sonucunu $G$ için şu adımlarla ispatlayın.

1. $|Z(G)| = p$ ve $G / Z(G) \cong \mathbb{Z}/p \times \mathbb{Z}/p$ olduğunu gösterin. @prop:act-p-group-center ve @exr:hom-center-cyclic-quotient sonuçlarını kullanın.
2. $[x, y] = x y x^{-1} y^{-1}$ olsun. Her $[x, y]$ elemanının $Z(G)$ içinde olduğunu, $n \geq 1$ için $(x y)^n = x^n y^n [y, x]^{n(n-1)/2}$ olduğunu ve $x \mapsto x^p$ dönüşümünün $G$'den $Z(G)$'ye bir homomorfizma olduğunu gösterin.
3. Her $x$ için $x^p = e$ ise, görüntüleri $G / Z(G)$'yi üreten $x, y$ elemanlarını seçin ve von Dyck teoremiyle $G \cong U_3(\mathbb{F}_p)$ olduğunu gösterin.
4. Değilse, $a$ mertebesi $p^2$ olan bir eleman ve $K$, $x \mapsto x^p$ dönüşümünün çekirdeği olsun. $b \notin \langle a \rangle$ olan bir $b \in K$ bulun ve $\varphi_1(x) = (1 + p) x$ için $G \cong \mathbb{Z}/p^2 \rtimes_\varphi \mathbb{Z}/p$ olduğunu gösterin.
5. 3\. ve 4. maddelerdeki iki grubun izomorf olmadığını gösterin.
:::

::: exercise exr:cls-abelian-counts {level=4 source=besche2002 compute=true}
Besche, Eick ve O'Brien'in küçük gruplar kütüphanesi, 1024 dışında 2000'e kadar her mertebedeki grupları listeler.

1. 1024, 1728 ve 2000 mertebeli değişmeli grupları saymak için @prop:fab-count-p-power sonucunu kullanın.
2. Her $n \leq 2000$ için $n$ mertebeli değişmeli grupları sayan bir program yazın. Hangi mertebede en çok değişmeli grup vardır? Kaç $n$ için sayı 1'dir?
3. 1024 mertebeli yaklaşık $4.9 \cdot 10^{10}$ grup vardır. Bunların değişmeli olanlarının payını tahmin edin.
:::
