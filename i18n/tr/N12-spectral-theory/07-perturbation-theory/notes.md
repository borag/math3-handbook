---
title: "Notlar"
source: content/N12-spectral-theory/07-perturbation-theory/notes.md
source_hash: "b3f5aef4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Schrödinger, kuantum mekaniğinin pertürbasyon serisini 1926'daki makale dizisinin üçüncüsünde ortaya koydu ve hidrojenin Stark etkisini onunla hesapladı [@schrodinger1926c]. Rellich, 1937'de başlayan beş makalede seriyi kesin bir temele oturttu [@rellich1937]. Birincisi sınırlı operatörlerin analitik ailelerini ele alır ve daha sonraki bir parçada @thm:krel-kato-rellich teoreminin göreli sınır koşulu bulunur. Kato, rezolventin çevre integralleriyle, serinin yakınsaması için koşulları ve yakınsaklık yarıçapı için bir alt sınırı verdi [@kato1949b]. 1951'de atomların Hamilton operatörlerinin öz-eşlenik olduğunu, bugün kendisinin ve Rellich'in adını taşıyan teoremle gösterdi [@kato1951]. Hardy eşitsizliğinin ayrık biçimini 1920'de ispatladı ve integraller için olan biçimini ifade etti [@hardy1920]; bunun ispatı ve $\mathbb{R}^n$'deki biçimi daha sonra geldi. Bender ve Wu, anharmonik serinin büyümesini 1969'da buldular [@benderwu1969]. Simon'ın derlemesi [@simon1991], Rellich'ten sonraki elli yılın hikâyesini anlatır.

## Buradan nereye

Bölüm 8, @eq:krel-anharmonic operatörü olan $H(\beta)$'nın rezolventinin kompakt olduğunu ispatlar ve $-\Delta + V$'nin, göreli kompakt pertürbasyonlar altında değişmeyen esas spektrumunu inceler. Bölüm 10 hidrojenin bağlı durumlarını bulur. C14 cildi, @exr:krel-atoms alıştırmasını atomlar ve moleküller için kullanır. Trotter formülü (@thm:ston-trotter), @thm:krel-kato teoreminin potansiyelleri için $-\Delta + V$'ye uygulanır.

## Başka kitaplar

[@kato1966, Bölüm IV, V, VII ve VIII] standart kaynaktır; analitik aileler VII'de, asimptotik seriler ve rezolvent yakınsaması VIII'dedir. [@reedsimon1975, Kısım X.2 ve X.4] Kato-Rellich ve KLMN teoremlerini ispatlar ve onları Schrödinger operatörlerine uygular; [@reedsimon1978, Bölüm XII] ise analitik aileleri, anharmonik salınıcıyı ve Stark etkisini ele alır. [@teschl2014], göreli sınırları ve rezolvent yakınsamasını Bölüm 6'da, aralarında hidrojenin de bulunduğu tek parçacıklı Schrödinger operatörlerini Bölüm 10'da işler.

Mathlib'de kompakt operatörler, `IsCompactOperator`, ve Banach cebirlerindeki `spectrum.subset_closedBall_norm` spektral sınırı vardır. Göreli sınırlı sınırsız operatörler, kapalı operatörler için Riesz izdüşümleri ve Kato-Rellich teoremi yoktur [@mathlib2026]. @exr:krel-lean-step, @prop:krel-relative-resolvent önermesinin 1. maddesinin arkasındaki gerçek sayılar eşitsizliğini ispatlar.
