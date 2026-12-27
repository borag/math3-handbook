---
title: "Politabloitler ve Specht modülleri"
source: content/A8-representations-of-finite-groups/09-young-tableaux/02-ytab-specht.md
source_hash: "361b5cf4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şekli $\lambda$ olan tabloitler $M^\lambda$'yı gerer. Bir tablonun sütun grubu üzerinden tabloitlerin işaretli bir toplamı, sütun grubu altında işaret değiştiren bir vektör verir. Bu vektörler, istediğimiz modülü gerer.

## Politabloitler

Bir $t$ tablosu için şunu alın:
$$ \kappa_t = \sum_{q \in C_t} \varepsilon(q)\, q , $$
bu, $\mathbb{C}[S_n]$ grup cebirinin bir elemanıdır. $S_n$'nin her temsili üzerinde etki eder.

::: definition def:ytab-polytabloid (Politabloit)
$t$, şekli $\lambda$ olan bir Young tablosu olsun. $M^\lambda$'nın
$$ e_t = \kappa_t\{t\} = \sum_{q \in C_t} \varepsilon(q)\, \{qt\} $$
vektörüne $t$'ye karşılık gelen **politabloit** (polytabloid) denir.
:::

::: lean def:ytab-polytabloid
:::

Bu toplamdaki $\{qt\}$ tabloitleri birbirinden farklıdır. Gerçekten, $\{qt\} = \{q't\}$ olması $q^{-1}q' \in R_t$ demektir; ayrıca $q^{-1}q' \in C_t$'dir ve $R_t \cap C_t = 1$ olduğundan $q = q'$ olur. Demek ki $e_t \ne 0$'dır ve $\{t\}$'nin $e_t$'deki katsayısı $1$'dir. @fig:ytab-polytabloid, $t = 12|3$ durumunu gösterir. Sütunları $\{1, 3\}$ ve $\{2\}$'dir, dolayısıyla $C_t = \{1, (1\ 3)\}$ ve
$$ e_{12|3} = \{12|3\} - \{23|1\} , $$
olur; burada $\{ab|c\}$, satırları $\{a, b\}$ ve $\{c\}$ olan tabloittir.

::: figure fig:ytab-polytabloid {fig=a8-ytab-polytabloid width=0.95}
Şekli $(2, 1)$ olan $t = 12|3$ tablosu, $C_t = \{1, (1\ 3)\}$ sütun grubu ve iki tabloidin işaretli toplamı olarak $e_t$ politabloidi. $(1\ 3)$ transpozisyonu birinci sütundaki sayıların yerlerini değiştirir ve işareti $-1$ olan tabloidi verir.
:::

::: lemma lem:ytab-polytabloid-action (Politabloitler üzerindeki etki) {lean="none: the proof is long and is left to a later pass"}
$t$ bir Young tablosu ve $\sigma \in S_n$ olsun.

1. $\sigma e_t = e_{\sigma t}$.
2. $q \in C_t$ ise $\kappa_t q = \varepsilon(q)\kappa_t$ ve $e_{qt} = \varepsilon(q)e_t$ olur.
:::

::: proof
1. @sec:ytab-opening kısmındaki birinci olgu gereğince $q \mapsto \sigma q\sigma^{-1}$, $C_t$'den $C_{\sigma t}$ üzerine birebir örten bir dönüşümdür ve $\varepsilon(\sigma q\sigma^{-1}) = \varepsilon(q)$'dur. Demek ki $\sigma\kappa_t\sigma^{-1} = \kappa_{\sigma t}$ ve $\sigma e_t = \sigma\kappa_t\sigma^{-1}\{\sigma t\} = \kappa_{\sigma t}\{\sigma t\} = e_{\sigma t}$ olur.
2. $p$, $C_t$'yi tararken $pq$ de tarar ve $\varepsilon(p) = \varepsilon(pq)\varepsilon(q)$ olur. Demek ki $\kappa_t q = \sum_p \varepsilon(p)\,pq = \varepsilon(q)\kappa_t$'dir. Aynı biçimde, $pq$ yerine $qp$ ile, $q\kappa_t = \varepsilon(q)\kappa_t$ olur. Madde 1 gereğince $e_{qt} = q\kappa_t\{t\} = \varepsilon(q)\kappa_t\{t\} = \varepsilon(q)e_t$ olur.
:::

## Specht modülleri

::: definition def:ytab-specht (Specht modülü)
$M^\lambda$'nın, şekli $\lambda$ olan bütün $t$ Young tablolarının $e_t$ politabloitleri tarafından gerilen $S^\lambda$ alt uzayına **Specht modülü** (Specht module) denir.
:::

::: lean def:ytab-specht
:::

@lem:ytab-polytabloid-action lemmasının 1. maddesi gereğince $S^\lambda$, $M^\lambda$'nın bir alt modülüdür. $S_n$, şekli $\lambda$ olan tablolar üzerinde geçişli etki ettiğinden herhangi bir politabloit tek başına onu üretir: sabit bir $t$ için $S^\lambda$, $\sigma e_t = e_{\sigma t}$ vektörleri tarafından gerilir. Demek ki $S^\lambda$ devirli bir modüldür. Her $e_t$'nin tabloitler tabanındaki koordinatları tam sayıdır.

Üç şekil tanıdıktır.

- $\lambda = (n)$ için sütun grubu $1$'dir, dolayısıyla $e_t = \{t\}$ olur ve $S^{(n)} = M^{(n)}$ aşikâr modüldür.
- $\lambda = (1^n)$ için bir tabloit bir tablodur ve $C_t = S_n$'dir. Her $\sigma$ için $\sigma \in C_t$'dir, dolayısıyla @lem:ytab-polytabloid-action gereğince $\sigma e_t = e_{\sigma t} = \varepsilon(\sigma)e_t$ olur. Demek ki $S^{(1^n)}$, $e_t$'nin gerdiği doğrudur ve karakteri işarettir.
- $\lambda = (n - 1, 1)$ için, ikinci satırında $k$ bulunan tabloidi $\mathbb{C}^n$'nin $v_k$ taban vektörüyle özdeşleştirin. $t$'nin birinci sütunu $a, b$ ise $C_t = \{1, (a\ b)\}$ ve $e_t = v_b - v_a$ olur. Bu vektörler, koordinatlarının toplamı $0$ olan vektörlerin uzayını gerer, dolayısıyla $S^{(n - 1, 1)}$, @prop:rgal-sign-standard önermesindeki standart temsildir.

Bu üç durumda @prop:symr-conjugate gereğince $S^\lambda$'nın karakteri $\chi^\lambda$'dır. $(2, 2)$ için @exr:symr-column-sums alıştırmasındaki modül $S^{(2, 2)}$'dir ve karakteri $\chi^{(2, 2)}$'dir. Sonraki kısım, bunun her $\lambda$ için böyle olduğunu ispatlar.

::: check chk:ytab-specht
1. $t = 13|2$ için $e_t$'yi tabloitlerin işaretli bir toplamı olarak yazın.
2. Şekli $(3, 2)$ olan bir $t$ tablosu için $e_t$'de kaç tabloit geçer? Şekil $(2, 2, 1)$ ise kaç tabloit geçer?
3. $e_{12|3} + e_{23|1} + e_{31|2} = 0$ olduğunu gösterin.
:::
