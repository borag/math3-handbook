---
title: "Kutupsal koordinatlar ve kutupsal eğriler"
source: content/S24-precalculus/07-polar-curves/index.md
source_hash: "bb629577"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir uzun çalar plak dakikada $33\frac{1}{3}$ kez döner ve bir yüzü 20 dakika çalar. İğne, merkezden 146 mm uzaklıktaki oluktan başlar ve merkezden 60 mm uzaklıkta biter. Bu oluk hangi eğridir? Komşu turları birbirinden ne kadar uzaktır? Oluğu düzeltebilsek uzunluğu ne kadar olurdu?

@fig:plr-opening oluğu betimlemek için bir yol öneriyor. Oluğun noktalarını $x$ ve $y$ ile vermek kolay değildir, ama her nokta merkezden belli bir uzaklıkta ve belli bir yöndedir. Yön döndükçe uzaklık düzenli olarak değişir. Uzaklık ve yön, bir noktanın kutupsal koordinatlarıdır. Bu koordinatlarda oluğun denklemi $r = a\theta$ olur. Başka birçok eğrinin de kısa denklemleri vardır: merkezden geçen çemberler, kalpler, üç ya da sekiz yapraklı çiçekler ve gezegenlerin yörüngeleri. @sec:plr-curves kısmının sonunda plakla ilgili üç sorunun hepsini cevaplıyoruz. Turlar birbirinden yaklaşık 0.13 mm uzaktır ve oluğun uzunluğu yaklaşık 431 metredir.

::: figure fig:plr-opening {fig=s24-plr-opening width=0.45}
Sabit bir hızla içeri doğru ilerlerken $O$ merkezi çevresinde dönen bir oluk. Yalnızca beş tur çizilmiştir. $P$ noktası, $O$'ya uzaklığı $r$ ve $OP$ ışınının açısı $\theta$ ile verilir. $O$'dan çıkan her ışın üzerinde turlar eşit aralıklıdır.
:::

::: note {for=teachers}
@sec:plr-coordinates, dönüşümleri S23'teki argüman ile yapar. @sec:plr-negative-radius negatif yarıçapa izin verir ve bir noktanın, adlarından biri denklemi sağlıyorsa eğri üzerinde olduğu kuralını koyar. @sec:plr-roses bir gülün yapraklarını sayar ve alanlarını daire dilimi toplamlarından bulur. @sec:plr-conics bir koniğin odağını kutba yerleştirir. Sık yapılan hatalar, negatif bir yarıçapı $\theta$ doğrultusundaki ışın üzerine işaretlemek ve her bölgede $\theta = \arctan\frac{y}{x}$ almaktır.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. kutupsal ve Kartezyen koordinatlar arasında dönüşüm yapmak ve kutupsal koordinatlarla verilen iki nokta arasındaki uzaklığı bulmak;
2. bir noktanın negatif yarıçaplı olanlar dahil bütün kutupsal adlarını sıralamak ve bir noktanın bir kutupsal eğri üzerinde olup olmadığına karar vermek;
3. çember ve doğru denklemlerini kutupsal biçimde ve tersine yazmak, bir kutupsal eğriyi kutup çevresinde döndürmek;
4. sarmalları, kardiyoidleri, limaçonları ve gülleri bir tablodan ve simetrilerinden çizmek ve bir gülün yapraklarını saymak;
5. bir yaprağın alanını ince daire dilimlerinin toplamlarından hesaplamak;
6. odağı kutupta olan bir koniği $r = \frac{ep}{1 - e\cos\theta}$ biçiminde yazmak, türünü ve tepe noktalarını okumak ve yörüngelere uygulamak.

## Başlamadan önce

S12'den [[distance-formula|uzaklık formülü]] ile [[equation-of-circle|çemberin denklemi]] gerekir. S19'dan [[radian|radyan]], [[unit-circle|birim çember]], [[trigonometric-function|bir gerçek sayının sinüsü ve kosinüsü]], [[pythagorean-identity|Pisagor özdeşliği]], [[addition-formulas|toplam formülleri]], [[double-angle-formulas|iki kat açı formülleri]] ve [[law-of-cosines|kosinüs teoremi]] gerekir. Ayrıca belli bir uzaklıkta ve açıdaki bir noktanın koordinatlarına ilişkin @prop:uci-point ile bir daire diliminin alanına ilişkin @prop:rad-arc-sector gerekir. S23'ten bir karmaşık sayının [[modulus|modülü]], [[argument|argümanı]] ve [[polar-form|kutupsal biçimi]], iç çarpım testi @cor:dot-perpendicular ve kosinüs toplamlarına ilişkin @thm:moivre-cos-sum gerekir. Bu kitaptan @sec:pmc-motion kısmındaki [[parametric-curve|parametrik eğriler]] ile @exr:pmc-cardioid alıştırmasındaki kardiyoid, @sec:con-ellipse ve @sec:con-hyperbola kısımlarındaki elips ve hiperbol, @sec:fdx-eccentricity kısmındaki odak, doğrultman ve dış merkezlik gerekir.
