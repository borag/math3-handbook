---
title: "Notlar"
source: content/N15-several-complex-variables/06-levi-problem/notes.md
source_hash: "72474930"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Levi probleminin 1910'dan 1954'e kadarki hikâyesini Bölüm 4'ün notları anlatır. Burada öteki parçaları var. Behnke ve Thullen'in 1934 tarihli kitabı üç ana problem adlandırdı: Levi'ninki, Cousin'in iki problemi ve yaklaşım [@noguchi2018]. Birinci Cousin problemini, düzlem bölgelerinin çarpımları için, 1895'te Cousin çözmüştü [@cousin1895; @norguet1954]. Oka'nın anlattığına göre, Weil'in 1935 tarihli bir formülü yeni bir yol verene kadar, uzun süre tek durum bu olarak kaldı [@oka1953].

Oka, Cousin'in problemlerini ve yaklaşım problemini holomorfluk bölgeleri üzerinde, 1936-1939 yıllarının makalelerinde çözdü; ilk ikisi [@oka1936; @oka1937]'dir. Yöntemi, bölgeyi daha yüksek boyutlu bir polidiske gömer [@noguchi2018]. Levi probleminin bütün boyutlardaki çözümleri Oka, Bremermann ve Norguet'nindir [@oka1953; @bremermann1954; @norguet1954]. Bu bölümdeki yol daha gençtir: integral formüllerinin yerine ağırlıklar koyan, Hörmander'in yoludur [@hormander1965; @hormander1990].

## Buradan nereye

Bölüm 10 iki Cousin problemini de tek bir dile koyar: $g_{ij}$ farkları koçevrimlerdir, birinci problem $H^1(\Omega, \mathcal{O})$ üzerinedir ve ikincisindeki engel $H^2(\Omega, \mathbb{Z})$'de bir sınıftır. Orada holomorfluk bölgelerinin yerini Stein manifoldları alır. Bölüm 11'de @exr:lvpb-peak alıştırmasındaki fonksiyon, Bergman çekirdeğinin sınırdaki büyümesini bulmaya yardım eder. Bölüm 12, @thm:lvpb-hyperplane teoremini yeniden, bu kez bir sınırla ispatlar.

## Bağlantı: çözülebilirlik teorisinde ağırlıklar

N9'da Kısım 11.5, sabit katsayılı her $P \ne 0$ operatörü için $P(\partial) E = \delta$'yı çözer. İspat, bir $e^{\lambda \eta \cdot x}$ çarpanıyla çarpar ve bu, operatörü sembolünün sıfırlarından uzaklaştırır. Burada $e^{-\varphi}$ çarpanı $\bar\partial$'nin eşleniğini değiştirir ve $\varphi$'nin Levi formu alt sınırı verir. İki durumda da çözüm bedeli büyümeyle öder: ağırlığın izin verdiği yerde büyük olabilir. @lem:lvpb-separate içinde bu bedel kazancın kendisidir, çünkü yeri biz seçeriz.

## Başka kitaplar

Hörmander [@hormander1990] teoremi Kısım 4.2-4.4'te ispatlar; Stein manifoldları için Cousin problemleri onun kitabının Bölüm V'indedir. Range [@range1986, Bölüm VI] ve Krantz [@krantz2001, Bölüm 5] başka ispatlar verir. Demailly'nin açık kitabı [@demailly2012] çözümü Skoda'nın bölme teoreminden de çıkarır.

## Lean

Mathlib'de maksimum ilkesi, @exr:lvpb-lean alıştırmasının kullandığı biçimde vardır: `Complex.norm_le_of_forall_mem_frontier_norm_le` [@mathlib2026]. Orada holomorf dışbükeylik, sözde dışbükeylik, Runge'nin yaklaşım teoremi ya da Cousin problemlerini bulamadık.
