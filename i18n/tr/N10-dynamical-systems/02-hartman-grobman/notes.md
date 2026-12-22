---
title: Notlar
source: content/N10-dynamical-systems/02-hartman-grobman/notes.md
source_hash: "ce3bf289"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Gabriel Koenigs 1884'te, çarpanı $\lambda$ olan ve $0 < |\lambda| < 1$ koşulunu sağlayan çeken bir sabit noktası bulunan analitik bir fonksiyonun, bu noktanın yakınında $z \mapsto \lambda z$ dönüşümüne eşlenik olduğunu ispatladı. Eşleniklik, $f^n(z)/\lambda^n$ ifadesinin limitidir [@koenigs1884]. Makalesi bir fonksiyonun yinelenmesini başlı başına bir konu olarak inceler ve karmaşık dinamiğin kaynaklarından biridir. Koenigs'in limitinin çözdüğü $\varphi \circ f = \lambda \varphi$ denklemi, onu daha önce yazmış olan Ernst Schröder'in adıyla sık sık anılır.

Topolojik teorem yetmiş beş yıl sonra, aynı anda iki taraftan geldi. D. M. Grobman 1959'da, sanal eksen üzerinde özdeğeri olmayan bir denge noktasının yakınında bir diferansiyel denklem sisteminin kendi doğrusal kısmına homeomorf olduğunu duyurdu [@grobman1959]. Philip Hartman 1960'ta aynı önermeyi dönüşümler ve akışlar için ispatladı. İspatı, hiperbolik bir doğrusal dönüşümün küçük Lipschitz pertürbasyonları hakkında bir lemmaya dayanır [@hartman1960]. Charles Pugh sonra @sec:hgr-theorem kısmındaki kısa ispatı verdi. Bu ispatta eşleniklik, sınırlı fonksiyonlar üzerindeki bir büzülme dönüşümünün sabit noktasıdır [@pugh1969].

Pürüzsüz doğrusallaştırma sorusu, özdeğerlerde rezonans olmadığında doğrusal olmayan terimleri derece derece ortadan kaldıran Poincaré'ye kadar gider. Shlomo Sternberg, rezonansı olmayan pürüzsüz büzülmeler için bu sürecin pürüzsüz bir eşlenikliğe yakınsadığını ispatladı [@sternberg1957] ve sonucu bir devam makalesinde bütün hiperbolik sabit noktalara genişletti. Michel Hénon, dönüşümünü 1976'da Lorenz denklemlerinin Poincaré dönüşümü için, bilgisayarın hızlıca yineleyebileceği bir model olarak ortaya koydu [@henon1976].

## Buradan nereye

@thm:hgr-hartman-grobman teoremindeki eşleniklik, yörüngeleri $p$ noktasına yakınsayan noktaların kümesini $E^s$ üzerine gönderir. Ama bu yalnızca bir homeomorfizmadır, bu yüzden o kümenin pürüzsüzlüğü hakkında bir şey söylemez. Bölüm 3, aynı türden ikinci bir büzülme akıl yürütmesiyle bu kümenin $E^s$'e teğet pürüzsüz bir manifold olduğunu, yani kararlı manifold olduğunu ispatlar. Bölüm 4, eşlenikliğin tekliğini ve sürekli bağımlılığını yapısal kararlılığa çevirir: hiperbolik bir sabit nokta, dönüşümün küçük pertürbasyonları altında türünü korur. Bir özdeğer birim çembere ulaştığında teorem geçersiz olur ve Bölüm 5 o zaman ortaya çıkan çatallanmaları inceler. @sec:hgr-not-smooth kısmındaki rezonanslar Bölüm 5'teki normal biçimlerde geri döner, Koenigs'in fonksiyonu da Bölüm 13'teki karmaşık dinamikte geri döner.

## Başka kitaplar

[@palis1982, Bölüm 2], Hartman-Grobman teoremini ve kararlı manifold teoremini dönüşümler ve akışlar için burada olduğu gibi bir kesme fonksiyonu ve bir büzülme ile ispatlar. [@teschl2012, Bölüm 9], teoremi akışlar için diferansiyel denklemler konusundaki bir yüksek lisans dersi düzeyinde ispatlar. [@devaney2003], ilk kesiminde doğru üzerindeki dönüşümler için hiperbolikliği, ondan sonra da Hénon dönüşümü dâhil düzlem dönüşümlerinin dinamiğini ele alır.

Mathlib'de Hartman-Grobman teoremi de Koenigs doğrusallaştırması da yoktur [@mathlib2026]. Doğrusal kısmın bileşenleri vardır: bir Banach cebirinin bir elemanının `spectrum` kümesi, `spectralRadius` ve @thm:hgr-adapted-norm içindeki uyarlanmış normu veren Gelfand formülü `spectrum.pow_nnNorm_pow_one_div_tendsto_nhds_spectralRadius`. Büzülme dönüşümü teoremi `ContractingWith.fixedPoint` ile verilir. Sınırlı sürekli fonksiyonların uzayı `BoundedContinuousFunction`'dır ve hedef uzay tam olduğunda tamdır. @exr:hgr-lean, `Matrix.det_fin_two_of` ve `Matrix.trace_fin_two_of` kullanır.
