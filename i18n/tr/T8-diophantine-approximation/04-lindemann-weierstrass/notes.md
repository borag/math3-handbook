---
title: Notlar
source: content/T8-diophantine-approximation/04-lindemann-weierstrass/notes.md
source_hash: "5f9e20b7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Lindemann 1882'de $\pi$'nin aşkın olduğunu ispatladı ve genel teoremi aynı makalede ifade etti [@lindemann1882]. Weierstrass 1885'te tam ve daha basit bir ispat yayımladı [@weierstrass1885b]. Her üs için bir integral kullanan ispat Baker'ın kitabındadır [@baker1975b, Bölüm 1]; bu kitabın 1990 tarihli yeni bir baskısı vardır [@baker1990]. Niven'ın kitabında, daha az cebir bilen okurlar için ayrıntılı bir ispat vardır [@niven1956, Bölüm 9].

Siegel $E$-fonksiyonlarını 1929'da tanıttı [@siegel1929]. Bessel fonksiyonlarını ele alabiliyordu, ama yöntemi kontrol edilmesi zor bir koşul gerektiriyordu. Shidlovskii bu güçlüğü 1950'lerde ortadan kaldırdı ve kitabı teorinin tamamını verir [@shidlovskii1989].

Schanuel sanısı Lang'in kitabıyla tanındı [@lang1966]. Sutherland'in sayfası [@sutherland2026schanuel], Aralık 2026 tarihli biçimsel ispat üzerinde hangi kontrollerin yapıldığını ve bunların neyi kapsamadığını kaydeder.

## Buradan nereye

Bölüm 5, $2^{\sqrt2}$ ve $e^\pi$ sayılarının aşkın olduğunu yeni bir tür yardımcı fonksiyonla ispatlar. Bölüm 6 logaritmaların doğrusal formlarını ele alır ve “sıfır değil” yerine alt sınırlar verir. T22, Siegel ve Shidlovskii'nin teoremini ispatlar.

Mathlib'de [@mathlib2026] ispatın analitik kısmı `NumberTheory/Transcendental/Lindemann/AnalyticalPart.lean` dosyasındadır. Oradaki ana önerme `LindemannWeierstrass.exp_polynomial_approx` önermesidir. Biçimsel toplamların halkası `AddMonoidAlgebra` ile verilir. 24 Aralık 2026 tarihli sürümde teoremin tamamı da `linearIndependent_exp` ve `algebraicIndependent_exp` adlarıyla vardır. Bu kitabın kullandığı sürümde ise yoktur.

## Başka kitaplar

[@baker1975b] kısa ve kesindir. [@niven1956] bu teorem için en kolay metindir. [@shidlovskii1989], $E$-fonksiyonları için başvuru kaynağıdır. Bugeaud'nun kitabında [@bugeaud2004], “sıfır değil” ifadesini bir alt sınıra keskinleştiren aşkınlık ölçüleri vardır.
