---
title: "Sabit noktasız tek bir otomorfizma"
source: content/A15-finite-group-theory/06-frobenius-groups/05-frbg-automorphisms.md
source_hash: "5d5d8993"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi $H$'nin büyük bir kısmını unutalım. Tümleyenin tek bir $h \ne 1$ elemanı çekirdek hakkında ne söyler? Bu eleman $N$ üzerinde, yalnızca 1 elemanını sabit bırakan bir otomorfizma olarak etki eder.

::: definition def:frbg-fixed-point-free (Sabit noktasız otomorfizma) {lean="none: Mathlib has it as MonoidHom.FixedPointFree"}
$G$ bir grup olsun. $\alpha(x) = x$ olan tek $x \in G$ elemanı 1 ise $G$'nin $\alpha$ otomorfizmasına **sabit noktasız otomorfizma** (fixed-point-free automorphism) denir.
:::

Demek ki tümleyenin 1'den farklı her elemanı $N$'nin sabit noktasız bir otomorfizmasını verir (@prop:frbg-descriptions). Tersine, $\alpha$, sonlu bir $G \ne 1$ grubunun sabit noktasız bir otomorfizması olsun ve mertebesi bir $r$ asalı olsun. O zaman bütün $\alpha^k \ne 1$ kuvvetleri de sabit noktasızdır, çünkü $\alpha$ bunların her birinin bir kuvvetidir. Demek ki $G \rtimes \langle \alpha \rangle$, çekirdeği $G$ olan bir Frobenius grubudur.

$\alpha$'nın mertebesi asal değilse bu doğru olmayabilir.

::: example ex:frbg-order-four (Sabit noktaları olan bir kuvvet)
$\mathbb{Z}/5 \times \mathbb{Z}/3$ üzerinde $\alpha(x, y) = (2x, -y)$ olsun. $\alpha(x, y) = (x, y)$ ise $x = 0$ ve $2y = 0$'dır, dolayısıyla $y = 0$'dır. Demek ki $\alpha$ sabit noktasızdır ve mertebesi 4'tür. Ama $\alpha^2(x, y) = (4x, y)$, üç $(0, y)$ elemanını sabit bırakır. Demek ki $(\mathbb{Z}/5 \times \mathbb{Z}/3) \rtimes \langle \alpha \rangle$, tümleyeni $\langle \alpha \rangle$ olan bir Frobenius grubu değildir.
:::

## Dört sonuç

Sonraki önerme gerekenleri toplar. Bütün maddeler, bir sayım olan birincisinden çıkar.

::: proposition prop:frbg-automorphism (Sonlu grupların sabit noktasız otomorfizmaları) {lean="none: Mathlib has parts 1 and 4, the first one as MonoidHom.FixedPointFree.commutatorMap_surjective"}
$\alpha$, sonlu bir $G$ grubunun sabit noktasız bir otomorfizması olsun.

1. $G$'den $G$'ye $x \mapsto x^{-1}\alpha(x)$ dönüşümü birebir örtendir.
2. Her $p$ asalı için $G$'nin, $\alpha(P) = P$ olan tam olarak bir $P$ Sylow $p$-alt grubu vardır.
3. $M$, $G$'nin $\alpha(M) = M$ olan bir normal alt grubu ise $\alpha$, $G/M$'nin sabit noktasız bir otomorfizmasını indükler.
4. Bir $n \ge 1$ için $\alpha^n = 1$ ise bütün $x \in G$ için $x\,\alpha(x)\,\alpha^2(x) \cdots \alpha^{n-1}(x) = 1$ olur.
:::

::: proof
*Madde 1.* $x^{-1}\alpha(x) = y^{-1}\alpha(y)$ olduğunu varsayın. O zaman $yx^{-1} = \alpha(y)\alpha(x)^{-1} = \alpha(yx^{-1})$'dir. Demek ki $yx^{-1} = 1$ ve $x = y$'dir. Dönüşüm birebirdir ve $G$ sonludur.

