---
title: Notlar
source: content/T4-elliptic-curves/05-two-descent/notes.md
source_hash: "4d045532"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Fermat'nın, kenarları rasyonel olan hiçbir dik üçgenin alanının bir kare olmadığını göstermek için kullandığı iniş yöntemi, bu bölümün atasıdır. Weil, bu yöntemin izini Fermat'nın mektuplarından Euler ve Lagrange'a kadar sürer [@weil1984]. Modern terimlerle Fermat, @prop:tdsc-x3-minus-x içindeki gibi $E_1$ üzerinde bir iniş hesapladı.

Ernst Selmer, $ax^3 + by^3 + cz^3 = 0$ kübiklerini iniş yoluyla inceledi ve büyük tablolar hesapladı [@selmer1951]. $3x^3 + 4y^3 + 5z^3 = 0$ denkleminin her yerde yerel olarak noktaları olduğunu ama $\mathbb{Q}$ üzerinde hiç noktası olmadığını buldu. Lind ve Reichardt, aynı özelliğe sahip dördüncü dereceden $2w^2 = u^4 - 17v^4$ denklemini on yıl önce bulmuştu. Cassels, bu türden örtülerin grubunu inceledi ve onun için Ш harfini getirdi. Kısa kitabı teoriyi bu bölümün düzeyinde geliştirir [@cassels1991].

Birch ve Swinnerton-Dyer, Cambridge'deki EDSAC 2 bilgisayarında 2-inişi programladılar [@birch1963]. Onların rank tabloları, mod $p$ nokta sayılarının yanına konunca Bölüm 12'deki sanıya yol açtı. Cremona; inişi, yükseklikleri ve modüler sembolleri algoritmalara dönüştürdü ve küçük kondüktörlü her eğriyi tablolaştırdı [@cremona1997].

## Buradan nereye

Bölüm 6, @sec:tdsc-examples kısmının $p = 7$ ve $p = 11$ için yaptığı gibi, sonlu cisimler üzerindeki noktaları sayar ve Hasse sınırını ispatlar. Bölüm 11, $E_n$ eğrilerine Tunnell teoremiyle döner; bu teorem $n = 17$ durumunu çözer. Bölüm 12, rankı ve Ш grubunun mertebesini öngören Birch ve Swinnerton-Dyer sanısını ifade eder. T16, Selmer grubunu ve Ш grubunu herhangi bir sayı cismi üzerinde Galois kohomolojisiyle tanımlar.

## Başka kitaplar

[@silvermantate2015, Bölüm 3], rankları 2-izojeni ile hesaplar ve $y^2 = x^3 + px$ eğrilerini çözer. [@silverman2009, Bölüm X], iniş konusunu Selmer grubu ve Ш ile birlikte genel olarak ele alır ve @sec:tdsc-local kısmında kullanılan yerel görüntüleri verir. [@cassels1991], tam 2-inişi ve örtüler teorisini verir. [@cremona1997], algoritmaları modern programların kullandığı biçimde anlatır.

Mathlib'de [@mathlib2026], kökleri $e_i$ olan kübik `WeierstrassCurve.twoTorsionPolynomial` ile gösterilir. @prop:tdsc-local-test içindeki kalanlar `ZMod` ve `legendreSym` kullanır; $\mathbb{Q}_p$ ise `Padic` ile gösterilir. İniş dönüşümü, örtüler ve Selmer grubu henüz Mathlib'de yoktur.

## Bağlantılar

T1, Bölüm 1, $p$-adik testlerin motoru olan Hensel yükseltmesini (@thm:zn-hensel) verir. T1, Bölüm 3, Legendre sembolünü (@def:qres-legendre) ve mod $2^k$ karelerini (@prop:qres-mod-2k) verir. T1, Bölüm 9, koniklere ilişkin Legendre teoremini (@thm:dio-legendre) ispatlar; bu teorem, @sec:tdsc-selmer kısmındaki örtüler için geçersiz kalan Hasse ilkesidir. N3, Bölüm 3, $p$-adik sayıları (@def:cmpl-p-adic-numbers) kurar. Bu cildin Bölüm 4'ü, @thm:tdsc-rank-formula teoreminin kullandığı Mordell teoremini (@thm:mord-mordell) ve @sec:tdsc-isogeny kısmının dayandığı indeks formülünü (@prop:mord-index-formula) ispatlar.
