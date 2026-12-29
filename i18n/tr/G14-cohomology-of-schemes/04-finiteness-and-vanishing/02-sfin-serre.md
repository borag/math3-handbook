---
title: "Sonluluk ve sıfırlanma"
source: content/G14-cohomology-of-schemes/04-finiteness-and-vanishing/02-sfin-serre.md
source_hash: "5b632244"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir düzlem kuartiği

$k$ bir cisim ve $X \subset \mathbb{P}^2_k$, derecesi $4$ olan bir $F$ formunun eğrisi olsun. $F$ ile çarpma şu tam diziyi verir:
$$ 0 \to \mathcal{O}(m - 4) \to \mathcal{O}(m) \to \mathcal{O}_X(m) \to 0 . $$
$m \geq 0$ için düzlemin $H^1(\mathcal{O}(m))$ ve $H^2(\mathcal{O}(m))$ grupları $0$'dır, dolayısıyla $H^1(X, \mathcal{O}_X(m)) \cong H^2(\mathcal{O}(m - 4))$'tür. @cor:cpsp-numbers gereğince boyut $m = 0$ için $3$, $m = 1$ için $1$ ve bütün $m \geq 2$ için $0$'dır.

Bölüm demetinin $H^1$'ini çekirdeğin $H^2$'sinden öğrendik. Çekirdekte $i$ derecesi bir fazladır ve $i > 2$ için düzlem üzerinde kohomoloji yoktur. Aşağıdaki ispatın düşüncesi budur: büyük $i$'lerden aşağı inmek.

## Teorem

$A$ bir Noether halkası ve $X$, $\mathbb{P}^n_A$'nın bir kapalı alt şeması olsun. @thm:qcoh-serre içindeki gibi $\mathcal{F} \otimes \mathcal{O}_X(m)$ için $\mathcal{F}(m)$ yazarız. $H^i(X, \mathcal{F})$ grupları @thm:shfc-compare gereğince $A$-modülleridir.

::: theorem thm:sfin-serre (Sonluluk ve sıfırlanma) {lean="none: the statement uses coherent sheaves on projective space, which this library has not stated yet"}
$A$ bir Noether halkası, $X$, $n \geq 0$ ile $\mathbb{P}^n_A$'nın bir kapalı alt şeması ve $\mathcal{F}$, $X$ üzerinde bir koherent demet olsun.

