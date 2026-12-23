---
title: "Notlar"
source: content/T3-analytic-number-theory/03-prime-number-theorem/notes.md
source_hash: "7836e1fc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Legendre 1808'de $\pi(x)$ için $\frac{x}{\log x - 1.08366}$'yı önerdi [@legendre1808]. Chebyshev 1852'de doğru büyüklük mertebesini ve Bertrand postulatını ispatladı [@chebyshev1852]. Riemann 1859'da $\zeta(s)$'yi devam ettirdi ve sıfırlarını asallarla ilişkilendirdi [@riemann1859]. J. Hadamard [@hadamard1896] ve Ch.-J. de la Vallée Poussin [@vallee1896] asal sayı teoremini 1896'da ispatladı. Hadamard'ın makalesi $\zeta(s)$'nin $\sigma = 1$ doğrusu üzerinde sıfırı olmadığını gösterir ve teoremi bundan çıkarır. E. Landau 1903'te yeni bir ispat verdi [@landau1903]. S. Ikehara 1931'de teoremi N. Wiener'in çalışmasından çıkardı [@ikehara1931]; Wiener'in genel teoremi 1932 tarihlidir [@wiener1932]. Elementer ispatlar 1949'dandır [@selberg1949; @erdos1949]. D. J. Newman konturunu 1980'de yayımladı [@newman1980]. Biz D. Zagier'in integraller için olan biçimini izliyoruz [@zagier1997].

## Buradan nereye

Bölüm 5, aritmetik dizilerdeki asallar için teoremi @thm:anpt-tauberian ile ispatlar. Bölüm 6, $\sigma = 1$ doğrusunun solunda sıfırı olmayan bir bölge bulur. Bölüm 7 bunu bir hata terimine dönüştürür, hatayı $\zeta(s)$'nin sıfırlarıyla ilişkilendirir ve Littlewood'un teoremini ifade eder. Bölüm 12, $M(x)$'e geri döner.

## Başka kitaplar

[@korevaar1982] Newman'ın yönteminin kısa bir anlatımıdır. [@montgomeryvaughan2007, Kısım 8.1-8.3] teoremin biçimlerini, elementer bir ispatı ve Wiener ile Ikehara'nın teoremini içerir. [@ingham1932, Bölüm 1 ve 2] klasik bir metindir.

Mathlib'de asal sayı teoremi vardır [@mathlib2026]: `Chebyshev.tendsto_psi_div_atTop`, `Chebyshev.isEquivalent_theta_id` ve `Nat.isEquivalent_primeCounting`. $p_n$ asalları için yalnızca $p_{n + 1} \sim p_n$ vardır, `Nat.isEquivalent_nth_prime_succ` adıyla. İspat `WienerIkehara.tendsto_sum_div` teoremini kullanır. $\theta$'dan $\pi$'ye geçiş `Chebyshev.primeCounting_eq_theta_div_log_add_integral` ile yapılır. Orada ne Newman'ın bir teoremini ne de Selberg'in bir formülünü bulduk. Bu bölüm için bir Lean modülü `Math3/T3/Ch03PrimeNumberTheorem.lean` olurdu.
