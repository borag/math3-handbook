---
title: Küçük kümeler bir diski ne kadar ucuza örtebilir?
source: content/N20-geometric-measure-theory/01-hausdorff-coverings/01-hcov-opening.md
source_hash: "28c11948"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Dört şekil

$D$, alanı $1$ olan bir disk olsun. Üzerine kenarı $h$ olan karelerden bir ızgara yerleştirin ve $D$ ile kesişen kareleri tutun. Her birinin çapı $\sqrt2 \, h$'dir, bu yüzden çapının karesi $2h^2$, yani alanının iki katıdır. $h \to 0$ iken toplam alanları $1$'e yakınsar, çünkü bu kareler $D$'ye en çok $\sqrt2 \, h$ uzaklıkta kalır. Böylece çapların karelerinin toplamı $2$'ye yakınsar.

Aynı sayım, düzlemi döşeyen her şekil için geçerlidir. Alanı $a$ ve çapı $d$ olan bir karo $d^2/a$ limitini verir. Diskler için $d^2/a$ sayısı $4/\pi$'dir, ama diskler düzlemi döşemez. Aralarında boşluklar bırakırlar ve biz bu boşlukları daha küçük disklerle doldururuz.

::: example ex:hcov-four-numbers (Dört sayı)
| Şekil | Çap | Alan | Limit $d^2/a$ |
| --- | --- | --- | --- |
| eşkenar üçgen, kenar $h$ | $h$ | $\frac{\sqrt3}{4} h^2$ | $\frac{4}{\sqrt3} = 2.309$ |
| kare, kenar $h$ | $\sqrt2 \, h$ | $h^2$ | $2$ |
| düzgün altıgen, kenar $h$ | $2h$ | $\frac{3\sqrt3}{2} h^2$ | $\frac{8}{3\sqrt3} = 1.540$ |
| disk, yarıçap $h$ | $2h$ | $\pi h^2$ | $\frac{4}{\pi} = 1.273$ |

Son satır, ayrık disklerin $D$'yi bir $Z$ sıfır kümesi dışında doldurabildiğinin ispatını gerektirir. $Z$ kümesinin hiçbir maliyeti yoktur: her $\varepsilon > 0$ için toplam alanı $\varepsilon$ olan küçük kareler onu örter ve bu karelerin çaplarının karelerinin toplamı $2\varepsilon$ olur. Böylece toplam $4/\pi$'ye yaklaşabilir.
:::

@fig:hcov-opening dört örtüden üçünü gösteriyor. Daha yuvarlak parçalar daha ucuzdur. Başka bir şekil diski geçebilir mi? Resim buna karar vermez. Her yönde genişliği $1$ olan başka kümeler de vardır; @sec:hcov-isodiametric kısmındaki Reuleaux üçgeni bunlardan biridir.

## Plan

Kısım 1.2-1.4 soruyu bütün boyutlarda cevaplar. Çapı $d$ olan hiçbir kümenin hacmi, çapı $d$ olan bir yuvarın hacminden büyük değildir. Bu yüzden $4/\pi$ düzlemde mümkün olan en küçük sayıdır ve başına uygun sabit konduğunda $\mathcal{H}^n$ Hausdorff ölçüsü hacmin kendisidir.

Kısım 1.5 ve 1.6 hacmin yerine herhangi bir Radon ölçüsünü koyar. Besicovitch örtü teoremi, bir ölçünün bir başka ölçüye göre türevini verir. Kısım 1.7'de bir ölçünün $\mathcal{H}^s$ ile nasıl karşılaştırıldığını küçük yuvarların kütlesi belirler. Kısım 1.8, değerleri $\mathbb{R}^N$'de olan ölçüleri ve bunların limitlerini ele alır.

::: check chk:hcov-opening
1. Yarıçapı $h$ olan ve birbiriyle örtüşen diskler, her biri döşemenin kenarı $h$ olan bir düzgün altıgenini içeriyorsa düzlemi örtebilir. Bu disklerin çaplarının karelerinin toplamı için hangi limiti bulursunuz?
2. Kenarları $h$ ve $kh$ olan dikdörtgenler düzlemi döşer. Hangi limiti verirler ve büyük $k$ için ne olur?
3. Dört şeklin her biri için çapların birinci kuvvetlerinin toplamı neden sonsuza ıraksar?
:::