*Madde 2, varlık.* $Q$ bir Sylow $p$-alt grubu olsun. O zaman $\alpha(Q)$ da öyledir, dolayısıyla bir $g \in G$ için $\alpha(Q) = gQg^{-1}$'dir (@thm:syl-second). Madde 1 gereğince $x^{-1}\alpha(x) = g^{-1}$, yani $\alpha(x) = xg^{-1}$ olan bir $x \in G$ vardır. $P = xQx^{-1}$ alın. O zaman şu olur:
$$
\alpha(P) = \alpha(x)\,\alpha(Q)\,\alpha(x)^{-1} = xg^{-1} \cdot gQg^{-1} \cdot gx^{-1} = P .
$$

*Madde 2, teklik.* $P$ de $gPg^{-1}$ de kendilerine götürülsün. O zaman $gPg^{-1} = \alpha(g)P\alpha(g)^{-1}$'dir, dolayısıyla $g^{-1}\alpha(g)$, $L = N_G(P)$'nin içindedir. $\alpha$ otomorfizması $L$'yi kendisine götürür ve $L$'ye kısıtlaması sabit noktasızdır. $L$ grubu için Madde 1 gereğince $y^{-1}\alpha(y) = g^{-1}\alpha(g)$ olan bir $y \in L$ vardır. $G$ için Madde 1 gereğince $g = y \in L$ elde ederiz. Demek ki $gPg^{-1} = P$'dir.

*Madde 3.* $\alpha(x)M = xM$ olduğunu varsayın. O zaman $x^{-1}\alpha(x) \in M$'dir. $M$ grubu için Madde 1 gereğince $y^{-1}\alpha(y) = x^{-1}\alpha(x)$ olan bir $y \in M$ vardır. $G$ için Madde 1 gereğince $x = y$ elde ederiz. Demek ki $xM = M$'dir.

*Madde 4.* Madde 1 gereğince $x = y^{-1}\alpha(y)$ yazın. O zaman çarpım şudur:
$$
y^{-1}\alpha(y) \cdot \alpha(y)^{-1}\alpha^2(y) \cdots \alpha^{n-1}(y)^{-1}\alpha^n(y) = y^{-1}\alpha^n(y) = 1 .
$$
:::

$G \ne 1$ ise bir iç otomorfizma hiçbir zaman sabit noktasız değildir. $g$ ile eşleme $g$'yi, 1 ile eşleme her şeyi sabit bırakır. Demek ki bütün otomorfizmaları iç olduğundan $S_3$'ün sabit noktasız hiçbir otomorfizması yoktur. Aynı akıl yürütme, dış otomorfizması olmayan her $G \ne 1$ grubu için iş görür.

## Mertebe iki

::: proposition prop:frbg-order-two (Mertebesi iki olan sabit noktasız otomorfizmalar) {lean="none: Mathlib has it as MonoidHom.FixedPointFree.coe_eq_inv_of_sq_eq_one and commute_all_of_involutive"}
$\alpha$, sonlu bir $G$ grubunun $\alpha^2 = 1$ olan sabit noktasız bir otomorfizması olsun. O zaman bütün $x \in G$ için $\alpha(x) = x^{-1}$'dir. $G$ grubu değişmelidir ve mertebesi tek sayıdır.
:::

::: proof
@prop:frbg-automorphism önermesinin 4. maddesi $n = 2$ ile $x\,\alpha(x) = 1$ verir, dolayısıyla $\alpha(x) = x^{-1}$'dir. $\alpha$ bir homomorfizma olduğundan bütün $x, y$ için $y^{-1}x^{-1} = (xy)^{-1} = \alpha(xy) = x^{-1}y^{-1}$'dir. Demek ki $G$ değişmelidir. $|G|$ çift sayı olsaydı mertebesi 2 olan bir $x$ elemanı olurdu. Bu eleman $x^{-1} = x$ koşulunu sağlar, dolayısıyla $\alpha$ onu sabit bırakırdı.
:::

