---
title: "Alıştırmalar"
source: content/A15-finite-group-theory/06-frobenius-groups/exercises.md
source_hash: "5ffb082d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:frbg-dihedral {level=1}
Mertebesi $2n$ olan $D_n$ dihedral grubu hangi $n \ge 3$ için bir Frobenius grubudur? Bu durumda çekirdeği ve bütün tümleyenleri bulun.
:::

::: exercise exr:frbg-small-orders {level=1}
İzomorfizma farkıyla, mertebesi en çok 21 olan bütün Frobenius gruplarını bulun. Her birinin çekirdeğini ve tümleyenini verin.
:::

::: exercise exr:frbg-count {level=1}
$G$, çekirdeği $N$ ve tümleyeni $H$ olan bir Frobenius grubu olsun; onu $H$'nin $|N|$ yan kümesinin bir permütasyon grubu olarak alın.

1. $G$'nin kaç elemanının sabit noktası yoktur? Kaçının tam olarak bir sabit noktası vardır?
2. $|G| = 351$ olsun. $|N|$ ile $|H|$'yi ve 1'deki iki sayıyı bulun.
3. Mertebesi 351 olan bir Frobenius grubu örneği verin.
:::

::: exercise exr:frbg-a4 {level=1}
$A_4$'ü bir Frobenius grubu olarak @prop:frbg-descriptions önermesindeki üç yolla betimleyin. Sonra $A_4$'ten, $\mathbb{F}_4$'ün $a \ne 0$ olan bütün $x \mapsto ax + b$ dönüşümlerinin grubuna bir izomorfizma bulun.
:::

::: exercise exr:frbg-center {level=2}
$G$, çekirdeği $N$ ve tümleyeni $H$ olan bir Frobenius grubu olsun.

1. $Z(G) = 1$ olduğunu gösterin.
2. $N \le G'$ ve $G/G' \cong H/H'$ olduğunu gösterin.
:::

::: exercise exr:frbg-fitting {level=2}
$G$, çekirdeği $N$ olan bir Frobenius grubu olsun. $|N|$ ile $|G : N|$'nin aralarında asal olduğunu, dolayısıyla $N$'nin bir Hall alt grubu olduğunu gösterin. $N$'nin, $G$'nin her nilpotent normal alt grubunu içerdiğini gösterin. $N$'nin, $G$'nin en büyük nilpotent normal alt grubu olduğu sonucunu çıkarın. Bu alt gruba $G$'nin Fitting alt grubu denir ve onu Bölüm 7 inceler.
:::

::: exercise exr:frbg-normal-subgroups {level=2}
$M$, çekirdeği $N$ olan bir $G$ Frobenius grubunun bir normal alt grubu olsun. $M \le N$ ya da $N \le M$ olduğunu gösterin. $\mathbb{F}_{13}$'ün $a \ne 0$ olan bütün $x \mapsto ax + b$ dönüşümlerinin grubunun bütün normal alt gruplarını bulun.
:::

::: exercise exr:frbg-characters {level=2}
$G$, çekirdeği $N$ ve tümleyeni $H$ olan bir Frobenius grubu olsun. $h \in H$ ve $N$'nin bir $\lambda$ karakteri için $\lambda^h$, $n \mapsto \lambda(h^{-1}nh)$ karakteri olsun.

1. $h \ne 1$ olsun. $h$ ile eşlemenin $N$'nin yalnızca bir eşlenik sınıfını kendisine götürdüğünü ve $N$'nin tam olarak bir $\lambda$ indirgenemez karakteri için $\lambda^h = \lambda$ olduğunu gösterin. İpucu: $N$'nin karakter tablosunun satırlarının ve sütunlarının iki permütasyonunu karşılaştırın.
2. $\lambda \ne 1_N$, $N$'nin bir indirgenemez karakteri olsun. $\operatorname{Ind}_N^G\lambda$'nın indirgenemez olduğunu gösterin.
3. $G$'nin her indirgenemez karakterinin, $G/N$'nin bir indirgenemez karakteri ya da 2'deki karakterlerden biri olduğunu gösterin.
4. @ex:frbg-affine örneğindeki, mertebesi 21 olan grubun indirgenemez karakterlerinin derecelerini bulun.
:::

