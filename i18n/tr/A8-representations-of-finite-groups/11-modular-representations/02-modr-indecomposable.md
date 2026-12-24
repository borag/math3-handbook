---
title: "Basit ve ayrışmaz modüller"
source: content/A8-representations-of-finite-groups/11-modular-representations/02-modr-indecomposable.md
source_hash: "28149764"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısımda $k$, karakteristiği $p$ olan bir cisimdir ve bütün modüller sonlu boyutludur. Maschke teoremi olmadan iki tür yapı taşının yolları ayrılır: bir bileşim serisinin çarpanları olan basit modüller ve bir direkt toplamın terimleri olan ayrışmaz modüller.

## Ayrışmaz toplam terimleri

A6, @thm:flen-krull-schmidt gereğince her $k[G]$-modülü, ayrışmaz modüllerin bir direkt toplamıdır ve toplam terimleri izomorfizma ve sıra farkıyla tektir. A6, @thm:flen-jordan-holder gereğince bileşim çarpanları da tektir. $p \nmid |G|$ için iki liste aynıdır. $p \mid |G|$ için farklıdır: @prop:modr-cyclic-p önermesindeki $J_p$ modülü ayrışmazdır ve $p$ tane aşikâr bileşim çarpanı vardır.

## Radikal

$J = J(k[G])$, A6, @def:jrad-jacobson-radical tanımındaki radikal olsun. A6, @thm:jrad-characterizations gereğince $J$, her basit modül üzerinde $0$ olarak etki eden elemanların kümesidir. A6, @thm:jrad-semisimple-quotient gereğince $k[G]/J$ yarı basittir. Demek ki basit $k[G]$-modülleri, $k[G]/J$'nin basit modülleridir.

$p \mid |G|$ ise $J \ne 0$'dır. Gerçekten $N = \sum_{g \in G} g$, $N^2 = |G| N = 0$ olan iki yanlı bir ideal gerer (@prop:msk-converse), dolayısıyla A6, @prop:jrad-nil-in-radical gereğince $N \in J$ olur. $p \nmid |G|$ ise $k[G]$ yarı basittir (@cor:msk-semisimple) ve $J = 0$'dır. Devirli bir grup için $J$'yi A6, @prop:jrad-group-algebra hesaplar: $C_p$ için $J$, $(g - 1)$ idealidir.

$\mathbb{F}_2[S_3]$ cebiri radikali iş başında gösterir (@fig:modr-loewy). $r = (1\,2\,3)$ ve $s = (1\,2)$ olsun. $e = 1 + r + r^2$ elemanı merkezîdir ve $re = e$'dir, dolayısıyla karakteristik $2$'de $e^2 = 3e = e$ olur. $P_1 = k[G]e$ idealinin tabanı $e, se$'dir. Burada $r$, $1$ olarak etki eder ve $s$ iki vektörün yerlerini değiştirir, dolayısıyla $P_1$, $S_3/C_3 \cong C_2$'nin $J_2$ modülüdür. @sec:modr-opening kısmındaki $V_0$ düzleminde $r^2 + r + 1 = 0$ olduğundan $e$ orada $0$ olarak etki eder. $S_3$'ün $V_0$ üzerindeki altı matrisi, $\mathrm{GL}_2(\mathbb{F}_2)$'nin altı elemanıdır ve $M_2(\mathbb{F}_2)$'yi gererler. Demek ki $k[G](1 - e) \cong M_2(\mathbb{F}_2)$'dir ve bu, $V_0$'ın iki kopyasının toplamıdır. $k \oplus V_0$ üzerindeki etki $k[G]$'yi, boyutu $5$ olan $k \times M_2(\mathbb{F}_2)$'nin üzerine gönderir. Bu bölüm cebiri yarı basittir, dolayısıyla $J$ çekirdeğin, yani $N = e(1 + s)$ olmak üzere $kN$ doğrusunun içindedir. $N^2 = 0$ olduğundan $J = kN$ ve $J^2 = 0$ elde ederiz.

::: figure fig:modr-loewy {fig=a8-modr-loewy width=0.9}
Ayrışmaz sol ideallerin bir toplamı olarak $\mathbb{F}_2[S_3]$ cebiri, katman katman. $P_1 = k[G]e$ idealinin üst katmanı $P_1/JP_1$, alt katmanı $JP_1 = kN$'dir; ikisi de aşikârdır. $V_0$'ın iki kopyasının her birinin bir katmanı vardır ve $J$ onları sıfırlar.
:::

