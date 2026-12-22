---
title: "Matris olarak veri"
source: content/C5-data-analysis/01-data-as-matrices/index.md
source_hash: "844d4f65"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir kuşun ölçümleri türünü ele verebilir mi? @fig:dmx-opening, üç türden 342 pengueni gaga uzunluğuna ve yüzgeç uzunluğuna göre çizer. Üç grup ortaya çıkar ve kuş başına iki sayı onları neredeyse ayırır. Dört ölçümün hepsini kullanmak, hem de iyi kullanmak için önce kuşları bir matrise dönüştürmeli ve bu matrisin satırlarını nasıl karşılaştıracağımıza karar vermeliyiz.

::: figure fig:dmx-opening {fig=c5-dmx-opening width=0.85}
Dört vücut ölçümünün hepsi bilinen 342 Palmer pengueni, gaga uzunluğu ve yüzgeç uzunluğu düzleminde. Adelie kuşlarının (151, dolu noktalar) gagaları kısadır, Chinstrap kuşlarının (68, içi boş noktalar) gagaları uzun, yüzgeçleri kısadır, Gentoo kuşlarının (123, çarpılar) ise hem gagaları hem yüzgeçleri uzundur.
:::

Bu bölüm bir veri tablosunu kitabın yöntemleri için hazırlar. Bir satır bir nesne, bir sütun bir değişkendir. Veri matrisini, merkezlenmiş veriyi ve örneklem kovaryansını A1'den anımsar ve cildin dokuz veri kümesiyle tanışırız. Nitel değişkenler gösterge sütunlarına dönüşür ve göstergelerin fazlası bir tasarım matrisini rank eksikli yapar. Ölçekleme temel bileşenleri değiştirir, korelasyon matrisi ise ölçeklemeyi görmez. Sonra satırlar arasındaki uzaklıklar gelir: Öklid, Manhattan ve Mahalanobis uzaklıkları ve $X X^{\mathsf T}$ Gram matrisinin verdiği, uzaklıkların karelerinin matrisi. Ardından eksik değerleri, çok boyutun tuhaf geometrisini ve bir tabloya bakmanın üç yolunu ele alırız. Programlar `examples/C5/dataset` ve `examples/C5/describe` içindedir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- cildin dokuz veri kümesini yüklemek ve her birinin bir satırının ve bir sütununun ne anlama geldiğini söylemek;
- nitel değişkenleri göstergelerle kodlamak ve sabit terimli bir tasarım matrisinin ne zaman rank kaybettiğini ispatlamak;
- veriyi standartlaştırmak, örneklem korelasyon matrisini hesaplamak ve ölçeklemenin temel bileşenleri ne zaman değiştirdiğini söylemek;
- Öklid, Manhattan, kosinüs ve Mahalanobis uzaklıklarını hesaplamak, veriyi beyazlatmak ve uzaklıkların bütün karelerini Gram matrisinden elde etmek;
- eksik verinin mekanizmalarını adlandırmak ve ortalama atamanın varyansa etkisini hesaplamak;
- uzaklıkların yüksek boyutta yoğunlaştığını ispatlamak ve bir serpilme grafiği matrisini, bir paralel koordinat grafiğini ve bir korelasyon ısı haritasını okumak.

## Ön koşullar

A1 Bölüm 14'ten: [[data-matrix|veri matrisi]], [[centred-data|merkezlenmiş veri]] ve [[sample-covariance|örneklem kovaryansı]] (@def:centred-data, @def:sample-covariance). Yine oradan: $S$'nin pozitif yarı tanımlı olduğunu söyleyen teorem (@thm:covariance-psd) ve temel bileşenler (@thm:pca-variance). P1'den: [[correlation|korelasyon]] ve Chebyshev eşitsizliği (@thm:chebyshev-inequality). P2 Bölüm 1'den: [[median-absolute-deviation|ortanca mutlak sapma]] (@def:desc-mad) ve örneklem korelasyonu $r$. P2 Bölüm 2'den: bir rastgele vektörün [[covariance-matrix|kovaryans matrisi]] (@sec:sdist-mvn). P2 Bölüm 10'dan: [[design-matrix|tasarım matrisi]] (@def:ols-design-matrix) ve bir göstergenin fazla olduğu tuzak (@pit:ols-dummy-trap).