@fig:frbg-inversion $G = \mathbb{Z}/9$ durumunu gösterir. Önerme, @prop:frbg-even önermesinin ana parçasını yeniden verir.

::: figure fig:frbg-inversion {fig=a15-frbg-inversion width=0.85}
$\mathbb{Z}/9$'un $\alpha(x) = -x$ otomorfizması. Solda: elemanların dört ikili halinde yerlerini değiştirir ve yalnızca 0'ı sabit bırakır. Sağda: $x \mapsto \alpha(x) - x = -2x$ dönüşümü birebir örtendir. Okları $1 \to 7 \to 4 \to 1$ döngüsünü, $2 \to 5 \to 8 \to 2$ döngüsünü ve 0, 3 ve 6'da ilmekleri oluşturur.
:::

Burada sonluluk gereklidir. $F$, $a$ ve $b$ üzerindeki serbest grup olsun ve $\alpha$, $a$ ile $b$'nin yerlerini değiştirsin. 1'den farklı bir indirgenmiş kelime, farklı bir indirgenmiş kelimeye götürülür, çünkü ilk harf değişir. Demek ki $\alpha$ sabit noktasızdır ve mertebesi 2'dir, ama $F$ değişmeli değildir.

## Mertebe üç

Mertebesi 3 olan otomorfizmalar için grup değişmeli olmak zorunda değildir.

::: example ex:frbg-heisenberg (Değişmeli olmayan bir çekirdek)
$G$, $\mathbb{F}_7$'nin elemanlarının bütün üçlülerinin kümesi ve çarpımı şu olsun:
$$
(a, b, c)(a', b', c') = (a + a', \, b + b', \, c + c' + ab') .
$$
Bu, köşegeninde 1 olan üst üçgensel $3 \times 3$ matrislerin, mertebesi $7^3 = 343$ olan grubudur. Değişmeli değildir: $(1, 0, 0)(0, 1, 0) = (1, 1, 1)$ ve $(0, 1, 0)(1, 0, 0) = (1, 1, 0)$'dır. Şu dönüşümü alın:
$$
\alpha(a, b, c) = (2a, 2b, 4c) .
$$
$\alpha(a, b, c)\,\alpha(a', b', c')$'nin üçüncü bileşeni $4c + 4c' + 2a \cdot 2b'$'dir ve bu, çarpımın üçüncü bileşeninin 4 katıdır. Demek ki $\alpha$ bir otomorfizmadır. 2 ve 4 sayılarının 7 modülünde mertebesi 3'tür, dolayısıyla $\alpha$'nın mertebesi 3'tür. $2a = a$, $2b = b$ ve $4c = c$ denklemlerinin yalnızca 0 çözümü vardır. Demek ki $\alpha$ sabit noktasızdır ve $G \rtimes \langle \alpha \rangle$, mertebesi $343 \cdot 3 = 1029$ olan bir Frobenius grubudur. $G$ çekirdeği değişmeli değildir.
:::

Bu örnekteki $G$ grubunun nilpotentlik sınıfı 2'dir. Mertebesi 3 olan sabit noktasız bir otomorfizma daha büyük bir sınıfa hiçbir zaman izin vermez (@exr:frbg-order-three). Mertebesi herhangi bir asal olan sabit noktasız bir otomorfizma bir grup hakkında ne söyler? Sonraki kısım Thompson'ın cevabını ispatlar: grup nilpotenttir.

::: check chk:frbg-automorphisms
1. Hangi $n \ge 2$ için $\mathbb{Z}/n$'nin sabit noktasız bir otomorfizması vardır?
2. $\mathbb{Z}/2 \times \mathbb{Z}/2$'nin bütün sabit noktasız otomorfizmalarını bulun.
3. $\alpha$, sonlu bir $G$ grubunun mertebesi 5 olan sabit noktasız bir otomorfizması olsun. $|G|$'nin 5 modülünde kalanı nedir?
:::
