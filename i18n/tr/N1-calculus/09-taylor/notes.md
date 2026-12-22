---
title: Notlar
source: content/N1-calculus/09-taylor/notes.md
source_hash: "58c9650d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Brook Taylor, adını taşıyan seriyi 1715'te *Methodus incrementorum directa et inversa* adlı kitabında yayımladı. Seriyi, sonlu farklar için bir formülün limiti olarak elde etti ve serinin yakınsayıp yakınsamadığını sormadı. Gregory, Newton, Leibniz, Johann Bernoulli ve de Moivre, serinin çeşitli biçimlerini ondan önce bulmuştu [@oconnor2000t]. 1772'de Lagrange bu seriye diferansiyel hesabın temel ilkesi dedi.

Lagrange, 1797 tarihli *Théorie des fonctions analytiques* adlı eserinde bütün kalkülüsü kuvvet serileri üzerine kurmaya çalıştı ve $f$ fonksiyonunun türevlerini onun serisinin katsayıları olarak tanımladı [@oconnor1999l]. Bu eserde @thm:taylor-lagrange içindeki kalanı da verdi. Aracı ortalama değer teoremiydi [@hairer2008]. Cauchy, 1820'lerde kalanın ikinci biçimini verdi. @ex:tay-flat içindeki $\exp(-1/x^2)$ fonksiyonunu da o verdi ve böylece bir fonksiyonun kendi Taylor serisinin toplamı olmayabileceğini gösterdi [@hairer2008]. Bu, Lagrange'ın programına son verdi.

@exr:tay-e-irrational alıştırmasındaki $e$ sayısının irrasyonel olduğunun ispatı genellikle Joseph Fourier'ye atfedilir. Émile Borel, 1895 tarihli tezinde her gerçek sayı dizisinin, pürüzsüz bir fonksiyonun bir noktadaki türevlerinin dizisi olduğunu ispatladı [@borel1895]. Bu, @exr:tay-borel alıştırmasıdır. Darboux'nun danışmanlığındaki bu tez, bugün Heine ve Borel'in adını taşıyan örtü teoremini de içerir [@oconnor2008b].

## Buradan nereye

Bölüm 13, sayısal yöntemlerin hatasını sınırlamak için kalanı kullanır: yamuk kuralı, Simpson kuralı ve Newton yöntemi. Bölüm 15, Taylor serisini yakınsaklık yarıçapıyla birlikte bir kuvvet serisi olarak inceler ve pürüzsüz bir fonksiyonun hangi koşullar altında kendi Taylor serisinin toplamı olduğunu gösterir. Bölüm 16, bu bölümün örneklerinin kullandığı $\exp$, $\sin$ ve $\cos$ ile ilgili sonuçları ispatlar. Çok değişkenli durumda ikinci türev testi, ikinci türevlerin matrisini kullanır ve @exr:tay-bump alıştırmasındaki tümsek fonksiyonları, manifoldlar üzerindeki analizin temel bir aracıdır.

## Başka kitaplar

Spivak [@spivak2008, Bölüm 20], Taylor teoremini kalanın Lagrange, Cauchy ve integral biçimleriyle verir, $e$ sayısının hesabını yapar ve çok sayıda alıştırma sunar. Abbott [@abbott2015, Bölüm 6], Lagrange biçimini genelleştirilmiş ortalama değer teoremiyle ispatlar ve $\exp(-1/x^2)$ fonksiyonunu kuvvet serileriyle tartışır. Rudin [@rudin1976, Bölüm 5], Taylor teoremini Lagrange biçimiyle birkaç satırda ispatlar; bu, Teorem 5.15'tir. Hairer ve Wanner [@hairer2008], bu sonuçların Newton, Euler ve Lagrange'ın hesaplarından nasıl doğduğunu gösterir.
