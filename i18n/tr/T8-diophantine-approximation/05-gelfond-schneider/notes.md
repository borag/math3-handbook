---
title: Notlar
source: content/T8-diophantine-approximation/05-gelfond-schneider/notes.md
source_hash: "1e6d65cf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Hilbert soruyu 1900'de sordu [@hilbert1902b]. Gelfond 1929'da, $\alpha^\beta$ sayısının, $\beta$ bir sanal kuadratik cisimde bulunan irrasyonel bir sayı ise aşkın olduğunu ispatladı ve bu sonuç $e^\pi$ sayısını içerir [@gelfond1929]. Kuzmin 1930'da gerçek kuadratik $\beta$ durumunu ele aldı ve bu sonuç $2^{\sqrt2}$ sayısını içerir [@kuzmin1930]. 1934'te Gelfond [@gelfond1934] ve Schneider [@schneider1935] genel teoremi birbirinden bağımsız olarak ve farklı fonksiyonlarla ispatladı. @sec:dgsc-real Schneider'in fonksiyon seçimini, @sec:dgsc-gelfond ise Gelfond'unkini izler.

Siegel, lemmasını 1929'da başka fonksiyonlar için ifade etti [@siegel1929]. Laurent yardımcı fonksiyonun yerine bir determinant koydu [@laurent1994].

## Buradan nereye

Bölüm 6 ikiden fazla logaritmada doğrusal formları ele alır. Orada, @exr:dgsc-lower-bound alıştırmasında olduğu gibi, “sıfır değil” ifadesinin yerini bir alt sınır alır. Bölüm 7 Siegel lemmasının keskin biçimini ispatlar. T22, bu bölümün teoremini içeren Schneider ve Lang teoremini ispatlar.

Mathlib'de [@mathlib2026] Siegel lemması, `NumberTheory/SiegelsLemma.lean` dosyasındaki `Int.Matrix.exists_ne_zero_int_vec_norm_le` teoremidir. Sayı cisimleri için bir biçimi `NumberTheory/NumberField/House.lean` dosyasındadır. Gelfond-Schneider teoremi bu kitabın kullandığı sürümde yoktur.

## Başka kitaplar

[@baker1975b] kaynağında Bölüm 2, logaritmalarda doğrusal formlar hakkındadır ve teoremi bir özel durum olarak içerir. Niven'ın kitabında [@niven1956, Bölüm 10] birçok ayrıntı içeren bir ispat vardır. Waldschmidt'in kitabı [@waldschmidt2000] baştan itibaren interpolasyon determinantlarıyla çalışır ve altı üstel teoremini ele alır.
