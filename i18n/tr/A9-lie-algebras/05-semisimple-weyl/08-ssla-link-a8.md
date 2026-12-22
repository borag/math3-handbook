---
title: "Bağlantı: sonlu gruplar"
source: content/A9-lie-algebras/05-semisimple-weyl/08-ssla-link-a8.md
source_hash: "7b467648"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım bölümü A8, Sonlu Grupların Temsilleri ile bağlar. Bu cildin sonrasında hiçbir şey ona dayanmaz. Bir $G$ grubunun $V$ üzerindeki bir temsili, $G$'den $\operatorname{GL}(V)$'ye bir homomorfizmadır.

## Sonlu bir grup üzerinden ortalama alma {#sec:ssla-link-a8-finite link=A8}

A8'deki Maschke teoreminin biçimi @thm:ssla-weyl ile aynıdır. $G$ sonlu bir grup ve $V$, $G$'nin $\mathbb{C}$ üzerinde sonlu boyutlu bir temsili olsun. O zaman her $W$ değişmez alt uzayının değişmez bir tümleyeni vardır. İspat, $V$'nin $W$ üzerine herhangi bir $\pi$ doğrusal izdüşümüyle başlar ve şu ortalamayı alır:
$$ \bar\pi = \frac{1}{\lvert G \rvert} \sum_{g \in G} g\pi g^{-1} . $$ {#eq:ssla-average}
Her $g\pi g^{-1}$, $V$'yi $W$'nin içine götürür ve $W$ üzerinde birim dönüşümdür, dolayısıyla $\bar\pi$ de $W$ üzerine bir izdüşümdür. $u \in G$ için $g$, $G$'yi dolaşırken $ug$ elemanları da $G$'yi dolaşır, dolayısıyla $u\bar\pi u^{-1} = \bar\pi$'dir. Demek ki $\ker \bar\pi$ değişmez bir tümleyendir. Bu, @thm:ssla-weyl teoremindeki $V = W \oplus \ker \psi$ adımıdır, ama değişmez izdüşüm grup üzerinden bir toplamdan gelir (@fig:ssla-averaging).

::: figure fig:ssla-averaging {fig=a9-ssla-averaging width=0.95}
$W$'nin değişmez bir tümleyenine iki yol. Solda bir grup etki eder ve $g\pi g^{-1}$ izdüşümlerinin ortalaması değişmez bir izdüşümdür. Sağda yarı basit bir Lie cebiri etki eder ve Casimir elemanı üzerine kurulan lemma $\mathcal{V}$'de değişmez bir $\psi$ verir.
:::

## Kompakt bir grup üzerinden ortalama alma {#sec:ssla-link-a8-compact link=A8}

Bir Lie cebirinin, üzerinden ortalama alınacak sonlu bir grubu yoktur. Weyl'in 1925 tarihli ispatı onun yerine kompakt bir grup kullanır [@weyl1925]. Bunu $\mathfrak{sl}_2$ için betimliyor ve olguları ispatsız ifade ediyoruz. Bunlar [@hall2015] kaynağındadır.

$\operatorname{SU}(2)$ grubu, $\lvert a \rvert^2 + \lvert b \rvert^2 = 1$ olan $\begin{bmatrix} a & -\bar b \\ b & \bar a \end{bmatrix}$ matrislerinden oluşur. Demek ki $3$ boyutlu bir küredir; bu küre kompakttır ve sürekli bir fonksiyonun onun üzerindeki ortalaması değişmez bir integralle tanımlanır. Toplamın yerinde bu integral olmak üzere @eq:ssla-average formülü, $\operatorname{SU}(2)$'nin her sürekli temsili için değişmez bir tümleyen verir.

Gruptan Lie cebirine nasıl geçeriz? $\operatorname{SU}(2)$'nin Lie cebiri, izi $0$ olan çarpık Hermitsel matrislerin $\mathfrak{su}_2$ gerçek cebiridir. $\mathfrak{sl}_2(\mathbb{C})$'nin her matrisi, biricik $x, y \in \mathfrak{su}_2$ ile $x + iy$'dir, yani
$$ \mathfrak{sl}_2(\mathbb{C}) = \mathfrak{su}_2 \oplus i\,\mathfrak{su}_2 . $$ {#eq:ssla-su2}
Karmaşık bir $V$ modülü üzerinde karmaşık bir alt uzay, ancak ve ancak $\mathfrak{su}_2$ altında değişmez ise $\mathfrak{sl}_2(\mathbb{C})$ altında değişmezdir. $\operatorname{SU}(2)$ basit bağlantılı olduğundan $\mathfrak{su}_2$'nin sonlu boyutlu her modülü bu grubun, değişmez alt uzayları aynı olan bir temsilinden gelir. Demek ki kompakt grup için olan teorem, $\mathfrak{sl}_2(\mathbb{C})$ için olan teoremi verir.

$\mathfrak{sl}_2(\mathbb{C})$'den kompakt bir gruba bu geçiş Weyl'in üniter hilesidir. $\mathbb{C}$ üzerindeki her yarı basit cebir için işler, çünkü her birinin, $\mathfrak{su}_2$ gibi, kompakt bir gruba ait olan bir gerçek formu vardır. Bu olgunun ispatı, sonraki bölümlerin yapı teorisini gerektirir.

## İki ispat yan yana {#sec:ssla-link-a8-compare link=A8}

| | sonlu ya da kompakt grup | yarı basit Lie cebiri |
| --- | --- | --- |
| değişmez operatör | $g\pi g^{-1}$'lerin ortalaması | $\sum_i x_iy_i$ Casimir elemanı |
| neden değişmezdir | $g$, $G$'yi dolaşırken $ug$ de $G$'yi dolaşır | $\beta_V$ formu değişmezdir |
| $0$ olmaması gereken | cisimdeki $\lvert G \rvert$ | cisimdeki $\dim L$ |
| geçersiz olabileceği yer | $\lvert G \rvert$'yi bölen $p$ karakteristiği | $p$ karakteristiği |

Cebirsel ispat yalnızca izleri ve doğrusal denklemleri gerektirir. @exr:ssla-weyl-su2 alıştırmasında ortalama almayı $\mathfrak{sl}_2$ için yürütürsünüz.

::: check chk:ssla-link-a8
1. İki elemanlı grup, $e_1$ ve $e_2$'nin yerlerini değiştirerek $\mathbb{C}^2$ üzerinde etki etsin. $W = \mathbb{C}(e_1 + e_2)$ üzerine, çekirdeği $\mathbb{C}e_2$ olan izdüşümün ortalamasını alın.
2. $e$'yi, $x, y \in \mathfrak{su}_2$ olmak üzere $x + iy$ olarak yazın.
3. Karakteristik $p$'de, $p$ elemanlı bir grup için @eq:ssla-average nerede geçersizdir?
:::
