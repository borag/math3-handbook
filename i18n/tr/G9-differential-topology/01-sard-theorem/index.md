---
title: Sard teoremi
source: content/G9-differential-topology/01-sard-theorem/index.md
source_hash: "23d4048a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Türevi sıfır olan bir fonksiyon yükselebilir mi? Bir aralık üzerinde yükselemez. Ama türevin sıfır olduğu noktalar yalnızca, deliklerle dolu bir $A$ kümesinin noktaları olsun. @fig:msrd-opening içindeki fonksiyon $0$'dan $1$'e yükselir. Türevi süreklidir ve grafiğin altındaki $C$ kümesinin her noktasında $0$'dır. Fonksiyon $C$ üzerinde sayılamaz çoklukta değer alır.

::: figure fig:msrd-opening {fig=g9-msrd-opening width=0.95}
$C^1$ sınıfından bir $g$ fonksiyonu ve uzunluğu $0$ olan bir $C$ kümesi. $g'$ türevi $C$'nin her noktasında $0$'dır ve $g$, $C$'nin boşluklarında yükselir. $g$'nin $C$ üzerindeki değerleri, düşey eksen üzerindeki orta üçte birlik Cantor kümesi $K$'yi oluşturur.
:::

Böyle değerlerin kümesi ne kadar büyük olabilir? Doğru üzerinde bu kümenin uzunluğu $0$'dır. Düzlemde ise $C^1$ sınıfından öyle bir fonksiyon vardır ki türevi bir küme üzerinde $0$'dır ve fonksiyonun bu kümede aldığı değerler bütün bir aralık oluşturur. $C^2$ sınıfından bir fonksiyon bunu yapamaz.

G4, Sard teoremini pürüzsüz dönüşümler için ispatladı. Bu bölüm, teoremin gerektirdiği kesin türev sayısını bulur. Sonra pürüzsüz teoremi iki biçimde kullanır. Tanım kümesinin sınırı olduğunda, bir regüler değerin ters görüntüsü sınırı olan bir manifolddur. Ayrıca kompakt olsun ya da olmasın her manifold, bir Öklid uzayının kapalı bir alt kümesidir. Kitabın geri kalanı her iki sonucu da kullanır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir dönüşümün kritik noktalarını ve kritik değerlerini elle ve makineyle bulmak;
- $m$ boyuttan $n$ boyuta bir dönüşüm için Sard teoreminin kaç türev gerektirdiğini söylemek ve bunu ispatlamak;
- bir kümeyi, bu küme üzerinde sıfır olan bütün fonksiyonların her parça boyunca düz olacağı biçimde parçalara ayırmak;
- kritik değerleri bir aralık içeren, $C^1$ sınıfından bir fonksiyon kurmak;
- bir seviye kümesinin ya da bir alt düzey kümesinin ne zaman sınırı olan bir manifold olduğuna karar vermek;
- kompakt olmayan bir manifoldu $\mathbb{R}^{2n+1}$ içine kapalı bir küme olarak gömmek.

## Ön koşullar

G4'ten regüler değerlere ve seviye kümelerine (@def:sie-regular-value, @thm:sie-regular-level-set), sınırı olan manifoldlara (@def:smf-manifold-with-boundary) ve Bölüm 4'e ihtiyacınız vardır: sıfır ölçülü kümeler, pürüzsüz dönüşümler için [[sard-theorem|Sard teoremi]], [[bump-function|tümsek fonksiyonları]] ve [[exhaustion-function|tüketme fonksiyonları]]. N2'den $C^k$ sınıfından dönüşümler için ters fonksiyon teoremine ve kapalı fonksiyon teoremine ihtiyacınız vardır (@thm:inverse-function, @rem:inv-ck, @thm:implicit-function). Orta üçte birlik [[cantor-set|Cantor kümesi]] N3, Kısım 4.7'dedir. @sec:msrd-boundary ve @sec:msrd-whitney kısımlarını, @sec:msrd-small-sets ile @sec:msrd-sharp arası kısımları okumadan da okuyabilirsiniz.
