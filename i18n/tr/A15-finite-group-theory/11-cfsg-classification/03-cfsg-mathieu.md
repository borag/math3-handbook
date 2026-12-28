---
title: Mathieu grupları
source: content/A15-finite-group-theory/11-cfsg-classification/03-cfsg-mathieu.md
source_hash: "94ae43db"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kısım 1.1'deki iki karıştırma 12 nokta üzerinde 5 kat geçişli bir grup verdi ve mertebesini bir bilgisayar buldu. Şimdi bu grubu ve dört başka grubu elle kuruyoruz. 2 kat geçişli bir grupla başlıyor ve birbiri ardından noktalar ekliyoruz. Her yeni nokta, grubun geçişliliğini bir basamak yükseltir.

## Yeni bir nokta

Böyle bir adımı zaten biliyoruz.

::: example ex:cfsg-projective-line (Doğrudan projektif doğruya)
$G$, $\mathbb{F}_q$ cismi üzerinde $a \ne 0$ olan $y \mapsto ay + b$ dönüşümlerinin grubu olsun. Kesin 2 kat geçişlidir. $G$'nin sabit bıraktığı bir $\infty$ noktası ekleyin. $h$, $0$ ile $\infty$'un yerlerini değiştiren $y \mapsto 1/y$ dönüşümü olsun. Üç özelliği vardır.

- $h^2 = 1$'dir.
- $h$, $0$'ın $G$'deki sabitleyenini normaller, çünkü $y \mapsto ay$ dönüşümünü $y \mapsto a^{-1}y$'ye çevirir.
- $g \in G$, $y \mapsto 1 - y$ dönüşümü olsun. O zaman $gh$, $y \mapsto 1 - 1/y$ dönüşümüdür ve $(gh)^3 = 1$'dir.

@prop:prim-pgl2 gereğince $\langle G, h \rangle$ grubu kesin 3 kat geçişli $\mathrm{PGL}_2(q)$ grubudur ve $\infty$'un onun içindeki sabitleyeni yine $G$'dir.
:::

Genel olarak $X$ üzerinde bir $G$ permütasyon grubuyla ve $X$'te olmayan bir $\infty$ sembolüyle başlayın. $G$'yi, $X \cup \{\infty\}$'un $\infty$'u sabit bırakan permütasyonlarının bir grubu olarak görüyoruz.

::: definition def:cfsg-transitive-extension (Geçişli genişletme) {lean="none: not in Mathlib"}
$X \cup \{\infty\}$ üzerinde, $\infty$'un sabitleyeni $G$ olan geçişli bir $G^{+}$ permütasyon grubuna $G$'nin bir **geçişli genişletme**si (transitive extension) denir.
:::

Yörünge-sabitleyen teoremi gereğince $|G^{+}| = (|X| + 1)\,|G|$'dir. Grupların çoğunun geçişli genişletmesi yoktur ve @exr:cfsg-agl-no-extension buna bir örnek verir. $\infty$'u yerinden oynatan bir $h$ permütasyonu eklersek $\langle G, h \rangle$ grubu geçişli olur. Tehlike, grubun fazla büyük olması, yani $\infty$'u $G$'nin elemanlarından başka elemanların da sabit bırakmasıdır. Örnekteki üç özellik bunu dışlar.

::: lemma lem:cfsg-extension (Bir nokta daha) {lean="none: the tie to MulAction.IsMultiplyPretransitive is not made yet"}
$G$, sonlu bir $X$ kümesi üzerinde, $k \ge 2$ olmak üzere $k$ kat geçişli bir permütasyon grubu ve $\infty \notin X$ olsun. $h$, $X \cup \{\infty\}$'un $h(\infty) = x \in X$ olan bir permütasyonu olsun. Şunları varsayın:

1. $h^2 \in G$;
2. $hG_xh^{-1} = G_x$;
3. $gx \ne x$ ve $(gh)^3 \in G$ olan bir $g \in G$ vardır.

O zaman $G^{+} = \langle G, h \rangle$, $G$'nin geçişli bir genişletmesidir. Küme olarak $G^{+} = G \cup GhG$'dir. $G^{+}$ grubu $X \cup \{\infty\}$ üzerinde $(k+1)$ kat geçişlidir ve $G$ kesin $k$ kat geçişliyse kesin $(k+1)$ kat geçişlidir.
:::

::: proof
Plan şudur. $D = G \cup GhG$ kümesinin çarpma altında kapalı olduğunu gösteririz. O zaman $D$ grubun tamamıdır ve $D$'nin hangi elemanlarının $\infty$'u sabit bıraktığını okuyabiliriz.

