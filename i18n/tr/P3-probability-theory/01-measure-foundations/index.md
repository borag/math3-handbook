---
title: Ölçü teorisi zemininde olasılık uzayları, rastgele değişkenler ve dağılımlar
source: content/P3-probability-theory/01-measure-foundations/index.md
source_hash: "9ec33967"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Hilesiz bir madenî parayı tekrar tekrar atın ve şunu sorun: ilk turanın çift sıradaki bir atışta gelme olasılığı nedir? İlk tura $k$-ıncı sırada $2^{-k}$ olasılıkla gelir, bu yüzden cevap $\frac14 + \frac1{16} + \frac1{64} + \cdots = \frac13$ olur. Cevap kolaydır. Onun arkasındaki soru daha zordur: bu atış dizisi hangi olasılık uzayında yaşar? @fig:pspace-opening içindeki resim üç cevap verir. Atışlar sonsuz bir ikili ağacın dalları olabilir, $[0, 1)$ içinde düzgün seçilen bir noktanın ikili basamakları olabilir ya da sabit bir tohumla çalışan bir programın çıktısı olabilir. Her model olaya kendi biçimini verir ve her biri ona $\frac13$ olasılığını verir.

::: figure fig:pspace-opening {fig=p3-pspace-opening width=1.0 panels=3}
“İlk tura çift sıradaki bir atışta gelir” olayı, hilesiz bir madenî paranın üç modelinde; tura için 1 yazılmıştır. (a) $\{0, 1\}^{\mathbb{N}}$ ağacında bu olay, $01$, $0001$, $000001$ ve benzerleriyle başlayan dalların kümesidir. (b) İkili basamaklar modelinde bu olay, $[\frac14, \frac12)$, $[\frac1{16}, \frac18)$ ve benzeri aralıkların birleşimidir ve toplam uzunluğu $\frac13$'tür. (c) Bir simülasyonda bu olay bir sıklıktır ve $\frac13$ civarında oturur.
:::

P1, olasılığı bir σ-cebir üzerine kurdu ve N6, ölçüyü ve integrali kurdu. Bu bölüm ikisini bir araya getirir ve cildin dilini belirler. Bir olasılık uzayı, kütlesi $1$ olan bir ölçü uzayıdır. Bir rastgele değişken ölçülebilir bir dönüşümdür ve dağılımı, olasılığın bu dönüşüm altındaki görüntüsüdür. Aynı dağılıma sahip iki model, değişkenle ilgili her soruya aynı cevabı verir. Bu yüzden cildin büyük bölümünde olasılık uzayı arka planda kalır, dağılımlar öne çıkar.

Bölüm, P1'in ihtiyaç duymadığı dört araç ekler. Bir rastgele eleman değerlerini herhangi bir ölçülebilir uzayda alabilir: bir dizi, bir vektör ya da sürekli bir fonksiyon. Bir rastgele değişkenin σ-cebiri, değişkenin belirlediği olayları içerir ve Doob-Dynkin lemması, bu olayların belirlediği bir değişkenin birincisinin bir fonksiyonu olduğunu söyler. Doğrudaki her dağılım, kesikli bir dağılımın, yoğunluklu bir dağılımın ve Cantor dağılımı gibi tekil bir dağılımın karışımıdır. Son olarak, tek bir düzgün sayı, istediğimiz dağılımlara sahip bir bağımsız değişkenler dizisinin tamamını verir. Bir Go programı bu adımların her birini, sabit tohumlarla ve testlerin denetlediği sayılarla yapar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- sonsuz bir atış dizisi için üç model vermek ve bunların diziye aynı dağılımı verdiğini göstermek;
- σ-cebirin bir üretecini test ederek bir dönüşümün rastgele eleman olduğunu kontrol etmek ve π-λ teoremiyle iki dağılımın eşit olduğunu ispatlamak;
- bir rastgele değişkenin ürettiği σ-cebiri anlatmak ve onun belirlediği bir değişkeni, değişkenin bir fonksiyonu olarak yazmak;
- doğru üzerindeki bir dağılımı kesikli, mutlak sürekli ve tekil kısımlarına ayırmak ve Cantor dağılımıyla çalışmak;
- doğru üzerindeki herhangi bir dağılımdan tek bir düzgün sayıyla örnek almak ve tek bir düzgün sayıdan bağımsız değişkenler dizisi kurmak;
- P1'in hangi sonuçlarını bu cildin genel olarak ispatladığını ve nerede ispatladığını söylemek.

## Ön koşullar

P1'den Bölüm 1 ve 3'e ihtiyacınız var: olasılık uzayları, rastgele değişkenler, dağılım fonksiyonları ve kantil dönüşümü. P1, Kısım 1.8'deki Vitali kümesi ve P1, Bölüm 2'deki bağımsız olaylar alıştırmalarda yeniden karşınıza çıkar. N6'dan Bölüm 2'ye (σ-cebirler, π-λ teoremi ve ölçülerin tekliği) ve Bölüm 3'e (Lebesgue ölçüsü ve dağılım fonksiyonlarının ölçüleri) ihtiyacınız var. Ayrıca Bölüm 4'e (ölçülebilir dönüşümler ve görüntü ölçüleri) ve N6, Bölüm 7'deki ikili basamaklara ihtiyacınız var. @sec:pspace-line kısmı, bir ispatta N6, Bölüm 9'daki Radon-Nikodym teoremini kullanır.
