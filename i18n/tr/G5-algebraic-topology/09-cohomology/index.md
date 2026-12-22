---
title: "Kohomoloji ve evrensel katsayı teoremi"
source: content/G5-algebraic-topology/09-cohomology/index.md
source_hash: "f85dfa84"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir çizgenin her ayrıtına, sayıların toplamı her üçgenin çevresinde $0$ olacak biçimde bir sayı koyun. Her sayı, ayrıtının uçlarındaki iki değerin farkı mıdır? Bir disk üzerinde yanıt evettir. Bir dairesel halkada, delik yüzünden, yanıt hayır olabilir (@fig:coh-opening). Bir uzayın zincirleri üzerindeki böyle fonksiyonlar onun kohomoloji gruplarını verir; bu bölümün konusu bunlardır.

::: figure fig:coh-opening {fig=g5-coh-opening width=0.7}
$\mathcal{K}$ dairesel halkasının on iki ayrıtı üzerinde bir $f$ fonksiyonu. Her ayrıt küçük köşesinden büyük köşesine yönelir. Altı üçgenin her birinin çevresinde, okuna ters yönde geçilen her ayrıt için $-1$ işaretiyle, değerlerin toplamı $0$'dır. İçteki $3, 4, 5$ üçgeninin çevresinde toplam $-1$'dir.
:::

Kohomoloji, homolojiyle aynı zincirlerden, $\operatorname{Hom}(\cdot, G)$ funktörüyle kurulur. Evrensel katsayı teoremi $H^n(X; G)$'yi $\operatorname{Hom}(H_n(X), G)$ ve $\operatorname{Ext}(H_{n-1}(X), G)$'den hesaplar. Derecesi $1$ olan bir sınıf çembere giden bir dönüşümdür ve Bölüm 10 sınıfları çarparak bir halka oluşturur.

Kısım 9.1, 9.2 ve 9.3 kozincirleri, tensör çarpımını, $\operatorname{Ext}$'i ve $\operatorname{Tor}$'u kurar. Kısım 9.4 tekil kohomolojiyi tanımlar, Kısım 9.5 evrensel katsayı teoremlerini ispatlar ve Kısım 9.6 örnekler hesaplar. Kısım 9.7 çembere giden dönüşümleri sınıflandırır ve Kısım 9.8 bunu F6'ya bağlar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- devrik sınır matrislerinden kozincirleri, kosınırları ve simpleksel kohomolojiyi hesaplamak;
- sonlu üreteçli değişmeli grupların tensör çarpımlarını, $\operatorname{Hom}$, $\operatorname{Ext}$ ve $\operatorname{Tor}$ gruplarını hesaplamak;
- tekil kohomolojiyi tanımlamak ve onun uzun tam dizilerini, eksizyonu ve Mayer-Vietoris dizisini kullanmak;
- kohomoloji ve homoloji için evrensel katsayı teoremlerini ifade edip ispatlamak ve onları kullanarak katsayılar arasında geçiş yapmak;
- kürelerin, yüzeylerin, projektif uzayların ve mercek uzaylarının kohomolojisini elle ve Go paketi `cohomology` ile hesaplamak;
- bir CW kompleksinden çembere giden dönüşümleri, homotopi farkıyla, $H^1(X; \mathbb{Z})$ ile betimlemek.

## Ön koşullar

Bölüm 6'dan zincir komplekslerine ve tekil homolojiye (@def:shom-chain-complex, @prop:shom-prism, @thm:shom-hurewicz, @prop:shom-rp2) ihtiyacınız var. Bölüm 7'den uzun tam diziye, küçük zincirlere ve Mayer-Vietoris dizisine (@thm:exc-long-exact, @prop:exc-small-chains, @thm:exc-mayer-vietoris), Bölüm 8'den ise hücresel homolojiye (@thm:cell-cellular-singular) ihtiyacınız var. Bölüm 2, 3 ve 4'ten bir ilmeğin derecesine, maksimal ağaçlara ve yükseltme ölçütüne (@def:fgrp-loop-degree, @thm:svk-graph-free, @thm:covr-lifting-criterion) ihtiyacınız var. A2'den [[tensor-product|tensör çarpımına]] (@def:tp-tensor-product) ve [[zorns-lemma|Zorn lemmasına]] (@thm:fld-zorn) ihtiyacınız var. A3 ve A4'ten [[free-abelian-group|serbest Abel gruplarına]], yapı teoremine (@thm:fab-structure), [[split-exact-sequence|parçalanan tam dizilere]] (@thm:modh-split) ve Smith normal biçimine (@thm:snf-smith) ihtiyacınız var.
