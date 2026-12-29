---
title: "Stein manifoldları ve Cartan'ın A ve B teoremleri"
source: content/N15-several-complex-variables/10-stein-manifolds/index.md
source_hash: "2d180669"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{C}^2$'deki $1 \le |x| \le 2$ kabuğunu alın ve @fig:stei-hopf içindeki gibi iç kürenin her $x$ noktasını dış kürenin $2x$ noktasına yapıştırın. Sonuç olan $X$'in kenarı yoktur ve her noktanın yakınında $\mathbb{C}^2$'nin bir açık kümesi gibi görünür. Demek ki son üç bölümün yerel teorisi onun üzerinde geçerlidir.

::: figure fig:stei-hopf {fig=n15-stei-hopf width=0.75}
$\mathbb{C}^2$'de bir kabuk, $z$ ve $w$'nin gerçek olduğu $(z, w)$ noktalarının düzleminde çizilmiş olarak. Oklar iç küreyi $x \mapsto 2x$ ile dış küreye götürür. Bu dönüşümün her yörüngesinin kabukta bir noktası ya da kenarlarında iki noktası vardır.
:::

$X$'in hangi holomorf fonksiyonları vardır? Yalnızca sabitler: $X$ kompakttır ve maksimum ilkesi bütün ötekileri yasaklar. Hiçbir global fonksiyon $X$'in iki noktasını ayırmaz ve hiçbir global fonksiyon bir noktada koordinat vermez. $X$ üzerinde yerel teori hiçbir zaman global olmaz.

$\mathbb{C}^2$'deki $\{zw = 1\}$ eğrisi öteki uç durumdur. $z$ ve $w$'ye göre bütün polinomlar onun üzerinde fonksiyonlardır. Üzerindeki her holomorf fonksiyonun $\mathbb{C}^2$'ye genişlediğini ve belli bir türden, her noktanın yakınında çözülebilen her problemin bütün eğri üzerinde çözülebildiğini göreceğiz.

Yerel çözümlerin bir global çözümde birleştirilebilmesi için bir manifoldun hangi özellikleri olmalıdır? Karl Stein koşullar verdi, Cartan ile Serre de bunlardan iki teorem ispatladı. A teoremi yeterince çok global kesit olduğunu söyler. B teoremi, birleştirmenin önündeki engelin, yani bir kohomoloji grubunun, $0$ olduğunu söyler. Bu bölümde ikisini de ispatlarız: önce $\mathbb{C}^m$'deki kutular üzerinde, sonra her Stein manifoldu üzerinde.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- birçok manifoldun Stein manifoldu olup olmadığına karar vermek;
- $\mathcal{O}$ demetinin kohomolojisini $\bar\partial$ ile ve bir açık örtü üzerinde Laurent serileriyle hesaplamak;
- tersinir bir holomorf matrisi, iki kutunun her biri için bir tane olmak üzere, iki çarpana ayırmak;
- A ve B teoremlerini önce kutular, sonra Stein manifoldları üzerinde ispatlamak;
- analitik bir kümeden fonksiyon genişletmek, ortak sıfırı olmayan fonksiyonlara bölmek ve ikinci Cousin problemini, topoloji izin verdiğinde, çözmek.

## Ön koşullar

Bölüm 1: @def:hsev-submanifold, @prop:hsev-dbar, @prop:hsev-equations, @thm:hsev-identity, @thm:hsev-inverse, @thm:hsev-maximum, @thm:hsev-poincare. Bölüm 2: @cor:hart-isolated, @cor:hart-polydisc, @thm:hart-laurent.

Bölüm 3: @def:dhol-hull, @prop:dhol-hull, @thm:dhol-cartan-thullen. Bölüm 4: @thm:plsh-holomorphy. Bölüm 5: @cor:dbar-local, @lem:dbar-weyl.

Bölüm 7: @thm:wprp-closure. Bölüm 8: @def:aset-analytic. Bölüm 9: @lem:ochr-near, @cor:ochr-calculus, @thm:ochr-cartan, @lem:ochr-quotient, @def:ochr-space.

A10, demetlerin kohomolojisi için: @thm:drvf-flasque, @thm:drvf-acyclic, @thm:drvf-mayer-vietoris, @thm:drvf-milnor, @thm:drvf-lim, @prop:drvf-mittag-leffler, @prop:drvf-closed, @prop:drvf-locally-zero, @prop:lexh-filtered, @thm:chcx-five, @cor:grss-leray-cover, @prop:grss-cech-h1. A6: @cor:jrad-lift-generators.

G4: @thm:pou-partition-exists, @lem:pou-compact-exhaustion, @thm:stk-stokes, @lem:drc-homotopy-formula.

Bir fonksiyon, $K$'yi içeren bir açık küme üzerinde holomorfsa $K$ kümesinin *yakınında* holomorftur. Bütün demetler değişmeli grup demetleridir. $H^q(X, \mathcal{F})$, $\mathcal{F}$ demetinin $X$ üzerindeki kohomolojisi, $\mathcal{O}$ ise $X$ üzerindeki holomorf fonksiyonların demetidir.

Programlar `examples/N15/cartan-lemma/` içindedir.
