---
title: Notlar
source: content/N6-measure/03-lebesgue-measure/notes.md
source_hash: "5370c816"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Camille Jordan, 1892'de düzlemdeki sınırlı bir kümeyi, sonlu sayıda kareden oluşan iç ve dış toplamlarla ölçtü [@jordan1892]. Bu, N2'nin içeriğidir ve @prop:omeas-jordan, Lebesgue ölçüsünün bununla uyuştuğunu gösterir. Sonlu örtüler rasyonel sayıları ölçemez. Henry Smith de, içinde hiç aralık bulunmadığı hâlde toplam uzunluğu küçük sonlu örtülerle örtülemeyen kapalı kümeler bulmuştu [@smith1875]. Georg Cantor'un 1883 tarihli kümesi [@cantor1883], ölçüsü $0$ olan ama sayılabilir olmayan bir kümenin standart örneği oldu.

Émile Borel, 1898 tarihli derslerinde sayılabilir örtülere geçti [@borel1898]. Aralıklardan sayılabilir birleşimler ve tümleyenler yoluyla elde edilen kümelere, yani Borel kümelerine bir ölçü verdi ve bu ölçünün sayılabilir toplamsal olmasını istedi. Böyle bir ölçünün var olduğunu ispatlamadı. Bunu Henri Lebesgue, 1902 tarihli tezinde yaptı [@lebesgue1902]. @def:omeas-lebesgue-outer ile verilen dış ölçüyü ve bir iç ölçüyü tanımladı. İkisi uyuştuğunda sınırlı bir kümeye ölçülebilir dedi. Bu, @eq:omeas-lebesgue-original ile verilen koşuldur. Giuseppe Vitali, 1905'te bazı kümelerin bunu sağlamadığını gösterdi [@vitali1905].

Thomas Joannes Stieltjes, 1894'te sürekli kesirler üzerine bir makalede artan bir fonksiyona göre integrali ortaya koydu ve fonksiyonu bir doğru üzerindeki kütle dağılımı olarak okudu [@stieltjes1894]. Johann Radon, 1913'te böyle kütle dağılımlarının $\mathbb{R}^n$'nin Borel kümeleri üzerinde verdiği ölçüleri ve bunlara göre integrali kurdu [@radon1913]. @sec:omeas-stieltjes içindeki $\mu_F$ ölçüleri, bugün Radon ölçüsü denen ölçülerin örnekleridir.

Constantin Carathéodory, 1914'te dış ölçünün aksiyomlarını ve @def:omeas-caratheodory ile verilen testi ortaya koydu [@caratheodory1914]. İç ölçünün bulunmadığı uzayda eğrilerin uzunluğunu istiyordu ve @exr:omeas-caratheodory-linear ile verilen doğrusal ölçüyü kurdu. 1918 tarihli kitabı [@caratheodory1918] ölçüyü ve integrali bu testten geliştirir ve bu bölümün sırasını belirledi: önce dış ölçü, sonra ölçülebilir kümeler.

## Buradan nereye

Bölüm 4 ölçülebilir fonksiyonları inceler, Bölüm 5 ise onları herhangi bir ölçüye göre integre eder. Böylece $m$'ye ve $\mu_F$'ye göre integral aynı anda gelir. Bir ölçünün yoğunluğu, @fig:omeas-stieltjes içindeki $F$'de olduğu gibi, Bölüm 9 ve 10'daki Radon-Nikodym türevi olur. Bu bölümler ayrıca bir $\mu_F$ ölçüsünü atomlarına, yoğunluklu kısmına ve Cantor ölçüsüne benzeyen kısmına ayırır. Bölüm 7 çarpım ölçülerini kurar ve $m_n$'nin $m$'nin $n$ kopyasının çarpımı olduğunu gösterir. Bölüm 11 ise doğrusal bir $T$ dönüşümünün Lebesgue ölçüsünü $|\det T|$ ile çarptığını ispatlar. Bölüm 13, Carathéodory testini @exr:omeas-caratheodory-linear içindeki örtülere çapın kuvvetleriyle uygular ve bu, Hausdorff ölçülerini verir. Olasılıkta @sec:omeas-link-p1, P1'e ve sonraki olasılık ciltlerine düzgün dağılımlarını ve doğru üzerindeki dağılımlarını verir.

## Başka kitaplar

[@folland1999, Bölüm 1] bu bölümün sırasını izler. Dış ölçülerden ve Carathéodory testinden ön ölçülere, bunların genişletilmesine ve Lebesgue-Stieltjes ölçülerine gider. [@steinshakarchi2005, Bölüm 1] $\mathbb{R}^n$ üzerindeki Lebesgue ölçüsünü doğrudan küplerin dış ölçüsünden kurar. [@steinshakarchi2005, Bölüm 6] soyut Carathéodory testini, metrik dış ölçüleri ve genişletme teoremini ele alır. [@tao2011, Bölüm 1] @sec:omeas-rn içindeki gibi temel ölçü ve Jordan ölçüsüyle başlar, dış ölçü yoluyla Lebesgue ölçüsüne gider.

Mathlib'de bir dış ölçü `MeasureTheory.OuterMeasure` ile, onun ölçülebilir kümeleri `MeasureTheory.OuterMeasure.caratheodory` ile verilir; `MeasureTheory.OuterMeasure.toMeasure` ise @thm:omeas-caratheodory teoremine karşılık gelir. $\mathbb{R}$ üzerindeki Lebesgue ölçüsü `volume`'dur. Aralıklar için `Real.volume_Icc` vardır ve `StieltjesFunction.measure`, $\mu_F$ ölçüsüdür [@mathlib2026].
