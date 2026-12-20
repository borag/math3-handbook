---
title: Notlar
source: content/N1-calculus/15-power-series/notes.md
source_hash: "9c5a7dcd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Sangamagramalı Madhava, 1400 civarında Kerala'da $\sin$, $\cos$ ve $\arctan$ için serileri buldu ve sonuncusuyla $\pi$'yi hesapladı [@oconnor2000m]. Avrupa'da James Gregory arktanjant serisini yeniden buldu ve genel Taylor serisini, 15 Şubat 1671 tarihli bir mektupla John Collins'e gönderdi. Bu, Brook Taylor'ın onu 1715'te yayımlamasından çok öncesidir [@oconnor2000g]. Isaac Newton, kesirli üsler için binom serisini 1665'te buldu ve onu 1676 tarihli mektuplarda anlattı [@hairer2008, Bölüm I].

John Machin @eq:ps-machin formülünü buldu. William Jones bu formülü 1706'da *Synopsis palmariorum matheseos* adlı kitabında, $\pi$'nin 100'den fazla ondalık basamağıyla birlikte yayımladı [@oconnor2003m].

Bu bölümün soruları, on dokuzuncu yüzyılın titizliğiyle birlikte geldi. Augustin-Louis Cauchy, 1821 tarihli *Cours d'analyse* adlı eserinde bir kuvvet serisinin nerede yakınsadığını bulmak için kök testini kullandı [@cauchy1821; @bradley2009]. @eq:ps-cauchy-hadamard formülü unutuldu ve Jacques Hadamard onu 1892 tarihli tezinde yeniden buldu [@hadamard1892]. Niels Henrik Abel, binom serisini 1826'da bütün gerçek üsler için ispatladı ve aynı makalede @thm:abel teoremini de ispatladı [@abel1826]. Alfred Tauber, @exr:ps-tauber alıştırmasındaki kısmi karşıtı 1897'de ispatladı [@tauber1897].

## Buradan nereye

Bölüm 16, $\exp$, $\sin$ ve $\cos$ fonksiyonlarını @ex:ps-exp-sin-cos ile verilen serilerle tanımlar, kurallarını @thm:power-series-differentiable ve @thm:cauchy-product ile ispatlar, $\ln$ ve $\arctan$ fonksiyonlarını tanımlar ve @eq:ps-machin formülünü ispatlar. Bölüm 17, @exr:ps-ode alıştırmasındaki gibi diferansiyel denklemleri kuvvet serileriyle çözer. Açılıştaki soru, yani $1/(1 + x^2)$ fonksiyonunun serisinin neden $|x| = 1$ noktasında durduğu sorusu, cevabını karmaşık analizde bulur (N5). Yarıçap, merkezden fonksiyonun genişletilemediği en yakın noktaya olan uzaklıktır. $1/(1 + z^2)$ fonksiyonunun kutupları $z = \pm i$ noktalarındadır ve bunlar 0'a 1 uzaklıktadır. @ex:ps-flat ile verilen düz fonksiyonun karmaşık sayılara analitik bir genişlemesi yoktur.

## Başka kitaplar

[@abbott2015, Kısım 6.5 ve 6.6] kuvvet serilerini ve Taylor serilerini düzgün yakınsaklıkla ele alır ve Abel teoremini ispatlar. [@rudin1976, Bölüm 3 ve 8] üst limitle kök testini verir ve üstel fonksiyonu serisinden kurar. [@spivak2008] düzgün yakınsaklık ve kuvvet serileri üzerine bölümler içerir. [@knopp1990] çift serileri ve Abel teoreminin başlattığı toplama yöntemlerini içerir. [@hairer2008, Bölüm I] Newton'ın ve Euler'in serilerle nasıl hesap yaptığını gösterir.
