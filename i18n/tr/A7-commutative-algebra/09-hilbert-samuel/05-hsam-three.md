---
title: "Üç sayı"
source: content/A7-commutative-algebra/09-hilbert-samuel/05-hsam-three.md
source_hash: "1add63f8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$(A, \mathfrak{m}, k)$ bir yerel Noether halkası olsun. Şimdi onun büyüklüğünü üç sayı ölçer.

1. $\dim A$, $A$'daki asal zincirlerinin uzunluklarının supremumu (@def:prsp-krull-dimension).
2. $d(A)$, herhangi bir tanım idealiyle hesaplanan Hilbert-Samuel polinomunun derecesi (@prop:hsam-independent).
3. $\delta(A)$, $A$'nın bir tanım idealini üreten elemanların en az sayısı.

Birincisi zincirler, ikincisi bir sayım, üçüncüsü ise denklemler ister. Son sayı sonludur, çünkü $\mathfrak{m}$ sonlu üreteçlidir. Bu sayı ancak ve ancak sıfır ideali bir tanım ideali ise, yani $A$ Artin halkası ise $0$'dır. Düğüm için @eq:hsam-curve-length gereğince $d(A) = 1$'dir ve boyut teoremi $\dim A = 1$ verecektir. $\delta(A) = 1$'dir, çünkü $x$ bir tanım ideali üretir: $x$ modülünde denklem $y^2 = 0$ olur.

@fig:hsam-three içindeki $\delta \ge d \ge \dim \ge \delta$ üçgenini dolaşacağız. Bu kısım ilk iki eşitsizliği ispatlar.

::: figure fig:hsam-three {fig=a7-hsam-three width=0.6}
Bir yerel Noether halkasının üç sayısı. Her ok büyük sayıdan küçük sayıya gider ve bunun ispatlandığı yeri gösterir.
:::

::: proposition prop:hsam-d-le-delta (Büyüme en çok denklemlerin sayısı kadardır)
Bir $A$ yerel Noether halkası için $d(A) \le \delta(A)$ olur.
:::

::: proof
$\mathfrak{q}$, $r = \delta(A)$ üreteci olan bir tanım ideali olsun. @thm:hsam-samuel gereğince $\chi_{\mathfrak{q}, A}$'nın derecesi en çok $r$'dir ve bu derece $d(A)$'dır.
:::

::: lean prop:hsam-d-le-delta
:::

## Tam dizilerde büyüme

