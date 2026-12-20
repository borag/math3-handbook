---
title: Doğrusallaştırma ve Hartman-Grobman teoremi
source: content/N10-dynamical-systems/02-hartman-grobman/index.md
source_hash: "32270c4d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Hénon, Lorenz denklemlerinin akışının yaptığını yapan ve bir bilgisayarda milyonlarca kez yinelenebilen bir düzlem dönüşümü istiyordu [@henon1976]. $H(x, y) = (1 - a x^2 + y, \, b x)$ dönüşümünü buldu. $a = 1.4$ ve $b = 0.3$ iken yörüngeleri, Bölüm 9 ve 10'un konusu olan garip, katlanmış bir küme doldurur. Ama iki sabit noktasının yakınında dönüşüm uysaldır. @fig:hgr-opening içinde, $H$'nin $p_+$ sabit noktasına yakın yörüngeleri ile türevi $DH(p_+)$'nin yörüngeleri aynı örüntüyü izler: birincisi eğriler boyunca, ikincisi doğrular boyunca. Doğrusal olmayan bir dönüşüm neden kendi doğrusal kısmını taklit etsin?

::: figure fig:hgr-opening {fig=n10-hgr-opening panels=2 width=1.0}
$H(x, y) = (1 - 1.4 x^2 + y, \, 0.3 x)$ Hénon dönüşümü, $-1.9237$ ve $0.1559$ özdeğerlerine sahip $p_+ = (0.6314, 0.1894)$ sabit noktasının yakınında. İki panel de $p_+$'ya göre çizilmiştir ve koordinat eksenleri bu noktadan geçer. (a) $H$'nin $p_+$ yakınındaki dört noktadan çıkan yörüngeleri ve $p_+$'nın kararlı ve kararsız eğrileri. (b) Doğrusal $DH(p_+)$ dönüşümünün aynı dört noktadan çıkan yörüngeleri ve özdoğruları. Her yörünge dik kararlı yönden gelir ve yatık kararsız yönden uzaklaşır. Kararsız özdeğer negatif olduğu için noktaları kararlı doğrunun iki yanında sırayla yer alır.
:::

Bu bölüm bu soruyu yanıtlar. Türevin modülü $1$ olan bir özdeğeri yoksa sabit nokta hiperboliktir ve Hartman-Grobman teoremi, böyle bir noktanın yakınında dönüşümün türeviyle topolojik olarak eşlenik olduğunu söyler. N4 teoremin akışlar için olan sürümünü verdi ve doğrusal olmayan sistemlerin faz portrelerini okumakta kullandı. Burada onu ispatlıyoruz: önce dönüşümler için, sonra birim zaman dönüşümü üzerinden akışlar için. İspat, eşlenikliği sınırlı fonksiyonlar uzayında bir büzülmenin sabit noktası olarak bulur ve aynı yineleme onu hesaplar. Sonra eşlenikliğin ne kadar pürüzsüz olabileceğini soruyoruz. Bu da özdeğerler arasındaki rezonanslara götürür. Son iki kısım, hiperbolik periyodik yörüngeleri Floquet çarpanları üzerinden ve eşlenikliği bir limit olarak veren Koenigs'in tek boyutlu durumunu ele alır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $\mathbb{R}^n$ üzerindeki bir doğrusal dönüşümü özdeğerlerinin modüllerine göre sınıflandırmak, $\mathbb{R}^n$'yi kararlı ve kararsız alt uzaylarına ayırmak ve uyarlanmış bir norm kurmak;
- bir dönüşümün sabit noktasının, bir akışın denge noktasının ya da bir periyodik yörüngenin hiperbolik olup olmadığına karar vermek ve bu üçünü birim zaman dönüşümü ile Poincaré dönüşümü üzerinden ilişkilendirmek;
- Hartman-Grobman teoremini dönüşümler için sınırlı fonksiyonlar üzerinde bir büzülmeyle ispatlamak ve eşlenikliği serisinden hesaplamak;
- akışlar için teoremi dönüşümler için olan sürümden türetmek;
- eşlenikliğin neden pürüzsüz olmak zorunda olmadığını açıklamak ve $C^2$ doğrusallaştırmayı engelleyen rezonansları bulmak;
- $\mathbb{R}^3$ içindeki bir periyodik yörüngenin Floquet çarpanlarını hesaplamak;
- doğrunun bir dönüşümünün çeken sabit noktası için Koenigs teoremini ispatlamak ve Koenigs fonksiyonunu hesaplamak.

## Ön koşullar

@sec:orb-systems kısmından ve Bölüm 1'in geri kalanından yörüngeleri, çeken sabit noktaları ve Poincaré dönüşümünü bilmeniz gerekir. N4'ten akışların doğrusallaştırmasını (@thm:lzn-hartman-grobman, @lem:lzn-adapted), Grönwall eşitsizliğini (@thm:dep-gronwall), monodromi matrisini (@def:lvar-monodromy) ve düzlemsel bir çevrimin çarpanını (@eq:pbt-multiplier) bilmeniz gerekir. A2'den genelleştirilmiş özuzayları (@def:jor-generalized-eigenspace) ve spektral yarıçapı (@thm:man-gelfand) bilmeniz gerekir. N3'ten büzülme dönüşümü teoremini (@thm:cmap-banach), sınırlı sürekli fonksiyonların Banach uzayını (@thm:nsp-ck-banach) ve ortalama değer eşitsizliğini (@thm:bder-mean-value) bilmeniz gerekir.
