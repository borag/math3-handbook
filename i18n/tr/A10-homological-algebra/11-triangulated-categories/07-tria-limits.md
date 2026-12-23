---
title: "Aksiyomların vermedikleri"
source: content/A10-homological-algebra/11-triangulated-categories/07-tria-limits.md
source_hash: "293b3761"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Koni bir funktör değildir

::: example ex:tria-two-fillings (Birçok doldurma)
$\mathsf{K}(\mathsf{Ab})$'de şu seçkin üçgenler vardır:
$$ \mathbb{Z} \to 0 \to \mathbb{Z}[1] \xrightarrow{1} \mathbb{Z}[1], \qquad 0 \to \mathbb{Z}[1] \xrightarrow{1} \mathbb{Z}[1] \to 0 . $$
İlk iki nesnenin arasında yalnızca sıfır morfizmaları vardır. Her $c\colon \mathbb{Z}[1] \to \mathbb{Z}[1]$ tam sayısı bir üçgen morfizması yapar, çünkü $c$'yi içeren iki kare de bir $0$ içerir. Dolayısıyla TR3 hiçbir doğal $c$ seçimi vermez.
:::

Üçüncü nesneleri ve doldurmaları, birbirine uyacak biçimde, ustaca seçebilir miyiz?

::: proposition prop:tria-cone-not-functor (Funktöryel koni yoktur) {lean="none: the proof is long and is left to a later pass"}
$\mathcal{T}$'de her $u$ için bir $X \xrightarrow{u} Y \to C(u) \to X[1]$ seçkin üçgeninin ve $u$'dan $u'$'ye her değişmeli kare için, TR3'teki gibi, birim morfizmalarla ve bileşkeyle uyumlu bir $C(u) \to C(u')$ morfizmasının seçilebildiğini varsayalım. O zaman $\mathcal{T}$'nin her $g$ morfizması için $ghg = g$ olan bir $h$ vardır. Dolayısıyla $\mathsf{K}(\mathsf{Ab})$'de böyle bir seçim yoktur.
:::

İspat @exr:tria-cone-not-functor alıştırmasıdır. Son cümle için $\mathbb{Z}$ üzerinde $g = 2$ alın: $4h = 2$ olan bir $h$ tam sayısı yoktur. Komplekslerin konisi, $\mathsf{Ch}(\mathcal{A})$'nın değişmeli kareleri üzerinde bir funktördür. $\mathsf{K}(\mathcal{A})$'da bir kare bir homotopi farkıyla değişmelidir ve kategori hangi homotopi olduğunu unutmuştur. Bazı kitaplar, dg kategorileriyle ya da kararlı sonsuz kategorilerle, homotopileri saklar.

## Temsil edilebilirlik

::: theorem thm:tria-brown (Brown temsil edilebilirliği) {lean="none: the proof needs Brown representability, which Mathlib does not have"}
$\mathcal{T}$, bütün koçarpımları olan ve kompakt nesnelerin bir kümesinin ürettiği üçgenlenmiş bir kategori olsun. $H\colon \mathcal{T}^{\mathrm{op}} \to \mathsf{Ab}$, koçarpımları çarpımlara gönderen homolojik bir funktör olsun. O zaman bir $X$ nesnesi için $H \cong \operatorname{Hom}(-, X)$ olur.
:::

Bunu ispatlamıyoruz. Neeman aşağıdaki teleskoplarla bir ispat verir [@neeman1996]. Teorem eşlenikler üretir. $F\colon \mathcal{T} \to \mathcal{T}'$, koçarpımları koruyan üçgenlenmiş bir funktör olsun. Her $Y$ için $\operatorname{Hom}(F(-), Y)$ funktörü koşulları sağlar, dolayısıyla $\operatorname{Hom}(-, G(Y))$'dir. Demek ki $F$'nin bir sağ eşleniği vardır ve @thm:tria-adjoint gereğince bu eşlenik üçgenlenmiştir.

## Teleskoplar

$\mathcal{T}$'de bir nesne dizisinin bir kolimiti olmayabilir. Bir koni onun yerini tutan bir şey verir.

