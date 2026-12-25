---
title: "Polinomlar için karşılıklılık"
source: content/T5-local-fields/10-positive-characteristic/04-lpos-reciprocity.md
source_hash: "842fb625"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@prop:lpos-quadratic gereğince $P$'nin $F(\sqrt g)$'deki davranışı tek bir soruya bağlıdır: $g$, $P$ modülünde bir kare midir? Sabit tutulan bir $g$ ve birçok $P$ için bu, birçok ayrı hesap gibi görünür. Bir karşılıklılık yasası onu $g$ modülünde tek bir hesaba dönüştürür. Bu kısımda $q$ tek sayıdır.

## Sembol

::: definition def:lpos-symbol (Polinomlar için kuadratik sembol)
$a \in A$ olsun ve $P$ monik ve indirgenemez olsun. $P \mid a$ ise $\left(\frac aP\right) = 0$ koyuyoruz. Aksi hâlde sembol, $a$, $P$ modülünde bir kareyse $1$, değilse $-1$'dir. Birbirine eşit olabilen monik indirgenemez çarpanlarla monik bir $b = P_1 \cdots P_r$ polinomu için şunu koyuyoruz:
$$ \left(\frac ab\right) = \prod_{i = 1}^r \left(\frac a{P_i}\right) , \qquad \left(\frac a1\right) = 1 . $$ {#eq:lpos-jacobi}
:::

::: lean def:lpos-symbol
:::

$(A/P)^\times$ grubu devirlidir ve mertebesi $\lvert P \rvert - 1$'dir. Demek ki Euler ölçütü geçerlidir:
$$ \left(\frac aP\right) \equiv a^{(\lvert P \rvert - 1)/2} \pmod P , $$ {#eq:lpos-euler}
ve sembol $a$'ya göre çarpımsaldır. Tanım gereğince $b$'ye göre de çarpımsaldır ve yalnızca $a$'nın $b$ modülündeki sınıfına bağlıdır. $c \in \mathbb{F}_q^\times$ için $c$, $\mathbb{F}_q$'da bir kareyse $\chi(c) = 1$, değilse $\chi(c) = -1$ olsun.

$-1$ için tamamlayıcı yasanın benzeri, sabitlerle ilgilidir. $d = \deg P$ ile $\frac{q^d - 1}2 = \frac{q - 1}2(1 + q + \dots + q^{d - 1})$ ve $c^q = c$'dir. Demek ki şu geçerlidir:
$$ \left(\frac cb\right) = \chi(c)^{\deg b} \qquad (c \in \mathbb{F}_q^\times) , $$ {#eq:lpos-constant}
önce $b = P$ için, sonra bütün monik $b$'ler için. Bir sabit, derecesi çift sayı olan her $P$ modülünde bir karedir. $2$ için tamamlayıcı yasanın benzeri yoktur.

## Yasa

::: theorem thm:lpos-reciprocity (Polinomlar için karşılıklılık yasası) {lean="none: Mathlib has quadratic reciprocity only for the integers"}
$q$ tek sayı olsun ve $P$ ve $Q$, $\mathbb{F}_q[t]$'deki farklı monik indirgenemez polinomlar olsun. O zaman şu geçerlidir:
$$ \left(\frac PQ\right)\left(\frac QP\right) = (-1)^{\frac{q - 1}2\deg P\deg Q} . $$ {#eq:lpos-reciprocity}
:::

::: proof
Plan, sembolü $\operatorname{Res}(P, Q)$ [[resultant|resültantının]] bir kuvveti olarak yazmaktır. Argümanlarının yerlerini değiştirirsek resültant yalnızca bir işaret kadar değişir.

$d = \deg P$ olsun ve $\beta$, $\mathbb{F}_q$'nun bir cebirsel kapanışında $P$'nin bir kökü olsun. O zaman $A/(P) \cong \mathbb{F}_q(\beta)$'dır ve $Q$'nun sınıfı $Q(\beta)$'ya gider. $P$'nin kökleri $\beta, \beta^q, \dots, \beta^{q^{d - 1}}$'dir ve $Q$'nun katsayıları $\mathbb{F}_q$'da olduğundan $Q(\beta)^{q^i} = Q(\beta^{q^i})$'dir. Demek ki Euler ölçütü bu cisimde şunu verir:
$$ \left(\frac QP\right) = Q(\beta)^{\frac{q^d - 1}2} = \Bigl( \prod_{i = 0}^{d - 1} Q(\beta^{q^i}) \Bigr)^{\frac{q - 1}2} = \operatorname{Res}(P, Q)^{\frac{q - 1}2} . $$ {#eq:lpos-resultant}
Son adım, monik $P$ için @def:splf-resultant tanımıdır. Aynı biçimde $\left(\frac PQ\right) = \operatorname{Res}(Q, P)^{\frac{q - 1}2}$'dir. Resültant için çarpım formülü şunu gösterir:
$$ \operatorname{Res}(P, Q) = \prod_{P(\beta) = 0}\ \prod_{Q(\gamma) = 0} (\beta - \gamma) = (-1)^{\deg P\deg Q}\operatorname{Res}(Q, P) . $$
Demek ki iki sembol $(-1)^{\frac{q - 1}2\deg P\deg Q}$ çarpanıyla ayrılır. Bu, $\mathbb{F}_q$'da geçerlidir ve orada $1 \neq -1$'dir.
:::

Buna **polinomlar için karşılıklılık yasası** (reciprocity law for polynomials) denir. $\mathbb{Z}$'de işaret $(-1)^{\frac{p - 1}2 \cdot \frac{\ell - 1}2}$'dir (@thm:rcp-reciprocity). $\frac{p - 1}2$ sayısının yerini $\frac{q - 1}2\deg P$ alır ve $2$ modülünde bu, $\frac{\lvert P \rvert - 1}2$'dir. Demek ki iki yasa aynı biçimdedir, ama $\mathbb{Z}$ için ispatların hiçbiri bu kadar kısa değildir.

::: corollary cor:lpos-jacobi (Bütün monik polinomlar için karşılıklılık) {lean="none: the proof needs the reciprocity law for polynomials, which this library has not stated yet"}
$a, b \in A$ monik ve ortak çarpansız olsun. O zaman $\left(\frac ab\right)\left(\frac ba\right) = (-1)^{\frac{q - 1}2\deg a\deg b}$'dir.
:::

::: proof
Derece toplamsal olduğundan iki taraf da $a$'ya ve $b$'ye göre çarpımsaldır. İndirgenemez $a$ ve $b$ için bu, teoremdir.
:::

::: example ex:lpos-symbols (Elle iki sembol)
$q = 3$ olsun, dolayısıyla $\frac{q - 1}2 = 1$ ve $\chi(-1) = -1$'dir.

1. $t + 1$ modülünde $t \equiv -1$'dir, dolayısıyla $\left(\frac t{t + 1}\right) = \chi(-1) = -1$'dir. $t$ modülünde $t + 1 \equiv 1$'dir, dolayısıyla $\left(\frac{t + 1}t\right) = 1$'dir. Çarpım $-1 = (-1)^{1 \cdot 1 \cdot 1}$'dir.
2. $\left(\frac{t^2 + 1}{t^3 - t + 1}\right)$'i bir en büyük ortak bölen gibi hesaplıyoruz. $2$ ve $3$ dereceleri $+$ işaretini verir. $t^2 + 1$ modülünde $t^3 - t + 1$ polinomu $t + 1$'dir. $2$ ve $1$ dereceleri de $+$ işaretini verir ve $t^2 + 1$'in $t = -1$'deki değeri $2 = -1$'dir. Demek ki şu geçerlidir:
$$ \left(\frac{t^2 + 1}{t^3 - t + 1}\right) = \left(\frac{t^3 - t + 1}{t^2 + 1}\right) = \left(\frac{t + 1}{t^2 + 1}\right) = \left(\frac{t^2 + 1}{t + 1}\right) = \chi(-1) = -1 . $$
Bu, $t^2 + 1$'in atıl olduğu @ex:lpos-two-cubics ile uyuşur.
:::

@fig:lpos-reciprocity içindeki tabloda, $\mathbb{F}_3$ üzerinde derecesi küçük olan bütün ikililerin sembolleri vardır.

::: figure fig:lpos-reciprocity {fig=t5-lpos-reciprocity width=0.8}
$\mathbb{F}_3$ üzerinde derecesi $1$ ve $2$ olan monik indirgenemez polinomlar için $\left(\frac PQ\right)$ sembolleri. $P$ satırı, $Q$ sütunu verir. Tablo, $1$ ve $1$ derecelerinin bloğu dışında simetriktir. Orada köşegende bir işaret değişir.
:::

::: pitfall pit:lpos-jacobi (1 sembolü bir kare demek değildir)
$\mathbb{Z}$'deki Jacobi sembolü için olduğu gibi, $b$ indirgenebilirse $\left(\frac ab\right) = 1$, $a$'nın $b$ modülünde bir kare olmasını gerektirmez. $q = 3$, $a = -1$ ve $b = t(t + 1)$ alın. Sembol $(-1)(-1) = 1$'dir. Ama $-1$, $t$ modülünde bir kare değildir.
:::

::: check chk:lpos-reciprocity
1. $q \equiv 1 \pmod 4$ olsun. Teorem bu durumda ne söyler?
2. $\mathbb{F}_5$ üzerinde $\left(\frac{t^2 + t + 1}{t}\right)$ ve $\left(\frac t{t^2 + t + 1}\right)$'i hesaplayın. $t^2 + t + 1$ indirgenemez midir?
3. $\mathbb{F}_3$ üzerindeki hangi $P$'ler için $t$, $P$ modülünde bir karedir? $P(0)$ ve $\deg P$ ile cevap verin.
:::