1. $H^i(X, \mathcal{F})$ $A$-modülü her $i \geq 0$ için sonlu üreteçlidir ve $i > n$ için $0$'dır. Bu, **Serre sonluluk teoremi**dir (Serre's finiteness theorem).
2. Bütün $i > 0$ ve bütün $m \geq m_0$ için $H^i(X, \mathcal{F}(m)) = 0$ olan bir $m_0$ tam sayısı vardır. Bu, **Serre sıfırlanma teoremi**dir (Serre's vanishing theorem).
:::

İspatın planının dört adımı vardır:

- $X$'ten $P = \mathbb{P}^n_A$'ya geçmek;
- $\mathcal{O}(m)$ demetleri için teoremi Bölüm 3'ün tablosundan okumak;
- bir koherent demeti, çekirdeği $\mathcal{K}$ olan, $\mathcal{O}(-q)^r$'nin bir bölümü olarak yazmak;
- $i$ ile aşağı inmek: $\mathcal{K}$'nin $H^{i+1}$ grubu, bölümün $H^i$'sini denetler.

İspattan sonra @fig:sfin-induction, $0$'dan $3$'e bütün satırlarda sıfırdan farklı sayıların bulunduğu bir durumu gösterir.

::: proof
*$X$'ten $P$'ye.* $j : X \to P$ kapsama olsun. @thm:qcoh-serre teoreminin 3. maddesi gereğince $j_\ast\mathcal{F}$ koherenttir ve @prop:cech-projection, $j_\ast(\mathcal{F}(m)) \cong (j_\ast\mathcal{F})(m)$ verir. $j$'nin yüksek direkt görüntüleri $0$'dır (@prop:shfc-direct-image). Demek ki @cor:shfc-leray, $A$-modüllerinin $H^i(X, \mathcal{F}(m)) \cong H^i(P, (j_\ast\mathcal{F})(m))$ izomorfizmalarını verir. Bu yüzden $X = P$ olduğunu varsayabiliriz. $n = 0$ ise $P = \operatorname{Spec} A$'dır. Bu durumda $H^0(P, \mathcal{F})$ bir sonlu modüldür ve öteki bütün gruplar $0$'dır (@thm:cech-affine). Demek ki $n \geq 1$ olsun.

*$\mathcal{O}(m)$ demetleri.* @thm:cpsp-cohomology gereğince her $H^i(P, \mathcal{O}(m))$, sonlu ranklı bir serbest $A$-modülüdür. $i > 0$ için, $m \geq -n$ ise $0$'dır.

*Çekirdek.* $\mathcal{G}$, $P$ üzerinde bir koherent demet olsun. @thm:qcoh-serre gereğince $q$ ve $r$ ile şu tam dizi vardır:
$$ 0 \to \mathcal{K} \to \mathcal{O}(-q)^r \to \mathcal{G} \to 0 . $$ {#eq:sfin-kernel}
$P$ bir Noether şeması olduğundan $\mathcal{K}$ demeti koherenttir. $\mathcal{O}(m)$ demeti tersinirdir, dolayısıyla dizi $m$'inci burgudan sonra tam kalır. Her $i \geq 0$ için şu tam diziyi verir:
$$ H^i(P, \mathcal{O}(m - q))^r \to H^i(P, \mathcal{G}(m)) \to H^{i+1}(P, \mathcal{K}(m)) . $$ {#eq:sfin-descend}

*Aşağı inmek.* İki iddiayı bütün $\mathcal{G}$ koherent demetleri için birlikte, $i$ üzerinden azalan tümevarımla gösteririz.

- (a) $i \geq 0$ için $H^i(P, \mathcal{G})$ $A$-modülü sonludur.
- (b) $i \geq 1$ için, bütün $m \geq m_i(\mathcal{G})$'lerde $H^i(P, \mathcal{G}(m)) = 0$ olan bir $m_i(\mathcal{G})$ vardır.

$P$ uzayını, kesişimleri afin olan $n + 1$ afin küme örter. @cor:cech-bound gereğince iki iddia da $i > n$ için, her grubun değeri $0$ olarak, geçerlidir. İddialar $i + 1$ için ve bütün koherent demetler için geçerli olsun. O zaman $\mathcal{K}$ için geçerlidir. $m = 0$ ile @eq:sfin-descend dizisinde dıştaki modüller sonludur. Demek ki $H^i(P, \mathcal{G})$, sonlu bir modülün bir alt modülünün, sonlu bir modülün bir bölümüyle genişlemesidir. $A$ bir Noether halkası olduğundan sonludur. $i \geq 1$ ve $m \geq \max(q - n, m_{i+1}(\mathcal{K}))$ ise dıştaki iki grup da $0$'dır, dolayısıyla $H^i(P, \mathcal{G}(m))$ de $0$'dır. Bu, $i$ için (a) ve (b)'yi ispatlar.

Teoremin 2. maddesi için, sonlu sayıdaki $m_1(\mathcal{F}), \dots, m_n(\mathcal{F})$ sayılarının en büyüğünü alın.
:::

::: figure fig:sfin-induction {fig=g14-sfin-induction width=0.95}
Kısım 4.1'in $C_6$ eğrisinin ideal demeti için $h^i(\mathcal{I}(m))$ sayıları. $i = 4$ satırında bütün gruplar $0$'dır. Daha aşağıdaki her satırda sıfırlar bir $m$'de başlar. İspat, $i$ satırındaki bu yer için $i + 1$ satırından bir sınır bulur, ama başka bir demet için olan satırdan.
:::

Teorem $A = 0$ için de geçerlidir: o zaman $X$ boştur ve bütün gruplar $0$'dır.

$m_0$ sayısı $\mathcal{F}$'ye bağlıdır. $n \geq 1$, $A \neq 0$ ve $\mathbb{P}^n_A$ üzerinde $\mathcal{F} = \mathcal{O}(-e)$ için en küçük $m_0$, @thm:cpsp-cohomology teoreminin 2. ve 3. maddeleri gereğince $e - n$'dir. Demek ki tek bir $m_0$ bütün koherent demetlere yetmez. Koherentlik de gereklidir: $\bigoplus_{e \geq 0}\mathcal{O}(-e)$ için hiçbir $m_0$ yoktur.

Bir sonuç sık sık kullanılır. $\mathcal{F} \to \mathcal{G} \to \mathcal{H}$, $X$ üzerindeki koherent demetlerin bir tam dizisi olsun. O zaman aşağıdaki dizinin tam olduğu bir $m_1$ vardır:
$$ H^0(X, \mathcal{F}(m)) \to H^0(X, \mathcal{G}(m)) \to H^0(X, \mathcal{H}(m)) \quad \text{dizisi şu değerler için tamdır: } m \geq m_1 . $$ {#eq:sfin-exact-sections}
$\mathcal{N}$, $\mathcal{G} \to \mathcal{H}$'nin çekirdeği, $\mathcal{M}$ de $\mathcal{F} \to \mathcal{N}$'nin çekirdeği olsun. $H^0$ funktörü soldan tamdır, dolayısıyla $H^0(\mathcal{N}(m))$ ikinci dönüşümün çekirdeğidir. $H^0(\mathcal{F}(m)) \to H^0(\mathcal{N}(m))$'nin koçekirdeği, büyük $m$ için $0$ olan $H^1(\mathcal{M}(m))$'nin içindedir.

## Projektif morfizmalar

::: corollary cor:sfin-direct-image (Projektif morfizmalar altında direkt görüntüler) {lean="none: the statement uses higher direct images of coherent sheaves, which this library has not stated yet"}
$Y$ bir yerel Noether şeması, $f : X \to Y$, bir $X \to \mathbb{P}^n_Y$ kapalı daldırması ile izdüşümün bileşkesi ve $\mathcal{O}_X(1)$, $\mathcal{O}(1)$'in kısıtlaması olsun. $\mathcal{F}$, $X$ üzerinde bir koherent demet olsun.

1. $R^if_\ast\mathcal{F}$ demeti her $i \geq 0$ için koherenttir ve $i > n$ için $0$'dır.
2. $Y$ bir Noether şeması ise, bütün $i > 0$ ve $m \geq m_0$ için $R^if_\ast(\mathcal{F}(m)) = 0$ olan bir $m_0$ vardır.
:::

::: proof
$V = \operatorname{Spec} A$, $Y$'nin bir afin açık kümesi olsun. O zaman $A$ bir Noether halkasıdır ve $f^{-1}(V)$, $\mathbb{P}^n_A$'nın bir kapalı alt şemasıdır. @thm:cech-direct-image gereğince $R^if_\ast\mathcal{F}$ kuazi koherenttir ve $\Gamma(V, R^if_\ast\mathcal{F}) \cong H^i(f^{-1}(V), \mathcal{F})$'dir. Bu, @thm:sfin-serre gereğince sonlu bir $A$-modülüdür ve $i > n$ için $0$'dır. Demek ki 1. madde geçerlidir. $Y$ bir Noether şeması ise onu böyle sonlu sayıda $V$ örter. Bunların her birinin, $\mathcal{F}$'nin $f^{-1}(V)$ üzerindeki kısıtlaması için bir $m_0$ sayısı vardır ve en büyüğü $Y$ için yeter.
:::

2\. madde sonlu örtüyü gerektirir. $Y$, $e = 0, 1, 2, \dots$ için $Y_e = \operatorname{Spec} k$ noktalarının ayrık birleşimi, $X = \mathbb{P}^1_Y$ ve $\mathcal{F}$, $Y_e$ üzerinde $\mathcal{O}(-e)$ olsun. O zaman $e \geq m + 2$ için $R^1f_\ast(\mathcal{F}(m))$, $Y_e$ üzerinde $0$ değildir.

## Haslık olmadan ne bozulur

$\mathbb{P}^n_k$'nin bir kapalı alt şeması $k$ üzerinde hastır (@thm:prj-projective-proper). Bir açık alt şeması has olmak zorunda değildir ve o zaman teoremin iki maddesi de geçersiz olabilir.

- Afin doğru üzerinde $H^0(\mathbb{A}^1_k, \mathcal{O}) = k[t]$ sonsuz boyutludur.
- $U = \mathbb{A}^2_k \setminus \{0\}$, $\mathbb{P}^2_k$'nin $U_0$ parçasının bir açık alt kümesi olsun. @ex:cech-direct-image gereğince $H^1(U, \mathcal{O}_U)$'nun, $a, b \geq 1$ olan $x^{-a}y^{-b}$'lerden oluşan sonsuz bir tabanı vardır. $\mathcal{O}(1)$ demeti $U_0$ üzerinde serbesttir, dolayısıyla bütün $m$'ler için $\mathcal{O}_U(m) \cong \mathcal{O}_U$'dur. Hiçbir burgu $H^1$'i yok etmez.

Kısım 4.5'te haslığın 1. madde için doğru koşul olduğunu gösteririz.

::: check chk:sfin-serre

1. @thm:sfin-serre teoreminin 2. maddesindeki en küçük $m_0$'ı, $\mathbb{P}^2_k$ üzerindeki $\mathcal{O}(3) \oplus \mathcal{O}(-5)$ için ve $\mathbb{P}^2_k$'nin bir $x$ kapalı noktasındaki bir $\kappa(x)$ gökdelen demeti için bulun.
2. İspat, $A$'nın bir Noether halkası olduğunu hangi iki yerde kullanır?
3. $\mathcal{F}$, $X \subseteq \mathbb{P}^n_k$ üzerinde koherent ve $i > 0$ olsun. $\bigoplus_{m \geq 0} H^i(X, \mathcal{F}(m))$'nin sonlu boyutlu olduğunu gösterin. Bu, bütün $m \in \mathbb{Z}$ üzerinden toplam için doğru mudur?
:::