*$hGh \subseteq D$ ise $D$ kümesi kapalıdır.* $GG = G$ olduğundan $GD = D = DG$'dir. Demek ki $D$'nin iki elemanının çarpımı $D$'dedir; belki yalnızca ikisi de $GhG$'de olduğunda değildir. Böyle bir çarpım, $a, b, c \in G$ olmak üzere $b\,hah\,c$ biçimindedir. $hah$, $D$'de ise bu da $D$'dedir.

*$G$'nin iki tür elemanı.* $a \in G$ olsun. $k \ge 2$ olduğundan $G_x$ grubu @lem:prim-one-point-more gereğince $X \setminus \{x\}$ üzerinde geçişlidir. $ax \ne x$ olduğunu varsayın. O zaman $b(gx) = ax$ olan bir $b \in G_x$ vardır. Demek ki $c = (bg)^{-1}a$, $x$'i sabit bırakır ve $b, c \in G_x$ olmak üzere $a = bgc$'dir. Böylece $G$'nin her elemanı $G_x$'te ya da $G_x\,g\,G_x$'tedir.

*Birinci durum: $a \in G_x$.* O zaman $hah = (hah^{-1})h^2$'dir. Birinci çarpan ikinci özellik gereğince, $h^2$ ise birinci özellik gereğince $G$'dedir. Demek ki $hah \in G$'dir.

