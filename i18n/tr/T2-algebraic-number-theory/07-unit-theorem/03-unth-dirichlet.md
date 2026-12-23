---
title: "Dirichlet teoremi"
source: content/T2-algebraic-number-theory/07-unit-theorem/03-unth-dirichlet.md
source_hash: "16ea00e8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Birim kafesinin en çok $r$ bağımsız yönü vardır. Şimdi tam olarak $r$ yönü olduğunu gösteririz. Birimlere ihtiyacımız vardır ve elimizdeki biricik eleman kaynağı Minkowski teoremidir. Bu teorem birimleri değil, normu küçük tam sayıları verir. Birinciden ikinciye giden yol eski bir hünerdir: normu küçük olan yalnızca sonlu sayıda ideal vardır. Demek ki normu küçük olan sonsuz sayıda tam sayı arasından ikisi aynı ideali üretir ve bunların oranı bir birimdir.

## Uzun ve ince kutular

Bir $\sigma_k$ gömmesini sabit tutun. $\sigma_k$'de büyük, öteki her gömmede küçük olan bir birim ararız. Bu yüzden, @fig:unth-boxes içindeki gibi, $k$ yönünde uzun, öteki yönlerde ince ve hepsinin hacmi aynı olan kutular kullanırız.

::: figure fig:unth-boxes {fig=t2-unth-boxes width=0.85}
$K = \mathbb{Q}(\sqrt2)$ için alanları aynı olan kutular. Noktalar $\alpha \in \mathbb{Z}[\sqrt2]$ için $(\alpha, \alpha')$ noktalarıdır. Her kutu bir öncekinden daha ince ve daha uzundur ve her biri $0$'dan farklı bir kafes noktası içerir. Bu noktaların normları alanla sınırlıdır, dolayısıyla yalnızca sonlu sayıda ideal ortaya çıkar.
:::

::: lemma lem:unth-one-large (Tek bir gömmede büyük olan bir birim)
$r \geq 1$ ve $1 \leq k \leq r_1 + r_2$ olsun. $K$'nin şu koşulları sağlayan bir $\varepsilon$ birimi vardır:
$$ \lvert\sigma_i(\varepsilon)\rvert < 1 \quad \text{şunların hepsi için: } i \neq k , \qquad \lvert\sigma_k(\varepsilon)\rvert > 1 . $$
:::

::: proof
$C = (2/\pi)^{r_2}\sqrt{\lvert d_K \rvert}$ olsun. Önce şunu gösteririz: sıfırdan farklı her $\alpha \in \mathcal{O}_K$ için şu koşulları sağlayan, sıfırdan farklı bir $\beta \in \mathcal{O}_K$ vardır:
$$ \lvert\sigma_i(\beta)\rvert < \lvert\sigma_i(\alpha)\rvert \ \text{ şunların hepsi için: } i \neq k , \qquad \lvert\operatorname{N}(\beta)\rvert \leq C . $$ {#eq:unth-next}
$i \neq k$ için $c_i = \frac12\lvert\sigma_i(\alpha)\rvert$ koyun. Bu sayılar pozitiftir. $e_i$'ler @def:unth-log tanımındaki gibi olmak üzere, $\prod_i c_i^{e_i} = C$ olacak biçimde bir $c_k > 0$ seçin. @prop:geon-box gereğince, normu $1$ olan $\mathcal{O}_K$ ideali için, $\mathcal{O}_K$'de öyle bir $\beta \neq 0$ vardır ki bütün $i$'ler için $\lvert\sigma_i(\beta)\rvert \leq c_i$ olur. Demek ki $i \neq k$ için $\lvert\sigma_i(\beta)\rvert < \lvert\sigma_i(\alpha)\rvert$ ve $\lvert\operatorname{N}(\beta)\rvert = \prod_i\lvert\sigma_i(\beta)\rvert^{e_i} \leq C$ olur.

$\alpha_1 = 1$ ile başlayın ve bu adımı yineleyin. $\mathcal{O}_K$'nin sıfırdan farklı elemanlarının bir $\alpha_1, \alpha_2, \dots$ dizisini elde ederiz. $i \neq k$ olan her $\sigma_i$'deki mutlak değerleri azalır ve $\alpha_2, \alpha_3, \dots$'ün normlarının mutlak değerleri en çok $C$'dir. $(\alpha_j)$ idealinin normu $\lvert\operatorname{N}(\alpha_j)\rvert$'dir (@prop:idfn-norm-principal) ve yalnızca sonlu sayıda idealin normu en çok $C$'dir (@prop:idfn-finite). Demek ki bir $j < l$ için $(\alpha_j) = (\alpha_l)$ olur. O zaman $\varepsilon = \alpha_l/\alpha_j$ bir birimdir ve bütün $i \neq k$ için $\lvert\sigma_i(\varepsilon)\rvert < 1$'dir. $\prod_i\lvert\sigma_i(\varepsilon)\rvert^{e_i} = \lvert\operatorname{N}(\varepsilon)\rvert$ çarpımı $1$'dir. $r \geq 1$ olduğundan en az bir $i \neq k$ indisi vardır, dolayısıyla $\lvert\sigma_k(\varepsilon)\rvert > 1$ olur.
:::

::: lean lem:unth-one-large
:::

## Rank

Lemma, her $k$ için bir tane olmak üzere $r + 1$ birim verir. Bunların logaritmalarının matrisinde köşegen pozitif, öteki bütün elemanlar negatiftir. Bu işaret deseni yeter.

::: lemma lem:unth-dominant (Satır toplamları pozitif olan bir matris)
$A = (a_{ij})$, $i \neq j$ için $a_{ij} \leq 0$ ve her $i$ için $\sum_j a_{ij} > 0$ olan bir gerçek $m \times m$ matris olsun. O zaman $\det A \neq 0$ olur.
:::

::: proof
$x \neq 0$ ile $Ax = 0$ olduğunu varsayın. $x_i$, mutlak değeri en büyük olan bir koordinat olsun ve $x$'i ona bölün. O zaman $x_i = 1$ ve bütün $j$'ler için $x_j \leq 1$ olur. $j \neq i$ için $a_{ij}x_j \geq a_{ij}$ elde ederiz, dolayısıyla
$$ 0 = \sum_j a_{ij}x_j \geq \sum_j a_{ij} > 0 , $$
bu ise bir çelişkidir.
:::

::: lean lem:unth-dominant
:::

::: theorem thm:unth-dirichlet (Dirichlet birim teoremi)
$K$, imzası $(r_1, r_2)$ olan bir sayı cismi ve $r = r_1 + r_2 - 1$ olsun. O zaman $\Lambda_K = \operatorname{Log}_K(\mathcal{O}_K^{\times})$, $H$ gerçek vektör uzayının bir tabanıyla üretilir. Demek ki rankı $r$ olan bir serbest gruptur ve şu geçerlidir:
$$ \mathcal{O}_K^{\times} \cong \mu_K \times \mathbb{Z}^r . $$
:::

::: proof
@prop:unth-discrete gereğince, doğrusal bağımsız $v_i \in H$'ler ve $s \leq r$ ile $\Lambda_K = \mathbb{Z}v_1 + \dots + \mathbb{Z}v_s$ olur. $r = 0$ ise $s = 0$'dır ve ispatlanacak başka bir şey yoktur. $r \geq 1$ olsun. $k = 1, \dots, r$ için $\varepsilon_k$, @lem:unth-one-large lemmasındaki gibi bir birim olsun ve $A$, $k$ numaralı satırı $\operatorname{Log}_K(\varepsilon_k)$'nin ilk $r$ koordinatından oluşan $r \times r$ matris olsun. Köşegen dışındaki elemanları negatiftir. $r + 1$ koordinatın hepsinin toplamı $0$'dır, dolayısıyla ilk $r$ koordinatın toplamı sonuncunun ters işaretlisidir. Sonuncusu negatiftir, çünkü $k \neq r + 1$'dir. Demek ki $A$'nın her satırının toplamı pozitiftir ve @lem:unth-dominant gereğince $\det A \neq 0$ olur. Buradan $\Lambda_K$'nin $\operatorname{Log}_K(\varepsilon_1), \dots, \operatorname{Log}_K(\varepsilon_r)$ vektörleri doğrusal bağımsızdır. Bu, $s \geq r$ olduğunu gösterir. Demek ki $s = r$'dir ve $v_1, \dots, v_r$, $H$'nin bir tabanıdır.

İzomorfizma @eq:unth-form ile verilir: artık $\operatorname{Log}_K(\varepsilon_i) = v_i$ olmak üzere $\zeta\varepsilon_1^{k_1}\cdots\varepsilon_r^{k_r}$ birimi $(\zeta, k_1, \dots, k_r)$'ye gider.
:::

::: lean thm:unth-dirichlet
:::

Buna **Dirichlet birim teoremi** (Dirichlet's unit theorem) denir. $r$ sayısına $K$'nin *birim rankı* denir. Bu sayı imzaya bağlıdır ve cisim hakkındaki başka hiçbir şeye bağlı değildir. @fig:unth-table, derecesi en çok $4$ olan durumları listeler.

::: figure fig:unth-table {fig=t2-unth-table width=0.8}
Derecesi en çok $4$ olan her imza için $r = r_1 + r_2 - 1$ birim rankı; her biri için bir cisimle birlikte. Dolu bir nokta bir gerçek gömmeyi, bir çember ise bir karmaşık gömme çiftini gösterir. Rank, işaretlerin sayısından bir eksiktir.
:::

::: example ex:unth-ranks (Dört cisim)
1. Bir gerçek kuadratik cisim için $r = 1$'dir. $\mathbb{Q}(\sqrt2)$ için gördüğümüz gibi, birimleri tek bir $\varepsilon$ birimi için $\pm\varepsilon^k$'lerdir.
2. $\mathbb{Q}(\sqrt[3]2)$'nin imzası $(1, 1)$'dir, dolayısıyla yine $r = 1$ olur. Bütün birimler $\pm\varepsilon^k$'dir.
3. $f = x^3 + x^2 - 2x - 1$ polinomunun değerleri $f(-2) = -1$, $f(-1) = 1$, $f(0) = -1$ ve $f(2) = 7$'dir. Demek ki üç gerçek kökü vardır. $f(a) = 0$ olan $\mathbb{Q}(a)$ cisminin imzası $(3, 0)$'dır ve $r = 2$'dir.
4. Bölüm 3, $\theta$, $x^3 - 9x - 2$'nin bir kökü olmak üzere, normu $1$ olan $s - t\theta$ sayılarıyla karşılaştı (@eq:idfn-thue). Bu polinom $-3$'te negatif, $-1$'de pozitif, $0$'da negatif ve $4$'te pozitiftir. Demek ki üç gömmenin hepsi gerçektir ve $r = 2$'dir. Normu $1$ olan birimler, normu $1$ olan iki $\varepsilon_1, \varepsilon_2$ birimi için $\varepsilon_1^{k}\varepsilon_2^{l}$'dir. @eq:idfn-thue denklemini çözmek için, $\theta^2$'nin katsayısının $0$ olduğu $k, l$ üslerini bulmak gerekir. Bu daha zor bir problemdir ve bu teorem onu çözmez.
:::

İspat, hesap yapmak için iyi bir yol değildir. $(\alpha_j)$ ideallerinden ikisi eşit olana kadar ne kadar beklememiz gerektiğini söylemez ve $\varepsilon_k$'lerin $\mu_K$ modülünde birimleri üretmesi gerekmez. @sec:unth-finding kısmı buna geri döner.

::: check chk:unth-dirichlet
1. $\mathbb{Q}(\sqrt[4]2)$'nin, $\mathbb{Q}(\zeta_5)$'in ve derecesi $n$ olan tümüyle gerçek bir cismin birim rankını bulun.
2. $K = \mathbb{Q}(\sqrt{-5})$ için @lem:unth-one-large lemmasının ispatı nerede bozulur?
3. Köşegen dışındaki elemanları negatif, satır toplamları $0$ ve determinantı $0$ olan bir gerçek $2 \times 2$ matris verin. @lem:unth-dominant lemmasının ispatının hangi adımı bozulur?
:::
