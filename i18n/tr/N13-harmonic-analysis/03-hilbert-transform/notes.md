---
title: "Notlar"
source: content/N13-harmonic-analysis/03-hilbert-transform/notes.md
source_hash: "3e5df9e3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

$\frac{1}{i - j}$ ve $\frac{1}{i + j}$ matrisleri, sonsuz sayıda değişkenli sınırlı formları inceleyen Hilbert'in adını taşır [@hilbert1906]. Schur ikisinin de sınırlı olduğunun yeni bir ispatını verdi ve $\frac{1}{i + j}$ için en iyi sabitin $\pi$ olduğunu gösterdi [@schur1911]. Kolmogorov eşlenik fonksiyon için zayıf sınırı 1925'te ispatladı [@kolmogorov1925]. İspatı dolaylıdır. Böyle bir sabit olmasaydı, uygun fonksiyonların bir toplamı Privalov'un, eşlenik fonksiyonun sınırda hemen her yerde limitleri olduğunu söyleyen teoremiyle çelişirdi. @exr:hht-kolmogorov-proof alıştırmasındaki, analitik fonksiyonlarla yapılan ispat başka bir ispattır. M. Riesz teoremini 1928'de, eşlenik fonksiyon için ve doğru için yayımladı [@riesz1928]. İspatı analitik fonksiyonların kuvvetlerini kullanır. Titchmarsh'ın kitabında doğru üzerindeki teorinin tam bir anlatımı vardır [@titchmarsh1937]. Cotlar eşitsizliği 1955'ten [@cotlar1955], gösterge fonksiyonları için kesin yasa Stein ve Weiss'tandır [@steinweiss1959]. Pichorides, Riesz teoreminin en iyi sabitlerini 1972'de buldu [@pichorides1972].

Rademacher [@rademacher1922] ve Menshov [@menshov1923] ortogonal seriler üzerine olan teoremi ispatladılar. Kolmogorov 1923'te, Fourier serisi hemen her yerde ıraksayan integrallenebilir bir fonksiyon kurdu [@kolmogorov1923]. Carleson 1966'da bunun $L^2$'de olamayacağını ispatladı [@carleson1966] ve Hunt sonucu $p > 1$'e genişletti [@hunt1968]. Fefferman [@fefferman1973] ve Lacey ile Thiele [@laceythiele2000] yeni ispatlar verdiler.

## Buradan nereye

İyi ve kötü parçaya ayırma, kesilmeler ve Cotlar eşitsizliği Bölüm 4'te $\mathbb{R}^n$'deki çekirdekler için geri gelir. Bölüm 5, frekansları dyadik bloklara ayırmak için $S_R$'nin sınırlarını kullanır. Bölüm 7'de $H$, $L^\infty$'u sınırlı ortalama salınımlı fonksiyonların uzayına götürür ve bu, @cor:hht-exponential sonucunu tamamlar. Bölüm 9'da Lebesgue ölçüsünün yerini ağırlıklar alır.

## Başka kitaplar

[@duoandikoetxea2001, Bölüm 3] ve [@grafakos2014, Kısım 5.1] doğru üzerindeki dönüşümü ele alır. [@katznelson2004, Bölüm III] çember üzerindeki eşlenik fonksiyonu, [@titchmarsh1937, Bölüm V] ise Hilbert dönüşümlerini klasik yöntemlerle ele alır.

Mathlib'de Hilbert dönüşümü yoktur [@mathlib2026]. Ilımlı distribüsyonlar için Fourier çarpanları vardır, dolayısıyla $L^2$ üzerindeki operatör orada tanımlanabilir. Bu bölümün teoremleri orada yoktur.