*İkinci durum: $b, c \in G_x$ olmak üzere $a = bgc$.* Şöyle yazın:
$$
hah = (hbh^{-1})\,(hgh)\,(h^{-1}ch) .
$$ {#eq:cfsg-hah}
İkinci özellik birinci ve sonuncu çarpanı $G_x$'e koyar. Ortadaki çarpan için $d = (gh)^3 \in G$'yi kullanın. $gh\,gh\,gh = d$ eşitliğinden şunu elde ederiz:
$$
hgh = g^{-1}\,d\,h^{-1}g^{-1}, \qquad h^{-1} = h\,h^{-2} \in hG .
$$ {#eq:cfsg-braid}
Demek ki $hgh \in GhG$ ve $hah \in GhG \subseteq D$'dir.

*Grup.* Şimdi $D$, permütasyonlardan oluşan, boş olmayan, sonlu ve çarpma altında kapalı bir kümedir. Demek ki bir gruptur. $G$'yi ve $h$'yi içerir ve $\langle G, h \rangle$'nin içindedir. Dolayısıyla $G^{+} = D$'dir.

*$\infty$'un sabitleyeni.* $u = ahb$, $a, b \in G$ olmak üzere $GhG$'nin bir elemanı olsun. $b$, $\infty$'u sabit bıraktığından $u(\infty) = a(h(\infty)) = ax \in X$'tir. Demek ki $GhG$'nin hiçbir elemanı $\infty$'u sabit bırakmaz ve $\infty$'un $G^{+}$'daki sabitleyeni tam olarak $G$'dir.

*Geçişlilik.* $G$ grubu $X$ üzerinde geçişlidir ve $h$, $\infty$'u $X$'in bir noktasına gönderir. Demek ki $G^{+}$ geçişlidir. @lem:prim-one-point-more lemmasının 1. maddesi gereğince, $Y$'de bir nokta alarak, $(k+1)$ kat geçişlidir. $G$'nin kesin $k$ kat geçişli olduğunu varsayın ve $n = |X|$ olsun. O zaman $|G| = n(n-1)\cdots(n-k+1)$ ve $|G^{+}| = (n+1)|G|$'dir. Demek ki $G^{+}$, aynı lemmanın 2. maddesi gereğince kesin $(k+1)$ kat geçişlidir.
:::

@fig:cfsg-extension, noktaların permütasyonlarını ve $G^{+}$'nın iki parçasını gösterir.

::: figure fig:cfsg-extension {fig=a15-cfsg-extension width=0.95}
Bir nokta daha üzerine lemma. (a) $h$ permütasyonu, yeni $\infty$ noktası ile bir $x$ noktasının yerlerini değiştirir ve $g$, $x$'i $X$'in içinde hareket ettirir. (b) $G^{+}$'nın elemanları, $\infty$'un görüntüsüne göre sıralanmış olarak. $\infty$'u sabit bırakanlar $G$'nin elemanlarıdır. Öbür kutuların hepsi birlikte $GhG$ çift yan kümesidir; $X$'in her $ax$ noktası için bir $ahG$ kutusu vardır. Bütün kutuların büyüklüğü aynıdır, $|G|$'dir.
:::

Aşağıdaki bütün adımlarda $h$, $\infty$ ile $x$'in yerlerini değiştirir. O zaman $gh$, $\infty$'u $gx$'e gönderir. Her seferinde öyle bir $g$ buluruz ki $\infty$, $gx$ ve $x$ noktaları $gh$'nin uzunluğu 3 olan bir devrini oluşturur ve $(gh)^3 = 1$ olur.

## Dokuz noktadan on ikiye

$z$, $\mathbb{F}_9$ cisminin $z^2 = 1 - z$ olan bir elemanı olsun. Kuvvetleri şunlardır:
$$
z^0, \dots, z^7 = 1,\ z,\ 1 - z,\ -1 - z,\ -1,\ -z,\ z - 1,\ z + 1 .
$$ {#eq:cfsg-powers}
Demek ki sıfırdan farklı elemanlar $z$'nin kuvvetleridir ve $z^4 = -1$'dir. Kareler, üssü çift sayı olan kuvvetlerdir. $y \mapsto y^3$ dönüşümü toplamları ve çarpımları korur. Şunları alalım:
$$
a(y) = z^2y, \qquad b(y) = z\,y^3 .
$$ {#eq:cfsg-quaternion}
$a^2(y) = -y$, $b^2(y) = z(zy^3)^3 = z^4y^9 = -y$ ve $ba(y) = z^7y^3 = a^{-1}b(y)$ olduğunu hesaplarız. Demek ki $Q = \langle a, b \rangle$, mertebesi 8 olan bir [[quaternion-group|kuaterniyon grubu]]dur. $c$ sıfırdan farklı bir kare olmak üzere dört $y \mapsto cy$ dönüşümünden ve $c$ kare olmamak üzere dört $y \mapsto cy^3$ dönüşümünden oluşur. Bu sekiz dönüşüm $1$'i sekiz farklı $c$ elemanına gönderir. Demek ki $Q$, sıfırdan farklı elemanlar üzerinde düzenlidir.

$M_9$, $q \in Q$ ve $t \in \mathbb{F}_9$ olmak üzere $y \mapsto q(y) + t$ dönüşümlerinin grubu olsun. Bu, Kısım 6.1'deki 72 elemanlı ikinci gruptur. Dokuz nokta üzerinde geçişlidir ve $0$'ın sabitleyeni olan $Q$, öbür noktalar üzerinde düzenlidir. Demek ki $M_9$ kesin 2 kat geçişlidir.

Üç nokta ekliyoruz: $\infty_1, \infty_2, \infty_3$. İkinci adım için şu dönüşüm gerekir:
$$
L(y) = z^2y + z\,y^3 .
$$ {#eq:cfsg-map-l}
Bu dönüşüm $0$'ı sabit bırakır ve toplamları korur. $z$'nin kuvvetleri üzerinde, üslerin $(1\ 2)(3\ 7)(5\ 6)$ permütasyonu olarak etki eder ve $1$ ile $-1$'i sabit bırakır.

::: example ex:cfsg-small-chain (On, on bir ve on iki nokta)
Her $h_i$ iki noktanın yerlerini değiştirir ve öbür noktalar üzerinde bir formülle etki eder.

| adım | $h_i$'nin yerlerini değiştirdiği noktalar | öbür noktalar üzerinde $h_i$ | yeni grup |
| --- | --- | --- | --- |
| 1 | $0$ ve $\infty_1$ | $y \mapsto 1/y$ | $M_{10} = \langle M_9, h_1 \rangle$ |
| 2 | $\infty_1$ ve $\infty_2$ | $y \mapsto L(y)$ | $M_{11} = \langle M_{10}, h_2 \rangle$ |
| 3 | $\infty_2$ ve $\infty_3$ | $y \mapsto y^3$ ve $\infty_1$ sabit kalır | $M_{12} = \langle M_{11}, h_3 \rangle$ |

@lem:cfsg-extension lemmasının üç özelliğini her adım için test ederiz.

*Adım 1: $G = M_9$ ve $x = 0$.* $1/(1/y) = y$ olduğundan $h_1^2 = 1$'dir. $y \mapsto cy$'nin $h_1$ ile eşleniği $y \mapsto c^{-1}y$, $y \mapsto cy^3$'ünki ise $y \mapsto c^{-1}y^3$'tür. $c$ ile $c^{-1}$'in ya ikisi de karedir ya da ikisi de değildir, dolayısıyla $h_1$, $Q$'yu normaller. $j = z^2$ olsun, böylece $j^2 = -1$ olur, ve $g(y) = y + j$ olsun. O zaman $gh_1$, $\infty_1$'i $j$'ye, $j$'yi $j^{-1} + j = 0$'a ve $0$'ı $\infty_1$'e gönderir. Öbür her $y$ için görüntüler şunlardır:
$$
y \ \mapsto\ \frac{jy + 1}{y} \ \mapsto\ \frac{y}{jy + 1} + j = \frac{j}{jy + 1} \ \mapsto\ \frac{jy + 1}{j} + j = y .
$$ {#eq:cfsg-step-one}
Demek ki $(gh_1)^3 = 1$'dir.

*Adım 2: $G = M_{10}$ ve $x = \infty_1$, dolayısıyla $G_x = M_9$.* $L$'nin üsler üzerindeki kuralı $L^2 = 1$ olduğunu gösterir, dolayısıyla $h_2^2 = 1$'dir. $L$ toplamları koruduğundan $t$ ile ötelemeyi $L(t)$ ile ötelemeye çevirir. Sonra şunu buluruz:
$$
La(y) = z^4y + z^7y^3 = z(z^2y + zy^3)^3 = bL(y) .
$$ {#eq:cfsg-lab}
Demek ki $LaL^{-1} = b$ ve $LbL^{-1} = a$'dır ve $h_2$, $M_9$'u normaller. $\infty_1$'i yerinden oynatan $g = h_1$'i alın. $h_1h_2$ çarpımı $\infty_2$'yi $0$'a, $0$'ı $\infty_1$'e ve $\infty_1$'i $\infty_2$'ye gönderir. Üsler üzerinde $h_1$, 8 modülünde $k \mapsto -k$'dir. Demek ki $h_1h_2$ orada $(1\ 6\ 3)(2\ 7\ 5)$'tir ve $0$ ile $4$'ü sabit bırakır. Dolayısıyla $(h_1h_2)^3 = 1$'dir.

*Adım 3: $G = M_{11}$ ve $x = \infty_2$, dolayısıyla $G_x = M_{10}$.* $y^9 = y$ olduğundan $h_3^2 = 1$'dir. $t$ ile ötelemenin $h_3$ ile eşleniği, $t^3$ ile ötelemedir. $a$ ve $b$'nin eşlenikleri $y \mapsto z^6y$ ve $y \mapsto z^3y^3$'tür ve ikisi de $Q$'dadır. Son olarak $(1/y)^3 = 1/y^3$ olduğundan $h_3$, $h_1$ ile değişmelidir. Demek ki $h_3$, $M_{10}$'u normaller. $g = h_2$ alın. $h_2h_3$ çarpımı $\infty_3$'ü $\infty_1$'e, $\infty_1$'i $\infty_2$'ye ve $\infty_2$'yi $\infty_3$'e gönderir. Üsler üzerinde $h_3$, 8 modülünde $k \mapsto 3k$'dir ve $h_2h_3$, $(1\ 7\ 6)(2\ 5\ 3)$'tür. Dolayısıyla $(h_2h_3)^3 = 1$'dir.

Lemma, on nokta üzerinde mertebesi 720 olan kesin 3 kat geçişli bir $M_{10}$ grubu verir. Sonra $M_{11}$'i ve $M_{12}$'yi verir.
:::

Bu örneğin her satırını kalemle kontrol edebilirsiniz. `TestExtensions`, bu kısmın altı adımının hepsi için üç özelliği test eder. Şu satırlar üç permütasyonu kurar. `onNine`'ın içinde üsler için kural durur, `exchange` ise iki noktanın yerlerini değiştirir.

```go file=examples/A15/cfsg/mathieu.go region=small
    h1 := exchange(onNine(func(k int) int { return -k }), 0, Inf1)
    h2 := exchange(onNine(func(k int) int { return [8]int{0, 2, 1, 7, 4, 6, 5, 3}[k] }), Inf1, Inf2)
    h3 := exchange(onNine(func(k int) int { return 3 * k }), Inf2, Inf3)
```

## 21 noktadan 24'e

İkinci zincir daha büyük bir grupla başlar. $\alpha^2 = \alpha + 1$ olmak üzere $\mathbb{F}_4 = \{0, 1, \alpha, \alpha^2\}$ olsun. Burada $2 = 0$'dır, dolayısıyla işaretlerin önemi yoktur. $\mathbb{F}_4^3$'ün orijinden geçen $(64 - 1)/3 = 21$ doğrusu $[u, v, w]$ noktalarıdır. $\mathrm{PSL}_3(4)$ grubu bunlar üzerinde etki eder. @lem:pslq-points gereğince 2 kat geçişlidir ve @thm:pslq-orders gereğince 20 160 elemanı vardır. $p = [1, 0, 0]$ olsun ve 21 noktanın üç dönüşümünü tanımlayın:
$$
f_1 = [u^2 + vw,\ v^2,\ w^2], \qquad f_2 = [u^2,\ v^2,\ \alpha w^2], \qquad f_3 = [u^2,\ v^2,\ w^2] .
$$ {#eq:cfsg-plane-maps}
Üçü de iyi tanımlıdır, çünkü $(u, v, w)$'nin bir $\lambda$ çarpanı $\lambda^2$ çarpanı olur. Üçü de $p$'yi sabit bırakır. $u^4 = u$ ve $\alpha^3 = 1$ olduğundan her birinin karesi $1$'dir. $f_1$ için bu, $(u^2 + vw)^2 + v^2w^2 = u^4 = u$'dur.

::: example ex:cfsg-large-chain (22, 23 ve 24 nokta)
$\infty_1, \infty_2, \infty_3$ yine yeni noktalardır ve her $h_i$ iki noktanın yerlerini değiştirir.

| adım | $h_i$'nin yerlerini değiştirdiği noktalar | öbür noktalar üzerinde $h_i$ | yeni grup |
| --- | --- | --- | --- |
| 1 | $p$ ve $\infty_1$ | $f_1$ | $M_{22} = \langle \mathrm{PSL}_3(4), h_1 \rangle$ |
| 2 | $\infty_1$ ve $\infty_2$ | $f_2$ | $M_{23} = \langle M_{22}, h_2 \rangle$ |
| 3 | $\infty_2$ ve $\infty_3$ | $f_3$ ve $\infty_1$ sabit kalır | $M_{24} = \langle M_{23}, h_3 \rangle$ |

$f_i^2 = 1$ olduğundan her adımda $h_i^2 = 1$'dir. Bir $B$ matrisi için $B^{(2)}$, elemanlarının karelerinden oluşan matris olsun. Kare alma $\mathbb{F}_4$'te toplamları ve çarpımları korur, dolayısıyla $\det B^{(2)} = (\det B)^2$'dir.

*Adım 1: $G = \mathrm{PSL}_3(4)$ ve $x = p$.* $G_p$'nin bir elemanı şöyle bir matristen gelir:
$$
A = \begin{pmatrix} a & r \\ 0 & B \end{pmatrix}, \qquad a \det B = 1 ,
$$ {#eq:cfsg-block}
Burada $r = (r_1, r_2)$'dir ve $B = (b_{ij})$, $2 \times 2$ bir matristir. Bir noktayı $n = (v, w)$ olmak üzere $[u, n]$ diye yazın. Önce $Af_1$ onu $[a u^2 + a vw + r_1v^2 + r_2w^2,\ Bn^{(2)}]$'ye gönderir; burada $n^{(2)} = (v^2, w^2)$'dir. Şimdi $f_1$'i uygulayın. Son iki koordinatın karesi alınır ve bunlar $B^{(2)}n$ olur. Birinci koordinat, eski birinci koordinatın karesi artı $Bn^{(2)}$'nin iki elemanının çarpımı olur:
$$
a^2u + a^2v^2w^2 + r_1^2v + r_2^2w + b_{11}b_{21}v + (b_{11}b_{22} + b_{12}b_{21})v^2w^2 + b_{12}b_{22}w .
$$ {#eq:cfsg-first-coordinate}
Parantezin değeri $\det B = a^{-1} = a^2$'dir. Demek ki $v^2w^2$'li iki terim birbirini götürür ve sonuç $u, v, w$'ye göre doğrusaldır. Matrisinin blokları $a^2$ ve $B^{(2)}$'dir, dolayısıyla determinantı $a^2(\det B)^2 = 1$'dir. Böylece $f_1Af_1$, $G_p$'dedir ve $h_1$, $G_p$'yi normaller.

Matrisinin determinantı $-1 = 1$ olan $g = [v, u, w]$'yi alın. $p$'yi yerinden oynatır. $gh_1$ çarpımı $\infty_1$'i $[0, 1, 0]$'a, bu noktayı $p$'ye ve $p$'yi $\infty_1$'e gönderir. $w = 0$ olan öbür noktalar, $v \ne 0$ olmak üzere $[1, v, 0]$'dır ve $v^3 = 1$ olduğundan $gf_1$ bunları $[v^2, 1, 0] = [1, v, 0]$'a gönderir. $[u, v, 1]$ noktaları için $(u, v)$ ikililerine bakarız:
$$
(u, v) \ \mapsto\ (v^2,\ u^2 + v) \ \mapsto\ (u + v^2,\ u^2) \ \mapsto\ (u, v) .
$$ {#eq:cfsg-pairs-cycle}
Demek ki $(gh_1)^3 = 1$'dir.

*Adım 2: $G = M_{22}$ ve $x = \infty_1$, dolayısıyla $G_x = \mathrm{PSL}_3(4)$.* $D$, elemanları $1, 1, \alpha$ olan köşegen matris olsun. O zaman $f_2Af_2 = DA^{(2)}D^{-1}$'in determinantı $(\det A)^2 = 1$'dir. Demek ki $h_2$, $G_x$'i normaller. $g = h_1$ alın. $h_1h_2$ çarpımı $\infty_2$'yi $p$'ye, $p$'yi $\infty_1$'e ve $\infty_1$'i $\infty_2$'ye gönderir. Öbür noktalar üzerinde şudur:
$$
f_1f_2 = [u + \alpha v^2w^2,\ v,\ \alpha^2w] .
$$ {#eq:cfsg-f1f2}
$v^2w^2$ çarpımı her uygulamada $\alpha^4 = \alpha$ çarpanını alır. Demek ki üç uygulama $u$'ya $(\alpha + \alpha^2 + \alpha^3)v^2w^2 = 0$ ekler ve $w$'yi $\alpha^6 = 1$ ile çarpar. Böylece $(h_1h_2)^3 = 1$'dir.

*Adım 3: $G = M_{23}$ ve $x = \infty_2$, dolayısıyla $G_x = M_{22}$.* $f_3Af_3 = A^{(2)}$ eşleniğinin determinantı 1'dir ve $f_3f_1 = f_1f_3$'tür. Demek ki $h_3$, $\mathrm{PSL}_3(4)$'ü normaller ve $h_1$ ile değişmelidir. Böylece $M_{22}$'yi normaller. $g = h_2$ alın. $h_2h_3$ çarpımı $\infty_3$'ü $\infty_1$'e, $\infty_1$'i $\infty_2$'ye ve $\infty_2$'yi $\infty_3$'e gönderir. Düzlem üzerinde, küpü $1$ olan $f_2f_3 = [u, v, \alpha w]$'dir. Böylece $(h_2h_3)^3 = 1$'dir.
:::

@fig:cfsg-mathieu altı adımı bir araya getirir.

::: figure fig:cfsg-mathieu {fig=a15-cfsg-mathieu width=0.95}
İki zincir. Her kutu bir grubu, nokta sayısını ve mertebesini gösterir. Bir ok bir nokta ekler ve oktaki sayı yeni nokta sayısıdır. Bu, mertebenin kaç katına çıktığını da söyler. Basit gruplar boyalıdır. $M_9$ ve $M_{10}$ grupları basit değildir.
:::

## Beş grup basittir

$M_{11}$, $M_{12}$, $M_{22}$, $M_{23}$ ve $M_{24}$ gruplarına **Mathieu grubu** (Mathieu group) denir.

::: theorem thm:cfsg-mathieu (Mathieu grupları) {lean="none: the groups are not in Mathlib"}
Mathieu gruplarının mertebeleri, geçişlilikleri ve nokta sabitleyenleri bu tablodaki gibidir ve beşi de basittir.

| grup | nokta sayısı | mertebe | geçişlilik | bir noktanın sabitleyeni |
| --- | --- | --- | --- | --- |
| $M_{11}$ | 11 | 7920 | kesin 4 kat geçişli | $M_{10}$, mertebesi 720 |
| $M_{12}$ | 12 | 95 040 | kesin 5 kat geçişli | $M_{11}$ |
| $M_{22}$ | 22 | 443 520 | 3 kat geçişli | $\mathrm{PSL}_3(4)$ |
| $M_{23}$ | 23 | 10 200 960 | 4 kat geçişli | $M_{22}$ |
| $M_{24}$ | 24 | 244 823 040 | 5 kat geçişli | $M_{23}$ |

$M_{11}$'de iki noktanın sabitleyeni $M_9$'dur; bu, $(\mathbb{Z}/3)^2$ ile mertebesi 8 olan bir kuaterniyon grubunun bir yarı direkt çarpımıdır.
:::

::: proof
Planın iki parçası vardır. Tablo iki zincirden çıkar. Basitlik için, dört durumda basit bir nokta sabitleyeni işe yarar, $M_{11}$ için ise mertebesi 11 olan elemanları sayarız.

*Tablo.* @ex:cfsg-small-chain ve @ex:cfsg-large-chain, altı adımın hepsi için @lem:cfsg-extension lemmasının varsayımlarını doğrular. Birinci zincir, mertebesi 72 olan kesin 2 kat geçişli bir grupla başlar. Demek ki mertebeler $72 \cdot 10 = 720$, sonra $720 \cdot 11 = 7920$ ve $7920 \cdot 12 = 95\,040$'tır. İkinci zincir, mertebesi 20 160 olan 2 kat geçişli bir grupla başlar. Demek ki mertebeler $20\,160 \cdot 22 = 443\,520$, sonra $443\,520 \cdot 23 = 10\,200\,960$ ve $10\,200\,960 \cdot 24 = 244\,823\,040$'tır. Geçişliliği ve sabitleyenleri de lemma verir. $M_{10}$'da bir noktanın sabitleyeni $M_9$'dur; onun ötelemeleri, tümleyeni $Q$ olan bir $(\mathbb{Z}/3)^2$ normal alt grubu oluşturur.

*$M_{11}$ grubu.* $G = M_{11}$ ve $N \ne 1$ bir normal alt grup olsun. $G$ grubu 2 kat geçişlidir, dolayısıyla ilkeldir (@prop:prim-two-transitive) ve $N$, 11 nokta üzerinde geçişlidir (@thm:prim-normal-transitive). Demek ki 11, $|N|$'yi böler. $P$, $N$'nin bir Sylow 11-alt grubu olsun. $7920 = 11 \cdot 720$ olduğundan ve 11, 720'yi bölmediğinden $P$'nin mertebesi 11'dir ve $P$, $G$'nin de bir Sylow alt grubudur.

$P$'nin bir üreteci, uzunluğu 11 olan bir devirdir. Demek ki $P$ geçişlidir ve $\operatorname{Sym}(11)$'deki merkezleyeni @thm:prim-centralizer gereğince yarı düzenlidir. 11 nokta üzerinde yarı düzenli bir grubun en çok 11 elemanı vardır, dolayısıyla $C_G(P) = P$'dir. Demek ki $N_G(P)/P$, mertebesi 10 olan devirli $\operatorname{Aut}(P)$ grubunun bir alt grubuna izomorftur. Böylece 10'un bir $d$ böleniyle $|N_G(P)| = 11d$'dir. $G$'nin Sylow 11-alt gruplarının sayısı $720/d$'dir ve 11 modülünde $\equiv 1$'dir (@thm:syl-third). $720 = 65 \cdot 11 + 5$ olduğundan bu, 11 modülünde $d \equiv 5$ demektir. Demek ki $d = 5$ ve $|N_G(P)| = 55$'tir.

Frattini argümanı gereğince (@prop:syl-frattini) $G = N\,N_G(P)$'dir. Demek ki $|G : N| = |N_G(P) : N_G(P) \cap N|$'dir. $P \subseteq N$ olduğundan bu indeks $55/11 = 5$'i böler. İndeksin 5 olduğunu varsayın. O zaman $|N| = 1584$ ve $N_N(P) = P$'dir. Demek ki $N$'nin $1584/11 = 144$ Sylow 11-alt grubu vardır. Bunların herhangi ikisi yalnızca 1'de kesişir, dolayısıyla $N$'nin mertebesi 11 olan $144 \cdot 10 = 1440$ elemanı vardır. Geriye 144 başka eleman kalır. $y$, 11 noktadan biri olsun. $N_y$ sabitleyeninin $1584/11 = 144$ elemanı vardır ve bunların hiçbirinin mertebesi 11 değildir, çünkü uzunluğu 11 olan bir devir hiçbir noktayı sabit bırakmaz. Demek ki $N_y$, öbür 144 elemanın kümesidir. Bu, her $y$ noktası için geçerlidir. Demek ki $N_y$'nin bir elemanı bütün noktaları sabit bırakır ve $N_y = 1$'dir; bu bir çelişkidir. Böylece $|G : N| = 1$'dir ve $M_{11}$ basittir.

*Öbür dört grup.* $G$, $M_{12}$, $M_{22}$, $M_{23}$ ve $M_{24}$'ten biri olsun. 2 kat geçişlidir, dolayısıyla ilkeldir. $G$'nin düzenli bir $R$ normal alt grubu olduğunu varsayın. @thm:prim-regular-normal teoreminin 1. maddesi gereğince noktaların sayısı olan $|R|$ bir asalın kuvvetidir. 12, 22 ve 24 için bu yanlıştır. 23 için 3. maddeyi kullanın: $M_{23}$ 4 kat geçişlidir, dolayısıyla nokta sayısı 4 olurdu. Demek ki düzenli bir normal alt grup yoktur. @prop:prim-simple-stabilizer gereğince, nokta sabitleyeni basitse $G$ grubu basittir. $M_{12}$ için sabitleyen, ispatın ilk parçası gereğince basit olan $M_{11}$'dir. $M_{22}$ için, @thm:pslq-simple gereğince basit olan $\mathrm{PSL}_3(4)$'tür. $M_{23}$ ve $M_{24}$ için bir önceki gruptur.
:::

::: example ex:cfsg-orbit-lengths (Çarpım olarak mertebeler)
Noktaları birbiri ardından sabit bırakın ve yörüngelerin uzunluklarını çarpın (@prop:alt-chain-order). Birinci zincir için $7920 = 11 \cdot 10 \cdot 9 \cdot 8$ ve $95\,040 = 12 \cdot 7920$ elde ederiz ve sonra geriye yalnızca birim eleman kalır. İkinci zincir için yeni noktalar sabit bırakıldıktan sonra düzlem kalır. Sonra düzlemin iki noktası sabit bırakılır; yörüngelerin uzunlukları 21 ve 20'dir. Geriye kalanın $20\,160/420 = 48$ elemanı vardır. İki noktadan geçen doğrunun dışındaki 16 nokta üzerinde geçişlidir. Bunlardan biri de sabit bırakıldıktan sonra mertebesi 3 olan bir grup kalır. Bu grup, doğrunun öbür üç noktasını bir devir içinde hareket ettirir. Böylece şunu elde ederiz:
$$
443520 = 22 \cdot 21 \cdot 20 \cdot 16 \cdot 3, \quad 10200960 = 23 \cdot 443520, \quad 244823040 = 24 \cdot 23 \cdot 443520 .
$$ {#eq:cfsg-orders-large}
Demek ki $M_{24}$'ün bir elemanı, uygun yedi noktanın görüntüleriyle belirlenir.
:::

$M_{10}$ grubu basit değildir. $ad - bc$ determinantı bir kare olan $y \mapsto (ay + b)/(cy + d)$ dönüşümleri onun içinde, indeksi 2 olan bir $\mathrm{PSL}_2(9)$ alt grubu oluşturur. Bu alt grup ötelemeleri, $a$'yı ve determinantı $-1 = z^4$ bir kare olan $h_1$'i içerir. Öbür 360 elemanın mertebeleri 4 ve 8'dir. Demek ki $M_{10}$, @ex:cfsg-atlas içindeki $A_6{\cdot}2$ grubudur.

## Yeniden karıştırmalar

::: example ex:cfsg-shuffles (İki karıştırma $M_{12}$'yi üretir)
Kısım 1.1'deki kartlara yeni adlar verin. $0, 1, \dots, 11$ kartları bu sırayla şu adları alır:
$$
\infty_3,\ 0,\ z^6,\ z^5,\ z,\ \infty_1,\ 1,\ z^3,\ \infty_2,\ z^4,\ z^7,\ z^2
$$ {#eq:cfsg-card-names}
O zaman $r$ ve $s$ karıştırmalarının ikisi de bizim $M_{12}$ grubumuzun elemanlarıdır. Adları bir program buldu ve `TestShuffles`, iki permütasyonun da grupta olduğunu kontrol eder. Karıştırmalar, Kısım 1.1'in gösterdiği gibi, mertebesi 95 040 olan bir grup üretir. Demek ki $M_{12}$'yi üretirler.
:::

Mathieu bu grupları, birkaç harfin, permütasyonlar altında az sayıda değer alan fonksiyonlarını ararken buldu. 1861'de 12 harf üzerindeki grubu kurdu ve 24 harf üzerinde bir grup olduğunu duyurdu. Büyük olanın kurulumu 1873'te geldi [@mathieu1861; @mathieu1873; @hiss2003]. Bizim yolumuz, her seferinde bir nokta, Witt'e dayanır [@witt1938a] ve Rotman'ın kitabı da Bölüm 9'da bu yolu izler [@rotman1995].

Gruplar örüntüleri de korur. 24 kişilik bir kümede, herhangi beş farklı kişi tam olarak bir kulüpte birlikte olacak biçimde 8 üyeli 759 kulüp kurulabilir. Kişilerin, kulüpleri kulüplere gönderen bütün permütasyonlarının grubu $M_{24}$'tür [@hiss2003]. $M_{12}$ için altı noktalı 132 blok vardır ve @exr:cfsg-blocks bunları bulur. Böyle sistemler kombinatorik cildine aittir.

::: check chk:cfsg-mathieu
1. @lem:cfsg-extension lemmasının ispatı, $G$'nin 2 kat geçişli olduğunu nerede kullanır?
2. $M_{12}$'nin kaç elemanı verilen farklı iki noktayı sabit bırakır?
3. $M_{23}$ için olan argüman neden $M_{11}$'in de basit olduğunu ispatlamaz?
:::
