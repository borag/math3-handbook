---
title: "Artin-Rees lemması"
source: content/A7-commutative-algebra/08-completion-artin-rees/04-acmp-artin-rees.md
source_hash: "e172cc1e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$N \subseteq M$ olsun. $N$'nin $M$'den aldığı topoloji $N \cap I^nM$ alt modülleriyle verilir. Bu, $N$'nin $I$-adik topolojisi midir? Her zaman $I^nN \subseteq N \cap I^nM$ olur, dolayısıyla indisin bir kaymasıyla öteki yönde bir kapsama ararız. İspat, $I$'nın bütün kuvvetlerini tek bir halkaya koyar.

## Rees cebiri

::: definition def:acmp-rees-algebra (Rees cebiri)
$I$ idealinin **Rees cebiri** (Rees algebra), $A[t]$ polinom halkasının şu alt halkasıdır:
$$ A[It] = \Big\{ \sum_{n} a_n t^n : a_n \in I^n \Big\} = A \oplus It \oplus I^2t^2 \oplus \cdots $$
:::

::: lean def:acmp-rees-algebra
:::

$I^m I^n \subseteq I^{m+n}$ olduğundan çarpma altında kapalıdır. $t$ değişkeni $I$'nın kuvvetini kaydeder (@fig:acmp-rees). $\mathbb{Z}[(2)t]$'nin $6t$ elemanı $1$. derecededir, $6 = 6t^0$ ise $0$. derecede başka bir elemandır. $1 \notin (2)$ olduğundan $t$ elemanı $\mathbb{Z}[(2)t]$ içinde değildir.

::: figure fig:acmp-rees {fig=a7-acmp-rees width=0.7}
$\mathbb{Z}$ içindeki $I = (2)$'nin Rees cebiri, $I^nt^n$ dereceli parçalarının bir sütunu olarak. $n$. satır, $-8$'den $8$'e kadar olan tam sayılar arasında $I^n$ içindeki katsayıları işaretler. $2t$ ile çarpma her satırdan bir sonrakine gider.
:::

::: proposition prop:acmp-rees-noetherian (Rees cebirleri Noether halkasıdır)
$A$ bir Noether halkası ve $I$, $A$'nın bir ideali ise $A[It]$ bir Noether halkasıdır.
:::

::: proof
$I = (a_1, \dots, a_s)$ olsun. $I^n$'nin her elemanı, $a \in A$ olmak üzere $a\, a_{i_1} \cdots a_{i_n}$ terimlerinin bir toplamıdır. Demek ki $A[It]$ bir $A$-cebiri olarak $a_1t, \dots, a_st$ ile üretilir ve $x_i \mapsto a_it$ olan $A[x_1, \dots, x_s] \to A[It]$ dönüşümü örtendir. A4, @cor:noeth-polynomials gereğince $A[x_1, \dots, x_s]$ halkası ve bölüm halkaları Noether halkasıdır.
:::

::: lean prop:acmp-rees-noetherian
:::

$(M_n)$, $M$'nin bir $I$-filtrasyonu olsun. $M^* = \bigoplus_{n \ge 0} M_nt^n$ ise $m_n \in M_n$ olan $\sum m_nt^n$ sonlu toplamlarının grubu olsun. $I^iM_n \subseteq M_{i+n}$ olduğundan bu, $(at^i)(mt^n) = (am)\,t^{i+n}$ ile $A[It]$ üzerinde bir modüldür.

::: lemma lem:acmp-stable-finite (Kararlı, sonlu üreteçli demektir)
$A$ bir Noether halkası, $M$ sonlu üreteçli bir $A$-modülü ve $(M_n)$, $M$'nin bir $I$-filtrasyonu olsun. O zaman $(M_n)$, ancak ve ancak $M^*$ sonlu üreteçli bir $A[It]$-modülü ise kararlıdır.
:::

::: proof
A4, @prop:noeth-fg-module gereğince her $M_n$ sonlu üreteçli bir $A$-modülüdür. Her $n \ge c$ için $IM_n = M_{n+1}$ ise $M_{n+c}t^{n+c} = (I^nt^n)(M_ct^c)$ olur. Demek ki $M_0, M_1t, \dots, M_ct^c$'nin sonlu üreteç kümeleri birlikte $M^*$'ı üretir.

Tersine, $M^*$ sonlu üreteçli olsun. Üreteçlerin homojen parçaları da sonlu bir üreteç kümesi oluşturur, dolayısıyla $M_0, \dots, M_ct^c$'nin $M^*$'ı ürettiği bir $c$ vardır. $n \ge c$ için derecesi $n + 1$ olan terimleri karşılaştırın:
$$ M_{n+1} = \sum_{j=0}^{c} I^{n+1-j}M_j = I \sum_{j=0}^{c} I^{n-j}M_j \subseteq IM_n . $$
Demek ki $M_{n+1} = IM_n$ olur.
:::

::: lean lem:acmp-stable-finite
:::

## Lemma

