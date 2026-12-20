---
title: Notlar
source: content/N4-ordinary-differential-equations/06-series-solutions/notes.md
source_hash: "89c993a2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Bu bölümdeki fonksiyonlar, teorileri kurulmadan çok önce mekanikte ve astronomide ortaya çıkmıştı. Watson'ın tarihçesi [@watson1922, Bölüm I] bunları izler. Daniel Bernoulli, bir ucundan asılı ağır bir zincirin salınımlarını incelediği 1738'de Bessel türünden bir seriyle karşılaştı. Euler, 1764'te dairesel bir zarın titreşimleri için Bessel denklemine ulaştı. Bu zar, @sec:frob-bessel-zeros kısmındaki davuldur. Fourier, sıfırıncı mertebeden fonksiyonu katı bir silindirdeki ısı akışı için kullandı.

Friedrich Wilhelm Bessel, gezegen pertürbasyonları üzerine 1824 tarihli bir makalede $\cos(n\theta - x \sin\theta)$ ifadesinin integralini inceledi ve $J_n$ fonksiyonları o zamandan beri onun adını taşır. Kepler probleminde bir gezegenin dış merkezlik anomalisi $M + \sum_n \frac{2}{n} J_n(ne) \sin(nM)$ toplamıdır. Bu, @exr:frob-watson-paper alıştırmasındaki seridir [@watson1922, Kısım 17.2].

Lazarus Fuchs, 1866'da hangi doğrusal denklemlerin bütün çözümlerinin, $t - t_0$ ifadesinin bir kuvvetiyle çarpıldıktan sonra bir tekil nokta yakınında sonlu kaldığını sordu [@fuchs1866]. Katsayıların orada sınırlı mertebeden kutuplara sahip olması gerektiğini buldu. İkinci mertebeden bir denklem için bu, @def:frob-regular-singular tanımındaki koşuldur. Olası kuvvetler, bir cebirsel denklemin, yani @def:frob-indicial tanımındaki indis denkleminin kökleridir.

Georg Frobenius, 1873'te doğrudan bir yöntem verdi [@frobenius1873]. $t$ cinsinden ve değişken bir $r$ üssüyle bir seri oluşturdu. Bu serinin denklem altındaki görüntüsü tek bir $F(r) \, t^r$ terimidir. Serinin $r$ bakımından düzgün yakınsadığını ispatladı ve logaritmik çözümleri, @sec:frob-method kısmının sonunda ve @exr:frob-frobenius-paper alıştırmasında olduğu gibi, katlı bir kökte $r$'ye göre türev alarak elde etti.

Watson'ın 1922 tarihli kitabı Bessel fonksiyonlarının teorisini bir araya getirdi [@watson1922]. @eq:frob-generating eşitliğindeki üreteç fonksiyondan başlar, Bessel integralini ispatlar ve sıfırları, asimptotik biçimleri ve tabloları yaklaşık 800 sayfada ele alır.

## Buradan nereye

Bölüm 7, Legendre ve Bessel denklemlerini bir aralığın iki ucunda koşullarla ortaya koyar. Bölüm 8 ise @sec:frob-bessel-zeros kısmında kullanılan Sturm karşılaştırma teoremini ispatlar. Orada @thm:frob-legendre-orthogonal teoremindeki ve @exr:frob-hermite-orthogonal alıştırmasındaki ortogonallik, bir Sturm-Liouville probleminin özfonksiyonlarının ortogonalliğinin bir özel durumu olur ve $J_\nu$ fonksiyonunun sıfırları özdeğer olur.

N5 aynı denklemleri karmaşık bir değişkenle ele alır. Adi bir noktadaki çözüm, tekil noktalardan kaçınan her yol boyunca genişletilebilir. @ex:frob-radius örneğindeki yarıçap, karmaşık düzlemde en yakın tekil noktaya olan uzaklıktır. Düzgün bir tekil noktanın etrafında dolanmak $t^r$ ifadesini $e^{2\pi i r}$ ile çarpar ve $\ln t$ ifadesine $2\pi i$'nin bir katını ekler. Bu, bu bölümdeki üsleri ve logaritmaları açıklar.

N9, Laplace, ısı ve dalga denklemlerini küresel ve silindirik koordinatlarda değişkenlerine ayırır. Bu, Legendre ve Bessel denklemlerini verir ve çözümleri $P_n$ ve $J_n(j_{n,k} r)$ fonksiyonlarıyla açar. N23, @eq:frob-airy-plus, @eq:frob-airy-minus ve @eq:frob-bessel-asymptotic asimptotik biçimlerini ispatlar ve düzgün olmayan bir tekil noktadaki ıraksak serileri ele alır.

## Başka kitaplar

[@teschl2012, Bölüm 4], karmaşık tanım bölgesindeki denklemleri ele alır. Frobenius yöntemi, ikinci mertebeden denklemler için Kısım 4.2'de, tekillikleri olan doğrusal sistemler için de anlatılır. [@olver2026], Airy fonksiyonlarının formüllerini Bölüm 9'da, Bessel fonksiyonlarınınkileri Bölüm 10'da, klasik ortogonal polinomlarınkileri Bölüm 18'de toplar.

Mathlib'de Hermite polinomları `Polynomial.hermite` olarak yer alır. Bu, $e^{-t^2/2}$ ağırlığı için ve baş katsayısı $1$ olan normalizasyondur ve $2^{-n/2} H_n(t/\sqrt{2})$ değerine eşittir. Legendre polinomları $[0, 1]$ üzerinde `Polynomial.shiftedLegendre` olarak yer alır ve $P_n$ ile $t \mapsto 2t - 1$ dönüşümüyle ilişkilidir. Gama fonksiyonu `Real.Gamma` olarak yer alır. $\Gamma(s + 1) = s \Gamma(s)$ için `Real.Gamma_add_one`, $\Gamma(\frac12) = \sqrt{\pi}$ için `Real.Gamma_one_half_eq` kullanılır [@mathlib2026]. Bessel fonksiyonları Mathlib'de yoktur.
