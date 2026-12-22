---
title: Alıştırmalar
source: content/A3-groups/11-free-groups/exercises.md
source_hash: "ed117d79"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:pres-reduce-words {level=1}
$F_2$ içindeki aşağıdaki kelimelerin her birinin indirgenmiş biçimini bulun ve hangilerinin $1$'e eşit olduğunu söyleyin.

1. $a b b^{-1} a^{-1} b$.
2. $a^{-1} b a b^{-1} b a^{-1} b^{-1} a$.
3. $a b a^{-1} b^{-1} b a b^{-1} a^{-1}$.
4. $(a b)^3 (b^{-1} a^{-1})^3$.
:::

::: exercise exr:pres-small-orders {level=1}
Her grubun mertebesini bulun ve grubu adlandırın.

1. $\langle a \mid a^6 \rangle$.
2. $\langle a, b \mid a^2, b^2, a b a^{-1} b^{-1} \rangle$.
3. $\langle a, b \mid a, b^3 \rangle$.
4. $\langle a, b \mid a^2, b, (ab)^2 \rangle$.
:::

::: exercise exr:pres-dihedral-check {level=1}
$D_5$ içinde $r$, $2\pi/5$ kadar dönme ve $s$ bir yansıma olsun. $r^5 = e$, $s^2 = e$ ve $(sr)^2 = e$ olduğunu kontrol edin. $r s r^2 s r$ elemanını $0 \leq m < 5$ ve $0 \leq n < 2$ olmak üzere $r^m s^n$ biçiminde yazın.
:::

::: exercise exr:pres-rank-count {level=1}
@eq:pres-schreier-rank denklemini kullanın. $F_2$ içindeki indeksi 4 olan bir alt grubun ve $F_5$ içindeki indeksi 2 olan bir alt grubun rankı nedir? $F_3$ içinde, indeksi sonlu olan ve rankı 4 olan serbest bir alt grubun bulunmadığını gösterin.
:::

::: exercise exr:pres-torsion-free {level=2}
$F(S)$ serbest grubunun $w \neq 1$ olan her elemanının mertebesinin sonsuz olduğunu gösterin. İndirgenmiş $w$ kelimesini, $u$ mümkün olduğunca uzun olacak şekilde $u v u^{-1}$ biçiminde yazın ve her $m \geq 1$ için $v^m$ kelimesinin indirgenmiş olduğunu gösterin.
:::

::: exercise exr:pres-two-reflections {level=2}
$n \geq 2$ olsun. $\langle a, b \mid a^2, b^2, (ab)^n \rangle \cong D_n$ olduğunu gösterin. Burada $D_2$, @exr:pres-small-orders alıştırmasındaki mertebesi 4 olan gruptur. Alt sınır için $D_n$ içindeki $s$ ve $s r$ yansımalarını, üst sınır için $ab$ elemanını kullanın.
:::

::: exercise exr:pres-quaternion {level=2}
$Q_8 \cong \langle i, j \mid i^4, \ i^2 = j^2, \ j i j^{-1} = i^{-1} \rangle$ olduğunu gösterin. Bağıntıları kullanarak her elemanı $0 \leq m < 4$ ve $0 \leq n < 2$ olmak üzere $i^m j^n$ biçiminde yazın ve alt sınır için von Dyck teoremini kullanın.
:::

::: exercise exr:pres-abelianize-free {level=2}
$F_n$ grubunun değişmelileştirmesi $F_n / F_n'$ grubunun $\mathbb{Z}^n$ ile izomorf olduğunu gösterin. $F_n \to \mathbb{Z}^n$ homomorfizması için evrensel özelliği, geri dönen homomorfizma için bölüm grubunun evrensel özelliğini kullanın.
:::

::: exercise exr:pres-tc-small {level=2}
$G = \langle a, b \mid a^3, b^2, abab \rangle$ olsun. Todd-Coxeter yöntemini $H = \langle a \rangle$ üzerinde elle uygulayın. $[G : H]$ ve $|G|$ değerlerini bulun ve $G$ grubunu adlandırın.
:::

::: exercise exr:pres-braid-center {level=2}
$B_3$ içinde $\Delta = \sigma_1 \sigma_2 \sigma_1$ alın. $\Delta \sigma_1 = \sigma_2 \Delta$ ve $\Delta \sigma_2 = \sigma_1 \Delta$ olduğunu gösterin. Buradan $\Delta^2 = (\sigma_1 \sigma_2)^3$ elemanının $B_3$ içindeki her elemanla değişmeli olduğunu ve $\Delta^2 \neq e$ olduğunu çıkarın.
:::

::: exercise exr:pres-compute {level=2 compute=true}
`toddcoxeter` paketinin `Order` ve `Enumerate` fonksiyonlarını kullanın.

