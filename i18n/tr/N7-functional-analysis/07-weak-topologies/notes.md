---
title: "Notlar"
source: content/N7-functional-analysis/07-weak-topologies/notes.md
source_hash: "08faa919"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Hilbert, zayıf yakınsamayı 1906'da, integral denklemler üzerine dördüncü bildirisinde, sonsuz çoklukta değişkenli sınırlı formlar için kullandı [@hilbert1906]. Riesz 1909'da $C[a, b]$ üzerindeki sınırlı fonksiyonellerin Stieltjes integralleri olduğunu gösterdi [@riesz1909]; böylece Kısım 7.4'ün zayıf-yıldız yakınsaması, sınırlı değişimli fonksiyonların bir yakınsaması oldu. Helly 1912'de, monoton fonksiyonların sınırlı bir dizisinin her noktada yakınsayan bir alt dizisi olduğunu ispatladı [@helly1912]. Riesz teoremiyle birlikte bu, $C[a, b]^*$ için @prop:wtop-sequential önermesinin bir biçimidir.

Banach'ın 1932 tarihli kitabı dizilerin zayıf yakınsamasını ve fonksiyonellerin zayıf-yıldız yakınsamasını inceledi ve ayrılabilir bir uzay üzerindeki fonksiyonellerin sınırlı bir dizisinin zayıf-yıldız yakınsak bir alt dizisi olduğunu ispatladı [@banach1932]. Mazur 1933'te kapalı dışbükey kümelerin dışlarındaki noktalardan ayrıldığını ispatladı ve kapalı dışbükey kümeler için sonuçlarını çıkardı [@mazur1933]. Tychonoff 1935'te kompakt uzayların her çarpımının kompakt olduğunu gösterdi [@tychonoff1935].

Goldstine 1938'de yuvarın görüntüsünün ikinci dualin yuvarında zayıf-yıldız yoğun olduğunu ispatladı [@goldstine1938]. Alaoglu 1940'ta dual yuvarın zayıf-yıldız kompakt olduğunu ispatladı [@alaoglu1940]. Krein ve Milman aynı yıl, bir dual uzaydaki zayıf-yıldız kompakt dışbükey bir kümenin, uç noktalarının kapalı dışbükey örtüsü olduğunu ispatladı [@kreinmilman1940]. De Branges, Stone-Weierstrass teoreminin Kısım 7.7'deki ispatını 1959'da verdi [@debranges1959].

## Buradan nereye

Bölüm 9, kompakt bir operatörün zayıf yakınsak dizileri normda yakınsayan dizilere gönderdiğini gösterir. Bölüm 11, değişmeli bir Banach cebirinin karakterlerinin kümesine zayıf-yıldız topolojisini verir ve Banach-Alaoglu teoremi onu kompakt bir uzay yapar. Bölüm 12, zayıf ve zayıf-yıldız topolojileri yerel dışbükey uzayların arasına yerleştirir.

Kısım 7.5'in değişmez ölçüleri N16'nın ergodik teorisini başlatır. Kısım 7.6'nın doğrudan yöntemi, N11'in eliptik denklemlerinin zayıf çözümlerine doğru bir ilk adımdır.

## Başka kitaplar

[@brezis2011, Bölüm 3] zayıf ve zayıf-yıldız topolojileri, Banach-Alaoglu teoremini, refleksif ve ayrılabilir uzayları ve Mazur lemmasını, minimizasyona uygulamalarıyla birlikte ele alır. [@folland1999, Kısım 5.4], Alaoglu teoremini Kısım 7.5'teki gibi Tychonoff teoremiyle ispatlar. [@albiackalton2016, Bölüm 2] $\ell^1$ üzerine Schur teoremini ispatlar.

Mathlib'de bir uzayın zayıf topolojisi `WeakSpace`, dualin zayıf-yıldız topolojisi `WeakDual` olarak vardır [@mathlib2026]. Banach-Alaoglu teoremi `WeakDual.isCompact_closedBall`'dır; kutupsal biçimi `WeakDual.isCompact_polar`, kutupsal küme de `WeakDual.polar`'dır. Ayrılabilir bir uzay için `WeakDual.isSeqCompact_closedBall`, @prop:wtop-sequential önermesinin dizisel kompaktlığını verir. Kapalı dışbükey örtü `closedConvexHull`, bir kümenin uç noktaları `Set.extremePoints`'tir. Krein-Milman teoremi `closure_convexHull_extremePoints`'tir; bir uç noktanın varlığı için `IsCompact.extremePoints_nonempty` vardır. Mathlib onu her yerel dışbükey Hausdorff uzayında ifade eder ve bu, @thm:wtop-krein-milman teoreminin iki durumunu da içerir.
