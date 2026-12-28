---
title: Notlar
source: content/S23-vectors-and-complex-numbers/02-coordinates/notes.md
source_hash: "d8f3992f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

René Descartes koordinat yöntemini 1637'de, *Yöntem Üzerine Konuşma* adlı eserinin bir eki olarak yayımladı. Pierre de Fermat da hemen hemen aynı sıralarda aynı fikre ulaştı. Fikri, arkadaşları arasında dolaşan bir el yazmasında dile getirmişti [@stillwell2010, Bölüm 7]. İkisi de noktaları sayı çiftleriyle adlandırdı ve eğrileri denklemlere dönüştürdü. İkisi de vektörleri sayı çiftleri olarak yazmadı.

Vektörlerin bileşenleri, William Rowan Hamilton'ın 1843'teki kuaterniyonlarıyla geldi. Bir kuaterniyonun $i$, $j$ ve $k$ adlı üç birim sembolle yazılan üç sayıdan oluşan bir kısmı vardır ve Hamilton bu kısma vektör dedi [@crowe1967]. 1880'lerde Josiah Willard Gibbs ve Oliver Heaviside, eksenlerin birim vektörleri için $\mathbf{i}$, $\mathbf{j}$ ve $\mathbf{k}$ harflerini korudu [@crowe1967]. Birçok kitabın bugün hâlâ bu harfleri kullanmasının nedeni budur. Bu kitap, A1 Doğrusal Cebir'in yaptığı gibi $\mathbf{e}_1$, $\mathbf{e}_2$ ve $\mathbf{e}_3$ yazar (@rem:coord-ij).

## Buradan nereye

Bölüm 3, vektörler arasındaki açıları yeni bir çarpımla, yani iç çarpımla hesaplamak için bileşenleri kullanır. Bölüm 5, uzaydaki vektörler için üçüncü bir bileşen ekler. @thm:coord-section teoremindeki bölen nokta formülü uzayda da aynı biçimdedir.

A1 Doğrusal Cebir'de bir vektör, sütun olarak yazılan $n$ sayılık bir listedir ve @prop:coord-rules ile verilen kurallar toplamın ve katın tanımı olur. @prop:coord-parallel ile verilen $u_1 v_2 - u_2 v_1$ sayısı, iki vektörün determinantıdır. Bu sayı, iki vektörün oluşturduğu paralelkenarın alanını ölçer (@exr:coord-area) ve A1 Doğrusal Cebir bütün bir bölümü onun üzerine kurar.

Bu kitabın Lean kütüphanesinde, düzlemin bir vektörü bileşenleriyle, iki indisin her biri için bir gerçek sayı veren bir fonksiyondur. O zaman @prop:coord-rules ile verilen kurallar, her bileşenin ayrı ayrı hesaplanmasıyla sağlanır.

## Başka kitaplar

Gelfand, Glagoleva ve Kirillov [@gelfand1990], okul öğrencileri için koordinat yöntemi hakkında, çok sayıda problem içeren kısa bir kitap yazdı. Strang ve Herman [@strang2016, Kısım 2.1], bileşenleri fizikten örneklerle ele alır. Rusczyk'in kitabı [@rusczyk2009], yarışma düzeyinde koordinatlarla vektör problemleri içerir. Hefferon [@hefferon2020, Bölüm 1, Kısım II], A1 Doğrusal Cebir'in yaptığı gibi oklardan sayı sütunlarına geçer.