İkinci eşitsizlik için her seferinde bir elemana böleriz ve büyümenin düştüğünü görmemiz gerekir. $N \subseteq M$ sonlu üreteçli modüller ve $\mathfrak{q}$ bir tanım ideali olsun. $M/\mathfrak{q}^nM \to (M/N)/\mathfrak{q}^n(M/N)$ dönüşümünün çekirdeği $N/\mathfrak{q}^nN$ değil, $N/(N \cap \mathfrak{q}^nM)$'dir. Artin-Rees lemması (@thm:acmp-artin-rees), $N$'nin bu iki filtrasyonunun yakın olduğunu söyler. Şu koşulu sağlayan bir $c \ge 0$ tam sayısı vardır:
$$ N \cap \mathfrak{q}^nM = \mathfrak{q}^{n - c}(N \cap \mathfrak{q}^cM) \qquad \text{şu değerlerin her biri için: } n \ge c . $$ {#eq:hsam-artin-rees}

::: lemma lem:hsam-additive (Baş terimler toplanır)
$0 \to N \to M \to L \to 0$, $N \ne 0$ olmak üzere sonlu üreteçli $A$-modüllerinin bir tam dizisi ve $\mathfrak{q}$, $A$'nın bir tanım ideali olsun. O zaman
$$ \chi_{\mathfrak{q}, M} = \chi_{\mathfrak{q}, L} + \chi_{\mathfrak{q}, N} - \rho , $$
olur; burada $\rho$, $\deg \rho < d(N)$ olan bir polinomdur. Özel olarak $d(M) = \max(d(N), d(L))$ olur.
:::

::: proof
$N \subseteq M$ ve $L = M/N$ alabiliriz. $\lambda(n) = \ell(N/(N \cap \mathfrak{q}^nM))$ koyun. Toplamsallık gereğince $\lambda(n) = \ell(M/\mathfrak{q}^nM) - \ell(L/\mathfrak{q}^nL)$ olur, dolayısıyla $\lambda$ büyük $n$ için bir polinomdur. @eq:hsam-artin-rees gereğince $n \ge c$ için
$$ \mathfrak{q}^nN \subseteq N \cap \mathfrak{q}^nM \subseteq \mathfrak{q}^{n - c}N , \qquad \text{dolayısıyla} \qquad \chi_{\mathfrak{q}, N}(n - c) \le \lambda(n) \le \chi_{\mathfrak{q}, N}(n) $$
olur; sonuncusu büyük $n$ için geçerlidir. Dıştaki polinomların dereceleri ve baş katsayıları aynıdır. Demek ki $\lambda$'nınkiler de bunlardır ve $\rho = \chi_{\mathfrak{q}, N} - \lambda$'nın derecesi $d(N)$'den küçüktür. Son iddia da çıkar, çünkü bütün baş katsayılar pozitiftir ve birbirini götüremez.
:::

::: lean lem:hsam-additive
:::

::: corollary cor:hsam-drop (Sıfır bölen olmayan bir elemana bölmek)
$M \ne 0$ sonlu üreteçli bir $A$-modülü olsun ve $x \in \mathfrak{m}$, $u \in M$ ile $xu = 0$ eşitliği $u = 0$ gerektirecek biçimde bir eleman olsun. O zaman $d(M/xM) \le d(M) - 1$ olur.
:::

::: proof
$x$ ile çarpma, $M$'den $N = xM$'ye bir izomorfizmadır, dolayısıyla $\chi_{\mathfrak{q}, N} = \chi_{\mathfrak{q}, M}$ olur. $L = M/xM$ ile @lem:hsam-additive içinde bu iki terim birbirini götürür ve $\chi_{\mathfrak{q}, L} = \rho$'nun derecesi $d(M)$'den küçüktür.
:::

::: lean cor:hsam-drop
:::

## Zincirleri büyüme sınırlar

$C \ne 0$, $A$'nın bir bölüm halkası olsun. $d(C)$ sayısı $C$ üzerinde de $A$ üzerinde de hesaplanabilir, çünkü iki maksimal idealin kuvvetleri $C$ üzerinde aynı biçimde etki eder.

::: proposition prop:hsam-dim-le-d (Boyut en çok büyüme kadardır)
Bir $A$ yerel Noether halkası için $\dim A \le d(A)$ olur. Özel olarak $\dim A$ sonludur.
:::

::: proof
$d(A) \ge 0$ üzerinde tümevarım yapıyoruz. $d(A) = 0$ ise $\ell(A/\mathfrak{m}^n)$ büyük $n$ için sabittir, dolayısıyla bir $n$ için $\mathfrak{m}^n = \mathfrak{m}^{n + 1}$ olur. Nakayama lemması gereğince $\mathfrak{m}^n = 0$ olur. O zaman $\mathfrak{m}$, $A$'nın biricik asalıdır ve $\dim A = 0$'dır.

$d(A) \ge 1$ ve $\mathfrak{p}_0 \subsetneq \mathfrak{p}_1 \subsetneq \dots \subsetneq \mathfrak{p}_l$ bir asal zinciri olsun. $l \le d(A)$ olduğunu göstermeliyiz ve $l \ge 1$ olduğunu varsayabiliriz. $B = A/\mathfrak{p}_0$ tamlık bölgesi bir yerel Noether halkasıdır. $B$'nin maksimal ideali $\mathfrak{m}$'nin görüntüsüdür, dolayısıyla $B/\mathfrak{m}^nB$, $A/\mathfrak{m}^n$'nin bir bölüm halkasıdır. O hâlde $d(B) \le d(A)$ olur.

$\mathfrak{p}_1$ içinde, $\mathfrak{p}_0$'ın dışında bir $x$ seçin. $B$ tamlık bölgesindeki görüntüsü sıfır değildir, dolayısıyla sıfır bölen olmayan bir elemandır ve tersinir değildir. $C = B/xB$ koyun; bu, sıfırdan farklı bir yerel Noether halkasıdır. @cor:hsam-drop gereğince $d(C) \le d(B) - 1 \le d(A) - 1$ olur. Tümevarım gereğince $\dim C \le d(C)$'dir. $\mathfrak{p}_1, \dots, \mathfrak{p}_l$ asallarının hepsi $\mathfrak{p}_0$'ı ve $x$'i içerir, dolayısıyla $C$'de uzunluğu $l - 1$ olan bir zincir verirler. Bu yüzden $l - 1 \le \dim C \le d(A) - 1$ olur.
:::

::: lean prop:hsam-dim-le-d
:::

::: check chk:hsam-three
1. $A = k[x, y]_{(x, y)}$ için ve $A = k[x]/(x^3)$ için $\dim A$, $d(A)$ ve $\delta(A)$'yı bulun.
2. $A = \mathbb{Z}_{(p)}$ ve $M = \mathbb{Z}_{(p)} \oplus \mathbb{Z}/p$ olsun. $\ell(M/p^nM)$'yi bulun ve $d(M)$'yi okuyun.
3. @lem:hsam-additive içinde $A = M = k[x]_{(x)}$, $N = xM$ ve $\mathfrak{q} = (x)$ alın. $\rho$'yu ve @eq:hsam-artin-rees içindeki en küçük $c$'yi hesaplayın.
:::
