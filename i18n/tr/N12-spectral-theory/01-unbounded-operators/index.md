---
title: "Sınırsız, kapalı ve kapatılabilir operatörler"
source: content/N12-spectral-theory/01-unbounded-operators/index.md
source_hash: "a763f739"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kuantum mekaniğinde bir doğru üzerindeki bir parçacığın $Q$ konumu ve $P$ momentumu $PQ - QP = -iI$ bağıntısını sağlar. Sınırlı operatörler bunu yapamaz. Yapabilselerdi her $n$ için $P Q^n - Q^n P = -in Q^{n-1}$ olurdu ve sol yanın normu en çok $2 \lVert P \rVert \lVert Q \rVert \lVert Q^{n-1} \rVert$'dir. Demek ki $n$, bütün $n$'ler için $2 \lVert P \rVert \lVert Q \rVert$'nin altında kalırdı (@fig:ubd-opening).

::: figure fig:ubd-opening {fig=n12-ubd-opening width=0.95}
Momentumun ve konumun ilk $m$ Hermite fonksiyonuna kesilmesiyle elde edilen $P_m$ ve $Q_m$, bir köşe dışında $P_m Q_m - Q_m P_m = -iI$ eşitliğini sağlar. Noktalar $m = 10$ ve $20$ için $\lVert P_m Q_m^n - Q_m^n P_m \rVert / \lVert Q_m^{n-1} \rVert$ değerlerini gösteriyor; bağıntı bunları $n$'ye eşit yapardı. Değerler, kesikli çizilen $2 \lVert P_m \rVert \lVert Q_m \rVert$'nin altında kalır: bu sınır $m = 10$ için $23.6$, $m = 20$ için $58.0$'dır.
:::

Çıkış yolu sınırlılıktan vazgeçmektir. Fiziğin operatörleri yoğun bir alt uzay üzerinde etki eder; bu alt uzay operatörün tanım kümesidir ve operatörün bir parçasıdır. Bu bölüm, tanım kümesi olan operatörlerin, kapalı ve kapatılabilir operatörlerin, öz tanım kümelerinin ve boş ya da $\mathbb{C}$'nin tamamı olabilen spektrumun dilini kurar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $PQ - QP = -iI$ denkleminin sınırlı operatörlerde çözümü olmadığını ispatlamak ve fiziğin operatörlerinin neden birer tanım kümesi bulunduğunu söylemek;
- bir operatörle, bir tanım kümesi ile bir doğrusal dönüşümden oluşan bir çift olarak çalışmak ve toplamların, çarpımların ve terslerin tanım kümelerini bulmak;
- bir operatörün kapalı ya da kapatılabilir olup olmadığına karar vermek ve kapanışını hesaplamak;
- bir alt uzayın öz tanım kümesi olduğunu göstermek; örneğin $C_c^\infty(\mathbb{R}^n)$, $H^2(\mathbb{R}^n)$ üzerindeki $-\Delta$ için böyledir;
- sınır koşullu türevlerin ve çarpma operatörlerinin spektrumunu ve rezolventini bulmak;
- fark matrislerinin özdeğerlerini ve rezolvent normlarını hesaplamak ve bunların operatör hakkında ne söyleyip ne söylemediğini belirtmek.

## Ön koşullar

N7'den kapalı operatörler (@def:omap-closed-operator), kapalı grafik teoremi ve sınırlı ters teoremi (@thm:omap-closed-graph, @thm:omap-bounded-inverse), Hellinger-Toeplitz teoremi (@thm:omap-hellinger-toeplitz) ve Volterra operatörü (@def:bop-volterra) gerekir. Sınırlı bir operatörün spektrumu (@def:sptr-spectrum, @def:sptr-parts, @def:sptr-approximate, @prop:sptr-resolvent-identity, @thm:sptr-closed-bounded) ve bir çarpmanın spektrumu (@def:bop-multiplication, @cor:gelf-multiplication) da gerekir. N6'dan $L^2$ ve yoğun sınıfları (@thm:lsp-riesz-fischer, @thm:lsp-dense), baskın yakınsaklık (@thm:mct-dominated) ve mutlak sürekli fonksiyonlar (@def:ldiff-absolutely-continuous, @thm:ldiff-ftc) gerekir. N8'den @prop:ftr-schwartz-dense, Plancherel teoremi (@thm:plch-plancherel), Sobolev uzayları (@def:tdis-sobolev, @prop:tdis-sobolev-integer) ve bir çarpan olarak $-\Delta$ (@prop:fpde-laplacian-multiplier) gerekir.

$\mathcal{H}$, $\langle x, y \rangle$ iç çarpımı $y$'ye göre doğrusal, $x$'e göre eşlenik doğrusal olan karmaşık bir Hilbert uzayıdır. $L^2$ üzerinde iç çarpım $\langle f, g \rangle = \int \overline{f} g$'dir.
