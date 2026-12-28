---
title: "Notlar"
source: content/N12-spectral-theory/05-stone-theorem/notes.md
source_hash: "d8f4b7dc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Stone, teoremi 1930'da duyurdu [@stone1930] ve ispatı 1932'de yayımladı [@stone1932b]. Aynı yıl yayımlanan kitabı, ispatın gerektirdiği sınırsız öz-eşlenik operatörler teorisini geliştirir [@stone1932]. Annals dergisinin aynı cildinde von Neumann, ayrılabilir bir uzay üzerindeki zayıf ölçülebilir bir üniter grubun kendiliğinden güçlü sürekli olduğunu, dolayısıyla teorem için ölçülebilirliğin yettiğini gösterdi [@vonneumann1932c]. Pozitif tanımlı fonksiyonlar üzerine Bochner teoremi de 1932'de çıktı [@bochner1932] ve @exr:ston-stone-announcement teoremi ondan elde eder.

Wiener, atomlar üzerine teoremi Fourier integrali üzerine kitabında, bir ölçünün Fourier-Stieltjes dönüşümü hakkında bir iddia olarak ispatladı [@wiener1933]. Ruelle onu, @exr:ston-ruelle alıştırmasındaki türden bir kompaktlık özelliği olan Hamilton operatörleri için, bağlı durumları ve saçılma durumlarını hareketleriyle nitelendirmekte kullandı [@ruelle1969]. Amrein ve Georgescu, kompakt bir $K$ operatörü için zaman ortalaması biçimini verdi [@amreingeorgescu1973]; Enss ise, kısa menzilli potansiyeller için asimptotik tamlık ispatında, teoremi saçılma teorisinin bir aracı yaptı [@enss1978]. Reed ve Simon teoreme bu dört yazarın adını verdi.

Matrisler için çarpım formülü Lie'ye kadar gider. Trotter onu, üreteçlerinin toplamı bir yarı grup üreten, bir Banach uzayı üzerindeki güçlü sürekli büzülme yarı grupları için ispatladı [@trotter1959]. Kato daha sonra @sec:ston-trotter kısmında ifade edilen, form toplamları için olan biçimi ispatladı [@kato1978]. Strang simetrik parçalanışı inceledi [@strang1968]. Cooper, izometrilerden oluşan her güçlü sürekli yarı grubun, bir üniter grup ile @exr:ston-half-line alıştırmasının kaydırmasının kopyalarının toplamı olduğunu gösterdi [@cooper1947].

## Buradan nereye

Bölüm 6 formlardan öz-eşlenik operatörler kurar ve $e^{-tA}$ ısı yarı gruplarını inceler; @prop:ston-euler ve @eq:ston-fractional bunların ilk araçlarıdır. Bölüm 7, @thm:ston-trotter teoreminin sınırsız $V$ için $-\Delta + V$'ye uygulanmasını sağlayan Kato-Rellich teoremini ispatlar. Bölüm 10, @prop:ston-dilation önermesinin genleşme grubunu virial teoremi için kullanır ve Bölüm 12, saçılma teorisini RAGE teoremi üzerine kurar.

## Başka kitaplar

[@reedsimon1972, Kısım VIII.4 ve VIII.8] Stone teoremini $\int f(t) U(t) x \, dt$ yumuşatılmış vektörleriyle ispatlar; Trotter çarpım formülünü de @thm:ston-trotter teoremindeki gibi ispatlar. [@reedsimon1979, Kısım XI.17] Enss yöntemini betimler ve RAGE teoremini Teorem XI.115 olarak ispatlar. [@teschl2014, Bölüm 5] Stone teoremini, RAGE teoremini ve Trotter formülünü birlikte, bu bölümün sırasına yakın bir sırayla işler. [@schmudgen2012, Bölüm 6] üniter grupları ve büzülme yarı gruplarını, öz tanım kümeleri için değişmez tanım kümesi ölçütüyle birlikte kapsar.

Mathlib'de Banach cebirlerinde `NormedSpace.exp` üstel fonksiyonu vardır; `selfAdjoint.expUnitary` bir C*-cebirinin öz-eşlenik bir elemanını $e^{ia}$ üniter elemanına gönderir ve değişmeli elemanlar için `Commute.expUnitary_add` grup yasası vardır; @exr:ston-exp-unitary ikisini de kullanır. Bunlar yalnızca sınırlı üreteçleri kapsar. Mathlib'de sınırsız üreteçli güçlü sürekli üniter gruplar ve Stone teoremi yoktur [@mathlib2026].
