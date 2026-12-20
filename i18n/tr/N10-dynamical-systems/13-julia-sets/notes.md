---
title: Notlar
source: content/N10-dynamical-systems/13-julia-sets/notes.md
source_hash: "748ba3ad"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Cayley 1879'da, Newton yönteminin verilen bir karmaşık başlangıç noktasından bir polinomun hangi köküne ulaştığını sordu, ikinci dereceden durumu çözdü ve üçüncü dereceden durumu zor buldu [@cayley1879]. Böttcher 1904'te, $\infty$ yakınında bir polinomun bir kuvvet dönüşümüne eşlenik olduğunu gösterdi [@bottcher1904]. Yineleme teorisi, Julia'nın [@julia1918] ve Fatou'nun [@fatou1919] makaleleriyle başladı. Araç olarak Montel'in normal aileleri kullanıldı. Julia makalesini Paris Akademisi'nin 1918 Büyük Ödülü için yazdı. İkisi de tamamen değişmezliği, iten çevrimlerin ve geri yörüngelerin yoğunluğunu, her çeken çevrimin bir kritik noktayı çektiğini ve @thm:jul-dichotomy ikiliğini ispatladı. Ödülü Julia'nın makalesi kazandı. Fatou'nun üç uzun bölümden oluşan çalışması aynı sıralarda yayımlandı ve ikisi aynı sonuçların birçoğuna birbirinden bağımsız olarak ulaşmıştı. Montel'in alınmayan değerler üzerine teoremi, onlara Julia kümesini büyük yapan aracı verdi. Konu bundan sonra altmış yıl uykuda kaldı. Bilgisayar resimleri onu uyandırdı: Brooks ve Matelski 1978'de parametre kümesini çizdi [@brooks1981], Mandelbrot 1980'de onu çizdi ve inceledi [@mandelbrot1980]. Douady ve Hubbard, $M$'nin bağlantılı olduğunu ispatladı ve Orsay notlarında onun kombinatoriğini kurdu [@douady1982; @douady1984]. Shishikura, $\partial M$'nin boyutunun $2$ olduğunu ispatladı [@shishikura1998] ve Klebanoff, sivri ucun yakınındaki kaçış sayılarında görülen $\pi$'nin nedenini açıkladı [@klebanoff2001].

## Buradan nereye

N41, Holomorf Dinamik, N29'un araçlarıyla Riemann küresi üzerindeki rasyonel dönüşümleri ele alır. Orada Böttcher koordinatları ve dış ışınlar $J_c$ ve $M$'yi betimler, Sullivan teoremi Fatou kümesinin her bileşeninin eninde sonunda periyodik olduğunu söyler ve $M$'nin yerel bağlantılılığı üzerine açık soru yeniden karşımıza çıkar.

## Başka kitaplar

[@devaney2003], kuadratik aileyi gerçek ve karmaşık durumda bu bölümün düzeyinde işler. [@carleson1993] kısa bir yüksek lisans dersidir, [@milnor2006] ise bu konunun standart kitabıdır. İkisi de @thm:jul-dichotomy ve Montel'in alınmayan değerler üzerine teoremini ispatlar.

Mathlib'de [@mathlib2026], `Function.IsFixedPt` bir sabit noktadır ve `Function.IsFixedPt.iterate` onu yinelemeler altında sabit tutar. `Function.iterate_add_apply` ise $f^{m+n}$'yi ayırır (@exr:jul-lean). `Polynomial.Chebyshev.T_two` ve `Polynomial.Chebyshev.T_mul`, @thm:jul-chebyshev arkasındaki Chebyshev polinomlarını verir ve `Polynomial.newtonMap`, son kısımdaki Newton dönüşümüdür. Julia kümeleri, Mandelbrot kümesi ve Fatou kümesi henüz Mathlib'de yoktur.
