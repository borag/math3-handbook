---
title: Notlar
source: content/N24-integral-equations/11-index-theorems/notes.md
source_hash: "5ae00036"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

1920'de Fritz Noether, katsayıları sürekli olan tekil integral denklemlerini inceledi [@noether1920f]. Serbest sabitlerin sayısı ile koşulların sayısının ikisinin de sonlu olduğunu buldu ve farklarını hesapladı. Bu yüzden Almanca ve Rusça metinlerde Fredholm operatörlerine Noether operatörleri de denir [@bottchersilbermann2006]. [@arici2020] derlemesi, $\operatorname{ind} T(a)$ üzerine teoremin Noether'e ait olduğunu ve Gohberg ile Krein'in onu bağımsız olarak yeniden bulduğunu söyler.

Uzun süre yalnızca integral denklemlerinin bir indeksi vardı. John Calkin 1941'de $B(H)$'nin kompakt operatörlere göre bölüm cebirini inceledi [@calkin1941]. Frederick Atkinson indeksi genel operatörlerin teorisine taşıdı. Makalesi dergiye 1948'de ulaştı ve 1951'de basıldı [@atkinson1951]. Makalede sonlu ranklı operatörler farkıyla ters, bir çarpımın indeksi ve küçük ya da kompakt bir değişikliğin indeksi değiştirmediği teoremi vardır. Noether'e atıf yapar ve sınırlı operatörlerin kompakt olanlara göre bölüm cebiriyle biter.

Israel Gohberg ve Mark Krein, doğrusal operatörlerin indeksi üzerine uzun bir derleme [@gohbergkrein1960] ve Wiener-Hopf denklemi sistemleri üzerine bir makale [@gohbergkrein1960a] yazdı. İkisi de İngilizce olarak 1960'ta yayımlandı. Krein'in bir tek denklem üzerine makalesi 1962'de çevrildi [@krein1962]. Bölüm 9'un kaynağı budur.

Lewis Coburn lemmasını 1966'da yayımladı [@coburn1966]. Lemma, Toeplitz operatörlerinin *Weyl spektrumu* üzerine bir incelemenin bir adımıydı [@camara2018]. Bu, hiçbir kompakt değişikliğin spektrumdan çıkaramadığı noktaların kümesidir. Lemmayla, bir Toeplitz operatörü için bunun bütün spektrum olduğunu görürüz. Kompakt bir $K$ için $T(a) - \lambda + K$'nin tersinir olduğunu varsayın. O zaman $T(a) - \lambda$, indeksi 0 olan bir Fredholm operatörüdür, dolayısıyla $a \ne \lambda$'dır. Lemma gereğince $T(a) - \lambda$ tersinirdir. Sürekli semboller için bu, @exr:gkrn-essential alıştırmasıdır.

Atiyah ve Singer'ın 1963 tarihli teoremi [@atiyahsinger1963] manifoldlar üzerindeki eliptik operatörler hakkındadır (@sec:gkrn-link-elliptic). [@arici2020] derlemesi, çember için indeks teoremini onun bir atası olarak adlandırır.

## Buradan nereye

Bölüm 12 integral denklemlerini bir bilgisayarla çözer. $Au = g$ denklemi için sayısal bir yöntem $A$'nın yerine matrisler koyar ve satır sayısı sütun sayısına eşit olan matrisler için indeks her zaman 0'dır. Demek ki tekil bir denklem için bir yöntem önce operatörün indeksine, sonra da doğru sayıda ek bilinmeyene ya da ek koşula ihtiyaç duyar.

Planlanan İndeks Teorisi cildi teoremi eliptik operatörler için ispatlar. @sec:gkrn-trace kısmının iz formülünün, ısı denkleminden gelen izlerle, orada da yeri vardır. N12 cildi öz-eşlenik operatörlerin esas spektrumunu inceler.

## Başka kitaplar

[@bottchersilbermann2006] içinde bu bölümün sonuçları çok daha fazla sembol sınıfı için, bunların arasında $H^p$ ve $\ell^p$ uzayları üzerinde sıçramalı semboller için, ve sonlu kesit yöntemi üzerine bir bölüm vardır. [@douglas1998], Banach cebirlerinden Toeplitz operatörlerine giden bir ders kitabıdır. Bölüm 5'i Fredholm operatörleri ve indeks, Bölüm 7'si Toeplitz operatörleri üzerinedir. [@kress2014], tekil integral denklemlerini Hölder sürekli fonksiyonların uzaylarında ele alır ve uygulamalara yakın kalır.

Mathlib'de [@mathlib2026] indeksi olan sınırlı bir operatör `ContinuousLinearMap.IsFredholm`'dur. `ContinuousLinearMap.isFredholm_iff_exists_isQuasiInverse` teoremi, @thm:gkrn-atkinson teoreminin 1. ve 2. maddelerinin denkliğidir. İndeks `LinearMap.index`'tir ve `ContinuousLinearMap.IsFredholm.index_comp` bir çarpımın indeksidir. Mathlib'de kompakt operatörler `IsCompactOperator` olarak vardır, ama teoremin 3. maddesi ve indeksin kompakt değişiklikler altında değişmezliği yoktur. Çember üzerinde Hardy uzayı ve Toeplitz operatörleri de yoktur.
