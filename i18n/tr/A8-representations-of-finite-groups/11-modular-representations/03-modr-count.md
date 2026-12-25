---
title: "Brauer'in sayımı"
source: content/A8-representations-of-finite-groups/11-modular-representations/03-modr-count.md
source_hash: "dc14b30e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{C}$ üzerinde indirgenemez temsillerin sayısı sınıfların sayısıdır (@thm:chor-basis). Karakteristik $p$'de bazı sınıflar sayımın dışında kalır.

## p-düzenli sınıflar

::: definition def:modr-p-regular (p-düzenli elemanlar)
$p$ bir asal olsun. $p$, bir $g \in G$ elemanının mertebesini bölmüyorsa $g$'ye **p-düzenli eleman** (p-regular element) denir. Elemanları $p$-düzenli olan bir sınıf da $p$-düzenlidir.
:::

::: lean def:modr-p-regular
:::

Her $g$, $g$'nin birbiriyle değişmeli kuvvetlerinin bir $g = g_pg_{p'}$ çarpımıdır; burada $g_p$'nin mertebesi $p$'nin bir kuvvetidir ve $g_{p'}$ $p$-düzenlidir. Gerçekten, $g$'nin mertebesi $p \nmid c$ olmak üzere $p^bc$ olsun ve $up^b + vc = 1$ olan $u, v$ tam sayılarını alın. $g_{p'} = g^{up^b}$ ve $g_p = g^{vc}$ koyun.

$S_4$'ün sınıfları $1$, $(1\,2)$, $(1\,2)(3\,4)$, $(1\,2\,3)$ ve $(1\,2\,3\,4)$'ün sınıflarıdır. $p = 2$ için $p$-düzenli sınıflar $1$ ve $(1\,2\,3)$'ün sınıflarıdır. $p = 3$ için $(1\,2\,3)$'ünki dışındaki bütün sınıflar $p$-düzenlidir (@fig:modr-regular-classes).

::: figure fig:modr-regular-classes {fig=a8-modr-regular-classes width=0.9}
$S_4$'ün beş sınıfı, büyüklükleriyle; $p$-düzenli olanlar boyalıdır. $p = 2$ için iki sınıf, $p = 3$ için dört sınıf boyalıdır.
:::

## Sayım

::: theorem thm:modr-number-simples (Brauer'in basit modülleri sayması) {lean="none: Mathlib has no theory of Brauer characters and modular representations of finite groups, and the proof is left to a later pass"}
$k$, karakteristiği $p$ olan cebirsel kapalı bir cisim olsun. O zaman basit $k[G]$-modüllerinin izomorfizma farkıyla sayısı, $G$'nin $p$-düzenli sınıflarının sayısıdır.
:::

İspat iki uzayı karşılaştırır. Bir $A$ cebiri için $[A, A]$, $ab - ba$ elemanlarının gerdiği uzay ve $T(A)$, bir $n \ge 0$ için $a^{p^n} \in [A, A]$ olan $a \in A$'ların kümesi olsun.

::: proof
Adım 1. $a, b \in A$ olsun. $(a + b)^p$'yi, $a$ ve $b$'den oluşan $p$ uzunluğundaki $2^p$ kelimeye açın. $xy \equiv yx$ olduğundan, bir kelimeyi devirli kaydırmak, $[A, A]$ modülünde görüntüsü aynı olan bir kelime verir. $p$ asal olduğundan, $a^p$ ya da $b^p$ olmayan bir kelimenin birbirinden farklı $p$ devirli kaydırması vardır. Demek ki bu kelimeler, denk $p$ terimden oluşan kümelere ayrılır ve $k$'de $p = 0$ olduğundan her kümenin toplamı $0$'dır. Demek ki
$$ (a + b)^p \equiv a^p + b^p \pmod{[A, A]} . $$
Ayrıca $(ab)^p = a\bigl(b(ab)^{p-1}\bigr) \equiv \bigl(b(ab)^{p-1}\bigr)a = (ba)^p$'dir, dolayısıyla $(-1)^p \equiv -1$ kullanılarak $(ab - ba)^p \equiv (ab)^p - (ba)^p \equiv 0$ olur. Demek ki $c \in [A, A]$ için $c^p \in [A, A]$'dır ve $x \equiv y$, $x^p \equiv y^p$ verir. $a^{p^n}$, $[A, A]$'daysa her $N \ge n$ için $a^{p^N}$ de oradadır. Demek ki $T(A)$, $[A, A]$'yı içeren bir alt uzaydır. Her nilpotent elemanı içerir, dolayısıyla $J(A)$'yı içerir.

Adım 2. $A = k[G]$ ve @sec:modr-indecomposable kısmındaki gibi $B = A/J \cong M_{n_1}(k) \times \dots \times M_{n_l}(k)$ olsun. $\pi: A \to B$ bölüm dönüşümü olsun. O zaman $\pi(T(A)) \subseteq T(B)$ olur. Tersine, $\pi(a)^{p^n} \in [B, B] = \pi([A, A])$ ise $c \in [A, A]$ ve $j \in J$ olmak üzere $a^{p^n} = c + j$'dir. Büyük $N$ için $j^{p^N} = 0$'dır, dolayısıyla 1. adım gereğince $a^{p^{n+N}} \equiv c^{p^N} \equiv 0$ olur. Demek ki $T(A) = \pi^{-1}(T(B))$ ve $A/T(A) \cong B/T(B)$'dir.

Adım 3. $M = M_n(k)$ için, $i \ne j$ olan $E_{ij} = E_{ij}E_{jj} - E_{jj}E_{ij}$ ve $E_{ii} - E_{jj} = E_{ij}E_{ji} - E_{ji}E_{ij}$ komütatörleri, izi $0$ olan matrisleri gerer. İz $[M, M]$'yi sıfırlar, dolayısıyla $[M, M]$, izi $0$ olan matrislerin uzayıdır. $a$'nın özdeğerleri $\lambda_i$ ise $\operatorname{tr}(a^p) = \sum \lambda_i^p = (\operatorname{tr} a)^p$ olur. Demek ki $a \in T(M)$ ancak ve ancak $\operatorname{tr} a = 0$ ise geçerlidir ve $T(M)$'nin koboyutu $1$'dir. $T(B)$, $T(M_{n_i}(k))$ uzaylarının çarpımı olduğundan $\dim B/T(B) = l$, yani basit modüllerin sayısıdır.

Adım 4. $A = k[G]$'de $x = gh$ ile $gh - hg = x - hxh^{-1}$ olur. Demek ki $[A, A]$, eşlenik elemanların farklarının gerdiği uzaydır ve sınıflar $A/[A, A]$'nın bir tabanını verir. $g = g_pg_{p'}$ ve $g_p$'nin mertebesi $p^b$ olsun. O zaman $(g - g_{p'})^{p^b} \equiv g^{p^b} - g_{p'}^{p^b} = 0$, dolayısıyla $g \equiv g_{p'} \pmod{T(A)}$ olur. Demek ki $p$-düzenli sınıflar $A/T(A)$'yı gerer. $x_1, \dots, x_l$ bunların temsilcileri ve $a = \sum \lambda_ix_i \in T(A)$ olsun. O zaman yeterince büyük her $n$ için $a^{p^n} \in [A, A]$ olur. Her $p$-düzenli $x$ için $x^{p^n} = x$ olan böyle bir $n$ alın. 1. adım gereğince $a^{p^n} \equiv \sum \lambda_i^{p^n}x_i$'dir, dolayısıyla her $\lambda_i^{p^n} = 0$'dır. Demek ki $p$-düzenli sınıflar $A/T(A)$'nın bir tabanını verir; 2. ve 3. adımlar ispatı bitirir.
:::

Teorem, $m$, $|G|$'nin $p$ ile aralarında asal olan en büyük böleni olmak üzere, $k$ ilkel bir $m$. birim kökü içerdiğinde de geçerlidir [@serre1977, Kesim III]. Bu biçimi ispatlamıyoruz.

## Örnekler

$S_3$ ve $p = 2$ için $p$-düzenli sınıflar $1$ ve $(1\,2\,3)$'ün sınıflarıdır: basit modüller aşikâr modül ve $V_0$'dır. $p = 3$ için bunlar $1$ ve $(1\,2)$'nin sınıflarıdır: basit modüller aşikâr modül ve işaret modülüdür. $S_4$ ve $p = 2$ için, @sec:modr-indecomposable kısmındaki gibi, iki tane vardır: aşikâr modül ve $S_4 \to S_3$ yoluyla $V_0$.

$S_4$ ve $p = 3$ için dört tane vardır. İkisi aşikâr modül ve işaret modülüdür. $W \subset k^4$, koordinatlarının toplamı $0$ olan vektörlerin uzayı olsun. $k$'de $4 \ne 0$ olduğundan $(1, 1, 1, 1)$ vektörü $W$'de değildir. $V_4$ grubu $k^4$ üzerinde, kendi üzerinde olduğu gibi etki eder. Demek ki $k^4$, üzerlerinde $V_4$'ün, değerleri $\pm 1$ olan dört karakteriyle etki ettiği dört doğrunun toplamıdır ve $W$, aşikâr olmayan üçünün toplamıdır. $W$'nin bir alt modülü bu doğrulardan bazılarının toplamıdır ve $3$-devirler bunları tek bir yörüngede permüte eder. Demek ki $W$, boyutu $3$ olan bir basit modüldür; $W \otimes \operatorname{sgn}$ de öyledir. $(1\,2)$'nin izi $W$ üzerinde $1$, $W \otimes \operatorname{sgn}$ üzerinde $-1$ olduğundan bunlar farklıdır. $1, 1, 3, 3$ boyutları, @sec:modr-decomposition kısmındaki @alg:modr-brauer algoritmasının verdiği boyutlardır.

$A_4$ ve $p = 2$ için $2$-düzenli sınıflar $1$, $(1\,2\,3)$ ve $(1\,3\,2)$'nin sınıflarıdır. @prop:modr-p-group gereğince $V_4$ birim dönüşüm olarak etki eder, dolayısıyla basit modüller $C_3$'ünkilerdir. $\mathbb{F}_4$ üzerinde, hepsinin boyutu $1$ olan üç tane vardır; $(1\,2\,3)$ bunların üzerinde $1$, $\omega$ ve $\omega^2$ olarak etki eder; burada $\omega^2 + \omega + 1 = 0$'dır. $\mathbb{F}_2$ üzerinde ise $\omega \notin \mathbb{F}_2$ olduğundan yalnızca iki tane vardır.

::: check chk:modr-count
1. $A_4$'ün $3$-düzenli sınıflarını listeleyin.
2. $S_5$'te $g = (1\,2\,3)(4\,5)$'i $p = 2$ ve $p = 3$ için $g_pg_{p'}$ olarak yazın.
3. Kaç basit $\overline{\mathbb{F}}_5[S_5]$-modülü vardır?
:::
