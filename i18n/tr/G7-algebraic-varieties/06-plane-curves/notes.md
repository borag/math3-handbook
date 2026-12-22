---
title: "Notlar"
source: content/G7-algebraic-varieties/06-plane-curves/notes.md
source_hash: "f37a8c34"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Isaac Newton, 1704'te yayımladığı bir çalışmada gerçek kübikleri türlere ayırdı [@newton1704]. Ayrıca her kübiğin $y^2 = ax^3 + bx^2 + cx + d$ biçimindeki bir kübiğin merkezî izdüşümü olduğunu ifade etti; bu, @thm:pcrv-cubics teoremine yakındır. Gabriel Cramer 1750 tarihli kitabında eğrilerin tekil noktalarını inceledi. Sayarak, $\frac{1}{2}d(d + 3)$ noktanın genel olarak derecesi $d$ olan bir eğriyi belirlediğini buldu [@cramer1750]. Leonhard Euler, aynı yıl basılan bir makalede, dokuz noktanın neden bir kübiği belirlemeyebileceğini açıkladı: koşullar, @ex:pcrv-grid örneğindeki gibi, birbirine bağlı olabilir [@euler1750].

Julius Plücker, 1839 tarihli kitabında da, eğrilerin tekil noktaları, büküm noktaları ve çift teğetleri üzerine yazdı [@plucker1839]. Otto Hesse ikinci türevlerin determinantını 1844'te ortaya koydu [@hesse1844]. Axel Harnack @exr:pcrv-harnack alıştırmasındaki sınırı 1876'da ispatladı ve her derece için bu sınıra ulaşıldığını gösterdi [@harnack1876].

## Buradan nereye

Bölüm 7 iki eğrinin bir noktadaki kesişim katlılığını tanımlar ve Bézout teoremini ispatlar. O zaman derecesi $d \ge 2$ olan pürüzsüz bir eğrinin karakteristik $0$'da en çok $3d(d - 2)$ büküm noktası vardır. Bölüm 8 pürüzsüz bir noktadaki mertebeyi eğriler üzerindeki bölenler için kullanır. Bölüm 9 tekil noktaları patlatır ve orada $A_n$ tipi $A_{n - 2}$ olur. Karakteristik $2$ ve $3$'te pürüzsüz bir kübiğin daha uzun bir denklemi vardır:
$$ y^2z + a_1xyz + a_3yz^2 = x^3 + a_2x^2z + a_4xz^2 + a_6z^3 . $$

Cilt T4 katsayıları rasyonel olan kübikleri inceler ve normal formu pürüzsüz bir kübik üzerindeki grup işlemi için kullanır. Cilt G6'da pürüzsüz bir karmaşık eğri bir Riemann yüzeyidir ve bir noktadaki mertebe, bir holomorf fonksiyonun mertebesidir. Keyfî bir tekil noktanın dalları için kesirli üslü kuvvet serileri gerekir. $\operatorname{char} k = 0$ ise $k((x))$ üzerinde $y$'nin bir polinomunun bütün kökleri $k((x^{1/n}))$ cisimlerindedir. Bu, Puiseux teoremidir ve onu Cilt G29 ele alır. Şemaların dilinde, katlı bileşenleri olan bir eğri $\operatorname{Proj} k[x, y, z]/(F)$ şemasıdır.

Mathlib'de [@mathlib2026] `WeierstrassCurve`, yukarıdaki beş katsayıyla verilen bir kübiktir ve `WeierstrassCurve.Δ` onun diskriminantıdır. $y^2 = x^3 + ax + b$ için bu, $-16(4a^3 + 27b^2)$'dir. @thm:pcrv-dvr teoremindeki halkalar için yüklem `IsDiscreteValuationRing`'dir.

## Başka kitaplar

Fulton katlılıkları ve teğet doğruları Bölüm 3'te, doğrusal sistemleri Bölüm 5'te ele alır [@fulton1969]. Brieskorn ve Knörrer'in kitabı yalnızca düzlem eğrileri hakkındadır. İçinde birçok resim ve bolca tarih vardır ve son bölümü tekil noktaları inceler [@brieskornknorrer1986]. Reid, Kısım 1 ve 2'de konikler ve kübiklerle başlar [@reid1988]. Shafarevich düzlem eğrilerini, tekil noktaları ve rasyonel parametrizasyonları Bölüm I, Kısım 1'de ele alır [@shafarevich2013].
