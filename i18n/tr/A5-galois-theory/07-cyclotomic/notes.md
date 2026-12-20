---
title: Notlar
source: content/A5-galois-theory/07-cyclotomic/notes.md
source_hash: "83ff952b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Gauss [@gauss1801], Disquisitiones Arithmeticae'yi çemberin bölünmesi üzerine bir kısımla bitirdi. Bir $p$ asalı için $\Phi_p$ polinomunun indirgenemez olduğunu ispatladı, kökleri periyotlar hâlinde gruplandırdı ve periyotları daha düşük dereceli denklemlerden oluşan bir zincirle çözdü. $p = 17$ için zincirdeki her denklem ikinci derecedendir. Bu, 1796'da bulunan 17 kenarlı düzgün çokgeni verdi (@exr:cycl-gauss-17). Gauss, $n$ kenarlı düzgün çokgenin ancak ve ancak $n$, 2'nin bir kuvvetiyle farklı Fermat asallarının çarpımı ise çizilebilir olduğunu belirtti. Yalnızca yeterliliği ispatladı, gerekliliği ise Wantzel [@wantzel1837] 1837'de ispatladı. Richelot 257 kenarlı çokgeni 1832'de çözdü, Hermes ise 65\,537 kenarlı çokgen için yaklaşık on yıl harcadı.

Gauss'un indirgenemezlik ispatı asallar için işler. Kronecker 1854'te $\Phi_n$ polinomunun her $n$ için indirgenemez olduğunu ispatladı. Dedekind ise 1857'de, @sec:cycl-irreducible kısmının izlediği, asallar modülünde indirgeme yoluyla yapılan ispatı verdi.

Kummer [@kummer1847], $x^p + y^p$ ifadesini doğrusal çarpanlara ayırmayı ve böylece Fermat'nın son teoremini ispatlamayı umarak $\mathbb{Z}[\zeta_p]$ halkasını inceledi. Bu halkada $p = 23$ için elemanlara çarpanlara ayırma tek türlü değildir. Kummer bunu ideal asal çarpanlarla yeniden sağladı (@exr:cycl-kummer). Dedekind bu çarpanları A4'teki ideallere dönüştürdü.

Kronecker [@kronecker1853] 1853'te, $\mathbb{Q}$ üzerindeki her Abel genişlemesinin bir siklotomik cisim içinde yer aldığını belirtti. Weber [@weber1886] 1886'da bir ispat yayımladı, Hilbert ise 1896'da eksiksiz bir ispat verdi. Kronecker'in gençlik hayali, diğer cisimlerin Abel genişlemelerini de aynı biçimde, analitik fonksiyonların özel değerleriyle tanımlamaktı. Sanal kuadratik cisimler için bu, eliptik fonksiyonlarla işler ve sınıf cismi teorisine yol açmıştır.

## Buradan nereye

Bölüm 8, $\zeta_n$'yi zaten içeren bir cisme $\sqrt[n]{a}$ biçimindeki $n$. dereceden kökleri ekler ve devirli bir Galois grubu bulur. Bir kök genişlemesi iki katmanda kurulur: @thm:cycl-galois-group gereğince Abel olan siklotomik bir katman ve onun üstündeki Kummer genişlemeleri. Bölüm 8 bunu, köklerle çözülebilen denklemlerin çözülebilir gruplara sahip olduğunu göstermek için kullanır. Bölüm 9 ise bunu beşinci dereceden denkleme uygular. Bölüm 10, @thm:cycl-mod-q teoreminin $\Phi_n$ için yaptığı gibi, Galois gruplarındaki devir tiplerini bulmak için polinomları asallar modülünde indirger. Bölüm 12, bütün $\mathbb{Q}(\zeta_{p^k})$ cisimlerini $\mathbb{Q}$ üzerindeki tek bir sonsuz genişlemede toplar. Bu genişlemenin Galois grubu, $p$-adik tam sayıların tersinir elemanlar grubudur. Sayı teorisi rafı $\mathbb{Z}[\zeta_n]$ halkasını, onun tersinir elemanlarını ve ideallerini ele alır.

`cyclotomic` paketi, $\Phi_n$ polinomunu A4'teki tam sayı polinomları `zpoly` ile kurar. Mathlib'de [@mathlib2026], `Polynomial.cyclotomic n R`, bir $R$ halkası üzerindeki $\Phi_n$ polinomudur. `Polynomial.prod_cyclotomic_eq_X_pow_sub_one` lemması @prop:cycl-product önermesidir. `Polynomial.cyclotomic.irreducible_rat`, @thm:cycl-irreducible teoremidir ve `Polynomial.natDegree_cyclotomic` $\varphi(n)$ derecesini verir. `CyclotomicField n ℚ` söz konusu cisimdir ve `IsCyclotomicExtension` sınıfı bir cismin birim köklerle üretildiğini söyler. `IsCyclotomicExtension.Rat.galEquivZMod`, @thm:cycl-galois-group teoremidir ve `IsPrimitiveRoot.autToPow`, $\sigma$ otomorfizmasını $\sigma(\zeta) = \zeta^a$ olacak şekildeki $a$ üssüne gönderir. `Nat.exists_prime_gt_modEq_one`, @prop:cycl-primes-1-mod-n önermesinin 2. maddesidir. Mathlib'de Gauss periyotları ve Kronecker-Weber teoremi yoktur.

## Başka kitaplar

[@dummitfoote2004, Kısım 13.6 ve 14.5] aynı konuları kapsar: siklotomik polinomlar, onların indirgenemezliği, Galois grubu ve periyotlarıyla birlikte 17 kenarlı çokgen. Ireland ve Rosen [@irelandrosen1990] aritmetik yönü ele alır. Kitaplarının Bölüm 6'sı karesel karşılıklılığı ispatlamak için Gauss toplamlarını kullanır, Bölüm 13'ü ise $\mathbb{Z}[\zeta_p]$ halkasını ve asalların bu halkada nasıl parçalandığını inceler. Cox [@cox2011], Gauss'un periyotlarının ve çokgen çizimlerinin tarihçesiyle birlikte eksiksiz bir anlatımını verir.
