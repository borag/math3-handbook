---
title: "Lean'de şemalar ve yolun devamı"
source: content/G13-schemes/12-functor-of-points/09-fop-next.md
source_hash: "973531b5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Mathlib'de

Mathlib kütüphanesi [@mathlib2026] bir şemayı, Bölüm 3'teki gibi, yerel olarak bir halkanın spektrumu olan bir yerel halkalı uzay olarak tanımlar. $h_X$ funktörü `CategoryTheory.yoneda.obj X`'tir. Şemalar kategorisi üzerindeki *Zariski topolojisi*, örtü sayılan ailelerin bir listesidir: `AlgebraicGeometry.Scheme.zariskiTopology`. `subcanonical_zariskiTopology` adlı bir örnek (instance) @prop:fop-sheaf önermesidir, @thm:fop-representable ise `AlgebraicGeometry.Scheme.LocalRepresentability.isRepresentable`'dır. Bir grup şeması, $S$-şemaları kategorisinde bir `CategoryTheory.GrpObj` grup nesnesidir. Afin şemalar için bu bir Hopf cebiridir. Grassmann şemasının funktörü, alt uzayların yerinde bölüm modülleriyle, `Module.Grassmannian.functor` olarak oradadır. Dosya, onu bir şemanın temsil ettiğini söyleyen teoremi hâlâ yapılacak iş olarak listeler.

Matematikçiler çok daha yeni nesneleri de biçimselleştirdi. 2020'de Buzzard, Commelin ve Massot perfektoid uzayları Lean'de tanımladı [@buzzardcommelinmassot2020]. Aralık 2020'de Scholze, sıvı vektör uzayları üzerine bir teoremin biçimsel bir ispatını istedi [@scholze2022]. Commelin'in çevresindeki bir grup bunu 2022'de tamamladı [@leanliquid2022]. Bu *Liquid Tensor Experiment* yoğunlaşmış kümelere ihtiyaç duydu ve bunlar artık Mathlib'de `Condensed` olarak vardır.

## Dört yol

Buradan nereye gidebilirsiniz? @fig:fop-map dört cildi gösterir.

::: figure fig:fop-map {fig=g13-fop-map width=0.95}
Bu ciltten çıkan dört yol. Her kutu, yolun G13'ün neresinden başladığını söyler.
:::

*Şemaların Kohomolojisi (G14).* Bir $Z \subseteq X$ kapalı alt şeması için $\mathcal{O}_Z(n)$'nin bazı kesitleri, $X$ üzerindeki bir kesitin kısıtlaması değildir. Kohomoloji grupları neyin eksik olduğunu ölçer. Bu cildin yalnızca ifade ettiği teoremler, örneğin Hilbert polinomunun sabit olması, onlarla ispatlanır.

*Étale Kohomoloji (G19).* @def:fop-sheaf tanımındaki demet koşulu açık alt kümelerden oluşan örtüler kullanır. Örtü olarak étale dönüşümleri ya da sadık düz kuazi kompakt dönüşümleri alabiliriz. Bir şemanın funktörü bunlar için de bir demettir ve ana adım Bölüm 11'in inişidir. Bu daha ince topoloji, sonlu cisimler üzerindeki noktaları sayan kohomoloji grupları verir.

*Yığınlar ve Modül Uzayları (G23).* Cinsi $g$ olan eğrilerin bir ince modül uzayı yoktur. Bir yığın $T$'yi yalnızca bir kümeye değil, bir aileler kategorisine gönderir.

*Yoğunlaşmış Matematik (X6).* Burada test nesneleri halka değildir. Bunlar profinit kümelerdir, yani $p$-adik tam sayılar gibi, sonlu kümelerin limitleridir. Bir *yoğunlaşmış küme*, bunlar üzerinde, birlikte örten olan sonlu sayıda dönüşümden oluşan örtüler için bir demet olan bir funktördür. Demek ki bir $X$ topolojik uzayı $T \mapsto \{\text{sürekli dönüşümler } T \to X\}$ funktörü olur. Bütün fikirleri gördünüz: test nesneleri, örtüler, demetler ve Yoneda lemması.

::: check chk:fop-next
1. Bu bölümün hangi ifadesi Zariski topolojisinin “subcanonical” olduğunu, yani her $h_X$ funktörünün bir demet olduğunu söyler?
2. Mathlib'de Grassmann şemasının bir noktası bir bölüm modülüdür. Rankı $r$ olan bir $W$ direkt toplam terimine $A^n$'nin hangi bölüm modülü aittir ve bunun rankı nedir?
3. $T$, sonsuz sayıda noktası olan bir profinit küme olsun. Bir $T \to \mathbb{R}$ dönüşümü neden bir gerçek sayılar ailesinden daha fazlasıdır?
:::
