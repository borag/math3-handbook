---
title: "Sonlu değişmeli gruplar üzerinde Fourier analizi ve hızlı Fourier dönüşümü"
source: content/N8-fourier-analysis/09-finite-abelian-groups/index.md
source_hash: "16764717"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sekiz saatlik bir kadran üzerinde hangi dalgalar yaşar? Bir dalga her saate modülü $1$ olan bir karmaşık sayı verir ve saatlerin toplamasını sayıların çarpmasına dönüştürür. $1$ saatindeki değer bütün öbürlerini belirler ve sekiz adım başlangıca geri götürmelidir. Demek ki bu değer, 8. dereceden sekiz birim kökten biridir ve kadranın tam olarak sekiz dalgası vardır (@fig:fagr-opening).

::: figure fig:fagr-opening {fig=n8-fagr-opening width=1.0}
$\mathbb{Z}/8\mathbb{Z}$ kadranı üzerindeki sekiz $\chi_k(j) = e^{2\pi i jk/8}$ dalgası. Her çember bir dalganın değerlerini, düştükleri noktalara yazılmış $j$ saatlerini ve $\chi_k(j)$'den $\chi_k(j + 1)$'e giden doğru parçalarını gösterir. $\chi_k$ ve $\chi_{8-k}$ dalgaları aynı noktalardan zıt yönlerde geçer.
:::

Kadran üzerindeki her fonksiyon bu sekiz dalganın bir doğrusal bileşimidir ve hiçbir yakınsaklık sorusu çıkmaz. Aynısı her sonlu değişmeli grup için geçerlidir. $\mathbb{Z}/N\mathbb{Z}$ grupları seslerin ve resimlerin ayrık dönüşümünü verir. $q$ modülündeki tersinir elemanlar, Dirichlet'nin aritmetik dizilerdeki asallar için kullandığı aracı, $n$ bitlik listeler ise yalnızca $1$ ve $-1$ işaretlerini kullanan bir dönüşümü verir. Hızlı Fourier dönüşümü böyle toplamları az adımda hesaplar ve uzun sayıları da çarpar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- devirli grupların çarpımı olarak verilen bir sonlu değişmeli grubun bütün karakterlerini bulmak;
- böyle bir grup üzerindeki bir fonksiyonu karakterlerine açmak ve ters çevirmeyi, Plancherel özdeşliğini ve evrişim kuralını ispatlamak;
- bir kalan sınıfının gösterge fonksiyonunu Dirichlet karakterlerinin bir doğrusal bileşimi olarak yazmak ve bunun aritmetik dizilerdeki asallara nasıl götürdüğünü söylemek;
- dolaşımlı matrisleri köşegenleştirmek, bir Walsh-Hadamard dönüşümünü hesaplamak ve bir rastgele yürüyüşün karışması için gereken süreyi sınırlamak;
- 2 tabanlı hızlı Fourier dönüşümünü türetmek, çarpmalarını saymak ve onu hem özyinelemeyle hem yerinde programlamak;
- polinomları ve tam sayıları üç dönüşümle çarpmak.

## Ön koşullar

A2'den ayrık Fourier dönüşümü (@def:cip-dft, @prop:cip-dft-unitary) gerekir. S23'ten birim kökler (@def:uni-root-of-unity) ve bunların kuvvetlerinin toplamları (@prop:uni-power-sums) gerekir. F1'den kalan sınıfları (@def:residue-class), $n$ modülünde tersler (@prop:inverse-mod-n), Euler'in $\varphi$ fonksiyonu (@def:euler-phi) ve Çin kalan teoremi (@thm:chinese-remainder) gerekir. Bölümün gruplar hakkında kullandığı birkaç sözcük Kısım 9.2'de açıklanır. Bölüm 1 ve 3, çember üzerindeki formüller için örnektir, ama buradaki hiçbir ispat onlara bağlı değildir.