::: definition def:tria-hocolim (Homotopi kolimiti) {lean="none: Mathlib has no homotopy colimits in a triangulated category"}
$\mathcal{T}$'nin sayılabilir koçarpımları olsun ve $X_0 \xrightarrow{j_0} X_1 \xrightarrow{j_1} X_2 \to \cdots$ bir morfizma dizisi olsun. Şu seçkin üçgenin üçüncü nesnesine **dizinin homotopi kolimiti** (homotopy colimit of a sequence) denir:
$$ \bigoplus_n X_n \xrightarrow{\ 1 - j\ } \bigoplus_n X_n \to \operatorname{hocolim} X_n \to \Bigl(\bigoplus_n X_n\Bigr)[1] , $$ {#eq:tria-hocolim}
burada $j$, $X_n$ toplam terimi üzerinde $j_n\colon X_n \to X_{n+1}$'dir.
:::

Ona dizinin *teleskopu* da denir. @prop:tria-five gereğince bir izomorfizma farkıyla biriciktir; bu izomorfizma ise biricik değildir. @fig:tria-telescope onu kompleksler için gösterir.

::: figure fig:tria-telescope {fig=a10-tria-telescope width=0.95}
Bir kompleksler dizisinin teleskopu. Her $X_n$ bir silindirdir ve sağ ucu bir sonrakinin sol ucuna $j_n$ ile yapıştırılmıştır. $X_0$'ın bir elemanı bütün silindirlerden geçerek sağa gidebilir.
:::

::: proposition prop:tria-hocolim (Morfizmalar ve teleskoplar) {lean="none: the statement uses homotopy colimits in a triangulated category, which Mathlib does not have"}
1. $C$ kompakt ise $\operatorname{Hom}(C, \operatorname{hocolim} X_n) \cong \operatorname{colim} \operatorname{Hom}(C, X_n)$'dir.
2. Her $W$ nesnesi için şu tam dizi vardır:
$$ 0 \to R^1\lim \operatorname{Hom}(X_n[1], W) \to \operatorname{Hom}(\operatorname{hocolim} X_n, W) \to \lim \operatorname{Hom}(X_n, W) \to 0 . $$ {#eq:tria-milnor}
:::

::: proof
1. $M_n = \operatorname{Hom}(C, X_n)$ olsun. $\bigoplus M_n$ üzerindeki $1 - j$ dönüşümü birebirdir: bir elemanın sıfırdan farklı ilk bileşeni kalır. Koçekirdeği $\operatorname{colim} M_n$'dir. Aynısı $\operatorname{Hom}(C, X_n[1])$ için de geçerlidir. Dolayısıyla @eq:tria-hocolim üçgeninin @eq:tria-hom-out uzun tam dizisi iddiayı verir.
2. $\operatorname{Hom}(\bigoplus X_n, W) = \prod \operatorname{Hom}(X_n, W)$'dir. $1 - j$ ile bileşke almak, $\operatorname{Hom}(X_n, W)$ kulesinin @eq:drvf-delta-lim dönüşümüdür. Çekirdeği limittir, koçekirdeği ise @thm:drvf-lim gereğince $R^1\lim$'dir. Şimdi @eq:tria-hom-into dizisini kullanın.
:::

İkinci madde, @thm:drvf-milnor dizisinin başka bir yerdeki biçimidir. $\mathsf{K}(\mathsf{Ab})$'deki $\mathbb{Z} \xrightarrow{2} \mathbb{Z} \xrightarrow{2} \cdots$ için $T$ teleskopu, $H^0(T) = \mathbb{Z}[1/2]$ olan ve başka kohomolojisi olmayan bir serbest gruplar kompleksidir. Dolayısıyla $T$, $\mathbb{Z}[1/2]$'ye kuazi izomorftur, ama $\mathsf{K}(\mathsf{Ab})$'de ona izomorf değildir. Gerçekten $\mathbb{Z}[1/2]$'den serbest bir gruba giden her homomorfizma $0$'dır.

::: check chk:tria-limits
1. $X \xrightarrow{1} X \xrightarrow{1} \cdots$'nin ve $X \xrightarrow{0} X \xrightarrow{0} \cdots$'nin teleskopu nedir?
2. $C$ kompakt değilse @prop:tria-hocolim ispatının hangi adımı bozulur?
3. Bütün $X_n$'ler, $2$ dönüşümleriyle, $\mathbb{Z}$ olsun ve $\mathsf{K}(\mathsf{Ab})$'de $W = \mathbb{Z}[1]$ olsun. $\operatorname{Hom}(T, W)$'yi @eq:tria-milnor ve @ex:drvf-lim-p ile hesaplayın.
:::
