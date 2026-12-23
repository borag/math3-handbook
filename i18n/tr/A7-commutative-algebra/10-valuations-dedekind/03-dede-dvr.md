---
title: "Ayrık değerleme halkaları"
source: content/A7-commutative-algebra/10-valuations-dedekind/03-dede-dvr.md
source_hash: "e355e831"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Değer grubu $\mathbb{Z}$ olduğunda, değerleme halkasının bir elemanı, tersinir bir eleman çarpı belirli tek bir elemanın bir kuvvetidir. Bu kısım, boyutu $1$ olan bir yerel Noether bölgesi tam kapalı olduğunda her zaman böyle halkaların ortaya çıktığını gösterir.

::: definition def:dede-dvr (Ayrık değerleme halkası)
Bir $K$ cismi üzerindeki bir $v$ ayrık değerlemesinin $V = \{\alpha \in K : v(\alpha) \ge 0\}$ değerleme halkasına **ayrık değerleme halkası** (discrete valuation ring) ya da **DVR** denir.
:::

::: lean def:dede-dvr
:::

::: definition def:dede-uniformizer (Yerel üreteç)
$V$, ayrık değerlemesi $v$ olan bir DVR olsun. $v(\pi) = 1$ olan bir $\pi \in V$ elemanına $V$ için bir **yerel üreteç** (uniformizer) denir; İngilizcede ona “uniformizing parameter” da denir.
:::

::: lean def:dede-uniformizer
:::

@prop:dede-value-group önermesinin 3. maddesi gereğince $V$ halkası $v$'yi belirler, çünkü $\mathbb{Z}$ sıralı grubunun biricik otomorfizması birim dönüşümdür. Bir cisim DVR değildir. Değer grubu $0$ değil $\mathbb{Z}$'dir, dolayısıyla $v$, $-1$ değerini alır. Demek ki $V \ne K$'dir, oysa $K$, $V$'nin kesirler cismidir.

