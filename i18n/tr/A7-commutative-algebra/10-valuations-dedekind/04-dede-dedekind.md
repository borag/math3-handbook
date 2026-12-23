---
title: "Dedekind bölgeleri"
source: content/A7-commutative-algebra/10-valuations-dedekind/04-dede-dedekind.md
source_hash: "6e2f046c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Tekil noktası olmayan bir afin eğrinin koordinat halkası ile bir cebirsel tam sayılar halkası üç özelliği paylaşır; şimdi bunları aksiyom olarak alıyoruz.

::: definition def:dede-dedekind (Dedekind bölgesi)
Boyutu en çok $1$ olan, tam kapalı bir Noether bölgesine **Dedekind bölgesi** (Dedekind domain) denir.
:::

::: lean def:dede-dedekind
:::

Boyutun en çok $1$ olması, sıfırdan farklı her asal idealin maksimal olması demektir. Bir cisim, boyutu $0$ olan bir Dedekind bölgesidir. Bazı kitaplar cisimleri dışlar; Bölüm 5 de bu halkalara ad verirken boyutun $1$ olduğu durumu düşünmüştü. Cisimleri içeriye alıyoruz ki yerelleştirmeler ve aşikâr durumlar için ek söz gerekmesin. Bir önermenin sıfırdan farklı bir asala ihtiyacı olduğunda bunu söylüyoruz.

::: example ex:dede-dedekind (Dedekind bölgesi olan ve olmayan halkalar)
- Her esas ideal bölgesi Dedekind bölgesidir. Noether halkasıdır ve bir tek türlü çarpanlama bölgesidir (A4, @thm:ufd-pid-ufd), dolayısıyla @prop:intx-ufd-normal gereğince tam kapalıdır. Sıfırdan farklı bir asal, bir asal elemanla üretilir, dolayısıyla maksimaldir (A4, @prop:ufd-pid-irreducible-maximal). Demek ki $\mathbb{Z}$, $\mathbb{Z}[i]$, $k[x]$ ve her DVR Dedekind bölgesidir.
- $\mathbb{Z}[\sqrt{-5}]$ bir Dedekind bölgesidir ve bir esas ideal bölgesi değildir. $\mathbb{Z}[x]$'in bir bölüm halkasıdır, dolayısıyla Noether halkasıdır. $-5 \equiv 3 \pmod 4$ olduğundan @prop:intx-quadratic gereğince tam kapalıdır. $\mathbb{Z}$ üzerinde tamdır, dolayısıyla @cor:intx-dimension gereğince boyutu $1$'dir.
- $\mathbb{Z}[\sqrt{-3}]$ ve $k[x^2, x^3]$, boyutu $1$ olan Noether halkalarıdır ve tam kapalı değildir. $k[x, y]$ Noether halkasıdır ve tam kapalıdır, boyutu en az $2$'dir. Üçünden hiçbiri Dedekind bölgesi değildir.
:::

