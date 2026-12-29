---
title: Notlar
source: content/N23-special-functions-asymptotics-approximation/09-bessel-functions/notes.md
source_hash: "5bdb6e9f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Bessel fonksiyonları Bessel'den eskidir. 1738'de Daniel Bernoulli ağır bir zincirin salınımlarını betimledi. Frekanslar için koşulu bir seridir ve bu, $J_0$'ın serisidir (@exr:bsfn-chain). Leonhard Euler, Bessel denklemine 1764'te yuvarlak zardan yola çıkarak ulaştı. Joseph Fourier, 0 mertebeli fonksiyonu 1822 tarihli bir kitapta dolu bir silindirdeki ısı için kullandı. Frekans denkleminin sonsuz sayıda gerçek kökü olduğunu ve başka kökü olmadığını Rolle teoremiyle savundu. Hurwitz'in 1889 tarihli bir makalesi bu akıl yürütmeyi kesin hâle getirdi ve @exr:bsfn-hurwitz alıştırmasının sonucu aynı makalededir [@watson1922, Kısım 15.27]. Friedrich Wilhelm Bessel, @eq:bsfn-fourier içindeki integrali 1824'te gezegenlerin hareketi için inceledi. Gerisi Watson'ın kitabının ilk bölümündedir [@watson1922].

Hermann Hankel “birinci ve ikinci tür silindir fonksiyonları” üzerine makalesini 1869'da yayımladı [@hankel1869]. Orada tam sayı bir mertebe için ikinci bir çözümü $\nu \to n$ limitiyle kurar. Onun fonksiyonu bizim $Y_n$'miz değildir: bizim seçimimiz Weber ve Schläfli'ninkidir. Makalede büyük argümanlar için açılımlar da, hatanın en çok sonraki terim kadar olduğunu söyleyen sınırla birlikte vardır. Stokes 1857'de, $z$'nin argümanı döndüğünde böyle bir açılımdaki sabitlerin sıçradığını bulmuştu [@watson1922, Kısım 7.22 ve 7.3].

James McMahon büyük sıfırlar için ilk terimleri 1894'te hesapladı [@mcmahon1894]. $P$ ve $Q$'nun ıraksak serilerini kullandı ve bir hata sınırını ispatlamadı. O zamanın tanıtım yazısı, makalenin yakınsaklık üzerine hiçbir şey söylemediğini belirtir.

George Neville Watson büyük incelemesini 1922'de yayımladı [@watson1922]. Kitap tablolarla birlikte yaklaşık 800 sayfadır ve hâlâ kullanılıyor.

Sıfırlar üzerine araştırma sürüyor. Dimitrov ve Lun 2025'te, $\nu > n - 1$ için $J_\nu$'nün $n$. mertebeden türevinin pozitif sıfırlarının $\nu$ ile arttığını ispatladı [@dimitrovlun2025]. Pólya sanısı ve 2026'nın sonundan iki ön baskı @sec:bsfn-computing kısmındadır.

## Buradan nereye

Bölüm 10 Laplace dönüşümünü inceler. $J_0$'ın dönüşümü $1/\sqrt{1 + s^2}$'dir. Bölüm 11, yarı doğru üzerinde bir dönüşüm olarak @thm:bsfn-radial-fourier teoremi olan Hankel dönüşümünü ele alır.

$x$ ile birlikte büyük olan bir $n$ mertebesi için @sec:sdpt-examples, baş terimleri eyer noktalarıyla bulur. Bütün $x$'ler için düzgün geçerli olan bir açılım Airy fonksiyonunu kullanır ve @prop:bsfn-airy bunun ilk ipucudur.

Sayı teorisinde $K_\nu$, üst yarı düzlem üzerinde ayrık bir grup altında değişmez olan fonksiyonların Fourier açılımının bir parçasıdır. Olasılıkta @eq:bsfn-k-second integrali, rastgele değişkenlerin çarpımlarının yoğunluklarını verir.

## Başka kitaplar

[@watson1922], 1922'de bilinen hemen her şeyi içerir. Oradaki Bölüm 11'de Graf teoremi, Bölüm 15'te sıfırlar vardır. Bölüm 18'de @sec:bsfn-fourier-bessel kısmındaki serinin noktasal yakınsaması vardır. [@andrewsaskeyroy1999, Bölüm 4] konunun içinden geçen kısa ve modern bir yoldur. [@olver1974] açılımları, karmaşık $z$ için de, hata sınırlarıyla ele alır. Formüller [@olver2026, Bölüm 10] içindedir.

Mathlib'de [@mathlib2026] $J_\nu(z)$ fonksiyonu, bütün karmaşık $\nu$ ve $z$ için `Complex.besselJ`'dir. $J_{-n} = (-1)^n J_n$ formülü (`Complex.besselJ_neg_int`), fonksiyonun kesimin dışında holomorf olduğu (`Complex.analyticAt_besselJ`) ve @exr:bsfn-lean alıştırmasının kullandığı indirgeme bağıntısı vardır. Dosya, ikinci türü, diferansiyel denklemi, üreteç fonksiyonunu ve Bessel integralini yapılacak iş olarak sıralar. Bu bölümün başka hiçbir teoremi orada yoktur.
