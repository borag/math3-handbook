---
title: Notlar
source: content/N2-multivariable-calculus/15-stokes-gauss/notes.md
source_hash: "1e003ee6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Gauss, diverjans teoreminin özel hâllerini 1813'te, katı bir elipsoidin çekimi üzerine çalışmasında kullandı [@gauss1813]. Katı cisim üzerindeki integralleri, @thm:gauss-elementary ispatındaki gibi her seferinde bir koordinatla, cismin sınır yüzeyi üzerindeki integrallere dönüştürdü. Ostrogradsky teoremi genel bir cisim için 1826 ve 1827'de Paris Akademisi'ne sundu. 1828'de St. Petersburg Akademisi'nde, ısı teorisi üzerine bir notta bir ispat okudu [@ostrogradsky1831]. Rusça kitaplarda teorem hâlâ onun adını taşır. Aynı yıl Green, elektrik potansiyelleri teorisi için @exr:sg-green-identities alıştırmasındaki özdeşlikleri ispatladı [@green1828].

Stokes teoreminin tarihi farklıdır. William Thomson teoremi Stokes'a yazdığı 2 Temmuz 1850 tarihli bir mektupta ifade etti. Stokes, teoremi Şubat 1854'te Cambridge'deki Smith Ödülü sınavının 8. sorusu olarak ispatsız sordu [@stokes1905]. Yayımlanmış ilk ispat, Hankel'in 1861 tarihli akışkanların hareketi üzerine ödül makalesinde, bir fonksiyonun grafiği olan yüzey için verilmiştir [@hankel1861]. Bu, @exr:sg-stokes-graph alıştırmasında izlenen yoldur. Maxwell teoremi 1873 tarihli incelemesinde sınava gönderme yaparak ifade etti ve teorem Stokes'un adıyla kaldı [@maxwell1873]. Katz bu tarihi ayrıntılı anlatır [@katz1979].

Maxwell ayrıca rotasyonele adını verdi. Diverjans için ise onun negatifi olan yakınsamayı (convergence) kullandı [@maxwell1873]. $\nabla$, nokta ve çarpı ile yazılan gösterim daha sonra, Crowe'un anlattığı Gibbs ve Heaviside'ın vektör analizinden geldi [@crowe1967].

## Buradan nereye

Bölüm 16, Green, Stokes ve Gauss teoremlerini ve gradyan teoremini, diferansiyel formlar için tek bir formül olarak yazar: $\int_{\partial M} \omega = \int_M d\omega$. $\operatorname{curl} \nabla f = \mathbf{0}$ ve $\operatorname{div} \operatorname{curl} \mathbf{F} = 0$ özdeşlikleri tek bir özdeşlik olan $d(d\omega) = 0$ olur. G4 Manifoldlar cildi genel formülü ispatlar ve onun de Rham kohomolojisi, rotasyoneli sıfır olan alanların gradyan olmasını engelleyen delikleri ölçer. Fizikte Maxwell'in dört denklemi elektrik ve manyetik alanların rotasyonelini ve diverjansını ilişkilendirir ve Gauss yasası bunlardan biridir. Isı denklemi ve Laplace denklemi, kısmi diferansiyel denklemler teorisini başlatır.

## Başka kitaplar

[@spivak1965, Bölüm 5], sınırı olan manifoldlar için Stokes teoremini ispatlar ve bölümün sonunda diverjans teoremini ve klasik Stokes teoremini ondan türetir. [@hubbard2015, Bölüm 6], manifoldların sınırı olan parçaları için genel bir Stokes teoremini ispatlar ve onu vektör analizi diline çevirir. Mathlib'de bir kutu üzerindeki diverjans teoremi `MeasureTheory.integral_divergence_of_hasFDerivAt_off_countable` ile verilir [@mathlib2026]. Vektör alanının türevinin olmadığı noktaların sayılabilir bir küme oluşturmasına izin verir; bu, @thm:gauss-box ile izin verilenden fazlasıdır. Yüzeyler için Stokes teoremini Mathlib'de bulamadık.
