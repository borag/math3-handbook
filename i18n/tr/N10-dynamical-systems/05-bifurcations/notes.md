---
title: Notlar
source: content/N10-dynamical-systems/05-bifurcations/notes.md
source_hash: "77bcbd61"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

1885'te Poincaré, dönen bir akışkanın denge şekillerinin dönme hızı arttıkça nasıl değiştiğini inceledi. İki şekil ailesinin buluştuğu noktalar için “bifurcation” (çatallanma) sözcüğünü ortaya attı [@poincare1885a]. Normal biçim teoremi, @thm:bif-normal-form, onun tezinden ve diferansiyel denklemler üzerindeki sonraki çalışmalarından gelir. Andronov ve Gorki'deki okulu, 1930'larda düzlemde periyodik yörüngelerin doğuşunu inceledi. Kitapları [@andronov1966], düzlemsel sistemlerin Hopf çatallanmasını Lyapunov katsayısı ve subkritik durumla birlikte içerir.

Hopf, teoremi 1942'de herhangi bir boyutta analitik sistemler için ispatladı [@hopf1942]. Marsden ve McCracken onun makalesini çevirdi, teoremi merkez manifoldu yardımıyla düzleme indirgedi ve kararlılığı belirleyen katsayının formülünü verdi [@marsden1976]. Bir dönüşümün sabit noktasından değişmez bir kapalı eğrinin çatallanması 1959'da Neimark tarafından bulundu [@neimark1959] ve 1965'te Sacker tarafından ayrıntılı olarak ispatlandı [@sacker1965]. Guckenheimer ve Holmes [@guckenheimer1983] ile Kuznetsov [@kuznetsov2004], bu bölümün normal biçimlerini ve testlerini standart bir araç takımı hâline getirdi.

## Buradan nereye

Bölüm 6, @sec:bif-neimark-sacker içindeki değişmez çember üzerindeki hareketi inceler ve onun dilleri, dönme sayısının kilitlendiği aralıklardır. Bölüm 7, lojistik dönüşümün ilk flipten sonraki fliplerini, periyot ikilenmesi çağlayanına ve onun Feigenbaum sabitlerine kadar izler. @sec:bif-global içindeki homoklinik yörüngeler, Bölüm 3'teki transversal homoklinik noktaların düzlemsel gölgesidir. Daha yüksek boyutlarda bir eyer-odağın homoklinik yörüngesi bir at nalı getirir ve Bölüm 9 bunu kurar.

## Başka kitaplar

[@kuznetsov2004, Bölüm 3 ve 4], katlanma, flip, Hopf ve Neimark-Sacker teoremlerini aynı testlerle ispatlar ve katsayıların formüllerini herhangi bir boyutta verir. [@guckenheimer1983, Bölüm 3], normal biçimleri ve eş boyutu bir olan çatallanmaları @eq:bif-lyapunov-coefficient içindeki Lyapunov katsayısıyla birlikte ele alır. [@strogatz2018, Bölüm 3 ve 8], daha alt düzeyde pek çok uygulama içerir.

Mathlib'de çatallanma teorisi, vektör alanlarının normal biçimleri ve Lyapunov katsayıları yoktur [@mathlib2026]. Mathlib'de kapalı fonksiyon teoremi vardır: `ImplicitFunctionData` ve `HasStrictFDerivAt.implicitFunction`. Eyer-düğüm teoremi buradan başlardı. @exr:bif-lean ise @prop:bif-logistic-flip içinde kullanılan lojistik dönüşümün sabit noktaları formülünü Lean'de ispatlar.
