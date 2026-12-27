---
title: "Ayrılmayan bir kayma"
source: content/A8-representations-of-finite-groups/02-maschke/01-msk-opening.md
source_hash: "162ad18f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir $U$ alt temsili için $V = W \oplus U$ ise $V$'nin $W$ alt temsilinin değişmez bir tümleyeni vardır.

## Gerçek sayılar üzerinde yer değiştirme

$C_2 = \{1, s\}$, $\mathbb{R}^2$ üzerinde $s(x, y) = (y, x)$ ile etki etsin. $(1, 1)$'in gerdiği $W$ doğrusu bir alt temsildir. Bir tümleyen bulmak için $W$ üzerine herhangi bir izdüşümle başlayın, örneğin $\pi(x, y) = (x, x)$ ile. Bunun görüntüsü $W$'dir ve $\pi$, $W$ üzerinde birim dönüşümdür; ama çekirdeği $y$ eksenidir ve $s$ bu ekseni $x$ eksenine götürür. Demek ki $\pi$ bir örgüleyen dönüşüm değildir: $s\pi \neq \pi s$. Şimdi $\pi$'nin grup üzerinden ortalamasını alın:
$$ \bar{\pi} = \tfrac{1}{2}\left(\pi + s\pi s^{-1}\right), \qquad s\pi s^{-1}(x, y) = s\pi(y, x) = (y, y), \qquad \bar{\pi}(x, y) = \left(\tfrac{x + y}{2}, \tfrac{x + y}{2}\right) . $$
$\bar{\pi}$ dönüşümünün üç özelliği vardır. Görüntüsü $W$'dir. $W$ üzerinde birim dönüşümdür, çünkü $\pi$ de $s\pi s^{-1}$ de öyledir. $s$ ile de değişmelidir, çünkü $s\bar{\pi}s^{-1} = \tfrac{1}{2}(s\pi s^{-1} + \pi) = \bar{\pi}$. Demek ki $\bar{\pi}$, $W$ üzerine bir izdüşüm ve bir örgüleyen dönüşümdür; çekirdeği olan, $(1, -1)$'in gerdiği $U$ doğrusu da @prop:rgal-kernel-image gereğince bir alt temsildir. Böylece $\mathbb{R}^2 = W \oplus U$ olur.

## İki elemanlı cisim üzerinde kayma

$C_2 = \{1, g\}$, $\mathbb{F}_2^2$ üzerinde $g \mapsto A = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ kaymasıyla etki etsin ve $W$, $e_1$'in gerdiği doğru olsun. $W$ üzerine herhangi bir izdüşüm, bir $c \in \mathbb{F}_2$ için $\pi(x, y) = (x + cy, 0)$ biçimindedir. $A^{-1} = A$ olduğundan
$$ A\pi A^{-1}(x, y) = A\pi(x + y, y) = (x + y + cy, 0), \qquad \pi + A\pi A^{-1} = \begin{pmatrix} 2 & 1 + 2c \\ 0 & 0 \end{pmatrix} = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix} . $$
Toplam $A$ ile değişmelidir, ama $W$ üzerinde birim dönüşümün $2 = 0$ katıdır; dolayısıyla $W$'yi sabit bırakmak yerine sıfıra götürür. $\mathbb{R}$ üzerinde toplamı $2 = |C_2|$'ye böldük. $\mathbb{F}_2$'de $2$'ye bölemeyiz. Bu, yöntemin bir kusuru değildir: @sec:rgal-small kısmına göre $W$'nin değişmez bir tümleyeni yoktur. Bir izdüşümün eşleniklerinin toplamı, $W$ üzerinde birim dönüşümün $|G|$ katıdır ve bütün bölüm, $|G|$'nin $k$'de tersinir olup olmadığına dayanır.

## Tam indirgenebilir temsiller

::: definition def:msk-completely-reducible (Tam indirgenebilir temsil)
$G$'nin $k$ üzerinde bir $V$ temsili, indirgenemez alt temsillerin bir $V = V_1 \oplus \dots \oplus V_m$ direkt toplamı ise $V$'ye **tam indirgenebilir temsil** (completely reducible representation) denir. Sıfır temsili boş toplamdır.
:::

::: lean def:msk-completely-reducible
:::

@thm:rgal-modules gereğince bir temsil bir $k[G]$-modülüdür ve $V$ ancak ve ancak bu modül yarı basit ise tam indirgenebilirdir. Demek ki A6, @thm:ssm-equivalent uygulanır: $V$ ancak ve ancak $V$'nin her alt temsilinin değişmez bir tümleyeni varsa tam indirgenebilirdir. Yer değiştirme tam indirgenebilirdir, çünkü $\mathbb{R}^2 = W \oplus U$. $\mathbb{F}_2$ üzerindeki kayma tam indirgenebilir değildir, çünkü tek indirgenemez alt temsili $W$'dir ve $W \neq \mathbb{F}_2^2$ olur. A6, @prop:ssm-sub-quotient gereğince tam indirgenebilir bir temsilin bir alt temsili de bir bölüm temsili de tam indirgenebilirdir.

## Bir polinom halkası üzerinde modül olarak kayma

$C_2$ grubu devirlidir, bu yüzden $C_2$'nin bir temsili, $A^2 = I$ olan tek bir $A$ matrisidir. A4 tek bir matrisi, $f \cdot v = f(A)v$ olan, $k[x]$ üzerindeki $V_A$ modülü yoluyla inceler (A4, @def:canf-module-of-operator). $x^2 - 1$ polinomu $V_A$'yı sıfırlar ve $k[C_2] \cong k[x]/(x^2 - 1)$ olur.

- $\mathbb{R}$ üzerindeki yer değiştirme için $x^2 - 1 = (x - 1)(x + 1)$'in birbirinden farklı iki kökü vardır ve $V_s \cong \mathbb{R}[x]/(x - 1) \oplus \mathbb{R}[x]/(x + 1)$ olur. Bunlar $W$ ve $U$ doğrularıdır.
- $\mathbb{F}_2$ üzerindeki kayma için $x^2 - 1 = (x + 1)^2$ olur. $(A + I)e_2 = e_1$ olduğundan $e_2$ vektörü $V_A$'yı üretir, dolayısıyla $V_A \cong \mathbb{F}_2[x]/((x + 1)^2)$ olur. Bu, A4, @thm:snf-elementary biçiminde tek bir elemanter bölendir. Modül ayrışmazdır, ama basit değildir.

Demek ki devirli gruplar için A4, Bölüm 9'daki yapı teoremi farkı şimdiden görür. Devirli olmayan bir grup için bir temsil tek bir matris değildir ve $G$ değişmeli değilse $k[G]$ değişmeli bile değildir. Onun yerini Maschke teoremi alır: bu teorem bütün modülleri betimlemez, ama karakteristik $|G|$'yi bölmediğinde hepsinin yarı basit olduğunu söyler.

::: check chk:msk-opening
1. Yer değiştirme için $W$ üzerine $\pi(x, y) = (y, y)$ izdüşümünün ortalamasını alın. Aynı $\bar{\pi}$'yi mi buluyorsunuz?
2. $\mathbb{F}_3$ üzerinde $A$ kaymasının mertebesi $3$'tür. $\pi + A\pi A^{-1} + A^2\pi A^{-2}$, $W$ üzerinde birim dönüşüm müdür, yoksa $0$ mıdır?
3. $C_2$'nin $\mathbb{R}$ üzerindeki $g \mapsto -1$ temsili tam indirgenebilir midir?
:::
