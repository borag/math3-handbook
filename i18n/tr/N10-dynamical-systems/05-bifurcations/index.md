---
title: Denge noktalarının ve periyodik yörüngelerin çatallanmaları
source: content/N10-dynamical-systems/05-bifurcations/index.md
source_hash: "392f9624"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 4, hiperbolik bir sabit noktanın dönüşümün her küçük değişiminden sağ çıktığını gösterdi. Yine de bir $f_\mu$ dönüşüm ailesinde $\mu$ parametresi bir sabit noktayı hiperbolik olmaktan çıktığı bir yere taşıyabilir ve orada portre değişebilir. Düzlemdeki bir dönüşümün sabit noktası için hiperbolik dönüşümlerden çıkmanın üç yolu vardır. Gerçek bir çarpan $1$'e ulaşır, gerçek bir çarpan $-1$'e ulaşır ya da bir çift karmaşık çarpan birim çembere ulaşır. Bir akışın denge noktası için bir özdeğer $0$'a ulaşır ya da bir çift özdeğer sanal eksene ulaşır. Ortaya çıkan çatallanma diyagramlarından dördü @fig:bif-opening içindeki resimdedir.

::: figure fig:bif-opening {fig=n10-bif-opening panels=4 width=1.0}
Parametre $\mu$ yatay, durum $x$ dikey eksende olmak üzere dört çatallanma diyagramı; çeken kollar düz (vurgu rengi), iten kollar kesik çizgilidir. (a) $x' = \mu - x^2$ denkleminin katlanması. (b) $x' = \mu x - x^2$ denkleminin transkritik çatallanması. (c) $x' = \mu x - x^3$ denkleminin dirgeni. (d) $x \mapsto \mu x(1 - x)$ lojistik dönüşümünün $\mu = 3$'teki flipi: $1 - 1/\mu$ sabit noktası ve yeni $2$-çevrimin iki noktası.
:::

Bu çatallanmaların her birinin kritik noktadaki birkaç türev cinsinden bir testi ve bir model ailesi vardır: testi geçen her aile, o noktanın yakınında bu model aileye denktir. Bu bölüm testleri ispatlar. Bölüm tek gerçek değişkenli çatallanmalarla başlar: bir çarpanın $1$'den geçtiği katlanma ve transkritik çatallanma. Sonra bir değişken değişimi, önemi olmayan Taylor terimlerini kaldırır ve geriye kalan normal biçimdir. Normal biçimde N4'teki Hopf çatallanmasının kısa bir ispatı vardır ve bu ispattaki bir işaret, periyodik yörüngenin kritik parametrenin hangi yanında olduğunu belirler. $-1$ çarpanındaki flip periyodu ikiye katlar; lojistik dönüşümün ilk flipi ispatlanır. Birim çember üzerindeki bir çift karmaşık çarpan bir değişmez çember verir: Neimark-Sacker çatallanması. Son kısım sabit noktanın komşuluğundan ayrılır: periyodik yörüngeler bir homoklinik halkada ya da bir değişmez çember üzerinde de doğabilir ya da yok olabilir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir noktadaki türevlere bakarak ailenin orada katlanma, transkritik, flip ya da Hopf çatallanması geçirip geçirmediğine ve yeni noktaların ya da yörüngelerin hangi yanda bulunduğuna karar vermek;
- dönüşümler için eyer-düğüm teoremini ve flip teoremini ispatlamak, yeni sabit noktaların ve çevrimlerin çarpanlarını hesaplamak;
- bir değişken değişimiyle Taylor açılımının rezonant olmayan terimlerini kaldırmak ve çatallanmaların normal biçimlerini adlandırmak;
- düzlemsel bir sistemin birinci Lyapunov katsayısını elle ve @alg:bif-lyapunov-coefficient ile hesaplamak, bir Hopf çatallanmasının periyodik yörüngesinin büyüklüğünü ve kararlılığını öngörmek;
- @alg:bif-continuation ile bir sabit nokta dalını izlemek, katlanmalarını ve flip noktalarını bulmak;
- bir Neimark-Sacker çatallanmasını ve bir homoklinik halkadaki ve bir değişmez çember üzerindeki global çatallanmaları tanımak.

## Ön koşullar

N4'ten faz doğrusunun çatallanmalarını (@def:foe-bifurcation, @prop:foe-saddle-node, @eq:foe-pitchfork) ve orada verilen Hopf çatallanması teoremini (@thm:lzn-hopf) bilmeniz gerekir. Bölüm 1'den çevrimlerin çarpanlarını (@prop:orb-cycle-derivative) ve Poincaré dönüşümünü (@thm:orb-poincare-map) bilmeniz gerekir. Bölüm 2'den hiperbolik sabit noktaları (@def:hgr-hyperbolic-fixed-point), rezonansları (@def:hgr-resonance) ve Hartman-Grobman teoremini (@thm:hgr-hartman-grobman) bilmeniz gerekir. Bölüm 3'ten merkez manifoldu (@thm:stm-center-manifold), Bölüm 4'ten hiperbolik sabit noktaların kalıcılığını (@thm:sst-persistence) bilmeniz gerekir. N3'ten kapalı fonksiyon teoremini (@thm:bder-implicit-function) bilmeniz gerekir.
