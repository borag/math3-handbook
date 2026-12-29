---
title: "Notlar"
source: content/N23-special-functions-asymptotics-approximation/04-tauberian-theorems/notes.md
source_hash: "fe9f6358"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Alfred Tauber iki teoremini 1897'de, beş sayfalık bir makalede ispatladı [@tauber1897]. 1910'da Godfrey Harold Hardy, aritmetik ortalamalar için $n a_n = O(1)$ koşulunun yettiğini gösterdi [@hardy1910]. Aynı yıl Edmund Landau orada tek taraflı bir sınırın yettiğini gördü [@landau1910]. Abel yönteminin durumu daha zordu. John Edensor Littlewood onu 1911'de ispatladı ve koşulun zayıflatılamayacağını da gösterdi [@littlewood1911]. Hardy ve Littlewood bu türden teoremler için, Tauber'in adından türetilen “Tauberian” sözcüğünü kullandı. 1914'te kuvvet serileri için tek taraflı koşulu buldular [@hardylittlewood1914].

1930'da Jovan Karamata polinomlarla iki sayfalık bir ispat verdi [@karamata1930]. Bir yıl sonra Laplace-Stieltjes integrallerini aynı biçimde ele aldı [@karamata1931]. Bu, @exr:taub-stieltjes alıştırmasıdır.

Norbert Wiener'in Tauber teoremleri üzerine ilk makalesi 1928'dendir [@wiener1928]. Genel teorem, asal sayı teoremini de çıkaran 1932 tarihli bir makalede [@wiener1932] ve 1933 tarihli kitabındadır [@wiener1933]. 1931'de Shikao Ikehara, Dirichlet serileri üzerine, bugün iki adı da taşıyan teoremi yayımladı [@ikehara1931]. Harry Raymond Pitt 1938'de yavaş azalan fonksiyonlar için olan biçimi buldu [@pitt1938]. Albert Edward Ingham 1945'te, Wiener teoremiyle faktöriyellerden $\psi$'ye nasıl gelineceğini gördü [@ingham1945]. Bizim @sec:taub-prime kısmımız onun fikrini izler. 1980'de Donald Newman, Fourier dönüşümünün yerine kısa bir kontur integrali koydu [@newman1980]. T3'ün yolu budur.

## Buradan nereye

Bu kitabın Bölüm 3'ü toplama yöntemlerini, @sec:smby-kernel kısmı da çekirdekli olanları inceler. Bu bölümün bir teoremi böyle bir yöntemden geri döner. Bölüm 10'da ters Laplace dönüşümü, Wiener ve Ikehara'nın teoremi gibi, bir fonksiyon hakkında bütün bir doğru üzerinde bilgi gerektirir. Kısım 11.5, Dirichlet serisinin @ex:taub-divisors örneğindeki gibi daha yüksek mertebeden bir kutbu olan toplamları ele alır.

Olasılıkta @exr:taub-stieltjes, bir Laplace dönüşümünün 0 yakınındaki davranışını bir dağılım fonksiyonunun sonsuzdaki büyüklüğüyle bağlar. Ötelemeler üzerine teorem, [[banach-algebra|Banach cebirlerinin]] diliyle N7'de de vardır.

## Başka kitaplar

[@korevaar2004, Bölüm 1-3] Tauber'in, Hardy ve Littlewood'un ve Wiener'in teoremlerini birçok varyantıyla ele alır. [@hardy1949, Bölüm 7] kuvvet serileri üzerine teoremleri içerir ve oradaki Bölüm 12 Wiener teoremi hakkındadır. Hata terimleriyle asal sayı teoremi için bakınız [@montgomeryvaughan2007].

Mathlib'de [@mathlib2026] asal sayı teoremi birkaç biçimde bulunur: $\psi$ için `Chebyshev.tendsto_psi_div_atTop`, $\ln p$'nin toplamı için `Chebyshev.isEquivalent_theta_id` ve $\pi$ için `Nat.isEquivalent_primeCounting`. @lem:taub-chebyshev sınırı `Chebyshev.psi_le_const_mul_self`'tir ve `riemannZeta_ne_zero_of_one_le_re`, $\zeta$'nın $\operatorname{Re} s \ge 1$ olan bir sıfırı olmadığını söyler. `WienerIkehara.tendsto_sum_div` teoremi, ek varsayım olarak toplamlar için bir sınırla, Dirichlet serileri için olan biçimdir. Riemann-Lebesgue lemması `Real.zero_at_infty_fourier`'dir. Mathlib'de Tauber'in, Karamata'nın, Hardy ve Littlewood'un, Wiener'in ya da Pitt'in bir teoremi yoktur. @thm:taub-tauber-first teoreminin Lean'deki bir ispatı @exr:taub-lean alıştırmasının çözümündedir.
