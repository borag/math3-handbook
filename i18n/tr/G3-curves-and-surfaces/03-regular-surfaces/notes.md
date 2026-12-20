---
title: Notlar
source: content/G3-curves-and-surfaces/03-regular-surfaces/notes.md
source_hash: "b298bcb4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Gauss'un 1827 tarihli eğri yüzeyler üzerine makalesi bu bölümün başlangıcıdır [@gauss1827]. Madde 3'te incelemeyi, yüzeyin bir teğet düzleme sahip olduğu noktalarla sınırlar ve bir koninin tepe noktasını bunun bozulduğu bir nokta olarak adlandırır. Madde 4'te bir yüzeyi üç biçimde tanımlar: $W = 0$ denklemiyle, koordinatları $p$ ve $q$ gibi iki değişkenin fonksiyonları olarak ve $z$'yi $x$ ile $y$'nin fonksiyonu olarak. Bunlar bu bölümün seviye kümeleri, haritaları ve grafikleridir. Her biri için normali bulur: $\pm\nabla W/\lVert \nabla W \rVert$ olarak, $\mathbf{x}_p \times \mathbf{x}_q$ ifadesinden ve $\pm(-z_x, -z_y, 1)/\sqrt{1 + z_x^2 + z_y^2}$ olarak. Madde 5'te dış normali bir determinantın işaretine göre seçer (@exr:rsf-gauss-tangent, @exr:rsf-gauss-orientation). Gauss her seferinde tek bir tanımla çalışır ve ikisinin birbirine nasıl uyduğunu sormaz.

Regüler yüzeyin, @def:rsf-regular-surface içindeki koşullarla, haritalardan oluşan bir atlasla tanımlanması, uzaydaki yüzeyler için manifold tanımının biçimidir. do Carmo'yu izliyoruz [@docarmo2016, Kısım 2-2]. Hans Samelson 1969'da $\mathbb{R}^n$ içindeki kompakt bir hiperyüzeyin yönlendirilebilir olduğunu ispatladı [@samelson1969]. Bu yüzden $\mathbb{R}^3$ içindeki kompakt bir regüler yüzey Möbius şeridi gibi olamaz.

## Buradan nereye

Bölüm 4, regüler bir yüzey üzerinde uzunlukları, açıları ve alanları birinci temel formla ölçer. Birinci temel form, iç çarpımın $T_{\mathbf{p}}S$ üzerine kısıtlanmasıdır. Bölüm 5, @sec:rsf-orientation içindeki birim normal alanı Gauss dönüşümü $\mathbf{N} \colon S \to S^2$ hâline getirir, diferansiyelini de şekil operatörüne dönüştürür. Bölüm 6, Gauss eğriliğini şekil operatörünün determinantı olarak tanımlar ve bu, normalin seçimine bağlı değildir. Bölüm 10'daki global teoremler kompakt yönlendirilebilir yüzeyler ister. Bölüm 11 ise katenoit, helikoit ve Enneper yüzeyine minimal yüzeyler olarak geri döner. Manifoldlar üzerine olan cilt, $S \subseteq \mathbb{R}^3$ kümesinin yerine, atlası olan ve çevresinde uzay bulunmayan bir uzay koyar.

## Başka kitaplar

[@docarmo2016, Kısım 2-2 ile 2-6 arası] regüler yüzeyleri tanımlar, parametre değişimini ispatlar, teğet düzlemi ve diferansiyeli tanımlar ve yönlendirmeyi ele alır. Parametre değişiminin ispatı, @lem:rsf-smooth-inverse içindeki gibi, bir haritanın tersini $\mathbb{R}^3$ içindeki açık bir kümede pürüzsüz bir dönüşüme de genişletir. [@pressley2010, Bölüm 4 ve 5] pürüzsüz yüzeyleri, kabul edilebilir yüzey yamalarından oluşan atlaslarla tanımlar ve regle yüzeyleri, dönel yüzeyleri ve yönlendirilebilirliği pek çok örnekle ele alır. Mathlib'de ters fonksiyon teoremi ve kapalı fonksiyon teoremi vardır, küre de `Metric.sphere` olarak bulunur. $\mathbb{R}^3$ içindeki regüler yüzeyler yoktur ama haritalardan oluşan atlaslara sahip manifoldlar vardır [@mathlib2026].
