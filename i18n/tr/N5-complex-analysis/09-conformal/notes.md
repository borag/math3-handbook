---
title: Notlar
source: content/N5-complex-analysis/09-conformal/notes.md
source_hash: "db134629"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

August Ferdinand Möbius, 1855 tarihli *Theorie der Kreisverwandtschaft* adlı eserinde düzlemin çemberleri çemberlere götüren dönüşümlerini inceledi [@mobius1855]. Bu dönüşümlerin bileşke altında kapalı olduğunu ve dört noktanın çapraz oranını koruduğunu buldu. Bernhard Riemann, 1851 tarihli tezinde konform dönüşümleri karmaşık analizin bir parçası yaptı [@riemann1851]. Birden fazla sınır noktası olan her basit bağlantılı bölgenin diske konform denk olduğunu ileri sürdü. Bu, Bölüm 10'daki teoremdir. İspatı Dirichlet ilkesini kullandı ve sonradan onarılması gerekti.

Elwin Bruno Christoffel [@christoffel1867] ve Hermann Amandus Schwarz [@schwarz1869], yarı düzlemin çokgenler üzerine dönüşümlerini yaklaşık aynı zamanda buldu. Schwarz, @thm:conf-schwarz-lemma ile gösterilen lemmayı bire bir dönüşümler için, konform dönüşümler üzerindeki çalışmasında bir adım olarak ispatladı. Constantin Carathéodory onu genel biçimiyle ifade etti ve ona adını verdi [@caratheodory1912]. Georg Pick onu @thm:conf-schwarz-pick ile gösterilen değişmez biçimde yazdı [@pick1916].

## Buradan nereye

Bölüm 10, $\mathbb{C}$ dışındaki her basit bağlantılı bölgenin diske konform denk olduğunu ispatlar. Schwarz lemması, $f(a) = 0$ ve $f'(a) > 0$ olduğunda dönüşümü tek yapar. Dönüşümün var olduğunun ispatı ise @thm:conf-schwarz-lemma içindeki ekstremal özelliği kullanır. Bölüm 8, @thm:conf-schwarz-christoffel ile gösterilen taslağın kullandığı yansıma ilkesini ispatlar ve diskte Dirichlet problemini çözer. @cor:conf-dirichlet-transfer bu çözümü başka bölgelere taşır. Bölüm 13, @eq:conf-rectangle ile gösterilen integralin tersini alır ve Jacobi'nin eliptik fonksiyonlarını elde eder. G2 hiperbolik düzlemi ele alır. @def:conf-hyperbolic-distance ile gösterilen disk, onun modellerinden biridir.

## Başka kitaplar

[@ahlfors1979, Bölüm 3] konformluğu, Möbius dönüşümlerini, çapraz oranı, simetriyi ve bu bölümün temel dönüşümlerini ele alır. [@ahlfors1979, Bölüm 6] Schwarz-Christoffel formülünü ispatlar. [@steinshakarchi2003, Bölüm 8] Schwarz lemmasını ispatlar, diskin ve yarı düzlemin otomorfizmalarını bulur ve dikdörtgenin dönüşümünü hesaplar. [@needham2023] Möbius dönüşümlerinin geometrisini, türleriyle ve @exr:conf-lorentz ile gösterilen Lorentz dönüşümleriyle bağlantısıyla birlikte çizer. Tobin Driscoll ile Lloyd Trefethen'in kitabı [@driscolltrefethen2002], @sec:conf-schwarz-christoffel ile gösterilen parametre probleminin sayısal çözümünü ele alır. Mathlib'de @def:conf-conformal `ConformalAt`, @thm:conf-holomorphic-conformal ise `DifferentiableAt.conformalAt` adını taşır. Disk `Complex.UnitDisc`, üst yarı düzlem `UpperHalfPlane` adını taşır. Schwarz lemması `Complex.norm_le_norm_of_mapsTo_ball` ve `Complex.norm_deriv_le_one_of_mapsTo_ball` adlarını taşır [@mathlib2026]. Çapraz oran, @thm:conf-disc-automorphisms, @thm:conf-schwarz-pick, @thm:conf-types ve @thm:conf-schwarz-christoffel, Mathlib'de bu biçimlerde yoktur.
