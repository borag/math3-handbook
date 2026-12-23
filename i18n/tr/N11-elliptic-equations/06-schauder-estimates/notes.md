---
title: "Notlar"
source: content/N11-elliptic-equations/06-schauder-estimates/notes.md
source_hash: "fedc3164"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Hölder koşulunu 1882'de, bir kütlenin potansiyeli üzerine bir doktora tezinde buldu [@holder1882]. Yoğunluk $|f(x) - f(y)| \le C |x - y|^\gamma$'yı sağlıyorsa potansiyelin sürekli ikinci türevleri vardır. Petrini 1908'de sürekli bir yoğunluğun yetmediğini gösterdi [@petrini1908]. Demek ki @sec:esc-opening kısmındaki örnek yüz yıldan daha eskidir.

Kellogg 1931'de harmonik fonksiyonların türevlerini sınıra kadar inceledi [@kellogg1931]. Üç yıl sonra Schauder değişken katsayılı operatörleri ele aldı ve global kestirimi ispatladı [@schauder1934]. Katsayıları dondurdu ve potansiyelleri doğrudan kestirdi. @exr:esc-potential onu izler.

Bir denklemden ötekine yürüyüş daha eskidir. Bernstein 1906'da bir parametre içeren denklemleri bu yolla çözdü [@bernstein1906]. Schauder yürüyüşü kendi kestirimiyle birleştirdi ve o günden beri ikisi birbirine aittir.

Campanato, Hölder sürekliliğinin integral biçimini 1963'te buldu [@campanato1963]. İki yıl sonra Schauder kestirimlerini ondan, potansiyeller olmadan, elde etti [@campanato1965]. Bu bölümün yolu budur. Üstünlüğü, çözüm için bir formül gerektirmemesidir; bu yüzden sistemler için de işler. Agmon, Douglis ve Nirenberg 1959'da kestirimleri, genel sınır koşullarıyla, mertebesi herhangi bir çift sayı olan denklemler için ispatladı [@agmon1959].

## Buradan nereye

Bölüm 7, $f \in L^p$ için bu bölümün eşini ispatlar. Bölüm 8, @prop:esc-semilinear önermesini $-\Delta u = f(u)$'nun çözümleri için kullanır. Bölüm 9'da katsayılar yalnızca ölçülebilirdir ve @thm:esc-divergence, Hölder sürekli bir gradyandan, enerjiyi en küçük yapan pürüzsüz bir fonksiyona giden son adımdır. Bölüm 11, @thm:esc-solvability teoremini doğrusal olmayan bir problemin içindeki doğrusal problemler için gerektirir. Orada süreklilik yönteminin yerini, doğrusallık gerektirmeyen bir sabit nokta teoremi alır. @lem:esc-iteration Bölüm 12'de sistemler için geri gelir.

## Başka kitaplar

[@gilbargtrudinger2001, Bölüm 4 ve 6] kestirimleri Newton potansiyeliyle ispatlar ve kesin varsayımlar için standart kaynaktır. [@hanlin2011, Bölüm 3] kısadır ve bizim gibi, diverjans biçimindeki denklemler için yuvarlar üzerindeki integralleri kullanır. [@giaquinta1983, Bölüm III] aynı yöntemi sistemler için içerir.

Mathlib'de Hölder sürekli fonksiyonlar `HolderWith`, yarı norm `nnHolderNorm` olarak vardır [@mathlib2026]. Bu satırlar yazılırken orada bir Schauder kestirimi bulamadık. Süreklilik yöntemi yalnızca Banach uzaylarını ve Neumann serisini gerektirir, dolayısıyla şimdiden ifade edilebilir ve ispatlanabilir. @exr:esc-lean-scales alıştırmasının çözümü, ölçekler üzerinde yinelemeyi bir dizi için ispatlar.
