---
title: "Notlar"
source: content/N24-integral-equations/04-abel-radon/notes.md
source_hash: "f4a2058c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Christiaan Huygens, sarkaçlı saat üzerine kitabında, sikloit üzerindeki bir cismin her yükseklikten aynı süreye gerek duyduğunu gösterdi [@huygens1673]. Kalkülüs yayımlanmadan önce, geometriyi kullandı.

Niels Henrik Abel soruyu tersine çevirdi. 1823'te Christopher Hansteen'in yeni bir Norveç dergisinde makaleler yayımladı. Bunlardan biri, bir integral denkleminin ilk çözümünü içerir [@oconnor1998ab]. 1826'da Crelle'in dergisinin birinci cildinde Almanca kısa bir makale izledi [@abel1826c]. Bu makale, 0 ile 1 arasındaki her kuvvetle çekirdeği ele alır.

Johann Radon 1917'de, düzlemdeki bir fonksiyonun doğrular üzerinden integrallerinden nasıl bulunacağını sordu. @sec:abeq-radon kısmının cevabı onundur ve makalenin bir İngilizce çevirisi 1986'da çıktı [@radon1917].

1956'da Cape Town'da fizik okutmanı olan Allan Cormack, her hafta bir buçuk gün bir hastanede çalışıyordu ve ışınla tedavilerin nasıl planlandığını gördü. Doz, ışının yolundaki dokunun onu ne kadar güçlü soğurduğuna bağlıdır. Bu yüzden vücudun içindeki soğurmanın dışarıdan ölçümlerle nasıl bulunacağını sordu. Kaynaklarda hiçbir şey bulamadı ve problemi, @sec:abeq-support kısmındaki gibi, açıya göre Fourier serileriyle çözdü. 1963 ve 1964 tarihli makaleleri neredeyse hiç yankı bulmadı [@cormack1963; @cormack1964]. Radon'un çalışmasını ancak 1970'lerde öğrendi. Bunu, 1979'da Nobel Tıp Ödülü'nü aldığında verdiği konuşmada anlatır [@cormack1979]. İlk tarayıcıyı yapan Godfrey Hounsfield ödülü onunla birlikte aldı.

Sigurdur Helgason destek teoremini, her boyuttaki uzayda, her kuvvetten hızlı azalan fonksiyonlar için ispatladı [@helgason1965]. O ve Donald Ludwig görüntü kümesini betimledi [@ludwig1966].

$J^\beta$'nın tekil değerlerinin büyüklüğü çok daha sonra incelendi. @sec:abeq-loss kısmındaki kesin limit, $\beta \le \frac12$ için [@dostanic1993], bütün mertebeler için [@vugorenflo1995] içinde ispatlanır. Hata terimi içeren keskin sınırlar [@burman2007] içindedir.

## Buradan nereye

$(t - s)^{-\alpha}$ çekirdeği köşegenin yalnızca bir yanındadır. Bölüm 7, iki yanda da daha güçlü tekilliği olan ve integrali yalnızca esas değer olarak var olan çekirdekleri ele alır. Bölüm 12 sayısal yöntemlere bakar. Orada Abel çekirdeği, @alg:abeq-invert algoritmasındakinden daha kesin yöntemlerle, yeniden ortaya çıkar.

Hatalı veri için bu bölümün formülleri oldukları gibi kullanılmaz. C6'daki gibi yüksek frekanslar bastırılır ya da @sec:hske-tikhonov kısmının yöntemleri kullanılır.

## Başka kitaplar

[@gorenflovessella1991], birçok uygulamasıyla ve kararlılığının teorisiyle yalnızca Abel denklemi üzerine bir kitaptır. [@kress2014] zayıf tekilliği olan denklemleri genel teorinin bir parçası olarak ele alır. [@natterer2001] tomografinin matematiği üzerine standart kitaptır. Radon formülünü, Cormack formülünü ve görüntü kümesi teoremini bütün boyutlarda, ayrıca örneklemeyi ve algoritmaları içerir.

Mathlib'de [@mathlib2026] Abel ters çevirmesinin arkasındaki integral `Complex.betaIntegral`'dir. $\Gamma$'lı formül `Complex.Gamma_mul_Gamma_eq_betaIntegral`, Euler'in yansıma formülü ise `Complex.Gamma_mul_Gamma_one_sub`'dır; gerçek sayılar için `Real.Gamma_mul_Gamma_one_sub` vardır. @prop:abeq-smoothing önermesinin Hölder koşulu `HolderWith`'tir. Mathlib'de kesirli mertebeden integraller, Abel denklemi ve Radon dönüşümü yoktur.
