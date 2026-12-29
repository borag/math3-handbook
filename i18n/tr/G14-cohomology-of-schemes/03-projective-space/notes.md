---
title: "Notlar"
source: content/G14-cohomology-of-schemes/03-projective-space/notes.md
source_hash: "f4093cac"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Serre, $H^q(\mathbb{P}^r, \mathcal{O}(n))$ gruplarını 1955'te cebirsel kapalı bir cisim üzerinde hesapladı [@serre1955]. No. 65'teki Önerme 8, $q = r$ için $1/(t_0^{\beta_0} \cdots t_r^{\beta_r})$ koçevrimlerinden oluşan tabanı verir. No. 62-65'teki ispatı, değişkenlerin $t_i^k$ kuvvetleriyle kurulan kompleksleri ve $k$ üzerinden bir limiti kullanır ve bunları Čech kompleksiyle karşılaştırır. Makalesi tam kesişimleri de ele alır (No. 78) ve $\mathcal{F}(n)$'nin Euler karakteristiğinin $n$'nin bir polinomu olduğunu gösterir (No. 80).

Grothendieck, Riemann küresi üzerindeki her holomorf vektör demetinin doğru demetlerinin bir direkt toplamı olduğunu ve toplam terimlerinin sıra farkıyla biricik olduğunu 1957'de ispatladı [@grothendieck1957a, Teorem 2.1]. İspatın herhangi bir cebirsel kapalı cisim üzerinde de yürüdüğünü belirtir. Hazewinkel ve Martin kısa ve elemanter bir ispat verdi [@hazewinkelmartin1982].

@thm:cpsp-bott adını, Bott'un homojen vektör demetleri üzerine bir makalesinden alır [@bott1957]. Okonek, Schneider ve Spindler, $\mathbb{P}^n_{\mathbb{C}}$ üzerindeki vektör demetleri hakkında bir kitap yazdı [@okonekschneiderspindler1980]. @thm:cpsp-horrocks adını, Horrocks'un bir yerel halkanın delinmiş spektrumu üzerindeki vektör demetleri hakkındaki bir makalesinden alır [@horrocks1964].

## Buradan nereye

Bölüm 4, $\mathbb{P}^n_A$ üzerindeki her koherent demeti $\mathcal{O}(-m)$ demetlerinin bir toplamıyla örter. Demek ki @thm:cpsp-cohomology, sonlu modüllere ve büyük $m$ için $H^i(\mathcal{F}(m))$'nin sıfır olmasına götürür. Bölüm 5, @cor:cpsp-duality sonucunu bütün koherent demetlere genişletir. Bölüm 8, @exr:cpsp-family alıştırmasındaki sıçramayı açıklar ve Bölüm 10, $h^q(\Omega^p)$ sayılarını kullanır.

Mathlib'de [@mathlib2026] bir dereceli cebirin `AlgebraicGeometry.Proj` şeması vardır ve cebir, derecesi $0$ olan parçası üzerinde sonlu tipli ise, bu şemanın bu parçanın spektrumu üzerinde has olduğu orada ispatlanmıştır. Kasım 2026 sürümünde onun üzerindeki burgu demetlerini, bunların kohomolojisini, Euler dizisini ya da @thm:cpsp-splitting teoremini bulamadık.

## Başka kitaplar

Hartshorne grupları Kısım III.5'te hesaplar [@hartshorne1977]. Stacks projesi bunu her halka üzerinde Kısım 30.8'de yapar [@stacksproject2026]. Vakil de tek terimlileri, üssü negatif olan yerlere göre sınıflandırır [@vakil2025].
