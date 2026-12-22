---
title: Kısmi sıralı kümeler, geliş cebirleri ve Möbius ters çevirmesi
source: content/D2-combinatorics/09-mobius-inversion/index.md
source_hash: "6aefa090"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\{1, 2, 3, 4\}$ kümesinin küme bölüntüleri bir kısmi sıralı küme oluşturur. Bir bölüntünün her bloğu öbür bölüntünün bir bloğunun içinde kalıyorsa, o bölüntü ötekinin altında yer alır. @fig:mob-opening bu kümenin Hasse diyagramını çiziyor ve her bölüntünün üzerine bir sayı koyuyor. En alttaki sayı 1'dir ve diğer her sayı, altındaki sayıların toplamının eksilisidir. En üstteki sayı $-6 = -3!$'dir.

::: figure fig:mob-opening {fig=d2-mob-opening width=1.0}
$\{1, 2, 3, 4\}$ kümesinin 15 küme bölüntüsü, inceltme ile sıralanmış hâlde; tek elemanlı bloklardan oluşan bölüntü en altta. Her $\sigma$ bölüntüsünün altındaki renkli disk $\mu(\hat{0}, \sigma)$ değerini taşır ve her disk rengi bir değeri gösterir. Her değer, altındaki değerlerin toplamının eksilisidir. En üstteki değer $-6$'dır.
:::

Bu sayılar, kısmi sıralı kümenin Möbius fonksiyonunun değerleridir. Her sonlu kısmi sıralı kümenin bir Möbius fonksiyonu vardır. Bu fonksiyon, bir noktanın altındaki elemanlar üzerindeki toplamları o noktadaki değerlere çevirir ve tersini de yapar. D1'deki içerme ve dışlama ilkesi, bunun bir kümenin alt kümeleri için olan özel durumudur. Sayı teorisindeki bölen toplamlarının ters çevrilmesi, klasik Möbius fonksiyonu $\mu(n)$ ile, bir sayının bölenleri için olan özel durumdur. Bölüm 1'deki binom ters çevirmesi üçüncü bir durumdur.

Bu bölüm, bunların hepsi için bir çerçeve kurar. Bir kısmi sıralı kümenin aralıkları üzerinde tanımlı iki değişkenli bir fonksiyon, üst üçgen bir matristir ve bu tür iki fonksiyonun evrişimi matrislerin çarpımıdır. Zeta fonksiyonu birlerden oluşan matristir ve Möbius fonksiyonu onun tersidir. Sonra dört kafesin Möbius fonksiyonlarını hesaplarız: alt kümeler, bölenler, $\mathbb{F}_p^n$'nin alt uzayları ve küme bölüntüleri. Sonuncusu bağlantılı çizgeleri yeniden sayar ve Bölüm 8'deki üstel formülü başka bir yönden verir. P. Hall'un teoremi $\mu$'yü zincirlerin işaretleri sırayla değişen bir sayımı olarak yazar. Bölüm, periyodik olmayan kolyelerle, Lyndon kelimeleriyle ve $\mathbb{F}_p$ üzerindeki indirgenemez polinomlarla biter; bunların hepsinin sayısı aynıdır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- zincirler, antizincirler, aralıklar, ranklar ve kısmi sıralı kümelerin çarpımlarıyla ve bölümün dört kafesiyle çalışmak;
- bir kısmi sıralı kümenin geliş cebirinde hesap yapmak ve bir aralığın elemanlarını ve zincirlerini $\zeta$'nın kuvvetleriyle saymak;
- bir Möbius fonksiyonunu indirgeme bağıntısıyla, çarpım teoremiyle ve Hall teoremiyle hesaplamak;
- bir noktanın altındaki ya da üstündeki elemanlar üzerindeki bir toplamı ters çevirmek ve içerme ve dışlama ilkesini ve bölen toplamlarının ters çevirmesini birer durum olarak elde etmek;
- alt uzay kafesinin ve bölüntü kafesinin Möbius fonksiyonlarını dönüşümleri sayarak hesaplamak ve bunlarla bağlantılı çizgeleri saymak;
- Lyndon kelimelerini, ilkel kolyeleri ve $\mathbb{F}_p$ üzerindeki indirgenemez polinomları saymak.

## Ön koşullar

F1'den [[partial-order|kısmi sıralamalar]], [[hasse-diagram|Hasse diyagramları]] ve [[least-upper-bound|en küçük üst sınırlar]] (Bölüm 6) ile [[euler-phi|Euler phi fonksiyonu]] gerekir. D1'den [[inclusion-exclusion|içerme ve dışlama ilkesi]] (Bölüm 5), [[partition|küme bölüntüleri]] ve [[stirling-first-kind|birinci tür Stirling sayıları]] (Bölüm 8) gerekir. A1'den [[subspace|alt uzaylar]], [[basis|tabanlar]] ve [[linear-map|doğrusal dönüşümler]] gerekir. Bu kitaptan Bölüm 4'teki Gauss binom katsayıları ve [[q-binomial-theorem|q-binom teoremi]], Bölüm 7'deki kolyeler ve Bölüm 8'deki bağlantılı çizgeler gerekir.
