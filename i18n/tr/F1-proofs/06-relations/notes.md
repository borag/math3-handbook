---
title: Notlar
source: content/F1-proofs/06-relations/notes.md
source_hash: "26a3cf98"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Bağıntılar mantığa on dokuzuncu yüzyılda girdi. Aristoteles'in eski mantığı, “bütün insanlar ölümlüdür” gibi tek bir özne ve tek bir özellik içeren önermeleri ele alıyordu. Augustus De Morgan 1860'ta bu mantığın “$a$, $b$'nin erkek kardeşidir” gibi önermeleri işleyemediğini savundu ve bir bağıntılar mantığı başlattı. Charles Sanders Peirce ile Ernst Schröder bu mantığı daha da geliştirdi. Bir bağıntıyı, bu bölümün yaptığı gibi, tersi ve bileşkesi olan bütün bir nesne olarak ele aldılar.

Denklik bağıntıları, adı konmadan çok önce kullanılıyordu. Carl Friedrich Gauss, 1801 tarihli sayı teorisi kitabında denklikleri ve $a \equiv b \pmod{n}$ gösterimini ortaya koydu ve sınıflarla, sayılarla hesap yapar gibi hesap yaptı. Yüzyılın ilerleyen yıllarında Richard Dedekind yeni sayı sistemlerini nesne kümeleri olarak kurdu. Gottlob Frege ise bir topluluğun sayısını “birebir eşleştirilebilir” denklik bağıntısıyla tanımladı. Tam sayıların doğal sayı ikililerinden, rasyonel sayıların da tam sayı ikililerinden kurulması yirminci yüzyılın başında olağan hâle geldi. Halmos, bağıntıları, denklik bağıntılarını ve bölüntüleri birkaç sayfada kümeler olarak sunar [@halmos1960, Kısım 7].

Sıralı kümeler, Felix Hausdorff'un 1914 tarihli küme teorisi kitabıyla başlı başına bir konu oldu. Bu kitap kısmi ve tam sıralamaları genel olarak inceledi. @sec:orders-hasse kısmındaki diyagramlar, bunları cebirde kullanan Helmut Hasse'nin adını taşır; benzer çizimler ondan önce de görülmüştü. Edward Szpilrajn 1930'da her kısmi sıralamanın bir tam sıralamaya genişletilebileceğini ispatladı [@szpilrajn1930]. Bu, @exr:rel-szpilrajn alıştırmasındaki sonuçtur. Sonsuz kümeler için ispatı seçim aksiyomunu kullanır. En küçük üst sınır genel teoriden daha eskidir: Dedekind'in 1872'deki gerçek sayı kuruluşu, boş olmayan ve üstten sınırlı her gerçek sayı kümesinin bir en küçük üst sınırı olduğu özelliğine dayanır.

## Buradan nereye

Denklik bağıntıları ve bölüm kümeleri serinin ilerleyen her kesiminde yeniden karşımıza çıkar. Bölüm 9 denklikleri inceler ve $\mathbb{Z}_n$ içinde hesap yapar. Bölüm 10, kümelerin büyüklüklerini karşılaştırmak için “bir birebir örten fonksiyon vardır” bağıntısını kullanır. Bölüm 11 ise @sec:quotient-sets kısmında başlayan $\mathbb{Z}$ ve $\mathbb{Q}$ kuruluşunu tamamlar. Doğrusal cebirde, bir vektör uzayının bir alt uzaya göre bölüm uzayı ve matrislerin satır denkliği denklik bağıntılarıdır. Cebirde bölüm grupları ve bölüm halkaları $\mathbb{Z}_n$'yi genelleştirir. Analiz cildi en küçük üst sınırdan başlar: $\mathbb{R}$'yi, üstten sınırlı her boş olmayan kümenin bir supremumu olduğu tam ve sıralı bir cisim olarak tanımlar.

## Başka kitaplar

Velleman'ın “How to Prove It” kitabında sıralama bağıntılarını, kapanışları ve denklik bağıntılarını içeren uzun bir bağıntılar bölümü ve çok sayıda alıştırma vardır [@velleman2019]. Hammack'in ücretsiz “Book of Proof” kitabı bağıntıları, denklik sınıflarını ve bölüntüleri Bölüm 11'de, çok sayıda çizimli kısa kısımlarla ele alır [@hammack2018]. Halmos'un “Naive Set Theory” kitabı bağıntıları, bölüntüleri ve sıralamaları küme aksiyomlarından tanımlar [@halmos1960]. Lean'de Mathlib, denklik bağıntıları ve bölüm kümeleri için `Equivalence`, `Setoid` ve `Quotient` yapılarını, sıralamalar için `PartialOrder` ve `LinearOrder` yapılarını, @sec:upper-bounds kısmındaki fikirler için de `upperBounds`, `IsLUB` ve `IsLUB.unique` adlarını içerir [@mathlib2026].