## Mertebesi asal kuvvet olan gruplar

Bir $p$-grubu için radikal olabildiğince büyüktür. $\varepsilon: k[G] \to k$, $\sum a_gg$'yi $\sum a_g$'ye göndersin. $I$ çekirdeği genişletme idealidir; tabanı, $g \ne 1$ olan $g - 1$'lerdir.

::: proposition prop:modr-p-group (Mertebesi $p$'nin bir kuvveti olan gruplar) {lean="none: the proof needs a fixed vector of a p-group in characteristic p and the Jacobson radical of k[G], which is long and left to a later pass"}
$\operatorname{char} k = p$ olsun.

1. $G$ bir $p$-grubuysa aşikâr modül tek basit $k[G]$-modülüdür.
2. $G$ bir $p$-grubuysa $J(k[G]) = I$'dır ve boyutu $|G| - 1$'dir.
3. Herhangi bir $G$ için, normal bir $P$ $p$-alt grubu her basit $k[G]$-modülü üzerinde birim dönüşüm olarak etki eder.
:::

::: proof
1. $|G|$ üzerinde tümevarım kullanıyoruz. $S$ bir basit modül ve $G \ne 1$ olsun. A3, @prop:act-p-group-center gereğince $Z(G) \ne 1$'dir, dolayısıyla $Z(G)$'nin mertebesi $p$ olan bir $z$ elemanı vardır. $S$ üzerinde $(z - 1)^p = z^p - 1 = 0$'dır, dolayısıyla $z - 1$'in çekirdeği bir $K \ne 0$'dır. $z$ merkezî olduğundan $K$ bir alt modüldür, dolayısıyla $K = S$'dir ve $z$, $1$ olarak etki eder. Demek ki $S$, $G/\langle z \rangle$'nin bir basit modülüdür ve tümevarım gereğince aşikârdır.

2. Madde 1'e ve A6, @thm:jrad-characterizations teoremine göre $J$, aşikâr modül üzerinde $0$ olarak etki eden elemanların kümesidir, yani $J = \ker \varepsilon = I$'dır.

3. $S$ basit olsun. 1. maddeye göre $S$'nin basit bir $k[P]$-alt modülü aşikârdır, dolayısıyla $P$'nin sabit bıraktığı vektörlerin $S^P$ uzayı $0$ değildir. $g \in G$ ve $v \in S^P$ için, $P$ normal olduğundan, $x \in P$ iken $x(gv) = g(g^{-1}xg)v = gv$ olur. Demek ki $S^P$ bir alt modüldür ve $S^P = S$'dir.
:::

$S_4$ ve $p = 2$ için 3. madde, mertebesi $4$ olan $V_4$ normal alt grubuna uygulanır. Demek ki basit $\mathbb{F}_2[S_4]$-modülleri, $S_4/V_4 \cong S_3$'ün basit modülleridir: aşikâr modül ve $V_0$ düzlemi.

Kaç basit modül vardır? $k[G]/J$ yarı basit olduğundan, $k$ cebirsel kapalıyken A6'nın @cor:artw-closed sonucu $k[G]/J \cong M_{n_1}(k) \times \dots \times M_{n_l}(k)$ verir; boyutları $n_1, \dots, n_l$ olan $l$ basit modül vardır. Sıradaki kısım $l$'nin $p$-düzenli sınıfların sayısı olduğunu gösterir, dolayısıyla $l$ en çok sınıfların sayısı kadardır.

::: check chk:modr-indecomposable
1. $J(\mathbb{F}_2[C_2 \times C_2])$'nin boyutunu ve bir tabanını bulun.
2. @fig:modr-loewy içinde $\mathbb{F}_2[S_3]$'ün boyutu neden $6 = 2 + 2 \cdot 2$'dir?
3. $G = \langle g \rangle \cong C_6$ ve $k = \mathbb{F}_3$ olsun. Basit $k[G]$-modülleri bulmak için $P = \langle g^2 \rangle$ ile @prop:modr-p-group önermesinin 3. maddesini kullanın.
:::
