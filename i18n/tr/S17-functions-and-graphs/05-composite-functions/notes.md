---
title: Notlar
source: content/S17-functions-and-graphs/05-composite-functions/notes.md
source_hash: "8daff7f7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Leonhard Euler, $f(x)$ gösterimini ilk kez 1734'te kullandı [@miller2026fn]. Richard Dedekind, 1888 tarihli bir çalışmasında fonksiyonu, bir kümenin başka bir kümeye dönüşümü olarak tanımladı. Orada dönüşümlerin bileşkesini, birim dönüşümü ve birebir dönüşümleri tanıttı [@miller2026fn]. @exr:fcomp-dedekind onun fikirlerini kullanır.

G. H. Hardy, 1908 tarihli A Course of Pure Mathematics adlı kitabında “composite function” (bileşke fonksiyon) adını, “function of a function” (fonksiyonun fonksiyonu) adıyla birlikte kullandı. Fransızca “fonction composée” adını izledi [@miller2026c].

## Buradan nereye

Bölüm 6 bir makineyi geriye doğru çalıştırır. Bir $f$ fonksiyonunun tersi $f^{-1}$, $f$'nin tanım kümesindeki her $x$ için $f^{-1}(f(x)) = x$ koşulunu sağlar ve Kısım 2'deki birim fonksiyon o bölümün merkezindedir. S18'de üstel fonksiyon ve logaritma böyle bir çift oluşturur. S18 ve S24'teki birçok fonksiyon, birkaç temel fonksiyonun bileşkesidir ve S24 eskilerden yeni fonksiyonları bu yolla inceler.

N1'de zincir kuralı, bileşke bir fonksiyonun eğimini makinelerinin eğimlerinden hesaplar. Kısım 4'teki ayırma, zincir kuralının her kullanımının ilk adımıdır. Yinelemeler ve sabit noktalar S20'de geri döner. Orada $x_{n + 1} = f(x_n)$ listesi, indirgeme bağıntısıyla verilen bir dizidir. Kısım 5'te $\sqrt{2}$'yi bulan makineye Heron yöntemi denir. Bu, N1'deki Newton yönteminin özel bir hâlidir.

## Başka kitaplar

Gelfand, Glagoleva ve Shnol [@gelfand1990b], Kısım 4'teki gibi, karmaşık fonksiyonların grafiklerini basit fonksiyonların grafiklerinden adım adım kurar. Rusczyk ve Crawford [@rusczyk2008], fonksiyonları ve bileşkelerini yarışmalardan alınmış birçok problemle işler. Bunların bir kısmı @exr:fcomp-cycle ile aynı ruhtadır. 10. sınıf için hazırlanmış Japon kitabı [@kodaira1996], $y = ax^2$ grafiğini yeni bir tepe noktasına taşır. Bu bölümün diliyle böyle bir taşıma, @prop:fcomp-combined içindeki gibi doğrusal makinelerle bir bileşkedir.