1. $n = 2, \dots, 8$ için $\langle a, b \mid a^n, b^2, (ab)^2 \rangle$ grubunun mertebesini bulun ve @exr:pres-two-reflections ile karşılaştırın.
2. $\langle a, b \mid a^2, b^3, (ab)^7, (a b a^{-1} b^{-1})^4 \rangle$ grubunun mertebesini ve bu grupta $\langle b \rangle$ alt grubunun indeksini bulun.
3. $\langle a, b \mid a^3, b^3, (ab)^3 \rangle$ grubu üzerinde `Order` çalıştırın. Ne olur?
:::

::: exercise exr:pres-universal-unique {level=3}
$S$ bir küme, $G$ bir grup ve $\iota : S \to G$, @thm:pres-universal teoremindeki özelliğe sahip bir fonksiyon olsun: her $K$ grubu ve her $f : S \to K$ fonksiyonu için $\varphi \circ \iota = f$ olacak şekilde tek bir $\varphi : G \to K$ homomorfizması vardır. Her $x \in S$ elemanını $\iota(x)$ elemanına götüren bir $F(S) \to G$ izomorfizması olduğunu gösterin.
:::

::: exercise exr:pres-rank-abelianize {level=3}
@prop:pres-rank önermesinin ikinci ispatını tam olarak verin: $S$ ve $T$ sonlu olmak üzere $F(S) \cong F(T)$ ise $|S| = |T|$ olur. @exr:pres-abelianize-free ve @thm:fab-rank-invariant kullanın.
:::

::: exercise exr:pres-index-two {level=3}
$F_2$ grubunun indeksi 2 olan tam üç alt grubu olduğunu gösterin. Her biri için Schreier çizgesini çizin, bir kapsayan ağaç seçin ve bir taban bulun. Her birinin rankının 3 olduğunu kontrol edin.
:::

::: exercise exr:pres-commutator-infinite {level=3}
$N = F_2'$, $F_2$ grubunun komütatör alt grubu olsun.

1. $N$ grubunun, $a \mapsto (1, 0)$ ve $b \mapsto (0, 1)$ olan $F_2 \to \mathbb{Z}^2$ homomorfizmasının çekirdeği olduğunu gösterin.
2. $N$ grubunun Schreier çizgesinin @fig:pres-z2-cells içindeki kare ızgara olduğunu gösterin: köşeleri $\mathbb{Z}^2$ noktalarıdır.
3. @prop:pres-schreier-index önermesinin ispatını kullanarak $N$ grubunun sonsuz tabanlı serbest bir grup olduğunu gösterin ve $N$ grubunun sonlu üreteçli olmadığını çıkarın.
:::

::: exercise exr:pres-von-dyck {level=4 source=dyck1882}
$G_n = \langle a, b \mid a^2, b^3, (ab)^n \rangle$ olsun.

1. $G_2 \cong S_3$, $G_3 \cong A_4$, $G_4 \cong S_4$ ve $G_5 \cong A_5$ olduğunu ve mertebelerinin 6, 12, 24 ve 60 olduğunu gösterin. Üst sınırlar için Todd-Coxeter yöntemini $\langle b \rangle$ üzerinde kullanın.
2. Karmaşık düzlemde $\omega = e^{2\pi i/3}$, $\alpha(z) = 1 - z$ ve $\beta(z) = \omega z$ olsun. $a \mapsto \alpha$, $b \mapsto \beta$ atamasının $G_6$ grubundan $\mathbb{C}$ üzerindeki birebir örten fonksiyonlar grubuna bir homomorfizma tanımladığını ve $G_6$ grubunun sonsuz olduğunu gösterin.
:::

::: exercise exr:pres-schreier-transversal {level=4 source=schreier1927}
$H$, $F_k$ grubunun indeksi sonlu bir alt grubu olsun. Schreier transversali, $H$'nin her sağ yan kümesinden tek bir kelime içeren, indirgenmiş kelimelerden oluşan ve $T$ içindeki her kelimenin her başlangıç parçasının da $T$ içinde olduğu bir $T$ kümesidir.

1. @prop:pres-schreier-index önermesindeki gibi bir kapsayan ağacın $t_v$ kelimelerinin bir Schreier transversali oluşturduğunu gösterin.
2. Her Schreier transversalinin bu biçimde bir kapsayan ağaçtan geldiğini gösterin.
3. $t \in T$ ve $x \in S$ için $\overline{tx}$, $H t x$ yan kümesindeki $T$ elemanı olsun. $t x (\overline{tx})^{-1}$ biçimindeki aşikâr olmayan elemanların $H$ için bir taban oluşturduğunu gösterin.
:::

::: exercise exr:pres-tc-octahedral {level=4 source=toddcoxeter1936}
$G = \langle a, b \mid a^2, b^3, (ab)^4 \rangle$ olsun. Todd-Coxeter yöntemini $H = \langle b \rangle$ üzerinde uygulayın ve $[G : H] = 8$ olduğunu gösterin. Buradan $|G| = 24$ olduğunu çıkarın. $G$ grubunun küpün dönme grubuna izomorf olduğunu ve $H$'nin 8 yan kümesinin küpün 8 köşesine karşılık geldiğini gösterin.
:::