$\pi$ bir yerel üreteç ve $\alpha \in K^\times$, $v(\alpha) = n$ olsun. O zaman $v(\alpha\pi^{-n}) = 0$, dolayısıyla
$$ \alpha = u\pi^n \quad\text{burada } u \in V^\times \text{ ve } n = v(\alpha) , $$ {#eq:dede-unit-power}
olur ve $n$ ile $u$'yu $\alpha$ belirler. Özel olarak $(\pi)$ maksimal idealdir ve yerel üreteçler maksimal idealin üreteçleridir.

$I$, $V$'nin sıfırdan farklı bir ideali ve $n$, sıfırdan farklı elemanlarının en küçük değeri olsun. @eq:dede-unit-power gereğince $I$, $\pi^n$'yi içerir ve $I$'nın her elemanı $\pi^n$'nin bir katıdır. Demek ki $I = (\pi^n)$ olur. O hâlde bir DVR bir esas ideal bölgesidir. Noether halkasıdır, asalları $0$ ve $(\pi)$'dir ve boyutu $1$'dir.

::: example ex:dede-dvrs (Üç ayrık değerleme halkası)
- $\mathbb{Z}_{(p)}$, $\mathbb{Q}$ üzerindeki $v_p$'nin DVR'sidir ve $p$ bir yerel üreteçtir.
- $k[x]_{(x)}$, $k(x)$ üzerinde $0$'daki mertebenin DVR'sidir ve $x$ bir yerel üreteçtir. $c \in k$ için $k[x]_{(x - c)}$ halkası, $c$'deki mertebenin DVR'sidir.
- $k[[x]]$, yerel üreteci $x$ olan bir DVR'dir. Sıfırdan farklı bir seri, $u(0) \ne 0$ ile $x^nu$'dur ve $u$ tersinirdir (@exr:dede-power-series).
:::

Demek ki bir DVR'nin idealleri, @fig:dede-dvr içinde $k[[x]]$ için gösterildiği gibi, tek bir zincir oluşturur. Ana teoremin buna, bir değerlemenin değil, yalnızca maksimal idealin bir üretecinin verildiği bir halka için ihtiyacı vardır.

::: lemma lem:dede-powers (Esas bir maksimal ideal)
$A$, maksimal ideali $\pi \ne 0$ ile $\mathfrak{m} = (\pi)$ olan bir yerel Noether bölgesi olsun. O zaman sıfırdan farklı her $a \in A$, tersinir bir $u$ ve bir $n \ge 0$ tam sayısı için $u\pi^n$'dir ve her ikisini de $a$ belirler. $A$'nın sıfırdan farklı idealleri, $n \ge 0$ ile $(\pi^n) = \mathfrak{m}^n$ idealleridir ve bunların hepsi birbirinden farklıdır.
:::

::: proof
Önce bir $a \ne 0$'ın, $\mathfrak{m}^n$'lerden en az birinin içinde olmadığını gösteriyoruz. Her $n \ge 0$ için $b_n \in A$ ile $a = \pi^nb_n$ olduğunu varsayalım. O zaman $\pi^nb_n = \pi^{n+1}b_{n+1}$, dolayısıyla $b_n = \pi b_{n+1}$ olur. $(b_0) \subseteq (b_1) \subseteq \cdots$ artan zinciri durur, dolayısıyla bir $n$ ve $c \in A$ için $b_{n+1} = cb_n$ olur. O hâlde $b_{n+1} = c\pi b_{n+1}$ olur. $b_{n+1} \ne 0$ olduğundan $1 = c\pi$ buluruz; bu yanlıştır.

Şimdi $n$, $a \in \mathfrak{m}^n$ olan en büyük tam sayı olsun ve $a = u\pi^n$ yazın. O zaman $u \notin \mathfrak{m}$, dolayısıyla $u$ tersinirdir. $w$ tersinir ve $m \ge n$ olmak üzere $u\pi^n = w\pi^m$ ise $\pi^{m-n}$ tersinirdir, dolayısıyla $m = n$ ve $w = u$ olur.

Bir DVR için olduğu gibi, sıfırdan farklı bir ideal, $n$ sıfırdan farklı elemanlarının en küçük üssü olmak üzere $(\pi^n)$'dir. Bu idealler farklıdır, çünkü yalnızca $n \ge m$ için $\pi^n \in (\pi^m)$ olur.
:::

::: lean lem:dede-powers
:::

::: figure fig:dede-dvr {fig=a7-dede-dvr width=0.8}
$k[[x]]$'in idealleri. Tek bir $(1) \supset (x) \supset (x^2) \supset (x^3) \supset \cdots \supset 0$ zinciri oluştururlar ve ardışık kuvvetlerin her bölüm modülünün $k$ üzerindeki boyutu $1$'dir. Halkanın, noktaları çember içine alınarak gösterilen iki asalı vardır: $(x)$ maksimal ideali ve $0$.
:::

## Ana teorem

::: theorem thm:dede-dvr (Bir DVR'nin karakterizasyonları)
$A$, boyutu $1$ olan ve maksimal ideali $\mathfrak{m}$ olan bir yerel Noether bölgesi olsun. Aşağıdakiler denktir.

1. $A$ bir ayrık değerleme halkasıdır.
2. $A$ tam kapalıdır.
3. $\mathfrak{m}$ bir esas idealdir.
4. $A$'nın sıfırdan farklı her ideali, $n \ge 0$ ile bir $\mathfrak{m}^n$ kuvvetidir.
:::

::: proof
$\dim A = 1$ olduğundan $\mathfrak{m} \ne 0$'dır ve yalnızca $0$ ve $\mathfrak{m}$ asalları vardır. $K$ kesirler cismi olsun.

*1, 2'yi gerektirir.* Bir değerleme halkası @prop:dede-valuation-local gereğince tam kapalıdır.

*2, 3'ü gerektirir.* Plan, $\beta\mathfrak{m} = A$ olan bir $\beta \in K$ bulmaktır. Sıfırdan farklı bir $a \in \mathfrak{m}$ alın. $a$'yı içeren biricik asal $\mathfrak{m}$'dir, dolayısıyla $\operatorname{rad}((a)) = \mathfrak{m}$'dir ve bir $n \ge 1$ için $\mathfrak{m}^n \subseteq (a)$ olur (@prop:nart-radical-power). $n$'yi olabildiğince küçük alın. O zaman $b \notin (a)$ olan bir $b \in \mathfrak{m}^{n-1}$ vardır. $\beta = b/a$ koyun. O zaman $\beta \notin A$ ve, $b\mathfrak{m} \subseteq \mathfrak{m}^n \subseteq (a)$ olduğundan, $\beta\mathfrak{m} \subseteq A$ olur.

Demek ki $\beta\mathfrak{m}$, $A$'nın bir idealidir. $\beta\mathfrak{m} \subseteq \mathfrak{m}$ olduğunu varsayalım. O zaman $\mathfrak{m}$, $A[\beta]$ üzerinde bir modüldür. $A$ Noether halkası olduğundan $A$ üzerinde sonlu üreteçlidir. $K$ cisminin sıfırdan farklı bir alt kümesi olduğundan sadıktır. @thm:intx-integral-criteria gereğince $\beta$, $A$ üzerinde tamdır, dolayısıyla $\beta \in A$ olur; bu bir çelişkidir. O hâlde $\beta\mathfrak{m} = A$ olur. Demek ki $\beta \neq 0$ ve $\mathfrak{m} = \beta^{-1}A$ olur; bu ideal $\beta^{-1} \in \mathfrak{m}$ ile üretilir.

*3, 4'ü gerektirir.* Bu, @lem:dede-powers lemmasıdır.

*4, 1'i gerektirir.* $\mathfrak{m} = \mathfrak{m}^2$ ise Nakayama lemması gereğince (A6, @thm:jrad-nakayama) $\mathfrak{m} = 0$ olur; bu yanlıştır. $\pi \notin \mathfrak{m}^2$ olan bir $\pi \in \mathfrak{m}$ alın. 4. madde gereğince bir $n$ için $(\pi) = \mathfrak{m}^n$ olur. $\pi$ tersinir olmadığından $n \ge 1$'dir ve $n \ge 2$, $\pi$'nin seçimiyle dışlanır. Demek ki $\mathfrak{m} = (\pi)$ olur ve @lem:dede-powers uygulanır. $A$ içinde sıfırdan farklı $a = u\pi^n$ için $v(a) = n$ koyun. O zaman $v(ab) = v(a) + v(b)$ olur ve $a, b \in (\pi^n)$, $a + b \in (\pi^n)$ verir. Demek ki $v(a/b) = v(a) - v(b)$ iyi tanımlıdır ve $K$ üzerinde $v(\pi) = 1$ olan bir değerlemedir. $K$'nin, $u \in A^\times$ ve $n \in \mathbb{Z}$ ile bir $u\pi^n$ elemanı ancak ve ancak $n \ge 0$ ise $A$ içindedir. Gerçekten $n < 0$ ve $u\pi^n \in A$ ise $\pi^{-1} = u^{-1}\pi^{-n-1} \cdot u\pi^n \in A$ olur; $\pi$ tersinir olmadığından bu yanlıştır. Demek ki $A$, $v$'nin halkasıdır.
:::

::: lean thm:dede-dvr
:::

3'ten 1'e giden adımlar yalnızca $\mathfrak{m}$'nin esas olduğunu ve sıfır olmadığını kullanır. Bu yüzden cisim olmayan bir $V$ Noether değerleme halkası bir DVR'dir: maksimal ideali sonlu üreteçlidir, dolayısıyla @prop:dede-valuation-local gereğince esastır.

::: example ex:dede-cusp (Varsayımlar gereklidir)
- Sivri nokta. $R = k[x^2, x^3]$, $\mathfrak{n} = (x^2, x^3)$ ve $A = R_{\mathfrak{n}}$ olsun. $R \subset k[x]$ tam olduğundan bu, boyutu $1$ olan bir yerel Noether bölgesidir. DVR değildir: $x = x^3/x^2$, $A$ üzerinde tamdır ve $A$ içinde değildir. $f, s \in R$ ve $s(0) \ne 0$ ile $x = f/s$ ise $f = sx$ içinde $x$'in katsayısı sıfırdan farklıdır; oysa $R$'nin hiçbir elemanının böyle bir katsayısı yoktur. Maksimal idealin iki üretece ihtiyacı vardır, çünkü $\mathfrak{n}/\mathfrak{n}^2$'nin $k$ üzerindeki tabanı $x^2, x^3$'tür.
- Boyut $2$. $k[x, y]_{(x, y)}$ halkası Noether halkasıdır, yereldir ve tam kapalıdır, ama DVR değildir.
- Noether olmayan. @ex:dede-lex örneğindeki değerleme halkasının $(y)$ maksimal ideali esastır, ama halka DVR değildir.
:::

::: check chk:dede-dvr
1. $\mathbb{Z}_{(3)}$'ün hangi elemanları yerel üreteçtir: $3$, $6$, $18$, $3/2$, $12/5$?
2. $k[[x]]$ içinde $(x^2 + x^5, x^3) = (x^n)$ olan $n$'yi bulun.
3. Bir DVR'de $0$ neden maksimal idealin bir kuvveti değildir?
:::