::: exercise exr:frbg-complement-two {level=2}
Tümleyeninin mertebesi 2 olan Frobenius gruplarının tam olarak $A \rtimes \langle t \rangle$ grupları olduğunu gösterin. Burada $A \ne 1$, mertebesi tek sayı olan değişmeli bir gruptur; $t$'nin mertebesi 2'dir ve $A$'nın her elemanını tersine götürür. İzomorfizma farkıyla, bu gruplardan kaçının mertebesi 450'dir?
:::

::: exercise exr:frbg-order-three {level=2}
$\alpha$, sonlu bir $G$ grubunun mertebesi 3 olan sabit noktasız bir otomorfizması olsun. @thm:frbg-thompson gereğince $G$ nilpotenttir. $\gamma_3(G) = 1$ olduğunu şu adımlarla gösterin.

1. Her $x \in G$ için $x$ ile $\alpha(x)$'in birbiriyle değişmeli olduğunu gösterin.
2. $\gamma_3(G) \ne 1$ olduğunu varsayın. $\gamma_4(G) = 1$ olduğunu varsayabileceğimizi gösterin. $i = 1, 2, 3$ için değişmeli $A_i = \gamma_i(G)/\gamma_{i+1}(G)$ gruplarını toplamsal yazın ve $\alpha(x)$ yerine $ax$ yazın. Komütatör, çift doğrusal $b : A_1 \times A_1 \to A_2$ ve $t : A_2 \times A_1 \to A_3$ dönüşümlerini verir. $b(ax, y) = b(x, ay) = a^2b(x, y)$ olduğunu gösterin. Sonra $t(aw, z) = t(w, az) = a^2t(w, z)$ olduğunu gösterin. İpucu: 1'i toplamlar için kullanın.
3. $T(x, y, z) = t(b(x, y), z)$ olsun. $T(ax, y, z) = T(x, ay, z) = aT(x, y, z)$ ve $T(x, y, az) = a^2T(x, y, z)$ olduğunu gösterin. Sonra @lem:pgrp-hall-witt lemmasını kullanın.
:::

::: exercise exr:frbg-sl23 {level=2}
$\mathbb{F}_5$ üzerinde şunlar verilsin:
$$
S = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}, \qquad U = \begin{pmatrix} 2 & 0 \\ 0 & 3 \end{pmatrix}, \qquad T = \begin{pmatrix} 1 & 2 \\ 1 & 3 \end{pmatrix} .
$$

1. $Q = \langle S, U \rangle$'nun mertebesi 8 olan bir kuaterniyon grubu olduğunu, $T$'nin mertebesinin 3 olduğunu ve $TQT^{-1} = Q$ olduğunu gösterin.
2. $K = Q\langle T \rangle$ olsun. $K \cong \mathrm{SL}_2(3)$ olduğunu gösterin. $\mathrm{SL}_2(3)$'ün Sylow 2-alt grubunun normal ve bir kuaterniyon grubu olmasını kullanabilirsiniz.
3. $\mathbb{F}_5^2 \rtimes K$'nin mertebesi 600 olan bir Frobenius grubu olduğunu ve 25 nokta üzerinde kesin 2 kat geçişli olduğunu gösterin. Ona ait yakın cisim @ex:frbg-dickson örneğindeki midir?
:::

::: exercise exr:frbg-prime-near-field {level=2}
$p$ asal olmak üzere, $p$ elemanlı bir yakın cismin $\mathbb{F}_p$ cismi olduğunu gösterin.
:::

::: exercise exr:frbg-sharply-three {level=2}
$G$, en az üç noktalı sonlu bir $X$ kümesi üzerinde kesin 3 kat geçişli olsun.

1. Bir $x$ noktasının sabitleyeninin $X \setminus \{x\}$ üzerinde kesin 2 kat geçişli olduğunu gösterin.
2. $|X| \le 12$ olan hangi büyüklükler için kesin 3 kat geçişli bir grup vardır?
:::

::: exercise exr:frbg-conjugate-complements {level=3}
$H_1$ ve $H_2$, aynı sonlu $G$ grubunda iki Frobenius tümleyeni olsun. Yani ikisi de $G$'yi bir Frobenius grubu yapsın. İki çekirdeğin eşit olduğunu ve $H_1$ ile $H_2$'nin $G$ içinde eşlenik olduğunu gösterin.
:::

::: exercise exr:frbg-partitions {level=3}
Bir $U$ grubunun bir *bölüntüsü*, 1'den farklı en az iki alt gruptan oluşan bir kümedir. Bunların birleşimi $U$'dur ve farklı olanlar yalnızca 1'de kesişir.