::: theorem thm:acmp-artin-rees (Artin-Rees lemması)
$A$ bir Noether halkası, $I$ bir ideal, $M$ sonlu üreteçli bir $A$-modülü ve $N \subseteq M$ bir alt modül olsun. O zaman $N$'nin $(N \cap I^nM)$ filtrasyonu bir kararlı $I$-filtrasyonudur. Demek ki şu koşulu sağlayan bir $c \ge 0$ vardır:
$$ N \cap I^nM = I^{n-c}(N \cap I^cM) \qquad \text{şu değerlerin her biri için: } n \ge c , $$ {#eq:acmp-artin-rees}
ve özel olarak
$$ I^nN \subseteq N \cap I^nM \subseteq I^{n-c}N \qquad \text{şu değerlerin her biri için: } n \ge c . $$ {#eq:acmp-sandwich}
:::

::: proof
$(I^nM)$ filtrasyonu kararlıdır, dolayısıyla @lem:acmp-stable-finite gereğince $M^* = \bigoplus I^nM\,t^n$ sonlu üreteçli bir $A[It]$-modülüdür. $N^* = \bigoplus (N \cap I^nM)\,t^n$ koyun. $I^i(N \cap I^nM) \subseteq N \cap I^{i+n}M$ olduğundan $A[It]$ altında kapalıdır. Demek ki $M^*$'ın bir alt modülüdür. @prop:acmp-rees-noetherian gereğince $A[It]$ halkası Noether halkasıdır, dolayısıyla $N^*$ sonlu üreteçlidir (A4, @prop:noeth-fg-module). Bu kez sonlu üreteçli $N$ modülü için @lem:acmp-stable-finite gereğince $(N \cap I^nM)$ filtrasyonu kararlıdır. Bu @eq:acmp-artin-rees eşitliğidir, @eq:acmp-sandwich ise $N \cap I^cM \subseteq N$ olmasından çıkar.
:::

::: lean thm:acmp-artin-rees
:::

Bu ifadeye **Artin-Rees lemması** (Artin-Rees lemma) denir. @eq:acmp-sandwich gereğince $N$'nin $M$'den aldığı topoloji, $N$'nin $I$-adik topolojisidir. @eq:acmp-artin-rees içindeki en küçük $c$'ye kayma deriz.

::: example ex:acmp-artin-rees (Bir esas ideal için kayma)
$M = A = \mathbb{Z}$, $I = (2)$ ve $N = (12)$ olsun. O zaman $n \le 2$ için $N \cap I^n = (12)$, $n \ge 2$ için $N \cap I^n = (3 \cdot 2^n) = I^{n-2}N$ olur. Kayma, $12$ içinde $2$'nin üssü olan $c = 2$'dir (@fig:acmp-artin-rees). Şimdi $A = k[x_1, \dots, x_m]$, $I = (x_1, \dots, x_m)$ ve $N = (f)$ olsun; burada $f \neq 0$'ın en düşük terimlerinin derecesi $d$'dir. $A$ bir tamlık bölgesi olduğundan bir $gf$ çarpımının en düşük terimleri, en düşük terimlerin çarpımıdır. Demek ki $n \ge d$ için ancak ve ancak $g \in I^{n-d}$ ise $gf \in I^n$ olur ve $N \cap I^n = I^{n-d}N$ olur. Kayma, $f$'nin orijindeki mertebesidir.
:::

::: figure fig:acmp-artin-rees {fig=a7-acmp-artin-rees width=0.8}
$\mathbb{Z}$ içinde $I = (2)$ için $N = (12)$'nin iki filtrasyonu. Sol sütun indüklenen $N \cap I^n$ filtrasyonunu, sağ sütun $I^nN$ filtrasyonunu gösterir. $n = 2$'den itibaren soldaki her öğe, sağda iki basamak yukarıdaki öğeye eşittir.
:::

İki varsayım da gereklidir. $\mathbb{Z}$ üzerinde $M = \mathbb{Q}$, $I = (2)$ ve $N = \mathbb{Z}$ alın. O zaman $I^nM = \mathbb{Q}$, dolayısıyla her $n$ için $N \cap I^nM = \mathbb{Z}$ olur ve bu filtrasyon kararlı değildir. Burada $M$ sonlu üreteçli değildir. Noether halkası olmayan bir halka @ex:acmp-roots-of-x içinde karşımıza çıkar.

::: check chk:acmp-artin-rees
1. $\mathbb{Z}$ içinde $N = (40)$ için, $I = (2)$ ile ve $I = (5)$ ile, $c$ kaymasını bulun.
2. $A = k[x, y]$ içinde $N = (y^2 - x^3)$ ve $I = (x, y)$ olsun. $N \cap I^5$'i, $I$'nın bir kuvveti çarpı $N$ olarak yazın.
3. $k[x][t]$'nin hangi elemanları $I = (x)$'in Rees cebirinin içindedir? Bu cebiri bir polinom halkası olarak yazın.
:::
