---
title: Notlar
source: content/G9-differential-topology/08-cobordism/notes.md
source_hash: "fa4bcdff"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Bir bağıntı olarak sınır fikri 1895'te Poincaré'den çıktı. *Analysis situs* içinde, bir manifoldun bazı altmanifoldları, birlikte bir boyut fazla olan bir altmanifoldun sınırı iseler sıfıra homologdur [@poincare1895]. Bugün kullanıldığı biçimiyle homoloji, altmanifoldların yerine zincirleri koydu. Kobordizm manifoldlara geri döner ve onların çevresindeki uzayı dışarıda bırakır.

Pontryagin, kürelerin homotopi gruplarını hesaplamak için çatılı altmanifoldları kullandı. Pürüzsüz manifoldlar üzerine kitabı, $S^{n+1}$ ve $S^{n+2}$'den $S^n$'ye giden dönüşümleri bu yolla ele alır [@pontryagin1959]. Hopf dönüşümü daha eskidir: Hopf 1931'de kenetlenme sayılarıyla onun sabit bir dönüşüme homotop olmadığını ispatladı [@hopf1931]. Arf, değişmezini cebirde, karakteristiği $2$ olan bir cisim üzerindeki kuadratik formları sınıflandırmak için gereken son sayı olarak buldu [@arf1941].

Rokhlin 1951'de her kapalı yönlendirilmiş 3-manifoldun bir sınır olduğunu gösterdi [@rohlin1951]. Üç yıl sonra Thom, Pontryagin'in yapısının yönünü tersine çevirdi [@thom1954]. Bütün $\mathfrak{N}_n$ gruplarını ve sonlu mertebeli elemanlar farkıyla $\Omega_n$ gruplarını hesapladı. Dold tek boyutlardaki üreteçleri verdi [@dold1956]. Wall, $\Omega_n$ içindeki sonlu mertebeli elemanları buldu ve karakteristik sayıların belirleyici olduğunu ispatladı [@wall1960b]. Atiyah 1988'de alan teorileri için aksiyomlar yazdı ve bu aksiyomlarda kobordizmler oklardır [@atiyah1988].

## Buradan nereye

Bölüm 9, $M$'den $M'$'ye giden özel bir $W$ kobordizmine bakar; bu kobordizmde her iki ucun içerme dönüşümleri homotopi denklikleridir. Boyutu en az $5$ olan basit bağlantılı manifoldlar için bu kobordizm bir silindirdir. Bölüm 10, boyutu $7$ olan bazı kürelerin başka bir pürüzsüz yapısı olduğunu göstermek için @thm:cobd-signature ve @eq:cobd-l-genus sonuçlarını kullanır.

G10 bütün boyutlarda homotopi gruplarını tanımlar ve onların daha fazlasını hesaplar. $\pi_{n+1}(S^n)$ ve $\pi_{n+2}(S^n)$ gruplarını başka yöntemlerle verir. @thm:cobd-thom içindeki Thom uzayları orada bir spektrumun ilk örneğini oluşturur; bu spektrumun homotopi grupları, bir homoloji teorisinin bir noktadaki değerleridir. G11 Stiefel-Whitney sınıflarını ve Pontryagin sınıflarını kurar ve Grassmann manifoldlarının kohomolojisini hesaplar. Her ikisiyle birlikte kobordizm halkaları hesaplanabilir (@thm:cobd-ring). G28 bizimkinden daha ince bir soru sorar: manifoldlar arasındaki bir dönüşümü cerrahilerle bir homotopi denkliğine dönüştürebilir miyiz? İmza ilk engeldir.

Mathlib [@mathlib2026] bir bordizm teorisinin nesnelerini içerir: `SingularManifold`, bir uzaya giden bir dönüşümle birlikte kapalı bir manifolddur. Mathlib'de kobordizm bağıntısı, $\mathfrak{N}_n$ grupları ve Thom uzayları yoktur. Bir kuadratik formun pozitif ve negatif karelerinin sayıları da vardır: `sigPos` ve `sigNeg`. @exr:cobd-lean alıştırmasının çözümü @lem:cobd-half içindeki cebiri ispatlar.

## Başka kitaplar

Milnor [@milnor1965, Kısım 7] Pontryagin'in teoremini birkaç sayfada ispatlar, noktalar durumunu ve Hopf'un teoremini ele alır. Hirsch [@hirsch1976, Bölüm 7] yönlendirmesiz ve yönlendirmeli grupları ve Thom'un teoremini içerir. Kosinski [@kosinski1993, Bölüm 9] çatılı manifoldları ve Pontryagin'in yapısını ele alır. Milnor ve Stasheff [@milnorstasheff1974, Kısım 4, 17 ve 18] karakteristik sayılar ve yönlendirilmiş halka için kaynaktır.
