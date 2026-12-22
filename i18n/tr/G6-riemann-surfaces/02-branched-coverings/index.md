---
title: "Dallanmış örtüler ve Riemann-Hurwitz formülü"
source: content/G6-riemann-surfaces/02-branched-coverings/index.md
source_hash: "acc5df62"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Riemann yüzeylerinin sabit olmayan bir holomorf dönüşümü, @thm:rsurf-local-normal-form yerel normal biçimi gereğince, her noktanın yakınında bir $k \ge 1$ için $z \mapsto z^k$'ye benzer. $k = 1$ olan yerde dönüşüm yerel bir homeomorfizmadır. $k \ge 2$ olan yerde, küçük bir delinmiş diskin üzerindeki $k$ yaprak tek bir noktada birleşir (@fig:brc-opening). Kompakt bir yüzeyde $k \ge 2$ olan noktalar sonlu sayıdadır, bu yüzden dönüşüm, sonlu sayıda noktanın dışında bir örtü dönüşümüdür. Bu bölüm, G5'in örtü uzaylarını böyle dönüşümlere uygular. Ana sonuç olan Riemann-Hurwitz formülü, bir yüzeyin cinsini, onun daha basit bir yüzey üzerine giden bir dönüşümünden hesaplar.

::: figure fig:brc-opening {fig=g6-brc-opening width=0.62}
$0$ yakınında $z \mapsto z^3$ dönüşümü. Solda $|z| < 1$ diski, açısı $2 \pi / 3$ olan üç dilime kesilmiştir; sağda her dilim, bir ışın çıkarılmış $|w| < 1$ diskinin tamamı üzerine gönderilir. Bir $w \ne 0$ noktasının, her dilimde bir tane olmak üzere üç ters görüntüsü vardır ve bunlar $w = 0$ olunca $0$'da buluşur. $w = 0$'ın çevresindeki küçük bir ilmek, her ters görüntüyü bir sonrakine taşıyan yaylara yükselir.
:::

Kısım 2.1-2.3 bir dönüşümün derecesini ve monodromisini kurar. Kısım 2.4 formülü ispatlar ve hipereliptik yüzeylere uygular. Kısım 2.5 cebirsel bir fonksiyonun yüzeyini kurar ve pürüzsüz bir düzlem eğrisinin cinsini bulur; Kısım 2.6 verilmiş bir monodromiden bir yüzey kurar. Kısım 2.7 bir yüzeyi sonlu bir gruba böler, Kısım 2.8 ise bölümü F6'ya bağlar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- holomorf bir dönüşümün katlılıklarını ve derecesini hesaplamak;
- dallanmış bir örtüyü, dal noktalarının çevresindeki monodromi permütasyonlarıyla, elle ve Go paketi `monodromy` ile betimlemek;
- Riemann-Hurwitz formülünü ispatlamak ve onu $y^2 = h(x)$'in, Fermat eğrilerinin ve her pürüzsüz düzlem eğrisinin cinsini hesaplamak için kullanmak;
- cebirsel bir fonksiyonun kompakt Riemann yüzeyini ve monodromisi verilmiş, $\mathbb{P}^1$'in dallanmış bir örtüsünü kurmak;
- bir yüzeyi otomorfizmaların sonlu bir grubuna bölmek ve cinsi $g \ge 2$ olan bir yüzeyin en çok $84(g - 1)$ otomorfizması olduğunu ispatlamak.

## Ön koşullar

Bölüm 1'den Riemann yüzeylerine (@def:rsurf-riemann-surface), holomorf dönüşümlere (@def:rsurf-holomorphic-map, @thm:rsurf-local-normal-form), ana örnek yüzeylere (@thm:rsurf-projective-curve) ve cinse (@def:rsurf-genus) ihtiyacınız var. G5'ten örtü uzaylarına ihtiyacınız var: yükseltme (@thm:covr-homotopy-lifting, @cor:covr-path-lifting, @cor:covr-simply-connected-lift), bir lif üzerindeki etki ve yaprakların permütasyonları (@lem:covr-sheets-constant, @cor:covr-permutations) ve sınıflandırma (@thm:covr-classification). G5'ten ayrıca bir CW kompleksinin ve bir örtünün Euler karakteristiğine (@thm:cell-euler-invariance, @prop:cell-covering-euler), G4'ten de pürüzsüz bir yüzeyin üçgenlenmesine (@thm:pou-triangulation) ihtiyacınız var. N5'ten holomorf bir fonksiyonun yerel biçimine (@thm:argp-local-form), $\wp$ fonksiyonuna (@def:ell-wp, @prop:ell-distinct-roots) ve analitik devama (@def:gz-continuation-path, @thm:gz-monodromy) ihtiyacınız var. G1'den yörünge uzayına (@def:spq-orbit-space) ihtiyacınız var.
