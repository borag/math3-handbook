---
title: Fonksiyonlar
source: content/F1-proofs/05-functions/index.md
source_hash: "18bc0a70"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$-2$, $-1$, $0$, $1$ ve $2$ sayılarını alın ve her birinin karesini hesaplayın. $4$, $1$, $0$, $1$ ve $4$ elde edersiniz. Bu kural, ilk listedeki her sayıyı tek bir sayıya gönderir. İki sayı aynı yere gidebilir, çünkü $(-2)^2 = 2^2$. Hedefteki bazı sayılar ise, örneğin 2 ve 3, hiçbir şey almaz. @fig:arrow-diagram kuralı bir ok kümesi olarak çiziyor: soldaki her sayıdan bir ok çıkıyor.

::: figure fig:arrow-diagram {fig=f1-arrow-diagram width=0.5}
$A = \{-2, -1, 0, 1, 2\}$ kümesinden $B = \{0, 1, 2, 3, 4\}$ kümesine kare alma kuralı. $A$'nın her elemanından tek bir ok çıkar. $B$'nin işaretli elemanları, yani 0, 1 ve 4, kuralın aldığı değerlerdir.
:::

Bu türden bir kural bir fonksiyondur. Okulda fonksiyonlarla, $f(x) = 2x + 1$ gibi formüller ve düzlemdeki grafikler olarak tanışmıştınız. Bu bölümde fonksiyon, her girdi için bir çıktı veren herhangi bir kuraldır. Girdiler ve çıktılar sayılar, noktalar, kümeler, kelimeler ya da başka nesneler olabilir. Fonksiyonları Bölüm 4'teki kümelerle tanımlarız. Böylece bir fonksiyon hakkındaki her ifade, ispatlayabileceğiniz bir küme ifadesine dönüşür. Sonra bir fonksiyon hakkında üç soru sorarız. Farklı girdiler her zaman farklı çıktılar verir mi? Her olası çıktı ortaya çıkar mı? Kuralı tersine işletebilir miyiz? Cevaplar bire bir, örten ve bire bir örten fonksiyonlara ve ters fonksiyonlara götürür. Bu fikirler sonraki her bölümde geri döner: Bölüm 10 sonsuz kümeleri saymak için bire bir örten fonksiyonları kullanır, doğrusal cebir ise toplamayı koruyan fonksiyonları inceler. Son kısım, Lean'in fonksiyonları nasıl yazdığını ve onlarla ilgili bir ispatı nasıl kontrol ettiğini gösterir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- verilen bir tanım kümesi ve değer kümesiyle bir kuralın fonksiyon olup olmadığını söylemek ve onu bir ok diyagramı ya da grafik olarak çizmek;
- bir fonksiyon altında bir kümenin görüntüsünü ve bir kümenin ters görüntüsünü hesaplamak;
- iki fonksiyonun bileşkesini almak ve $g \circ f$ ile $f \circ g$ ifadelerinin neden çoğunlukla farklı olduğunu açıklamak;
- bir fonksiyonun bire bir, örten ya da bire bir örten olduğunu ispatlamak ve bunu bir karşı örnekle çürütmek;
- bir fonksiyonun ancak ve ancak bire bir örten ise tersinin olduğunu ispatlamak ve tersi bulmak;
- sol tersleri sağ terslerden ayırmak ve bunları bire bir ve örten fonksiyonlarla ilişkilendirmek;
- bir diziyi ve bir indisli aileyi fonksiyon olarak okumak ve iki sonlu küme arasındaki fonksiyonları saymak;
- fonksiyonlarla ilgili kısa bir Lean ispatını okumak.

## Ön koşullar

Bölüm 4'teki kümelere ihtiyacınız var: elemanlar ve alt kümeler (@def:subset), iki kümenin eşitliğinin iki kapsamayla ispatı (@prop:extensionality), birleşimler, kesişimler ve tümleyenler, indisli aileler (@def:indexed-union) ve Kartezyen çarpımlar (@def:cartesian-product). Bölüm 1 ile 3'ten “her” ve “vardır” mantığına, doğrudan ispatlara, çelişkiyle ispatlara ve karşı örneklere ihtiyacınız var. Okuldan ise $2x + 1$, $x^2$ ve $\sqrt{x}$ gibi fonksiyon formüllerini ve bunların grafiklerini bilmeniz gerekir.
