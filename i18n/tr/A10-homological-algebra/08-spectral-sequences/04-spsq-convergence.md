---
title: "Yakınsama"
source: content/A10-homological-algebra/08-spectral-sequences/04-spsq-convergence.md
source_hash: "75aa9115"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Limit sayfası neyin sayfasıdır

$\mathcal{A}$'nın bir $H$ nesnesinin azalan bir *filtrasyon*u, $\cdots \supseteq F^pH \supseteq F^{p+1}H \supseteq \cdots$ alt nesnelerinden bir zincirdir. Bazı $s \leq t$ için $F^sH = H$ ve $F^tH = 0$ ise *sonlu*dur. $F^pH/F^{p+1}H$ bölüm nesneleri onun *katman*larıdır. Filtrelenmiş bir $C$ kompleksinin kohomolojisinin böyle bir filtrasyonu vardır: $F^pH^n(C)$, $H^n(F^pC)$'nin görüntüsüdür.

::: definition def:spsq-convergence (Yakınsama) {lean="none: Mathlib has no the convergence of a spectral sequence to a filtered limit"}
$n \in \mathbb{Z}$ için $H^n$, sonlu filtrasyonları olan nesneler olsun. Bir $E$ spektral dizisinin limit sayfası varsa ve bütün $p$ ve $q$ için
$$ E_\infty^{p,q} \cong F^pH^{p+q} / F^{p+1}H^{p+q} $$ {#eq:spsq-convergence}
izomorfizmaları varsa $E$, $H$'ye yakınsar; buna **spektral dizinin yakınsaması** (convergence of a spectral sequence) denir. $E_a^{p,q} \Rightarrow H^{p+q}$ yazarız; burada $E_a$, ilk sayfa ya da adını anmak istediğimiz başka bir sayfadır.
:::

Demek ki limit sayfasının $p + q = n$ köşegeninde $H^n$'nin katmanları bulunur. $H^n$'nin alt nesnesi sağ alt uçta, bölüm nesnesi sol üst uçtadır. @fig:spsq-filtration bunu gösterir. @sec:spsq-opening kısmının kompleksi için $n = 0$ ve $n = 1$ köşegenlerinin her birinde tek bir sınıf vardır. $(2, -2)$'deki $x_2$ sınıfı $F^2H^0 = H^0$ olduğunu, $(0, 1)$'deki $y_0$ ise $F^1H^1 = 0$ olduğunu söyler.

::: figure fig:spsq-filtration {fig=a10-spsq-filtration width=0.95}
Birinci bölgede bir limit sayfasının bir köşegeni. $(3, 0)$'daki nesne, $H^3$'ün $F^3H^3$ alt nesnesidir ve sola yukarı her adım bir katman ekler. $(0, 3)$'teki nesne $H^3/F^1H^3$ bölüm nesnesidir.
:::

@eq:spsq-convergence izomorfizmaları verinin parçasıdır. Tanım açısından, sonlu filtrasyonları olan herhangi $H^n$ nesneleri, katmanları $E_\infty^{p,n-p}$'lere izomorfsa bir limittir. Yararlı limitler bir kuruluşla birlikte gelir. Bölüm 9, filtrasyon her derecede sonlu ise filtrelenmiş bir kompleksin spektral dizisinin, kompleksin kohomolojisine yakınsadığını ispatlar.

Birinci bölgede $p < 0$ için ve $p > n$ için $E_\infty^{p,n-p} = 0$'dır. Demek ki $F^pH^n$, $p = 0$'ın altında ve $p = n + 1$'in üstünde değişmez ve
$$ H^n = F^0H^n \supseteq F^1H^n \supseteq \cdots \supseteq F^nH^n \supseteq F^{n+1}H^n = 0 . $$ {#eq:spsq-first-quadrant-filtration}
Demek ki $n < 0$ için $H^n = 0$ ve $H^0 = E_\infty^{0,0}$'dır.

## Kenarlar

$p = 0$ sütunu ve $q = 0$ satırı birinci bölgeyi sınırlar. $2$. sayfadan itibaren sütuna sıfırdan farklı hiçbir diferansiyel varmaz ve satırdan hiçbiri çıkmaz. Demek ki $E_\infty^{0,n}$, $E_2^{0,n}$'nin bir alt nesnesidir ve $E_\infty^{n,0}$, $E_2^{n,0}$'ın bir bölüm nesnesidir.

::: proposition prop:spsq-edge (Kenar morfizmaları) {lean="none: the statement uses the convergence of a spectral sequence to a filtered limit, which Mathlib does not have"}
$E_2^{p,q} \Rightarrow H^{p+q}$ birinci bölgede olsun. Şu morfizmalar vardır:
$$ E_2^{n,0} \to H^n \to E_2^{0,n} . $$ {#eq:spsq-edge}
Birincisinin görüntüsü $F^nH^n$ ve çekirdeği $B_\infty^{n,0}$'dır. İkincisinin çekirdeği $F^1H^n$ ve görüntüsü $Z_\infty^{0,n}$'dir. Burada $Z_\infty$ ve $B_\infty$, $E_2$ sayfasıyla başlayan diziye aittir.
:::

Bunların her birine **kenar morfizması** (edge morphism) denir. Birincisi, $E_2^{n,0} \to E_\infty^{n,0}$ episinin $E_\infty^{n,0} \cong F^nH^n \subseteq H^n$ ile bileşkesidir. @exr:spsq-edge gerisini ister. Uygulamalarda kenarlar çoğu zaman, grup kohomolojisindeki bir kısıtlama ya da bir şişirme gibi bilinen dönüşümlerdir. O zaman spektral dizi, onların izomorfizma olmaktan ne kadar uzak olduğunu ölçer. @fig:spsq-edges içinde diferansiyeller, kenarların hangi sınıflarının yitirildiğini gösterir.

::: figure fig:spsq-edges {fig=a10-spsq-edges width=0.95}
$n = 3$ için iki kenar. $(3, 0)$'a iki diferansiyel varır, dolayısıyla $E_\infty^{3,0}$, $E_2^{3,0}$'ın bir bölüm nesnesidir ve $H^3$'ün içine gider. $(0, 3)$'ten üç diferansiyel çıkar, dolayısıyla $E_\infty^{0,3}$, $E_2^{0,3}$'ün bir alt nesnesidir ve $H^3$ onun üzerine gider.
:::

Her $q > 0$ için $E_2^{p,q} = 0$ ise her $H^n$'nin tek bir katmanı vardır ve $E_2^{n,0} \to H^n$ bir izomorfizmadır. $p = 0$ biricik sütunsa aynısı $H^n \to E_2^{0,n}$ için geçerlidir.

## Karşılaştırma teoremi

$E$, $H$'ye ve $E'$, $H'$'ye yakınsasın. Bir $f\colon E \to E'$ morfizması ve $h^n\colon H^n \to H'^n$ morfizmaları verilsin. Her $p$ için $h^n$, $F^pH^n$'yi $F^pH'^n$'nin içine götürüyorsa ve katmanların morfizmaları, $f$'nin limit sayfaları üzerinde indükledikleri ise bunlar *uyumlu*dur.

::: theorem thm:spsq-mapping (Spektral dizilerin karşılaştırılması) {lean="none: the statement uses the convergence of a spectral sequence to a filtered limit, which Mathlib does not have"}
$E$ ve $E'$, $H$'ye ve $H'$'ye yakınsamak üzere $f$ ve $h$ uyumlu olsun.

1. $f_\infty$, toplam derecesi $n$ olan bütün konumlarda mono (epi) ise $h^n$ monodur (epidir).
2. Bir $r$ için $f_r\colon E_r \to E_r'$ bütün konumlarda bir izomorfizma ise bütün $h^n$'ler izomorfizmadır.
:::

::: proof
1\. madde için bütün $p$'lerde şu diyagramları ele alın:
$$ \begin{array}{ccccccccc} 0 & \to & F^{p+1}H^n & \to & F^pH^n & \to & E_\infty^{p,n-p} & \to & 0 \\ & & \downarrow & & \downarrow & & \downarrow & & \\ 0 & \to & F^{p+1}H'^n & \to & F^pH'^n & \to & E_\infty'^{p,n-p} & \to & 0 \end{array} $$ {#eq:spsq-comparison}
Büyük $p$'ler için soldaki nesneler $0$'dır. Yılan lemması (@thm:chcx-snake) gereğince, sol ve sağ morfizma mono ise ortadaki de monodur ve aynısı epi için geçerlidir. Tümevarımla $F^pH^n \to F^pH'^n$, büyük $p$'den başlayıp $F^pH^n = H^n$ ve $F^pH'^n = H'^n$ olan bir $p$'ye inene kadar her $p$ için monodur (epidir).

2\. madde için: her derecede izomorfizma olan bir kompleks morfizması kohomoloji üzerinde bir izomorfizmadır. Demek ki $f_{r+1}$ bir izomorfizmadır ve tümevarımla $s \geq r$ olan bütün $f_s$'ler öyledir. @prop:spsq-cycles-boundaries önermesinin gösterimiyle ve $a = r$ ile, $f_r$ morfizması iki dizinin $Z_s$'lerini ve $B_s$'lerini özdeşleştirir. Demek ki $f_\infty$ bir izomorfizmadır ve 1\. madde uygulanır.
:::

Teorem $h^n$ morfizmalarını gerektirir. @sec:spsq-extension kısmının gösterdiği gibi, sayfaları izomorf olan iki spektral dizinin limitleri farklı olabilir. 2\. maddenin karşıtı yanlıştır: hiçbir $f_r$ izomorfizma değilken $h$ bir izomorfizma olabilir (@exr:spsq-limit-iso).

::: check chk:spsq-convergence
1. $E_2^{p,q} \Rightarrow H^{p+q}$, sonlu boyutlu vektör uzaylarıyla, birinci bölgede olsun. $\dim H^n \leq \sum_{p+q=n} \dim E_2^{p,q}$ olduğunu gösterin. Ne zaman her $n$ için eşitlik vardır?
2. $E_2$'nin hangi nesneleri $H^1$'i bir genişleme farkıyla belirler?
3. Bir birinci bölge dizisinde her $n > 0$ için $H^n = 0$'dır. $E_\infty$ hakkında ne biliyorsunuz?
:::