1. Her Frobenius grubunun bir bölüntüsü olduğunu gösterin.
2. $S_4$'ün bir bölüntüsünü bulun. Alt gruplarının mertebeleri nelerdir?
3. $U$, bir bölüntüsü olan sonlu ve değişmeli bir grup olsun. Bütün $x \in U$ için $x^p = 1$ olan bir $p$ asalı bulunduğunu gösterin.
:::

::: exercise exr:frbg-self-centralizing {level=3}
$G$, mertebesi 5 olan bir $A$ Sylow 5-alt grubu bulunan, değişmeli olmayan sonlu bir basit grup olsun. $C_G(A) = A$ ve $|N_G(A)| = 10$ olduğunu varsayın. $N_G(A)$'nın bir dihedral grup olduğunu gösterin. Sonra @ex:frbg-isometry-a5 örneğindeki sınıf fonksiyonlarını kullanarak şunları ispatlayın.

1. $G$'nin, dereceleri aynı $f$ sayısı olan $\Theta_1 \ne \Theta_2$ indirgenemez karakterleri ve derecesi $f + 1$ ya da $f - 1$ olan bir $\Psi$ indirgenemez karakteri vardır ve $1_G$ bunların arasında değildir.
2. $1_G$, $\Theta_1$, $\Theta_2$ ve $\Psi$ dışındaki her indirgenemez karakterin derecesi 5'in bir katıdır.
3. $\Psi(1) = f + 1$ ise $f$'nin 5 modülünde kalanı 3'tür. $\Psi(1) = f - 1$ ise kalanı 2'dir.

Sonucu, derecelerin 1, 3, 3, 4, 5 olduğu $A_5$ için doğrulayın.
:::

::: exercise exr:frbg-dickson-tables {level=4 compute=true}
@ex:frbg-dickson örneğindeki yakın cisimleri $q = 5$ ve $q = 7$ için tablolar olarak kuran bir program yazın.

1. @def:frbg-near-field tanımındaki dört kuralı iki tablo için de doğrulayın.
2. Çarpımsal grubun her mertebeden kaç elemanı vardır? Birinci grubu @exr:frbg-sl23 alıştırmasındaki $K$ grubuyla karşılaştırın.
3. Kaç $(a, b, c)$ üçlüsü için $a \circ (b + c) \ne a \circ b + a \circ c$ olur?
4. Hangi $c$'ler için, bütün $a$ ve $b$'lerde $c \circ (a + b) = c \circ a + c \circ b$ olur?
:::

::: exercise exr:frbg-lean-inverts {level=2 lean=true}
$\varphi$, sonlu bir $G$ grubundan kendisine, bütün $g$'ler için $\varphi(\varphi(g)) = g$ olan bir homomorfizma olsun ve tek sabit noktası 1 olsun. Bütün $g$'ler için $\varphi(g) = g^{-1}$ olduğunu ve $G$'nin değişmeli olduğunu Lean'de ispatlayın. `MonoidHom.FixedPointFree.commutatorMap_surjective` lemmasını kullanın; bu, $x \mapsto x\varphi(x)^{-1}$ dönüşümü için @prop:frbg-automorphism önermesinin 1. maddesidir. Mathlib'in involütif dönüşümler üzerine lemmalarını ise kullanmayın.
:::

## Konuşalım

- *Öğretin.* Bir beşgen çizin. Birine sabit köşesi olmayan iki simetri seçtirin ve çarpımı hesaplayın. Sonra aynısını bir altıgenle yapın. Bu iki simetri kümesinden biri neden bir alt grup verir, öteki vermez?
- Çekirdek basit bir kuralla tanımlanır, ama onun bir alt grup olduğunun ispatı karmaşık sayıları kullanır. Karmaşık sayılar tam olarak nerede devreye girer? Karakterlerin değerleri başka bir cisimde olabilir miydi?
- Bir yakın cisim, ikisi dışında bir cismin bütün kurallarını sağlar. Cisimler hakkında bildiğiniz hangi olgular bir yakın cisimde de doğrudur? $x \circ x = 1$'in ve $x \circ x = -1$'in çözüm sayısına bakın.
- Proje: @sec:frbg-computing içindeki tabloyu mertebesi en çok 100 olan bütün gruplara genişletin. Hangi yeni tümleyen ve çekirdek türleri ortaya çıkar? Bulduğunuz her grubu programla doğrulayın.
