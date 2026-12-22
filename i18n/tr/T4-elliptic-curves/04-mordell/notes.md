---
title: Notlar
source: content/T4-elliptic-curves/04-mordell/notes.md
source_hash: "3c99eaa0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Poincaré 1901'de, bir kübiğin kirişler ve teğetler yoluyla bütün öteki noktaları veren rasyonel noktalarının en az sayısını sordu [@poincare1901]. Bu sayının sonlu olup olmadığını bilmiyordu.

Mordell 1922'de bu sayının sonlu olduğunu ispatladı [@mordell1922]. İspatı, noktaları yarıya bölen bir inişi, sayıların büyüklüğü üzerine bir sınırla birleştirir. Bu, @sec:mord-descent kısmındaki iniş teoremidir. Mordell ayrıca cinsi en az 2 olan bir eğrinin yalnızca sonlu sayıda rasyonel noktası olduğu sanısını ortaya attı. Bunu 1983'te Faltings ispatladı.

Weil'in 1929 tarihli tezi teoremi sayı cisimlerine ve herhangi bir cinsteki eğrilerin Jacobi varyetelerine genişletti [@weil1929]. Néron, kanonik yüksekliği değişmeli varyeteler üzerinde, her mutlak değer için bir tane olmak üzere yerel terimlerin toplamı olarak kurdu [@neron1965]. Tate, $h(2^nP)/4^n$ limitiyle daha kısa bir kurulum buldu. Bu kurulum @sec:mord-canonical kısmında kullanılır. Silverman ve Tate, mertebesi 2 olan rasyonel bir noktası bulunan eğriler için ispatın tamamını bu bölümün düzeyinde verir [@silvermantate2015, Bölüm 3].

## Buradan nereye

Bölüm 5, @sec:mord-weak kısmını, adayları eleyen yerel testlerle rankları hesaplayan bir yönteme dönüştürür. Bölüm 9, @prop:mord-two-isogeny önermesindeki 2-izojeniyi izojeniler ve dual izojeniler teorisi içine yerleştirir. Kanonik yükseklik ve regülatör, Birch ve Swinnerton-Dyer sanısında yeniden karşımıza çıkar.

## Başka kitaplar

[@silvermantate2015, Bölüm 3], Mordell teoremini aynı iniş ve aynı 2-izojeniyle ispatlar. [@silverman2009, Bölüm VIII], sayı cisimleri üzerinde zayıf Mordell-Weil teoremini (Kısım VIII.1), Mordell-Weil teoremini (Kısım VIII.6) ve kanonik yüksekliğin özelliklerini (Kısım VIII.9) ispatlar.

Mathlib'de [@mathlib2026], `AddCommGroup.fg_of_descent` ve `AddCommGroup.fg_of_descent'`, @thm:mord-descent teoreminin sürümleridir. Bir noktanın naif yüksekliği `WeierstrassCurve.Affine.Point.naiveHeight` ile, onun sonluluk özelliği `WeierstrassCurve.Affine.finite_naiveHeight_le` ile verilir. `WeierstrassCurve.Affine.approx_parallelogram_law` ise @prop:mord-canonical-quadratic önermesinin (d) maddesinde kullanılan yaklaşık paralelkenar kuralıdır.

## Bağlantılar

A3, Bölüm 8, sonlu üreteçli değişmeli grupların yapısını verir (@thm:fab-structure). Bu yapı, Mordell teoremini @eq:mord-structure eşitliğine dönüştürür. A5, Bölüm 8, $x^n - a$ polinomunun bir kökünün Galois grubu altında bir birim kök kadar değiştiğini gösterir (@thm:kumm-pure). Bu, @lem:mord-kernel için model olur. T1, Bölüm 9, iniş ilkesini ifade eder (@prop:dio-descent): çözümler üzerinde azalan bir yükseklik, çözüm kümesinin boş olmasını gerektirir. @thm:mord-descent teoremi ise sonlu bir üreteç kümesine ulaşmak için azalan bir yükseklik kullanır.