::: proposition prop:dede-local (Dedekind bölgeleri yerel olarak DVR'dir)
$A$ bir Noether bölgesi olsun. O zaman $A$ ancak ve ancak $A$'nın sıfırdan farklı her $\mathfrak{p}$ asalı için $A_{\mathfrak{p}}$ bir ayrık değerleme halkası ise Dedekind bölgesidir.
:::

::: proof
$A$ bir Dedekind bölgesi ve $\mathfrak{p} \ne 0$ bir asal olsun. $A_{\mathfrak{p}}$ halkası bir yerel tamlık bölgesidir. @prop:lclz-noetherian gereğince Noether halkasıdır, @prop:intx-normal-local gereğince tam kapalıdır. @prop:lclz-height gereğince boyutu $\mathfrak{p}$'nin yüksekliğidir; $0 \subset \mathfrak{p}$ ve $\dim A \le 1$ olduğundan bu $1$'dir. Demek ki @thm:dede-dvr gereğince bir DVR'dir.

Tersine, böyle her $A_{\mathfrak{p}}$ bir DVR olsun. Bir cisim tanımı sağlar, bu yüzden $A$ cisim olmasın. Bir DVR'nin boyutu $1$'dir (@sec:dede-dvr). @prop:lclz-height gereğince $A$'nın sıfırdan farklı her asalının yüksekliği $1$'dir, dolayısıyla $\dim A = 1$ olur. Her $\mathfrak{m}$ maksimal ideali sıfırdan farklıdır, dolayısıyla $A_{\mathfrak{m}}$ bir DVR'dir ve tam kapalıdır. @prop:intx-normal-local gereğince $A$ tam kapalıdır.
:::

::: lean prop:dede-local
:::

Bir cisim için koşul boştur ve her iki taraf da geçerlidir. Kesirler cismi $K$ olan bir $A$ Dedekind bölgesi için sıfırdan farklı her $\mathfrak{p}$ asalı, $K$ üzerinde bir $v_{\mathfrak{p}}$ ayrık değerlemesi verir; bu, halkası $A_{\mathfrak{p}}$ olan değerlemedir (@fig:dede-local). $A = \mathbb{Z}$ için bu $v_p$'dir, $A = k[x]$ ve $\mathfrak{p} = (x - c)$ için ise $c$'deki sıfır olma mertebesidir. @sec:dede-opening kısmındaki üsler $v_P$, $v_Q$ ve $v_{Q'}$'dür. Bir $\alpha \in K$ elemanı ancak ve ancak sıfırdan farklı her $\mathfrak{p}$ asalı için $v_{\mathfrak{p}}(\alpha) \ge 0$ ise $A$ içindedir. Gerçekten, her $\mathfrak{m}$ maksimal ideali için $\alpha \in A_{\mathfrak{m}}$ olduğunu varsayalım. O zaman $\{s \in A : s\alpha \in A\}$ ideali hiçbir maksimal idealin içinde değildir, dolayısıyla $1$'i içerir.

::: figure fig:dede-local {fig=a7-dede-local width=0.95}
$\mathbb{Z}[\sqrt{-5}]$ Dedekind bölgesinin spektrumu. İçi dolu her nokta bir maksimal idealdir, içi boş nokta ise $0$ asalıdır. $P$, $Q$, $Q'$ ve $(\sqrt{-5})$ noktalarının üzerinde, değerlemesi ve bir yerel üreteçle birlikte yerel halka durur. $P$, $Q$ ve $Q'$'de yerel üreteç, halkanın kendisinde ideali üretmez.
:::

## Tam sayılar halkaları

Yeni Dedekind bölgeleri, eskilerinden sonlu cisim genişlemeleriyle elde edilir.

::: proposition prop:dede-closure (Bir Dedekind bölgesinin tam kapanışı)
$A$, kesirler cismi $K$ olan bir Dedekind bölgesi, $L/K$ sonlu bir ayrılabilir genişleme ve $B$, $A$'nın $L$ içindeki tam kapanışı olsun. O zaman $B$, kesirler cismi $L$ olan bir Dedekind bölgesidir ve $B$ sonlu üreteçli bir $A$-modülüdür.
:::

::: proof
@thm:intx-finite-closure gereğince $B$ sonlu üreteçli bir $A$-modülü ve bir Noether halkasıdır. @lem:intx-denominators gereğince her $y \in L$, $b \in B$ ve sıfırdan farklı bir $a \in A$ ile $b/a$ biçimindedir, dolayısıyla $L$, $B$'nin kesirler cismidir. $L$'nin $B$ üzerinde tam olan bir elemanı, @prop:intx-tower önermesinin 4. maddesi gereğince $A$ üzerinde tamdır, dolayısıyla $B$ içindedir. O hâlde $B$ tam kapalıdır. @cor:intx-dimension gereğince $\dim B = \dim A \le 1$ olur.
:::

::: lean prop:dede-closure
:::

$A = \mathbb{Z}$ için bu, Bölüm 5'in duyurduğunu ispatlar: her $L$ sayı cisminin $\mathcal{O}_L$ tam sayılar halkası bir Dedekind bölgesidir. $A = k[x]$ için birçok eğrinin koordinat halkasını verir (@exr:dede-hyperelliptic).

::: remark rem:dede-inseparable (Ayrılabilir olmayan genişlemeler)
İspat ayrılabilirliği yalnızca @thm:intx-finite-closure aracılığıyla kullanır. $A$ cisim olmamak üzere herhangi bir sonlu $L/K$ genişlemesi için, $L$'yi $K$ üzerinde üreten $b_1, \dots, b_n \in B$ seçin. $A' = A[b_1, \dots, b_n]$ halkası sonlu üreteçli bir $A$-modülüdür. Demek ki kesirler cismi $L$ olan, boyutu $1$ olan bir Noether bölgesidir ve $B$ onun tam kapanışıdır. İspatlamadığımız ve yalnızca bu notta kullandığımız Krull ve Akizuki teoremi gereğince, boyutu $1$ olan bir Noether bölgesinin tam kapanışı, boyutu $1$ olan bir Noether halkasıdır [@swansonhuneke2006, Teorem 4.9.2]. Demek ki $B$ bir Dedekind bölgesidir. Ayrılabilirlik olmadan $B$ sonlu üreteçli bir $A$-modülü olmayabilir.
:::

::: check chk:dede-dedekind
1. $\mathbb{Q}$, $\mathbb{Z}[1/6]$, $\mathbb{Z}[\sqrt 5]$, $\mathbb{Z}[\sqrt 6]$ ve $\mathbb{Z}[x]$'ten hangileri Dedekind bölgesidir?
2. $\mathbb{Z}[\sqrt{-5}]$ içinde $\mathfrak{p} = P$ için ve $\mathfrak{p} = (\sqrt{-5})$ için $v_{\mathfrak{p}}(10)$'u bulun.
3. $A$ bir Dedekind bölgesi ve $S \subset A$, $0 \notin S$ olan bir çarpımsal küme olsun. $S^{-1}A$ neden bir Dedekind bölgesidir?
:::
