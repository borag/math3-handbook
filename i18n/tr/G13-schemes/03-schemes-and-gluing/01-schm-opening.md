---
title: "Tam sayılar üzerinde, sonsuzda bir noktası olan bir doğru"
source: content/G13-schemes/03-schemes-and-gluing/01-schm-opening.md
source_hash: "90f61400"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## İki doğru ve tek bir kural

Bir $k$ cismi üzerinde projektif doğrunun bir noktası bir $(x_0 : x_1)$ oranıdır. $x_0 \ne 0$ ise nokta $t = x_1/x_0$ sayısıyla verilir. $x_1 \ne 0$ ise $u = x_0/x_1$ ile verilir. İkisi de sıfırdan farklıysa $u = 1/t$'dir. Demek ki $\mathbb{P}^1$, doğrunun $t \ne 0$ ve $u \ne 0$ olan yerde yapıştırılmış iki kopyasıdır (@ex:vspc-origins). $u = 1/t$ kuralının katsayıları $\mathbb{Z}$'dedir, dolayısıyla içindeki hiçbir şey bir cisim gerektirmez.

$U_0 = \operatorname{Spec}\mathbb{Z}[t]$ ve $U_1 = \operatorname{Spec}\mathbb{Z}[u]$, tam sayılar üzerinde iki afin doğru, alın (@sec:aff-points). $D(t) \subseteq U_0$ açık kümesinin halkası $\mathbb{Z}[t, t^{-1}]$, $D(u) \subseteq U_1$ açık kümesinin halkası $\mathbb{Z}[u, u^{-1}]$'dir. $u \mapsto t^{-1}$ olan halka izomorfizması bir $D(t) \to D(u)$ izomorfizması verir (@cor:aff-duality). @thm:lrs-glue-spaces gereğince iki doğru tek bir yerel halkalı uzaya yapışır. Bu, *$\mathbb{Z}$ üzerindeki projektif doğrudur* ve onun için $\mathbb{P}^1_{\mathbb{Z}}$ yazarız.

$U_0$'ın $D(t)$'de olmayan bir noktası, $t$'yi içeren bir asal idealdir. Bunlar $(t)$ ve $p$ asal sayıları için $(p, t)$'dir. Demek ki $\mathbb{P}^1_{\mathbb{Z}}$, $U_1$'den ve her asal sayının ve $(0)$'ın üzerindeki lifte birer noktadan daha oluşur.

## Fonksiyonlar

$\mathbb{P}^1_{\mathbb{Z}}$ üzerindeki bir fonksiyon, ortak kısımda uyuşan bir $f(t) \in \mathbb{Z}[t]$ polinomu ile bir $g(u) \in \mathbb{Z}[u]$ polinomunun ikilisidir; yani şu sağlanır:
$$ f(t) = g(t^{-1}) \quad \text{şurada: } \mathbb{Z}[t, t^{-1}] . $$
Sol tarafta $t$'nin negatif kuvvetleri, sağ tarafta ise pozitif kuvvetleri yoktur. Demek ki $f = g$ bir sabittir ve $\mathbb{P}^1_{\mathbb{Z}}$ üzerindeki global fonksiyonlar tam sayılardır. $\mathbb{P}^1_{\mathbb{Z}}$ afin olsaydı $\operatorname{Spec}\mathbb{Z}$'ye izomorf olurdu (@cor:aff-canonical-map). Ama $2$ üzerindeki lifinin birden çok noktası vardır. Demek ki afin değildir ve onu tek bir halkayla inceleyemeyiz.

## Yollar ve kesiştikleri yerler

$a$ ve $b$ aralarında asal tam sayılar olsun. Bir $p$ asalı için $\mathbb{F}_p$'de ikisi birden $0$ değildir, dolayısıyla $(a : b)$, $\mathbb{F}_p$ üzerindeki projektif doğrunun bir noktasıdır. Bu noktalar @fig:schm-opening içindeki $t = b/a$ sayısının yolunu oluşturur. Bir $c$ tam sayısının yolu $(1 : c)$, $\infty$'un yolu $(0 : 1)$'dir.

İki $(a : b)$ ve $(c : d)$ yolu $p$ üzerinde ancak ve ancak iki vektör $\mathbb{F}_p^2$'de orantılı ise aynı noktadan geçer, yani şu olduğunda:
$$ p \ \text{ şu sayıyı böler: } \ ad - bc . $$ {#eq:schm-meet}
$0$ ve $2$ için determinant $1 \cdot 2 - 0 \cdot 1 = 2$'dir, dolayısıyla yollar yalnızca $2$ üzerinde kesişir. $3/5$ ve $\infty$ için $5 \cdot 1 - 3 \cdot 0 = 5$'tir. $3/5$ ve $2$ için $5 \cdot 2 - 3 \cdot 1 = 7$'dir. Bir $c$ tam sayısı ve $\infty$ için $1$'dir, dolayısıyla bir tam sayı $\infty$ ile hiçbir zaman kesişmez.

Bir cisim üzerinde $\mathbb{P}^1$'in iki farklı noktası farklı kalır. $\mathbb{Z}$ üzerinde iki farklı rasyonel sayının yolları sonlu sayıda asalda kesişebilir ve @sec:schm-computing bu asalları bir programla bulur. @sec:schm-projective-points kısmında yolun bir $\operatorname{Spec}\mathbb{Z} \to \mathbb{P}^1_{\mathbb{Z}}$ morfizması olduğunu göreceğiz.

::: check chk:schm-opening
1. $4/9$'un yolu $2$, $3$, $5$ ve $7$ üzerinde hangi noktalardan geçer?
2. $1/2$ ile $5/3$'ün yolları hangi asallar üzerinde kesişir?
3. İki doğruyu $u = -1/t$ ile yapıştırın. Global fonksiyonları bulun. Sonuç $\mathbb{P}^1_{\mathbb{Z}}$'ye izomorf mudur?
4. İki doğruyu $u = 2/t$ ile yapıştırabilir misiniz?
:::
