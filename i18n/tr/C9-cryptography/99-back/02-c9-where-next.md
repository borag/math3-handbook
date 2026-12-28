---
title: Buradan nereye
source: content/C9-cryptography/99-back/02-c9-where-next.md
source_hash: "af1fb194"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Artık bir şifrenin güvenli olmasının ne demek olduğunu söyleyebilir ve bunu bir varsayımdan ispatlayabilirsiniz. Kısa bir anahtardan uzun bir anahtar akışı, bir şifre ve bir doğrulama kodu kurabilirsiniz. İki yabancının bir anahtar üzerinde anlaşmasını sağlayabilir, bir metni imzalayabilir ve başka hiçbir şeyi ele vermeden bir önermeyi ispatlayabilirsiniz. Hangi saldırıların hangi şemaların sonunu getirdiğini ve konunun neden kafeslere yöneldiğini biliyorsunuz. Hatalarla öğrenme zor olduğunda Regev'in şemasının güvenli olduğunu ispatladınız ve bu problemin kafes problemlerinin en kötü durumuna nasıl dayandığını gördünüz. Bu beceriler birkaç yol açar.

## D12 Algoritmalar

Bölüm 1 verimli bir saldırganı tanımladı ve bağlantı kısmı P ve NP sınıflarını adlandırdı. D12 Algoritmalar bunun teorisini son iki bölümünde verir: bir hesaplama modeli, problemler arasında indirgemeler ve NP için tam olan problemler üzerine Cook ve Levin teoremi. P'nin NP'ye eşit olup olmadığı açık bir sorudur. İki sınıf eşit olsaydı Bölüm 2'nin hiçbir tek yönlü fonksiyonu var olmazdı. Farklılarsa, bilindiği kadarıyla, tek yönlü fonksiyonlar yine de var olmayabilir. D12 yalnızca P1'i ve kapanışını gerektirir, bu yüzden ona şimdi başlayabilirsiniz.

## D5 Kodlama Teorisi

Bir kod, hatalar bulunup düzeltilebilsin diye bir metne semboller ekler. Kısım 3.8, AES'in bir adımını bir kod olarak okudu; Kısım 11.9 ise rastgele bir doğrusal kodu çözmenin zor olduğu varsayımı üzerine şifreleme kurdu. D5 Kodlama Teorisi bir kodun uzaklığını, hiçbir kodun geçemeyeceği sınırları ve hızlı çözücüleri olan kodları inceler. Hatalarla öğrenme, rastgele bir doğrusal kodu $q$ modülünde küçük hatalarla çözme problemidir.

## N8 Fourier Analizi

Kısım 10.7, bir kafes için Poisson toplama formülünü ispatsız ifade etti. N8 Fourier Analizi onu önce doğru üzerinde, sonra $\mathbb{R}^n$'deki bir kafes için ispatlar. O ispattan sonra Bölüm 10'un Gauss toplamları üzerine olan parçası tamamlanır.

## T2 ve sayıların geometrisi

Bölüm 10, Minkowski teoremini ispatsız ifade etti ve onu bir kafesin en kısa vektörünü sınırlamak için kullandı. Sayı teorisi aynı teoremi, sayı cisimlerinden gelen kafesler için kullanır. T2 Cebirsel Sayı Teorisi, dizinin sayı cisimleri üzerine olan cildidir ve Bölüm 5'i teoremi ispatlar. Bölüm 11'in $\mathbb{Z}[X]/(X^n + 1)$ halkası, onun incelediği halkaların bir örneğidir.

## İspatlar, rastgelelik ve kuantum bilgisayarlar

Bu kitabın üç konusu başka ciltlere götürür. Bölüm 9 etkileşimli ispatlarla karşılaştı; bunlar, problem sınıfları üzerine olan D14 Hesaplama Karmaşıklığı cildine aittir. @sec:rsac-factoring ile Kısım 6.8 ve 10.8, bir kuantum bilgisayarı, periyotları bulan ve durumlar hazırlayan bir makine olarak kullandı. D14'ün Bölüm 8'i kuantum devrelerini ve onların polinom zamanda çözdüğü problemlerin sınıfını tanımlar. D14, D12'yi, F5 Hesaplanabilirlik ve D4 Olasılıksal Yöntem ciltlerini gerektirir, bu yüzden önce bunları okuyun. Bölüm 2 sözde rastgelelikle karşılaştı. Dizinin planında bunun için D16, kuantum hesaplama için C38 cildi vardır, ama bu ikisi henüz yazılmadı.

## Bir yol seçmek

Bölüm 1 ve 2'nin indirgemelerini sevdiyseniz D12'yi okuyun. Bölüm 7'de eğrilere yapılan saldırıları sevdiyseniz T4'e dönün ve son bölümlerini okuyun. Bölüm 10'un kafeslerini sevdiyseniz toplama formülü için N8'i, sonra T2'yi okuyun. Bölüm 11'in kodlarını sevdiyseniz D5'i okuyun.

## Kitaplar

Katz ve Lindell [@katzlindell2020], tam tanımlar ve ispatlarla, anlayış bakımından bu kitabın Kesim I-III'üne yakın bir giriş verir. Boneh ve Shoup [@bonehshoup2023], web'de ücretsiz olan bir kitapta, kesin sınırlar, birçok saldırı, eşleşmeler ve ispat sistemleriyle daha ileri gider. Goldreich [@goldreich2001] temelleri işler: her ispatı ayrıntılı olmak üzere tek yönlü fonksiyonlar, sözde rastgelelik ve sıfır bilgi ispatları. Peikert [@peikert2016], hatalarla öğrenmeden kullanımlarına kadar kafes kriptografisinin on yılını derler. Micciancio ve Goldwasser [@miccianciogoldwasser2002] kafesler üzerindeki problemlerin ne kadar zor olduğunu inceler.
